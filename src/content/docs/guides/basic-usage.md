---
title: Output, Encoding & Speed
description: Output and encoding options, test runs, backend and GPU choice, and finding what slows a run down.
---

This page explains the controls around the main three-step workflow. For the shortest path, start with [Process Your First Video](/first-upscale).

## Configure output

In the **Output** panel, choose the format (MKV, MP4, MOV, or AVI) and click **Save to** to pick the output file.

Encoding has two modes:

- **Simple** shows the codec, encoder, speed, quality or bitrate, pixel format, keyframes, audio, and codec-specific settings.
- **Advanced** lets you type the FFmpeg arguments yourself. It starts from what the Simple controls make.

Switching between Simple and Advanced replaces the arguments typed in Advanced with the ones the Simple controls make. Copy your arguments before switching if you want to keep them, or save them in a [profile](/guides/templates-workflows#profiles).

Some combinations cannot work, such as AV1 video, or FLAC or Opus audio, in MOV. Vapourkit turns **Start processing** off and gives the reason under **Format**. Choosing AV1 while the format is MOV switches it to MP4.

### AV1 on the CPU

CPU AV1 uses the SVT-AV1-Essential encoder in Vapourkit's FFmpeg:

- The speeds are **Faster**, **Fast**, **Medium** (the default), **Slow**, and **Slower**.
- Quality is a CRF from 1 to 70, in quarter steps.
- The output is always 10-bit. 8-bit video is converted on the way in, and the pixel format menu is locked to YUV 4:2:0 10-Bit while CPU AV1 is chosen.

Settings, profiles, and workflows saved with the old numbered presets (0 to 12) get the nearest speed: 0 to 3 become Slower, 4 Slow, 5 Medium, 6 and 7 Fast, and 8 and up Faster. The same CRF does not give the same file size as before.

## Audio and subtitles

The **Audio & subtitles** panel lists the video's tracks. Choose which ones to keep, change their order, set how audio is encoded, add tracks from other files, or burn a subtitle into the picture. See [Cut and Edit with Tracks](/guides/tracks#audio-and-subtitles).

## Test before a long run

- **Validate** processes the first 5 seconds of the current workflow, so you find errors before a long render.
- **Inspect** shows the real output of each step inside the app, at full resolution, one step at a time.
- **Open in vs-view** opens the current script in vs-view, a separate window for checking it frame by frame. This button used to be called Preview.

## Find what slows a run down

The **Output** panel has two speed tools:

- **Benchmark** runs the workflow and throws the output away, so you see the processing speed only.
- **Measure** runs 60, 150, or 300 frames from the playhead and shows which step holds the run back. Nothing is written.

Measure gives one line that says what the limit is: the GPU, a model, a filter that works one frame at a time, the CPU, or the encoder. Below it, each step shows how busy it was. Turn on **Include encoder** to send the frames through your video encoder settings too. With an NVIDIA GPU, Measure also reads GPU use, VRAM, and the video encoder, and **Time models alone** can time each TensorRT model by itself afterwards. You can copy the report as text or save it as JSON.

## Choose an inference backend and GPU

The backend menu only shows options supported by your operating system and GPU. Most people can leave it on the default:

- Windows: TensorRT on NVIDIA, DirectML on AMD, Intel, and NVIDIA, NCNN Vulkan, and MIGraphX on recent AMD GPUs.
- Linux: TensorRT on NVIDIA, NCNN Vulkan, and MIGraphX on AMD with ROCm installed.

On a computer with more than one GPU, such as a laptop with integrated graphics, open **Settings → Engine & GPU** and pick the GPU in **GPU Device**. Every backend then uses that GPU. **Automatic**, the default, lets each backend take its own default GPU. If a backend cannot run on the chosen GPU (TensorRT on an AMD GPU, for example), Settings says so and that backend keeps its default GPU.

**Concurrent Streams** in the same place sets how many frames a model works on at once. The default is 1. A second stream can speed up small models, but it needs a second copy of the model's memory, and when VRAM runs out renders get much slower. Settings saved before Vapourkit 2.2 keep their stream count; set it to 1 to switch.

See [How Vapourkit Works](/how-it-works) if you want to understand the differences between backends.

## Compare the result

After processing finishes:

- **Compare** launches the side-by-side viewer with the source and output aligned frame by frame.
- **Open Folder** opens the output directory.

On Linux, the comparison viewer is optional and must be installed separately as the `video-compare` command. See [Linux Setup & Troubleshooting](/reference/linux).

Linux shows the curated filter catalog installed and verified for Linux. If a workflow contains a filter that depends on a Windows-only binary or unavailable native plugin, replace it with a filter shown in the Linux filter picker.
