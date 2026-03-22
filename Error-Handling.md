# Error Handling

## Common Errors

### Session Expired (errcode -14)

The bot token has expired. Need to re-login.

```js
bot.on('session:expired', () => {
  console.log('Token expired!');
  // Option 1: Auto re-login
  bot.login({ onQrCode: ... }).then(() => bot.start());
  // Option 2: Exit and restart
  process.exit(1);
});
```

### No context_token

Every reply must include a `context_token` from the received message. If you try to send without one:

```
Error: No context_token for user xxx. User must send a message first.
```

**Fix:** Always use `bot.reply(msg, text)` or pass `msg.contextToken` explicitly.

### QR Code Expired

QR codes expire after ~60 seconds. The SDK auto-refreshes up to 3 times.

```js
await bot.login({
  maxQrRefresh: 5, // Increase if needed
  timeoutMs: 600000, // 10 minutes
});
```

### CDN Upload/Download Failures

Media operations can fail due to network issues. The SDK retries uploads 3 times with backoff.

```js
try {
  const buf = await bot.downloadImage(msg.image);
} catch (err) {
  console.error('Download failed:', err.message);
  await bot.reply(msg, 'Failed to download image, please resend');
}
```

## Error Event

All errors in the polling loop are emitted as events:

```js
bot.on('error', (err) => {
  console.error('Bot error:', err.message);
  // The bot continues running — errors don't stop the loop
});
```

## Graceful Shutdown

```js
process.on('SIGINT', () => {
  bot.stop();
  process.exit(0);
});
```
