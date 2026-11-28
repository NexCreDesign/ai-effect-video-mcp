# Changelog

What changed in each version of AI Effect Video, as far as AI connection is concerned. Details of every tool are in [docs/tools.md](docs/tools.md).

## 1.1.0

**For users**

- Ask the AI to make short videos and effects with AI on your own PC: it guides you through installing the free engine and the model files, writes the prompt, queues the job and shows you the result.
- Ask the AI to get everything ready ("Install the engine and download a light model that suits my computer"): it asks what you want to make, suggests models with their download size, free disk and time, and **after you agree** installs the engine, downloads the model from its official Hugging Face repository and sets it up. Nothing is downloaded before you agree; if the AI cannot run commands, it gives you a PowerShell script to paste.
- Ask the AI whether a video was exported with the trial or free edition: it checks a hidden mark that stays after re-encoding, resizing or cutting out a part, and the file information.
- The visible mark on trial and free-edition exports is now very faint.
- Ask the AI for a pose skeleton video or a person mask video (white where the person is) from a video of a person, to use with other AI models or as an effect.
- Ask the AI to speak Korean or English lines with a voice made on your own PC (emotion, speed and pitch as numbers, optionally like a voice to imitate): the sound goes on an effect audio track at the current frame or is saved as a WAV file.
- Ask the AI to make subtitles from lines and times, to find the scene changes, the parts with or without sound and the beats, and to copy only the part of an effect video that is not background: the app measures these and gives the AI exact frame numbers and boxes instead of pictures.
- Several editor windows: **File › New Window** opens another empty window, and the AI picks the window by its source video's file name ("in the test.mp4 window ..."). It can also open a new empty window. Starting the editor again brings the open window to the front instead of starting a second copy.
- Subtitles can be edited in the editor (text, start and end, add and delete lines) and are saved to the original SRT, VTT or ASS file, keeping styling tags and the lines you did not edit. When the AI (or any program) changes the subtitle file, the editor reloads it within a few seconds. A lock on the subtitle row, on by default, blocks edits.

**For developers**

- Windows: new tools `list_windows` (open windows by source file name, `selected`), `select_window {source | empty | id}` (routes the following calls of this connection to that window) and `new_window` (opens an empty window and selects it). With one window, calls go to it as before; with several and none selected, editing calls return `choose_window`. `window_closed` when the selected window was closed.
- Subtitles: `get_subtitles` returns `locked`; changing a locked subtitle (offset, `write_subtitles`) returns `subtitle_locked`. The editor watches the subtitle file and reloads it when it changes, so an AI that can edit files may edit `.srt`, `.vtt` or `.ass` directly to keep their styling; `write_subtitles` writes a plain SRT.
- The editor accepts only one running copy: a second start hands its arguments to the running editor on the MCP port + 100 (`EFFECTVIDEO_CONTROL_PORT` to change it).
- New read-only tool `check_trial_mark {path}`: `trial`, `hidden` (found / unclear / not_found), `score`, `metadata`, `frames_checked`.
- `gen_download_plan {model, source?, folder?, include_optional?}`: without `confirm`, a summary only (download size, free disk, time, GPU memory, license, lighter models) to tell the user; with `confirm: true` and the summary's `total_gb`, the files with their official addresses (pinned revisions), where to save them, the files to skip (already in the app's shared folder or downloaded) and a PowerShell script (resumable `curl.exe`, SHA-256 check). The app and engine download no model files. `install_engine {confirm?}`: the same two steps for installing the engine. `gen_set_files` takes `key` to set one file entry from one folder.
- AI video generation on this PC: `gen_info`, `gen_set_files`, `gen_open_window`, `generate_video` (queues and returns at once; needs `confirm: true` after the user agreed), `generate_status` (progress, or the file and 4 preview images), `cancel_generation`.
- `gen_set_files` takes `source`: for fp8 models, make the fp8 file from the official files or use an fp8 file the user prepared (then the official transformer is not downloaded). `gen_info` shows `file_source`; each model's `file_sources` say what to download, the disk and the time.
- `gen_info` marks models that have notes for the AI with `ai_guide: true`; `gen_info {guide: model id}` returns that model's notes (when to pick it, how to turn the user's words into its inputs and parameters, weak points, time, how to check the result). The notes are sent only on request, so the usual `gen_info` stays small.
- Video tools in the model list (no prompt, run with `generate_video`): a pose skeleton video and a person mask video (SAM 2.1) from a video of a person, 30 fps, up to 10 s, the video's size.
- Speech models (`output: audio` in `gen_info`, e.g. Zonos v0.1, Korean or English lines): `generate_video` with the text in `prompt` makes a WAV (`output` a .wav path); target `effect` adds an effect audio track at the current frame (needs a source), `file` only saves it, `append_source` is refused. `generate_status` returns `seconds` instead of preview images. `gen_open_window {window: "speech"}` opens the separate AI speech generation window.
- New tool `write_subtitles {path, cues: [{start, end, text}], overwrite?}`: writes an SRT file from work frames and opens it as the subtitle (replaces the open one).
- New read-only tools that measure instead of showing pictures: `find_effect_content {effect, start, end, count?, background?}` (box of the non-background part of an effect video: `bounds`, `core` = the middle 90%, per frame; background blue, black or any single colour), `find_cuts {start, end}` (hard cuts, `joins` between sources, `scanned_end` when it stops after 50 s), `find_sound {start, end, threshold_db?}` (`sounds`, `silences`, `onsets` in work frames).

## 1.0.0

First public release: a free edition that runs from a zip, without installing.

**For users**

- Connect Claude Desktop, Claude Code, Codex (including Work mode in the ChatGPT desktop app), VS Code and other MCP apps.
- Ask the AI to open videos, join several videos, cut their ends, reorder them and add fades; sync effect videos; add text, mosaics and pictures; open subtitles; check the result with pictures and sound levels; save and export.
- The AI asks before it throws away unsaved work or replaces a file. Each request is one Ctrl+Z.
- Exports from the free edition carry a small watermark.

**For developers**

- 23 tools: status and project (`get_status`, `get_project`, `get_objects_at`, `get_subtitles`, `list_recent_projects`, `list_fonts`, `measure_text`), viewing (`look`, `look_range`), clips (`get_clip`, `get_audio`), frames (`frame_at_time`), editing (`edit_project`, `history`), files (`open_media`, `close_effect`, `save_project`, `probe_media`), playback and view (`playback`, `set_view`), export (`export`, `export_status`, `cancel_export`).
- MCP tool annotations: `readOnlyHint` on the 12 tools that only read, `destructiveHint` on tools that can replace files or drop work.
- `get_clip` returns `duration_seconds` (length of the clip) and `elapsed_seconds` (time it took); `get_audio` returns `duration_seconds`; `export_status` returns `elapsed_seconds` when finished.
- `get_status` reports `edition` as `free`, `trial` or `full`.
