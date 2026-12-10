---
title: Plugins & AviSynth
description: Install VapourSynth packages from PyPI, run legacy API 3 plugins, and use 64-bit AviSynth plugins on Windows.
---

Vapourkit runs on **VapourSynth R82** (with `vs-mlrt` 17.1.1, and `vapoursynth-mlrt-migx` 17.0 for MIGraphX on Linux x86_64) and gives you three ways to extend the filter pipeline beyond the bundled catalog.

## PyPI Filter Repository

The filter picker has a **Get More Filters** button. It opens a browser for VapourSynth packages from PyPI and the JET `vs-wheels` index, which replaces the retired VSRepo index:

1. In the **Filters** panel, click **Add**, choose **VS Filter**, then click **Get More Filters**.
2. Browse the available VapourSynth packages, or look up an exact PyPI package name.
3. Click **Install** on a package. Vapourkit installs it into its own Python environment, pinned so that it cannot upgrade VapourSynth R82 or the managed `vs-mlrt` packages and break your runtime.
4. For single-clip functions, Vapourkit automatically creates reusable `.vkfilter` templates in your templates folder.
5. Click **Uninstall** at any time to remove the package and the templates Vapourkit created for it.

## Built-in API 3 Compatibility Bridge

VapourSynth R80 and newer no longer load legacy API 3 plugins (`VapourSynthPluginInit`). Several useful legacy filters (`Retinex`, `motionmask`, `eedi2`, `neo_f3kdb`, `mvsf`, `tedgemask`) were only released as API 3 binaries.

Vapourkit includes a compatibility bridge that wraps supported API 3 plugins so they keep working, on Windows and Linux. They still register under their original `core.<namespace>.*` names, so scripts need no changes. A script that uses one gets a warning.

## AviSynth Plugins (Windows Only)

On Windows, Vapourkit can load **64-bit (x64) C++ AviSynth / AviSynth+ plugins** through VapourSynth R82's built-in `core.avs` compatibility layer.

### Importing a plugin

1. Open **Plugins** and scroll to **AviSynth Plugins (Windows)**.
2. Click **Import .dll** and select a **64-bit** AviSynth/AviSynth+ `.dll` (for example, `x64\TIVTC.dll`).
3. Before copying the file into `data/avs-plugins/`, Vapourkit tests it in a separate VapourSynth process and checks every exported function. DLLs the plugin uses from its folder (FFTW, for example) are copied in with it.
4. Each function that takes one clip becomes a filter template under the **AviSynth** category in the filter picker (for example, `AVS TIVTC TFM` and `AVS TIVTC TDecimate`), with its arguments as settings. Empty settings use the plugin's own defaults. The import names any functions it made no template for.

A clip goes into the plugin in its own format when the plugin accepts that format. Otherwise Vapourkit converts it to the closest format the plugin accepts and back afterwards, so an AviSynth step can follow an AI model.

Click **Remove** next to an imported DLL to delete it from `data/avs-plugins/` and remove the templates generated for it, or **Open folder** to inspect the folder directly. A DLL you copy into that folder yourself gets a **Make templates** button.

If you open a workflow that uses an AviSynth plugin not imported on this computer, **Validate** explains which one is missing.

### Using AviSynth filters in custom code

In addition to using the generated **AviSynth** templates directly, custom filters can load and invoke AviSynth plugins with `vk_avs_load` and `vk_avs_call` from Vapourkit's runtime helpers:

```python
vk_avs_load("TIVTC.dll")
clip = vk_avs_call(clip, "TFM", order=1)
clip = vk_avs_call(clip, "TDecimate")
```

Vapourkit injects `VK_AVS_PLUGINS_DIR` automatically, so filenames resolve inside `data/avs-plugins/` without hardcoding paths.

- **Native format when possible:** `vk_avs_call` passes your clip in its own format when the plugin accepts it, so modern AviSynth+ high-bit-depth plugins (such as `TIVTC` on 10-bit or 16-bit clips) run without quantization. Otherwise it converts to the closest format the plugin accepts and back afterward.
- **Forcing a bit depth:** pass `depth=8` to force one integer bit depth for an older plugin (`clip = vk_avs_call(clip, "OldFilter", depth=8)`). Vapourkit converts for the call and converts back afterward.
- **Packed RGB32 compatibility:** pass `compatpack=True` for legacy RGB filters that expect packed `BGR32` instead of planar RGB.

### Requirements and limits

- **Windows only:** `core.avs` (`avscompat.dll`) is only built by VapourSynth on Windows, so the AviSynth section and `AviSynth` templates are hidden on Linux.
- **64-bit C++ plugins only:** plugins must be 64-bit (`x64`) and export `AvisynthPluginInit2` or `AvisynthPluginInit3`. **32-bit DLLs** (`x86`) and **AviSynth C plugins** (`avisynth_c_plugin_init`) cannot be loaded and are refused during import with an explanation.
- **No `.avs` scripts:** standalone AviSynth scripts are not supported, only plugin DLLs.
