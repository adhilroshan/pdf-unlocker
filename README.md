# PDF Toolkit (pdf-unlocker)

A fully client-side Progressive Web App (PWA) toolkit for working with PDFs directly in the browser — no server, no uploads. Originally built as **PDF Unlocker**, it was expanded into a multi-tool PDF suite covering unlocking, protecting, merging/splitting, compressing, and image conversion.

## Current Status

**Complete / Active** (last updated June 2026, `v1.0.0`). All five tool pages are implemented with shared UI helpers, dark theme styling, service worker offline caching, and PWA manifest support.

## Tools Included

- **Unlock PDF** (`unlock.html`, `unlock.js`) — Remove open (user) password protection and strip owner/permission restrictions (copy, print, edit).
- **Protect PDF** (`protect.html`, `protect.js`) — Add password protection to PDFs.
- **Merge & Split** (`merge-split.html`, `merge-split.js`) — Combine multiple PDFs or split pages out of a document.
- **Compress PDF** (`compress.html`, `compress.js`) — Reduce PDF file size client-side.
- **PDF ↔ Images** (`convert.html`, `convert.js`) — Convert between PDF pages and image files.

## Features

- 100% local, browser-based processing — nothing leaves the device.
- Offline-capable PWA via Service Worker (`sw.js`) and `manifest.json`.
- Installable on mobile/desktop browsers ("Add to Home Screen").
- Zero-framework vanilla HTML/CSS/JS with a mobile-first dark UI.

## Tech Stack

- Vanilla HTML, CSS, and JavaScript
- Service Worker (`sw.js`) + Web App Manifest (`manifest.json`)
- `@napi-rs/canvas` (devDependency for icon generation via `generate-icons.js`)
- `serve` (local static development server)

## Project Structure

```text
index.html         # Hub page linking to all five tools
unlock.html / .js  # Unlock PDF tool
protect.html / .js # Protect PDF tool
merge-split.html / .js
compress.html / .js
convert.html / .js
shared.js          # Shared client helpers
style.css          # Global dark-theme styles
sw.js              # Service worker for offline caching
manifest.json      # PWA manifest
icon.svg           # Vector app icon
generate-icons.js  # Optional PNG icon generator
```

## Getting Started

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Generate PNG Icons (Optional)

```bash
npm run icons
```

Produces `icons/icon-192.png` and `icons/icon-512.png` for maskable PWA icons. The app works without them using `icon.svg` directly.

## Deploying

Host the static files on any static provider (Netlify, Vercel, GitHub Pages, Cloudflare Pages). Ensure `manifest.json` is served with `Content-Type: application/manifest+json`.

## Notes

- AES-256 encrypted PDFs are not supported by `pdf-lib` (use the `qpdf` CLI for those).
- All file processing happens locally in the browser.
