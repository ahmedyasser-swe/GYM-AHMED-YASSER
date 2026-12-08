# GYM-AHMED-YASSER

A single-page gym training program tracker. It lays out my two-day program (back and shoulders, then chest and arms): each exercise with its sets, a short note on form, and a weight field. Your weights save automatically in the browser, so there is no account and no server.

> **Note:** This was my personal gym helper, the first version I built for my own training. The current app is [Gym-Tracker-Pro](https://github.com/ahmedyasser-swe/Gym-Tracker-Pro), live at https://gym-tracker-pro-eight.vercel.app.

**Live app:** https://gym-ahmed-yasser.vercel.app

## Features

- Two training days, each exercise with its sets, a short explanation and a weight field
- Weights save automatically to LocalStorage as you type
- One button to clear all saved weights
- Installable on your phone as a PWA, with an in-app install guide for iOS and Android
- Arabic interface

## Tech

Plain HTML, CSS and JavaScript in a single `index.html`, plus `manifest.json` and a service worker (`sw.js`) for offline use. No build step.

## Run locally

Open `index.html` in a browser, or serve the folder with any static server:

```bash
python3 -m http.server
```

## Deploy

Static site, so Vercel, Netlify or GitHub Pages work with no configuration.

---

Built by Ahmed Yasser.
