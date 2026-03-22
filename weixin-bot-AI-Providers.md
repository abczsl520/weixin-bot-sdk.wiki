# 🧠 weixin-bot AI Providers

## All 8 Providers

| # | Provider | Flag | API Key | Free? |
|---|----------|------|---------|-------|
| 1 | OpenAI | `--provider openai` | `--api-key sk-xxx` or `OPENAI_API_KEY` | No |
| 2 | Claude | `--provider claude` | `--api-key sk-ant-xxx` or `ANTHROPIC_API_KEY` | No |
| 3 | Gemini | `--provider gemini` | `--api-key xxx` or `GEMINI_API_KEY` | Free tier |
| 4 | Ollama | `--provider ollama` | Not needed | ✅ Local, free |
| 5 | **Codex** 🆕 | `--provider codex` | `--api-key sk-xxx` or `OPENAI_API_KEY` | No |
| 6 | **Claude Code** 🆕 | `--provider claude-code` | `--api-key sk-ant-xxx` or `ANTHROPIC_API_KEY` | No |
| 7 | Custom | `--provider custom` | `--api-key xxx` | Varies |
| 8 | Echo | `--echo` | Not needed | ✅ |

---

## Chat Providers (1-4, 7)

These are standard AI chat APIs — send text, get text back.

### OpenAI

```bash
npx weixin-bot --provider openai --api-key sk-xxx --model gpt-4o
```

Default model: `gpt-4o-mini`. Get key: https://platform.openai.com/api-keys

### Claude (Anthropic)

```bash
npx weixin-bot --provider claude --api-key sk-ant-xxx --model claude-sonnet-4-20250514
```

Default model: `claude-sonnet-4-20250514`. Uses native Claude Messages API. Get key: https://console.anthropic.com/

### Gemini (Google)

```bash
npx weixin-bot --provider gemini --api-key xxx --model gemini-2.0-flash
```

Default model: `gemini-2.0-flash`. Free tier available! Get key: https://aistudio.google.com/apikey

### Ollama (Local)

```bash
ollama serve  # Make sure Ollama is running
npx weixin-bot --provider ollama --model llama3
```

Default URL: `http://localhost:11434/v1`. Free, runs locally. Install: https://ollama.ai

### Custom (Any OpenAI-compatible API)

```bash
npx weixin-bot --provider custom --base-url https://my-proxy.com/v1 --api-key xxx --model my-model
```

Works with: OpenRouter, Together AI, Groq, vLLM, text-generation-webui, any proxy.

---

## 🤯 Agent Providers (5-6)

These are **not** regular chatbots. They're **coding agents** that can read files, run commands, and write code on your machine.

### Codex (OpenAI)

```bash
# Requires: npm i -g @openai/codex
npx weixin-bot --provider codex --api-key sk-xxx
```

Send a WeChat message like "create a Python script that downloads images from a URL" and Codex will actually write the code.

- Runs `codex -q` (quiet mode) under the hood
- Requires `@openai/codex` CLI installed globally
- Uses your `OPENAI_API_KEY`
- 120 second timeout per message

### Claude Code (Anthropic)

```bash
# Requires: npm i -g @anthropic-ai/claude-code
npx weixin-bot --provider claude-code --api-key sk-ant-xxx
```

Same idea as Codex, but powered by Claude. Send coding tasks via WeChat.

- Runs `claude -p` (print mode, non-interactive) under the hood
- Requires `@anthropic-ai/claude-code` CLI installed globally
- Uses your `ANTHROPIC_API_KEY`
- Default model: `sonnet`
- 120 second timeout per message
- Runs with `--dangerously-skip-permissions` (be careful what you ask it to do!)

### Agent Mode Tips

- These agents have **full access** to your local filesystem — be mindful of what you ask
- Best for: coding tasks, file operations, system queries
- Not ideal for: casual chat (use a regular provider for that)
- If the CLI isn't installed, `weixin-bot` will warn you during setup

---

## Security Note

Your API keys are **encrypted** before saving to disk (AES-256-CBC). They never appear in plaintext in config files or logs. See [Security](weixin-bot-Security) for details.
