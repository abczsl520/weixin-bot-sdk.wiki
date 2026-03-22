# 📝 weixin-bot Commands

## CLI Options

```
npx weixin-bot [options]

Options:
  --provider <name>   openai | claude | gemini | ollama | codex | claude-code | custom
  --api-key <key>     API key
  --base-url <url>    Custom API base URL
  --model <name>      Model name
  --echo              Echo mode (no AI)
  --login             Force re-login
  -h, --help          Show help
  -v, --version       Show version

Environment Variables:
  OPENAI_API_KEY      OpenAI API key
  ANTHROPIC_API_KEY   Claude API key
  GEMINI_API_KEY      Gemini API key
```

## User Slash Commands

Users can send these to the bot in WeChat:

| Command | Description |
|---------|-------------|
| `/clear` | Clear conversation history for this user |
| `/help` | Show available commands |
| `/ping` | Check if bot is alive (replies "🏓 Pong!") |
| `/status` | Show bot uptime, message count, and AI provider |

## Files

| Path | Permission | Description |
|------|-----------|-------------|
| `~/.weixin-bot/` | `700` | Config directory |
| `~/.weixin-bot/config.json` | `600` | AI provider config (encrypted API key) |
| `~/.weixin-bot/token.json` | `600` | WeChat login token |

Delete these files to reset.

## Auto-Reconnect Behavior

When the WeChat session expires (error code -14 or -13):

1. `weixin-bot` detects the expired session
2. Waits with exponential backoff: 3s → 5s → 10s → 20s → 30s
3. Re-initiates QR login automatically
4. Resumes message polling after successful reconnect
5. Gives up after 5 failed attempts

## Rate Limiting

Built-in per-user rate limiting:

- **3 second** cooldown between messages from the same user
- **10 messages per minute** maximum per user
- Exceeding limits returns a friendly "请稍等" message
