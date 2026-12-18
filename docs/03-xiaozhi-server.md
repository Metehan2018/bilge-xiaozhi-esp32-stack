# 03 — Xiaozhi Server Configuration

Application and WebSocket server setup for the **Bilge Xiaozhi ESP32 Stack** (built and configured by **İskender Ünal**).

## Overview
- **Entrypoint:** `xiaozhi-server/app.py`
- **Ports:** `8000` (HTTP/API) and `8003` (WebSocket)
- **Role:** Bridges ESP32 audio/MCP requests with the local Whisper ASR (`8001`) and Bilge LLM (`8080`).

## Key Configuration Files
- `agent-base-prompt.txt` — System prompt tuned for short, natural Turkish voice replies.
- `data/.config.yaml` — Runtime configuration (excluded via `.gitignore` because it contains local paths and API keys such as `plugins.get_weather.api_key`).
- `openai.py` — LLM client adjustments including stop sequences and emoji filtering.

## Tuning Notes
- **Stop Sequences:** Configured to cut off runaway generations and stray role tags cleanly during streaming.
- **Emoji Filtering:** Strips emojis before text-to-speech playback so the voice synthesizer does not attempt to read emoji descriptions aloud.
- **Security:** Never commit `data/.config.yaml` or any file containing real API keys.
