# 🤖 weixin-bot-sdk Wiki

Welcome! This wiki covers everything you need to build WeChat bots with `weixin-bot-sdk`.

## Quick Navigation

| Page | Description |
|------|-------------|
| [Getting Started](Getting-Started) | Install, login, and send your first message |
| [API Reference](API-Reference) | Complete API documentation |
| [Architecture](Architecture) | How the iLink Bot API works under the hood |
| [Media Guide](Media-Guide) | Sending and receiving images, videos, files, voice |
| [AI Chatbot Tutorial](AI-Chatbot-Tutorial) | Build an AI-powered WeChat bot |
| [Error Handling](Error-Handling) | Common errors and how to handle them |
| [FAQ](FAQ) | Frequently asked questions |
| [中文文档](Chinese-Docs) | 中文使用指南 |

## What is this?

`weixin-bot-sdk` is an unofficial, standalone SDK for WeChat's **iLink Bot API**. It lets you build WeChat bots with pure Node.js — no WeChat PC client, no protocol hacking, no binary dependencies.

```js
import { WeixinBot } from 'weixin-bot-sdk';

const bot = new WeixinBot();
bot.on('message', (msg) => bot.reply(msg, 'Hello!'));
await bot.login({ onQrCode: (url) => console.log(url) });
bot.start();
```

## Key Features

- ✅ Official WeChat API (no ban risk)
- ✅ Zero dependencies
- ✅ Full TypeScript support
- ✅ Send/receive text, images, videos, files, voice
- ✅ Event-driven architecture
- ✅ Auto credential persistence
