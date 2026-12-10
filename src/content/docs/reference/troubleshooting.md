---
title: Troubleshooting & FAQ
description: Common problems and how to fix them.
---

If something is not covered here, ask in the [Discord](https://discord.gg/uYKMn2hGwB) or open an issue on [GitHub](https://github.com/Kim2091/vapourkit/issues).

For Linux-specific setup and diagnostic steps, see [Linux Setup & Troubleshooting](/reference/linux).

## Setup fails

Restart Vapourkit and run setup again. The plugins-and-filters stage can also be retried later from the **Plugins** menu. If you continue without plugins, install them from that menu before using filters that depend on them.

On Linux, the only host prerequisite is a working Vulkan loader and GPU driver; setup downloads its own Python and FFmpeg. The AppImage is intended for x86_64 glibc-based distributions.

## Vapourkit opens the existing window instead of a new one

Vapourkit runs once per data folder. Starting it again while it is open brings the open window to the front, so two copies cannot overwrite each other's settings. Two portable copies in different folders can still run side by side.

## An update did not install

When an in-app update of the portable build fails, the previous version is put back and Vapourkit tells you. Files you keep beside `Vapourkit.exe` are left in place; if one has the same name as a file in the new build, it is kept beside it as "name (before update)". The update notice lists anything it moved or renamed.

## TensorRT errors

TensorRT is available only on NVIDIA GPUs. Confirm that the NVIDIA driver meets the current requirements, then try rebuilding the model for the current GPU. TensorRT engine files are tied to the GPU and environment that built them.

If a video's resolution is outside the range a model's engine was built for, Vapourkit says which range the engine covers. Rebuild the engine with a range that includes your video.

## DirectML is unavailable, slow, or refuses a model

DirectML is a Windows-only backend. It supports AMD, Intel, and NVIDIA GPUs with DirectX 12 support and does not require an engine build. On a supported NVIDIA system, TensorRT is usually faster.

When DirectML cannot run one of a model's operations, Vapourkit says so in a plain sentence above the full output. Try NCNN Vulkan, or TensorRT on NVIDIA.

## The model says the width and height must be multiples of a number

Some models only accept frame sizes that are multiples of a fixed number. Vapourkit pads the frame automatically for the models it ships. For other models, the message gives an example of a size that works: add a **Resize** or padding step before the model to reach it.

## NCNN Vulkan errors

NCNN Vulkan is available on Windows and Linux, but requires a working Vulkan loader and GPU driver. Update or reinstall the GPU driver's Vulkan components, then restart Vapourkit.

## The wrong GPU is used

On a computer with more than one GPU, some backends can pick the integrated GPU by default. Open **Settings → Engine & GPU** and choose the GPU in **GPU Device**. Every backend then uses it. If the chosen GPU is unplugged, every backend falls back to its default GPU until it is back.

## Out of memory or very slow renders

If processing fails with an out-of-memory error, or runs far slower than expected:

- Check **Concurrent Streams** in **Settings → Engine & GPU**. The default is 1. More streams need more VRAM, and when VRAM runs out renders get much slower. Settings saved before Vapourkit 2.2 keep their old stream count.
- Add a **Resize** filter before the model to lower the working resolution.
- Close other GPU-heavy applications.
- Try a different backend if your platform provides one.

To find out which step holds a render back, click **Measure** in the **Output** panel. See [Output, Encoding & Speed](/guides/basic-usage#find-what-slows-a-run-down).

## A filter gives a different result after updating

Steps already in a workflow, a profile, or the queue keep their own copy of the filter. If the filter has changed since, the step offers **Update step**, which lists what happens to each setting before anything changes. See [Add Filters](/guides/custom-filters#update-a-step-to-the-current-filter).

## AV1 files are larger or smaller than before

CPU AV1 now uses SVT-AV1-Essential, with its own speeds and defaults, and always writes 10-bit. The same quality value does not give the same file size as before. See [Output, Encoding & Speed](/guides/basic-usage#av1-on-the-cpu).

## Missing plugins

If filter previews fail with errors about missing VapourSynth functions, reinstall plugins from the **Plugins** menu and restart Vapourkit. You can also install more VapourSynth packages with **Get More Filters** in the filter picker; see [Plugins & AviSynth](/guides/plugins-and-avisynth).

## AviSynth plugin fails to import (Windows)

VapourSynth's `core.avs` layer supports **64-bit (x64) C++ AviSynth/AviSynth+ plugins** exporting `AvisynthPluginInit2` or `AvisynthPluginInit3`:

- **32-bit DLLs (`x86` / `Win32 error 193`)** and **AviSynth C plugins** (`avisynth_c_plugin_init` / no `AvisynthPluginInit2/3` entry point) cannot be loaded and are refused during import.
- If an older AviSynth filter fails on a 10-bit or 16-bit clip, pass `depth=8` to `vk_avs_call(clip, "FilterName", depth=8)`.

## Subtitles are missing from the output

- Picture subtitles (PGS, VobSub, DVB) cannot be cut, so they are left out when you edit the video in the track editor. An unedited video keeps them.
- MP4, MOV, and WebM cannot hold picture subtitles, so they are left out of those formats. Use MKV to keep them.

See [Cut and Edit with Tracks](/guides/tracks#tracks-on-an-edited-timeline).

## Video comparison is unavailable

The bundled comparison viewer is available on Windows. On Linux, install the optional `video-compare` command with your distribution's package manager or Linuxbrew, then restart Vapourkit. Comparison is not available for trimmed or edited timeline output.

## A filter is missing on Linux

Linux intentionally shows only the curated filter catalog whose dependencies are installed and verified by Vapourkit. Windows-only binaries, CUDA-only plugins, Hybrid scripts, and other unverified native dependencies are hidden rather than listed and allowed to fail. The complete catalog is still visible in the [Filter Reference](/filters/reference), but the app's filter picker is authoritative for Linux.
