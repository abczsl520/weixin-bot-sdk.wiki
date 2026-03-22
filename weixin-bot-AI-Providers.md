# weixin-bot AI Providers

## Supported Providers

| Provider | Flag | API Key | Free? |
|----------|------|---------|-------|
| OpenAI | `--provider openai` | `--api-key sk-xxx` or `OPENAI_API_KEY` | No |
| Claude | `--provider claude` | `--api-key sk-ant-xxx` or `ANTHROPIC_API_KEY` | No |
| Gemini | `--provider gemini` | `--api-key xxx` or `GEMINI_API_KEY` | Free tier |
| Ollama | `--provider ollama` | Not needed | ✅ Local, free |
| Custom | `--provider custom` | `--api-key xxx` | Varies |
| Echo | `--echo` | Not needed | ✅ |

## OpenAI

```bash
npx weixin-bot --provider openai --api-key sk-xxx --model gpt-4o
```

Default model: `gpt-4o-mini`

Get API key: https://platform.openai.com/api-keys

## Claude (Anthropic)

```bash
npx weixin-bot --provider claude --api-key sk-ant-xxx --model claude-sonnet-4-20250514
```

Default model: `claude-sonnet-4-20250514`

Uses native Claude Messages API (not OpenAI-compatible wrapper).

Get API key: https://console.anthropic.com/

## Gemini (Google)

```bash
npx weixin-bot --provider gemini --api-key xxx --model gemini-2.0-flash
```

Default model: `gemini-2.0-flash`

Uses Gemini's OpenAI-compatible endpoint.

Get API key: https://aistudio.google.com/apikey

## Ollama (Local)

```bash
# Make sure Ollama is running first
ollama serve

# Then start the bot
npx weixin-bot --provider ollama --model llama3
```

Default URL: `http://localhost:11434/v1`

Free, runs locally. Install: https://ollama.ai

## Custom (Any OpenAI-compatible API)

```bash
npx weixin-bot --provider custom --base-url https://my-proxy.com/v1 --api-key xxx --model my-model
```

Works with any API that supports the OpenAI chat/completions format:
- OpenRouter
- Together AI
- Groq
- Local vLLM / text-generation-webui
- Any proxy or relay
