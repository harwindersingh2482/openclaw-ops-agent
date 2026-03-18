# 🦞 OpenClaw Ops Agent

A locally-hosted autonomous AI agent powered by **OpenClaw v2026.3.13** — connected to WhatsApp and running 24/7 as a systemd service on WSL2 (Ubuntu).

Built by **Harwinder Singh** — Operations Architect & AI Automation Engineer

---

## 🚀 What It Does
```
WhatsApp Message
      ↓
OpenClaw Gateway (port 18789)
      ↓
OpenRouter API (openrouter/auto model)
      ↓
AI Agent processes + responds
      ↓
Reply back to WhatsApp
```

---

## 🛠️ Tech Stack

![OpenClaw](https://img.shields.io/badge/OpenClaw-v2026.3.13-red)
![OpenRouter](https://img.shields.io/badge/OpenRouter-API-blue)
![WhatsApp](https://img.shields.io/badge/WhatsApp-Connected-green)
![Node.js](https://img.shields.io/badge/Node.js-v24.14.0-green)
![WSL2](https://img.shields.io/badge/WSL2-Ubuntu-orange)

---

## ⚙️ Installation

### Prerequisites
- WSL2 (Ubuntu)
- Node.js v18+
- npm

### Step 1 — Install OpenClaw
```bash
curl -fsSL https://openclaw.ai/install.sh | bash
```

### Step 2 — Set environment variables
Add to `~/.bashrc`:
```bash
export OPENCLAW_HOME=/mnt/d/Projects/openclaw
export OPENCLAW_STATE_DIR=/mnt/d/Projects/openclaw/state
export OPENCLAW_CONFIG_PATH=/mnt/d/Projects/openclaw/config/openclaw.json
export NODE_COMPILE_CACHE=/var/tmp/openclaw-compile-cache
export OPENCLAW_NO_RESPAWN=1
```

### Step 3 — Create directories
```bash
mkdir -p $OPENCLAW_HOME/state $OPENCLAW_HOME/config
```

### Step 4 — Security hardening
```bash
chmod 700 /mnt/d/Projects/openclaw/state
chmod 600 /mnt/d/Projects/openclaw/config/openclaw.json
chmod 700 /mnt/d/Projects/openclaw/state/credentials
```

### Step 5 — Run onboarding
```bash
openclaw onboard
```
- Select your LLM provider (OpenRouter recommended — free tier available)
- Link WhatsApp by scanning QR code
- Enable `session-memory` hook

### Step 6 — Start gateway
```bash
openclaw gateway start
```

---

## 🔑 Key Commands
```bash
openclaw status          # Check everything
openclaw gateway restart # Restart after config changes
openclaw logs --follow   # Watch live logs
openclaw doctor          # Health check
openclaw dashboard       # Open web UI (http://127.0.0.1:18789)
```

---

## 🏗️ Architecture

| Component | Details |
|-----------|---------|
| Gateway | Local mode on port `18789` |
| Model | `openrouter/auto` |
| Channel | WhatsApp |
| DM Policy | Allowlist (your number only) |
| Memory | `session-memory` hook enabled |
| Service | systemd `openclaw-gateway.service` |

---

## 🔒 Security Notes

- Running in local mode only — not exposed to public internet
- DM policy set to allowlist — only your number can message the agent
- Credentials stored with `chmod 600` permissions
- State directory protected with `chmod 700`
- Never expose gateway port to public internet

---

## 🗺️ Roadmap

- [ ] Custom skill: Trello task creator
- [ ] Custom skill: Notion page updater
- [ ] Custom skill: Google Sheets logger
- [ ] Connect to FastAPI multi-llm-router backend

---

## 👤 Author

**Harwinder Singh**
Operations Architect • Automation Engineer • AI Systems
📍 Hoshiarpur, Punjab, India
🔗 [LinkedIn](https://linkedin.com/in/harwinder-singh-16a6572a6)
📧 harwindersingh2482@gmail.com