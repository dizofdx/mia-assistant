<p align="center">
  <strong>English</strong> · <a href="README.ru.md">Русский</a>
</p>

<div align="center">
  <img src="static/avatar_default.png" width="128" alt="Mia AI">

  # Mia — Offline-First AI Voice Assistant & Telegram Bot

  Personal Windows AI companion with offline voice recognition/synthesis, PC control, Telegram bot, and the Astra web dashboard.

  [![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=flat-square&logo=python&logoColor=white)](https://python.org)
  [![FastAPI](https://img.shields.io/badge/FastAPI-0.100%2B-009688?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
  [![Ollama](https://img.shields.io/badge/Ollama-Offline%20LLM-1f2328?style=flat-square)](https://ollama.com)
  [![Telegram](https://img.shields.io/badge/Telegram-Bot-26A5E4?style=flat-square&logo=telegram&logoColor=white)](https://core.telegram.org/bots)
  [![License](https://img.shields.io/badge/License-MIT-7c6cf0?style=flat-square)](LICENSE)

  [Project Page](https://dizofdx.github.io/mia-assistant/gh-pages/)
</div>

<!-- Screenshots: add clean captures of the Astra web dashboard (no tokens, IDs, or personal data) -->

## Key Features

- **100% offline voice pipeline:** speech-to-text (**Whisper**) + expressive text-to-speech (**Silero TTS**) with zero cloud dependency.
- **Flexible LLM brain:** local **Ollama** (`qwen2.5:3b-instruct` / `7b-instruct`) or cloud **DeepSeek** / any OpenAI-compatible endpoint with 60+ system tool calls.
- **Personal Telegram bot:** control your home PC remotely via text or voice messages, locked to your own `ADMIN_ID`.
- **Astra web dashboard & PWA remote:** monitor CPU/RAM/disks, check assistant status, chat, and manage automation scenarios from desktop or phone over Wi-Fi.
- **Windows automation & media:** launch apps, manage windows, take screenshots, lock PC, control volume with audio ducking, and run YouTube / Yandex Music.
- **Visual scenarios:** trigger multi-step routines (*Rest*, *Focus*, *Game mode*) with one click or a single voice phrase.

## Quick Start

### Option 1: Windows Installer (`MiaInstaller.exe`)

1. Download **`MiaInstaller.exe`** from the repository root (`main` branch).
2. Run the installer and follow the setup wizard.
3. Launch Mia from the created desktop shortcut.

### Option 2: Run from Source (Windows 10/11 x64, Python 3.11+)

```powershell
git clone https://github.com/dizofdx/mia-assistant.git
cd mia-assistant

python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt

Copy-Item config.example.py config.py
# Fill in your Telegram token, ADMIN_ID, and LLM settings inside config.py

python main.py
```

After startup:
- **Voice:** say the wake word (`"Mia"` / `"Мия"` or your custom `HOTWORD_NAMES`).
- **Web dashboard:** open `http://localhost:8000` (or `http://<PC_LAN_IP>:8000` from your phone to install as a PWA).
- **Telegram:** open your bot and send `/start` or a voice note.

<details>
<summary><b>Step-by-step Telegram & LLM Setup</b></summary>

1. **Create a bot via [`@BotFather`](https://t.me/BotFather):** send `/newbot`, choose a name and a username ending in `_bot`, and save the HTTP API token.
2. **Find your Telegram ID** via `@userinfobot` (or `@getmyid_bot`) so only you can control your PC (`ADMIN_ID`).
3. **Edit `config.py`** (never commit it):
   ```python
   TG_TOKEN = "<YOUR_BOT_TOKEN>"
   ADMIN_ID = 123456789  # integer, without quotes
   ```
4. **Choose your LLM backend:**
   - **Local Ollama (free, offline):** install [Ollama for Windows](https://ollama.com/download/windows), run `ollama run qwen2.5:3b-instruct` (or `7b-instruct` with 8 GB+ VRAM). Default config points to `http://127.0.0.1:11434/v1`.
   - **Cloud DeepSeek:** get an API key at [platform.deepseek.com](https://platform.deepseek.com) and set `LLM_BASE_URL = "https://api.deepseek.com"`, `LLM_API_KEY = "<YOUR_API_KEY>"`, `LLM_MODEL = "deepseek-chat"`.
5. **Customize persona & voice** in `config.py`: `HOTWORD_NAMES`, `SILERO_SPEAKER` (`xenia`, `aidar`, `baya`), and `SYSTEM_PROMPT`.

</details>

<details>
<summary><b>Example Commands</b></summary>

| Command (Voice or Telegram) | Action |
| :--- | :--- |
| *"Mia, play my wave"* | Opens Yandex Music in the browser |
| *"Mia, take a screenshot"* | Captures screen (sends photo to Telegram) |
| *"Mia, open YouTube"* | Launches YouTube |
| *"Mia, run rest scenario"* | Chains multiple actions defined in `scenarios/` |
| *"Mia, what's CPU load?"* | Reports CPU, RAM, and free disk space |
| *"Mia, volume up / down"* | Adjusts Windows system volume |
| *"Mia, close active window"* | Closes the foreground app |
| *"Mia, lock PC"* | Locks Windows immediately (`Win+L`) |

</details>

<details>
<summary><b>Project Structure</b></summary>

```text
mia-assistant/
├── main.py              # Entry point launching all subsystems
├── brain.py             # LLM routing, memory, and tool-calling
├── tools.py             # 60+ Windows control tools
├── web_panel.py         # FastAPI server & REST API
├── web_ui.html          # Astra cyberpunk dashboard UI
├── voice.py             # Offline Silero TTS synthesis
├── voice_input.py       # Offline Whisper transcription
├── hotword.py           # Background wake-word detector
├── tg_bot.py            # Telegram bot interface
├── scenarios.py         # Scenario execution engine
├── visual_commands.py   # Visual automation flow editor
├── config.example.py    # Configuration template (copy to config.py)
├── memory.py            # Long-term memory & chat history
├── audio_utils.py       # Audio mixing & ducking
├── tray.py              # Windows system tray icon
├── MiaInstaller.exe     # Prebuilt Windows installer
├── scenarios/           # JSON automation scenarios
├── static/              # Avatar, icons, and web assets
└── requirements.txt     # Python dependencies
```

</details>

<details>
<summary><b>Troubleshooting</b></summary>

- **Telegram bot cannot connect:** `config.py` supports configuring a custom Bot API mirror (`TG_API_SERVER`) or local SOCKS5 proxy (`TG_PROXY = "socks5://127.0.0.1:10809"`).
- **Wake word misses or false-triggers:** tune `HOTWORD_ENERGY_THRESHOLD` in `config.py` (default `0.0035` — lower for quiet mics, raise for noisy rooms).
- **Coding / complex prompts:** pair local Ollama for daily commands with DeepSeek or any OpenAI-compatible endpoint.

</details>

## License

MIT — see [LICENSE](LICENSE).
