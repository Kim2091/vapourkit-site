---
title: Process Multiple Videos
description: Queue multiple videos and process them one after another.
---

Process multiple videos in the **Queue** pane. Each item keeps the workflow that was selected when it was added.

## Add videos to the queue

1. Configure the model, filters, backend, and output settings you want to use, or pick a [profile](/guides/templates-workflows#profiles).
2. Drop multiple videos into the **Source** panel, or click it and select several files.
3. Vapourkit adds the files directly to the queue and opens the **Queue** pane.
4. Review the generated output names. Select a queue item to inspect or edit its workflow if needed.
5. Click **Start queue**.

When the queue is open, adding a single video also adds it as a queue item instead of replacing the current source.

If you queue a video while the [track editor](/guides/tracks) is open, the queue item carries the edited timeline, with each clip's own chain. Its row reads "timeline N clips".

## Queue behavior

- **Workflow snapshots.** Each item stores its model, filters, backend, output settings, trim, and track choices when it is added. Later changes in the main window do not affect existing items.
- **Profiles per item.** Each row shows the profile its settings match. To switch a pending item to another profile without opening it, use **Apply profile…** on its row.
- **Apply to all.** **Apply current settings to all pending** copies the current models, filters, encoding, trim, and track selections to every pending video.
- **Audio and subtitles per video.** Files you added in **Audio & subtitles**, and per-track settings such as title, language, and delay, stay with the video they were set for. Each queue item keeps the files added for its own video.
- **Sequential processing.** The queue processes one pending item at a time.
- **Output names.** Descriptive naming is enabled by default. Generated names describe what actually ran, such as the model name, `denoise`, or a new resolution like `2160p`. A duplicated item writes to its own file.
- **Queue management.** Reorder pending items, duplicate an item, cancel processing, process an item again, open an item's output folder, or clear finished items.
- **Persistence.** The queue is saved automatically and restored when Vapourkit starts.

## Tips

- Test one video first, especially when using a new model or filter chain. **Validate** processes the first 5 seconds.
- Check each output path before starting the queue.
- Use **Clear done** to remove completed and failed items while keeping pending work.
