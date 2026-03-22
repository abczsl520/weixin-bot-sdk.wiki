# Media Guide

## Sending Images

```js
import fs from 'node:fs';

bot.on('message', async (msg) => {
  // Send a local image
  const img = fs.readFileSync('photo.jpg');
  await bot.sendImage(msg.from, img, msg.contextToken);

  // With caption
  await bot.sendImage(msg.from, img, msg.contextToken, 'Look at this!');
});
```

## Sending Videos

```js
const video = fs.readFileSync('clip.mp4');
await bot.sendVideo(userId, video, contextToken, 'Check this video');
```

## Sending Files

```js
const pdf = fs.readFileSync('report.pdf');
await bot.sendFile(userId, pdf, 'report.pdf', contextToken);
```

## Receiving & Downloading Media

```js
bot.on('message', async (msg) => {
  switch (msg.type) {
    case 'image': {
      const buf = await bot.downloadImage(msg.image);
      fs.writeFileSync('received.jpg', buf);
      await bot.reply(msg, 'Image saved!');
      break;
    }
    case 'voice': {
      const buf = await bot.downloadVoice(msg.voice);
      fs.writeFileSync('voice.silk', buf);
      // Voice-to-text is automatic:
      console.log('Transcription:', msg.text);
      break;
    }
    case 'file': {
      const buf = await bot.downloadFile(msg.file);
      fs.writeFileSync(msg.file.file_name || 'file.bin', buf);
      break;
    }
    case 'video': {
      const buf = await bot.downloadVideo(msg.video);
      fs.writeFileSync('video.mp4', buf);
      break;
    }
  }
});
```

## How Media Encryption Works

All media on WeChat CDN is encrypted with AES-128-ECB:

1. **Upload**: SDK generates a random 16-byte key → encrypts file → uploads to CDN
2. **Download**: SDK reads the key from the message → downloads from CDN → decrypts

You don't need to handle encryption manually — the SDK does it all.

## Voice Format

WeChat voice messages use **SILK** codec. The downloaded buffer is in SILK format. To convert to WAV/MP3, you can use tools like `silk-sdk` or `ffmpeg` with silk support.

The `msg.text` field contains WeChat's built-in voice-to-text transcription (when available).

## Size Limits

- Images: Standard WeChat limits apply
- Videos: Standard WeChat limits apply
- Files: Up to 100MB per file
