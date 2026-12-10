---
title: How Vapourkit Works
description: Vapourkit's pipeline, filters, models, and backends explained.
---

The mental model behind Vapourkit, end to end. Read this after [Process Your First Video](/first-upscale) if you want to understand what happens under the hood.

## VapourSynth

[VapourSynth](https://www.vapoursynth.com/) **R82** is the Python-based frame server and video processing framework behind Vapourkit. Every operation Vapourkit performs - decoding, filtering, AI upscaling (`vs-mlrt` 17.1.1), format conversion - is expressed in a VapourSynth graph and driven by a Python script (`.vpy`). Legacy API 3 plugins are automatically wrapped by Vapourkit's built-in API 3 compatibility bridge, and on Windows 64-bit C++ AviSynth plugins run via `core.avs`.

Vapourkit composes that script for you. When you press **Start processing**, the app creates a temporary `.vpy` file from its processing template and hands it to the installed VapourSynth runtime. The UI is a frontend over that script.

## The processing pipeline

Each run is a single ordered chain:

```
input video -> colorimetry setup -> filter 1 -> filter 2 -> ... -> burned-in subtitles -> encode -> output
```

- **Source decoding** uses BestSource on the input file.
- **Colorimetry** is applied before the filter chain according to the output settings.
- **The AI model is a filter.** It can run before or after other filters, in whatever order you set in the filter panel. You can also disable the model and run a filter-only pipeline. Two models in a row pass the picture between them in RGB, without a round trip through YUV.
- **Burned-in subtitles** are drawn on the finished frame, after every step, so they stay sharp.
- **Edited timelines.** With the [track editor](/guides/tracks), each clip runs either the shared Default chain or its own Custom chain, and the clips are joined before encoding.
- **Encoding** happens after the chain completes; the final clip is converted to the selected format and written to the chosen container. See [File Formats](/reference/file-formats).

## Backends by operating system

Vapourkit supports four inference backends. The backend picker only shows options supported by the current platform and GPU.

| Platform | GPU | Available backends | Default |
| --- | --- | --- | --- |
| Windows | NVIDIA | TensorRT, DirectML, NCNN Vulkan | TensorRT |
| Windows | AMD | DirectML, NCNN Vulkan, MIGraphX | DirectML |
| Windows | Intel and others | DirectML, NCNN Vulkan | DirectML |
| Linux | NVIDIA | TensorRT, NCNN Vulkan | TensorRT |
| Linux | AMD | NCNN Vulkan, MIGraphX | NCNN Vulkan |
| Linux | Intel and others | NCNN Vulkan | NCNN Vulkan |

DirectML is Windows-only.

- **TensorRT (TRT)** is NVIDIA's optimizing inference runtime. Models are compiled into `.engine` files targeted to the GPU. The first build can take several minutes, but inference is usually fastest afterward. An engine covers a range of resolutions by default, so one build serves every video inside that range; a video outside it names the range and asks for a rebuild. A fixed single-resolution engine is still an option in the build dialog. TensorRT is available on Windows and Linux.
- **DirectML (DML)** is a Windows-native ONNX Runtime backend. It runs ONNX models directly on AMD, Intel, and NVIDIA GPUs with DirectX 12 support, without an engine build step.
- **NCNN Vulkan** runs ONNX models directly through Vulkan. It is available on Windows and Linux and requires a working Vulkan loader and GPU driver. It is the Linux default on AMD, Intel, and other GPUs.
- **MIGraphX** is AMD's inference runtime. On Windows it needs an RX 6800-class (gfx1030) or RDNA3-or-newer GPU; on Linux it needs ROCm with MIGraphX installed on the system. The first render at a new resolution compiles the model for that size, and later renders reuse it. Models with a 5-D input (some multi-frame video models) are not supported.

On a computer with more than one GPU, **Settings → Engine & GPU → GPU Device** picks the GPU that every backend uses. See [Output, Encoding & Speed](/guides/basic-usage#choose-an-inference-backend-and-gpu).

## Models: VSR vs image-based

Vapourkit ships two kinds of AI upscaling model.

- **VSR (Video Super-Resolution) models** are temporally aware: each output frame uses several neighbouring source frames, which improves stability over time.
- **Image-based models** process each frame independently. They still work on video, but can show frame-to-frame shimmer or flicker on fine detail.

For the bundled model list, see [Choose a Model](/models/included). For importing your own, see [Use Your Own Model](/models/custom-onnx).

## Filters

A filter in Vapourkit is a small piece of VapourSynth Python with a simple contract: it receives a variable named `clip` and reassigns `clip` to its output.

```python
# CAS Sharpen.vkfilter
clip = core.cas.CAS(clip, sharpness={{sharpness}}, planes=([0, 1, 2] if {{all_planes}} else 0))
```

Filters are persisted as [`.vkfilter`](/reference/file-formats) files - TOML wrappers with a name, category, description, code block, and optional settings. A setting such as `{{sharpness}}` in the code becomes a slider, dropdown, or checkbox in the app. You can mix filters freely, reorder them, or [write your own](/filters/writing).

## Templates, profiles, and workflows

Three save formats serve different scopes:

- **Filter templates (`.vkfilter`)** - one filter saved for reuse.
- **Profiles** - the chain and output settings, switched from the title bar. Kept in `profiles.json` and shared as `.vkprofile` files.
- **Workflows (`.vkworkflow`)** - the complete pipeline, including enabled filters, the selected model, output settings, the trim, and track choices.

See [Save & Reuse Settings](/guides/templates-workflows) for how to use each one.

## Single video vs queue

Both flows build and run the same kind of pipeline. The difference is when the configuration is captured:

- **Single video** uses the filters, model, and settings currently selected in the UI.
- **Queue** stores a workflow snapshot for each item when it is added. Editing the UI afterwards does not change that queued item. See [Process Multiple Videos](/guides/batch-processing).

## Next

- [Add Filters](/guides/custom-filters) - change the processing result
- [Save & Reuse Settings](/guides/templates-workflows) - repeat a setup
- [Process Multiple Videos](/guides/batch-processing) - use the queue
- [Filter Reference](/filters/reference) - every bundled filter
