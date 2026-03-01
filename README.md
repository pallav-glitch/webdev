# EPOCH — Life Tracker

> *Score your weeks. Own your seasons.*

A beautiful, offline-capable web app to track your life in seasons. Inspired by the concept of scoring your weeks honestly, at the end of each one.

## Features

- 🌱 **Seasons instead of semesters** — Spring, Summer, Autumn, Winter across 4 years
- 📊 **Weekly scoring** — Rate each week 1–5 (Poor → Great) with a tap
- 📴 **Fully offline** — Works without internet after first load (PWA)
- 📲 **Installable** — Add to home screen on Android/iOS
- 💾 **Local storage** — Your data stays on your device, private
- 🌙 **Dark theme** — Easy on the eyes, beautiful typography
- 💬 **Rotating quotes** — A new motivational quote each week

## Deploy to Vercel

1. Upload these 3 files to a GitHub repo:
   - `index.html`
   - `sw.js`
   - `manifest.json`

2. Go to [vercel.com](https://vercel.com), import the repo, deploy. Done.

## Deploy to GitHub Pages

1. Create a repo, push all 3 files
2. Go to Settings → Pages → Source: main branch
3. Your app will be live at `https://yourusername.github.io/reponame`

## How to Use

1. Open the app and enter the **first day of your journey**
2. The app builds your full 4-year calendar (16 seasons, 832 weeks)
3. **Tap any past week** to score it from 1–5
4. Watch your seasons fill with color as you build your record
5. Be honest. No one else is watching.

## Files

| File | Purpose |
|------|---------|
| `index.html` | The entire app (single file) |
| `sw.js` | Service worker for offline caching |
| `manifest.json` | PWA manifest for installability |

---
*"The unexamined life is not worth living." — Socrates*
