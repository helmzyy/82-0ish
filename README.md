# 82-0 Draft - iOS

Two ways to play on iOS:

## 1. Instant (no Mac needed) - Progressive Web App
1. Open the `web` folder on any server, or just open `web/index.html` in Safari on iPhone/iPad
2. Tap the Share button → "Add to Home Screen"
3. It installs like a native app and works offline

## 2. Native Xcode Project (requires Mac + Xcode)
The `XcodeProject` folder contains a complete WKWebView app.

To build:
1. Open the folder in Xcode (or use XcodeGen with project.yml)
2. Set your Team for signing
3. Build and run on simulator or device

All game assets are bundled locally.

## Notes
- Data is fully offline
- Works on iOS 14+
- Portrait preferred
