---
title: Cut and Edit with Tracks
description: Cut a video into clips, give each clip its own steps, and choose audio and subtitle tracks.
---

The track editor lets you cut the loaded video into clips and give each clip its own steps: a heavier denoise on a grainy scene, or a different grade on a flashback. It replaces the Segment control from earlier versions.

## Open the track editor

Load a video, then click **Tracks** in the timeline bar under the preview. The editor shows the video track, with the audio and subtitle tracks below it. Click **Tracks** again to close it.

## Cut the video into clips

You can split a clip, trim it to the playhead, delete a clip and leave a gap, or delete it and close the gap (ripple delete). You can also move clips with snapping, and undo and redo every change. Audio tracks show waveforms, and you can resize the editor.

The keys are the same as in DaVinci Resolve:

| Key | Action |
| --- | --- |
| Ctrl+B | Split at the playhead |
| Backspace | Delete, leaving a gap |
| Delete or Shift+Backspace | Ripple delete |
| Shift+[ and Shift+] | Trim to the playhead |
| J, K, L | Back, pause, play |
| Up and Down | Move between cuts |
| Shift+Z | Fit the timeline to the window |
| N | Turn snapping on or off |
| Ctrl+Shift+A | Deselect |

There is one video track. Every clip is fitted to the first clip's frame size and frame rate.

## Give a clip its own steps

Every clip starts on the **Default** chain, which all clips share. Select a clip, and the **Filters** panel edits that clip. The first change you make turns it into a **Custom** chain for that clip only. Click **Reset** to put a clip back on Default. Each clip on the timeline shows which chain it runs.

You can also colour grade one clip on its own, and make LUTs from a clip's own steps.

When you click **Start processing**, Vapourkit renders the edited timeline. Adding the video to the queue with the track editor open queues the edited timeline too, and its queue row reads "timeline N clips".

## Audio and subtitles

The **Audio & subtitles** panel lists every audio and subtitle track in the video. For each video you can:

- choose which tracks to keep, and change their order;
- set how each audio track is written: copied as it is, or encoded with its own codec, bitrate, and channels;
- set a track's language, title, sync offset, and default or forced flag;
- add tracks from another file with **Add**. Every track in that file gets its own row.

These choices stay with the video they were set for. Loading or queuing another video drops added files and per-track settings such as title, language, and delay. Which source tracks are kept, their order, how audio is encoded, and which subtitle is burned in still carry over.

### Burn subtitles into the picture

Turn on **B** on a subtitle track to draw it onto the finished frame, after every other step. It stays sharp over upscaling and blur, and it works with text and picture subtitles. A burned-in subtitle is no longer a track viewers can turn off. ASS subtitles are drawn with the fonts attached to their file.

### Tracks on an edited timeline

When you cut the video, every audio and subtitle track is cut to match and kept, with its settings:

- Audio set to copy is encoded with the default audio codec, since a cut track is new sound. The panel shows what will be written.
- Text subtitles are retimed to the cuts.
- Picture subtitles (PGS, VobSub, DVB) cannot be cut, so they are left out of an edited timeline. The track's settings say so. An unedited video keeps them.

Some formats cannot hold every subtitle: MP4 and MOV get text subtitles as MP4 text, WebM gets WebVTT, and picture subtitles are left out of those formats. ASS styling is lost there too. The **Audio & subtitles** panel says so.

## Next

- [Output, Encoding & Speed](/guides/basic-usage) - encoding and test runs
- [Process Multiple Videos](/guides/batch-processing) - use the queue
