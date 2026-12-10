---
title: Filter Reference
description: Complete reference of bundled VapourSynth filters in Vapourkit.
---

> Auto-generated from `.vkfilter` files in the Vapourkit repo. Do not hand-edit — re-run `npm run gen:filters`.

> This page contains the complete Windows catalog. Linux exposes a curated subset whose Python and native dependencies are verified by Linux setup. Filters that require Windows-native binaries, CUDA-only plugins, Hybrid scripts, or other unverified native dependencies are hidden from the Linux filter picker. See [Platform Support](/filters/platform-support) for details.

**160 filters** across 34 categories.

## Categories

- [Anti-Aliasing](#anti-aliasing)
- [Blurring](#blurring)
- [Chroma](#chroma)
- [Cleaning](#cleaning)
- [Color Modification](#color-modification)
- [Comparison](#comparison)
- [Compositing](#compositing)
- [Debanding](#debanding)
- [Deblocking](#deblocking)
- [Dehalo](#dehalo)
- [Deinterlacing](#deinterlacing)
- [Denoising](#denoising)
- [Effects](#effects)
- [Frame Interpolation](#frame-interpolation)
- [Frame Manipulation](#frame-manipulation)
- [Frame Rate](#frame-rate)
- [Frame Recovery](#frame-recovery)
- [Grain](#grain)
- [Hybrid](#hybrid)
- [Limiting](#limiting)
- [Lines](#lines)
- [Masking](#masking)
- [Overlays](#overlays)
- [Padding/Cropping](#padding-cropping)
- [Resizing](#resizing)
- [Restoration](#restoration)
- [Sharpening](#sharpening)
- [Stabilization](#stabilization)
- [Telecine](#telecine)
- [Temporal Smoothing](#temporal-smoothing)
- [Tiling](#tiling)
- [Transform](#transform)
- [Unresize](#unresize)
- [Utility](#utility)

## Anti-Aliasing

### AA EEDI3 

Anti-aliasing using EEDI3 edge-directed interpolation

<details>
<summary>Show code</summary>

```python
# Anti-aliasing using EEDI3 (via vs-jetpack)
# Full Docs: https://jaded-encoding-thaumaturgy.github.io/vs-jetpack/api/vsaa/deinterlacers/#vsaa.deinterlacers.EEDI3

from vsaa import EEDI3

# Apply anti-aliasing in both directions using EEDI3
clip = EEDI3().antialias(clip)
```

</details>

### AA SangNom 

Single field anti-aliasing using SangNom edge-directed interpolation

<details>
<summary>Show code</summary>

```python
# Anti-aliasing using SangNom (via vs-jetpack)
# Full Docs: https://jaded-encoding-thaumaturgy.github.io/vs-jetpack/api/vsaa/deinterlacers/#vsaa.deinterlacers.SangNom

from vsaa import SangNom

# Anti-aliasing strength (0-128 for 8-bit)
aa_strength = {{aa_strength}}

# Apply anti-aliasing in both directions using SangNom
clip = SangNom(aa=aa_strength).antialias(clip)
```

</details>

### DAA Anti-Aliasing 

Anti-aliasing with contra-sharpening by Didée, averages two independent interpolations

<details>
<summary>Show code</summary>

```python
# Didée's anti-aliasing with contra-sharpening
# From hybrid_filters/antiAliasing.py
import sys
sys.path.insert(0, r'hybrid_filters')
from antiAliasing import daa

clip = daa(clip)
```

</details>


## Blurring

### Bilateral 

Edge-preserving and noise-reducing smoothing using bilateral filter

<details>
<summary>Show code</summary>

```python
# Full Docs: https://jaded-encoding-thaumaturgy.github.io/vs-jetpack/api/vsrgtools/blur/#vsrgtools.blur.bilateral

from vsrgtools import bilateral

# Spatial sigma (controls spatial smoothing extent)
sigmaS = {{sigmaS}}
# Range sigma (controls sensitivity to intensity differences)
sigmaR = {{sigmaR}}

clip = bilateral(clip, sigmaS=sigmaS, sigmaR=sigmaR)
```

</details>

### Box Blur 

Applies a box blur to the clip

<details>
<summary>Show code</summary>

```python
# Full Docs: https://jaded-encoding-thaumaturgy.github.io/vs-jetpack/api/vsrgtools/blur/#vsrgtools.blur.box_blur

from vsrgtools import box_blur

radius = {{radius}}
passes = {{passes}}

clip = box_blur(clip, radius=radius, passes=passes)
```

</details>

### Gauss Blur 

Blurs the clip with a Gaussian Blur.

<details>
<summary>Show code</summary>

```python
# Full Docs: https://jaded-encoding-thaumaturgy.github.io/vs-jetpack/api/vsrgtools/blur/?h=gauss_bl#vsrgtools.blur.gauss_blur

import vsrgtools
clip = vsrgtools.gauss_blur(clip, sigma={{sigma}})
```

</details>

### Guided Filter 

Edge-preserving guided filter for smoothing while maintaining edges

<details>
<summary>Show code</summary>

```python
# Full Docs: https://jaded-encoding-thaumaturgy.github.io/vs-jetpack/api/vsrgtools/blur/#vsrgtools.blur.guided_filter

from vsrgtools import guided_filter
from vstools import depth

# Apply edge-preserving guided filter
radius = {{radius}}
thr = {{thr}}  # Regularisation (epsilon); guided_filter divides it by 256, and its default is 1/3

# guided_filter refuses an integer clip outright, and every source the app
# hands a filter is integer, so convert around it and hand back the depth
# that arrived — the same shape the descale templates use.
src_depth = clip.format.bits_per_sample
clip = guided_filter(depth(clip, 32), radius=radius, thr=thr)
clip = depth(clip, src_depth)
```

</details>

### Median Blur 

Applies median blur for noise reduction and artifact removal

<details>
<summary>Show code</summary>

```python
# Full Docs: https://jaded-encoding-thaumaturgy.github.io/vs-jetpack/api/vsrgtools/blur/

from vsrgtools import median_blur

# Apply median blur for noise reduction
radius = {{radius}}
clip = median_blur(clip, radius=radius)
```

</details>


## Chroma

### Fix Chroma Bleeding 

Fixes chroma bleeding artifacts with adjustable strength and blur options

<details>
<summary>Show code</summary>

```python
# Fix chroma bleeding artifacts
# From hybrid_filters/chromaBleeding.py
import sys
sys.path.insert(0, r'hybrid_filters')
from chromaBleeding import FixChromaBleedingMod

clip = FixChromaBleedingMod(clip, cx={{cx}}, cy={{cy}}, thr={{thr}}, strength={{strength}}, blur={{blur}})
```

</details>


## Cleaning

### Deblock 

Removes blocking artifacts caused by video compression

<details>
<summary>Show code</summary>

```python
# Remove blocking artifacts from compression
# Full Docs: https://jaded-encoding-thaumaturgy.github.io/vs-jetpack/api/vsdenoise/deblock/

from vsdenoise import deblock_qed

quant = {{quant}}  # Quantizer strength (higher = stronger deblocking)
alpha = {{alpha}}  # Alpha parameter for deblocking
beta = {{beta}}  # Beta parameter for deblocking

clip = deblock_qed(clip, quant=(quant, quant), alpha=(alpha, alpha), beta=(beta, beta))
```

</details>

### DeSpot 

Removes temporal spots and artifacts using motion-compensated cleaning

<details>
<summary>Show code</summary>

```python
# Remove temporal spots and artifacts using motion compensation
# From hybrid_filters/artifacts.py
import sys
sys.path.insert(0, r'hybrid_filters')
from artifacts import DeSpot

clip = DeSpot(clip)
```

</details>

### Killer Spots 

Removes spots from primitive videos using motion compensation

<details>
<summary>Show code</summary>

```python
# Aggressive spot removal for primitive videos
# From hybrid_filters/killerspots.py
import sys
sys.path.insert(0, r'hybrid_filters')
from killerspots import KillerSpots

clip = KillerSpots(clip, limit={{limit}}, advanced={{advanced}})
```

</details>

### LUTDeCrawl 

Removes dot crawl artifacts from video

<details>
<summary>Show code</summary>

```python
# Remove dot crawl artifacts
# From hybrid_filters/decrawl.py
import sys
sys.path.insert(0, r'hybrid_filters')
from decrawl import LUTDeCrawl
from vstools import depth

# LUTDeCrawl only accepts 8-10 bit YUV, but the pipeline always hands filter
# steps 16-bit YUV. 10 rather than 8: the round trip quantises the whole
# picture, not just the dot crawl being removed, so it is worth taking the
# most the filter will accept.
src_depth = clip.format.bits_per_sample
clip = LUTDeCrawl(depth(clip, 10), ythresh={{ythresh}}, cthresh={{cthresh}}, maxdiff={{maxdiff}}, scnchg={{scnchg}}, usemaxdiff={{usemaxdiff}})
clip = depth(clip, src_depth)
```

</details>

### LUTDeRainbow 

Removes rainbow artifacts from video

<details>
<summary>Show code</summary>

```python
# Remove rainbow artifacts
# From hybrid_filters/derainbow.py
import sys
sys.path.insert(0, r'hybrid_filters')
from derainbow import LUTDeRainbow

clip = LUTDeRainbow(clip, cthresh={{cthresh}}, ythresh={{ythresh}}, y={{y}}, linkUV={{link_uv}})
```

</details>

### Vinverse 

Small but effective function against residual combing by Didée

<details>
<summary>Show code</summary>

```python
# Remove residual combing artifacts
# From hybrid_filters/residual.py
import sys
sys.path.insert(0, r'hybrid_filters')
from residual import Vinverse

clip = Vinverse(clip, sstr={{sstr}}, amnt={{amnt}}, chroma={{chroma}}, scl={{scl}})
```

</details>


## Color Modification

### Apply LUT _(bundled template)_

Experimental. Applies a 3D colour lookup table (.cube). Import one through the grading dock, or point this at a file yourself. Uses the timecube plugin; without it a slower fallback runs, which costs about 2GB more memory at 4K.

<details>
<summary>Show code</summary>

```python
# Applies a 3D LUT, preferring the timecube plugin and falling back to one
# built out of akarin.Expr when it is absent.
#
# timecube is the right tool and setup installs it from PyPI on both
# platforms: one node, a table that costs 400KB whatever the resolution, and
# native SIMD. The fallback is for an install that predates it, or one where
# the wheel could not be fetched — a slow look beats a broken one.
#
# Both paths agree to 1.2e-7. timecube's interp=1 is tetrahedral and is
# deliberately left alone, because taking it would make the render depend on
# which plugin happened to be installed.
#
# The fallback is worth understanding before relying on it. akarin.Expr can
# read a pixel at a computed coordinate, so the table travels as a companion
# clip tiled one size x size block per blue slice, k blocks across, and the
# expression takes eight taps out of it per pixel. It is correct to 5e-7
# against src/utils/lut.ts sampleLut(), but the companion clips are the size
# of the picture and the plane split doubles the node count, so measured it
# roughly doubles pipeline memory: +537MB at 1080p and +2.1GB at 4K, where it
# also drops throughput from 69 to 10 fps. Fine for 1080p, painful for 4K.

lut_path = {{lut_path}}
strength = {{strength}}

def _check_lut_path(path):
    # Reached with an empty path whenever someone picks Apply LUT out of the
    # filter list rather than importing one, and with a stale path whenever a
    # LUT is moved. Both are ordinary, so both say so rather than surfacing a
    # traceback from open() — or, worse, from inside the plugin.
    import os
    if not path:
        raise ValueError("Apply LUT has no file chosen. Import a LUT, or set lut_path.")
    if not os.path.isfile(path):
        raise ValueError("Apply LUT cannot find " + str(path) + " any more.")

def _is_number(text):
    try:
        float(text)
        return True
    except ValueError:
        return False

def _read_cube(path):
    size = None
    dmin = [0.0, 0.0, 0.0]
    dmax = [1.0, 1.0, 1.0]
    rows = []
    with open(path, "r", encoding="utf-8", errors="replace") as handle:
        for line in handle:
            line = line.split("#")[0].strip()
            if not line:
                continue
            fields = line.split()
            head = fields[0].upper()
            if head == "LUT_3D_SIZE":
                size = int(fields[1])
            elif head == "LUT_1D_SIZE":
                raise ValueError(
                    "That is a 1D cube. Importing it through the grading dock "
                    "lifts it onto a 3D lattice; the timecube plugin also reads "
                    "1D directly, but this fallback path does not.")
            elif head == "DOMAIN_MIN":
                dmin = [float(v) for v in fields[1:4]]
            elif head == "DOMAIN_MAX":
                dmax = [float(v) for v in fields[1:4]]
            elif not _is_number(fields[0]):
                # TITLE, and anything else a .cube may legally carry that this
                # reader has no use for. Skipped rather than pushed at float(),
                # which is what turned a LUT_3D_INPUT_RANGE line - or any junk
                # file - into a traceback instead of a message.
                continue
            elif len(fields) < 3:
                raise ValueError("A table row needs three values; found %d." % len(fields))
            else:
                rows.append((float(fields[0]), float(fields[1]), float(fields[2])))
    if size is None:
        raise ValueError("No LUT_3D_SIZE in " + str(path) + " - that is not a 3D .cube.")
    if size < 2 or size > 256:
        raise ValueError("LUT_3D_SIZE %d is outside the 2..256 a cube allows." % size)
    if len(rows) != size ** 3:
        raise ValueError("LUT_3D_SIZE %d needs %d rows, found %d." % (size, size ** 3, len(rows)))
    # .cube runs red fastest. Indexed here as [channel][blue][green][red].
    lat = np.zeros((3, size, size, size), dtype=np.float32)
    at = 0
    for _b in range(size):
        for _g in range(size):
            for _r in range(size):
                row = rows[at]
                at += 1
                lat[0, _b, _g, _r] = row[0]
                lat[1, _b, _g, _r] = row[1]
                lat[2, _b, _g, _r] = row[2]
    return size, lat, dmin, dmax

def _lf(v):
    return "{:.8f}".format(float(v))

def _lut_expr(size, k, dmin, dmax):
    n1 = size - 1
    parts = []
    for i, src in enumerate(("x", "y", "z")):
        parts.append("{s} {mn} - {sp} / 0 max 1 min {n1} * i{i}!".format(
            s=src, mn=_lf(dmin[i]), sp=_lf(max(1e-9, dmax[i] - dmin[i])), n1=n1, i=i))
    for i in range(3):
        parts.append("i{i}@ floor l{i}! l{i}@ 1 + {n1} min h{i}! i{i}@ l{i}@ - f{i}!".format(i=i, n1=n1))
    tap = 0
    for bz in ("l2", "h2"):
        for gy in ("l1", "h1"):
            for rx in ("l0", "h0"):
                parts.append(
                    "{bz}@ {k} % {n} * {rx}@ + {bz}@ {k} / trunc {n} * {gy}@ + a[] t{tap}!".format(
                        bz=bz, gy=gy, rx=rx, k=k, n=size, tap=tap))
                tap += 1
    for i in range(4):
        parts.append("t{a}@ 1 f0@ - * t{b}@ f0@ * + p{i}!".format(a=i * 2, b=i * 2 + 1, i=i))
    parts.append("p0@ 1 f1@ - * p1@ f1@ * + q0!")
    parts.append("p2@ 1 f1@ - * p3@ f1@ * + q1!")
    parts.append("q0@ 1 f2@ - * q1@ f2@ * +")
    return " ".join(parts)

strength = min(1.0, max(0.0, float(strength)))
if strength > 0.0:
    _check_lut_path(lut_path)

    _source_format = clip.format.id
    _source_is_rgb = clip.format.color_family == vs.RGB
    if _source_is_rgb:
        _rgb = core.resize.Bicubic(clip, format=vs.RGBS)
    else:
        _rgb = core.resize.Bicubic(clip, format=vs.RGBS, matrix_in_s="709")

    if hasattr(core, "timecube"):
        # One node, and a table that costs the same at 4K as at 480p.
        _looked = core.timecube.Cube(_rgb, cube=lut_path)
    elif hasattr(core, "akarin"):
        import numpy as np

        _size, _lat, _dmin, _dmax = _read_cube(lut_path)

        _k = max(1, min(_size, _rgb.width // _size))
        _tile_rows = -(-_size // _k)
        _pad_w = max(0, _k * _size - _rgb.width)
        _pad_h = max(0, _tile_rows * _size - _rgb.height)
        _work = _rgb
        if _pad_w or _pad_h:
            _work = core.std.AddBorders(_work, right=_pad_w, bottom=_pad_h)
        _cw, _ch = _work.width, _work.height

        def _table_clip(channel):
            img = np.zeros((_ch, _cw), dtype=np.float32)
            for _b in range(_size):
                _ty, _tx = divmod(_b, _k)
                img[_ty * _size:(_ty + 1) * _size, _tx * _size:(_tx + 1) * _size] = _lat[channel, _b]
            base = core.std.BlankClip(width=_cw, height=_ch, format=vs.GRAYS, length=1, color=0.0)
            def _fill(n, f, d=img):
                fo = f.copy()
                np.copyto(np.asarray(fo[0]), d)
                return fo
            # Built once and looped, so the table is not rebuilt per frame.
            return core.std.Loop(core.std.ModifyFrame(base, base, _fill), times=_work.num_frames)

        _planes = [core.std.ShufflePlanes(_work, i, vs.GRAY) for i in range(3)]
        _expr = _lut_expr(_size, _k, _dmin, _dmax)
        _out = [core.akarin.Expr(_planes + [_table_clip(c)], _expr) for c in range(3)]
        _looked = core.std.ShufflePlanes(_out, [0, 0, 0], vs.RGB)
        if _pad_w or _pad_h:
            _looked = core.std.Crop(_looked, right=_pad_w, bottom=_pad_h)
    else:
        raise RuntimeError(
            "Apply LUT needs either the timecube or the akarin plugin, and neither is installed.")

    # One mix for both paths, so strength means the same thing either way.
    if strength < 1.0:
        _looked = core.std.Merge(_rgb, _looked, weight=strength)

    if _source_is_rgb:
        clip = core.resize.Bicubic(_looked, format=_source_format)
    else:
        clip = core.resize.Bicubic(_looked, format=_source_format, matrix_s="709")
```

</details>

### Average Color Fix 

Correct for color shift by matching the average color of the clip to that of the original input clip.

<details>
<summary>Show code</summary>

```python
# Full Docs: https://github.com/pifroggi/vs_colorfix?tab=readme-ov-file#average-color-fix

radius = {{radius}}  # Higher is a more global color fix, lower is more local.


import vs_colorfix
orig_clip_converted = core.resize.Point(original_clip, format=clip.format.id)
clip = vs_colorfix.average(clip, orig_clip_converted, radius=radius)
```

</details>

### CLAHE 

Contrast Limited Adaptive Histogram Equalization on luma; colour is kept. Similar to Retinex.

<details>
<summary>Show code</summary>

```python
# Full Docs: https://github.com/dnjulek/vapoursynth-zip/wiki/CLAHE

# The contrast limit is applied to a histogram with one bin per sample value.
# At 16 bits a tile spreads over 65536 bins, the per-bin limit bottoms out at
# one count, and every limit from 0 to about 40 gives the same picture while
# anything above it means "no limit". Luma is therefore equalised at no more
# than 10 bits, where the limit acts as it does at 8 bits, and brought back to
# the clip's depth afterwards.
contrast_limit = {{contrast_limit}}

# Only luma is equalised; the clip's own chroma goes back on, so colour video
# stays colour and keeps its format. RGB is equalised on the luma of a BT.709
# float YUV copy and converted back, which keeps hue and saturation.
_src = clip
_fmt = _src.format
_rgb = _fmt.color_family == vs.RGB
_yuv = core.resize.Point(_src, format=vs.YUV444PS, matrix_s="709") if _rgb else _src
_luma = core.std.ShufflePlanes(_yuv, planes=0, colorfamily=vs.GRAY)
_lfmt = _luma.format
if _lfmt.sample_type == vs.FLOAT:
    # CLAHE takes integer samples: float luma (0-1) goes to 10-bit full range and back.
    _work = core.resize.Point(_luma, format=vs.GRAY10, range_s="full")
    _work = core.vszip.CLAHE(_work, limit=round(contrast_limit), tiles={{tiles}})
    _luma = core.resize.Point(_work, format=_lfmt.id, range_in_s="full")
else:
    _work = _luma if _lfmt.bits_per_sample <= 10 else core.resize.Point(_luma, format=vs.GRAY10)
    _work = core.vszip.CLAHE(_work, limit=round(contrast_limit), tiles={{tiles}})
    _luma = _work if _work.format.id == _lfmt.id else core.resize.Point(_work, format=_lfmt.id)

if _fmt.color_family == vs.GRAY:
    clip = _luma
else:
    clip = core.std.ShufflePlanes([_luma, _yuv], planes=[0, 1, 2], colorfamily=vs.YUV)
    if _rgb:
        clip = core.resize.Point(clip, format=_fmt.id, matrix_in_s="709")
clip = core.std.CopyFrameProps(clip, _src)
```

</details>

### Clamp Values 

Clamps pixel values to stay within specified min/max range

<details>
<summary>Show code</summary>

```python
# Clamp values to specified range. The limits are on a 0-255 scale whatever
# the clip's format; 0 and 255 mean no limit on that side.

lowest  = {{lowest}}
highest = {{highest}}

# 0-255 values are brought to the clip's own scale the way VapourSynth's
# resize converts 8-bit samples: limited range is a shift (16 -> 4096 and
# 235 -> 60160 at 16-bit), full range scales by peak/255 (16 -> 4112), with
# chroma around neutral, and float is 0-1. The range is each frame's _Range
# property, or limited for YUV/GRAY and full for RGB when it is not tagged,
# as resize assumes.
import math as _math

def _vk_from_8bit(value, fmt, full, chroma=False):
    if fmt.sample_type == vs.FLOAT:
        return (value - 128) / 255 if chroma else value / 255
    bits = fmt.bits_per_sample
    if not full:
        return value * (1 << (bits - 8))
    peak = (1 << bits) - 1
    if chroma:
        return _math.floor((value - 128) * peak / 255 + (1 << (bits - 1)) + 0.5)
    return _math.floor(value * peak / 255 + 0.5)

def _vk_by_range(src, build):
    # build(full) makes the clip for one range; each frame gets the one for its range.
    if src.format.sample_type == vs.FLOAT:
        return build(True)
    limited, full = build(False), build(True)
    untagged_full = src.format.color_family == vs.RGB
    def _pick(n, f):
        tagged = f.props.get("_Range", f.props.get("_ColorRange"))
        is_full = untagged_full if tagged is None else int(tagged) == int(vs.RANGE_FULL)
        return full if is_full else limited
    return core.std.FrameEval(limited, _pick, prop_src=src, clip_src=[limited, full])

_fmt = clip.format
_src = clip

def _clamp(full):
    exprs = []
    for plane in range(_fmt.num_planes):
        chroma = _fmt.color_family == vs.YUV and plane > 0
        expr = "x"
        if lowest > 0:
            expr += f" {_vk_from_8bit(lowest, _fmt, full, chroma)} max"
        if highest < 255:
            expr += f" {_vk_from_8bit(highest, _fmt, full, chroma)} min"
        exprs.append(expr)
    return core.std.Expr(_src, expr=exprs)

if lowest > 0 or highest < 255:
    clip = _vk_by_range(_src, _clamp)
```

</details>

### Color Grade _(bundled template)_

Colour match plus lift, gamma, gain and offset trackballs with temperature, tint, contrast, saturation and hue. Press Grade under the preview, or open it from the step.

<details>
<summary>Show code</summary>

```python
# Lift / gamma / gain / offset, per channel, in Rec.709 RGB.
#
# These public variables are supplied by Vapourkit's grading dock. They can
# still be edited by hand here, and the dock will read whatever it finds.
#
# Operation order matches DaVinci Resolve, and matches src/utils/colorGrade.ts
# so the live preview and this render agree:
#
#   per channel:  offset -> one lift/gain ramp (incl. white balance) -> gamma
#                 -> contrast about the pivot -> brightness
#   across:       hue rotation -> saturation

# Colour match first, then the grade on top of it. Matching pulls the colour
# back to a reference picture (the source, or the output of an earlier step)
# with vs_colorfix's wavelet fix, which undoes the shift a model or filter put
# in while keeping the detail it added. The grade then starts from that.
match_colours = {{match_colours}}
match_detail  = {{match_detail}}   # Wavelets: higher matches more globally, lower more locally.

if match_colours:
    try:
        import vs_colorfix
    except ImportError:
        raise vs.Error(
            "Color Grade: matching colours needs vs_colorfix, which comes with the plugin "
            "dependencies. Install them from Plugins, or turn off Match colours on this step."
        )
    _match_reference = {{stage:match_source_id}}
    _match_float = clip.format.replace(sample_type=vs.FLOAT, bits_per_sample=16).id
    _matched = vs_colorfix.wavelet(
        core.resize.Point(clip, format=_match_float),
        core.resize.Bilinear(_match_reference, format=_match_float),
        wavelets=int(match_detail), backend=VK_BACKEND, num_streams=2, gpu_id=0,
    )
    clip = core.resize.Point(_matched, format=clip.format.id)

# The preview grades live on top of this picture. Vapourkit swaps the line
# below for an extra preview output; anywhere else it is only a comment.
# @vk-grade-input

lift   = ({{lift_r}},   {{lift_g}},   {{lift_b}},   {{lift_m}})
gamma  = ({{gamma_r}},  {{gamma_g}},  {{gamma_b}},  {{gamma_m}})
gain   = ({{gain_r}},   {{gain_g}},   {{gain_b}},   {{gain_m}})
offset = ({{offset_r}}, {{offset_g}}, {{offset_b}}, {{offset_m}})

temperature = {{temperature}}   # Kelvin offset, -4000 .. 4000
tint        = {{tint}}          # green vs magenta, -100 .. 100
contrast    = {{contrast}}
pivot       = {{pivot}}
saturation  = {{saturation}}
hue         = {{hue}}           # degrees
brightness  = {{brightness}}

import math

LUMA_R, LUMA_G, LUMA_B = 0.2126, 0.7152, 0.0722

def _clamp(value, low, high):
    return min(max(value, low), high)

def _f(value):
    # std.Expr parses decimals, not scientific notation, so never hand it 1e-05.
    return "{:.8f}".format(float(value))

# Temperature and tint as per-channel gains. Full travel is a 20% swing.
_t = _clamp(temperature / 4000.0, -1.0, 1.0) * 0.2
_n = _clamp(tint / 100.0, -1.0, 1.0) * 0.2
white = (1.0 + _t, 1.0 + _n, 1.0 - _t)

# Fold the master into each channel once, so the expressions stay short.
_offset = tuple(offset[i] + offset[3] for i in range(3))
_gain = tuple(gain[i] * gain[3] * white[i] for i in range(3))
_lift = tuple(lift[i] + lift[3] for i in range(3))
# Black lands on lift, white lands on gain. Slope carries both.
_slope = tuple(_gain[i] - _lift[i] for i in range(3))
_inv_gamma = tuple(1.0 / max(0.01, gamma[i] * gamma[3]) for i in range(3))

_is_neutral = (
    _offset == (0.0, 0.0, 0.0)
    and _gain == (1.0, 1.0, 1.0)
    and _lift == (0.0, 0.0, 0.0)
    and _inv_gamma == (1.0, 1.0, 1.0)
    and contrast == 1.0
    and brightness == 0.0
    and saturation == 1.0
    and hue == 0.0
)

if not _is_neutral:
    _source_format = clip.format.id
    _source_is_rgb = clip.format.color_family == vs.RGB

    # resize refuses matrix_in_s when the input is already RGB.
    if _source_is_rgb:
        _graded = core.resize.Bicubic(clip, format=vs.RGBS)
    else:
        _graded = core.resize.Bicubic(clip, format=vs.RGBS, matrix_in_s="709")

    # Per-channel stage. One ramp: v * (gain - lift) + lift puts black on
    # lift and white on gain without either dragging the other.
    #
    # Only the lower bound is clamped before pow, which needs a non-negative
    # base. The clip is RGBS, so anything above 1 is real headroom that gamma
    # and contrast can still pull back; flattening it here threw that away and
    # left the scopes unable to show the difference between just-landed and
    # crushed. The output clamp stays, because that value is displayed and
    # baked into LUTs.
    def _channel_expr(i):
        return (
            "x {off} + {slope} * {lift} + 0 max {igamma} pow "
            "{pivot} - {contrast} * {pivot} + {bright} + 0 max 1 min"
        ).format(
            off=_f(_offset[i]), slope=_f(_slope[i]), lift=_f(_lift[i]),
            igamma=_f(_inv_gamma[i]), pivot=_f(pivot), contrast=_f(contrast), bright=_f(brightness),
        )

    _graded = core.std.Expr(_graded, [_channel_expr(0), _channel_expr(1), _channel_expr(2)])

    # Hue and saturation need all three planes at once, so they only run when
    # they actually do something.
    if hue != 0.0 or saturation != 1.0:
        _cos, _sin = math.cos(math.radians(hue)), math.sin(math.radians(hue))
        _r = core.std.ShufflePlanes(_graded, 0, vs.GRAY)
        _g = core.std.ShufflePlanes(_graded, 1, vs.GRAY)
        _b = core.std.ShufflePlanes(_graded, 2, vs.GRAY)

        Y = "x {lr} * y {lg} * + z {lb} * +".format(lr=_f(LUMA_R), lg=_f(LUMA_G), lb=_f(LUMA_B))
        CR = "x {y} -".format(y=Y)
        CB = "z {y} -".format(y=Y)
        CRR = "{cb} {s} * {cr} {c} * +".format(cb=CB, cr=CR, s=_f(_sin), c=_f(_cos))
        CBR = "{cb} {c} * {cr} {s} * -".format(cb=CB, cr=CR, s=_f(_sin), c=_f(_cos))

        _planes = [_r, _g, _b]
        _sat = _f(saturation)
        _out_r = core.std.Expr(_planes, "{y} {crr} {sat} * + 0 max 1 min".format(y=Y, crr=CRR, sat=_sat))
        _out_b = core.std.Expr(_planes, "{y} {cbr} {sat} * + 0 max 1 min".format(y=Y, cbr=CBR, sat=_sat))
        # Green falls out of holding luma fixed while red and blue move.
        _out_g = core.std.Expr(_planes, (
            "{y} {crr} {lr} * {cbr} {lb} * + {sat} * {lg} / - 0 max 1 min"
        ).format(y=Y, crr=CRR, cbr=CBR, lr=_f(LUMA_R), lb=_f(LUMA_B), lg=_f(LUMA_G), sat=_sat))

        _graded = core.std.ShufflePlanes([_out_r, _out_g, _out_b], [0, 0, 0], vs.RGB)

    if _source_is_rgb:
        clip = core.resize.Bicubic(_graded, format=_source_format)
    else:
        clip = core.resize.Bicubic(_graded, format=_source_format, matrix_s="709")
```

</details>

### Create LUT 

Marks a place in the chain and remembers the colour there, changing nothing itself. A Load LUT below puts that colour back; the colour work above can be saved as a .cube.

<details>
<summary>Show code</summary>

```python
# Create LUT does nothing to the picture, on purpose.
#
# It marks a place in the chain and remembers the colour there. A Load LUT
# step further down, pointed at this one, puts that colour back; the table it
# needs is made in the app, where the model of what a grade does actually
# lives, and written beside the workflow. Nothing about that is work for the
# render to repeat, so at render time this step is a no-op and the frames pass
# through untouched.
#
# It still takes a position in the chain, and the position is the point.
pass
```

</details>

### Guided Color Fix 

AI colour correction: matches the picture's colour to the source, a step you pick, or another release loaded as a side chain (Add filter → Load Video), while keeping its detail. Ships the 2x_bndl_anicc model (CC BY-NC-SA 4.0).

<details>
<summary>Show code</summary>

```python
# Matches the colour to the reference picked on the card, keeping the detail.

model       = "2x_bndl_anicc"  # The shipped model, or a path to your own PACC V4 .onnx, .safetensors or .pth.
fp16        = True
num_streams = 1
backend     = "auto"  # "tensorrt", "directml", "migraphx", or "auto" to use Vapourkit's global setting.

reference   = {{stage:source_id}}


import vs_guidedcolorfix
backend = vk_backend(backend, fp16=fp16, num_streams=num_streams)
clip = vs_guidedcolorfix.guided_color_fix(clip, reference, model=model, backend=backend)
```

</details>

### Invert 

Inverts all colors

<details>
<summary>Show code</summary>

```python
# Invert all colors

clip = core.std.Invert(clip)
```

</details>

### Levels 

Leveling Filter including Gamma

<details>
<summary>Show code</summary>

```python
# Full Docs: https://www.vapoursynth.com/doc/functions/video/levels.html

# Black and white points are on a 0-255 scale whatever the clip's format.
input_black  = {{input_black}}
input_white  = {{input_white}}
output_black = {{output_black}}
output_white = {{output_white}}
gamma        = {{gamma}}
chroma       = {{chroma}}  # YUV only: "keep" leaves U/V alone, "scale" scales them around neutral like AviSynth's Levels.

# 0-255 values are brought to the clip's own scale the way VapourSynth's
# resize converts 8-bit samples: limited range is a shift (16 -> 4096 and
# 235 -> 60160 at 16-bit), full range scales by peak/255 (16 -> 4112), with
# chroma around neutral. Float samples are 0-1 whatever the range, but a float
# clip made from limited video still carries _Range=limited, and its 0-1 is
# 16-235: there 16 -> 0.0 and 235 -> 1.0, so the same values do what they do
# on the 8-bit original. Full-range float is value/255. The range is each
# frame's _Range property, or limited for YUV/GRAY and full for RGB when it is
# not tagged, as resize assumes.
import math as _math

def _vk_from_8bit(value, fmt, full, chroma=False):
    if fmt.sample_type == vs.FLOAT:
        if full:
            return (value - 128) / 255 if chroma else value / 255
        return (value - 128) / 224 if chroma else (value - 16) / 219
    bits = fmt.bits_per_sample
    if not full:
        return value * (1 << (bits - 8))
    peak = (1 << bits) - 1
    if chroma:
        return _math.floor((value - 128) * peak / 255 + (1 << (bits - 1)) + 0.5)
    return _math.floor(value * peak / 255 + 0.5)

def _vk_by_range(src, build):
    # build(full) makes the clip for one range; each frame gets the one for its range.
    limited, full = build(False), build(True)
    untagged_full = src.format.color_family == vs.RGB
    def _pick(n, f):
        tagged = f.props.get("_Range", f.props.get("_ColorRange"))
        is_full = untagged_full if tagged is None else int(tagged) == int(vs.RANGE_FULL)
        return full if is_full else limited
    return core.std.FrameEval(limited, _pick, prop_src=src, clip_src=[limited, full])

_fmt = clip.format
_yuv = _fmt.color_family == vs.YUV

# std.Levels maps every plane it is given with the same offset, so on YUV it
# would move the neutral chroma point and tint the picture. Luma only on YUV;
# every plane on RGB and GRAY. At the defaults nothing is touched, so a
# limited-range clip keeps anything above 255 (65280 at 16-bit).
if (input_black, input_white, output_black, output_white, gamma) != (0, 255, 0, 255, 1):
    _src = clip
    _planes = [0] if _yuv else list(range(_fmt.num_planes))
    def _levels(full):
        return core.std.Levels(_src, min_in=_vk_from_8bit(input_black, _fmt, full),
                               max_in=_vk_from_8bit(input_white, _fmt, full),
                               min_out=_vk_from_8bit(output_black, _fmt, full),
                               max_out=_vk_from_8bit(output_white, _fmt, full),
                               gamma=gamma, planes=_planes)
    clip = _vk_by_range(_src, _levels)

    if _yuv and chroma == "scale" and input_white != input_black:
        _gain = (output_white - output_black) / (input_white - input_black)
        if _fmt.sample_type == vs.FLOAT:
            _chroma_expr = f"x {_gain} *"
        else:
            _neutral = 1 << (_fmt.bits_per_sample - 1)
            _chroma_expr = f"x {_neutral} - {_gain} * {_neutral} +"
        clip = core.std.Expr(clip, expr=["", _chroma_expr])
```

</details>

### Load LUT 

Applies a 3D colour lookup table: one generated from a Create LUT step above it, to put that colour back, or a .cube file from disk.

<details>
<summary>Show code</summary>

```python
# Applies a 3D LUT, preferring the timecube plugin and falling back to one
# built out of akarin.Expr when it is absent.
#
# timecube is the right tool and setup installs it from PyPI on both
# platforms: one node, a table that costs 400KB whatever the resolution, and
# native SIMD. The fallback is for an install that predates it, or one where
# the wheel could not be fetched — a slow look beats a broken one.
#
# Both paths agree to 1.2e-7. timecube's interp=1 is tetrahedral and is
# deliberately left alone, because taking it would make the render depend on
# which plugin happened to be installed.
#
# The fallback is worth understanding before relying on it. akarin.Expr can
# read a pixel at a computed coordinate, so the table travels as a companion
# clip tiled one size x size block per blue slice, k blocks across, and the
# expression takes eight taps out of it per pixel. It is correct to 5e-7
# against src/utils/lut.ts sampleLut(), but the companion clips are the size
# of the picture and the plane split doubles the node count, so measured it
# roughly doubles pipeline memory: +537MB at 1080p and +2.1GB at 4K, where it
# also drops throughput from 69 to 10 fps. Fine for 1080p, painful for 4K.

lut_path = {{lut_path}}
strength = {{strength}}

def _check_lut_path(path):
    # Reached with an empty path whenever someone picks Apply LUT out of the
    # filter list rather than importing one, and with a stale path whenever a
    # LUT is moved. Both are ordinary, so both say so rather than surfacing a
    # traceback from open() — or, worse, from inside the plugin.
    import os
    if not path:
        raise ValueError("Load LUT has no table yet. Point it at a Create LUT step above it and press Generate, or pick a .cube file.")
    if not os.path.isfile(path):
        raise ValueError("Load LUT cannot find " + str(path) + " any more.")

def _is_number(text):
    try:
        float(text)
        return True
    except ValueError:
        return False

def _read_cube(path):
    size = None
    dmin = [0.0, 0.0, 0.0]
    dmax = [1.0, 1.0, 1.0]
    rows = []
    with open(path, "r", encoding="utf-8", errors="replace") as handle:
        for line in handle:
            line = line.split("#")[0].strip()
            if not line:
                continue
            fields = line.split()
            head = fields[0].upper()
            if head == "LUT_3D_SIZE":
                size = int(fields[1])
            elif head == "LUT_1D_SIZE":
                raise ValueError(
                    "That is a 1D cube. Importing it through the grading dock "
                    "lifts it onto a 3D lattice; the timecube plugin also reads "
                    "1D directly, but this fallback path does not.")
            elif head == "DOMAIN_MIN":
                dmin = [float(v) for v in fields[1:4]]
            elif head == "DOMAIN_MAX":
                dmax = [float(v) for v in fields[1:4]]
            elif not _is_number(fields[0]):
                # TITLE, and anything else a .cube may legally carry that this
                # reader has no use for. Skipped rather than pushed at float(),
                # which is what turned a LUT_3D_INPUT_RANGE line - or any junk
                # file - into a traceback instead of a message.
                continue
            elif len(fields) < 3:
                raise ValueError("A table row needs three values; found %d." % len(fields))
            else:
                rows.append((float(fields[0]), float(fields[1]), float(fields[2])))
    if size is None:
        raise ValueError("No LUT_3D_SIZE in " + str(path) + " - that is not a 3D .cube.")
    if size < 2 or size > 256:
        raise ValueError("LUT_3D_SIZE %d is outside the 2..256 a cube allows." % size)
    if len(rows) != size ** 3:
        raise ValueError("LUT_3D_SIZE %d needs %d rows, found %d." % (size, size ** 3, len(rows)))
    # .cube runs red fastest. Indexed here as [channel][blue][green][red].
    lat = np.zeros((3, size, size, size), dtype=np.float32)
    at = 0
    for _b in range(size):
        for _g in range(size):
            for _r in range(size):
                row = rows[at]
                at += 1
                lat[0, _b, _g, _r] = row[0]
                lat[1, _b, _g, _r] = row[1]
                lat[2, _b, _g, _r] = row[2]
    return size, lat, dmin, dmax

def _lf(v):
    return "{:.8f}".format(float(v))

def _lut_expr(size, k, dmin, dmax):
    n1 = size - 1
    parts = []
    for i, src in enumerate(("x", "y", "z")):
        parts.append("{s} {mn} - {sp} / 0 max 1 min {n1} * i{i}!".format(
            s=src, mn=_lf(dmin[i]), sp=_lf(max(1e-9, dmax[i] - dmin[i])), n1=n1, i=i))
    for i in range(3):
        parts.append("i{i}@ floor l{i}! l{i}@ 1 + {n1} min h{i}! i{i}@ l{i}@ - f{i}!".format(i=i, n1=n1))
    tap = 0
    for bz in ("l2", "h2"):
        for gy in ("l1", "h1"):
            for rx in ("l0", "h0"):
                parts.append(
                    "{bz}@ {k} % {n} * {rx}@ + {bz}@ {k} / trunc {n} * {gy}@ + a[] t{tap}!".format(
                        bz=bz, gy=gy, rx=rx, k=k, n=size, tap=tap))
                tap += 1
    for i in range(4):
        parts.append("t{a}@ 1 f0@ - * t{b}@ f0@ * + p{i}!".format(a=i * 2, b=i * 2 + 1, i=i))
    parts.append("p0@ 1 f1@ - * p1@ f1@ * + q0!")
    parts.append("p2@ 1 f1@ - * p3@ f1@ * + q1!")
    parts.append("q0@ 1 f2@ - * q1@ f2@ * +")
    return " ".join(parts)

strength = min(1.0, max(0.0, float(strength)))

# No table yet, in the preview, is the one case that passes through. The
# preview is where a restore table is measured from - the frames on either
# side of whatever changed the colour come from this very session - so
# refusing to open until the table exists would make the table impossible to
# make. Only here: a render with no table still stops.
# Read through globals() rather than as a bare name: the flag exists only
# in a preview script, and a render has to see its absence rather than a
# NameError.
_previewing_without_table = (not lut_path) and bool(globals().get("VK_PREVIEW", False))
if strength > 0.0 and not _previewing_without_table:
    _check_lut_path(lut_path)

    _source_format = clip.format.id
    _source_is_rgb = clip.format.color_family == vs.RGB
    if _source_is_rgb:
        _rgb = core.resize.Bicubic(clip, format=vs.RGBS)
    else:
        _rgb = core.resize.Bicubic(clip, format=vs.RGBS, matrix_in_s="709")

    if hasattr(core, "timecube"):
        # One node, and a table that costs the same at 4K as at 480p.
        _looked = core.timecube.Cube(_rgb, cube=lut_path)
    elif hasattr(core, "akarin"):
        import numpy as np

        _size, _lat, _dmin, _dmax = _read_cube(lut_path)

        _k = max(1, min(_size, _rgb.width // _size))
        _tile_rows = -(-_size // _k)
        _pad_w = max(0, _k * _size - _rgb.width)
        _pad_h = max(0, _tile_rows * _size - _rgb.height)
        _work = _rgb
        if _pad_w or _pad_h:
            _work = core.std.AddBorders(_work, right=_pad_w, bottom=_pad_h)
        _cw, _ch = _work.width, _work.height

        def _table_clip(channel):
            img = np.zeros((_ch, _cw), dtype=np.float32)
            for _b in range(_size):
                _ty, _tx = divmod(_b, _k)
                img[_ty * _size:(_ty + 1) * _size, _tx * _size:(_tx + 1) * _size] = _lat[channel, _b]
            base = core.std.BlankClip(width=_cw, height=_ch, format=vs.GRAYS, length=1, color=0.0)
            def _fill(n, f, d=img):
                fo = f.copy()
                np.copyto(np.asarray(fo[0]), d)
                return fo
            # Built once and looped, so the table is not rebuilt per frame.
            return core.std.Loop(core.std.ModifyFrame(base, base, _fill), times=_work.num_frames)

        _planes = [core.std.ShufflePlanes(_work, i, vs.GRAY) for i in range(3)]
        _expr = _lut_expr(_size, _k, _dmin, _dmax)
        _out = [core.akarin.Expr(_planes + [_table_clip(c)], _expr) for c in range(3)]
        _looked = core.std.ShufflePlanes(_out, [0, 0, 0], vs.RGB)
        if _pad_w or _pad_h:
            _looked = core.std.Crop(_looked, right=_pad_w, bottom=_pad_h)
    else:
        raise RuntimeError(
            "Load LUT needs either the timecube or the akarin plugin, and neither is installed.")

    # One mix for both paths, so strength means the same thing either way.
    if strength < 1.0:
        _looked = core.std.Merge(_rgb, _looked, weight=strength)

    if _source_is_rgb:
        clip = core.resize.Bicubic(_looked, format=_source_format)
    else:
        clip = core.resize.Bicubic(_looked, format=_source_format, matrix_s="709")
```

</details>

### Retinex 

Powerful filter in dynamic range compression, local contrast enhancement, color constancy, or defogging. Similar to CLAHE.

<details>
<summary>Show code</summary>

```python
# Full Docs: https://github.com/HomeOfVapourSynthEvolution/VapourSynth-Retinex

sigma = [{{sigma_low}}, {{sigma_mid}}, {{sigma_high}}]

# MSRCP takes 8-16 bit integer clips and no subsampled chroma. YUV and GRAY:
# Retinex runs on luma, and the clip's own chroma goes back on, so colour
# video stays colour and keeps its format. RGB goes in whole: MSRCP works on
# its intensity and keeps each pixel's chromaticity. Float goes through
# 16-bit full range and back.
_src = clip
_fmt = _src.format
_float = _fmt.sample_type == vs.FLOAT

def _vk_by_range(src, build):
    # build(full) makes the clip for one range; each frame gets the one for its
    # range: _Range, or limited for untagged YUV/GRAY as resize assumes.
    limited, full = build(False), build(True)
    def _pick(n, f):
        tagged = f.props["_Range"] if "_Range" in f.props else f.props.get("_ColorRange")
        is_full = False if tagged is None else int(tagged) == int(vs.RANGE_FULL)
        return full if is_full else limited
    return core.std.FrameEval(limited, _pick, prop_src=src, clip_src=[limited, full])

if _fmt.color_family == vs.RGB:
    _work = core.resize.Point(_src, format=vs.RGB48) if _float else _src
    _work = core.retinex.MSRCP(_work, sigma=sigma)
    clip = core.resize.Point(_work, format=_fmt.id) if _float else _work
else:
    _luma = core.std.ShufflePlanes(_src, planes=0, colorfamily=vs.GRAY)
    if _float:
        _work = core.resize.Point(_luma, format=vs.GRAY16, range_s="full")
        _work = core.retinex.MSRCP(_work, sigma=sigma, fulls=True)
        _luma = core.resize.Point(_work, format=_luma.format.id, range_in_s="full")
    else:
        _gray = _luma
        _luma = _vk_by_range(_gray, lambda full: core.retinex.MSRCP(_gray, sigma=sigma, fulls=full))
    if _fmt.color_family == vs.GRAY:
        clip = _luma
    else:
        clip = core.std.ShufflePlanes([_luma, _src], planes=[0, 1, 2], colorfamily=vs.YUV)
clip = core.std.CopyFrameProps(clip, _src)
```

</details>

### Shift Chroma _(bundled template)_

If the chroma is misaligned with the luma, this helps correct it.

<details>
<summary>Show code</summary>

```python
# Shifts just the chroma in case it is misaligned.
# Positive values go up/left, negative down/right.
# Subpixel shifts are allowed.

horizontal_shift = {{horizontal_shift}}
vertical_shift   = {{vertical_shift}}

shifted_chroma = core.resize.Bilinear(clip, format=vs.YUV444P16, src_top=vertical_shift, src_left=horizontal_shift)
clip = core.resize.Bilinear(clip, format=vs.YUV444P16)
clip = core.std.ShufflePlanes([clip, shifted_chroma, shifted_chroma], [0, 1, 2], vs.YUV)
```

</details>

### Tweak 

Adjusts hue, saturation, brightness and contrast with coring support

<details>
<summary>Show code</summary>

```python
# Adjust hue, saturation, brightness and contrast
# From hybrid_filters/color.py
import sys
sys.path.insert(0, r'hybrid_filters')
from color import Tweak

# Tweak adds the brightness in the clip's own sample scale. It is set on a
# 0-255 scale and converted the way VapourSynth's resize converts 8-bit
# samples: x256 at 16-bit on limited range, x257 on full range (and on RGB
# with no range tagged), /255 on float. The range is each frame's _Range
# property, or limited for an untagged YUV/GRAY clip, as resize assumes.
brightness = {{brightness}}
_fmt = clip.format
_src = clip

def _brightness(full):
    if _fmt.sample_type == vs.FLOAT:
        return brightness / 255
    bits = _fmt.bits_per_sample
    return brightness * ((1 << bits) - 1) / 255 if full else brightness * (1 << (bits - 8))

def _vk_by_range(src, build):
    # build(full) makes the clip for one range; each frame gets the one for its range.
    if src.format.sample_type == vs.FLOAT:
        return build(True)
    limited, full = build(False), build(True)
    untagged_full = src.format.color_family == vs.RGB
    def _pick(n, f):
        tagged = f.props.get("_Range", f.props.get("_ColorRange"))
        is_full = untagged_full if tagged is None else int(tagged) == int(vs.RANGE_FULL)
        return full if is_full else limited
    return core.std.FrameEval(limited, _pick, prop_src=src, clip_src=[limited, full])

def _tweak(full):
    return Tweak(_src, hue=(None if {{hue}} == 0 else {{hue}}), sat=(None if {{sat}} == 1 else {{sat}}), bright=(None if brightness == 0 else _brightness(full)), cont=(None if {{cont}} == 1 else {{cont}}), coring={{coring}})

clip = _vk_by_range(_src, _tweak) if brightness != 0 else _tweak(True)
```

</details>

### Wavelet Color Fix 

Correct for color shift by matching the average color of the clip to that of the original input clip. Better results than Average Color Fix, but much slower.

<details>
<summary>Show code</summary>

```python
# Full Docs: https://github.com/pifroggi/vs_colorfix?tab=readme-ov-file#wavelet-color-fix

wavelets     = {{wavelets}}       # Higher is a more global color fix, lower is more local.
backend      = "auto"  # "cpu", "tensorrt", "directml", "ncnn", or "auto" to use Vapourkit's global setting.
num_streams  = {{num_streams}}       # Number of parallel GPU streams.
gpu_id       = {{gpu_id}}       # The GPU to use.


import vs_colorfix
backend = backend.lower()
backend = VK_BACKEND if backend == "auto" else backend
float_format = clip.format.replace(sample_type=vs.FLOAT, bits_per_sample=16).id
orig_clip_float = core.resize.Bilinear(original_clip, format=float_format)
clip_float = core.resize.Point(clip, format=float_format)
clip_float = vs_colorfix.wavelet(clip_float, orig_clip_float, wavelets=wavelets, backend=backend, num_streams=num_streams, gpu_id=gpu_id)
clip = core.resize.Point(clip_float, format=clip.format.id)
```

</details>

### Wavelet Color Fix from Step 

Corrects a colour shift by matching the picture to the colour it had at a step you pick, rather than always to the untouched source.

<details>
<summary>Show code</summary>

```python
# Full Docs: https://github.com/pifroggi/vs_colorfix?tab=readme-ov-file#wavelet-color-fix
#
# The same wavelet colour fix as Wavelet Color Fix. What differs is where the
# reference comes from.
#
# The original reads original_clip, a name bound once near the top of the
# generated script. Pointing it anywhere else meant inserting a Move Original
# Clip Reference step whose whole job was to rebind that one name, which made
# the reference a thing you set somewhere else in the list and then had to
# remember. This one names the step it wants, on its own card, by id. The app
# writes that step's picture into VK_STAGES as the script is built and the
# line below reads it back out, so several steps can match against different
# places at once and reordering the chain cannot silently repoint any of them.
#
# vs_colorfix resizes the reference to match, so matching against a step from
# below an upscaler is fine. It does insist on the same frame count: a step
# between here and the reference that adds or drops frames will be refused by
# name rather than fixed up.

wavelets     = 4       # Higher is a more global color fix, lower is more local.
backend      = "auto"  # "cpu", "tensorrt", "directml", "ncnn", or "auto" to use Vapourkit's global setting.
num_streams  = 2       # Number of parallel GPU streams.
gpu_id       = 0       # The GPU to use.

reference    = {{stage:source_id}}


import vs_colorfix
backend = backend.lower()
backend = VK_BACKEND if backend == "auto" else backend
float_format = clip.format.replace(sample_type=vs.FLOAT, bits_per_sample=16).id
reference_float = core.resize.Bilinear(reference, format=float_format)
clip_float = core.resize.Point(clip, format=float_format)
clip_float = vs_colorfix.wavelet(clip_float, reference_float, wavelets=wavelets, backend=backend, num_streams=num_streams, gpu_id=gpu_id)
clip = core.resize.Point(clip_float, format=clip.format.id)
```

</details>


## Comparison

### Interleave Clips 

Interleaves frames from multiple clips for comparison

<details>
<summary>Show code</summary>

```python
# Interleave frames from multiple clips
# Full Docs: https://www.vapoursynth.com/doc/functions/video/interleave.html

clip_a = clip
clip_b = clip  # Replace with your second clip

# Alternates: frame 0 from clip_a, frame 0 from clip_b, frame 1 from clip_a, etc.
clip = core.std.Interleave([clip_a, clip_b])
```

</details>

### Side by Side 

Stacks the current clip next to the original clip.

<details>
<summary>Show code</summary>

```python
# Full Docs: https://www.vapoursynth.com/doc/functions/video/stackvertical_stackhorizontal.html

original_clip_resized = core.resize.Bilinear(original_clip, format=clip.format, width=clip.width, height=clip.height)
clip = core.std.StackHorizontal([original_clip_resized, clip])
```

</details>

### Stack Horizontal 

Stacks two clips side-by-side horizontally for comparison

<details>
<summary>Show code</summary>

```python
# Stack two clips side-by-side horizontally
# Full Docs: https://www.vapoursynth.com/doc/functions/video/stackvertical.html

clip_left = clip
clip_right = clip  # Replace with your second clip

clip = core.std.StackHorizontal([clip_left, clip_right])
```

</details>

### Stack Vertical 

Stacks two clips vertically (top and bottom) for comparison

<details>
<summary>Show code</summary>

```python
# Stack two clips vertically (top and bottom)
# Full Docs: https://www.vapoursynth.com/doc/functions/video/stackvertical.html

clip_top = clip
clip_bottom = clip  # Replace with your second clip

clip = core.std.StackVertical([clip_top, clip_bottom])
```

</details>


## Compositing

### Overlay 

Overlays clips with various blend modes and positioning options

<details>
<summary>Show code</summary>

```python
# Overlay clips with different blend modes
# From hybrid_filters/misc.py
import sys
sys.path.insert(0, r'hybrid_filters')
from misc import Overlay

# overlay_clip = ...
# clip = Overlay(clip, overlay_clip, x=0, y=0, opacity=1.0, mode='normal')
```

</details>


## Debanding

### Deband 

Removes banding from the clip with the placebo debander.

<details>
<summary>Show code</summary>

```python
# Full Docs: https://jaded-encoding-thaumaturgy.github.io/vs-jetpack/api/vsdeband/debanders/?h=deband#vsdeband.debanders.placebo_deband
# thr is the strength for [luma, chroma, chroma]. Increase if the effect is not strong enough. Check the docs for a full explanation.

import vsdeband
clip = vsdeband.placebo_deband(clip, radius={{radius}}, thr=[{{thr_y}}, {{thr_uv}}, {{thr_uv}}], grain={{grain}}, iterations={{iterations}})
```

</details>

### GradFun3 

Advanced debanding combined with resizers for better detail preservation

<details>
<summary>Show code</summary>

```python
# Advanced debanding with resizing support (GradFun3mod)
# From hybrid_filters/deband.py
import sys
sys.path.insert(0, r'hybrid_filters')
from deband import GradFun3

# thr_det is derived from thr, so thr has to be a name before the call rather
# than only a keyword inside it — as a bare name in the argument list it was a
# NameError every time, whatever the source.
thr = {{thr}}

clip = GradFun3(clip, thr=thr, radius={{radius}}, elast={{elast}}, mask={{mask}}, mode={{mode}}, ampo=1, ampn=0, pat=32, dyn={{dyn}}, staticnoise={{staticnoise}}, smode={{smode}}, thr_det=2 + round(max(thr - 0.35, 0) / 0.3), debug=False, planes=[0], bits=None)
```

</details>


## Deblocking

### Deblock QED 

Postprocessed deblocking using full frequencies on edges, DCT-lowpassed on interiors

<details>
<summary>Show code</summary>

```python
# Advanced deblocking with DCT-lowpass filtering
# From hybrid_filters/deblock.py
import sys
sys.path.insert(0, r'hybrid_filters')
from deblock import Deblock_QED

clip = Deblock_QED(clip, quant1={{quant1}}, quant2={{quant2}}, aOff1={{a_off1}}, bOff1={{b_off1}}, aOff2={{a_off2}}, bOff2={{b_off2}}, uv={{uv}})
```

</details>

### DPIR Denoise/Deblock 

Deep Plug-and-Play Image Restoration is an AI spatial denoiser and deblocker.

<details>
<summary>Show code</summary>

```python
from vsmlrt import DPIR, DPIRModel
# Full Docs: https://github.com/AmusementClub/vs-mlrt/wiki/DPIR
# Models: DPIRModel.drunet_color, DPIRModel.drunet_deblocking_color

model       = getattr(DPIRModel, {{model}})
strength    = {{strength}}
fp16        = {{fp16}}
num_streams = {{num_streams}}
backend     = "auto"  # "tensorrt", "directml", "ncnn", or "auto" to use Vapourkit's global setting.

backend = vk_backend(backend, fp16=fp16, num_streams=num_streams)
clip = core.resize.Bilinear(clip, format=vs.RGBH if fp16 else vs.RGBS, matrix_in_s="709")
clip = DPIR(clip, strength=strength, model=model, backend=backend)
clip = core.resize.Point(clip, format=vs.YUV444P16, matrix_s="709")
```

</details>


## Dehalo

### Dehalo Alpha 

Reduces halo artifacts by aggressively processing edges and surroundings

<details>
<summary>Show code</summary>

```python
# Full Docs: https://jaded-encoding-thaumaturgy.github.io/vs-jetpack/api/vsdehalo/alpha/

from vsdehalo import dehalo_alpha

# Reduce halo artifacts from edge processing
lowsens = {{lowsens}}  # Lower sensitivity threshold (0-100)
highsens = {{highsens}}  # Upper sensitivity threshold (0-100)
ss = {{ss}}  # Supersampling factor to reduce aliasing
darkstr = {{darkstr}}  # Strength for suppressing dark halos (0.0-1.0)
brightstr = {{brightstr}}  # Strength for suppressing bright halos (0.0-1.0)

clip = dehalo_alpha(clip, lowsens=lowsens, highsens=highsens, ss=ss, darkstr=darkstr, brightstr=brightstr)
```

</details>

### DeHalo Alpha (Old) 

Reduces halo artifacts with separate controls for dark and bright halos

<details>
<summary>Show code</summary>

```python
# Reduce halo artifacts from sharpening
# From hybrid_filters/dehalo.py
import sys
sys.path.insert(0, r'hybrid_filters')

# This bundled script still imports the old, deprecated `vsutil` package
# (superseded by vstools, which does not ship it). Shim it from vstools so
# the script can load without a separate PyPI dependency.
import types as _pytypes
if 'vsutil' not in sys.modules:
    import vstools as _vst
    _u = _pytypes.ModuleType('vsutil')
    for _n in ('depth', 'fallback', 'get_y', 'join', 'plane', 'scale_value', 'get_depth', 'get_w', 'split', 'iterate'):
        setattr(_u, _n, getattr(_vst, _n))
    _u.Dither = _vst.DitherType
    _t = _pytypes.ModuleType('vsutil.types')
    _t.Dither = _vst.DitherType
    class _Range(int):
        LIMITED, FULL = 0, 1
    _t.Range = _Range
    _t.resolve_enum = lambda enum, value, name, fn=None: None if value is None else enum(value)
    _u.types = _t
    sys.modules['vsutil'] = _u

from dehalo import DeHalo_alpha

clip = DeHalo_alpha(clip, rx={{rx}}, ry={{ry}}, darkstr={{darkstr}}, brightstr={{brightstr}}, lowsens={{lowsens}}, highsens={{highsens}}, ss={{ss}})
```

</details>

### HQDering 

Applies deringing using a smart smoother near edges where ringing occurs

<details>
<summary>Show code</summary>

```python
# High-quality deringing using smart edge smoothing
# From hybrid_filters/dering.py
import sys
sys.path.insert(0, r'hybrid_filters')
from dering import HQDeringmod

clip = HQDeringmod(clip, mrad={{mrad}}, msmooth={{msmooth}}, incedge={{incedge}}, mthr={{mthr}}, thr={{thr}}, elast={{elast}}, show={{show}})
```

</details>


## Deinterlacing

### CQTGMC 

Fast deinterlacing combining spatial and temporal methods

<details>
<summary>Show code</summary>

```python
# Fast deinterlacing with QTGMC-like quality
# From hybrid_filters/cqtgmc.py
import sys
sys.path.insert(0, r'hybrid_filters')
from cqtgmc import CQTGMC

clip = CQTGMC(clip, Sharpness={{sharpness}}, thSAD1={{th_sad1}}, thSAD2={{th_sad2}}, tff={{tff}}, openCL={{opencl}})
```

</details>

### Deep Deinterlace 

Three AI deinterlacers. Uses CUDA with TensorRT or CPU with NCNN/DirectML; input must be interlaced and output frame rate is doubled.

<details>
<summary>Show code</summary>

```python
# Full Docs: https://github.com/pifroggi/vs_deepdeinterlace?tab=readme-ov-file#usage
tff = {{tff}}             # True is top field first, false is bottom field first.
deinterlacer = [{{luma_deinterlacer}}, {{chroma_deinterlacer}}]  # The first value is the deinterlacer for luma and the second for chroma. Available deinterlacers are 1 (DDD), 2 (DeF)).


import vs_deepdeinterlace
use_cuda = VK_BACKEND == "tensorrt"
clip = vs_deepdeinterlace.YUV(clip, tff=tff, deinterlacer=deinterlacer, device="cuda" if use_cuda else "cpu", fp16=use_cuda)
```

</details>

### Deinterlace BWDIF 

Motion-adaptive deinterlacing using BWDIF with w3fdif and cubic interpolation algorithms

<details>
<summary>Show code</summary>

```python
# BWDIF deinterlacing (motion adaptive with w3fdif and cubic interpolation)
# Full Docs: https://jaded-encoding-thaumaturgy.github.io/vs-jetpack/api/vsaa/deinterlacers/#vsaa.deinterlacers.BWDIF

from vstools import vs, core
from vsaa import BWDIF

tff = {{tff}}  # Field order (True=top field first, False=bottom field first)
double_rate = {{double_rate}}  # Output frame rate (False=same rate, True=double rate)

deinterlacer = BWDIF(tff=tff, double_rate=double_rate)
clip = deinterlacer.deinterlace(clip)
```

</details>

### EEDI3 

High-quality edge-directed deinterlacing using EEDI3 algorithm

<details>
<summary>Show code</summary>

```python
# High-quality deinterlacing with EEDI3
# Full Docs: https://github.com/HomeOfVapourSynthEvolution/VapourSynth-EEDI3
# The CPU/OpenCL eedi3m plugin was replaced by eedi3vk2 (Vulkan), which works
# on any GPU vendor. Same field/dh arguments.

from vstools import vs, core

field = {{field}}  # Field to keep (0=bottom, 1=top)
dh = {{dh}}  # Double height

clip = core.eedi3vk2.EEDI3(clip, field=field, dh=dh)
```

</details>

### IVTC (AI Fallback) 

Inverse telecine for film on DVD: rebuilds the original 23.976 frames losslessly, and uses Deep Deinterlace only on frames the field matching cannot fix. Better than deinterlacing a telecined source and dropping frames. Uses CUDA with TensorRT, CPU otherwise.

<details>
<summary>Show code</summary>

```python
# Inverse telecine back to film, with Deep Deinterlace only where it fails.
# Full Docs: https://github.com/vapoursynth/vivtc

tff          = {{tff}}    # Field order: True is top field first.
deinterlacer = [{{luma_deinterlacer}}, {{chroma_deinterlacer}}]  # Deep Deinterlace for frames IVTC cannot rebuild: 1 (DDD) or 2 (DeF), luma and chroma.


import vs_deepdeinterlace
_match = core.resize.Bicubic(clip, format=vs.YUV420P8) if clip.format.id != vs.YUV420P8 else clip

# Rebuild the film frames from matching fields. Matched on an 8-bit copy,
# output from the full-quality clip.
_matched = core.vivtc.VFM(_match, order=1 if tff else 0, clip2=clip)
_flags = core.vivtc.VFM(_match, order=1 if tff else 0)

# Frames VFM could not rebuild cleanly come out flagged _Combed. Only those
# are replaced, by Deep Deinterlace's first field of the same frame; the
# deinterlacer runs on no other frame.
_use_cuda = VK_BACKEND == "tensorrt"
_deint = vs_deepdeinterlace.YUV(clip, tff=tff, deinterlacer=deinterlacer, device="cuda" if _use_cuda else "cpu", fp16=_use_cuda)
_deint = core.std.SelectEvery(_deint, 2, 0)
_deint = core.resize.Point(_deint, format=clip.format.id) if _deint.format.id != clip.format.id else _deint
_fixed = core.std.FrameEval(_matched, lambda n, f: _deint if f.props.get("_Combed", 0) else _matched, prop_src=_flags)

# Drop the pulldown's repeated frame in each group of five: 29.97 to 23.976.
clip = core.vivtc.VDecimate(_flags, clip2=_fixed)
```

</details>

### NNEDI3 

Neural network-based deinterlacing/upscaling using NNEDI3

<details>
<summary>Show code</summary>

```python
# Neural network deinterlacer
# Full Docs: https://jaded-encoding-thaumaturgy.github.io/vs-jetpack/api/vsaa/deinterlacers/#vsaa.deinterlacers.NNEDI3

from vstools import vs, core
from vsaa import NNEDI3

tff = {{tff}}  # Field order (True=top field first, False=bottom field first)
double_rate = {{double_rate}}  # Double frame rate output
nsize = {{nsize}}  # Network size (0-6, larger=slower but better quality)
nns = {{nns}}  # Number of neurons (0-4, more neurons=better quality but slower)
qual = {{qual}}  # Quality (1=fast, 2=slow)

deinterlacer = NNEDI3(nsize=nsize, nns=nns, qual=qual, tff=tff, double_rate=double_rate)
clip = deinterlacer.deinterlace(clip)
```

</details>

### QTGMC (New) 

Quasi Temporal Gaussian Motion Compensated is an advanced deinterlacer with a wide range of features, including noise processing, support for repair of progressive material, precision source matching, shutter speed simulation, and more.

<details>
<summary>Show code</summary>

```python
# All default parameters for each stage exposed to see what is adjustable. These default are for best quality, not highest speed.
# Full Docs: https://jaded-encoding-thaumaturgy.github.io/vs-jetpack/api/vsdeinterlace/qtgmc/?h=sharpe#vsdeinterlace.qtgmc

from functools import partial
from vsdeinterlace.qtgmc import QTempGaussMC
from vsdenoise.fft import DFTTest
from vsdenoise.mvtools.presets import MVToolsPreset
from vsaa.deinterlacers import NNEDI3

clip = (
    # QTempGaussMC's constructor takes no clip/input_type anymore - it only
    # configures per-stage settings (InputType is gone; interlaced vs.
    # progressive is now inferred from the clip / the deinterlace() tff arg).
    # The clip and field order now go to deinterlace() at the end of the chain.
    QTempGaussMC()
    .prefilter(
        tr=2,
        sc_threshold=0.1,
        postprocess=QTempGaussMC.SearchPostProcess.GAUSSBLUR_EDGESOFTEN,
        strength=(1.9, 0.1),
        limit=(3, 7, 2),
        range_expansion_args=None,
        mask_shimmer_args={"erosion_distance": 0},  # ← was None
    )
    .analyze(
        force_tr=1,
        preset=MVToolsPreset.HQ_SAD,
        blksize=16,
        overlap=2,
        refine=1,
        thsad_recalc=None,
        thscd=(180, 38.5),
    )
    .denoise(
        tr=2,
        func=partial(DFTTest().denoise, sigma={{denoise_sigma}}),
        mode=QTempGaussMC.NoiseProcessMode.IDENTIFY,
        deint=QTempGaussMC.NoiseDeintMode.GENERATE,
        mc_denoise=True,
        stabilize=(0.6, 0.2),
        func_comp_args=None,
        stabilize_comp_args=None,
    )
    .basic(
        tr=2,
        thsad={{basic_thsad}},
        bobber=NNEDI3(nsize=1),
        noise_restore={{noise_restore}},
        degrain_args=None,
        mask_args=None,
        mask_shimmer_args={"erosion_distance": 0},
    )
    .source_match(
        tr=1,
        bobber=None,
        mode=QTempGaussMC.SourceMatchMode.NONE,
        similarity=0.5,
        enhance=0.5,
        degrain_args=None,
    )
    .lossless(
        mode=QTempGaussMC.LosslessMode.NONE,
    )
    .sharpen(
        mode=None,
        strength={{sharpen_strength}},
        clamp=1,
        thin=0.0,
    )
    .back_blend(
        mode=QTempGaussMC.BackBlendMode.BOTH,
        sigma=1.4,
    )
    .sharpen_limit(
        mode=None,
        radius=3,
        clamp=0,
        comp_args=None,
    )
    .final(
        tr=3,
        thsad={{final_thsad}},
        noise_restore=0.0,
        degrain_args=None,
        mask_shimmer_args={"erosion_distance": 0},  # ← was None
    )
    .motion_blur(
        shutter_angle=(180, 180),
        fps_divisor={{fps_divisor}},
        blur_args=None,
        mask_args={"ml": 4},
    )
    .deinterlace(clip, tff={{tff}})
)

original_clip = clip
```

</details>

### QTGMC (Old) 

High-quality motion-compensated deinterlacing (QTGMC)

<details>
<summary>Show code</summary>

```python
# High-quality deinterlacing with motion compensation
# From hybrid_filters/qtgmc.py
import sys
sys.path.insert(0, r'hybrid_filters')

# This bundled script still imports the old, deprecated `vsutil` package
# (superseded by vstools, which does not ship it). Shim it from vstools so
# the script can load without a separate PyPI dependency.
import types as _pytypes
if 'vsutil' not in sys.modules:
    import vstools as _vst
    _u = _pytypes.ModuleType('vsutil')
    for _n in ('depth', 'fallback', 'get_y', 'join', 'plane', 'scale_value', 'get_depth', 'get_w', 'split', 'iterate'):
        setattr(_u, _n, getattr(_vst, _n))
    _u.Dither = _vst.DitherType
    _t = _pytypes.ModuleType('vsutil.types')
    _t.Dither = _vst.DitherType
    class _Range(int):
        LIMITED, FULL = 0, 1
    _t.Range = _Range
    _t.resolve_enum = lambda enum, value, name, fn=None: None if value is None else enum(value)
    _u.types = _t
    sys.modules['vsutil'] = _u

from qtgmc import QTGMC

# qtgmc.py binds core.eedi3m.EEDI3 before it has decided whether the preset
# even uses EEDI3, so a missing eedi3m breaks every preset, 'Slower' included.
# And it is missing by design: EEDI3m.dll is superseded by the eedi3vk2 wheel
# (Vulkan) and removed at install. The script's detection only knows the older
# `eedi3vk` spelling, so answer to that name and translate the one argument the
# two plugins spell differently.
import qtgmc as _qtgmc
if not hasattr(_qtgmc.core, 'eedi3vk') and hasattr(core, 'eedi3vk2'):
    class _Eedi3vk:
        @staticmethod
        def EEDI3(clip, device=None, **kwargs):
            if device is not None and device >= 0:
                kwargs['device_index'] = device
            return core.eedi3vk2.EEDI3(clip, **kwargs)

    class _CoreWithEedi3vk:
        def __getattr__(self, name):
            return _Eedi3vk if name == 'eedi3vk' else getattr(core, name)

    _qtgmc.core = _CoreWithEedi3vk()

clip = QTGMC(clip, Preset={{preset}}, FPSDivisor={{fps_divisor}}, TFF={"auto": None, "tff": True, "bff": False}[{{tff}}])
```

</details>

### VIVTC 

Inverse telecine to convert 30i/60i back to original 24p film. If some frames stay combed, IVTC (AI Fallback) replaces just those.

<details>
<summary>Show code</summary>

```python
# Inverse telecine (30i to 24p conversion)
# Full Docs: https://github.com/vapoursynth/vivtc

order = {{order}}  # Field order (0=bottom first, 1=top first)

# VFM and VDecimate measure on 8-bit pictures, so they match on an 8-bit
# copy and output the full-quality clip (clip2): nothing is lost to the
# measuring. original_clip is left alone, so a later step reading "the
# source" still gets the source.
_match = core.resize.Bicubic(clip, format=vs.YUV420P8) if clip.format.id != vs.YUV420P8 else clip
_matched = core.vivtc.VFM(_match, order=order, clip2=clip)
clip = core.vivtc.VDecimate(core.vivtc.VFM(_match, order=order), clip2=_matched)
```

</details>


## Denoising

### DFTTest2 

Frequency domain denoising using DFT (Discrete Fourier Transform)

<details>
<summary>Show code</summary>

```python
# Frequency domain denoising
# From hybrid_filters/dfttest2.py
import sys
sys.path.insert(0, r'hybrid_filters')
from dfttest2 import DFTTest

clip = DFTTest(clip, sigma={{sigma}})
```

</details>

### DPIR Denoise/Deblock 

Deep Plug-and-Play Image Restoration is an AI spatial denoiser and deblocker.

<details>
<summary>Show code</summary>

```python
from vsmlrt import DPIR, DPIRModel
# Full Docs: https://github.com/AmusementClub/vs-mlrt/wiki/DPIR
# Models: DPIRModel.drunet_color, DPIRModel.drunet_deblocking_color

model       = getattr(DPIRModel, {{model}})
strength    = {{strength}}
fp16        = {{fp16}}
num_streams = {{num_streams}}
backend     = "auto"  # "tensorrt", "directml", "ncnn", or "auto" to use Vapourkit's global setting.

backend = vk_backend(backend, fp16=fp16, num_streams=num_streams)
clip = core.resize.Bilinear(clip, format=vs.RGBH if fp16 else vs.RGBS, matrix_in_s="709")
clip = DPIR(clip, strength=strength, model=model, backend=backend)
clip = core.resize.Point(clip, format=vs.YUV444P16, matrix_s="709")
```

</details>

### KNLMeans Denoise 

Non-local means denoising with GPU acceleration support

<details>
<summary>Show code</summary>

```python
# Non-local means denoising
# From hybrid_filters/denoise.py
import sys
sys.path.insert(0, r'hybrid_filters')

# This bundled script still imports the old, deprecated `vsutil` package
# (superseded by vstools, which does not ship it). Shim it from vstools so
# the script can load without a separate PyPI dependency.
import types as _pytypes
if 'vsutil' not in sys.modules:
    import vstools as _vst
    _u = _pytypes.ModuleType('vsutil')
    for _n in ('depth', 'fallback', 'get_y', 'join', 'plane', 'scale_value', 'get_depth', 'get_w', 'split', 'iterate'):
        setattr(_u, _n, getattr(_vst, _n))
    _u.Dither = _vst.DitherType
    _t = _pytypes.ModuleType('vsutil.types')
    _t.Dither = _vst.DitherType
    class _Range(int):
        LIMITED, FULL = 0, 1
    _t.Range = _Range
    _t.resolve_enum = lambda enum, value, name, fn=None: None if value is None else enum(value)
    _u.types = _t
    sys.modules['vsutil'] = _u

from denoise import KNLMeansCL

clip = KNLMeansCL(clip, d=(None if {{d}} < 0 else {{d}}), a=(None if {{a}} < 0 else {{a}}), s=(None if {{s}} < 0 else {{s}}), h=(None if {{h}} < 0 else {{h}}))
```

</details>

### MC_Degrain (Advanced) 

Motion Compensated Degrain - temporal denoising using motion compensation for high-quality noise reduction

<details>
<summary>Show code</summary>

```python
# Motion Compensated Degrain using MVTools
# Full Docs: https://jaded-encoding-thaumaturgy.github.io/vs-jetpack/api/vsdenoise/mvtools/

from vsdenoise import mc_degrain
from vsdenoise.mvtools.presets import MVToolsPreset

clip = mc_degrain(
    clip,
    vectors=None,           # Use internally generated motion vectors
    prefilter=None,         # Optional prefilter clip or function
    mfilter=None,           # Optional filtered clip for motion compensation
    preset=MVToolsPreset.HQ_SAD,  # Quality preset (HQ_SAD, FAST, etc.)
    tr={{tr}},                   # Temporal radius (1-3 recommended)
    blksize={{blksize}},             # Block size for motion estimation
    overlap_div={{overlap_div}},          # Block overlap divisor (was "overlap")
    refine={{refine}},               # Motion vector refinement iterations
    thsad={{thsad}},              # SAD threshold for denoising strength
    thsad_recalc=None,      # SAD threshold for recalculation
    limit=None,             # Pixel change limit
    thscd=None,             # Scene change detection threshold
    planes=None             # Planes to process (None = all)
)
```

</details>

### MC_Degrain (Simple) 

Motion Compensated Degrain - temporal denoising with motion compensation

<details>
<summary>Show code</summary>

```python
# Motion Compensated Degrain
# Docs: https://jaded-encoding-thaumaturgy.github.io/vs-jetpack/api/vsdenoise/mvtools/


from vsdenoise import mc_degrain
from vsdenoise.mvtools.presets import MVToolsPreset

clip = mc_degrain(
    clip,
    tr={{tr}},
    thsad={{thsad}},
    blksize={{blksize}},
    overlap_div={{overlap_div}},  # was "overlap"
    preset=MVToolsPreset.HQ_SAD
)
```

</details>

### NLM Denoise 

Non-Local Means Spatial Denoising Filter.

<details>
<summary>Show code</summary>

```python
# Full Docs: https://jaded-encoding-thaumaturgy.github.io/vs-jetpack/api/vsdenoise/nlm/

from vsdenoise import nl_means

clip = nl_means(clip, h={{h}}, tr={{tr}}, a={{a}}, s={{s}}, backend=nl_means.Backend.ISPC)
```

</details>

### NLM Denoise (CUDA) 

Non-Local Means Spatial Denoising Filter. Requires an Nvidia GPU.

<details>
<summary>Show code</summary>

```python
# Full Docs: https://jaded-encoding-thaumaturgy.github.io/vs-jetpack/api/vsdenoise/nlm/

from vsdenoise import nl_means

clip = nl_means(clip, h={{h}}, tr={{tr}}, a={{a}}, s={{s}}, backend=nl_means.Backend.CUDA)
```

</details>

### SMDegrain 

Pure temporal denoiser using MVTools with motion compensation

<details>
<summary>Show code</summary>

```python
# Simple MDegrain - Motion-compensated temporal denoising
# From hybrid_filters/smdegrain.py
import sys
sys.path.insert(0, r'hybrid_filters')
from smdegrain import SMDegrain

clip = SMDegrain(clip, tr={{tr}}, thSAD={{th_sad}}, RefineMotion={{refine_motion}}, contrasharp=None, plane={{plane}})
```

</details>

### SpotLess 

Strong temporal denoising optimized for removing spots and noise

<details>
<summary>Show code</summary>

```python
# Strong temporal denoising using MVTools
# From hybrid_filters/SpotLess.py
import sys
sys.path.insert(0, r'hybrid_filters')
from SpotLess import SpotLess

# The default smoother='tmedian' hardcodes the now-gone standalone tmedian
# plugin; the script's own 'zsmooth' option reaches the same
# TemporalMedian on the still-present zsmooth plugin.
clip = SpotLess(clip, radT={{rad_t}}, thsad={{thsad}}, chroma={{chroma}}, truemotion={{truemotion}}, smoother='zsmooth')
```

</details>

### STPresso 

Dampens grain slightly while maintaining original look using spatial and temporal filtering

<details>
<summary>Show code</summary>

```python
# Spatiotemporal grain dampening
# From hybrid_filters/degrain.py
import sys
sys.path.insert(0, r'hybrid_filters')

# This bundled script still imports the old, deprecated `vsutil` package
# (superseded by vstools, which does not ship it). Shim it from vstools so
# the script can load without a separate PyPI dependency.
import types as _pytypes
if 'vsutil' not in sys.modules:
    import vstools as _vst
    _u = _pytypes.ModuleType('vsutil')
    for _n in ('depth', 'fallback', 'get_y', 'join', 'plane', 'scale_value', 'get_depth', 'get_w', 'split', 'iterate'):
        setattr(_u, _n, getattr(_vst, _n))
    _u.Dither = _vst.DitherType
    _t = _pytypes.ModuleType('vsutil.types')
    _t.Dither = _vst.DitherType
    class _Range(int):
        LIMITED, FULL = 0, 1
    _t.Range = _Range
    _t.resolve_enum = lambda enum, value, name, fn=None: None if value is None else enum(value)
    _u.types = _t
    sys.modules['vsutil'] = _u

from degrain import STPresso

clip = STPresso(clip, limit={{limit}}, bias={{bias}}, RGmode={{rg_mode}}, tthr={{tthr}}, tlimit={{tlimit}}, tbias={{tbias}}, back={{back}})
```

</details>


## Effects

### Animate 

Framework for animated effects and crossfade transitions between filters

<details>
<summary>Show code</summary>

```python
# Apply animated effects and transitions
# From hybrid_filters/animate.py
import sys
sys.path.insert(0, r'hybrid_filters')
import animate

# Define your animation functions
# def effect1(clip): return clip.std.Convolution([1,2,1,2,4,2,1,2,1])
# def effect2(clip): return clip.std.Sobel()

# MAP = [
#     (0, 100), [effect1],
#     (101, 150), [animate.Crossfade(effect1, effect2)],
#     (151, 200), [effect2]
# ]
# clip = animate.run(clip, MAP)
```

</details>

### Fade In 

Fades in from black over specified number of frames

<details>
<summary>Show code</summary>

```python
# Fade from black at the start of clip
# From hybrid_filters/fade.py
import sys
sys.path.insert(0, r'hybrid_filters')
from fade import fadein

clip = fadein(clip, fadeframes={{fadeframes}})
```

</details>

### Fade Out 

Fades clip to black over specified number of frames

<details>
<summary>Show code</summary>

```python
# Fade to black at the end of clip
# From hybrid_filters/fade.py
import sys
sys.path.insert(0, r'hybrid_filters')
from fade import fadeout

clip = fadeout(clip, fadeframes={{fadeframes}})
```

</details>


## Frame Interpolation

### RIFE 

AI frame interpolation to increase frame rate.

<details>
<summary>Show code</summary>

```python
from vsmlrt import RIFE, RIFEModel
from vstools import sc_detect
import vs_tiletools

# Configuration
model = getattr(RIFEModel, {{model}})  # See available models at bottom
multi = {{multi}}                # Frame multiplier (2=double FPS, 3=triple, etc.)
fp16  = {{fp16}}             # FP16 precision
use_sc_detect = {{use_sc_detect}}     # Enable scene change detection for better quality
sc_threshold = {{sc_threshold}}       # Scene change detection threshold (higher = less sensitive)
backend = "auto"         # "tensorrt", "directml", "ncnn", or "auto" to use Vapourkit's global setting.

backend = vk_backend(backend, fp16=fp16)

# Scene detection (improves RIFE quality by preventing interpolation across scene changes)
if use_sc_detect:
    clip = sc_detect(clip, threshold=sc_threshold)

# Pad to multiple of 32 (required by RIFE)
clip = vs_tiletools.mod(clip, modulus=32, mode="mirror")

# Apply RIFE
clip = core.resize.Bilinear(clip, format=vs.RGBH if fp16 else vs.RGBS, matrix_in_s="709")
rife_input = clip
clip = RIFE(clip, multi=multi, model=model, backend=backend)
# Each new frame lasts its share of the source frame it starts from
clip = vk_interpolated_timing(clip, rife_input, multi)

# Crop back to original dimensions
clip = vs_tiletools.crop(clip)

# Available models:
# v4_0, v4_2, v4_3, v4_4, v4_5, v4_6, v4_7, v4_8, v4_9, v4_10
```

</details>


## Frame Manipulation

### Add Duplicates 

Detects frames with low temporal difference and duplicates the previous frame if below threshold

<details>
<summary>Show code</summary>

```python
# Detects a frame that barely differs from the one before it and shows that
# previous frame in its place.
#
# The bundled AddDuplicates.py is not used. It trims to clip.num_frames, an
# index one past the last frame, so it raised on every clip it was ever given;
# and it built the replacement by splicing around the frame, which needs three
# Trims and an edge case at each end for something that is one substitution.
#
# Here the comparison clip is the source delayed by one frame, so frame n of
# it is frame n-1 of the source. PlaneStatsDiff against it is exactly "how
# different is this frame from its predecessor", and the substitution is then
# a choice between two clips of the same length, with no arithmetic on frame
# indices and nothing to get wrong at the ends.

thresh = {{thresh}}   # PlaneStatsDiff below which a frame counts as a duplicate.

if clip.format.color_family not in (vs.YUV, vs.GRAY):
    raise ValueError("Add Duplicates only reads luma, so it needs a YUV or GRAY clip.")

# Held under its own name because the last line rebinds `clip`, and _pick is
# called at render time: a closure over `clip` would by then be pointing at
# the FrameEval node itself, and asking it for a frame asks it for a frame.
_source = clip
_previous = (_source[0] + _source)[:_source.num_frames]
_diff = core.std.PlaneStats(_source, _previous)


def _pick(n, f):
    diff = f.props["PlaneStatsDiff"]
    # Frame 0 has no predecessor, so it is never a duplicate of one.
    if n == 0 or diff > thresh:
        return _source.std.SetFrameProps(_DupApplied=False, _Diff=diff)
    return _previous.std.SetFrameProps(_DupApplied=True, _Diff=diff)


clip = core.std.FrameEval(_source, _pick, prop_src=_diff)
```

</details>

### Delete Frames 

Removes specified frames from the clip.

<details>
<summary>Show code</summary>

```python
# Full Docs: https://www.vapoursynth.com/doc/functions/video/deleteframes.html

clip = core.std.DeleteFrames(clip, frames=[int(x.strip()) for x in {{frames}}.split(",") if x.strip()])
```

</details>

### Duplicate Frames 

Duplicates specified frames.

<details>
<summary>Show code</summary>

```python
# Full Docs: https://www.vapoursynth.com/doc/functions/video/duplicateframes.html

clip = core.std.DuplicateFrames(clip, frames=[int(x.strip()) for x in {{frames}}.split(",") if x.strip()])
```

</details>

### Freeze Frame 

Freezes frames in specified ranges using a replacement frame

<details>
<summary>Show code</summary>

```python
# Freeze on a specific frame
# Full Docs: https://www.vapoursynth.com/doc/functions/video/freezeframes.html

first = {{first}}  # First frame to freeze
last = {{last}}  # Last frame to freeze
replacement = {{replacement}}  # Frame to use as replacement

clip = core.std.FreezeFrames(clip, first=[first], last=[last], replacement=[replacement])
```

</details>

### Replace Frames 

Replace specified frames with the same frames from another clip.

<details>
<summary>Show code</summary>

```python
# Full Docs: https://github.com/dnjulek/vapoursynth-zip/wiki/RFS

clip = core.vszip.RFS(clip, original_clip, frames=[int(x.strip()) for x in {{frames}}.split(",") if x.strip()])
```

</details>

### Temporal Pad (Extend) 

Extends a clip using various padding modes.

<details>
<summary>Show code</summary>

```python
# Full Docs: https://github.com/pifroggi/vs_tiletools?tab=readme-ov-file#tpad

# Set pad amounts here:
start = {{start}}
end   = {{end}}
mode  = {{mode}} # Mode can be mirror, loop, repeat, black, or a custom color in 8-bit scale [128, 128, 128].

import vs_tiletools
clip = vs_tiletools.extend(clip, start=start, end=end, mode=mode)
```

</details>


## Frame Rate

### Assume FPS 

Changes the reported FPS without modifying frames (reinterprets timing)

<details>
<summary>Show code</summary>

```python
# Change the FPS without dropping or duplicating frames
# Full Docs: https://www.vapoursynth.com/doc/functions/video/assumefps.html

fpsnum = {{fpsnum}}
fpsden = {{fpsden}}  # 23.976 fps

clip = core.std.AssumeFPS(clip, fpsnum=fpsnum, fpsden=fpsden)
```

</details>

### Change FPS 

Convert framerate efficiently using precomputed lookup table for long clips

<details>
<summary>Show code</summary>

```python
# Efficient framerate conversion for very long clips
# From hybrid_filters/ChangeFPS.py
import sys
sys.path.insert(0, r'hybrid_filters')
from ChangeFPS import ChangeFPS

clip = ChangeFPS(clip, target_fps_num={{target_fps_num}}, target_fps_den={{target_fps_den}})
```

</details>

### Select Every 

Selects every Nth frame from the clip to reduce frame rate

<details>
<summary>Show code</summary>

```python
# Select every Nth frame
# Full Docs: https://www.vapoursynth.com/doc/functions/video/selectevery.html

cycle = {{cycle}}  # Take 1 frame every N frames
offsets = {{offsets}}  # Which frame in the cycle to take

clip = core.std.SelectEvery(clip, cycle=cycle, offsets=[offsets])
```

</details>

### sRestore 

Restores the original frame rate by dropping duplicate and blended frames, e.g. after a bob deinterlacer. Defaults to NTSC film (23.976); set frate = None for a PAL show converted to NTSC (25).

<details>
<summary>Show code</summary>

```python
# Restore original framerate from telecined/decimated content
# From hybrid_filters/srestore.py

# The frame rate to restore. None restores 25 fps from a 59.94 or 29.97 clip:
# right for a PAL show converted to NTSC, wrong for NTSC film, which is 24000/1001.
_frate_parts = {{frate}}.split("/")
frate = float(_frate_parts[0]) / float(_frate_parts[1]) if len(_frate_parts) == 2 else float(_frate_parts[0])
import sys
sys.path.insert(0, r'hybrid_filters')

# This bundled script still imports the old, deprecated `vsutil` package
# (superseded by vstools, which does not ship it). Shim it from vstools so
# the script can load without a separate PyPI dependency.
import types as _pytypes
if 'vsutil' not in sys.modules:
    import vstools as _vst
    _u = _pytypes.ModuleType('vsutil')
    for _n in ('depth', 'fallback', 'get_y', 'join', 'plane', 'scale_value', 'get_depth', 'get_w', 'split', 'iterate'):
        setattr(_u, _n, getattr(_vst, _n))
    _u.Dither = _vst.DitherType
    _t = _pytypes.ModuleType('vsutil.types')
    _t.Dither = _vst.DitherType
    class _Range(int):
        LIMITED, FULL = 0, 1
    _t.Range = _Range
    _t.resolve_enum = lambda enum, value, name, fn=None: None if value is None else enum(value)
    _u.types = _t
    sys.modules['vsutil'] = _u

from srestore import sRestoreMUVs

clip = sRestoreMUVs(clip, frate=frate, omode={{omode}}, mode={{mode}}, thresh={{thresh}})
```

</details>


## Frame Recovery

### Fill Duplicate Frames 

Detects and replaces duplicate frames with interpolated frames

<details>
<summary>Show code</summary>

```python
# Replace duplicate frames with interpolations
# From hybrid_filters/FillDuplicateFrames.py
import sys
sys.path.insert(0, r'hybrid_filters')
from FillDuplicateFrames import FillDuplicateFrames

fdf = FillDuplicateFrames(clip, mode='FillDuplicate', thresh={{thresh}}, method='SVP', debug={{debug}})
clip = fdf.out
```

</details>

### Replace Multiple Frames 

Replaces specified frame intervals with interpolated frames

<details>
<summary>Show code</summary>

```python
# Replace specified frame intervals with interpolation
# From hybrid_filters/ReplaceMultipleFrames.py
import sys
sys.path.insert(0, r'hybrid_filters')
from ReplaceMultipleFrames import ReplaceMultipleFrames

# Each interval must be at most 10 frames long (validate_intervals enforces
# this); the default example's second interval was 11 frames and always
# raised, on any clip.
# method='SVP' (the script's own default) hardcodes core.svp1, a proprietary
# plugin this pipeline never installs, and additionally requires YUV420P8
# input while this pipeline runs 16-bit - it would still fail per-interval
# even with a valid interval. method='MV' uses mvtools (already a dependency
# here) instead and has no such restriction.
import ast
rmf = ReplaceMultipleFrames(clip, intervals=ast.literal_eval({{intervals}}), method='MV', debug={{debug}})
clip = rmf.out
```

</details>


## Grain

### FGrain 

Very high quality and realistic grain generator that animates the grain, adds opacity options, and support for YUV. Grain is only applied to luma. Requires an Nvidia GPU.

<details>
<summary>Show code</summary>

```python
# Full Docs: https://github.com/pifroggi/vs_grain

iterations  = {{iterations}}  # Higher is more realistic, but slower.
size        = {{size}}  # Average size of grain particles.
deviation   = {{deviation}}  # size variation of grain particles. High values cause bad outputs, use with caution.
blur        = {{blur}}  # Generates smoother grain.
opacity     = [{{opacity_shadows}}, {{opacity_midtones}}, {{opacity_highlights}}]  # Grain opacity for [shadows, midtones, highlights].
num_streams = {{num_streams}}  # Number of parallel GPU streams.


import vs_grain
clip = vs_grain.fgrain(clip, iterations=iterations, size=size, deviation=deviation, blur=blur, opacity=opacity, num_streams=num_streams)
```

</details>

### Grain Stabilize 

Stabilizes film grain to reduce temporal flickering

<details>
<summary>Show code</summary>

```python
# Stabilize grain (make it less flickery)
# The rgvs plugin is gone; vsrgtools.remove_grain() wraps the zsmooth replacement.

from vsrgtools import remove_grain

# Temporal smoothing of grain
clip = remove_grain(clip, mode={{mode}})
```

</details>

### Grain Synth 

Adds film grain fitted to real sources. Apply after upscaling, at the final resolution. Outputs 4:4:4 to keep the chroma grain. Uses CUDA with TensorRT or CPU with NCNN/DirectML.

<details>
<summary>Show code</summary>

```python
model    = {{model}}  # "mega_v1" is stronger, harsher grain. "real_v5" is softer.
strength = {{strength}}        # Scales the grain. 1.0 is as fitted.
seed     = {{seed}}          # Same seed gives the same grain on every render.
backend  = "auto"     # "cpu", "cuda", or "auto" to use Vapourkit's global setting.


import vs_grainsynth
backend = backend.lower()
device = ("cuda" if VK_BACKEND == "tensorrt" else "cpu") if backend == "auto" else backend
clip = vs_grainsynth.grain(clip, model=model, strength=strength, seed=seed,
                           device=device, matrix_s="709",
                           output_format=vs.YUV444P16)
```

</details>


## Hybrid

### Add Duplicates 

Detects frames with low temporal difference and duplicates the previous frame if below threshold

<details>
<summary>Show code</summary>

```python
# Detects a frame that barely differs from the one before it and shows that
# previous frame in its place.
#
# The bundled AddDuplicates.py is not used. It trims to clip.num_frames, an
# index one past the last frame, so it raised on every clip it was ever given;
# and it built the replacement by splicing around the frame, which needs three
# Trims and an edge case at each end for something that is one substitution.
#
# Here the comparison clip is the source delayed by one frame, so frame n of
# it is frame n-1 of the source. PlaneStatsDiff against it is exactly "how
# different is this frame from its predecessor", and the substitution is then
# a choice between two clips of the same length, with no arithmetic on frame
# indices and nothing to get wrong at the ends.

thresh = {{thresh}}   # PlaneStatsDiff below which a frame counts as a duplicate.

if clip.format.color_family not in (vs.YUV, vs.GRAY):
    raise ValueError("Add Duplicates only reads luma, so it needs a YUV or GRAY clip.")

# Held under its own name because the last line rebinds `clip`, and _pick is
# called at render time: a closure over `clip` would by then be pointing at
# the FrameEval node itself, and asking it for a frame asks it for a frame.
_source = clip
_previous = (_source[0] + _source)[:_source.num_frames]
_diff = core.std.PlaneStats(_source, _previous)


def _pick(n, f):
    diff = f.props["PlaneStatsDiff"]
    # Frame 0 has no predecessor, so it is never a duplicate of one.
    if n == 0 or diff > thresh:
        return _source.std.SetFrameProps(_DupApplied=False, _Diff=diff)
    return _previous.std.SetFrameProps(_DupApplied=True, _Diff=diff)


clip = core.std.FrameEval(_source, _pick, prop_src=_diff)
```

</details>

### Animate 

Framework for animated effects and crossfade transitions between filters

<details>
<summary>Show code</summary>

```python
# Apply animated effects and transitions
# From hybrid_filters/animate.py
import sys
sys.path.insert(0, r'hybrid_filters')
import animate

# Define your animation functions
# def effect1(clip): return clip.std.Convolution([1,2,1,2,4,2,1,2,1])
# def effect2(clip): return clip.std.Sobel()

# MAP = [
#     (0, 100), [effect1],
#     (101, 150), [animate.Crossfade(effect1, effect2)],
#     (151, 200), [effect2]
# ]
# clip = animate.run(clip, MAP)
```

</details>

### Balance Borders 

Balances brightness at clip borders to fix edge artifacts

<details>
<summary>Show code</summary>

```python
# Balance border brightness (bbmod)
# From hybrid_filters/edge.py
import sys
sys.path.insert(0, r'hybrid_filters')
from edge import bbmod

clip = bbmod(clip, cTop={{c_top}}, cBottom={{c_bottom}}, cLeft={{c_left}}, cRight={{c_right}}, thresh={{thresh}}, blur={{blur}})
```

</details>

### Change FPS 

Convert framerate efficiently using precomputed lookup table for long clips

<details>
<summary>Show code</summary>

```python
# Efficient framerate conversion for very long clips
# From hybrid_filters/ChangeFPS.py
import sys
sys.path.insert(0, r'hybrid_filters')
from ChangeFPS import ChangeFPS

clip = ChangeFPS(clip, target_fps_num={{target_fps_num}}, target_fps_den={{target_fps_den}})
```

</details>

### CQTGMC 

Fast deinterlacing combining spatial and temporal methods

<details>
<summary>Show code</summary>

```python
# Fast deinterlacing with QTGMC-like quality
# From hybrid_filters/cqtgmc.py
import sys
sys.path.insert(0, r'hybrid_filters')
from cqtgmc import CQTGMC

clip = CQTGMC(clip, Sharpness={{sharpness}}, thSAD1={{th_sad1}}, thSAD2={{th_sad2}}, tff={{tff}}, openCL={{opencl}})
```

</details>

### Crop with Preview 

Previews crop regions with visual overlay guides

<details>
<summary>Show code</summary>

```python
# Preview crop regions with visual guides
# From hybrid_filters/CPreview.py
import sys
sys.path.insert(0, r'hybrid_filters')
from CPreview import CPreview

clip = CPreview(clip, CL={{cl}}, CR={{cr}}, CT={{ct}}, CB={{cb}}, Frame={{frame}}, Time={{time}}, Type={{preview_type}})
```

</details>

### DAA Anti-Aliasing 

Anti-aliasing with contra-sharpening by Didée, averages two independent interpolations

<details>
<summary>Show code</summary>

```python
# Didée's anti-aliasing with contra-sharpening
# From hybrid_filters/antiAliasing.py
import sys
sys.path.insert(0, r'hybrid_filters')
from antiAliasing import daa

clip = daa(clip)
```

</details>

### Debicubic 

Reverses bicubic upscaling to restore original resolution

<details>
<summary>Show code</summary>

```python
# Reverse bicubic upscaling
# The bundled descale.py wrapper calls a dispatcher (core.descale.Descale)
# that no longer exists on the native descale plugin, which now exposes
# Debicubic/Debilinear/Delanczos/... directly. vskernels wraps those natively
# and handles YUV chroma planes automatically, so use it instead.
from vskernels import Bicubic
from vstools import depth

src_depth = clip.format.bits_per_sample
clip = Bicubic(b={{b}}, c={{c}}).descale(depth(clip, 32), width={{width}}, height={{height}})
clip = depth(clip, src_depth)
```

</details>

### Debilinear 

Reverses bilinear upscaling to restore original resolution

<details>
<summary>Show code</summary>

```python
# Reverse bilinear upscaling
# The bundled descale.py wrapper calls a dispatcher (core.descale.Descale)
# that no longer exists on the native descale plugin. vskernels wraps the
# named descale entry points natively and handles YUV chroma automatically.
from vskernels import Bilinear
from vstools import depth

src_depth = clip.format.bits_per_sample
clip = Bilinear().descale(depth(clip, 32), width={{width}}, height={{height}})
clip = depth(clip, src_depth)
```

</details>

### Deblock QED 

Postprocessed deblocking using full frequencies on edges, DCT-lowpassed on interiors

<details>
<summary>Show code</summary>

```python
# Advanced deblocking with DCT-lowpass filtering
# From hybrid_filters/deblock.py
import sys
sys.path.insert(0, r'hybrid_filters')
from deblock import Deblock_QED

clip = Deblock_QED(clip, quant1={{quant1}}, quant2={{quant2}}, aOff1={{a_off1}}, bOff1={{b_off1}}, aOff2={{a_off2}}, bOff2={{b_off2}}, uv={{uv}})
```

</details>

### DeHalo Alpha (Old) 

Reduces halo artifacts with separate controls for dark and bright halos

<details>
<summary>Show code</summary>

```python
# Reduce halo artifacts from sharpening
# From hybrid_filters/dehalo.py
import sys
sys.path.insert(0, r'hybrid_filters')

# This bundled script still imports the old, deprecated `vsutil` package
# (superseded by vstools, which does not ship it). Shim it from vstools so
# the script can load without a separate PyPI dependency.
import types as _pytypes
if 'vsutil' not in sys.modules:
    import vstools as _vst
    _u = _pytypes.ModuleType('vsutil')
    for _n in ('depth', 'fallback', 'get_y', 'join', 'plane', 'scale_value', 'get_depth', 'get_w', 'split', 'iterate'):
        setattr(_u, _n, getattr(_vst, _n))
    _u.Dither = _vst.DitherType
    _t = _pytypes.ModuleType('vsutil.types')
    _t.Dither = _vst.DitherType
    class _Range(int):
        LIMITED, FULL = 0, 1
    _t.Range = _Range
    _t.resolve_enum = lambda enum, value, name, fn=None: None if value is None else enum(value)
    _u.types = _t
    sys.modules['vsutil'] = _u

from dehalo import DeHalo_alpha

clip = DeHalo_alpha(clip, rx={{rx}}, ry={{ry}}, darkstr={{darkstr}}, brightstr={{brightstr}}, lowsens={{lowsens}}, highsens={{highsens}}, ss={{ss}})
```

</details>

### Delanczos 

Reverses Lanczos upscaling to restore original resolution

<details>
<summary>Show code</summary>

```python
# Reverse Lanczos upscaling
# The bundled descale.py wrapper calls a dispatcher (core.descale.Descale)
# that no longer exists on the native descale plugin. vskernels wraps the
# named descale entry points natively and handles YUV chroma automatically.
from vskernels import Lanczos
from vstools import depth

src_depth = clip.format.bits_per_sample
clip = Lanczos(taps={{taps}}).descale(depth(clip, 32), width={{width}}, height={{height}})
clip = depth(clip, src_depth)
```

</details>

### Despline36 

Reverses Spline36 upscaling to restore original resolution

<details>
<summary>Show code</summary>

```python
# Reverse Spline36 upscaling
# The bundled descale.py wrapper calls a dispatcher (core.descale.Descale)
# that no longer exists on the native descale plugin. vskernels wraps the
# named descale entry points natively and handles YUV chroma automatically.
from vskernels import Spline36
from vstools import depth

src_depth = clip.format.bits_per_sample
clip = Spline36().descale(depth(clip, 32), width={{width}}, height={{height}})
clip = depth(clip, src_depth)
```

</details>

### DeSpot 

Removes temporal spots and artifacts using motion-compensated cleaning

<details>
<summary>Show code</summary>

```python
# Remove temporal spots and artifacts using motion compensation
# From hybrid_filters/artifacts.py
import sys
sys.path.insert(0, r'hybrid_filters')
from artifacts import DeSpot

clip = DeSpot(clip)
```

</details>

### DFTTest2 

Frequency domain denoising using DFT (Discrete Fourier Transform)

<details>
<summary>Show code</summary>

```python
# Frequency domain denoising
# From hybrid_filters/dfttest2.py
import sys
sys.path.insert(0, r'hybrid_filters')
from dfttest2 import DFTTest

clip = DFTTest(clip, sigma={{sigma}})
```

</details>

### Fade In 

Fades in from black over specified number of frames

<details>
<summary>Show code</summary>

```python
# Fade from black at the start of clip
# From hybrid_filters/fade.py
import sys
sys.path.insert(0, r'hybrid_filters')
from fade import fadein

clip = fadein(clip, fadeframes={{fadeframes}})
```

</details>

### Fade Out 

Fades clip to black over specified number of frames

<details>
<summary>Show code</summary>

```python
# Fade to black at the end of clip
# From hybrid_filters/fade.py
import sys
sys.path.insert(0, r'hybrid_filters')
from fade import fadeout

clip = fadeout(clip, fadeframes={{fadeframes}})
```

</details>

### Fill Duplicate Frames 

Detects and replaces duplicate frames with interpolated frames

<details>
<summary>Show code</summary>

```python
# Replace duplicate frames with interpolations
# From hybrid_filters/FillDuplicateFrames.py
import sys
sys.path.insert(0, r'hybrid_filters')
from FillDuplicateFrames import FillDuplicateFrames

fdf = FillDuplicateFrames(clip, mode='FillDuplicate', thresh={{thresh}}, method='SVP', debug={{debug}})
clip = fdf.out
```

</details>

### Fix Chroma Bleeding 

Fixes chroma bleeding artifacts with adjustable strength and blur options

<details>
<summary>Show code</summary>

```python
# Fix chroma bleeding artifacts
# From hybrid_filters/chromaBleeding.py
import sys
sys.path.insert(0, r'hybrid_filters')
from chromaBleeding import FixChromaBleedingMod

clip = FixChromaBleedingMod(clip, cx={{cx}}, cy={{cy}}, thr={{thr}}, strength={{strength}}, blur={{blur}})
```

</details>

### GradFun3 

Advanced debanding combined with resizers for better detail preservation

<details>
<summary>Show code</summary>

```python
# Advanced debanding with resizing support (GradFun3mod)
# From hybrid_filters/deband.py
import sys
sys.path.insert(0, r'hybrid_filters')
from deband import GradFun3

# thr_det is derived from thr, so thr has to be a name before the call rather
# than only a keyword inside it — as a bare name in the argument list it was a
# NameError every time, whatever the source.
thr = {{thr}}

clip = GradFun3(clip, thr=thr, radius={{radius}}, elast={{elast}}, mask={{mask}}, mode={{mode}}, ampo=1, ampn=0, pat=32, dyn={{dyn}}, staticnoise={{staticnoise}}, smode={{smode}}, thr_det=2 + round(max(thr - 0.35, 0) / 0.3), debug=False, planes=[0], bits=None)
```

</details>

### HQDering 

Applies deringing using a smart smoother near edges where ringing occurs

<details>
<summary>Show code</summary>

```python
# High-quality deringing using smart edge smoothing
# From hybrid_filters/dering.py
import sys
sys.path.insert(0, r'hybrid_filters')
from dering import HQDeringmod

clip = HQDeringmod(clip, mrad={{mrad}}, msmooth={{msmooth}}, incedge={{incedge}}, mthr={{mthr}}, thr={{thr}}, elast={{elast}}, show={{show}})
```

</details>

### Hysteria 

Darkens lines using edge detection and masking

<details>
<summary>Show code</summary>

```python
# Line darkening with edge masking
# From hybrid_filters/hysteria.py
import sys
sys.path.insert(0, r'hybrid_filters')
from hysteria import Hysteria

clip = Hysteria(clip, strength={{strength}}, usemask={{usemask}}, lowthresh={{lowthresh}}, highthresh={{highthresh}}, luma_cap={{luma_cap}})
```

</details>

### Killer Spots 

Removes spots from primitive videos using motion compensation

<details>
<summary>Show code</summary>

```python
# Aggressive spot removal for primitive videos
# From hybrid_filters/killerspots.py
import sys
sys.path.insert(0, r'hybrid_filters')
from killerspots import KillerSpots

clip = KillerSpots(clip, limit={{limit}}, advanced={{advanced}})
```

</details>

### KNLMeans Denoise 

Non-local means denoising with GPU acceleration support

<details>
<summary>Show code</summary>

```python
# Non-local means denoising
# From hybrid_filters/denoise.py
import sys
sys.path.insert(0, r'hybrid_filters')

# This bundled script still imports the old, deprecated `vsutil` package
# (superseded by vstools, which does not ship it). Shim it from vstools so
# the script can load without a separate PyPI dependency.
import types as _pytypes
if 'vsutil' not in sys.modules:
    import vstools as _vst
    _u = _pytypes.ModuleType('vsutil')
    for _n in ('depth', 'fallback', 'get_y', 'join', 'plane', 'scale_value', 'get_depth', 'get_w', 'split', 'iterate'):
        setattr(_u, _n, getattr(_vst, _n))
    _u.Dither = _vst.DitherType
    _t = _pytypes.ModuleType('vsutil.types')
    _t.Dither = _vst.DitherType
    class _Range(int):
        LIMITED, FULL = 0, 1
    _t.Range = _Range
    _t.resolve_enum = lambda enum, value, name, fn=None: None if value is None else enum(value)
    _u.types = _t
    sys.modules['vsutil'] = _u

from denoise import KNLMeansCL

clip = KNLMeansCL(clip, d=(None if {{d}} < 0 else {{d}}), a=(None if {{a}} < 0 else {{a}}), s=(None if {{s}} < 0 else {{s}}), h=(None if {{h}} < 0 else {{h}}))
```

</details>

### LSFmod Sharpen 

Limited sharpening with range and nonlinear modes to avoid oversharpening

<details>
<summary>Show code</summary>

```python
# Limited sharpening with multiple modes
# From hybrid_filters/sharpen.py
import sys
sys.path.insert(0, r'hybrid_filters')
from sharpen import LSFmod

clip = LSFmod(clip, strength={{strength}}, Smode={{smode}}, Lmode={{lmode}}, edgemode={{edgemode}}, overshoot={{overshoot}}, undershoot={{undershoot}})
```

</details>

### LUTDeCrawl 

Removes dot crawl artifacts from video

<details>
<summary>Show code</summary>

```python
# Remove dot crawl artifacts
# From hybrid_filters/decrawl.py
import sys
sys.path.insert(0, r'hybrid_filters')
from decrawl import LUTDeCrawl
from vstools import depth

# LUTDeCrawl only accepts 8-10 bit YUV, but the pipeline always hands filter
# steps 16-bit YUV. 10 rather than 8: the round trip quantises the whole
# picture, not just the dot crawl being removed, so it is worth taking the
# most the filter will accept.
src_depth = clip.format.bits_per_sample
clip = LUTDeCrawl(depth(clip, 10), ythresh={{ythresh}}, cthresh={{cthresh}}, maxdiff={{maxdiff}}, scnchg={{scnchg}}, usemaxdiff={{usemaxdiff}})
clip = depth(clip, src_depth)
```

</details>

### LUTDeRainbow 

Removes rainbow artifacts from video

<details>
<summary>Show code</summary>

```python
# Remove rainbow artifacts
# From hybrid_filters/derainbow.py
import sys
sys.path.insert(0, r'hybrid_filters')
from derainbow import LUTDeRainbow

clip = LUTDeRainbow(clip, cthresh={{cthresh}}, ythresh={{ythresh}}, y={{y}}, linkUV={{link_uv}})
```

</details>

### NNEDI3 Resample 

High-quality resampling using NNEDI3 edge-directed interpolation

<details>
<summary>Show code</summary>

```python
# High-quality resampling using NNEDI3
# From hybrid_filters/nnedi3_resample.py
import sys
sys.path.insert(0, r'hybrid_filters')
from nnedi3_resample import nnedi3_resample

clip = nnedi3_resample(clip, target_width={{target_width}}, target_height={{target_height}})
```

</details>

### NNEDI3 rpow2 

Enlarges images by powers of 2 using NNEDI3 with optional shift correction

<details>
<summary>Show code</summary>

```python
# Enlarge images by powers of 2 using NNEDI3
# Reimplemented from hybrid_filters/nnedi3_rpow2.py: it calls the deprecated
# Core.get_plugins() (removed from modern VapourSynth) just to check whether
# the classic CPU "nnedi3" plugin is present - which it no longer is, having
# been superseded by "znedi3" (a modern rewrite with the same nnedi3()
# function signature, used here instead).

def _nnedi3_rpow2(clip, rfactor=2, width=None, height=None, correct_shift=True, kernel="spline36",
                   nsize=0, nns=3, qual=None, etype=None, pscrn=None):
    if not hasattr(core, 'znedi3'):
        raise RuntimeError("nnedi3_rpow2: znedi3 plugin is required")
    if (correct_shift or clip.format.subsampling_h) and not hasattr(core, 'fmtc'):
        raise RuntimeError("nnedi3_rpow2: fmtconv plugin is required")

    width = width or clip.width * rfactor
    height = height or clip.height * rfactor
    hshift = 0.0
    vshift = -0.5
    pkdnnedi = dict(dh=True, nsize=nsize, nns=nns, qual=qual, etype=etype, pscrn=pscrn)
    pkdchroma = dict(kernel=kernel, sy=-0.5, planes=[2, 3, 3])

    tmp, times = 1, 0
    while tmp < rfactor:
        tmp *= 2
        times += 1
    if tmp != rfactor:
        raise ValueError("nnedi3_rpow2: rfactor must be a power of 2")

    last = clip
    for i in range(times):
        field = 1 if i == 0 else 0
        last = core.znedi3.nnedi3(last, field=field, **pkdnnedi)
        last = core.std.Transpose(last)
        if last.format.subsampling_w:
            field = 1
            hshift = hshift * 2 - 0.5
        else:
            hshift = -0.5
        last = core.znedi3.nnedi3(last, field=field, **pkdnnedi)
        last = core.std.Transpose(last)

    if clip.format.subsampling_h:
        last = core.fmtc.resample(last, w=last.width, h=last.height, **pkdchroma)
    if correct_shift is True:
        last = core.fmtc.resample(last, w=width, h=height, kernel=kernel, sx=hshift, sy=vshift)
    if last.format.id != clip.format.id:
        last = core.fmtc.bitdepth(last, csp=clip.format.id)
    return last


clip = _nnedi3_rpow2(clip, rfactor={{rfactor}}, correct_shift={{correct_shift}}, kernel={{kernel}})
```

</details>

### Overlay 

Overlays clips with various blend modes and positioning options

<details>
<summary>Show code</summary>

```python
# Overlay clips with different blend modes
# From hybrid_filters/misc.py
import sys
sys.path.insert(0, r'hybrid_filters')
from misc import Overlay

# overlay_clip = ...
# clip = Overlay(clip, overlay_clip, x=0, y=0, opacity=1.0, mode='normal')
```

</details>

### ProToon 

Processes cartoons/anime with line darkening, thinning and sharpening

<details>
<summary>Show code</summary>

```python
# Cartoon/anime processing with line darkening
# From hybrid_filters/proToon.py
import sys
sys.path.insert(0, r'hybrid_filters')
from proToon import proToon

clip = proToon(clip, strength={{strength}}, luma_cap={{luma_cap}}, threshold={{threshold}}, thinning={{thinning}}, sharpen={{sharpen}}, mask={{mask}})
```

</details>

### QTGMC (Old) 

High-quality motion-compensated deinterlacing (QTGMC)

<details>
<summary>Show code</summary>

```python
# High-quality deinterlacing with motion compensation
# From hybrid_filters/qtgmc.py
import sys
sys.path.insert(0, r'hybrid_filters')

# This bundled script still imports the old, deprecated `vsutil` package
# (superseded by vstools, which does not ship it). Shim it from vstools so
# the script can load without a separate PyPI dependency.
import types as _pytypes
if 'vsutil' not in sys.modules:
    import vstools as _vst
    _u = _pytypes.ModuleType('vsutil')
    for _n in ('depth', 'fallback', 'get_y', 'join', 'plane', 'scale_value', 'get_depth', 'get_w', 'split', 'iterate'):
        setattr(_u, _n, getattr(_vst, _n))
    _u.Dither = _vst.DitherType
    _t = _pytypes.ModuleType('vsutil.types')
    _t.Dither = _vst.DitherType
    class _Range(int):
        LIMITED, FULL = 0, 1
    _t.Range = _Range
    _t.resolve_enum = lambda enum, value, name, fn=None: None if value is None else enum(value)
    _u.types = _t
    sys.modules['vsutil'] = _u

from qtgmc import QTGMC

# qtgmc.py binds core.eedi3m.EEDI3 before it has decided whether the preset
# even uses EEDI3, so a missing eedi3m breaks every preset, 'Slower' included.
# And it is missing by design: EEDI3m.dll is superseded by the eedi3vk2 wheel
# (Vulkan) and removed at install. The script's detection only knows the older
# `eedi3vk` spelling, so answer to that name and translate the one argument the
# two plugins spell differently.
import qtgmc as _qtgmc
if not hasattr(_qtgmc.core, 'eedi3vk') and hasattr(core, 'eedi3vk2'):
    class _Eedi3vk:
        @staticmethod
        def EEDI3(clip, device=None, **kwargs):
            if device is not None and device >= 0:
                kwargs['device_index'] = device
            return core.eedi3vk2.EEDI3(clip, **kwargs)

    class _CoreWithEedi3vk:
        def __getattr__(self, name):
            return _Eedi3vk if name == 'eedi3vk' else getattr(core, name)

    _qtgmc.core = _CoreWithEedi3vk()

clip = QTGMC(clip, Preset={{preset}}, FPSDivisor={{fps_divisor}}, TFF={"auto": None, "tff": True, "bff": False}[{{tff}}])
```

</details>

### Replace Multiple Frames 

Replaces specified frame intervals with interpolated frames

<details>
<summary>Show code</summary>

```python
# Replace specified frame intervals with interpolation
# From hybrid_filters/ReplaceMultipleFrames.py
import sys
sys.path.insert(0, r'hybrid_filters')
from ReplaceMultipleFrames import ReplaceMultipleFrames

# Each interval must be at most 10 frames long (validate_intervals enforces
# this); the default example's second interval was 11 frames and always
# raised, on any clip.
# method='SVP' (the script's own default) hardcodes core.svp1, a proprietary
# plugin this pipeline never installs, and additionally requires YUV420P8
# input while this pipeline runs 16-bit - it would still fail per-interval
# even with a valid interval. method='MV' uses mvtools (already a dependency
# here) instead and has no such restriction.
import ast
rmf = ReplaceMultipleFrames(clip, intervals=ast.literal_eval({{intervals}}), method='MV', debug={{debug}})
clip = rmf.out
```

</details>

### Retinex Edge Mask 

Greatly improves edge detection accuracy in dark scenes using retinex algorithm

<details>
<summary>Show code</summary>

```python
# Improved edge detection for dark scenes using retinex
# From hybrid_filters/masked.py
import sys
sys.path.insert(0, r'hybrid_filters')
from masked import retinex_edgemask

clip = retinex_edgemask(clip, sigma={{sigma}}, draft={{draft}})
```

</details>

### SMDegrain 

Pure temporal denoiser using MVTools with motion compensation

<details>
<summary>Show code</summary>

```python
# Simple MDegrain - Motion-compensated temporal denoising
# From hybrid_filters/smdegrain.py
import sys
sys.path.insert(0, r'hybrid_filters')
from smdegrain import SMDegrain

clip = SMDegrain(clip, tr={{tr}}, thSAD={{th_sad}}, RefineMotion={{refine_motion}}, contrasharp=None, plane={{plane}})
```

</details>

### SpotLess 

Strong temporal denoising optimized for removing spots and noise

<details>
<summary>Show code</summary>

```python
# Strong temporal denoising using MVTools
# From hybrid_filters/SpotLess.py
import sys
sys.path.insert(0, r'hybrid_filters')
from SpotLess import SpotLess

# The default smoother='tmedian' hardcodes the now-gone standalone tmedian
# plugin; the script's own 'zsmooth' option reaches the same
# TemporalMedian on the still-present zsmooth plugin.
clip = SpotLess(clip, radT={{rad_t}}, thsad={{thsad}}, chroma={{chroma}}, truemotion={{truemotion}}, smoother='zsmooth')
```

</details>

### sRestore 

Restores the original frame rate by dropping duplicate and blended frames, e.g. after a bob deinterlacer. Defaults to NTSC film (23.976); set frate = None for a PAL show converted to NTSC (25).

<details>
<summary>Show code</summary>

```python
# Restore original framerate from telecined/decimated content
# From hybrid_filters/srestore.py

# The frame rate to restore. None restores 25 fps from a 59.94 or 29.97 clip:
# right for a PAL show converted to NTSC, wrong for NTSC film, which is 24000/1001.
_frate_parts = {{frate}}.split("/")
frate = float(_frate_parts[0]) / float(_frate_parts[1]) if len(_frate_parts) == 2 else float(_frate_parts[0])
import sys
sys.path.insert(0, r'hybrid_filters')

# This bundled script still imports the old, deprecated `vsutil` package
# (superseded by vstools, which does not ship it). Shim it from vstools so
# the script can load without a separate PyPI dependency.
import types as _pytypes
if 'vsutil' not in sys.modules:
    import vstools as _vst
    _u = _pytypes.ModuleType('vsutil')
    for _n in ('depth', 'fallback', 'get_y', 'join', 'plane', 'scale_value', 'get_depth', 'get_w', 'split', 'iterate'):
        setattr(_u, _n, getattr(_vst, _n))
    _u.Dither = _vst.DitherType
    _t = _pytypes.ModuleType('vsutil.types')
    _t.Dither = _vst.DitherType
    class _Range(int):
        LIMITED, FULL = 0, 1
    _t.Range = _Range
    _t.resolve_enum = lambda enum, value, name, fn=None: None if value is None else enum(value)
    _u.types = _t
    sys.modules['vsutil'] = _u

from srestore import sRestoreMUVs

clip = sRestoreMUVs(clip, frate=frate, omode={{omode}}, mode={{mode}}, thresh={{thresh}})
```

</details>

### Stabilize 

Stabilizes shaky video using motion estimation and compensation

<details>
<summary>Show code</summary>

```python
# Video stabilization using motion compensation
# From hybrid_filters/stabilize.py, reimplemented against MVTools' DePan
# family: the standalone "depan" plugin stabilize.py's Stab() hardcodes
# (core.depan.DePanEstimate/DePan) is gone. MVTools ships the same
# functionality as core.mv.DepanEstimate/DepanCompensate (mvtools is already
# a cross-platform PyPI dependency), just without DepanEstimate's old "range"
# parameter (dropped upstream, no direct substitute).
import sys
sys.path.insert(0, r'hybrid_filters')
from stabilize import AverageFrames

dxmax = {{dxmax}}
dymax = {{dymax}}
mirror = {{mirror}}

temp = AverageFrames(clip, weights=[1] * 15, scenechange=25 / 255)
if hasattr(core, 'zsmooth'):
    inter = core.std.Interleave([core.zsmooth.Repair(temp, AverageFrames(clip, weights=[1] * 3, scenechange=25 / 255), 1), clip])
else:
    inter = core.std.Interleave([core.rgvs.Repair(temp, AverageFrames(clip, weights=[1] * 3, scenechange=25 / 255), 1), clip])
mdata = core.mv.DepanEstimate(inter, trust=0, dxmax=dxmax, dymax=dymax)
last = core.mv.DepanCompensate(inter, data=mdata, offset=-1, mirror=mirror)
clip = last[::2]
```

</details>

### STPresso 

Dampens grain slightly while maintaining original look using spatial and temporal filtering

<details>
<summary>Show code</summary>

```python
# Spatiotemporal grain dampening
# From hybrid_filters/degrain.py
import sys
sys.path.insert(0, r'hybrid_filters')

# This bundled script still imports the old, deprecated `vsutil` package
# (superseded by vstools, which does not ship it). Shim it from vstools so
# the script can load without a separate PyPI dependency.
import types as _pytypes
if 'vsutil' not in sys.modules:
    import vstools as _vst
    _u = _pytypes.ModuleType('vsutil')
    for _n in ('depth', 'fallback', 'get_y', 'join', 'plane', 'scale_value', 'get_depth', 'get_w', 'split', 'iterate'):
        setattr(_u, _n, getattr(_vst, _n))
    _u.Dither = _vst.DitherType
    _t = _pytypes.ModuleType('vsutil.types')
    _t.Dither = _vst.DitherType
    class _Range(int):
        LIMITED, FULL = 0, 1
    _t.Range = _Range
    _t.resolve_enum = lambda enum, value, name, fn=None: None if value is None else enum(value)
    _u.types = _t
    sys.modules['vsutil'] = _u

from degrain import STPresso

clip = STPresso(clip, limit={{limit}}, bias={{bias}}, RGmode={{rg_mode}}, tthr={{tthr}}, tlimit={{tlimit}}, tbias={{tbias}}, back={{back}})
```

</details>

### Tweak 

Adjusts hue, saturation, brightness and contrast with coring support

<details>
<summary>Show code</summary>

```python
# Adjust hue, saturation, brightness and contrast
# From hybrid_filters/color.py
import sys
sys.path.insert(0, r'hybrid_filters')
from color import Tweak

# Tweak adds the brightness in the clip's own sample scale. It is set on a
# 0-255 scale and converted the way VapourSynth's resize converts 8-bit
# samples: x256 at 16-bit on limited range, x257 on full range (and on RGB
# with no range tagged), /255 on float. The range is each frame's _Range
# property, or limited for an untagged YUV/GRAY clip, as resize assumes.
brightness = {{brightness}}
_fmt = clip.format
_src = clip

def _brightness(full):
    if _fmt.sample_type == vs.FLOAT:
        return brightness / 255
    bits = _fmt.bits_per_sample
    return brightness * ((1 << bits) - 1) / 255 if full else brightness * (1 << (bits - 8))

def _vk_by_range(src, build):
    # build(full) makes the clip for one range; each frame gets the one for its range.
    if src.format.sample_type == vs.FLOAT:
        return build(True)
    limited, full = build(False), build(True)
    untagged_full = src.format.color_family == vs.RGB
    def _pick(n, f):
        tagged = f.props.get("_Range", f.props.get("_ColorRange"))
        is_full = untagged_full if tagged is None else int(tagged) == int(vs.RANGE_FULL)
        return full if is_full else limited
    return core.std.FrameEval(limited, _pick, prop_src=src, clip_src=[limited, full])

def _tweak(full):
    return Tweak(_src, hue=(None if {{hue}} == 0 else {{hue}}), sat=(None if {{sat}} == 1 else {{sat}}), bright=(None if brightness == 0 else _brightness(full)), cont=(None if {{cont}} == 1 else {{cont}}), coring={{coring}})

clip = _vk_by_range(_src, _tweak) if brightness != 0 else _tweak(True)
```

</details>

### Vinverse 

Small but effective function against residual combing by Didée

<details>
<summary>Show code</summary>

```python
# Remove residual combing artifacts
# From hybrid_filters/residual.py
import sys
sys.path.insert(0, r'hybrid_filters')
from residual import Vinverse

clip = Vinverse(clip, sstr={{sstr}}, amnt={{amnt}}, chroma={{chroma}}, scl={{scl}})
```

</details>


## Limiting

### Limit Filter 

Limits the difference between a filtered clip and its original to prevent over-filtering

<details>
<summary>Show code</summary>

```python
# Full Docs: https://jaded-encoding-thaumaturgy.github.io/vs-jetpack/api/vsrgtools/limit/

from vstools import vs, core

# vsrgtools no longer wraps this; call the native vszip plugin it used to
# delegate to. LimitFilter(flt, src, ref, dark_thr, bright_thr, elast, planes)
original = clip
# filtered = your_filter(clip)
# Limit how much the filter can change from original
thr = {{thr}}  # Threshold for limiting (applied to both dark and bright diffs)
elast = {{elast}}  # Elasticity
# clip = core.vszip.LimitFilter(filtered, original, dark_thr=thr, bright_thr=thr, elast=elast)

clip = core.vszip.LimitFilter(clip, clip, dark_thr=thr, bright_thr=thr, elast=elast)
```

</details>


## Lines

### Hysteria 

Darkens lines using edge detection and masking

<details>
<summary>Show code</summary>

```python
# Line darkening with edge masking
# From hybrid_filters/hysteria.py
import sys
sys.path.insert(0, r'hybrid_filters')
from hysteria import Hysteria

clip = Hysteria(clip, strength={{strength}}, usemask={{usemask}}, lowthresh={{lowthresh}}, highthresh={{highthresh}}, luma_cap={{luma_cap}})
```

</details>

### ProToon 

Processes cartoons/anime with line darkening, thinning and sharpening

<details>
<summary>Show code</summary>

```python
# Cartoon/anime processing with line darkening
# From hybrid_filters/proToon.py
import sys
sys.path.insert(0, r'hybrid_filters')
from proToon import proToon

clip = proToon(clip, strength={{strength}}, luma_cap={{luma_cap}}, threshold={{threshold}}, thinning={{thinning}}, sharpen={{sharpen}}, mask={{mask}})
```

</details>


## Masking

### Binarize Mask 

Converts a mask to pure black and white based on threshold

<details>
<summary>Show code</summary>

```python
# Full Docs: https://jaded-encoding-thaumaturgy.github.io/vs-jetpack/api/vsmasktools/utils/

from vsmasktools import Morpho

# Binarize a mask to pure black and white.
# binarize() moved onto the Morpho class; binarize_mask() is the variant meant
# for mask clips (every plane shares one value range).
# The threshold is on a 0-255 scale; binarize_mask takes it normalised (0-1)
# and scales it to the clip's bit depth itself.
threshold = {{threshold}}
clip = Morpho.binarize_mask(clip, midthr=threshold / 255)
```

</details>

### Comb Mask 

Masks leftover combing from deinterlacing or inverse telecining.

<details>
<summary>Show code</summary>

```python
# Full Docs: https://github.com/dnjulek/vapoursynth-zip/wiki/CombMask

gray = core.resize.Point(clip, format=vs.GRAY8)
clip = core.vszip.CombMask(gray, cthresh={{cthresh}}, mthresh={{mthresh}}, expand={{expand}}, metric={{metric}})
```

</details>

### Comb Mask MT 

Masks leftover combing from deinterlacing or inverse telecining.

<details>
<summary>Show code</summary>

```python
# Full Docs: https://github.com/dnjulek/vapoursynth-zip/wiki/CombMaskMT

gray = core.resize.Point(clip, format=vs.GRAY8)
clip = core.vszip.CombMaskMT(gray, thY1={{thY1}}, thY2={{thY2}})
```

</details>

### Detail Mask 

Creates a mask highlighting detailed/textured areas in the clip

<details>
<summary>Show code</summary>

```python
# Full Docs: https://jaded-encoding-thaumaturgy.github.io/vs-jetpack/api/vsmasktools/details/

from vsmasktools import detail_mask

# Create a mask highlighting detailed areas
# rxsigma was folded into a single sigma control upstream; there is no
# separate "rx" pass anymore.
sigma = {{sigma}}
clip = detail_mask(clip, sigma=sigma)
```

</details>

### Difference Mask 

Creates a mask showing the difference between two clips

<details>
<summary>Show code</summary>

```python
# Full Docs: https://jaded-encoding-thaumaturgy.github.io/vs-jetpack/api/vsmasktools/diff/

from vsmasktools import Morpho
from vsexprtools import norm_expr

# vsmasktools dropped its generic two-clip diff_mask() in favor of specialized
# helpers (credits/rescale detection). Rebuild the plain "absolute difference,
# optionally binarized" mask by hand.
clip_a = clip
clip_b = clip  # Replace with your second clip
threshold = {{threshold}}  # 0-255 scale; 0 leaves the raw abs-diff unbinarized
clip = norm_expr([clip_a, clip_b], "x y - abs")
if threshold > 0:
    clip = Morpho.binarize_mask(clip, midthr=threshold / 255)  # binarize_mask takes 0-1
```

</details>

### Edge Mask 

Masks edges in white with various edge detection algorithms. By default a Canny edge map: thin white edges on black.

<details>
<summary>Show code</summary>

```python
# Full Docs: https://github.com/HomeOfVapourSynthEvolution/VapourSynth-TCanny

# The defaults are the plugin's own: a Canny edge map (mode 0) from the
# Prewitt operator after a sigma 1.5 blur, with TCanny's hysteresis
# thresholds (8 and 1 on the 8-bit scale, scaled to the clip's depth).
# Mode 1 writes the gradient magnitude instead, a soft mask whose brightness
# follows edge strength: Prewitt gives 1.5x the step across an edge, Sobel 4x
# and Scharr 16x, clamped to white, so raise Scale or pick Sobel/Scharr for a
# brighter mask.
gray = core.std.ShufflePlanes(clip, planes=0, colorfamily=vs.GRAY)
clip = core.tcanny.TCanny(gray, sigma={{sigma}}, mode={{mode}}, op={{op}}, scale={{scale}})
```

</details>

### Farid Edge Mask 

Creates high-quality edge mask using Farid 5x5 edge detection

<details>
<summary>Show code</summary>

```python
# Full Docs: https://jaded-encoding-thaumaturgy.github.io/vs-jetpack/api/vsmasktools/edge/

from vsmasktools import Farid

# Create edge mask using Farid edge detection (high quality)
# Thresholds are on a 0-255 scale; vsmasktools takes them normalised (0-1).
mask = Farid().edgemask(clip, lthr={{low_threshold}} / 255, hthr={{high_threshold}} / 255, multi={{multi}})
clip = mask
```

</details>

### FDoG Edge Mask 

Creates stylized edge mask using Flow-based Difference of Gaussians (FDoG)

<details>
<summary>Show code</summary>

```python
# Full Docs: https://jaded-encoding-thaumaturgy.github.io/vs-jetpack/api/vsmasktools/edge/

from vsmasktools import FDoG

# Create edge mask using Flow-based Difference of Gaussians
# Thresholds are on a 0-255 scale; vsmasktools takes them normalised (0-1).
mask = FDoG().edgemask(clip, lthr={{low_threshold}} / 255, hthr={{high_threshold}} / 255, multi={{multi}})
clip = mask
```

</details>

### FreyChen Edge Mask 

Creates edge mask using Frei-Chen G41 edge detection operator

<details>
<summary>Show code</summary>

```python
# Full Docs: https://jaded-encoding-thaumaturgy.github.io/vs-jetpack/api/vsmasktools/edge/

from vsmasktools import FreyChenG41

# Create edge mask using Frei-Chen edge detection
# Thresholds are on a 0-255 scale; vsmasktools takes them normalised (0-1).
mask = FreyChenG41().edgemask(clip, lthr={{low_threshold}} / 255, hthr={{high_threshold}} / 255, multi={{multi}})
clip = mask
```

</details>

### Luma Mask 

Creates a mask based on luma/brightness values in the clip

<details>
<summary>Show code</summary>

```python
# Full Docs: https://jaded-encoding-thaumaturgy.github.io/vs-jetpack/api/vsmasktools/masks/

from vsmasktools import luma_mask

# Create a mask based on luma values.
# Thresholds are now normalized 0.0-1.0 (32-bit float scale) instead of raw
# pixel values, so they no longer depend on the working bit depth.
thr_lo = {{thr_lo}}  # Low threshold (black)
thr_hi = {{thr_hi}}  # High threshold (white)
clip = luma_mask(clip, thr_lo=thr_lo, thr_hi=thr_hi)
```

</details>

### Maximum 

Expands (dilates) a mask by growing bright regions

<details>
<summary>Show code</summary>

```python
# Full Docs: https://jaded-encoding-thaumaturgy.github.io/vs-jetpack/api/vsmasktools/morpho/

from vsmasktools import Morpho

# Expand (dilate) a mask. expand() moved onto Morpho and now takes explicit
# horizontal/vertical iteration counts instead of a single "iterations".
iterations = {{iterations}}
clip = Morpho.expand(clip, sw=iterations, sh=iterations)
```

</details>

### Maximum then Minimum 

Inflates a mask by expanding then inpanding to smooth edges

<details>
<summary>Show code</summary>

```python
# Full Docs: https://jaded-encoding-thaumaturgy.github.io/vs-jetpack/api/vsmasktools/morpho/

from vsmasktools import Morpho

# "Inflate" here means the classic expand-then-inpand (morphological closing),
# not the Morpho.inflate() averaging filter of the same name (that's a
# different, unrelated operation std.Inflate always was). Morpho.closing is
# the direct replacement: dilation followed by erosion.
iterations = {{iterations}}
clip = Morpho.closing(clip, iterations=iterations)
```

</details>

### Minimum 

Inpands (erodes) a mask by shrinking bright regions

<details>
<summary>Show code</summary>

```python
# Full Docs: https://jaded-encoding-thaumaturgy.github.io/vs-jetpack/api/vsmasktools/morpho/

from vsmasktools import Morpho

# Inpand (erode) a mask. inpand() moved onto Morpho and now takes explicit
# horizontal/vertical iteration counts instead of a single "iterations".
iterations = {{iterations}}
clip = Morpho.inpand(clip, sw=iterations, sh=iterations)
```

</details>

### Minimum then Maximum 

Deflates a mask by inpanding then expanding to remove small details

<details>
<summary>Show code</summary>

```python
# Full Docs: https://jaded-encoding-thaumaturgy.github.io/vs-jetpack/api/vsmasktools/morpho/

from vsmasktools import Morpho

# "Deflate" here means the classic inpand-then-expand (morphological opening),
# not the Morpho.deflate() averaging filter of the same name (that's a
# different, unrelated operation std.Deflate always was). Morpho.opening is
# the direct replacement: erosion followed by dilation.
iterations = {{iterations}}
clip = Morpho.opening(clip, iterations=iterations)
```

</details>

### Motion Mask 

Creates a mask of moving pixels. Every output pixel will be set to the absolute difference between the current frame and the previous frame.

<details>
<summary>Show code</summary>

```python
# Full Docs: https://github.com/dubhater/vapoursynth-motionmask

gray = core.std.ShufflePlanes(clip, planes=0, colorfamily=vs.GRAY)
clip = core.motionmask.MotionMask(gray, th1=[{{th1}}, {{th1}}, {{th1}}], th2=[{{th2}}, {{th2}}, {{th2}}], tht={{tht}}, sc_value={{sc_value}})
```

</details>

### Normalize Mask 

Normalizes a mask to use the full value range (stretches contrast)

<details>
<summary>Show code</summary>

```python
# Full Docs: https://jaded-encoding-thaumaturgy.github.io/vs-jetpack/api/vsexprtools/

from vsexprtools import norm_expr

# vsmasktools.normalize_mask used to do this; it now conforms a mask spec to a
# reference clip's format and range instead, which is a different job and not
# the one this filter is named after. Stretching to full range is a couple of
# lines, so it is done here rather than renaming the filter to match whatever
# upstream moved on to.
#
# PlaneStats gives the floor and ceiling per frame, so the stretch follows the
# picture rather than assuming a range. The `1 max` guards a flat frame, where
# max - min is zero and the division would otherwise be by nothing.
clip = norm_expr(
    core.std.PlaneStats(clip),
    "x x.PlaneStatsMin - x.PlaneStatsMax x.PlaneStatsMin - 1 max / range_max *",
)
```

</details>

### Prewitt Edge Mask 

Creates an edge mask using Prewitt edge detection from vsmasktools

<details>
<summary>Show code</summary>

```python
# Full Docs: https://jaded-encoding-thaumaturgy.github.io/vs-jetpack/api/vsmasktools/edge/

from vsmasktools import Prewitt

# Create edge mask using Prewitt edge detection
# Thresholds are on a 0-255 scale; vsmasktools takes them normalised (0-1).
mask = Prewitt().edgemask(clip, lthr={{low_threshold}} / 255, hthr={{high_threshold}} / 255, multi={{multi}})
clip = mask
```

</details>

### Retinex Edge Mask 

Greatly improves edge detection accuracy in dark scenes using retinex algorithm

<details>
<summary>Show code</summary>

```python
# Improved edge detection for dark scenes using retinex
# From hybrid_filters/masked.py
import sys
sys.path.insert(0, r'hybrid_filters')
from masked import retinex_edgemask

clip = retinex_edgemask(clip, sigma={{sigma}}, draft={{draft}})
```

</details>

### Ridge Mask 

Creates a ridge mask for detecting lines and edges from vsmasktools

<details>
<summary>Show code</summary>

```python
# Full Docs: https://jaded-encoding-thaumaturgy.github.io/vs-jetpack/api/vsmasktools/edge/

from vsmasktools import Sobel

# RidgeDetect is now an abstract base class; Sobel is a concrete ridge-capable
# detector (same choice as the "Sobel Edge Mask" template).
# Thresholds are on a 0-255 scale; vsmasktools takes them normalised (0-1).
mask = Sobel().ridgemask(clip, lthr={{low_threshold}} / 255, hthr={{high_threshold}} / 255, multi={{multi}})
clip = mask
```

</details>

### Scharr Edge Mask 

Creates an edge mask using Scharr edge detection (improved Sobel) from vsmasktools

<details>
<summary>Show code</summary>

```python
# Full Docs: https://jaded-encoding-thaumaturgy.github.io/vs-jetpack/api/vsmasktools/edge/

from vsmasktools import Scharr

# Create edge mask using Scharr edge detection
# Thresholds are on a 0-255 scale; vsmasktools takes them normalised (0-1).
mask = Scharr().edgemask(clip, lthr={{low_threshold}} / 255, hthr={{high_threshold}} / 255, multi={{multi}})
clip = mask
```

</details>

### Sobel Edge Mask 

Creates an edge mask using Sobel edge detection from vsmasktools

<details>
<summary>Show code</summary>

```python
# Full Docs: https://jaded-encoding-thaumaturgy.github.io/vs-jetpack/api/vsmasktools/edge/

from vsmasktools import Sobel

# Create edge mask using Sobel edge detection
# Thresholds are on a 0-255 scale; vsmasktools takes them normalised (0-1).
mask = Sobel().edgemask(clip, lthr={{low_threshold}} / 255, hthr={{high_threshold}} / 255, multi={{multi}})
clip = mask
```

</details>


## Overlays

### Frame Number 

Displays the current frame number on each frame

<details>
<summary>Show code</summary>

```python
# Display frame number on clip

clip = core.text.FrameNum(clip, alignment={{alignment}})
```

</details>

### Text Overlay 

Adds text overlay to the clip for annotations or debugging

<details>
<summary>Show code</summary>

```python
# Add text overlay to clip
# Full Docs: https://www.vapoursynth.com/doc/functions/video/text.html

text = {{text}}
alignment = {{alignment}}  # 1-9 (numpad layout: 7=top-left, 5=center, 3=bottom-right)

clip = core.text.Text(clip, text=text, alignment=alignment)
```

</details>


## Padding/Cropping

### Balance Borders 

Balances brightness at clip borders to fix edge artifacts

<details>
<summary>Show code</summary>

```python
# Balance border brightness (bbmod)
# From hybrid_filters/edge.py
import sys
sys.path.insert(0, r'hybrid_filters')
from edge import bbmod

clip = bbmod(clip, cTop={{c_top}}, cBottom={{c_bottom}}, cLeft={{c_left}}, cRight={{c_right}}, thresh={{thresh}}, blur={{blur}})
```

</details>

### Crop 

Crops a clip by the specified pixel amount, or removes padding added by Pad or Modulus when left at zero.

<details>
<summary>Show code</summary>

```python
# Full Docs: https://www.vapoursynth.com/doc/functions/video/crop_cropabs.html#std.Crop

# These public variables are supplied by Vapourkit. They can still be edited
# manually in the code editor, while the visual editor updates their values.
left   = {{crop_left}}
right  = {{crop_right}}
top    = {{crop_top}}
bottom = {{crop_bottom}}


if any((left, right, top, bottom)):
    step_w = 1 << clip.format.subsampling_w
    step_h = 1 << clip.format.subsampling_h
    if left % step_w == 0 and right % step_w == 0 and top % step_h == 0 and bottom % step_h == 0:
        clip = core.std.Crop(clip, left=left, right=right, top=top, bottom=bottom)
    else:
        out_w = clip.width - left - right
        out_h = clip.height - top - bottom
        if out_w <= 0 or out_h <= 0:
            raise ValueError(f"Crop removes the entire frame ({clip.width}x{clip.height}).")
        if out_w % step_w != 0 or out_h % step_h != 0:
            raise ValueError(
                f"Crop output {out_w}x{out_h} must be divisible by {step_w}x{step_h} "
                f"for {clip.format.name}. Adjust left/right or top/bottom by 1 px, or enable Mod 2 snap."
            )
        clip = core.resize.Spline36(
            clip,
            width=out_w,
            height=out_h,
            src_left=left,
            src_top=top,
            src_width=out_w,
            src_height=out_h,
        )
else:
    # Nothing set by hand, so take off whatever Pad or Modulus put on above,
    # rescaled if the clip was resized in between. The props only exist when
    # something actually padded, and vs_tiletools.crop raises without them, so
    # a chain that was never padded passes straight through.
    import vs_tiletools
    if "tiletools_padprops" in clip.get_frame(0).props:
        clip = vs_tiletools.crop(clip)
```

</details>

### Crop with Preview 

Previews crop regions with visual overlay guides

<details>
<summary>Show code</summary>

```python
# Preview crop regions with visual guides
# From hybrid_filters/CPreview.py
import sys
sys.path.insert(0, r'hybrid_filters')
from CPreview import CPreview

clip = CPreview(clip, CL={{cl}}, CR={{cr}}, CT={{ct}}, CB={{cb}}, Frame={{frame}}, Time={{time}}, Type={{preview_type}})
```

</details>

### Modulus 

Pads or crops a clip so width and height are multiples of the given modulus. Useful for AI models that have such input limitations.

<details>
<summary>Show code</summary>

```python
# Full Docs: https://github.com/pifroggi/vs_tiletools?tab=readme-ov-file#mod

modulus = {{modulus}}       # Makes the resolution a multiple of this.
mode    = {{mode}} # Modes to pad to the next upper multiple via can be mirror, wrap, repeat, fillmargins, fixborders, telea, ns, fsr, black, a custom color in 8-bit scale [128, 128, 128]. Or discard to crop to the next lower multiple.

import vs_tiletools
clip = vs_tiletools.mod(clip, modulus=modulus, mode=mode)
```

</details>

### Pad 

Pads a clip with various padding modes.

<details>
<summary>Show code</summary>

```python
# Full Docs: https://github.com/pifroggi/vs_tiletools?tab=readme-ov-file#pad

# Set pad amounts here:
left   = {{left}}
right  = {{right}}
top    = {{top}}
bottom = {{bottom}}
mode   = {{mode}} # Modes can be mirror, wrap, repeat, fillmargins, fixborders, telea, ns, fsr, black, or a custom color in 8-bit scale [128, 128, 128].


import vs_tiletools
clip = vs_tiletools.pad(clip, left=left, right=right, top=top, bottom=bottom, mode=mode)
```

</details>


## Resizing

### NNEDI3 Resample 

High-quality resampling using NNEDI3 edge-directed interpolation

<details>
<summary>Show code</summary>

```python
# High-quality resampling using NNEDI3
# From hybrid_filters/nnedi3_resample.py
import sys
sys.path.insert(0, r'hybrid_filters')
from nnedi3_resample import nnedi3_resample

clip = nnedi3_resample(clip, target_width={{target_width}}, target_height={{target_height}})
```

</details>

### NNEDI3 rpow2 

Enlarges images by powers of 2 using NNEDI3 with optional shift correction

<details>
<summary>Show code</summary>

```python
# Enlarge images by powers of 2 using NNEDI3
# Reimplemented from hybrid_filters/nnedi3_rpow2.py: it calls the deprecated
# Core.get_plugins() (removed from modern VapourSynth) just to check whether
# the classic CPU "nnedi3" plugin is present - which it no longer is, having
# been superseded by "znedi3" (a modern rewrite with the same nnedi3()
# function signature, used here instead).

def _nnedi3_rpow2(clip, rfactor=2, width=None, height=None, correct_shift=True, kernel="spline36",
                   nsize=0, nns=3, qual=None, etype=None, pscrn=None):
    if not hasattr(core, 'znedi3'):
        raise RuntimeError("nnedi3_rpow2: znedi3 plugin is required")
    if (correct_shift or clip.format.subsampling_h) and not hasattr(core, 'fmtc'):
        raise RuntimeError("nnedi3_rpow2: fmtconv plugin is required")

    width = width or clip.width * rfactor
    height = height or clip.height * rfactor
    hshift = 0.0
    vshift = -0.5
    pkdnnedi = dict(dh=True, nsize=nsize, nns=nns, qual=qual, etype=etype, pscrn=pscrn)
    pkdchroma = dict(kernel=kernel, sy=-0.5, planes=[2, 3, 3])

    tmp, times = 1, 0
    while tmp < rfactor:
        tmp *= 2
        times += 1
    if tmp != rfactor:
        raise ValueError("nnedi3_rpow2: rfactor must be a power of 2")

    last = clip
    for i in range(times):
        field = 1 if i == 0 else 0
        last = core.znedi3.nnedi3(last, field=field, **pkdnnedi)
        last = core.std.Transpose(last)
        if last.format.subsampling_w:
            field = 1
            hshift = hshift * 2 - 0.5
        else:
            hshift = -0.5
        last = core.znedi3.nnedi3(last, field=field, **pkdnnedi)
        last = core.std.Transpose(last)

    if clip.format.subsampling_h:
        last = core.fmtc.resample(last, w=last.width, h=last.height, **pkdchroma)
    if correct_shift is True:
        last = core.fmtc.resample(last, w=width, h=height, kernel=kernel, sx=hshift, sy=vshift)
    if last.format.id != clip.format.id:
        last = core.fmtc.bitdepth(last, csp=clip.format.id)
    return last


clip = _nnedi3_rpow2(clip, rfactor={{rfactor}}, correct_shift={{correct_shift}}, kernel={{kernel}})
```

</details>

### Resize (%) _(bundled template)_

Resizes the clip to new dimensions via a scale factor.

<details>
<summary>Show code</summary>

```python
# Use 0.5 for 50%, 2.0 for 200%, etc.
# Kernerls: point, bilinear, bicubic, lanczos, spline16, spline36, spline64

import basic_resize
clip = basic_resize.scale(clip, scale={{scale}}, kernel={{kernel}})
```

</details>

### Resize (Custom) _(bundled template)_

Resize example for advanced users.

<details>
<summary>Show code</summary>

```python
# The resizers have many additional resize parameters for advanced users.
# Full Docs: https://www.vapoursynth.com/doc/functions/video/resize.html

clip = core.resize.Bicubic(
    clip=clip,
    width={{width}},
    height={{height}},
    filter_param_a={{filter_param_a}},
    filter_param_b={{filter_param_b}},
    resample_filter_uv={{resample_filter_uv}},
    filter_param_a_uv={{filter_param_a_uv}},
    filter_param_b_uv={{filter_param_b_uv}},
    src_left={{src_left}},
    src_top={{src_top}},
    src_width=clip.width,
    src_height=clip.height,
)
```

</details>

### Resize (px) _(bundled template)_

Resizes the clip to new dimensions by providing them directly.

<details>
<summary>Show code</summary>

```python
# Enter a new width and height. Either both or just one.
# Kernels: point, bilinear, bicubic, lanczos, spline16, spline36, spline64

import basic_resize
clip = basic_resize.pixel(clip, width={{width}}, height={{height}}, kernel={{kernel}})
```

</details>


## Restoration

### Dot Crawl Reducer 

Spatial and temporal dot crawl reducer most effective in static or low motion scenes.

<details>
<summary>Show code</summary>

```python
# Full Docs: https://github.com/dnjulek/vapoursynth-zip/wiki/Checkmate
# This filter will reduce the depth to 8-bit during processing.

format8 = core.query_video_format(vs.YUV, vs.INTEGER, 8, clip.format.subsampling_w, clip.format.subsampling_h)
clip_new = core.resize.Point(clip, format=format8.id)
clip_new = core.vszip.Checkmate(clip_new, thr={{thr}}, tmax={{tmax}}, tthr2={{tthr2}})
clip = core.resize.Point(clip_new, format=clip.format.id)
```

</details>

### Fine Dehalo 

Advanced halo removal with masking and optional contra-sharpening to preserve line detail.

<details>
<summary>Show code</summary>

```python
import vsdehalo

# Full docs: https://jaded-encoding-thaumaturgy.github.io/vs-jetpack/api/vsdehalo/mask/?h=fined#vsdehalo.mask.fine_dehalo
# blur        Gaussian sigma or custom blur func. Tuple = per-iter,
#             list inside tuple = per-plane. Default: 1.4
# lowsens     Dehalo fully applied below this.  Default: 50.0
# highsens    Dehalo fully skipped above this.  Default: 50.0
# ss          Supersampling factor (1.0 = off). Tuple = per-iter. Default: 1.5
# darkstr     Dark halo strength (0.0–1.0+).    Default: 0.0
# brightstr   Bright halo strength (0.0–1.0+).  Default: 1.0
# rx / ry     Halo removal radius H/V (ry defaults to rx). Default: 2
# edgemask    Edge detector (default: Robinson3)
# thmi / thma Sharp edge selection ramp (strongest edges). Default: 80 / 128
# thlimi/thlima Weaker edge ramp for exclusion zones.       Default: 50 / 100
# exclude     Exclude close-together edges to avoid oversmooth. Default: True
# edgeproc    Blend raw edges back into mask (0 = off).     Default: 0.0
# contra      Contra-sharpening after dehalo (0 = off).     Default: 0.0
# pre_ss      NNEDI3 pre-upscale factor (power of 2).       Default: 1
# planes      Planes to process (0 = luma).                 Default: 0
# attach_masks Bake intermediate masks as frame props.      Default: False
#
# Masks after call: fine_dehalo.masks.MAIN | .EDGES | .SHARP_EDGES
#   .LARGE_EDGES | .IGNORE_DETAILS | .SHRINK | .SHRINK_EDGES_EXCL

clip = vsdehalo.fine_dehalo(
    clip,
    blur={{blur}},       lowsens={{lowsens}},     highsens={{highsens}},
    ss={{ss}},         darkstr={{darkstr}},      brightstr={{brightstr}},
    rx={{rx}},           ry=(None if {{ry}} <= 0 else {{ry}}),
    thmi=80,        thma=128,         thlimi=50,        thlima=100,
    exclude={{exclude}},   edgeproc={{edgeproc}},     contra={{contra}},
    pre_ss=1,       planes=0,         attach_masks=False,
)
```

</details>

### Guided Color Fix 

AI colour correction: matches the picture's colour to the source, a step you pick, or another release loaded as a side chain (Add filter → Load Video), while keeping its detail. Ships the 2x_bndl_anicc model (CC BY-NC-SA 4.0).

<details>
<summary>Show code</summary>

```python
# Matches the colour to the reference picked on the card, keeping the detail.

model       = "2x_bndl_anicc"  # The shipped model, or a path to your own PACC V4 .onnx, .safetensors or .pth.
fp16        = True
num_streams = 1
backend     = "auto"  # "tensorrt", "directml", "migraphx", or "auto" to use Vapourkit's global setting.

reference   = {{stage:source_id}}


import vs_guidedcolorfix
backend = vk_backend(backend, fp16=fp16, num_streams=num_streams)
clip = vs_guidedcolorfix.guided_color_fix(clip, reference, model=model, backend=backend)
```

</details>

### TemporalFix (AI) 

Adds Temporal Coherence to Single Image AI Upscaling Models. More accurate and faster than the classic version.

<details>
<summary>Show code</summary>

```python
# Full Docs: https://github.com/pifroggi/vs_temporalfix#temporalfix-ai-model

strength    = {{strength}}   # Suppression strength from 0.0-3.0. Higher is more aggressive, but may oversmooth.
exclude     = {{exclude}} or None  # Optionally exclude frame ranges, e.g. "[10 20] [600 900]"
backend     = "auto"  # "cpu", "cuda", "tensorrt", or "auto" to use Vapourkit's global setting.
tiles       = {{tiles}}     # More tiles reduces VRAM usage, but slower. Only useful on low-end hardware.
num_streams = {{num_streams}}     # Parallel TensorRT streams.


import vs_temporalfix
backend = backend.lower()
backend = ("tensorrt" if VK_BACKEND == "tensorrt" else "cpu") if backend == "auto" else backend
clip = core.resize.Bilinear(clip, format=vs.RGBH, matrix_in_s="709")
clip = vs_temporalfix.model(clip, strength=strength, exclude=exclude, backend=backend, tiles=tiles, num_streams=num_streams)
clip = core.resize.Point(clip, format=vs.YUV444P16, matrix_s="709")
```

</details>

### TemporalFix (Classic) 

Adds Temporal Coherence to Single Image AI Upscaling Models. This is the older cpu based version.

<details>
<summary>Show code</summary>

```python
# Full Docs: https://github.com/pifroggi/vs_temporalfix#temporalfix-classic
# Increase strength if the effect is not strong enough. Check the docs for a full explanation.

strength = {{strength}}    # Suppression strength. Higher is more aggressive, but may oversmooth or ghost.
tr       = {{tr}}      # Number of frames to average over.
denoise  = {{denoise}}  # Removes grain and low frequency noise/flicker left over by the main processing step. Only enable if these issues actually exist!
exclude  = {{exclude}} or None   # Optionally exclude frame ranges, e.g. "[10 20] [600 900]"
debug    = {{debug}}  # Shows areas that will not be fixed in pink.


import vs_temporalfix
clip = vs_temporalfix.classic(clip, strength=strength, tr=tr, denoise=denoise, exclude=exclude, debug=debug)
```

</details>

### Undistort 

Removes distortions, turbulance, heat haze, or similar. TensorRT is faster, but has less controls.

<details>
<summary>Show code</summary>

```python
# Full Docs: https://github.com/pifroggi/vs_undistort?tab=readme-ov-file#usage

temp_window    = {{temp_window}}  # Larger means better temporal averaging, but higher VRAM usage.
window_overlap = {{window_overlap}}   # Overlap between temporal windows. Smooths the seam between them, at a cost in speed.
interpolation  = {{interpolation}}  # "bicubic" is sharper, "bilinear" is softer.
backend        = "auto"  # "cpu", "cuda", "tensorrt", or "auto" to use Vapourkit's global setting.
tiles          = {{tiles}}   # More tiles reduces VRAM usage, but worsens spatial averaging.
overlap        = {{overlap}}   # Tile overlap. Increase if seams between tiles are noticable.


from vs_undistort import vs_undistort
backend = backend.lower()
backend = ("tensorrt" if VK_BACKEND == "tensorrt" else "cpu") if backend == "auto" else backend
clip = core.resize.Bilinear(clip, format=vs.RGBH, matrix_in_s="709")
clip = vs_undistort(clip, temp_window=temp_window, window_overlap=window_overlap, tiles=tiles, overlap=overlap, interpolation=interpolation, backend=backend)
clip = core.resize.Point(clip, format=vs.YUV444P16, matrix_s="709")
```

</details>

### Undistort (PyTorch) 

Removes distortions, turbulence, heat haze, or similar. Uses CUDA with TensorRT or CPU with NCNN/DirectML.

<details>
<summary>Show code</summary>

```python
# Full Docs: https://github.com/pifroggi/vs_undistort?tab=readme-ov-file#pytorch-backend

temp_window   = {{temp_window}}
tiles         = {{tiles}}
overlap       = {{overlap}}
interpolation = {{interpolation}}
backend       = "auto"  # "cpu", "cuda", or "auto" to use Vapourkit's global setting.


from vs_undistort import vs_undistort
backend = backend.lower()
backend = ("cuda" if VK_BACKEND == "tensorrt" else "cpu") if backend == "auto" else backend
clip = core.resize.Bilinear(clip, format=vs.RGBH, matrix_in_s=709)
clip = vs_undistort(clip, temp_window=temp_window, tiles=tiles, overlap=overlap, interpolation=interpolation, backend=backend)
clip = core.resize.Point(clip, format=vs.YUV444P16, matrix_s=709)
```

</details>

### Undistort (TensorRT) 

Removes distortions, turbulance, heat haze, or similar. TensorRT is faster, but has less controls.

<details>
<summary>Show code</summary>

```python
# Full Docs: https://github.com/pifroggi/vs_undistort?tab=readme-ov-file#tensorrt-backend

temp_window    = {{temp_window}}
window_overlap = {{window_overlap}}   # Overlap between temporal windows. Smooths the seam between them, at a cost in speed.
tiles          = {{tiles}}
overlap        = {{overlap}}
interpolation  = {{interpolation}}
engine_folder  = None  # Optional TensorRT engine-cache folder.
backend        = "auto"  # "cpu", "cuda", "tensorrt", or "auto" to use Vapourkit's global setting.


from vs_undistort import vs_undistort
backend = backend.lower()
backend = ("tensorrt" if VK_BACKEND == "tensorrt" else "cpu") if backend == "auto" else backend
clip = core.resize.Bilinear(clip, format=vs.RGBH, matrix_in_s=709)
clip = vs_undistort(clip, temp_window=temp_window, tiles=tiles, overlap=overlap, interpolation=interpolation, backend=backend, window_overlap=window_overlap, engine_folder=engine_folder)
clip = core.resize.Point(clip, format=vs.YUV444P16, matrix_s=709)
```

</details>


## Sharpening

### CAS Sharpen _(bundled template)_

Contrast Adaptive Sharpening Filter.

<details>
<summary>Show code</summary>

```python
# Full Docs: https://github.com/HomeOfVapourSynthEvolution/VapourSynth-CAS

clip = core.cas.CAS(clip, sharpness={{sharpness}}, planes=([0, 1, 2] if {{all_planes}} else 0))
```

</details>

### Contra Sharpening 

Applies contra-sharpening to limit sharpening and prevent over-sharpening artifacts

<details>
<summary>Show code</summary>

```python
# Full Docs: https://jaded-encoding-thaumaturgy.github.io/vs-jetpack/api/vsrgtools/contra/

from vsrgtools import contrasharpening

# Apply contra-sharpening to prevent over-sharpening
# Typically used after upscaling
original = clip  # Store original or downscaled version
# sharpened = your_sharpen_filter(clip)
# clip = contrasharpening(sharpened, original)

# For demonstration
clip = contrasharpening(clip, clip)
```

</details>

### Fast Line Darken 

Sharpens by selectively darkening lines while protecting dark areas

<details>
<summary>Show code</summary>

```python
# Full Docs: https://jaded-encoding-thaumaturgy.github.io/vs-jetpack/api/vsrgtools/sharp/

from vsrgtools import fast_line_darken

# Sharpen by darkening lines
strength = {{strength}}  # Line darkening amount
protection = {{protection}}  # Protect darkest lines
clip = fast_line_darken(clip, strength=strength, protection=protection)
```

</details>

### Fine Sharp 

Applies FineSharp - fast realtime sharpening optimized for 1080p

<details>
<summary>Show code</summary>

```python
# Full Docs: https://jaded-encoding-thaumaturgy.github.io/vs-jetpack/api/vsrgtools/sharp/

from vsrgtools import fine_sharp

# Apply FineSharp - realtime sharpening for high quality sources
mode = {{mode}}  # 0 or 1, weakest to strongest
sstr = {{sstr}}  # Sharpening strength
clip = fine_sharp(clip, mode=mode, sstr=sstr)
```

</details>

### LSFmod Sharpen 

Limited sharpening with range and nonlinear modes to avoid oversharpening

<details>
<summary>Show code</summary>

```python
# Limited sharpening with multiple modes
# From hybrid_filters/sharpen.py
import sys
sys.path.insert(0, r'hybrid_filters')
from sharpen import LSFmod

clip = LSFmod(clip, strength={{strength}}, Smode={{smode}}, Lmode={{lmode}}, edgemode={{edgemode}}, overshoot={{overshoot}}, undershoot={{undershoot}})
```

</details>

### SBR Sharpening 

Applies SBR sharpening - high-pass filter with re-blurred difference subtraction

<details>
<summary>Show code</summary>

```python
# Full Docs: https://jaded-encoding-thaumaturgy.github.io/vs-jetpack/api/vsrgtools/blur/

from vsrgtools import sbr

# Apply SBR (Subtract Blurred, then Re-blur) sharpening
radius = {{radius}}
clip = sbr(clip, radius=radius)
```

</details>

### Unsharp Mask 

Applies classic unsharp mask sharpening with adjustable strength

<details>
<summary>Show code</summary>

```python
# Full Docs: https://jaded-encoding-thaumaturgy.github.io/vs-jetpack/api/vsrgtools/sharp/

from vsrgtools import unsharpen

# Apply unsharp mask sharpening
strength = {{strength}}
clip = unsharpen(clip, strength=strength)
```

</details>

### Warp Sharp 

Aggressive edge-based sharpening using warp algorithm

<details>
<summary>Show code</summary>

```python
# Warp-based sharpening (strong effect)
# Full Docs: https://github.com/HomeOfVapourSynthEvolution/VapourSynth-AWarpSharp2
# The old warp plugin is gone; vsrgtools.awarpsharp() wraps its awarp (Vulkan)
# replacement. depth_h/depth_v replace the single "depth" magnitude.

from vsrgtools import awarpsharp

blur = {{blur}}  # Pre-blur amount (0-3)
warp_depth = {{warp_depth}}  # Warp depth (strength)

clip = awarpsharp(clip, blur=blur, depth_h=warp_depth, depth_v=warp_depth)
```

</details>


## Stabilization

### Stabilize 

Stabilizes shaky video using motion estimation and compensation

<details>
<summary>Show code</summary>

```python
# Video stabilization using motion compensation
# From hybrid_filters/stabilize.py, reimplemented against MVTools' DePan
# family: the standalone "depan" plugin stabilize.py's Stab() hardcodes
# (core.depan.DePanEstimate/DePan) is gone. MVTools ships the same
# functionality as core.mv.DepanEstimate/DepanCompensate (mvtools is already
# a cross-platform PyPI dependency), just without DepanEstimate's old "range"
# parameter (dropped upstream, no direct substitute).
import sys
sys.path.insert(0, r'hybrid_filters')
from stabilize import AverageFrames

dxmax = {{dxmax}}
dymax = {{dymax}}
mirror = {{mirror}}

temp = AverageFrames(clip, weights=[1] * 15, scenechange=25 / 255)
if hasattr(core, 'zsmooth'):
    inter = core.std.Interleave([core.zsmooth.Repair(temp, AverageFrames(clip, weights=[1] * 3, scenechange=25 / 255), 1), clip])
else:
    inter = core.std.Interleave([core.rgvs.Repair(temp, AverageFrames(clip, weights=[1] * 3, scenechange=25 / 255), 1), clip])
mdata = core.mv.DepanEstimate(inter, trust=0, dxmax=dxmax, dymax=dymax)
last = core.mv.DepanCompensate(inter, data=mdata, offset=-1, mirror=mirror)
clip = last[::2]
```

</details>

### Undistort 

Removes distortions, turbulance, heat haze, or similar. TensorRT is faster, but has less controls.

<details>
<summary>Show code</summary>

```python
# Full Docs: https://github.com/pifroggi/vs_undistort?tab=readme-ov-file#usage

temp_window    = {{temp_window}}  # Larger means better temporal averaging, but higher VRAM usage.
window_overlap = {{window_overlap}}   # Overlap between temporal windows. Smooths the seam between them, at a cost in speed.
interpolation  = {{interpolation}}  # "bicubic" is sharper, "bilinear" is softer.
backend        = "auto"  # "cpu", "cuda", "tensorrt", or "auto" to use Vapourkit's global setting.
tiles          = {{tiles}}   # More tiles reduces VRAM usage, but worsens spatial averaging.
overlap        = {{overlap}}   # Tile overlap. Increase if seams between tiles are noticable.


from vs_undistort import vs_undistort
backend = backend.lower()
backend = ("tensorrt" if VK_BACKEND == "tensorrt" else "cpu") if backend == "auto" else backend
clip = core.resize.Bilinear(clip, format=vs.RGBH, matrix_in_s="709")
clip = vs_undistort(clip, temp_window=temp_window, window_overlap=window_overlap, tiles=tiles, overlap=overlap, interpolation=interpolation, backend=backend)
clip = core.resize.Point(clip, format=vs.YUV444P16, matrix_s="709")
```

</details>

### Undistort (PyTorch) 

Removes distortions, turbulence, heat haze, or similar. Uses CUDA with TensorRT or CPU with NCNN/DirectML.

<details>
<summary>Show code</summary>

```python
# Full Docs: https://github.com/pifroggi/vs_undistort?tab=readme-ov-file#pytorch-backend

temp_window   = {{temp_window}}
tiles         = {{tiles}}
overlap       = {{overlap}}
interpolation = {{interpolation}}
backend       = "auto"  # "cpu", "cuda", or "auto" to use Vapourkit's global setting.


from vs_undistort import vs_undistort
backend = backend.lower()
backend = ("cuda" if VK_BACKEND == "tensorrt" else "cpu") if backend == "auto" else backend
clip = core.resize.Bilinear(clip, format=vs.RGBH, matrix_in_s=709)
clip = vs_undistort(clip, temp_window=temp_window, tiles=tiles, overlap=overlap, interpolation=interpolation, backend=backend)
clip = core.resize.Point(clip, format=vs.YUV444P16, matrix_s=709)
```

</details>

### Undistort (TensorRT) 

Removes distortions, turbulance, heat haze, or similar. TensorRT is faster, but has less controls.

<details>
<summary>Show code</summary>

```python
# Full Docs: https://github.com/pifroggi/vs_undistort?tab=readme-ov-file#tensorrt-backend

temp_window    = {{temp_window}}
window_overlap = {{window_overlap}}   # Overlap between temporal windows. Smooths the seam between them, at a cost in speed.
tiles          = {{tiles}}
overlap        = {{overlap}}
interpolation  = {{interpolation}}
engine_folder  = None  # Optional TensorRT engine-cache folder.
backend        = "auto"  # "cpu", "cuda", "tensorrt", or "auto" to use Vapourkit's global setting.


from vs_undistort import vs_undistort
backend = backend.lower()
backend = ("tensorrt" if VK_BACKEND == "tensorrt" else "cpu") if backend == "auto" else backend
clip = core.resize.Bilinear(clip, format=vs.RGBH, matrix_in_s=709)
clip = vs_undistort(clip, temp_window=temp_window, tiles=tiles, overlap=overlap, interpolation=interpolation, backend=backend, window_overlap=window_overlap, engine_folder=engine_folder)
clip = core.resize.Point(clip, format=vs.YUV444P16, matrix_s=709)
```

</details>


## Telecine

### IVTC (AI Fallback) 

Inverse telecine for film on DVD: rebuilds the original 23.976 frames losslessly, and uses Deep Deinterlace only on frames the field matching cannot fix. Better than deinterlacing a telecined source and dropping frames. Uses CUDA with TensorRT, CPU otherwise.

<details>
<summary>Show code</summary>

```python
# Inverse telecine back to film, with Deep Deinterlace only where it fails.
# Full Docs: https://github.com/vapoursynth/vivtc

tff          = {{tff}}    # Field order: True is top field first.
deinterlacer = [{{luma_deinterlacer}}, {{chroma_deinterlacer}}]  # Deep Deinterlace for frames IVTC cannot rebuild: 1 (DDD) or 2 (DeF), luma and chroma.


import vs_deepdeinterlace
_match = core.resize.Bicubic(clip, format=vs.YUV420P8) if clip.format.id != vs.YUV420P8 else clip

# Rebuild the film frames from matching fields. Matched on an 8-bit copy,
# output from the full-quality clip.
_matched = core.vivtc.VFM(_match, order=1 if tff else 0, clip2=clip)
_flags = core.vivtc.VFM(_match, order=1 if tff else 0)

# Frames VFM could not rebuild cleanly come out flagged _Combed. Only those
# are replaced, by Deep Deinterlace's first field of the same frame; the
# deinterlacer runs on no other frame.
_use_cuda = VK_BACKEND == "tensorrt"
_deint = vs_deepdeinterlace.YUV(clip, tff=tff, deinterlacer=deinterlacer, device="cuda" if _use_cuda else "cpu", fp16=_use_cuda)
_deint = core.std.SelectEvery(_deint, 2, 0)
_deint = core.resize.Point(_deint, format=clip.format.id) if _deint.format.id != clip.format.id else _deint
_fixed = core.std.FrameEval(_matched, lambda n, f: _deint if f.props.get("_Combed", 0) else _matched, prop_src=_flags)

# Drop the pulldown's repeated frame in each group of five: 29.97 to 23.976.
clip = core.vivtc.VDecimate(_flags, clip2=_fixed)
```

</details>

### VIVTC 

Inverse telecine to convert 30i/60i back to original 24p film. If some frames stay combed, IVTC (AI Fallback) replaces just those.

<details>
<summary>Show code</summary>

```python
# Inverse telecine (30i to 24p conversion)
# Full Docs: https://github.com/vapoursynth/vivtc

order = {{order}}  # Field order (0=bottom first, 1=top first)

# VFM and VDecimate measure on 8-bit pictures, so they match on an 8-bit
# copy and output the full-quality clip (clip2): nothing is lost to the
# measuring. original_clip is left alone, so a later step reading "the
# source" still gets the source.
_match = core.resize.Bicubic(clip, format=vs.YUV420P8) if clip.format.id != vs.YUV420P8 else clip
_matched = core.vivtc.VFM(_match, order=order, clip2=clip)
clip = core.vivtc.VDecimate(core.vivtc.VFM(_match, order=order), clip2=_matched)
```

</details>


## Temporal Smoothing

### Clense 

Removes temporal outliers (pixels that differ significantly from adjacent frames)

<details>
<summary>Show code</summary>

```python
# Temporal cleaning to remove outlier pixels
# The rgvs plugin is gone; vsrgtools.clense() wraps the zsmooth replacement.

from vsrgtools import clense

clip = clense(clip)
```

</details>

### Flux Smooth 

Applies temporal and spatial smoothing to reduce flickering and noise

<details>
<summary>Show code</summary>

```python
# Full Docs: https://jaded-encoding-thaumaturgy.github.io/vs-jetpack/api/vsrgtools/blur/

from vsrgtools import flux_smooth

# Apply temporal and spatial smoothing
temporal_threshold = {{temporal_threshold}}
spatial_threshold = {{spatial_threshold}}
clip = flux_smooth(clip, temporal_threshold=temporal_threshold, spatial_threshold=spatial_threshold)
```

</details>

### Temporal Median 

Applies temporal median filtering to remove outlier frames/pixels

<details>
<summary>Show code</summary>

```python
# Temporal median filter (removes outliers)
# The standalone tmedian plugin is gone; vsrgtools.median_blur() reaches the
# same zsmooth.TemporalMedian in its ConvMode.TEMPORAL mode.

from vsrgtools import median_blur
from vstools import ConvMode

radius = {{radius}}  # Temporal radius (frames before/after)

clip = median_blur(clip, radius=radius, mode=ConvMode.TEMPORAL)
```

</details>

### TemporalFix (AI) 

Adds Temporal Coherence to Single Image AI Upscaling Models. More accurate and faster than the classic version.

<details>
<summary>Show code</summary>

```python
# Full Docs: https://github.com/pifroggi/vs_temporalfix#temporalfix-ai-model

strength    = {{strength}}   # Suppression strength from 0.0-3.0. Higher is more aggressive, but may oversmooth.
exclude     = {{exclude}} or None  # Optionally exclude frame ranges, e.g. "[10 20] [600 900]"
backend     = "auto"  # "cpu", "cuda", "tensorrt", or "auto" to use Vapourkit's global setting.
tiles       = {{tiles}}     # More tiles reduces VRAM usage, but slower. Only useful on low-end hardware.
num_streams = {{num_streams}}     # Parallel TensorRT streams.


import vs_temporalfix
backend = backend.lower()
backend = ("tensorrt" if VK_BACKEND == "tensorrt" else "cpu") if backend == "auto" else backend
clip = core.resize.Bilinear(clip, format=vs.RGBH, matrix_in_s="709")
clip = vs_temporalfix.model(clip, strength=strength, exclude=exclude, backend=backend, tiles=tiles, num_streams=num_streams)
clip = core.resize.Point(clip, format=vs.YUV444P16, matrix_s="709")
```

</details>

### TemporalFix (Classic) 

Adds Temporal Coherence to Single Image AI Upscaling Models. This is the older cpu based version.

<details>
<summary>Show code</summary>

```python
# Full Docs: https://github.com/pifroggi/vs_temporalfix#temporalfix-classic
# Increase strength if the effect is not strong enough. Check the docs for a full explanation.

strength = {{strength}}    # Suppression strength. Higher is more aggressive, but may oversmooth or ghost.
tr       = {{tr}}      # Number of frames to average over.
denoise  = {{denoise}}  # Removes grain and low frequency noise/flicker left over by the main processing step. Only enable if these issues actually exist!
exclude  = {{exclude}} or None   # Optionally exclude frame ranges, e.g. "[10 20] [600 900]"
debug    = {{debug}}  # Shows areas that will not be fixed in pink.


import vs_temporalfix
clip = vs_temporalfix.classic(clip, strength=strength, tr=tr, denoise=denoise, exclude=exclude, debug=debug)
```

</details>


## Tiling

### Tile 

Splits each frame into tiles of fixed dimensions.

<details>
<summary>Show code</summary>

```python
# Full Docs: https://github.com/pifroggi/vs_tiletools?tab=readme-ov-file#tile

width   = {{width}}      # Width of each tile.
height  = {{height}}      # Height of each tile.
overlap = {{overlap}}       # Tile overlap.
padding = {{padding}} # Padding can be mirror, wrap, repeat, fillmargins, fixborders, telea, ns, fsr, black, a custom color in 8-bit scale [128, 128, 128], or discard to remove tiles that are too small.


import vs_tiletools
clip = vs_tiletools.tile(clip, width=width, height=height, overlap=overlap, padding=padding)
```

</details>

### Untile 

Automatically reassembles a clip tiled with the Tile filter, even if tiles were since resized.

<details>
<summary>Show code</summary>

```python
# Full Docs: https://github.com/pifroggi/vs_tiletools?tab=readme-ov-file#untile

fade = {{fade}}  # If fade is True, the overlap from the Tile filter will be used to feather/blend between the tiles to remove visible seams. If False, it will simply be cropped.


import vs_tiletools
clip = vs_tiletools.untile(clip, fade=fade)
```

</details>


## Transform

### Flip Horizontal 

Flips the clip horizontally (mirrors left to right)

<details>
<summary>Show code</summary>

```python
# Flip clip horizontally (mirror left-right)

clip = core.std.FlipHorizontal(clip)
```

</details>

### Flip Vertical 

Flips the clip vertically (mirrors top to bottom)

<details>
<summary>Show code</summary>

```python
# Flip clip vertically (mirror top-bottom)

clip = core.std.FlipVertical(clip)
```

</details>

### Transpose 

Transposes the clip (rotates 90 degrees and flips)

<details>
<summary>Show code</summary>

```python
# Transpose clip (swap width and height)

clip = core.std.Transpose(clip)
```

</details>

### Turn 180 

Rotates the clip 180 degrees (upside down)

<details>
<summary>Show code</summary>

```python
# Rotate clip 180 degrees

clip = core.std.Turn180(clip)
```

</details>


## Unresize

### Debicubic 

Reverses bicubic upscaling to restore original resolution

<details>
<summary>Show code</summary>

```python
# Reverse bicubic upscaling
# The bundled descale.py wrapper calls a dispatcher (core.descale.Descale)
# that no longer exists on the native descale plugin, which now exposes
# Debicubic/Debilinear/Delanczos/... directly. vskernels wraps those natively
# and handles YUV chroma planes automatically, so use it instead.
from vskernels import Bicubic
from vstools import depth

src_depth = clip.format.bits_per_sample
clip = Bicubic(b={{b}}, c={{c}}).descale(depth(clip, 32), width={{width}}, height={{height}})
clip = depth(clip, src_depth)
```

</details>

### Debilinear 

Reverses bilinear upscaling to restore original resolution

<details>
<summary>Show code</summary>

```python
# Reverse bilinear upscaling
# The bundled descale.py wrapper calls a dispatcher (core.descale.Descale)
# that no longer exists on the native descale plugin. vskernels wraps the
# named descale entry points natively and handles YUV chroma automatically.
from vskernels import Bilinear
from vstools import depth

src_depth = clip.format.bits_per_sample
clip = Bilinear().descale(depth(clip, 32), width={{width}}, height={{height}})
clip = depth(clip, src_depth)
```

</details>

### Delanczos 

Reverses Lanczos upscaling to restore original resolution

<details>
<summary>Show code</summary>

```python
# Reverse Lanczos upscaling
# The bundled descale.py wrapper calls a dispatcher (core.descale.Descale)
# that no longer exists on the native descale plugin. vskernels wraps the
# named descale entry points natively and handles YUV chroma automatically.
from vskernels import Lanczos
from vstools import depth

src_depth = clip.format.bits_per_sample
clip = Lanczos(taps={{taps}}).descale(depth(clip, 32), width={{width}}, height={{height}})
clip = depth(clip, src_depth)
```

</details>

### Despline36 

Reverses Spline36 upscaling to restore original resolution

<details>
<summary>Show code</summary>

```python
# Reverse Spline36 upscaling
# The bundled descale.py wrapper calls a dispatcher (core.descale.Descale)
# that no longer exists on the native descale plugin. vskernels wraps the
# named descale entry points natively and handles YUV chroma automatically.
from vskernels import Spline36
from vstools import depth

src_depth = clip.format.bits_per_sample
clip = Spline36().descale(depth(clip, 32), width={{width}}, height={{height}})
clip = depth(clip, src_depth)
```

</details>


## Utility

### Blank Clip 

Generates a blank clip with solid color

<details>
<summary>Show code</summary>

```python
# Generate blank/solid color clip
# Full Docs: https://www.vapoursynth.com/doc/functions/video/blankclip.html

width = {{width}}
height = {{height}}
length = {{length}}  # Frames
colour = {{colour}}  # "#RRGGBB", 8-bit RGB

# The colour is converted to the clip's own format the way resize converts an
# RGB picture: by the source's matrix (BT.709 when it names none, or one that
# resize cannot use on its own) and range (limited for untagged YUV/GRAY,
# full for RGB), at any bit depth or float. Black is Y=16, U=V=128 at 8-bit
# limited range, Y=0 on full range, 0 on RGB, and Y=0, U=V=0 on float YUV.
_hex = str(colour).strip().lstrip("#")
if len(_hex) == 3:
    _hex = "".join(c * 2 for c in _hex)
if len(_hex) != 6:
    raise ValueError(f"Blank Clip: colour {colour!r} is not #RRGGBB")
_rgb = [int(_hex[i:i + 2], 16) / 255 for i in (0, 2, 4)]

src = clip
_fmt = src.format
_family = _fmt.color_family
_float = _fmt.sample_type == vs.FLOAT
_props = src[0]
_base = core.std.BlankClip(src, width=width, height=height, length=1, format=vs.RGBS, color=_rgb, keep=True)

# Reading a frame's properties while the script is built would run the whole
# chain above this step, so every matrix resize converts with no further
# properties is built for both ranges, and a FrameEval picks one from the
# source's first frame.
_matrices = [None] if _family == vs.RGB else [1, 4, 5, 6, 7, 8, 9]
_ranges = [True] if _float else [False, True]
_variants = {}
for _m in _matrices:
    for _full in _ranges:
        _args = {"format": _fmt.id, "range_s": "full" if _full else "limited", "dither_type": "none"}
        if _m is not None:
            _args["matrix"] = _m
        _variants[(_m, _full)] = core.resize.Point(_base, **_args)

def _pick(n, f):
    tagged = f.props["_Range"] if "_Range" in f.props else f.props.get("_ColorRange")
    full = _float or (_family == vs.RGB if tagged is None else int(tagged) == int(vs.RANGE_FULL))
    matrix = None
    if _family != vs.RGB:
        matrix = int(f.props.get("_Matrix", 1))
        if matrix not in _matrices:
            matrix = 1
    return _variants[(matrix, full)]

_default = _variants[(_matrices[0], _float or _family == vs.RGB)]
clip = core.std.FrameEval(_default, _pick, prop_src=_props, clip_src=list(_variants.values())) * length
# BlankClip frames carry no colour properties; copy the source's so the output conversion knows its matrix
clip = core.std.CopyFrameProps(clip, _props * length)
```

</details>

### Blend Clips 

Blends two clips together with adjustable weight

<details>
<summary>Show code</summary>

```python
# Blend two clips together
# Full Docs: https://www.vapoursynth.com/doc/functions/video/merge.html

clip_a = clip
clip_b = clip  # Replace with your second clip
weight = {{weight}}  # 0.0 = all clip_a, 1.0 = all clip_b

clip = core.std.Merge(clip_a, clip_b, weight=weight)
```

</details>

### Convolution 

Applies custom convolution kernel for custom filtering effects

<details>
<summary>Show code</summary>

```python
# Custom convolution kernel
# Full Docs: https://www.vapoursynth.com/doc/functions/video/convolution.html

from vstools import vs, core

# Example: Edge detection kernel
matrix = [1, 1, 1, 1, -8, 1, 1, 1, 1]
divisor = {{divisor}}
offset = {{offset}}  # 0-255 scale (128 is mid-grey), converted to the clip's scale below

# 0-255 values are brought to the clip's own scale the way VapourSynth's
# resize converts 8-bit samples: limited range is a shift (16 -> 4096 and
# 235 -> 60160 at 16-bit), full range scales by peak/255 (16 -> 4112), with
# chroma around neutral, and float is 0-1. The range is each frame's _Range
# property, or limited for YUV/GRAY and full for RGB when it is not tagged,
# as resize assumes.
import math as _math

def _vk_from_8bit(value, fmt, full, chroma=False):
    if fmt.sample_type == vs.FLOAT:
        return (value - 128) / 255 if chroma else value / 255
    bits = fmt.bits_per_sample
    if not full:
        return value * (1 << (bits - 8))
    peak = (1 << bits) - 1
    if chroma:
        return _math.floor((value - 128) * peak / 255 + (1 << (bits - 1)) + 0.5)
    return _math.floor(value * peak / 255 + 0.5)

def _vk_by_range(src, build):
    # build(full) makes the clip for one range; each frame gets the one for its range.
    if src.format.sample_type == vs.FLOAT:
        return build(True)
    limited, full = build(False), build(True)
    untagged_full = src.format.color_family == vs.RGB
    def _pick(n, f):
        tagged = f.props.get("_Range", f.props.get("_ColorRange"))
        is_full = untagged_full if tagged is None else int(tagged) == int(vs.RANGE_FULL)
        return full if is_full else limited
    return core.std.FrameEval(limited, _pick, prop_src=src, clip_src=[limited, full])

_fmt = clip.format
_src = clip

def _convolve(full):
    if _fmt.color_family != vs.YUV:
        return core.std.Convolution(_src, matrix=matrix, divisor=divisor, bias=_vk_from_8bit(offset, _fmt, full))
    # Full-range chroma is centred differently from luma, so U/V get their own bias.
    luma = core.std.Convolution(_src, matrix=matrix, divisor=divisor, bias=_vk_from_8bit(offset, _fmt, full), planes=[0])
    return core.std.Convolution(luma, matrix=matrix, divisor=divisor, bias=_vk_from_8bit(offset, _fmt, full, chroma=True), planes=[1, 2])

clip = _vk_by_range(_src, _convolve)
```

</details>

### Create LUT 

Marks a place in the chain and remembers the colour there, changing nothing itself. A Load LUT below puts that colour back; the colour work above can be saved as a .cube.

<details>
<summary>Show code</summary>

```python
# Create LUT does nothing to the picture, on purpose.
#
# It marks a place in the chain and remembers the colour there. A Load LUT
# step further down, pointed at this one, puts that colour back; the table it
# needs is made in the app, where the model of what a grade does actually
# lives, and written beside the workflow. Nothing about that is work for the
# render to repeat, so at render time this step is a no-op and the frames pass
# through untouched.
#
# It still takes a position in the chain, and the position is the point.
pass
```

</details>

### Expression 

Applies custom mathematical expressions to pixel values

<details>
<summary>Show code</summary>

```python
# Apply custom expression to pixels
# Full Docs: https://www.vapoursynth.com/doc/functions/video/expr.html

# Example: increase brightness by 10%
expr = {{expr}}

clip = core.std.Expr(clip, expr=[expr])
```

</details>

### Loop Clip 

Loops the clip a specified number of times

<details>
<summary>Show code</summary>

```python
# Loop a clip N times
# Full Docs: https://www.vapoursynth.com/doc/functions/video/loop.html

times = {{times}}  # Number of times to loop

clip = core.std.Loop(clip, times=times)
```

</details>

### Move Original Clip Reference 

Moves the "original_clip" variable to here. That means, if it is later used (for example in the Color Fix filter), it will refer to this position in the workflow. Else it will refer to the very start of the workflow.

<details>
<summary>Show code</summary>

```python
original_clip = clip
```

</details>

### Read Image 

Loads an image and converts it to a clip.

<details>
<summary>Show code</summary>

```python
# Full Docs: https://github.com/dnjulek/vapoursynth-zip/wiki/ImageRead
# Length is how long the image clip should be in frames.

image_path = {{image_path}}
length     = {{length}}

image = core.vszip.ImageRead(path=image_path)
image = core.resize.Bilinear(image, format=vs.YUV444P16, primaries_in_s="709", transfer_in_s="srgb", matrix_s="709", primaries_s="709", transfer_s="709")
clip = core.std.Loop(image, times=length)
```

</details>

### Reverse Clip 

Reverses the clip to play backwards

<details>
<summary>Show code</summary>

```python
# Reverse the clip (play backwards)
# Full Docs: https://www.vapoursynth.com/doc/functions/video/reverse.html

clip = core.std.Reverse(clip)
```

</details>

### Scene Change Detection 

Detects scene changes and adds _SceneChangePrev and _SceneChangeNext frame properties

<details>
<summary>Show code</summary>

```python
# Full Docs: https://jaded-encoding-thaumaturgy.github.io/vs-jetpack/api/vstools/functions/clips/

from vstools import sc_detect

# Detect scene changes and add frame properties
threshold = {{threshold}}  # Higher = less sensitive
clip = sc_detect(clip, threshold=threshold)
```

</details>

### Set Frame Props 

Sets frame properties (metadata) on clip

<details>
<summary>Show code</summary>

```python
# Set frame properties
# Full Docs: https://www.vapoursynth.com/doc/functions/video/setframeprops.html

from vstools import vs, core

# Example: Mark as progressive
clip = core.std.SetFrameProp(clip, prop={{prop}}, intval={{intval}})
```

</details>

### Shift Clip 

Shifts clip forward or backward by N frames for temporal operations

<details>
<summary>Show code</summary>

```python
# Full Docs: https://jaded-encoding-thaumaturgy.github.io/vs-jetpack/api/vstools/functions/clips/

from vstools import shift_clip

# Shift clip forward or backward by N frames
offset = {{offset}}  # Positive = forward, negative = backward
clip = shift_clip(clip, offset=offset)
```

</details>

### Side by Side 

Stacks the current clip next to the original clip.

<details>
<summary>Show code</summary>

```python
# Full Docs: https://www.vapoursynth.com/doc/functions/video/stackvertical_stackhorizontal.html

original_clip_resized = core.resize.Bilinear(original_clip, format=clip.format, width=clip.width, height=clip.height)
clip = core.std.StackHorizontal([original_clip_resized, clip])
```

</details>

### Splice Clips 

Splices/concatenates multiple clips together end-to-end

<details>
<summary>Show code</summary>

```python
# Concatenate clips end-to-end
# Full Docs: https://www.vapoursynth.com/doc/functions/video/splice.html

clip_a = clip
clip_b = clip  # Replace with your second clip

clip = core.std.Splice([clip_a, clip_b])
```

</details>

### Trim (Auto) 

Automatically trims a clip that has been extended by the Temporal Pad filter.

<details>
<summary>Show code</summary>

```python
# Full Docs: https://github.com/pifroggi/vs_tiletools#trim

import vs_tiletools
clip = vs_tiletools.trim(clip)
```

</details>

### Trim (by frame numbers) 

Trims clip to keep only specified frame range.

<details>
<summary>Show code</summary>

```python
# Full Docs: https://www.vapoursynth.com/doc/functions/video/trim.html

first = {{first}}     # First frame to keep
last  = {{last}}  # Last frame to keep


clip = core.std.Trim(clip, first=first, last=last)
```

</details>

### Trim (by length) 

Trims clip to keep only specified frame range.

<details>
<summary>Show code</summary>

```python
# Full Docs: https://www.vapoursynth.com/doc/functions/video/trim.html

first  = {{first}}     # First frame to keep.
length = {{length}}  # Length of clip after trimming.


clip = core.std.Trim(clip, first=first, length=length)
```

</details>

### Trim Clip 

Trims clip to keep only specified frame range

<details>
<summary>Show code</summary>

```python
# Trim clip to specific frame range
# Full Docs: https://www.vapoursynth.com/doc/functions/video/trim.html

from vstools import vs, core

first_frame = {{first_frame}}  # First frame to keep
last_frame = {{last_frame}}  # Last frame to keep

clip = core.std.Trim(clip, first=first_frame, last=last_frame)
```

</details>

