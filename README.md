# 🗣️ Local DeepSeek Voice AI – 59+ Hours Non-Stop Chat, Free Forever

Run a fully offline, voice-enabled AI assistant on **Ubuntu** with:
- **DeepSeek** (open-source LLM brain)
- **Whisper.cpp** (speech-to-text)
- **Piper** (text-to-speech)
- **Chroma** (long-term memory)

No API keys. No debit/credit card. No hourly fees.  
All computation happens locally — you own it.

---

## ✨ Features
- 💬 **59+ hours continuous conversation** with memory
- 🧠 Powered by **DeepSeek-R1** or **DeepSeek-V3** (Ollama / vLLM)
- 🎙️ **Speech-to-Text** via Whisper.cpp (offline)
- 🔊 **Text-to-Speech** via Piper (offline)
- 🗂️ **Long-term memory** using Chroma vector DB
- 🖥️ Runs entirely on **Ubuntu**, no internet required after install
- 🆓 **100% free**, no payment info, no hidden charges

---

## 📦 Requirements
- Ubuntu 20.04 or newer
- At least **16GB RAM** (8GB VRAM if using GPU)
- Microphone & speakers (for voice mode)

---

## 🚀 Installation

### 1. Install Ollama & DeepSeek
```bash
curl -fsSL https://ollama.com/install.sh | sh
ollama pull deepseek-r1:7b  # or deepseek-v3:8b
