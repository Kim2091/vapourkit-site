---
title: Choose a Model
description: Choose an AI model that fits your video.
---

Vapourkit ships several model families. Choose one based on the kind of video you are processing; the exact filenames and metadata are maintained in the desktop repository's bundled model configuration.

## Video models (VSR)

Temporally aware models for video. They use neighbouring frames to improve stability over time.

- **AniRestore TFDAT** - LQ anime or cartoons, including dot crawl and rainbowing
- **AniRemaster TSPAN** - classic anime
- **AnimeUpV2 TSPAN** - low-quality anime
- **bndl animefilm v3** - anime film, uses 9 neighbouring frames

## Image-based models

Frame-by-frame models. They work on video but may show shimmer or flicker on fine detail.

- **AnimeJaNai HD V3** - modern anime
- **AnimeJaNai HD V3 Sharp 1** - modern, higher-detail anime
- **AnimeJaNai SD V1** - classic high-quality anime
- **AnimeJaNai V2** - modern anime
- **AniSD AC SPAN** - classic high-quality SD anime
- **AniSD DC SPAN** - classic low-quality SD anime
- **AnimeSharpV4 Fast** - low-quality anime
- **bndl animefilm v1.5** - low-quality SD anime

The model picker shows the full model name, scale, precision, and display tag where available.

## More models from the catalog

**Settings → Models** lists more models made for this release, such as AnimeJaNai HD V3.1 Balanced and Performance. Turn on **Show experimental models** to also see models still being checked on different GPUs.

Before anything is downloaded, Vapourkit shows the model's creator, source, linked licence, download size, and file hashes, and asks you to accept. Downloads are checked against those hashes. Installing a model keeps your existing models and saved workflows. The catalog only installs models; it never replaces FFmpeg, Python, filters, or other parts of Vapourkit.

## Backend compatibility

The included ONNX models can be used with the backend available for your platform:

| Backend | Platform | Model behavior |
| --- | --- | --- |
| TensorRT | Windows and Linux NVIDIA systems | Builds a GPU-specific engine once; it covers a range of resolutions, and later runs reuse it. |
| DirectML | Windows | Runs the ONNX model directly on a DirectX 12 GPU. |
| NCNN Vulkan | Windows and Linux | Runs the ONNX model directly through Vulkan. |
| MIGraphX | Windows and Linux AMD systems | Compiles the model for each new resolution on first use; later runs reuse it. |

On Linux, several of the bundled models cannot be loaded by NCNN Vulkan, which is one reason NVIDIA systems use TensorRT by default there.

The model, output resolution, precision, and inference stream count all affect memory use. The 6 GB VRAM recommendation is a starting point rather than a guarantee. Models run with 1 stream by default; if a model runs out of memory, keep streams at 1 or process at a lower resolution. TensorRT engines are tied to the GPU and software environment that built them.

### Frame sizes

Some models need the width and height in multiples of a fixed number. The bundled bndl animefilm models, for example, need multiples of 16. Vapourkit knows this for the models it ships: it pads the frame up (1080 to 1088, say) with the picture mirrored at its edge, runs the model, and crops the result back. This works the same on every backend.

## Model support

Vapourkit supports models accepted by `vs-mlrt`, subject to the selected backend's requirements. See the [vs-mlrt wiki](https://github.com/AmusementClub/vs-mlrt/wiki) for model-specific details.

For licensing information, see [Model Licensing](/models/licensing). Check the license of any model before redistributing it.

## Where models live

At runtime, bundled and imported models are stored in `data/models/` under Vapourkit's application data directory. On Linux, the default data directory is under `~/.config/vapourkit-gui/data/`.

For bringing your own model, see [Use Your Own Model](/models/custom-onnx).
