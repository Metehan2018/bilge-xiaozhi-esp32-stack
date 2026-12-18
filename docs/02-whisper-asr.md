# 02 — Local Whisper ASR Server

Local Turkish speech-to-text (ASR) configuration for the **Bilge Xiaozhi ESP32 Stack** (built and configured by **İskender Ünal**).

## Overview
- **Script:** `whisper_server.py`
- **Port:** `8001`
- **Endpoint:** `http://127.0.0.1:8001/v1/audio/transcriptions`
- **Language:** Turkish (`tr`)

## Recommended Settings
- Force `language="tr"` to avoid accidental language switching on short utterances.
- Use a short Turkish `initial_prompt` (for example, common robot commands and names) to improve recognition accuracy.
- Keep audio input at 16 kHz mono WAV/PCM when forwarding from Xiaozhi Server.

## Notes
- Running Whisper locally keeps voice data on-premise and avoids cloud ASR latency.
- Temporary audio files (`*.wav`, `*.mp3`, `tmp/`) are excluded by `.gitignore`.
