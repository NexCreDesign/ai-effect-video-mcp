# Example requests to AI

[한국어](conversations.ko.md)

Say things like these to the AI. File paths and numbers are examples; change them to match your files. You can word requests any way you like.

Open **What the AI does** under an example to see the commands the AI actually sends to the editor. That's only for the curious; you don't need it. (The examples assume a video with 30 frames per second.)

## 1. Open videos and sync them

> Open D:\videos\a.mp4 as the source and D:\videos\b.mp4 as the effect, and delay the effect by 12 frames.

Opens the original and the effect video, and makes the effect start 12 frames later than the original.

<details>
<summary>What the AI does</summary>

```json
{ "tool": "open_media", "arguments": { "kind": "source", "path": "D:\\videos\\a.mp4" } }
{ "tool": "open_media", "arguments": { "kind": "effect", "path": "D:\\videos\\b.mp4" } }
{ "tool": "edit_project", "arguments": { "changes": [
  { "op": "set_track_offset", "effect": 1, "offset": 12 }
] } }
```

The second command returns the effect's number (1 here), which the AI uses to delay it.
</details>

## 2. Put text on screen

> Put "Hello" in the top right from 3 seconds to 5 seconds.

The AI measures the text first so it sits neatly against the top right edge.

<details>
<summary>What the AI does</summary>

```json
{ "tool": "measure_text", "arguments": { "text": "Hello", "size": 72 } }
{ "tool": "edit_project", "arguments": { "changes": [
  { "op": "add_object", "frame": "00:03:00", "end_frame": "00:05:00",
    "shape": { "type": "text", "x": 1640, "y": 40, "text": "Hello", "size": 72 } }
] } }
```

`"00:03:00"` is minutes:seconds:frames, so 3 seconds.
</details>

## 3. Add subtitles

> Add D:\videos\c.srt and make it half a second earlier.

<details>
<summary>What the AI does</summary>

```json
{ "tool": "open_media", "arguments": { "kind": "subtitle", "path": "D:\\videos\\c.srt" } }
{ "tool": "edit_project", "arguments": { "changes": [
  { "op": "set_subtitle_offset", "offset": -15 }
] } }
```

Half a second is 15 frames in a 30-frame video.
</details>

> Make subtitles from the lines you just made: "Hello" while she starts talking, "Nice to meet you" right after.

The AI finds where the speech is and writes a subtitle file next to the video. To change a line later, say "change the second subtitle to ...": an AI that can edit files changes just that line in the file (styling tags in `.ass` or `.vtt` files stay), otherwise it writes the file again (and asks before replacing it). The editor reloads the file within a few seconds. You can also edit lines yourself in the editor; if the subtitles are locked, click the lock icon next to "Subtitles" first.

<details>
<summary>What the AI does</summary>

```json
{ "tool": "find_sound", "arguments": { "start": 0, "end": 300 } }
{ "tool": "write_subtitles", "arguments": { "path": "D:\\videos\\a.srt", "cues": [
  { "start": 30, "end": 75, "text": "Hello" },
  { "start": 90, "end": 150, "text": "Nice to meet you" }
] } }
```

`find_sound` returns the stretches with sound in frames (here 30-75 and 90-150), so the lines appear exactly while they are spoken.
</details>

## 4. Join videos, cut and fade

> Add D:\videos\d.mp4 at the end, cut off its first 2 seconds, and fade it in over one second.

A new video always goes at the end. To change the order, say "move the second video to third place" (the first video cannot be moved).

<details>
<summary>What the AI does</summary>

```json
{ "tool": "open_media", "arguments": { "kind": "source_append", "path": "D:\\videos\\d.mp4" } }
{ "tool": "edit_project", "arguments": { "changes": [
  { "op": "set_source_cut", "source": 2, "start": 60, "end": 900 },
  { "op": "set_source_fade", "source": 2, "fade_in": 30, "fade_out": 0 }
] } }
```

Cuts count frames from the start of that file. The AI reads the file's length first to set `end` (the end of the part to keep).
</details>

## 5. Check the result

> Show me the screen now.

> Check that the fade at 1:20 looks right.

The AI looks at the stretch as several pictures and checks the sound level too. See [How the AI checks results](../docs/checking-video-and-audio.md).

<details>
<summary>What the AI does</summary>

```json
{ "tool": "look", "arguments": {} }
{ "tool": "frame_at_time", "arguments": { "time": "1:20" } }
{ "tool": "look_range", "arguments": { "start": 2400, "end": 2431, "count": 6, "max_size": 384 } }
{ "tool": "get_audio", "arguments": { "start": 2400, "end": 2431 } }
```
</details>

> Put a spark at every scene change in the first minute, and copy only the part of the effect where the fire is.

The app measures the scene changes and the fire's box itself and gives the AI exact numbers, so the AI does not have to guess from pictures.

<details>
<summary>What the AI does</summary>

```json
{ "tool": "find_cuts", "arguments": { "start": 0, "end": 1800 } }
{ "tool": "find_effect_content", "arguments": { "effect": 1, "start": 0, "end": 60 } }
{ "tool": "edit_project", "arguments": { "changes": [
  { "op": "add_object", "frame": 412, "end_frame": 442, "effect": 1, "blue_key": true,
    "shape": { "type": "rect", "x": 800, "y": 300, "w": 320, "h": 360 }, "effect_position": [500, 120] }
] } }
```

`find_cuts` gives the first frame of each new shot (412 here); `find_effect_content` gives `core`, the box where most of the fire is ({x: 500, y: 120, w: 320, h: 360} here), used for the object's size and effect position.
</details>

## 6. Undo

> Undo that.

Each request to the AI is undone in one step. Pressing Ctrl+Z in the editor does the same.

<details>
<summary>What the AI does</summary>

```json
{ "tool": "history", "arguments": { "action": "undo" } }
```
</details>

## 7. Save and export

> Save the project as D:\work\my.evproj.

> Export to D:\out\final.mp4 in H.265.

Exporting takes a while. The AI keeps an eye on it and tells you when it's done. If a file with that name exists, it asks before replacing it.

<details>
<summary>What the AI does</summary>

```json
{ "tool": "save_project", "arguments": { "path": "D:\\work\\my.evproj" } }
{ "tool": "export", "arguments": { "path": "D:\\out\\final.mp4", "codec": "h265" } }
{ "tool": "export_status", "arguments": {} }
```
</details>

## 8. Make a blank video

> Make a 10-second blue screen video and open it as the source.

Useful as a background for effects or text, or as a gap between videos.

<details>
<summary>What the AI does</summary>

```json
{ "tool": "create_blank_video", "arguments": { "path": "D:\videos\blue10.mp4", "seconds": 10, "color": "blue" } }
```
</details>

## 9. Make video or speech with AI on your PC

> Make a 2-second fire on a blue background and add it as an effect.

> Say "Welcome to our channel" in a calm voice at the current frame.

This needs the free engine and model files on your PC; the first time, ask "Install the engine and download a light model that suits my computer": the AI suggests models with their sizes and, after you agree, installs, downloads and sets them up (or gives you a script to paste into PowerShell). It tells you how long it will take and starts only when you agree. A video takes minutes or longer on an ordinary graphics card; a line of speech takes seconds.

<details>
<summary>What the AI does</summary>

```json
{ "tool": "gen_info", "arguments": {} }
{ "tool": "generate_video", "arguments": { "model": "wan21-t2v-1.3b", "confirm": true, "target": "effect",
  "params": { "prompt": "a fire burning on a plain blue background", "seconds": 2 } } }
{ "tool": "generate_status", "arguments": {} }
```

`generate_video` returns at once; the AI checks `generate_status` until it's done and looks at the result. For speech it uses a speech model (such as `zonos-v0.1`) the same way, and the sound goes on an effect audio track.
</details>

## 10. Work in several windows

> Open a new window and open D:\videos\b.mp4 there. Then add the title "Part 2" in the a.mp4 window.

With **File › New Window** (or when you ask the AI) the editor shows several videos at once. The AI picks the window by its video's file name; if several windows are open and you don't say which, it asks.

<details>
<summary>What the AI does</summary>

```json
{ "tool": "new_window", "arguments": {} }
{ "tool": "open_media", "arguments": { "kind": "source", "path": "D:\\videos\\b.mp4" } }
{ "tool": "list_windows", "arguments": {} }
{ "tool": "select_window", "arguments": { "source": "a.mp4" } }
{ "tool": "edit_project", "arguments": { "changes": [ ... ] } }
```

`select_window` applies to the following calls of this conversation; `list_windows` shows which one is selected.
</details>
