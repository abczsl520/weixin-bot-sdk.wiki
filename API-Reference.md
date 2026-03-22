# API Reference

## WeixinBot (High-Level)

### Constructor

```js
import { WeixinBot } from 'weixin-bot-sdk';

const bot = new WeixinBot({
  credentialsPath: '.wx-credentials.json', // Optional: auto-save/load token
  baseUrl: 'https://ilinkai.weixin.qq.com', // Optional: API base URL
  cdnUrl: 'https://novac2c.cdn.weixin.qq.com/c2c', // Optional: CDN URL
});
```

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `bot.isLoggedIn` | `boolean` | Whether the bot has a valid token |
| `bot.api` | `WeixinBotApi` | Low-level API client instance |

### Methods

#### `bot.login(options)`

Start QR code login flow.

```js
const result = await bot.login({
  onQrCode: (url) => console.log('Scan:', url),
  onStatus: (status) => console.log('Status:', status),
  timeoutMs: 300000,   // Default: 5 minutes
  maxQrRefresh: 3,     // Auto-refresh expired QR codes
  botType: '3',        // iLink bot type
});
// Returns: { botToken, botId, baseUrl, userId }
```

#### `bot.start()` / `bot.stop()`

Start or stop the message polling loop.

#### `bot.reply(msg, text)`

Reply to a received message. Automatically uses the correct `contextToken`.

```js
bot.on('message', async (msg) => {
  await bot.reply(msg, 'Got it!');
});
```

#### `bot.sendText(userId, text, contextToken?)`

Send a text message. If `contextToken` is omitted, uses the cached token from the last received message.

#### `bot.sendImage(userId, buffer, contextToken?, caption?)`

Send an image with optional text caption.

```js
import fs from 'node:fs';
const img = fs.readFileSync('photo.jpg');
await bot.sendImage(userId, img, null, 'Check this out!');
```

#### `bot.sendVideo(userId, buffer, contextToken?, caption?)`

Send a video with optional caption.

#### `bot.sendFile(userId, buffer, fileName, contextToken?, caption?)`

Send a file attachment.

```js
const pdf = fs.readFileSync('report.pdf');
await bot.sendFile(userId, pdf, 'report.pdf');
```

#### `bot.downloadImage(imageItem)` → `Promise<Buffer>`

Download and decrypt an image from a received message.

```js
bot.on('message', async (msg) => {
  if (msg.type === 'image') {
    const buf = await bot.downloadImage(msg.image);
    fs.writeFileSync('received.jpg', buf);
  }
});
```

#### `bot.downloadVoice(voiceItem)` → `Promise<Buffer>`
#### `bot.downloadFile(fileItem)` → `Promise<Buffer>`
#### `bot.downloadVideo(videoItem)` → `Promise<Buffer>`

Download other media types.

#### `bot.sendTyping(userId)` / `bot.cancelTyping(userId)`

Show or hide the "typing..." indicator.

### Events

| Event | Callback Args | Description |
|-------|--------------|-------------|
| `message` | `(parsed, raw)` | User sent a message |
| `login` | `(result)` | Login completed |
| `start` | — | Polling started |
| `stop` | — | Polling stopped |
| `error` | `(error)` | Error occurred |
| `session:expired` | — | Token expired |
| `credentials:loaded` | `(data)` | Saved credentials loaded |
| `poll` | `(response)` | Each getUpdates response |

### Parsed Message Object

```js
{
  messageId: 123,
  from: 'user_ilink_id',
  to: 'bot_ilink_id',
  timestamp: 1711100000000,
  contextToken: '...',
  text: 'Hello',
  type: 'text',  // 'text' | 'image' | 'voice' | 'file' | 'video'
  image: { ... },
  voice: { ... },
  file: { ... },
  video: { ... },
  quotedMessage: { title, item },
  raw: { ... },  // Original WeixinMessage
}
```

---

## WeixinBotApi (Low-Level)

Direct HTTP API client. Use when you need fine-grained control.

```js
import { WeixinBotApi } from 'weixin-bot-sdk';
const api = new WeixinBotApi({ token: 'your-bot-token' });
```

### Methods

| Method | Description |
|--------|-------------|
| `getQrCode(botType?)` | Get QR code for login |
| `pollQrStatus(qrcode)` | Poll QR scan status |
| `login(options)` | Full login flow |
| `getUpdates(buf?)` | Long-poll for new messages |
| `sendMessage(userId, items, ctx)` | Send message with item list |
| `sendText(userId, text, ctx)` | Send text message |
| `sendTyping(userId, ticket, status)` | Send typing indicator |
| `getConfig(userId, ctx?)` | Get bot config |

---

## Crypto Utilities

```js
import { encryptAesEcb, decryptAesEcb, parseAesKey } from 'weixin-bot-sdk';

// Encrypt/decrypt buffers
const encrypted = encryptAesEcb(plaintext, key);
const decrypted = decryptAesEcb(ciphertext, key);

// Parse WeChat's aes_key format
const key = parseAesKey(base64String);
```

---

## CDN Utilities

```js
import { downloadMedia, prepareUpload } from 'weixin-bot-sdk';

// Download and decrypt media
const buf = await downloadMedia(encryptedQueryParam, aesKeyBase64);

// Upload media to CDN
const info = await prepareUpload(api, buffer, userId, mediaType);
```

---

## Constants

```js
import { MessageType, MessageItemType, MessageState, UploadMediaType } from 'weixin-bot-sdk';

MessageType.USER    // 1
MessageType.BOT     // 2

MessageItemType.TEXT   // 1
MessageItemType.IMAGE  // 2
MessageItemType.VOICE  // 3
MessageItemType.FILE   // 4
MessageItemType.VIDEO  // 5

UploadMediaType.IMAGE  // 1
UploadMediaType.VIDEO  // 2
UploadMediaType.FILE   // 3
UploadMediaType.VOICE  // 4
```
