# ⚡ weixin-bot Quick Start

Get a WeChat AI chatbot running in 30 seconds. No coding required.

## Install & Run

```bash
npx weixin-bot
```

That's it. First time? The interactive setup walks you through:

1. Choose AI provider (8 options)
2. Enter API key (if needed)
3. Scan QR code with WeChat — **rendered directly in your terminal!**
4. Done — bot is live!

## Terminal QR Code

No need to open a browser. The QR code renders right in your terminal:

```
  📱 Scan with WeChat:

  ██████████████████████████████
  ██ ▄▄▄▄▄ █▀▄▀▄█▀█ ▄▄▄▄▄ ██
  ██ █   █ █▄▀▄ ▀██ █   █ ██
  ██ ▀▀▀▀▀ █ ▀ █▄▀█ ▀▀▀▀▀ ██
  ██████████████████████████████

  🔗 Or open: https://...
```

## With Options

```bash
# OpenAI
npx weixin-bot --provider openai --api-key sk-xxx

# Claude
npx weixin-bot --provider claude --api-key sk-ant-xxx

# Local Ollama (free!)
npx weixin-bot --provider ollama --model llama3

# Codex agent (writes actual code!)
npx weixin-bot --provider codex --api-key sk-xxx

# Claude Code agent
npx weixin-bot --provider claude-code --api-key sk-ant-xxx

# Any OpenAI-compatible API
npx weixin-bot --provider custom --base-url https://my-proxy.com/v1 --api-key xxx

# Echo mode (no AI)
npx weixin-bot --echo

# Environment variables
OPENAI_API_KEY=sk-xxx npx weixin-bot
```

## Auto-Reconnect

Session expired? `weixin-bot` handles it automatically:

```
  ⚠️ Session expired (code: -14)
  🔄 Reconnecting (1/5) in 3s...
  📱 Scan with WeChat:
  [QR Code]
  ✅ Reconnected!
```

Up to 5 retries with exponential backoff (3s → 5s → 10s → 20s → 30s).

## Docker

```bash
docker build -t weixin-bot .
docker run -it -v weixin-bot-data:/home/botuser/.weixin-bot weixin-bot --provider openai --api-key sk-xxx
```

## Re-login

```bash
npx weixin-bot --login
```

## Reset Config

Delete `~/.weixin-bot/config.json` and run again.

## Need More Control?

Use [weixin-bot-sdk](https://github.com/abczsl520/weixin-bot-sdk) — the full SDK with media support, TypeScript, and event-driven API.
