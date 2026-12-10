---
title: Use Your Own Model
description: Import your own ONNX model into Vapourkit.
---

Open the model picker (in the **Filters** panel, click **Add**, then **AI Model**) and click **Import Model** to add an ONNX model:

1. Choose the `.onnx` file. Models whose weights sit in separate files next to the `.onnx` are imported with those files.
2. Enter the model name shown in the model picker, and optionally a display tag.
3. Select the model type: **Image** or **VSR**.
4. Choose the precision and, for TensorRT, the shape mode: **Dynamic** covers a range of resolutions with one engine, **Static** builds for one fixed resolution.
5. Click **Import Model**.

Imported models are stored in Vapourkit's `data/models/` directory and appear in the model picker after import.

## Backend behavior

| Backend | Platform | Build behavior | Input file |
| --- | --- | --- | --- |
| TensorRT | Windows and Linux NVIDIA systems | Compiles a GPU-specific `.engine`; the build may take several minutes. | ONNX source is retained for rebuilding. |
| DirectML | Windows | No engine build. | ONNX file directly. |
| NCNN Vulkan | Windows and Linux | No engine build. | ONNX file directly. |
| MIGraphX | Windows and Linux AMD systems | No build at import; the first render at a new resolution compiles the model for that size. | ONNX file directly. |

On Linux, TensorRT also requires a compatible NVIDIA CUDA/TensorRT stack on the host.

TensorRT engine files are tied to the GPU and driver environment that built them. Keep the original ONNX file if you may need to rebuild the engine or use the model with another backend.

## TensorRT engines

- **Built once, checked before use.** Processing waits until each TensorRT model is built. A newly built engine is tested with real frames before it replaces the working one. If the new build fails, the old engine is kept.
- **Resolution range.** A dynamic engine serves every resolution inside its range. A video outside the range says which range the engine covers and asks for a rebuild.
- **Clear errors.** When a build fails, the import dialog leads with one sentence about the cause where the log shows it, and keeps the full log behind **Details**. A failed or cancelled import removes the copy of the model it made.
- **Engine names.** Building at a different precision than the file name says adds the precision to the engine name, for example `model_fp32_fp16.engine`, so builds of the same file at different precisions do not overwrite each other.
- **BF16.** BF16 builds keep the parts of temporal models that are sensitive to precision in FP32, which reduces line wobble. If you built BF16 engines with an earlier version, rebuild them to get this fix.

## Frame sizes

Some models only work when the width and height are multiples of a fixed number. A model imported from one of the bundled models keeps that rule, and Vapourkit pads the frame with a mirrored edge and crops the result back. A model without the rule that gets a size it cannot handle says so in plain words, with an example of a size that works.

## Supported architectures

Vapourkit supports model architectures accepted by `vs-mlrt`, subject to the selected backend. See the [vs-mlrt model documentation](https://github.com/AmusementClub/vs-mlrt/wiki).

## Finding models

[OpenModelDB](https://openmodeldb.info/) is a community catalog of image and video restoration models. Vapourkit also offers a small catalog of extra models in **Settings → Models**. See [Choose a Model](/models/included#more-models-from-the-catalog).

## Licensing

Check the license of any model you import. See [Model Licensing](/models/licensing) for the licenses of Vapourkit's bundled models.
