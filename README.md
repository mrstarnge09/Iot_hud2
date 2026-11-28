# Iot_hud2
Event-driven PyQt6 live auto-popup STARK HUD with USB/COM auto-detection, Arduino UNO serial bridge, and Gemini-powered vice-versa C++ (.ino) ↔ Python code generation.
# S.T.A.R.K. Omni HUD

An event-driven desktop studio and live auto-popup Heads-Up Display (HUD) built with **PyQt6**, **PySerial**, and **Google Gemini (`google-genai`)**. It automatically detects connected USB/COM microcontrollers (such as Arduino UNO), bridges serial telemetry, compiles/uploads `.ino` sketches via `arduino-cli`, and performs vice-versa AI code generation between Arduino C/C++ and Python.

## Features
- **USB/COM Auto-Detection:** Scans and binds to connected serial boards automatically at `9600` baud with auto-reconnect and upload port locking.
- **Vice-Versa AI Code Generation:** Converts Arduino C/C++ (`.ino`) sketches into runnable `pyserial` Python scripts—and converts Python serial scripts back into `.ino` firmware—using task-routed Gemini models (`gemini-2.5-flash` / `gemini-2.5-pro`).
- **One-Click Compile, Upload & Auto-Run:** Compiles and flashes sketches via `arduino-cli`, generates the matching Python bridge, and executes it without COM port collisions.
- **Live Auto-Popup HUD Overlay:** Frameless, always-on-top translucent PyQt6 HUD that stays hidden until serial events, build alerts, or AI prompts trigger live streaming cards.
- **Reverse Engineering & Dataset Capture:** Inspect hardware serial traffic, decode unknown device protocols, and export paired C/Python examples to train your own lightweight local models.

## Reverse Engineering & Training Your Own Lightweight Model
You can use **S.T.A.R.K. Omni HUD** as a live protocol sniffer and dataset generator to train your own small, fast offline model (such as a fine-tuned Gemma, Qwen, or Llama model via Ollama / LoRA):

1. **Sniff & Reverse-Engineer Unknown Hardware Protocols:**
   - Connect any unknown serial/microcontroller device over USB/COM.
   - Watch raw incoming bytes and line patterns (`EVENT:`, sensor frames, baud behavior) in the **Serial & Build Log** tab.
   - Trigger test commands (`ACK:`, `PING`, custom strings) and observe device responses to map out its command-and-response protocol.
2. **Capture Paired `.ino` ↔ `.py` Training Data:**
   - Every time you run **UPLOAD C + AUTO-GEN & RUN PYTHON** or **PYTHON -> C (.INO) VIA AI**, save the input sketch (`stark_uno_sketch.ino`) alongside the verified output script (`generated_uno_bridge.py`) as a JSONL instruction-response pair:
```json
{"instruction": "Generate a Python pyserial bridge for this Arduino UNO sketch", "input": "<.ino code>", "output": "<verified .py code>"}
