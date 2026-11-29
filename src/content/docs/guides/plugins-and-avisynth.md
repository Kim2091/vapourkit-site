---
title: Plugins & AviSynth
description: Install VapourSynth packages from PyPI, run legacy API 3 plugins, and use 64-bit AviSynth plugins on Windows.
---

Vapourkit runs on **VapourSynth R82** (with `vs-mlrt` 17.1.1, and `vapoursynth-mlrt-migx` 17.0 for MIGraphX on Linux x86_64) and gives you three ways to extend the filter pipeline beyond the bundled catalog.

## PyPI Filter Repository

In **Plugins → Get More Filters**, Vapourkit replaces the retired VSRepo index with a PyPI and JET (`vs-wheels`) browser powered by official PyPI JSON metadata and PEP 691 package indexes:

1. Open **Plugins → Get More Filters** to browse available VapourSynth packages (`vapoursynth-*` and curated JET wheels) or look up an exact PyPI package name.
2. Click **Install** on any package. Vapourkit installs it into its managed Python environment while pinning constraints against **VapourSynth R82** and managed `vs-mlrt` packages so upgrades never break your runtime.
3. For single-clip filters, Vapourkit automatically generates reusable `.vkfilter` templates under your templates folder.
4. Click **Uninstall** at any time to remove the package and clean up the templates Vapourkit created for it.

## Built-in API 3 Compatibility Bridge

VapourSynth R80+ removed upstream loader support for legacy API 3 plugins (`VapourSynthPluginInit`). Several useful legacy filters (`Retinex`, `motionmask`, `eedi2`, `neo_f3kdb`, `mvsf`, `tedgemask`) were only released as API 3 binaries.

On Windows, Vapourkit ships a built-in C++ compatibility bridge (`vs_api3_bridge` + per-plugin shims under `api3_compat/`) that wraps supported API 3 DLLs into API 4 proxy plugins automatically during setup. Those plugins continue to register under their original `core.<namespace>.*` names with no script changes required.

## AviSynth Plugins (Windows Only)

On Windows, Vapourkit supports loading **64-bit (x64) C++ AviSynth / AviSynth+ plugins** through VapourSynth R82's built-in `core.avs` (`avscompat.dll`) compatibility layer.

### Importing a plugin

1. Open **Plugins** and scroll to **AviSynth Plugins (Windows)**.
2. Click **Import `.dll`** and select a **64-bit** AviSynth/AviSynth+ `.dll` (for example, `x64\TIVTC.dll`).
3. Before copying the file into `data/avs-plugins/`, Vapourkit probes it in an isolated VapourSynth R82 `core.avs` process and checks every exported function.
4. For every single-clip filter whose trailing arguments are optional, Vapourkit automatically creates a template under the **AviSynth** category in the filter picker (for example, `AVS TIVTC TFM` and `AVS TIVTC TDecimate`).

Click **Remove** next to an imported DLL to delete it from `data/avs-plugins/` and remove any templates generated for it, or **Open Folder** to inspect the folder directly.

### Using AviSynth filters in custom code

In addition to using the generated **AviSynth** templates directly, custom filters can load and invoke AviSynth plugins with `vk_avs_load` and `vk_avs_call` from Vapourkit's runtime helpers:

```python
vk_avs_load("TIVTC.dll")
clip = vk_avs_call(clip, "TFM", order=1)
clip = vk_avs_call(clip, "TDecimate")
```

Vapourkit injects `VK_AVS_PLUGINS_DIR` automatically, so filenames resolve inside `data/avs-plugins/` without hardcoding paths.

- **Native bit depth by default:** `vk_avs_call` keeps your clip's bit depth untouched so modern AviSynth+ high-bit-depth plugins (such as `TIVTC` on 10-bit or 16-bit clips) run natively without quantization.
- **Legacy 8-bit-only plugins:** pass `depth=8` if an older AviSynth plugin rejects high-bit-depth input (`clip = vk_avs_call(clip, "OldFilter", depth=8)`). Vapourkit converts to 8-bit for the call and converts back afterward.
- **Packed RGB32 compatibility:** pass `compatpack=True` for legacy RGB filters that expect packed `BGR32` instead of planar RGB.

### Requirements and limits

- **Windows only:** `core.avs` (`avscompat.dll`) is only built by VapourSynth on Windows, so the AviSynth section and `AviSynth` templates are hidden on Linux.
- **64-bit C++ plugins only:** plugins must be 64-bit (`x64`) and export `AvisynthPluginInit2` or `AvisynthPluginInit3`. **32-bit DLLs** (`x86`) and **AviSynth C plugins** (`avisynth_c_plugin_init`) cannot be loaded and are rejected cleanly during import.
