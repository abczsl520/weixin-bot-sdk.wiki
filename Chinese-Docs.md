# 中文文档

## 简介

`weixin-bot-sdk` 是一个独立的微信机器人 SDK，基于微信官方 iLink Bot API。

零依赖，纯 Node.js，几分钟就能搭建微信机器人。

## 安装

```bash
npm install weixin-bot-sdk
```

## 快速开始

```js
import { WeixinBot } from 'weixin-bot-sdk';

const bot = new WeixinBot({
  credentialsPath: '.wx-credentials.json',
});

bot.on('message', async (msg) => {
  console.log(`收到: ${msg.text}`);
  await bot.reply(msg, `你说的是: ${msg.text}`);
});

if (!bot.isLoggedIn) {
  await bot.login({
    onQrCode: (url) => console.log('📱 用微信扫码:', url),
  });
}

bot.start();
console.log('🤖 机器人已启动');
```

## 功能列表

### 发送消息

```js
// 回复消息
await bot.reply(msg, '收到！');

// 发送文本
await bot.sendText(userId, '你好');

// 发送图片
const img = fs.readFileSync('photo.jpg');
await bot.sendImage(userId, img);

// 发送文件
const pdf = fs.readFileSync('文档.pdf');
await bot.sendFile(userId, pdf, '文档.pdf');
```

### 接收媒体

```js
bot.on('message', async (msg) => {
  if (msg.type === 'image') {
    const buf = await bot.downloadImage(msg.image);
    fs.writeFileSync('收到的图片.jpg', buf);
  }
  if (msg.type === 'voice') {
    // 语音自动转文字
    console.log('语音内容:', msg.text);
  }
});
```

### 输入状态

```js
await bot.sendTyping(userId);    // 显示"正在输入..."
await bot.cancelTyping(userId);  // 取消
```

## 事件

| 事件 | 说明 |
|------|------|
| `message` | 收到用户消息 |
| `login` | 登录成功 |
| `error` | 发生错误 |
| `session:expired` | Token 过期 |

## 注意事项

- 这是微信官方 Bot API，不是 hook，没有封号风险
- Bot 只能收到用户主动发给它的消息
- Token 可能过期，需要重新扫码
- 需要 Node.js 18+

## 更多文档

- [Getting Started](Getting-Started)（英文）
- [API Reference](API-Reference)（英文）
- [Architecture](Architecture)（英文）
