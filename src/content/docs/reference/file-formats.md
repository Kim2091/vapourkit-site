---
title: File Formats
description: Vapourkit's profile, workflow, and filter files, and supported input and output video containers.
---

## `.vkfilter`

A single VapourSynth filter, saved as TOML.

```toml
name = "Unsharp Mask"
category = "Sharpening"
description = "Applies classic unsharp mask sharpening with adjustable strength"
code = """
from vsrgtools import unsharpen

strength = {{strength}}
clip = unsharpen(clip, strength=strength)"""

[variables.strength]
type = "number"
default = 1
label = "Strength"
min = 0
max = 5
step = 0.1
description = "Unsharp mask sharpening strength."

[metadata]
createdAt = "2026-01-31T00:00:00.000Z"
```

`category` can be one name or a list of names, such as `[ "Hybrid", "Deblocking" ]`.

### Settings

Each `[variables.<name>]` table declares a setting that replaces `{{<name>}}` in the code and appears as a control in the app:

- `type` - `"number"`, `"boolean"`, or `"string"`.
- `default` - the starting value.
- `label` and `description` - the name and help text shown in the app.
- `min`, `max`, and `step` - for a number, these make the setting a slider.
- `options` - a list of `{ value = ..., label = "..." }` choices, which makes the setting a dropdown.

For example:

```toml
[variables.uv]
type = "number"
default = 3
label = "Chroma Mode"
options = [ { value = 3, label = "QED Method (3)" }, { value = 2, label = "No Chroma Deblocking (2)" } ]
```

Vapourkit checks these declarations when it imports a filter.

## `.vkworkflow`

A complete processing pipeline saved as TOML. A workflow can include:

- enabled filters and their order, including AI model steps;
- the default inference backend and stream count;
- output format, processing format, and encoding settings, including Simple or Advanced mode and the typed FFmpeg arguments;
- which audio and subtitle tracks to keep, their order and settings, and added track files;
- the trim and colorimetry settings.

Use **Export** in the app's **Workflow** controls to save the current pipeline. Use **Open** to apply a workflow temporarily, or **Import** to add selected filters from a workflow to the current chain. See [Save & Reuse Settings](/guides/templates-workflows).

Workflow model references are portable names where possible, but the referenced model still needs to be installed on the loading machine. Added tracks must be local files; anything else is left out when the workflow is opened.

## `.vkprofile`

A single [profile](/guides/templates-workflows#profiles), saved as JSON. It holds the filter chain, the video encoding, the container, the processing format, the inference backend, and the stream count. Use **Manage profiles…** in the **Profile** menu to export and import profiles.

## Supported video formats

**Input:** MP4, M4V, MKV, AVI, MOV, WebM, FLV, WMV, MTS, M2TS, TS, MPG, MPEG, VOB

**Output containers:** MKV, MP4, MOV, AVI
