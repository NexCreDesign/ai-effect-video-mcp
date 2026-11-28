# AI에게 부탁하는 말 예시

[English](conversations.md)

AI에게 이렇게 말하면 됩니다. 파일 경로와 숫자는 예시이니 내 파일에 맞게 바꾸세요. 말투나 표현은 자유롭게 바꿔도 AI가 알아듣습니다.

각 예시 아래의 **AI가 하는 일**을 펼치면 AI가 편집기에 실제로 보내는 명령을 볼 수 있습니다. 궁금한 분만 보면 되고, 쓰는 데는 몰라도 됩니다. (예시는 1초에 30장면인 영상 기준입니다.)

## 1. 영상 열고 싱크 맞추기

> D:\videos\a.mp4를 원본으로, D:\videos\b.mp4를 이펙트로 열고 이펙트를 12프레임 늦춰 줘

원본 영상과 이펙트 영상을 열고, 이펙트 영상이 원본보다 12장면 늦게 시작하게 합니다.

<details>
<summary>AI가 하는 일</summary>

```json
{ "tool": "open_media", "arguments": { "kind": "source", "path": "D:\\videos\\a.mp4" } }
{ "tool": "open_media", "arguments": { "kind": "effect", "path": "D:\\videos\\b.mp4" } }
{ "tool": "edit_project", "arguments": { "changes": [
  { "op": "set_track_offset", "effect": 1, "offset": 12 }
] } }
```

두 번째 명령의 결과로 이펙트 번호(여기서는 1)를 받고, 그 번호로 늦춥니다.
</details>

## 2. 화면에 글자 넣기

> 3초부터 5초까지 오른쪽 위에 '안녕' 글자를 넣어 줘

AI가 글자 크기를 먼저 재서 오른쪽 위 가장자리에 맞춰 넣습니다.

<details>
<summary>AI가 하는 일</summary>

```json
{ "tool": "measure_text", "arguments": { "text": "안녕", "size": 72 } }
{ "tool": "edit_project", "arguments": { "changes": [
  { "op": "add_object", "frame": "00:03:00", "end_frame": "00:05:00",
    "shape": { "type": "text", "x": 1700, "y": 40, "text": "안녕", "size": 72 } }
] } }
```

`"00:03:00"`은 분:초:장면 형식으로 3초입니다.
</details>

## 3. 자막 넣기

> D:\videos\c.srt 자막을 넣고 0.5초 앞당겨 줘

<details>
<summary>AI가 하는 일</summary>

```json
{ "tool": "open_media", "arguments": { "kind": "subtitle", "path": "D:\\videos\\c.srt" } }
{ "tool": "edit_project", "arguments": { "changes": [
  { "op": "set_subtitle_offset", "offset": -15 }
] } }
```

0.5초는 30장면 영상에서 15장면입니다.
</details>

> 방금 만든 대사로 자막을 만들어 줘. 말을 시작할 때 "안녕하세요", 이어서 "만나서 반갑습니다"

AI가 말소리가 있는 곳을 찾아 영상 옆에 자막 파일을 만듭니다. 나중에 "두 번째 자막을 …로 고쳐 줘"라고 하면, 파일을 고칠 수 있는 AI는 파일에서 그 줄만 고치고(`.ass`·`.vtt`의 꾸밈 태그는 그대로), 아니면 파일을 다시 씁니다(바꾸기 전에 물어봅니다). 편집기는 몇 초 안에 파일을 다시 읽습니다. 편집기에서 직접 대사를 고칠 수도 있습니다. 자막이 잠겨 있으면 먼저 "자막" 옆 자물쇠 아이콘을 누르세요.

<details>
<summary>AI가 하는 일</summary>

```json
{ "tool": "find_sound", "arguments": { "start": 0, "end": 300 } }
{ "tool": "write_subtitles", "arguments": { "path": "D:\\videos\\a.srt", "cues": [
  { "start": 30, "end": 75, "text": "안녕하세요" },
  { "start": 90, "end": 150, "text": "만나서 반갑습니다" }
] } }
```

`find_sound`가 소리가 있는 구간을 장면 번호로 알려 주므로(여기서는 30~75, 90~150) 자막이 말하는 동안에 정확히 나옵니다.
</details>

## 4. 영상 이어 붙이고 자르고 페이드 넣기

> 뒤에 D:\videos\d.mp4를 이어 붙이고, d.mp4의 앞 2초를 잘라 내고 1초 페이드 인을 넣어 줘

새 영상은 항상 맨 뒤에 붙습니다. 순서를 바꾸고 싶으면 "두 번째 영상을 세 번째로 옮겨 줘"처럼 부탁하세요(첫 번째 영상은 옮길 수 없습니다).

<details>
<summary>AI가 하는 일</summary>

```json
{ "tool": "open_media", "arguments": { "kind": "source_append", "path": "D:\\videos\\d.mp4" } }
{ "tool": "edit_project", "arguments": { "changes": [
  { "op": "set_source_cut", "source": 2, "start": 60, "end": 900 },
  { "op": "set_source_fade", "source": 2, "fade_in": 30, "fade_out": 0 }
] } }
```

자르기는 그 파일의 처음부터 센 장면 번호입니다. `end`(남길 부분의 끝)는 AI가 파일 길이를 먼저 읽어서 정합니다.
</details>

## 5. 결과 확인하기

> 지금 화면을 보여 줘

> 1분 20초의 페이드가 잘 됐는지 확인해 줘

AI가 그 구간을 사진 여러 장으로 보고, 소리 크기도 함께 확인합니다. 자세한 내용은 [AI가 결과를 확인하는 방법](../docs/checking-video-and-audio.ko.md)에 있습니다.

<details>
<summary>AI가 하는 일</summary>

```json
{ "tool": "look", "arguments": {} }
{ "tool": "frame_at_time", "arguments": { "time": "1:20" } }
{ "tool": "look_range", "arguments": { "start": 2400, "end": 2431, "count": 6, "max_size": 384 } }
{ "tool": "get_audio", "arguments": { "start": 2400, "end": 2431 } }
```
</details>

> 처음 1분 동안 장면이 바뀔 때마다 불꽃을 넣어 줘. 이펙트에서 불꽃이 있는 부분만 복사해 줘

장면이 바뀌는 곳과 불꽃이 있는 상자를 앱이 직접 재서 정확한 숫자로 알려 주므로, AI가 사진을 보고 짐작하지 않아도 됩니다.

<details>
<summary>AI가 하는 일</summary>

```json
{ "tool": "find_cuts", "arguments": { "start": 0, "end": 1800 } }
{ "tool": "find_effect_content", "arguments": { "effect": 1, "start": 0, "end": 60 } }
{ "tool": "edit_project", "arguments": { "changes": [
  { "op": "add_object", "frame": 412, "end_frame": 442, "effect": 1, "blue_key": true,
    "shape": { "type": "rect", "x": 800, "y": 300, "w": 320, "h": 360 }, "effect_position": [500, 120] }
] } }
```

`find_cuts`는 새 장면의 첫 장면 번호(여기서는 412)를, `find_effect_content`는 불꽃 대부분이 있는 상자 `core`(여기서는 {x: 500, y: 120, w: 320, h: 360})를 알려 주고, AI는 그것으로 객체의 크기와 이펙트 위치를 정합니다.
</details>

## 6. 되돌리기

> 방금 것 취소해 줘

AI의 부탁 한 번이 한 단계로 되돌려집니다. 편집기에서 직접 Ctrl+Z를 눌러도 같습니다.

<details>
<summary>AI가 하는 일</summary>

```json
{ "tool": "history", "arguments": { "action": "undo" } }
```
</details>

## 7. 저장하고 내보내기

> 프로젝트를 D:\work\my.evproj로 저장해 줘

> D:\out\final.mp4로 H.265로 내보내 줘

내보내기는 시간이 걸립니다. AI가 진행 상황을 확인하고 끝나면 알려 줍니다. 같은 이름의 파일이 이미 있으면 덮어써도 되는지 먼저 묻습니다.

<details>
<summary>AI가 하는 일</summary>

```json
{ "tool": "save_project", "arguments": { "path": "D:\\work\\my.evproj" } }
{ "tool": "export", "arguments": { "path": "D:\\out\\final.mp4", "codec": "h265" } }
{ "tool": "export_status", "arguments": {} }
```
</details>

## 8. 빈 영상 만들기

> 10초짜리 블루스크린 영상을 만들어서 원본으로 열어 줘

이펙트나 글자의 바탕, 영상 사이의 빈 구간으로 쓸 수 있습니다.

<details>
<summary>AI가 하는 일</summary>

```json
{ "tool": "create_blank_video", "arguments": { "path": "D:\videos\blue10.mp4", "seconds": 10, "color": "blue" } }
```
</details>

## 9. 내 PC에서 AI로 영상·음성 만들기

> 파란 배경에 2초짜리 불꽃을 만들어서 이펙트로 넣어 줘

> 현재 프레임에 "채널에 오신 걸 환영합니다"를 차분한 목소리로 넣어 줘

PC에 무료 엔진과 모델 파일이 있어야 합니다. 처음에는 "엔진을 설치하고 내 컴퓨터에 맞는 가벼운 모델을 받아서 설정해 줘"라고 하면, AI가 모델을 크기와 함께 권하고 허락을 받은 뒤 설치·받기·설정을 합니다(또는 PowerShell에 붙여 넣을 내용을 알려 줍니다). 걸리는 시간을 먼저 알려 주고, 동의해야 시작합니다. 영상은 보통 그래픽 카드에서 몇 분 이상, 대사 한 줄은 몇 초 걸립니다.

<details>
<summary>AI가 하는 일</summary>

```json
{ "tool": "gen_info", "arguments": {} }
{ "tool": "generate_video", "arguments": { "model": "wan21-t2v-1.3b", "confirm": true, "target": "effect",
  "params": { "prompt": "a fire burning on a plain blue background", "seconds": 2 } } }
{ "tool": "generate_status", "arguments": {} }
```

`generate_video`는 바로 돌아오고, AI가 `generate_status`로 끝날 때까지 확인한 뒤 결과를 봅니다. 음성은 음성 모델(예: `zonos-v0.1`)로 같은 방법으로 만들고, 소리는 이펙트 오디오 트랙에 들어갑니다.
</details>

## 10. 여러 창에서 작업하기

> 새 창을 열고 거기서 D:\videos\b.mp4를 열어 줘. 그리고 a.mp4 창에 "2부" 제목을 넣어 줘

**파일 › 새 창**으로(또는 AI에게 부탁해서) 여러 영상을 한꺼번에 띄울 수 있습니다. AI는 영상 파일 이름으로 창을 고릅니다. 창이 여러 개인데 어느 창인지 말하지 않으면 물어봅니다.

<details>
<summary>AI가 하는 일</summary>

```json
{ "tool": "new_window", "arguments": {} }
{ "tool": "open_media", "arguments": { "kind": "source", "path": "D:\\videos\\b.mp4" } }
{ "tool": "list_windows", "arguments": {} }
{ "tool": "select_window", "arguments": { "source": "a.mp4" } }
{ "tool": "edit_project", "arguments": { "changes": [ ... ] } }
```

`select_window`는 이 대화의 다음 호출에 적용되고, 지금 고른 창은 `list_windows`가 알려 줍니다.
</details>
