---
title: Save & Reuse Settings
description: Switch between saved profiles, and save, share, and restore workflows and filter templates.
---

Vapourkit has three ways to reuse what you set up:

- **Profiles** - named setups such as "Fast" or "Max quality" that you switch between from the title bar.
- **Workflows** (`.vkworkflow`) - a complete processing setup saved to a file you can share.
- **Filter templates** (`.vkfilter`) - a single filter you have configured and saved.

## Profiles

A profile holds the settings that decide how a video comes out:

- the filter chain: models and filters, with all their settings;
- the video encoding: codec, encoder, speed, quality or bitrate, and audio codec;
- the format, the processing format, the inference backend, and the stream count.

What belongs to one video is not part of a profile: the trim, which tracks you picked and their settings, and colorimetry.

### Save and switch

1. Set up the chain and output the way you want.
2. Open the **Profile** menu in the title bar and choose **Save current settings as a profile…**.
3. Give it a name.

Pick a profile from the same menu to switch to it. The menu shows which profile the current settings match. Once you change something, it shows the name with "(changed)" and offers to update that profile with the current settings.

Profiles apply to whatever the window shows: the project, or the queue item you are editing. To switch a pending queue item without opening it, use the profile button on its row. Queue rows show the profile each item matches.

### Manage, share, and import

Choose **Manage profiles…** in the **Profile** menu to rename, update, delete, export, or import profiles.

Export saves a profile as a `.vkprofile` file you can share. When you import one, Vapourkit finds your copy of each model by name, whatever its precision or format. Models you do not have are listed so you can pick a replacement.

Profiles are kept in `profiles.json` in the config folder. See [Configuration](/reference/configuration).

## Workflows

### Export a workflow

1. Configure the processing pipeline you want to save.
2. Click **Export** in the **Workflow** controls at the top of the app.
3. Choose where to save the `.vkworkflow` file.

Exported workflows include the filter chain with model settings, the backend and stream count, the encoding settings and format, the trim, the audio and subtitle track choices, and colorimetry settings. Model references are stored in a portable form when possible.

### Import filters from a workflow

1. Click **Import** in the **Workflow** controls.
2. Select a `.vkworkflow` file.
3. Choose the filters you want in the import dialog, then confirm.

Import adds selected filters to the current chain. It does not replace the current workflow or output settings.

### Open a workflow

1. Click **Open** in the **Workflow** controls.
2. Select a `.vkworkflow` file.

Open temporarily applies the workflow to the app. Click **Clear workflow** beside the active workflow name to restore the settings that were active before it was opened.

If a workflow refers to a model that is not installed on the current machine, the affected model filter must be reconfigured.

### Workflows from other people

A workflow can add audio or subtitle tracks from other files. These must be local files. When you open a workflow, any added track that is a web address, an FFmpeg protocol, a relative path, or something other than a regular file is left out, and a notice names each one and why. A render checks again and stops if it finds one.

## Filter templates

A filter template is a single `.vkfilter` file, useful for reusing one configured filter across many workflows. See [Add Filters](/guides/custom-filters) for creating them.

Steps already in a workflow, a profile, or the queue keep their own copy of the filter. When a filter has changed since the step was added, the step says so and offers **Update step**. See [Add Filters](/guides/custom-filters#update-a-step-to-the-current-filter).

## File formats

- `.vkprofile` - JSON-formatted profile.
- `.vkfilter` - TOML-formatted single-filter definition.
- `.vkworkflow` - TOML-formatted full workflow.

See [File Formats](/reference/file-formats) for the format details.
