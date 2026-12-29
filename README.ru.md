<p align="center">
  <a href="README.md">English</a> · <strong>Русский</strong>
</p>

<div align="center">
  <img src="static/avatar_default.png" width="128" alt="Мия AI">

  # Мия — Голосовой ИИ-ассистент и Telegram-бот для Windows

  Персональный автономный ИИ-компаньон с офлайн-голосом, контролем над ПК, Telegram-ботом и веб-панелью Astra.

  [![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=flat-square&logo=python&logoColor=white)](https://python.org)
  [![FastAPI](https://img.shields.io/badge/FastAPI-0.100%2B-009688?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
  [![Ollama](https://img.shields.io/badge/Ollama-Offline%20LLM-1f2328?style=flat-square)](https://ollama.com)
  [![Telegram](https://img.shields.io/badge/Telegram-Bot-26A5E4?style=flat-square&logo=telegram&logoColor=white)](https://core.telegram.org/bots)
  [![License](https://img.shields.io/badge/License-MIT-7c6cf0?style=flat-square)](LICENSE)

  [Страница проекта](https://dizofdx.github.io/mia-assistant/gh-pages/)
</div>

<!-- Скриншоты: добавьте чистые кадры веб-панели Astra (без токенов, ID и личных данных) -->

## Возможности

- **100% офлайн-голос:** распознавание речи (**Whisper**) + эмоциональный синтез (**Silero TTS**) без облачных задержек.
- **Гибкий мозг (LLM):** локальная **Ollama** (`qwen2.5:3b-instruct` / `7b-instruct`) или облачный **DeepSeek** / любой OpenAI-совместимый эндпоинт с вызовом 60+ системных инструментов.
- **Личный Telegram-бот:** управление ПК текстом и голосовыми сообщениями со смартфона — доступ строго по твоему `ADMIN_ID`.
- **Веб-панель Astra и PWA-пульт:** мониторинг CPU/ОЗУ/дисков, статус ассистента, чат и визуальные сценарии в браузере или на телефоне по Wi-Fi.
- **Контроль Windows и мультимедиа:** запуск программ, управление окнами, скриншоты, блокировка ПК, громкость с audio ducking, Яндекс Музыка и YouTube.
- **Визуальные сценарии:** цепочки действий (*Отдых*, *Фокус*, *Игровой режим*) в один клик или одной голосовой фразой.

## Быстрый старт

### Вариант 1: Готовый инсталлятор (`MiaInstaller.exe`)

1. Скачай **`MiaInstaller.exe`** из корня репозитория (ветка `main`).
2. Запусти установщик и следуй подсказкам мастера.
3. Открой Мию с созданного ярлыка на рабочем столе.

### Вариант 2: Запуск из исходного кода (Windows 10/11 x64, Python 3.11+)

```powershell
git clone https://github.com/dizofdx/mia-assistant.git
cd mia-assistant

python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt

Copy-Item config.example.py config.py
# Вставь свой Telegram-токен, ADMIN_ID и настройки LLM в config.py

python main.py
```

После запуска:
- **Голос:** скажи слово активации (`«Мия»` или своё из `HOTWORD_NAMES`).
- **Веб-панель:** открой `http://localhost:8000` (или `http://<LAN_IP_ПК>:8000` со смартфона для установки PWA).
- **Telegram:** напиши `/start` или отправь голосовое сообщение своему боту.

<details>
<summary><b>Пошаговая настройка Telegram-бота и LLM</b></summary>

1. **Создай бота через [`@BotFather`](https://t.me/BotFather):** отправь `/newbot`, задай имя и юзернейм, оканчивающийся на `_bot`, сохрани HTTP API токен.
2. **Узнай свой Telegram ID** через `@userinfobot` (или `@getmyid_bot`), чтобы ботом мог пользоваться только ты (`ADMIN_ID`).
3. **Заполни `config.py`** (не коммить его):
   ```python
   TG_TOKEN = "<ВАШ_ТОКЕН_БОТА>"
   ADMIN_ID = 123456789  # число без кавычек
   ```
4. **Выбери LLM:**
   - **Локально через Ollama (бесплатно, офлайн):** установи [Ollama для Windows](https://ollama.com/download/windows), выполни `ollama run qwen2.5:3b-instruct` (или `7b-instruct` при 8 ГБ+ VRAM). По умолчанию указан `http://127.0.0.1:11434/v1`.
   - **Облачный DeepSeek:** получи ключ на [platform.deepseek.com](https://platform.deepseek.com) и укажи `LLM_BASE_URL = "https://api.deepseek.com"`, `LLM_API_KEY = "<ВАШ_КЛЮЧ>"`, `LLM_MODEL = "deepseek-chat"`.
5. **Настрой голос и характер** в `config.py`: `HOTWORD_NAMES`, `SILERO_SPEAKER` (`xenia`, `aidar`, `baya`) и `SYSTEM_PROMPT`.

</details>

<details>
<summary><b>Примеры команд</b></summary>

| Команда (голосом или в Telegram) | Что делает Мия |
| :--- | :--- |
| *«Мия, включи мою волну»* | Запускает Яндекс Музыку в браузере |
| *«Мия, сделай скриншот»* | Делает скриншот экрана (в Telegram сразу присылает фото) |
| *«Мия, открой YouTube»* | Открывает YouTube |
| *«Мия, запусти сценарий отдых»* | Выполняет цепочку действий из `scenarios/` |
| *«Мия, какая загрузка процессора?»* | Показывает CPU, RAM и свободное место на дисках |
| *«Мия, сделай потише / погромче»* | Регулирует системную громкость Windows |
| *«Мия, закрой активное окно»* | Закрывает текущую программу |
| *«Мия, заблокируй компьютер»* | Блокирует Windows (`Win+L`) |

</details>

<details>
<summary><b>Структура проекта</b></summary>

```text
mia-assistant/
├── main.py              # Главная точка входа: запуск всех подсистем
├── brain.py             # Интеллект ассистента (LLM, память, tool-calling)
├── tools.py             # 60+ системных инструментов для Windows
├── web_panel.py         # FastAPI веб-сервер и REST API
├── web_ui.html          # Киберпанк веб-интерфейс дашборда Astra
├── voice.py             # Локальный синтез речи Silero TTS (офлайн)
├── voice_input.py       # Локальное распознавание речи Whisper (офлайн)
├── hotword.py           # Фоновый детектор голосового имени («Мия»)
├── tg_bot.py            # Telegram-бот
├── scenarios.py         # Движок выполнения сценариев
├── visual_commands.py   # Визуальный редактор потоков и автоматизаций
├── config.example.py    # Шаблон конфигурации (скопировать в config.py)
├── memory.py            # Долговременная память фактов и диалогов
├── audio_utils.py       # Аудио-эффекты, микширование и ducking
├── tray.py              # Иконка в системном трее Windows
├── MiaInstaller.exe     # Готовый установщик для Windows
├── scenarios/           # JSON-файлы сценариев
├── static/              # Аватар, иконки и стили веб-панели
└── requirements.txt     # Зависимости Python
```

</details>

<details>
<summary><b>Устранение неполадок</b></summary>

- **Бот в Telegram не отвечает:** в `config.py` можно указать зеркало Bot API (`TG_API_SERVER`) или локальный прокси (`TG_PROXY = "socks5://127.0.0.1:10809"`).
- **Мия не реагирует или ложно срабатывает:** подбери `HOTWORD_ENERGY_THRESHOLD` в `config.py` (по умолчанию `0.0035` — меньше для тихого микрофона, больше для шумной комнаты).
- **Сложные задачи / код:** комбинируй локальную Ollama с DeepSeek или любым OpenAI-совместимым API.

</details>

## Лицензия

MIT — см. [LICENSE](LICENSE).
