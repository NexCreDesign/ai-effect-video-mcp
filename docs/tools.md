<!-- Generated from the app's tool definitions. Do not edit by hand. -->

# Tools

AI Effect Video 1.1.0, 40 tools. Frames are work frames counted from 0 unless a description says otherwise.

- [`list_windows`](#list_windows)
- [`select_window`](#select_window)
- [`new_window`](#new_window)
- [`get_status`](#get_status)
- [`get_project`](#get_project)
- [`get_objects_at`](#get_objects_at)
- [`get_subtitles`](#get_subtitles)
- [`measure_text`](#measure_text)
- [`look_range`](#look_range)
- [`get_audio`](#get_audio)
- [`write_subtitles`](#write_subtitles)
- [`find_effect_content`](#find_effect_content)
- [`find_cuts`](#find_cuts)
- [`find_sound`](#find_sound)
- [`get_clip`](#get_clip)
- [`frame_at_time`](#frame_at_time)
- [`list_fonts`](#list_fonts)
- [`list_recent_projects`](#list_recent_projects)
- [`look`](#look)
- [`edit_project`](#edit_project)
- [`history`](#history)
- [`open_media`](#open_media)
- [`create_blank_video`](#create_blank_video)
- [`close_effect`](#close_effect)
- [`save_project`](#save_project)
- [`probe_media`](#probe_media)
- [`check_trial_mark`](#check_trial_mark)
- [`gen_info`](#gen_info)
- [`gen_set_files`](#gen_set_files)
- [`gen_download_plan`](#gen_download_plan)
- [`install_engine`](#install_engine)
- [`gen_open_window`](#gen_open_window)
- [`generate_video`](#generate_video)
- [`generate_status`](#generate_status)
- [`cancel_generation`](#cancel_generation)
- [`playback`](#playback)
- [`set_view`](#set_view)
- [`export`](#export)
- [`export_status`](#export_status)
- [`cancel_export`](#cancel_export)

## list_windows

Open app windows by their source video: windows (source file name, source_path, project, unsaved_changes, selected; id only when two windows have the same file name), empty_windows (how many have no source) and selected. Show these names to the user to choose a window.

*Read-only.*

No parameters.

## select_window

Send the following calls of this connection to the window with this source video. Give source (file name or full path), or empty: true for a window without a source, or id when list_windows shows the same name twice.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `empty` | boolean |  | Any window without a source video |
| `id` | integer |  | Window id from list_windows, only when names repeat |
| `source` | string |  | Source video file name or full path, as list_windows shows it |

## new_window

Open a new empty app window and select it for the following calls of this connection. Only when the user asks for another window; to change the video of a window use open_media.

No parameters.

## get_status

App state: open project, number of sources, current frame, playing, unsaved changes, edition (free, trial or full), export running, recovery_pending.

*Read-only.*

No parameters.

## get_project

The whole project: source (the work video), sources (each joined source with its keep and work_span), effect videos and their cuts, objects and their events, audio, subtitle, export_range, export settings, and a revision string.

*Read-only.*

No parameters.

## get_objects_at

Objects on screen at a frame, with their actual shape, effect position and segment. Default is the current frame.

*Read-only.*

| Parameter | Type | Required | Description |
|---|---|---|---|
| `frame` | integer or string |  | Frame from 0, or "mm:ss:ff" |

## get_subtitles

Subtitle lines with their work frames (end is exclusive). start and end limit the range.

*Read-only.*

| Parameter | Type | Required | Description |
|---|---|---|---|
| `end` | integer |  |  |
| `start` | integer |  |  |

## measure_text

Size of the box a text would take, outline included. Use it to place text against an edge.

*Read-only.*

| Parameter | Type | Required | Description |
|---|---|---|---|
| `font` | string |  |  |
| `size` | integer |  |  |
| `text` | string | yes |  |

## look_range

See a stretch of the work video as JPEGs: frames spread evenly over [start, end), first and last included, composed as they will be exported. The result lists the frame number of each image, in order.

*Read-only.*

| Parameter | Type | Required | Description |
|---|---|---|---|
| `count` | integer |  | How many images, default 8, at most 16. A shorter range gives every frame |
| `end` | any | yes | First frame after the range: a frame number or "mm:ss:ff" |
| `max_size` | integer |  | Longest side in pixels, default 512, at most 1024 |
| `start` | integer or string | yes | Frame from 0, or "mm:ss:ff" |

## get_audio

Make the mixed sound of a stretch of the work video into a 48 kHz stereo WAV file, with source on or off, effect audio and fades as they will be exported, and measure it. Returns path, peak_db, rms_db, silent_percent, clipped_samples, levels (20 parts, each with frame, rms_db and peak_db) and a waveform image. Without path it goes to a temporary folder, where files are deleted after a day. Fails with no_audio when there is no sound at all.

*Can overwrite files or drop work: the AI asks the user first.*

| Parameter | Type | Required | Description |
|---|---|---|---|
| `embed` | boolean |  | Also send the sound itself as audio content, up to 8 MB (about 40 seconds). Default false: only the path. Only when the user asks: clients that cannot play it receive it as a huge text |
| `end` | any | yes | First frame after the range: a frame number or "mm:ss:ff" |
| `overwrite` | boolean |  | Replace an existing file. Only after the user agreed; on file_exists, ask the user first |
| `path` | string |  | Output file; its folder must exist |
| `start` | integer or string | yes | Frame from 0, or "mm:ss:ff" |

## write_subtitles

Write subtitle lines to an SRT file and open it as the subtitle (it replaces the open one; offset 0, so each line shows on the work frames you give). To change lines, read them with get_subtitles and write them all again, to the same path with overwrite only after the user agreed. Returns path, cues and replaced (the file of the subtitle it replaced).

*Can overwrite files or drop work: the AI asks the user first.*

| Parameter | Type | Required | Description |
|---|---|---|---|
| `cues` | array | yes | The lines; their order does not matter |
| `overwrite` | boolean |  | Replace an existing file. Only after the user agreed; on file_exists, ask the user first |
| `path` | string | yes | The .srt file; its folder must exist |

## find_effect_content

Where an effect video shows something: the box of the pixels that are not its background (blue screen as the export keys it, black, or another single colour), in effect video pixels, for frames spread evenly over the work frames [start, end). Returns bounds (everything that is not background, all frames together), core (where the middle 90% of it is, without thin rays or sparks reaching out; all frames together), frames (each with work frame, effect_frame, bounds, core and coverage_percent; bounds null = only background, effect_frame null = no effect on that work frame) and background. Use bounds or core for add_object: the object's size and effect_position.

*Read-only.*

| Parameter | Type | Required | Description |
|---|---|---|---|
| `background` | string: `auto`, `blue`, `black`, `plain` |  | Default auto: from the edges of the first frame - blue screen, black, or plain (any one colour, e.g. sky blue); fails with no_background when the edges are not one colour |
| `count` | integer |  | How many frames to check, default 8, at most 32 |
| `effect` | integer | yes | Effect id |
| `end` | any | yes | First frame after the range: a frame number or "mm:ss:ff" |
| `start` | integer or string | yes | Frame from 0, or "mm:ss:ff" |

## find_cuts

Find the shot changes (hard cuts) in the work video [start, end), in the source before composing: returns cuts (the first frame of each new shot, with score 0-255, about 20 is the least counted), joins (edges between joined sources inside the range) and scanned_end. Motion and one-frame flashes are not counted; slow fades and dissolves are not found. It decodes every frame and stops after 50 seconds (timed_out, scanned_end): call it again from scanned_end.

*Read-only.*

| Parameter | Type | Required | Description |
|---|---|---|---|
| `end` | any | yes | First frame after the range: a frame number or "mm:ss:ff" |
| `start` | integer or string | yes | Frame from 0, or "mm:ss:ff" |

## find_sound

Measure the mixed sound of the work video [start, end) on every frame, as it will be exported, and return sounds (stretches louder than threshold_db, pauses under 0.25 s joined, each with start, end exclusive, peak_db and max_rms_db), silences (the stretches between them) and onsets (frames where the sound suddenly gets louder by 9 dB or more: beats, hits, starts of words, with rise_db and level_db). Up to 200 of each (truncated). It cannot tell speech from music. Fails with no_audio when there is no sound at all.

*Read-only.*

| Parameter | Type | Required | Description |
|---|---|---|---|
| `end` | any | yes | First frame after the range: a frame number or "mm:ss:ff" |
| `start` | integer or string | yes | Frame from 0, or "mm:ss:ff" |
| `threshold_db` | number |  | Loudness of one frame (RMS, dBFS) above which it counts as sound, default -45. Higher (e.g. -30) to skip quiet background |

## get_clip

Make a stretch of the work video into an H.264 mp4 file with sound, composed as it will be exported, and wait for it. Returns path, frames, bytes, duration_seconds (length of the clip) and elapsed_seconds (time it took to make). Shows no dialog and leaves the export settings alone. It must finish within 50 seconds; for anything longer use export. Without path it goes to a temporary folder, where files are deleted after a day.

*Can overwrite files or drop work: the AI asks the user first.*

| Parameter | Type | Required | Description |
|---|---|---|---|
| `embed` | boolean |  | Also send the video itself as a resource, up to 8 MB. Default false: only the path. Only when the user asks: most clients cannot show it and receive it as a huge text |
| `end` | any | yes | First frame after the range: a frame number or "mm:ss:ff" |
| `overwrite` | boolean |  | Replace an existing file. Only after the user agreed; on file_exists, ask the user first |
| `path` | string |  | Output file; its folder must exist |
| `start` | integer or string | yes | Frame from 0, or "mm:ss:ff" |

## frame_at_time

The work frame on screen at a time, in the work frame rate, without doing the arithmetic yourself. Frames are counted from the start of the work video, so 0 seconds is frame 0 of the first file. To cut a source, the same number counts from the start of that file.

*Read-only.*

| Parameter | Type | Required | Description |
|---|---|---|---|
| `time` | any | yes | Seconds as a number or string (83.5), or "mm:ss.mmm" or "hh:mm:ss.mmm". This is clock time, not the "mm:ss:ff" frame form, so three parts need the milliseconds: 00:03:00 is refused, 00:03:00.000 is three minutes |

## list_fonts

Font names usable in text shapes. An empty font name is the default font.

*Read-only.*

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string |  | Part of a name |

## list_recent_projects

Recently opened project files, newest first.

*Read-only.*

No parameters.

## look

See a frame as a JPEG. view "work" is the composed result as it will be exported, "source" the source frame before composing, "effect" the raw effect frame matched to that work frame. region shows one part at full resolution, in the pixels of that view; small parts are enlarged.

*Read-only.*

| Parameter | Type | Required | Description |
|---|---|---|---|
| `effect` | integer |  | Effect id for view "effect"; default is the one shown |
| `frame` | integer or string |  | Frame from 0, or "mm:ss:ff" |
| `max_size` | integer |  | Longest side in pixels, default 1024 |
| `region` | object |  | Object with `h`, `w`, `x`, `y`. |
| `view` | string: `work`, `source`, `effect` |  |  |

## edit_project

Change project items. All changes apply as one step or none do, shown on screen at once, one Ctrl+Z to undo.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `base_revision` | string |  | From get_project. If given and the user changed the project since, nothing applies and the error is conflict |
| `changes` | array | yes | See below. |

### `changes`

```text
Changes, applied in order. Each is an object with "op":
Objects: add_object {frame, shape, end_frame?, name?, effect?, blue_key?, effect_position?:[x,y]}; set_shape {id, frame, shape}; set_effect_position {id, frame, x, y}; end_object {id, frame} (gone from that frame); remove_event {id, frame}; delete_object {id}; rename_object {id, name}; set_hidden {id, hidden}; set_blue_key {id, on} (blue pixels show the source); set_object_effect {id, effect}; move_object {id, index}.
Shapes: {type:rect|ellipse, x, y, w, h}; {type:polygon, points:[[x,y],...]}; {type:text, x, y, text, size?, color?:[r,g,b], outline?:[r,g,b], font?}; {type:mosaic, x, y, w, h, block?}; {type:image, path, x?, y?, w?, h?}.
Tracks take effect:<id> or audio:<index>, and frames in file frames, not work frames: set_track_offset {offset}; split_track {file_frame}; set_segment {segment, start, end}; move_segment {segment, start}; remove_segment {segment}; reset_cuts {}.
Other: set_source_audio {on}; close_effect_audio {audio}; set_subtitle_offset {offset}; close_subtitle {}.
Sources: set_source_cut {source, start, end}; close_source {source}; move_source {source, index} (index from 1, 0 is the first source); set_source_fade {source, fade_in, fade_out} (work frames, 0 = none). For set_source_cut, start and end are the kept part [start, end), in work frames from the start of that file, end exclusive. Results give keep, adjusted, work_span and deleted_objects.
```

## history

Undo or redo one edit step. This is the only way to undo; do not undo by making other changes.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `action` | string: `undo`, `redo` | yes |  |

## open_media

Open a file on this PC by path. source and project replace the current work. source_append joins a video after the last source (never in the middle); it must have the size of the first source, the frame rate may differ. effect, effect_audio and subtitle add to it.

*Can overwrite files or drop work: the AI asks the user first.*

| Parameter | Type | Required | Description |
|---|---|---|---|
| `discard_changes` | boolean |  | Drop unsaved work. Only after the user agreed; on unsaved_changes, ask the user first |
| `kind` | string: `source`, `source_append`, `effect`, `effect_audio`, `subtitle`, `project` | yes |  |
| `offset` | integer |  | effect_audio only: work frame where the file starts |
| `path` | string | yes |  |
| `relink` | object |  | project only: old path to new path, for files that moved |

## create_blank_video

Make a silent H.264 mp4 of one colour at a new path and open it: as the source when none is open, otherwise appended after the last source (same as open_media source_append, one undo step). Use it to start without any video. Defaults: 1920x1080 (or the size of the first source, which is required when one is open), 24 fps, 30 seconds, blue screen. Fails with file_exists for an existing path: it never overwrites, so choose another name. Waits until the file is made; a long video may time out, then check get_status (making_blank_video) and get_project.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `color` | string: `blue`, `black`, `white` |  |  |
| `fps` | number: `23.976`, `24`, `25`, `29.97`, `30`, `50`, `59.94`, `60` |  |  |
| `height` | integer |  | Even, 64 to 2160 (3840 for portrait) |
| `path` | string | yes | New .mp4 file; the folder must exist |
| `seconds` | integer |  | 1 to 3600 |
| `width` | integer |  | Even, 64 to 3840 |

## close_effect

Close an effect video. Objects stay and show the source until they get another effect. Cannot be undone.

*Can overwrite files or drop work: the AI asks the user first.*

| Parameter | Type | Required | Description |
|---|---|---|---|
| `effect` | integer | yes |  |

## save_project

Save the project. Without path, saves to its current file. Fails with file_exists for another existing file: ask the user before passing overwrite.

*Can overwrite files or drop work: the AI asks the user first.*

| Parameter | Type | Required | Description |
|---|---|---|---|
| `overwrite` | boolean |  | Replace an existing file. Only after the user agreed; on file_exists, ask the user first |
| `path` | string |  |  |

## probe_media

Read a video file's size, frame rate, frame count and audio without opening it.

*Read-only.*

| Parameter | Type | Required | Description |
|---|---|---|---|
| `path` | string | yes |  |

## check_trial_mark

Check whether a video file was exported with this app's trial: its hidden mark (survives re-encoding,              resizing and cutting out a part) and its file information. Returns `trial` (true when either is found),              `hidden` (found / unclear / not_found), the hidden mark `score` (about 0 without the mark, 6 or more = found)              and `metadata`. Takes a few seconds.

*Read-only.*

| Parameter | Type | Required | Description |
|---|---|---|---|
| `path` | string | yes |  |

## gen_info

AI video generation: the installed engine and its state (starts it when off; call again after a few seconds), its models with their inputs and parameter ranges (ai_guide: true = notes for you; read one with guide: model id, which returns only that), the file check of the selected model, whether a source is open, the current frame and the generation queue.

*Read-only.*

| Parameter | Type | Required | Description |
|---|---|---|---|
| `guide` | string |  |  |

## gen_set_files

Set the folder the user downloaded a model into (the official folder with model_index.json, or its parent). The app finds the model's files there and checks them; read the check with gen_info.              source: one of the model's file_sources (e.g. make the fp8 file from the official files, or use an fp8 file              the user prepared); each option's help says what to download, the disk and the time — tell the user before choosing.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `folder` | string | yes |  |
| `key` | string |  |  |
| `model` | string | yes |  |
| `source` | string |  |  |

## gen_download_plan

What to download for a model, from its official Hugging Face repositories (pinned revisions), and where to put it. The app and engine download nothing: you download with the user's yes, as the user would. Two steps: without confirm it returns a summary only (download size, free disk, time, GPU memory, license, lighter models): tell the user and ask. After the user agreed, call again with confirm true and total_gb as the summary gave it: then it returns the files, each with its address, the folder for each key, the files already in the app's shared folder (skipped) and a PowerShell script that downloads with resume and checks the SHA-256. folder: where to put the models (default: a folder in the user's home); include_optional also gets optional entries such as the pose model.

*Read-only.*

| Parameter | Type | Required | Description |
|---|---|---|---|
| `confirm` | boolean |  |  |
| `folder` | string |  |  |
| `include_optional` | boolean |  |  |
| `model` | string | yes |  |
| `source` | string |  |  |
| `total_gb` | number |  |  |

## install_engine

Install the generation engine (or its update) from the app's engine list, as the user's [Install] button does. Without confirm it returns the download and disk only: tell the user and ask. With confirm true (after the user agreed) it starts and opens the engines window so the user sees the progress; gen_info tells when the engine is ready.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `confirm` | boolean |  |  |

## gen_open_window

Open an app window for the user: engines (install, update or remove the generation engine; the user presses the buttons) generate (the AI video generation window) or speech (the AI speech generation window, models with output audio).

| Parameter | Type | Required | Description |
|---|---|---|---|
| `window` | string: `engines`, `generate`, `speech` | yes |  |

## generate_video

Queue an AI video generation and return at once (the job runs in the background, one at a time). params: values by parameter id from gen_info (missing ones take the model's defaults; prompt, seconds, size, quality, seed ...). image: "current_frame" or a picture file path, for models that take a picture. inputs: input id -> "source" (the source video from the current frame) or a file path. target: effect (default with a source), append_source or file. output: an mp4 path (a wav path for a model with output audio, whose effect target is an effect audio track) that does not exist yet (default: a new name next to the source). confirm must be true, set only after the user agreed. show_window also opens the generation window. loras: .safetensors files made for this model with a strength; for Wan 2.2 A14B a file whose name says high or low goes to that expert, other files to both.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `confirm` | boolean | yes |  |
| `image` | string |  |  |
| `inputs` | object |  |  |
| `loras` | array |  |  |
| `model` | string | yes |  |
| `output` | string |  |  |
| `params` | object |  |  |
| `show_window` | boolean |  |  |
| `target` | string: `effect`, `append_source`, `file` |  |  |

## generate_status

State of a generation (id from generate_video; without id the running or last finished one): waiting or paused with its place in the queue, running with stage, progress and remaining_seconds, failed with the message, or done with the file path, the settings it used and 4 preview images.

*Read-only.*

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | integer |  |  |

## cancel_generation

Remove a generation from the queue; a running one is stopped. Files already made stay.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |

## playback

Move the current frame or play and pause in the app.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `action` | string: `seek`, `play`, `pause` | yes |  |
| `frame` | integer or string |  | Frame from 0, or "mm:ss:ff" |

## set_view

Change what the app shows: effect shown in the effect viewer, selected object, or the effect region On/Off preview.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `effect_enabled` | boolean |  |  |
| `selected` | integer or null |  |  |
| `shown_effect` | integer |  |  |

## export

Start exporting to a video file. Returns at once; poll export_status. Fails with file_exists when the file exists: ask the user before passing overwrite.

*Can overwrite files or drop work: the AI asks the user first.*

| Parameter | Type | Required | Description |
|---|---|---|---|
| `codec` | string: `h264`, `h265`, `av1`, `vp9` |  |  |
| `encoder` | string: `auto`, `nvenc`, `amf`, `qsv`, `media_foundation`, `svt_av1`, `aom`, `rav1e`, `vpx` |  |  |
| `overwrite` | boolean |  | Replace an existing file. Only after the user agreed; on file_exists, ask the user first |
| `path` | string | yes |  |
| `quality` | integer |  | 1 to 100. |
| `smart_copy` | boolean |  | Copy parts without objects as they are, when the codec matches the source |
| `speed` | string: `fast`, `balanced`, `quality` |  |  |

## export_status

Export state: idle, running, finished (encoder, elapsed_seconds, smart_not_used) or failed (message, retry_encoder).

*Read-only.*

No parameters.

## cancel_export

Cancel the running export.

No parameters.

## Error codes

A failed call returns `code: message` as text with `isError`. Codes the app can return:

- `bad_request`: the request is not valid: unknown or missing arguments, wrong values
- `busy`: an export is running
- `clip_too_long`: the audio did not finish in time and was cancelled; use a shorter range
- `closed`: the app is closing
- `conflict`: the project changed since base_revision; read it again with get_project
- `connection_lost`
- `encoder_unavailable`: no H.264 encoder on this PC
- `engine_failed`
- `engine_not_installed`
- `engine_starting`: the generation engine is starting; try again in a few seconds
- `export_failed`
- `failed`
- `file_exists`
- `file_not_found`
- `first_source`: the first source cannot be moved and nothing can move before it
- `folder_not_found`: the folder of path does not exist
- `internal`: the request was dropped
- `invalid_params`
- `invalid_shape`: a polygon needs at least 3 distinct points and some area
- `missing_media`
- `needs_confirmation`
- `no_audio`: there is no sound: no source has audio or it is switched off, and there is no effect audio
- `no_background`: the edges of the effect video are not one colour; pass background blue, black or plain, or look at it
- `no_effect`: no effect video is open
- `no_effect_frame`
- `no_event`
- `no_font`
- `no_object`
- `no_segment`
- `no_source`: no source video is open; use open_media first
- `no_source_clip`
- `no_subtitle`: no subtitle is open
- `no_track`
- `not_active`
- `not_connected`
- `not_exporting`: no export is running
- `not_found`
- `nothing_to_do`: there is no step to do that with
- `nothing_to_download`
- `open_failed`
- `out_of_range`: a polygon point is outside the video
- `path_required`: the project has no file yet; give a path
- `queue_full`: the queue is full
- `render_failed`
- `size_mismatch`
- `subtitle_locked`: the user locked the subtitle; ask the user to unlock it (lock icon on the subtitle track)
- `timeout`: the app did not answer in time; a dialog may be open in it. The request was cancelled and did not run
- `unknown_model`
- `unknown_tool`
- `unsaved_changes`: the project has unsaved changes; save_project, or pass discard_changes if the user agreed
