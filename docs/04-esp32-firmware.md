# 04 — ESP32 Firmware, Hardware, and MCP Notes

Hardware integration and client notes for the **Bilge Xiaozhi ESP32 Stack** (built and configured by **İskender Ünal**).

## Hardware Setup
- **Controller:** ESP32-S3 (`bread-compact-wifi` Xiaozhi build)
- **Audio / Vision Peripherals:** I2S audio path, display output, and camera integration as configured on the target board
- **Network:** Connects over local Wi-Fi or mobile hotspot to the host running Xiaozhi Server (`8000` / `8003`)

## MCP Tools & Control
- Exposes device/assistant actions through MCP-compatible flows alongside voice streaming.
- Keep firmware secrets (Wi-Fi credentials, tokens, device keys) out of version control.

## Operational Notes
- Verify local LLM (`8080`) and Whisper ASR (`8001`) health before powering on the robot for demos.
- Use short, unambiguous Turkish phrasing during live voice tests to minimize turn-around latency.
