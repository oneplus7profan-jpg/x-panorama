# X Panorama (`X 4枚パノラマ`)

A local-first Progressive Web App (PWA) for splitting, stitching, inspecting, and exporting 4-panel panorama images for X (Twitter).  
All image processing runs entirely in the browser via Web Workers — **no images are ever uploaded to a server**.

- **Live App:** https://xpanorama.pages.dev/
- **Current Build:** `0.5.0-rc.8`

<!-- Optional: add a screenshot later -->
<!-- [./docs/screenshot.png] -->

## Key Features

- **Two Workflows**
  - **1-to-4 Split:** Crop, pan, zoom (100%–800%), and nudge (1% / 5% with keyboard arrows or touch gestures) a single high-resolution image into 4 seamless panels.
  - **4-Image Stitch & Reorder:** Combine 4 separate images with automatic boundary-based order suggestion and live stitched preview.
- **Output Presets & Composition Guides**
  - Built-in presets: `3:2` (`6480 × 4320`), `16:9` VRChat 8K (`7680 × 4320`), native max size without upscaling, and custom dimensions (`400–16000 px`).
  - Toggleable guides: 4-panel seams, panel centers, seam safe zones, rule of thirds, and subject focus guide.
- **Verification & Diagnostics**
  - 3 preview modes: approximate X 4-image carousel, full horizontal strip, and zoomed seam-boundary inspection (with white-gap toggle).
  - Built-in automated diagnostics (`diagnostics.js`) before export.
- **Flexible Local Export**
  - Export as JPEG (quality `70–100`) or PNG with progress tracking and cancellation.
  - Supports multi-file download (with Android Chrome guidance) and ZIP packaging (`zip.js`).
- **Offline-Ready & Privacy-Hardened PWA**
  - Installable on iOS and Android home screens with versioned Service Worker caching (`sw.js`) and safe update prompts.
  - Served on Cloudflare Pages with strict CSP (`default-src 'self'`), `Referrer-Policy: no-referrer`, and `Permissions-Policy` headers (`_headers`).

## Architecture

Built with zero runtime frameworks or bundler dependencies:

- `index.html` / `styles.css` — 4-step responsive UI with accessible keyboard & touch controls
- `app.js` / `core.js` — UI orchestration, cropping geometry, and panel layout logic
- `image-worker.js` — Off-main-thread image processing and rendering
- `diagnostics.js` — Automated pre-export quality & seam checks
- `zip.js` — Client-side ZIP archive generation
- `sw.js` / `manifest.webmanifest` — Offline app shell and versioned cache management
- `_headers` — Strict security and privacy headers for Cloudflare Pages

## Quality & Release Verification

The repository includes automated regression/quality tests (`tests/`) and a release verification script (`scripts/verify-release.mjs`) that checks version consistency across `release-version.json`, `app.js`, `sw.js`, `index.html`, and `image-worker.js`, validates the Service Worker `APP_SHELL` allowlist, and syntax-checks all JavaScript files.

```bash
node scripts/verify-release.mjs
```

## 日本語概要

レタッチ済み画像を X（Twitter）向けの 4 枚パノラマ投稿用に分割・結合・プレビュー・自動検査・保存できる、完全ローカル動作の PWA です。画像は外部サーバーへ送信されず、Web Worker を用いてブラウザ内だけで処理が完結します。1枚画像の4分割（3:2 / VRChat 8K 16:9 / カスタム対応）と4枚画像の並び替え・結合プレビューの両方に対応しています。
