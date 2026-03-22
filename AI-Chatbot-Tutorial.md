# AI Chatbot Tutorial

Build a WeChat AI chatbot powered by OpenAI, Claude, or any LLM API.

## Basic Setup

```js
import { WeixinBot } from 'weixin-bot-sdk';

const OPENAI_API_KEY = process.env.OPENAI_API_KEY;
const MODEL = 'gpt-4o-mini';

const bot = new WeixinBot({ credentialsPath: '.wx-credentials.json' });

// Per-user conversation history
const conversations = new Map();

async function chat(userId, text) {
  if (!conversations.has(userId)) conversations.set(userId, []);
  const history = conversations.get(userId);
  history.push({ role: 'user', content: text });

  // Keep last 20 messages
  if (history.length > 20) history.splice(0, history.length - 20);

  const res = await fetch('https://api.openai.com/v1/chat/completions', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${OPENAI_API_KEY}`,
    },
    body: JSON.stringify({
      model: MODEL,
      messages: [
        { role: 'system', content: 'You are a helpful assistant.' },
        ...history,
      ],
    }),
  });

  const data = await res.json();
  const reply = data.choices[0].message.content;
  history.push({ role: 'assistant', content: reply });
  return reply;
}

bot.on('message', async (msg) => {
  if (msg.type === 'text') {
    await bot.sendTyping(msg.from, msg.contextToken).catch(() => {});
    const reply = await chat(msg.from, msg.text);
    await bot.reply(msg, reply);
  }
});

if (!bot.isLoggedIn) {
  await bot.login({ onQrCode: (url) => console.log('Scan:', url) });
}
bot.start();
```

## With Claude

```js
const reply = await fetch('https://api.anthropic.com/v1/messages', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'x-api-key': process.env.ANTHROPIC_API_KEY,
    'anthropic-version': '2023-06-01',
  },
  body: JSON.stringify({
    model: 'claude-sonnet-4-20250514',
    max_tokens: 1024,
    messages: history,
  }),
});
```

## Tips

- Use `bot.sendTyping()` before calling the LLM — gives users feedback
- Keep conversation history per-user with a Map
- Set a max history length to control token usage
- Handle errors gracefully — LLM APIs can timeout
