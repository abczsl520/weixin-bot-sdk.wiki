# weixin-bot Commands

## CLI Options

```
npx weixin-bot [options]

Options:
  --provider <name>   AI provider: openai | claude | gemini | ollama | custom
  --api-key <key>     API key
  --base-url <url>    Custom API base URL
  --model <name>      Model name
  --echo              Echo mode (no AI)
  --login             Force re-login
  -h, --help          Show help
  -v, --version       Show version
```

## User Slash Commands

Users can send these to the bot in WeChat:

| Command | Description |
|---------|-------------|
| `/clear` | Clear conversation history for this user |
| `/help` | Show available commands |
| `/ping` | Check if bot is alive (replies "🏓 Pong!") |

## Files

| Path | Description |
|------|-------------|
| `~/.weixin-bot/config.json` | AI provider config (provider, key, model) |
| `~/.weixin-bot/token.json` | WeChat login token |

Delete these files to reset.
