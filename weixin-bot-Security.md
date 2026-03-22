# 🔒 weixin-bot Security

`weixin-bot` is designed with security as a first-class concern. Here's everything we do to protect your data.

## API Key Encryption

Your API keys are **never stored in plaintext** on disk.

```
User enters key → AES-256-CBC encrypt → Save to ~/.weixin-bot/config.json
                         ↑
              Machine-bound key (hostname + homedir + username → SHA-256)
```

- Algorithm: AES-256-CBC with random IV
- Key derivation: SHA-256 hash of machine-specific identifiers
- Each save generates a new random IV
- Keys are only decrypted in memory at runtime

### What's stored on disk

```json
{
  "provider": "openai",
  "model": "gpt-4o",
  "_encKey": "955701bf...:77da7c3b..."
}
```

The `_encKey` field contains `IV:ciphertext` — not your actual API key.

## File Permissions

| Path | Permission | Description |
|------|-----------|-------------|
| `~/.weixin-bot/` | `700` (drwx------) | Only owner can access directory |
| `~/.weixin-bot/config.json` | `600` (-rw-------) | Only owner can read/write config |
| `~/.weixin-bot/token.json` | `600` (-rw-------) | Only owner can read/write token |

Permissions are set automatically on every save.

## Log Masking

API keys are **never** printed in logs. They're automatically masked:

```
  🤖 weixin-bot is running!
  AI: openai (gpt-4o-mini)
  Key: sk-tes...def          ← masked
```

User messages are also sanitized to prevent log injection attacks (newlines stripped, length capped).

## Rate Limiting

Built-in per-user rate limiting prevents abuse:

| Limit | Value |
|-------|-------|
| Cooldown between messages | 3 seconds |
| Max messages per minute | 10 |

Users who exceed limits get a friendly "请稍等" message.

## Docker Security

The included Dockerfile follows security best practices:

- **Alpine-based** — minimal attack surface
- **Non-root user** — runs as `botuser`, not root
- **No unnecessary packages** — only Node.js runtime
- **Volume for secrets** — config persisted in named volume, not baked into image

```bash
docker run -it \
  -v weixin-bot-data:/home/botuser/.weixin-bot \
  weixin-bot --provider openai --api-key sk-xxx
```

## Network Security

- All API calls use **HTTPS** (TLS)
- WeChat iLink API: `https://ilinkai.weixin.qq.com`
- AI provider APIs: all HTTPS endpoints
- No data sent to any third-party servers
- Everything runs locally on your machine

## What We Don't Do

- ❌ We don't collect telemetry
- ❌ We don't phone home
- ❌ We don't store your messages
- ❌ We don't have a backend server
- ❌ We don't send your API keys anywhere except the provider you chose

## Recommendations

1. **Use environment variables** for API keys when possible:
   ```bash
   OPENAI_API_KEY=sk-xxx npx weixin-bot
   ```

2. **Rotate API keys** periodically

3. **Use Docker** for production deployments

4. **Don't commit** `~/.weixin-bot/` to version control (it's in your home dir, so this shouldn't happen, but just in case)
