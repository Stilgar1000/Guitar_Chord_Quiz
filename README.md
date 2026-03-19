# Guitar Chord Quiz — PWA Setup Guide

Install this quiz as an app on your Android phone in a few steps.

---

## What's in this folder

| File | Purpose |
|------|---------|
| `index.html` | The quiz app |
| `manifest.json` | Tells Android how to install it |
| `sw.js` | Service worker — enables offline play |
| `icons/` | App icons (see step below) |

---

## Step 1 — Add app icons (required)

Android needs icon images to install the app. Create two square PNG images:

- `icons/icon-192.png` — 192×192 pixels
- `icons/icon-512.png` — 512×512 pixels

**Easy option:** Use any guitar or music emoji screenshot, or generate a simple icon at https://favicon.io/favicon-generator/ (enter "CQ" as text, download, resize to 192 and 512).

---

## Step 2 — Host the files for free

### Option A: GitHub Pages (recommended, free)

1. Create a free account at https://github.com
2. Click **New repository**, name it `chord-quiz`, set it to **Public**
3. Upload all files (index.html, manifest.json, sw.js, and the icons folder)
4. Go to **Settings → Pages**, set source to **main branch / root**
5. Your app will be live at: `https://YOUR-USERNAME.github.io/chord-quiz`

### Option B: Netlify Drop (fastest, no account needed)

1. Go to https://app.netlify.com/drop
2. Drag and drop the entire `guitar-chord-quiz` folder onto the page
3. Netlify gives you a URL instantly (e.g. `https://random-name.netlify.app`)

---

## Step 3 — Install on Android

1. Open **Chrome** on your Android phone
2. Navigate to your hosted URL
3. Tap the **three-dot menu** (top right)
4. Tap **"Add to Home screen"**
5. Tap **"Add"** — the app icon will appear on your home screen

The app works offline after the first load.

---

## Troubleshooting

- **"Add to Home screen" doesn't appear** — Make sure you're using Chrome (not Samsung Browser or Firefox), and that the site is served over HTTPS.
- **App doesn't load offline** — Visit the page once on WiFi first so the service worker can cache it.
- **Icons show as blank** — Make sure the `icons/` folder was uploaded with the PNG files inside.
