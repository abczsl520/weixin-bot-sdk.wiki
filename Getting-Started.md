# Getting Started

## Prerequisites

- Node.js >= 18.0.0
- A WeChat account (for scanning QR code)

## Installation

```bash
# From npm
npm install weixin-bot-sdk

# Or clone from GitHub
git clone https://github.com/abczsl520/weixin-bot-sdk.git
cd weixin-bot-sdk
```

## Your First Bot

Create a file called `my-bot.js`:

```js
import { WeixinBot } from 'weixin-bot-sdk';

const bot = new WeixinBot({
  credentialsPath: '.wx-credentials.json', // Saves login token for reuse
});

// Handle incoming messages
bot.on('message', async (msg) => {
  console.log(`${msg.from}: ${msg.text}`);
  await bot.reply(msg, `You said: ${msg.text}`);
});

// Handle errors
bot.on('error', (err) => console.error('Error:', err.message));

// Login
if (!bot.isLoggedIn) {
  await bot.login({
    onQrCode: (url) => {
      console.log('📱 Scan this QR code with WeChat:');
      console.log(url);
    },
    onStatus: (status) => {
      if (status === 'scaned') console.log('👀 Scanned! Confirm on your phone...');
    },
  });
  console.log('✅ Login successful!');
}

// Start receiving messages
bot.start();
console.log('🤖 Bot is running!');
```

Run it:

```bash
node my-bot.js
```

## Login Flow

1. Your bot calls `bot.login()` which requests a QR code from WeChat
2. The `onQrCode` callback receives a URL — display it to the user
3. User scans the QR code with WeChat mobile app
4. User confirms on their phone
5. Bot receives a `bot_token` and starts working

### Auto-Login

When you set `credentialsPath`, the token is saved to a JSON file. Next time you start the bot, it skips the QR scan:

```js
const bot = new WeixinBot({
  credentialsPath: '.wx-credentials.json',
});

if (bot.isLoggedIn) {
  console.log('Auto-login with saved token');
  bot.start();
} else {
  await bot.login({ ... });
  bot.start();
}
```

### Token Expiry

Tokens can expire. When this happens, the bot emits a `session:expired` event:

```js
bot.on('session:expired', () => {
  console.log('Token expired, need to re-login');
  // Restart your bot process to trigger a new QR scan
});
```

## Next Steps

- [API Reference](API-Reference) — Full documentation
- [Media Guide](Media-Guide) — Send images, videos, files
- [AI Chatbot Tutorial](AI-Chatbot-Tutorial) — Build an AI bot
