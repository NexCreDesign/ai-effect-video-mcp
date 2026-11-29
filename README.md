# AI Effect Video MCP

[한국어](README.ko.md)

**AI Effect Video** is a video editor for Windows. It lays parts of another video (the effect video) over your original video, adds text, mosaics and pictures, and exports the result as a new video.

This repository shows **how to let an AI such as Claude or ChatGPT (Codex) operate the editor for you**. Once connected, you just tell the AI what you want, and the changes appear in the editor right away. If you don't like a change, press Ctrl+Z or keep editing by hand.

> MCP (Model Context Protocol) is a standard way for an AI to use programs on your PC. You don't need to know more than that; just follow the steps below.

## For AI assistants: check your mode before setting this up

If the user asks you to set up this connection, **first check whether you can edit files on the user's own Windows PC** (for example a tool that edits `C:\...` files, or a terminal running on that PC).

- **You can't** in an ordinary chat of Claude Desktop or claude.ai (the **Chat** mode), on the ChatGPT website, or in the **Chat** mode of the ChatGPT desktop app. A code or analysis sandbox you may have there runs on a remote Linux machine: it cannot see `C:\`, `%APPDATA%` or `%LOCALAPPDATA%`, and nothing you write there reaches the user's PC.
- In that case **don't try anyway**: no sandbox commands, no guessed paths, no repeated attempts. Tell the user this once, in their language, and stop:
  > I can't edit files on your PC in this chat. Switch to the **Code** tab at the top of Claude Desktop (Claude Code), choose a folder, and ask me again there. Or do steps 1 and 2 of "Step 2: Connect your AI app" in the README yourself; it takes a minute.
- After the connection works, the editor's tools (`get_status` and the others) work in an ordinary chat too. Only this one-time setting needs file access.

## What you can ask

- "Open a.mp4 as the source and b.mp4 as the effect, and delay the effect by 12 frames."
- "Put the text 'Hello' in the top right from 3 seconds to 5 seconds."
- "Add a one-second fade-in at the start of the second video and check that it looks right."
- "Make a 2-second fire on a blue background with AI and add it as an effect." (needs the free AI engine on your PC)
- "Export to D:\out\final.mp4."

More examples are in [Example requests](examples/conversations.md).

## What you need

- A Windows 11 (64-bit) PC
- One AI app: **Claude Desktop** (easiest), Claude Code, **Work** mode in the ChatGPT desktop app, Codex, or VS Code
  - It does not work on the ChatGPT website or in **Chat** mode of the ChatGPT desktop app.

## Step 1: Get the editor

1. Download the latest `EffectVideo-<version>.zip` from the [Releases page](https://github.com/NexCreDesign/AIEffectVideo_release/releases/latest).
2. Unzip it. Windows **Extract All** makes `EffectVideo-<version>\EffectVideo`. Move the inner `EffectVideo` folder to `C:\Tools` (or another folder you will keep), so you get `C:\Tools\EffectVideo`, the folder this guide uses. There is nothing to install.
   - To update later, replace that `EffectVideo` folder with the new one. The path stays the same, so the setting below keeps working.
3. Double-click `effect_video.exe` in that folder to try it once.
   - If a blue "Windows protected your PC" window appears, click **More info**, then **Run anyway**. It appears because the program is not code-signed yet.

The free edition has every feature. Exported videos carry a small "AI Effect Video Free" mark in the corner.

> `EffectVideo-<version>-ffmpeg-source.zip` on the same page is the source code of the FFmpeg parts inside the editor, provided for license reasons. You don't need it.

## Step 2: Connect your AI app (Claude Desktop)

* **Let an AI do it:** an AI that can edit files on your PC (**Claude Code**, in a terminal or the Code tab of Claude Desktop, **Codex**, or **Work** mode in the ChatGPT desktop app) can make this setting for you. An ordinary Claude Desktop chat (the **Chat** mode) cannot edit files, so switch to the **Code** tab at the top first. Ask:

  > First check that you can edit files on this Windows PC. If you can't (for example this is an ordinary chat, or your sandbox runs on another machine), don't try anything: tell me to switch to the Code tab of Claude Desktop and stop. If you can: add the effectvideo server to the mcpServers in Claude Desktop's settings file claude_desktop_config.json. Set its command to the full path C:\Tools\EffectVideo\effectvideo-mcp.exe. The file can be in %LOCALAPPDATA%\Claude-Data\claude_* (newer versions), %APPDATA%\Claude, or %LOCALAPPDATA%\Packages\Claude_*\LocalCache\Roaming\Claude (Microsoft Store version): change every one of them that exists. Keep the servers that are already there, and check the JSON is valid after saving.

  The file is outside the AI's working folder, so it asks whether it may edit it; allow it, then go to step 3. If it doesn't work, follow steps 1 and 2 yourself. If the AI already added an `effectvideo` entry, only check it; don't add a second one.

1. Open Claude Desktop and choose **Settings › Developer › Edit Config**. A folder with the file `claude_desktop_config.json` opens.
2. Open that file in Notepad, put in the following, and save it.

   ```json
   {
     "mcpServers": {
       "effectvideo": {
         "command": "C:\\Tools\\EffectVideo\\effectvideo-mcp.exe"
       }
     }
   }
   ```

   - Change the path to where `effectvideo-mcp.exe` really is. In this file every `\` must be written **twice**, as `\\`.
   - Point to `effectvideo-mcp.exe` in the editor's folder. Don't copy it elsewhere on its own: it needs the `.dll` files next to it.
   - If the file already has `"mcpServers"`, add only the `"effectvideo": { ... }` part inside its braces `{ }`, separated by a comma.
3. **Quit Claude Desktop completely** and start it again. (If it stays in the system tray after closing the window, quit it from the tray icon.)

For other AI apps, see [Connecting other AI apps](examples/other-clients.md).

## Step 3: Check the connection

Say to the AI:

> Show me the AI Effect Video status.

If the editor was not running, it starts by itself, and the AI tells you its version and what is open. The editor's status bar at the bottom shows **AI connected**.

If it doesn't work, see [Troubleshooting](docs/troubleshooting.md).

## Good to know

- **Safety:** the AI is told to ask you before it throws away unsaved work or replaces an existing file. AI generation on your PC also starts only after you agree to the time and GPU use.
- **Privacy:** pictures of the screen the AI looks at are sent to that AI service. Don't ask it to look at videos that must stay private.
- **Undo:** each request to the AI can be undone with one Ctrl+Z. You can also say "undo that".
- **Only on your PC:** only programs on this PC can connect to the editor. Nothing can connect from the internet.
- **Turning it off:** switch off **Settings › Allow AI connection (MCP)** in the editor. It is on by default.
- **What the AI can't do:** the AI cannot play a video or hear sound. Instead it looks at several still pictures and measures loudness as numbers. See [How the AI checks results](docs/checking-video-and-audio.md).

## Documents

| Document | Read it when |
|---|---|
| [Example requests](examples/conversations.md) | you want ideas for what to ask |
| [How the AI checks results](docs/checking-video-and-audio.md) | you want the AI to review its own work |
| [Troubleshooting](docs/troubleshooting.md) | the connection fails or you see an error |
| [Connecting other AI apps](examples/other-clients.md) | you use something other than Claude Desktop |
| [Tool reference](docs/tools.md), [Rules for the AI](docs/guide-for-ai.md) | you are a developer or want the details |
| [Changelog](CHANGELOG.md) | you want to know what changed |

## Questions and bug reports

Please post in [GitHub Issues](https://github.com/NexCreDesign/ai-effect-video-mcp/issues). It helps to include:

- The editor version: **Help › About AI Effect Video…** in the editor
- What you asked the AI and the error it showed
- The log file: save it with **Help › Save Log…** in the editor

## License

The documents and examples in this repository are under the [MIT License](LICENSE). The AI Effect Video editor (free edition) is free to use, but it is not under the MIT License and its source code is not public. It is governed by the [editor's license terms](https://github.com/NexCreDesign/AIEffectVideo_release/blob/main/LICENSE.md).