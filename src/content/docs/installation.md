---
title: Installation
description: Download Vapourkit, run setup on first launch, and keep it up to date.
---

## Supported platforms

Vapourkit supports **Windows 10/11 (x64)** and **x86_64, glibc-based Linux distributions** that can run the AppImage.

The backend choices differ by platform and GPU:

| Platform | Backends |
| --- | --- |
| Windows | TensorRT (NVIDIA), DirectML (AMD/Intel/NVIDIA), NCNN Vulkan, MIGraphX (recent AMD GPUs) |
| Linux | NCNN Vulkan; TensorRT on NVIDIA; MIGraphX on AMD with ROCm installed |

DirectML is available on Windows only.

## Download

[**Windows download**](https://ko-fi.com/s/2e5ebd456d)

Linux AppImages are available from the [nightly releases page](https://github.com/Kim2091/vapourkit-nightly/releases). The AppImage provides the complete Vapourkit desktop application; the stable Linux build will move to Ko-fi when it is released.

## Windows

1. Download Vapourkit and extract the archive or run the installer.
2. Launch Vapourkit.
3. On first launch, click **Start Setup** when prompted.

Windows setup installs the managed runtime, bundled models, FFmpeg, Video Compare, and the VapourSynth plugins and filters required by the detected GPU. NVIDIA systems receive TensorRT, DirectML, and NCNN Vulkan. AMD systems receive DirectML, NCNN Vulkan, and MIGraphX. Intel and other GPUs receive DirectML and NCNN Vulkan.

## Linux

Before launching Vapourkit, install the Vulkan loader and a working GPU driver with your distribution's package manager. That is the only host prerequisite: setup downloads its own Python and FFmpeg.

Then:

1. Make the downloaded AppImage executable: `chmod +x Vapourkit-*.AppImage`.
2. Run it with `./Vapourkit-*.AppImage`.
3. Click **Start Setup** when prompted.

Linux setup downloads its own Python, creates a private Python environment, and installs VapourSynth, plugins, FFmpeg, and models under `~/.config/vapourkit-gui/data/`. It does not install Python packages globally or require `sudo`. If the Python download fails, setup falls back to your distribution's Python 3.12, 3.13, or 3.14, which then needs its `venv` package.

On Linux, NVIDIA GPUs use TensorRT by default, with NCNN Vulkan as an option. Every other GPU uses NCNN Vulkan by default, and AMD GPUs can also use MIGraphX when ROCm with MIGraphX is installed on the system. DirectML is not available on Linux. Side-by-side Video Compare is optional on Linux; install the `video-compare` command separately with your distribution's package manager or Linuxbrew if you want to use it.

If FUSE is unavailable, run the AppImage with `APPIMAGE_EXTRACT_AND_RUN=1 ./Vapourkit-*.AppImage`.

For Linux-specific diagnostics, see [Linux Setup & Troubleshooting](/reference/linux).

## FFmpeg

Setup downloads one pinned FFmpeg build on both Windows and Linux: FFmpeg 9.0 with the SVT-AV1-Essential AV1 encoder. It is checked against a known SHA-256 before it is unpacked, so every install gets exactly the same FFmpeg. It goes into the data folder's `ffmpeg/` folder, about 90 MB to download and 230 MB unpacked.

When you update from an older version, Vapourkit replaces the old FFmpeg in the background at the first launch. Renders keep using the old one until the new one is in place. If the download fails, the old one keeps working and the update is tried again at the next launch.

On Linux, until that download is done, or on a machine with no build for it (ARM), Vapourkit uses `ffmpeg` and `ffprobe` from `PATH`.

## Updating

Vapourkit tells you when a new version is available and can update itself:

- **Setup install (Windows):** click **Download Update**, then **Restart to update**. The installer runs and keeps your `data` folder. If you keep working instead, the update installs the next time you quit Vapourkit.
- **Portable build (Windows):** the update downloads, then **Restart to update** closes Vapourkit, replaces its files, and starts it again. Your `data` folder is kept. If the new version does not start, the old one is put back. Other files you keep beside `Vapourkit.exe`, such as a `models` or `output` folder, are left where they are.

Replacing the Linux AppImage with a newer build keeps your data, settings, queue, models, and custom templates.

Vapourkit runs once per data folder. Starting it again while it is open brings the open window to the front instead of starting a second copy. Two portable copies in different folders can still run side by side.

## System requirements

- **RAM:** 8 GB or more recommended.
- **Storage:** free space on the drive Vapourkit is installed to, for the application and its dependencies:
  - **NVIDIA:** 15 GB free to install; about 13 GB once installed.
  - **AMD, Intel, and other GPUs:** 10 GB free to install; about 7 GB once installed.
  - **25 GB recommended.** TensorRT engines you build with use add up to several GB.
  - Setup checks free space before it starts, and stops with a message rather than failing partway through.
- **GPU:** 6 GB VRAM or more recommended.
- **Linux host:** a working Vulkan loader and GPU driver. Setup brings its own Python and FFmpeg.
- **Windows TensorRT:** NVIDIA 16-series or newer with driver 580.x or newer.
- **Windows DirectML:** AMD, Intel, or NVIDIA GPU with DirectX 12 support.
- **Windows MIGraphX:** an AMD RX 6800-class (gfx1030) or RDNA3-or-newer GPU and a current AMD driver.
- **Linux NCNN Vulkan:** a working Vulkan loader and GPU driver.
- **Linux TensorRT:** NVIDIA GPU with a compatible CUDA/TensorRT installation.
- **Linux MIGraphX:** an AMD GPU with ROCm and MIGraphX installed on the system.

## Linux filter availability

Linux setup installs a curated catalog of verified filters rather than every filter shipped by the Windows build. The Linux catalog covers VapourSynth core filters, compatible `vsjetpack` filters, supported PyPI-backed filters, and the Deep Deinterlace filter with its CPU fallback.

Filters that depend on Windows-native binaries, CUDA-only plugins, Hybrid scripts, or other unverified native dependencies are hidden on Linux. The [Filter Reference](/filters/reference) lists the complete catalog, while [Platform Support](/filters/platform-support) explains the platform split; the app's filter picker is the authoritative list for the current platform.

## Next

- [Process Your First Video](/first-upscale) - load, choose, and process
- [Start Here](/introduction) - the simple Vapourkit workflow
