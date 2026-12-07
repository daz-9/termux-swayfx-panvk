# termux-swayfx-panvk

Patched **wlroots `0.20.2`**, **SceneFX `0.5.0`**, and **SwayFX `0.6.1`** for **Termux (Android ARM64)** with:
- **Android Native EGL + Zero-Copy `AHardwareBuffer` (`SWAYFX_NATIVE_EGL=1`):** Direct vendor `/system/lib64/lib{EGL,GLESv2}.so` rendering on the `Termux:GUI` backend via `EGLImageKHR` + `EGL_ANDROID_native_fence_sync` (zero `glReadPixels` readback).
- **Zink / PanVK GLES2 (`--x11` fallback):** Damage-clipped `glReadPixels` on Mali GPUs (tested on Mali-G68 MC5), plus PanVK ICD/WSI installer and `gpu` launcher.

## Why these patches exist

1. **No DRI3 DRM render node on Termux:** Stock `wlroots` / `scenefx` GLES2 renderers only advertise `WLR_BUFFER_CAP_DMABUF`, causing `Failed to create allocator` on Termux X11 (`WLR_BUFFER_CAP_SHM`) and headless outputs.
2. **PanVK + Zink DMA-BUF export crash:** On Mesa Zink + `panvk-kbase`, importing AHB DMA-BUFs into FBOs crashes in `libgallium` (`zink_batch.c`) due to missing `SYNC_FD` semaphore export.
3. **Solution A — Android Native EGL + Zero-Copy `AHardwareBuffer` (`SWAYFX_NATIVE_EGL=1`, `Termux:GUI` backend):**
   - Loads Android's vendor `/system/lib64/lib{EGL,GLESv2}.so` via a compositor-only `~/.local/lib/android-egl/` symlink directory (`SWAYFX_ORIG_LD_LIBRARY_PATH` is restored in a constructor before `main()` so child Wayland clients stay on Termux Mesa/software).
   - Allocates `TGUI_HARDWARE_BUFFER_CPU_NEVER` `AHardwareBuffer`s (`CPU_OFTEN` fallback), imports them directly as FBO render targets via `wlr_egl_create_image_from_ahb()` (`EGL_ANDROID_image_native_buffer`), and synchronizes presentation via `EGL_ANDROID_native_fence_sync` + `present_queue_thread` `poll()` with zero CPU readback.
4. **Solution B — `WLR_BUFFER_CAP_DATA_PTR` + `WLR_GLES2_NO_DMABUF=1` (`Termux:X11` / Zink + PanVK fallback):**
   - Renders into regular GPU `GL_TEXTURE_2D` FBOs on PanVK/Zink and reads back damage-clipped rects to the output buffer via `glReadPixels` (`GL_PACK_ROW_LENGTH_NV`) on `submit()`.
   - Keeps SceneFX's internal `fx_offscreen_buffers` (blur/effects/saved pixels) purely on GPU (`skip_readback` + `fx_framebuffer_try_get` fast-path) with zero CPU round-trips.
   - Installs cleanly into `~/.local` without overwriting `dpkg`-managed `$PREFIX` packages.

## Quick Install (Prebuilt Release)

Install runtime packages in Termux:

```sh
pkg install x11-repo tur-repo -y
pkg install sway swaybg xwayland mesa mesa-demos vulkan-loader-generic vulkan-tools patchelf curl -y
```

Install PanVK ICD + X11 WSI symlinks:

```sh
tmp=$(mktemp) && curl -fsSL https://raw.githubusercontent.com/daz-9/termux-swayfx-panvk/v0.6.1-panvk4/scripts/install-panvk.sh -o "$tmp" && bash "$tmp" && rm -f "$tmp"
```

Install prebuilt SwayFX + SceneFX + patched wlroots into `~/.local`:

```sh
tmp=$(mktemp) && curl -fsSL https://raw.githubusercontent.com/daz-9/termux-swayfx-panvk/v0.6.1-panvk4/scripts/install-release.sh -o "$tmp" && bash "$tmp" --tag=v0.6.1-panvk4 && rm -f "$tmp"
```

## Build Locally on Termux

```sh
git clone https://github.com/daz-9/termux-swayfx-panvk
cd termux-swayfx-panvk
./scripts/build-local.sh
```

## Usage

```sh
# Check Vulkan (PanVK) + OpenGL (Zink)
gpu --check

# Run SwayFX on Termux:GUI with Android Native EGL + zero-copy AHardwareBuffer
mkdir -p ~/.local/lib/android-egl
ln -sf /system/lib64/libEGL.so ~/.local/lib/android-egl/libEGL.so.1
ln -sf /system/lib64/libGLESv2.so ~/.local/lib/android-egl/libGLESv2.so.2
WLR_BACKENDS=tgui WLR_RENDERER=gles2 WLR_GLES2_NO_DMABUF=1 \
  SWAYFX_NATIVE_EGL=1 \
  SWAYFX_ORIG_LD_LIBRARY_PATH="${LD_LIBRARY_PATH-__UNSET__}" \
  LD_LIBRARY_PATH="$HOME/.local/lib/android-egl${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}" \
  ~/.local/bin/swayfx -c ~/.config/swayfx/config

# Run SwayFX on Termux:X11 with Zink/PanVK GLES2 (fallback)
WLR_BACKENDS=x11 WLR_RENDERER=gles2 WLR_GLES2_NO_DMABUF=1 \
  GALLIUM_DRIVER=zink \
  VK_DRIVER_FILES="$PREFIX/share/vulkan/icd.d/panfrost_icd.aarch64.json" \
  ~/.local/bin/swayfx -c ~/.config/swayfx/config
```

## Layout

```text
termux-swayfx-panvk/
├── bin/
│   ├── gpu                            # PanVK + Zink launcher (--check, --virgl)
│   └── virgl-angle                    # Legacy VirGL ANGLE helper for gpu --virgl
├── scripts/
│   ├── install-panvk.sh               # PanVK ICD + panvk-wsi symlinks + patchelf
│   ├── install-release.sh             # Downloads verified GitHub Release tarball -> ~/.local
│   ├── build-local.sh                 # On-device Termux source build
│   └── ci/fetch-termux-sysroot.py     # Termux aarch64 sysroot fetcher for GitHub Actions
├── patches/
│   ├── wlroots/                       # Termux 0001..0005 + termuxgui-src + 0007-gles2-data-ptr-zink.patch + 0008-android-native-egl-ahb.patch
│   ├── scenefx/                       # 0001-fx-renderer-data-ptr-zink.patch + 0002-android-native-egl-ahb.patch
│   └── swayfx/                        # 0001-termux-compat.patch
└── .github/workflows/build-release.yml
```
