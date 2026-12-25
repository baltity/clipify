# Yellity

Windows gameplay recording and clipping app.

## Current foundation

- Desktop shell: Tauri 2 + React + TypeScript + Rust
- Windows installer targets: NSIS and MSI
- Replay capture and clip library foundations
- Discord sign-in integration and Rich Presence hook
- GitHub Releases updater integration

## Planned product direction

- Instant replay with configurable capture duration
- Game-window capture, with Minecraft as a primary test case
- Separate game and microphone audio tracks
- Clip library with playback, trimming, and export controls
- Multi-track editor with overlays, music, and optional face camera
- Profile, published clips, and privacy controls

## Development

Requirements: Node.js, Rust toolchain, Windows 10/11, and WebView2.

```bash
npm install
npm run tauri:dev
npm run tauri:build
```

FFmpeg is used by the current capture implementation and must be available on PATH.

## Repository

https://github.com/baltity/clipify
