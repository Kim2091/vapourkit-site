---
title: Add Filters
description: Add ready-made filters to your processing pipeline.
---

Vapourkit lets you chain VapourSynth filters before and after the AI upscaling step, and write your own.

## Adding a filter

1. In the **Filters** panel, click **Add** and choose **VS Filter**.
2. Pick a filter from the catalog, or choose **Custom/New Filter** to write your own VapourSynth code.
3. Adjust its settings. Most built-in filters show their settings as sliders and dropdowns.
4. Enable or disable individual steps, and reorder them using the drag handles.

Filters are applied in the order shown, top to bottom, during processing.

## Filter settings on the 0-255 scale

Brightness and level settings in **Levels**, **Clamp Values**, **Convolution** (bias), and **Tweak** (brightness) take their values on the familiar 0-255 scale, whatever the clip's bit depth. Vapourkit converts them the same way VapourSynth converts an 8-bit picture, so Levels 16/235 gives the same result on a 16-bit clip as on the 8-bit original.

The thresholds of **Binarize Mask**, **Difference Mask**, and the edge masks (**Sobel**, **Prewitt**, **Scharr**, **Farid**, **Frey-Chen**, **FDoG**, and **Ridge**) are on 0-255 too, and **CLAHE**'s contrast limit is on the 8-bit scale.

## Update a step to the current filter

Steps already in a workflow, a profile, or the queue keep their own copy of the filter, so they behave as before. When the filter has changed since the step was added, the step says so when you open it, and **Update step** brings it to the current version.

Before it changes anything, it lists what happens to each setting. For example, old 16-bit values in Levels, Clamp Values, Convolution, and Tweak are divided by 256, which gives the same picture. A setting still at the old default takes the new default; the rest carry over.

## Creating a filter template

Once you've written a filter you want to reuse:

1. Write the custom VapourSynth code in a filter.
2. Click **Save as Template**.
3. Name your template and optionally add a description.
4. Reuse the template in future projects.

Templates are stored as `.vkfilter` files. See [File Formats](/reference/file-formats).

## Pre-made filters

Vapourkit ships with **160+ pre-made filters on Windows**, covering antialiasing, denoising, sharpening, color correction, deinterlacing, and more. Linux exposes a curated subset whose Python and native dependencies are verified by Linux setup. See the [Filter Reference](/filters/reference) for the full catalog and [Platform Support](/filters/platform-support) for the platform split, then use the app's filter picker to see what is available on your platform.

For more filters, click **Get More Filters** in the filter picker to install VapourSynth packages from PyPI. See [Plugins & AviSynth](/guides/plugins-and-avisynth).

## Linux filters

Linux does not install arbitrary third-party native plugins or Windows-only Hybrid scripts. A custom filter can use any API provided by the Linux setup, but it will fail during preview or processing if it imports a package or plugin that is not installed. See [Write Custom Filters](/filters/writing) for platform-specific guidance.

## Writing your own

For details on filter authoring, see [Write Custom Filters](/filters/writing).
