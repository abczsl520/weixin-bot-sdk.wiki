# weixin-bot Quick Start

`weixin-bot` is a one-command WeChat AI bot. No coding required.

## Install & Run

```bash
npx weixin-bot
```

First time? The interactive setup walks you through:

1. Choose AI provider (OpenAI / Claude / Gemini / Ollama / Custom)
2. Enter API key
3. Scan QR code with WeChat
4. Done — bot is live!

## With Options

```bash
# OpenAI
npx weixin-bot --provider openai --api-key sk-xxx

# Claude
npx weixin-bot --provider claude --api-key sk-ant-xxx

# Local Ollama (free!)
npx weixin-bot --provider ollama --model llama3

# Any OpenAI-compatible API
npx weixin-bot --provider custom --base-url https://my-proxy.com/v1 --api-key xxx

# Echo mode (no AI)
npx weixin-bot --echo

# Environment variables
OPENAI_API_KEY=sk-xxx npx weixin-bot
```

## Re-login

```bash
npx weixin-bot --login
```

## Reset Config

Delete `~/.weixin-bot/config.json` and run again.

## Need More Control?

Use [weixin-bot-sdk](https://github.com/abczsl520/weixin-bot-sdk) — the full SDK with media support, TypeScript, and event-driven API.
