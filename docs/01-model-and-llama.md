# 01 — Bilge Model Setup and llama-server

Local LLM server configuration for the **Bilge Xiaozhi ESP32 Stack** (built and configured by **İskender Ünal**).

## Paths Used
- **Model:** `C:\bilge_v2\models\bilge-9b-sohbet-v1.gguf`
- **Binary:** `C:\bilge_v2\llama\llama-b13269-bin-win-cuda-12.4-x64\llama-server.exe`
- **Endpoint:** `http://127.0.0.1:8080/v1`

## Launcher (`start_bilge.bat`)
```bat
@echo off
cd /d "C:\bilge_v2\llama\llama-b13269-bin-win-cuda-12.4-x64"
llama-server.exe -m "C:\bilge_v2\models\bilge-9b-sohbet-v1.gguf" --port 8080 -ngl 99 -c 4096 --jinja --temp 0.4 --top-p 0.9 --repeat-penalty 1.05 -n 150
pause
