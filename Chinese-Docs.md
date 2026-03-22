# 🇨🇳 中文文档

## weixin-bot-sdk（开发者 SDK）

### 安装

```bash
npm install weixin-bot-sdk
```

### 快速开始

```js
import { WeixinBot } from 'weixin-bot-sdk';

const bot = new WeixinBot({
  credentialsPath: '.wx-credentials.json',
});

bot.on('message', async (msg) => {
  if (msg.type === 'text') {
    await bot.reply(msg, `你说了: ${msg.text}`);
  }
});

await bot.login({
  onQrCode: (url) => console.log('📱 用微信扫码:', url),
});

bot.start();
```

### 发送媒体

```js
// 发送图片
await bot.sendImage(userId, fs.readFileSync('photo.jpg'));

// 发送视频
await bot.sendVideo(userId, fs.readFileSync('clip.mp4'));

// 发送文件
await bot.sendFile(userId, fs.readFileSync('doc.pdf'), 'report.pdf');

// 接收并下载图片
bot.on('message', async (msg) => {
  if (msg.type === 'image') {
    const buf = await bot.downloadImage(msg.image);
    fs.writeFileSync('received.jpg', buf);
  }
});
```

### 特点

- ✅ 使用微信官方 iLink Bot API，零封号风险
- ✅ 零依赖，纯 Node.js
- ✅ 完整 TypeScript 类型声明
- ✅ 支持图片、视频、文件、语音
- ✅ 事件驱动 API（类似 Telegram Bot API）
- ✅ 自动保存登录凭证

---

## weixin-bot（一键 AI 机器人）

### 一键启动

```bash
npx weixin-bot
```

扫码 → 选 AI → 搞定。

### 支持 8 种 AI

| 提供商 | 命令 | 说明 |
|--------|------|------|
| OpenAI | `--provider openai --api-key sk-xxx` | GPT-4o 系列 |
| Claude | `--provider claude --api-key sk-ant-xxx` | Anthropic Claude |
| Gemini | `--provider gemini --api-key xxx` | Google Gemini，有免费额度 |
| Ollama | `--provider ollama --model llama3` | 本地运行，完全免费 |
| Codex 🆕 | `--provider codex` | OpenAI 编程 Agent，能写代码 |
| Claude Code 🆕 | `--provider claude-code` | Anthropic 编程 Agent |
| 自定义 | `--provider custom --base-url URL` | 任何 OpenAI 兼容 API |
| 回声 | `--echo` | 测试用 |

### v1.1.0 新功能

- 📱 **终端二维码** — 直接在终端显示可扫描的二维码，不需要打开浏览器
- 🔄 **自动重连** — Session 过期自动重新登录（最多5次，指数退避）
- 🔐 **密钥加密** — API 密钥用 AES-256-CBC 加密存储，绑定机器指纹
- 📁 **文件权限** — 配置目录 700，文件 600
- 🪵 **日志脱敏** — API 密钥在日志中自动遮蔽
- 🚦 **限流保护** — 每用户 3 秒冷却 + 每分钟 10 条上限
- 🐳 **Docker 支持** — Alpine 镜像，非 root 运行

### Docker 部署

```bash
docker build -t weixin-bot .
docker run -it -v weixin-bot-data:/home/botuser/.weixin-bot weixin-bot --provider openai --api-key sk-xxx
```

### 用户命令

在微信里发给 bot：

| 命令 | 说明 |
|------|------|
| `/clear` | 清除对话历史 |
| `/help` | 显示帮助 |
| `/ping` | 检查 bot 是否在线 |
| `/status` | 显示运行时间和消息统计 |

---

## 重要说明

- 使用微信官方 iLink Bot API，**不是 hook**，零封号风险
- Bot 只能收到用户**主动发给它**的消息
- 不能监听所有聊天或冒充个人账号
- 所有数据在你本地处理，不经过第三方服务器
- 需要 Node.js 18+

## 相关链接

- [weixin-bot-sdk GitHub](https://github.com/abczsl520/weixin-bot-sdk)
- [weixin-bot GitHub](https://github.com/abczsl520/weixin-bot)
- [API 参考](API-Reference)
- [架构说明](Architecture)
- [媒体指南](Media-Guide)
