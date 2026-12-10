---
title: Linux Setup & Troubleshooting
description: Install, configure, and diagnose the Vapourkit Linux AppImage.
---

Vapourkit's Linux build is an x86_64 AppImage. The AppImage contains the desktop application, and first-run setup downloads its own Python and FFmpeg.

## Before first launch

Install the Vulkan loader and a working GPU driver through your distribution's package manager, such as Mesa's Vulkan driver on supported AMD/Intel hardware or NVIDIA's proprietary driver.

You do not need to install Python or FFmpeg. Setup downloads its own Python (with [uv](https://github.com/astral-sh/uv)) and a pinned FFmpeg build into the data folder. Only if the Python download fails does it fall back to your distribution's Python 3.12, 3.13, or 3.14, which then needs its `venv` package.

Vapourkit creates its own virtual environment and does not install Python packages globally or require `sudo`.

## Launching the AppImage

Make the file executable and launch it:

```bash
chmod +x Vapourkit-*.AppImage
./Vapourkit-*.AppImage
```

If FUSE is unavailable, extract and run the AppImage in place:

```bash
APPIMAGE_EXTRACT_AND_RUN=1 ./Vapourkit-*.AppImage
```

The stable Linux build will be published through Ko-fi when it is released. Until then, Linux AppImages are available from the [nightly releases](https://github.com/Kim2091/vapourkit-nightly/releases).

Replacing the AppImage with a newer build keeps your data, settings, queue, models, and custom templates.

## Backend selection

- **TensorRT** is the default on NVIDIA systems. It requires a compatible CUDA/TensorRT stack.
- **NCNN Vulkan** is the default on AMD, Intel, and other GPUs, and an option on NVIDIA. It needs a working Vulkan runtime.
- **MIGraphX** is an option on AMD GPUs with ROCm and MIGraphX installed on the system (`migraphx-driver` on `PATH`, or under `$ROCM_PATH` or `/opt/rocm`).
- **DirectML** is Windows-only.

The backend picker shows only the options supported by the current installation. TensorRT builds an engine for each model once; it covers a range of resolutions, and later runs reuse it.

## Common setup errors

### Python download fails

Setup downloads its own Python. If that fails (for example, with no internet connection), it looks for Python 3.12, 3.13, or 3.14 on your system. Install a supported Python and its `venv` package with your distribution's package manager, make sure it is visible to the desktop session, then restart Vapourkit. Confirm the version with `python3 --version`.

### FFmpeg

Setup downloads FFmpeg into the data folder. Until that download is done, or on a machine with no build for it (ARM), Vapourkit uses `ffmpeg` and `ffprobe` from `PATH`. If neither is available, install FFmpeg with your distribution's package manager or let setup finish its download, then restart Vapourkit.

### Vulkan inference fails

Confirm that Vulkan is visible to the session launching Vapourkit. `vulkaninfo --summary` is useful diagnostic output when reporting an issue. Update the Vulkan components through your distribution's normal system-maintenance process, then restart Vapourkit.

### Video comparison is unavailable

Video Compare is optional on Linux. Install the `video-compare` command through your distribution's package manager or Linuxbrew, then restart Vapourkit. The AppImage finds the usual Linuxbrew locations even when launched from the desktop.

## Files and logs

Packaged Linux builds store application data under:

```text
~/.config/vapourkit-gui/data/
```

This contains the private Python environment, FFmpeg, models, settings, profiles, workflows, filter templates, and logs. The main log is `logs/main.log`. The exact base follows your XDG configuration if `XDG_CONFIG_HOME` is set.

When reporting a Linux issue, include your distribution and kernel, desktop session, GPU, the exact AppImage version, and relevant log output.
