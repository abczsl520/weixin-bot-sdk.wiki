# Architecture

## How iLink Bot API Works

WeChat's iLink Bot is an official bot platform that works similarly to Telegram's Bot API.

### System Overview

```
┌─────────────────┐                    ┌──────────────────────────┐
│                  │   1. Get QR Code   │                          │
│   Your Bot      │ ──────────────────► │   iLink Bot API          │
│   (Node.js)     │                    │   ilinkai.weixin.qq.com  │
│                  │ ◄── 2. QR URL ──── │                          │
│                  │                    │                          │
│                  │   3. Poll Status   │                          │
│                  │ ──────────────────► │                          │
│                  │ ◄── bot_token ──── │                          │
│                  │                    │                          │
│                  │   4. getUpdates    │                          │
│                  │ ──────────────────► │   (long-poll, 35s)      │
│                  │ ◄── messages ───── │                          │
│                  │                    │                          │
│                  │   5. sendMessage   │                          │
│                  │ ──────────────────► │                          │
└────────┬────────┘                    └──────────────────────────┘
         │
         │  6. Media upload/download
         │     (AES-128-ECB encrypted)
         ▼
┌──────────────────────────────┐
│   WeChat CDN                 │
│   novac2c.cdn.weixin.qq.com │
└──────────────────────────────┘
```

### Authentication

1. Bot requests a QR code via `GET /ilink/bot/get_bot_qrcode?bot_type=3`
2. User scans QR with WeChat mobile
3. Bot polls `GET /ilink/bot/get_qrcode_status?qrcode=xxx` (long-poll)
4. On confirmation, server returns `bot_token` + `ilink_bot_id`
5. All subsequent requests use `Authorization: Bearer <bot_token>`

### Message Flow

**Receiving:**
- Bot sends `POST /ilink/bot/getupdates` with `get_updates_buf` (cursor)
- Server holds the connection up to 35 seconds (long-poll)
- Returns new messages + updated cursor
- Bot loops: send cursor → get messages → repeat

**Sending:**
- Bot sends `POST /ilink/bot/sendmessage` with message payload
- Must include `context_token` from the received message (conversation binding)
- Each message has a `client_id` for deduplication

### Media Encryption

All media files on WeChat CDN are encrypted with **AES-128-ECB** (PKCS7 padding):

**Upload flow:**
1. Generate random 16-byte AES key
2. Calculate file MD5 and encrypted size
3. Request upload URL via `POST /ilink/bot/getuploadurl`
4. Encrypt file with AES-128-ECB
5. Upload ciphertext to CDN via `POST <cdn>/upload?encrypted_query_param=...`
6. CDN returns `x-encrypted-param` header (download reference)

**Download flow:**
1. Build URL: `<cdn>/download?encrypted_query_param=...`
2. Download ciphertext
3. Parse AES key from message (base64 → raw bytes or hex)
4. Decrypt with AES-128-ECB

### Key Headers

| Header | Value | Purpose |
|--------|-------|---------|
| `Authorization` | `Bearer <bot_token>` | Authentication |
| `AuthorizationType` | `ilink_bot_token` | Auth type identifier |
| `X-WECHAT-UIN` | Random base64 | Request fingerprint |
| `Content-Type` | `application/json` | API requests |
| `iLink-App-ClientVersion` | `1` | QR status polling |

### API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/ilink/bot/get_bot_qrcode` | GET | Get login QR code |
| `/ilink/bot/get_qrcode_status` | GET | Poll QR scan status |
| `/ilink/bot/getupdates` | POST | Long-poll for messages |
| `/ilink/bot/sendmessage` | POST | Send a message |
| `/ilink/bot/sendtyping` | POST | Send typing indicator |
| `/ilink/bot/getconfig` | POST | Get bot config |
| `/ilink/bot/getuploadurl` | POST | Get CDN upload URL |
