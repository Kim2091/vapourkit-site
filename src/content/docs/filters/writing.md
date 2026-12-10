---
title: Write Custom Filters
description: Author your own VapourSynth filters for use inside Vapourkit.
---

A Vapourkit filter is a snippet of VapourSynth Python that transforms `clip` into a new `clip`. The filter runs inside Vapourkit's processing pipeline alongside AI upscaling.

## Minimum example

```python
# Inside a filter, `clip` is the input and you reassign it to apply changes.
clip = core.std.Crop(clip, left=4, right=4, top=0, bottom=0)
```

## Available APIs

Anything `core.*` from VapourSynth and any plugin loaded by Vapourkit is fair game. Loaded plugins include `vszip`, `vs-mlrt`, `vs-jetpack`, packages installed from the [PyPI filter repository](/guides/plugins-and-avisynth#pypi-filter-repository), bridged legacy API 3 plugins, and many others. See the existing [Filter Reference](/filters/reference) for examples of plugin usage. The loaded set depends on the platform: Windows includes the complete bundled catalog, while Linux includes only plugins verified by its PyPI-based setup. A custom filter that imports an unavailable module or native plugin will fail when previewed or processed.

Custom filters that call `vk_backend()` to run a model follow the GPU chosen in **Settings → Engine & GPU → GPU Device**, like the rest of the app.

On Windows, custom filters can also call imported 64-bit C++ AviSynth plugins using the built-in `vk_avs_load()` and `vk_avs_call()` helpers — see [Plugins & AviSynth](/guides/plugins-and-avisynth#avisynth-plugins-windows-only).

## Filter metadata

When you save a filter as a template, Vapourkit serializes it to `.vkfilter` (TOML) with these fields:

- `name`: display name in the UI
- `category`: one name or a list of names, used for grouping in the filter picker
- `code`: the Python snippet
- `description`: short summary shown on hover
- `[variables.<name>]` tables: optional settings, shown as controls in the app
- `[metadata]` block: timestamps and bookkeeping

## Settings as sliders and dropdowns

Write `{{name}}` in the code where a value should go, and declare it in a `[variables.name]` table with a `type`, a `default`, and a `label`. Add `min`, `max`, and `step` to show a number as a slider, or `options` to show a dropdown:

```toml
code = """
clip = core.cas.CAS(clip, sharpness={{sharpness}}, planes=0)"""

[variables.sharpness]
type = "number"
default = 0.5
label = "Sharpness"
min = 0
max = 1
step = 0.05
```

See [File Formats](/reference/file-formats#settings) for every field.

## Sharing

Filter templates live in `data/config/filter-templates/` by default. On Linux this is under the AppImage's external application-data directory, not inside the read-only AppImage. You can email or paste templates — they are plain text TOML — but the recipient still needs every referenced plugin and Python module installed on their platform.
