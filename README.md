# Nomad AI v1.0

**A private, portable, offline AI workstation for Windows 10/11.** Run it from a USB drive or any folder:
local AI models (Ollama), an AI agent that can actually work on your PC (Goose), offline live voice,
an offline reference library, a PC rescue toolkit and optional phone control over Telegram - all from one
dark-themed **Nomad Control Center**.

Nothing is sent to the cloud by default. All chats, settings and caches stay inside the Nomad AI folder.

## Quick start

1. Extract `Nomad-AI-v1.0.zip` to a USB drive (exFAT/NTFS, 32 GB+ recommended) or any folder, e.g. `D:\NomadAI` or `C:\NomadAI`.
2. Double-click **`INSTALL-SETUP.bat`**. The wizard:
   1. checks Windows, free space and your internet connection (no hardcoded drive letters);
   2. downloads portable **Python 3.12** and the Python packages (pypdf, duckduckgo-mcp-server, aiohttp, faster-whisper, kokoro-onnx, numpy, comtypes);
   3. downloads portable **Ollama** into `ollama\bin\`;
   4. downloads **ripgrep** and **FFmpeg** into `tools\`;
   5. downloads **Goose** into `goose\app\` and generates a fresh random token for the local voice bridge;
   6. lets you pick AI models: `qwen2.5:7b` (recommended, ~4.7 GB), `llama3.2:3b` (lightweight, ~2 GB), `qwen2.5-coder:7b`, or skip;
   7. optionally downloads the free public-domain reference library (medical, survival, Linux, Git) and indexes it;
   8. creates a **Nomad AI** shortcut and offers to open the Control Center.
3. In the Control Center press **START EVERYTHING**.

Re-run `INSTALL-SETUP.bat` any time - it skips what is already installed and repairs what is missing.

| Command | What it does |
|---|---|
| `INSTALL-SETUP.bat` | Interactive setup / repair |
| `INSTALL-SETUP.bat -DryRun` | Shows every step it would take, downloads nothing |
| `INSTALL-SETUP.bat -Check` | Reports what is installed and syntax-checks all scripts |
| `INSTALL-SETUP.bat -Yes -Models "llama3.2:3b" -Library` | Unattended install |

## Launching

- **Nomad AI** shortcut, or `launch-nomad.bat` - opens the Control Center as Administrator (needed for a few rescue tools).
- `launch-standard.bat` - opens it as a normal user.
- `quick-start.bat` - starts everything without the window. `stop-nomad.bat` - stops everything (safe to unplug).

## What's inside

| Folder / file | Purpose |
|---|---|
| `app\NomadControlCenter.ps1` | Control Center: Dashboard, Models, PC Rescue & Knowledge, Capabilities & Guide, Tools & Folders, Remote (Telegram) |
| `remote\telegram_bridge.py` | Optional Telegram remote: chat, voice notes, /weather, /do, files, clipboard, rescue, takeover |
| `remote\takeover_chat.py` | Full-screen "live remote session" chat window |
| `voice-bridge\` | Offline live voice for Goose (faster-whisper + your local model + Kokoro/Windows voice) |
| `tools\rescue.ps1`, `tools\diag.ps1` | Offline PC rescue kit and read-only diagnostics |
| `tools\index_knowledge.py` | Indexes PDFs/TXT/MD in `knowledge\` for offline search |
| `goose\config\` | Goose settings template with built-in tools + private DuckDuckGo search enabled, plus handy recipes |
| `knowledge\` | Cheat sheets included; the big reference PDFs are optional downloads; drop your own files in `knowledge\personal\` |

## Phone control (optional)

1. In Telegram, message **@BotFather**, send `/newbot`, and copy the token.
2. Control Center > **Remote (Telegram)**: paste the token, **Save Settings**, **Turn ON**.
3. Press **Generate Pairing Code** and send `/pair <code>` to your new bot. The bot then only answers you.
Send `/help` to the bot for all commands. "Allow Full PC Control" is OFF by default - turn it on only if you want
`/do`, `/cmd`, `/get`, screenshots and similar from your phone.

## Requirements

Windows 10 (1809+) or 11, 64-bit; 8 GB RAM minimum (16 GB recommended); NVIDIA GPU optional (much faster);
~10 GB free space for runtimes + one 7B model.

## Privacy & safety

- Models run locally; the voice bridge only listens on 127.0.0.1 and uses a random token created on your PC.
- Telegram messages travel through Telegram's servers - only enable the remote if you want it.
- Goose runs in autonomous mode so it can act without asking. Review what you ask it to do.
- The reference library is for information only and is not a substitute for professional medical care.

## License

Nomad AI scripts: MIT (see `LICENSE.txt`). Downloaded third-party components keep their own licenses.
