# FAQ

## Is this safe? Will my WeChat account get banned?

**No ban risk.** This SDK uses WeChat's official iLink Bot API. It's not a hack, hook, or protocol injection. Your bot runs as an official bot identity, not as your personal account.

## How is this different from wxhook / itchat?

| | weixin-bot-sdk | wxhook / itchat |
|---|---|---|
| Method | Official API | Protocol injection |
| Ban risk | None | High |
| Setup | `npm install` | Complex binary setup |
| Stability | Stable (official) | Breaks with updates |
| Capabilities | Bot messages only | Full account access |

## Can the bot read all my chats?

**No.** The bot can only receive messages that users send directly to it. It cannot monitor group chats or other conversations.

## Can I use this for group chats?

Currently, the iLink Bot API is designed for 1-on-1 bot conversations. Group chat support depends on WeChat's API evolution.

## Does the token expire?

Yes, tokens can expire. The SDK emits a `session:expired` event when this happens. You'll need to scan the QR code again.

## Can I run multiple bots?

Yes! Create multiple `WeixinBot` instances with different `credentialsPath` values:

```js
const bot1 = new WeixinBot({ credentialsPath: '.bot1-creds.json' });
const bot2 = new WeixinBot({ credentialsPath: '.bot2-creds.json' });
```

## What Node.js version do I need?

Node.js 18 or higher (for native `fetch` support).

## Can I use this with TypeScript?

Yes! Full type declarations are included. Just import and go:

```ts
import { WeixinBot, ParsedMessage } from 'weixin-bot-sdk';
```

## How does media encryption work?

All media files on WeChat CDN are encrypted with AES-128-ECB. The SDK handles encryption/decryption automatically — you just pass buffers in and get buffers out.

## Is this project affiliated with Tencent/WeChat?

**No.** This is an independent, community-driven project. It was built by reverse-engineering the publicly available `@tencent-weixin/openclaw-weixin` npm package (MIT licensed).
