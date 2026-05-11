# Neural Reset · 21-Day Protocol Tracker

A personal web app for working through a 21-day somatic nervous system protocol. Built as a single HTML file — no build step, no dependencies to install, just commit and deploy.

## What it does

- Tracks all 21 days across three phases (Mapping → Active Rewiring → Integration)
- Built-in timers for each session (5 min morning / 10 min core / 5 min evening)
- Per-day notes, completion tracking, and progress visualization
- Quick-reference panel for emergency protocols and pattern interrupts
- Export / import your data as JSON for backup
- Works offline once loaded; mobile-first design; installable as a PWA

## Persistence

All data lives in your browser's `localStorage` under the key `neural-reset-state-v1`. It survives across sessions and tabs but is **per-browser** — clearing site data wipes it, and it doesn't sync between devices automatically. Use the **Export** button in the Practice tab periodically to back up.

## Deploy to GitHub Pages

1. Create a new public repo (e.g. `neural-reset`).
2. Drop `index.html` and `.nojekyll` into the root and commit.
3. Repo → **Settings** → **Pages** → set **Source** to **Deploy from a branch**, branch `main`, folder `/ (root)`.
4. Wait ~30 seconds. Your URL will be `https://<your-username>.github.io/neural-reset/`.
5. Open it on your phone, then in Safari/Chrome use **Add to Home Screen** to get an app-like icon.

That's it. No build, no Actions, no fuss.

## Local use

Just open `index.html` in any modern browser. The Babel-in-the-browser approach means no toolchain — at the cost of a brief compile step on page load. If that ever becomes a problem, the JSX can be precompiled with esbuild or Vite.

## A note on care

Somatic work can stir up real emotional material. If something feels too big, slow down — titration is itself a tool. For significant trauma, this kind of practice tends to work best alongside a qualified therapist (somatic experiencing, EMDR, or IFS practitioners are particularly relevant). Skip or modify anything that doesn't feel right for your body today.

## Source

Protocol content adapted from Kyle Cox's *Neural Reset Protocol: 21-Day Trauma Rewiring Blueprint* for personal use.
