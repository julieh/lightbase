# Selenite Light Base

A web app that turns the top half of your phone screen into a colored light, designed to act as an illuminated base for a selenite crystal tower (or any small translucent ornament). The bottom half holds controls that auto-hide after 5 seconds.

## Features

- 8 preset colors plus a custom color picker
- **Cycle** mode — smooth fade through the palette
- **Breathe** mode — gentle brightness pulse
- Cycle and Breathe combine
- Brightness dimmer overlay for finer control than the OS slider
- Screen Wake Lock keeps the display on
- Installable as a PWA — true fullscreen, works offline
- Remembers last settings via `localStorage`

## Install on your phone

1. Visit the deployed URL in mobile Safari (iOS) or Chrome (Android).
2. **iOS**: Share → *Add to Home Screen*. **Android**: tap the install prompt or browser menu → *Install app*.
3. Launch from the home screen — it opens fullscreen with no browser chrome.

## Usage

1. Lay the phone flat, screen up.
2. Tap once to grant screen-wake permission (you'll see a green dot).
3. Pick a color and effects in the bottom half.
4. Place the selenite tower (or similar) on the top half.
5. Wait 5 seconds — controls fade. Tap the bottom half to bring them back.

## Local development

Wake Lock requires HTTPS. For local testing, any localhost server works (browsers exempt localhost from the HTTPS requirement):

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Deployment

Hosted via GitHub Pages from the root of `main`. To deploy:

1. Push to `main`.
2. Repo Settings → Pages → Source: `Deploy from a branch`, Branch: `main`, Folder: `/ (root)`.
3. Bump `VERSION` in `sw.js` when shipping changes so installed PWAs refresh their cache.

## Files

- `index.html` — entire app (markup, styles, script)
- `manifest.json` — PWA manifest
- `sw.js` — service worker (offline cache)
- `icon-192.png`, `icon-512.png` — PWA icons
