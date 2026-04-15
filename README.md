# Ledger Gamification Hub

A gamification side-panel for Ledger Live featuring XP rewards, daily loot boxes, achievements, streak tracking, and a referral program.

![React](https://img.shields.io/badge/React-18-blue) ![Vite](https://img.shields.io/badge/Vite-6-purple)

## Features

- **Streak Notification** — A 5-second toast slides in on app load. Tap it to open the Rewards Hub.
- **Daily Loot Boxes** — Roll for XP with weighted rarities (Common 50 XP · Rare 250 XP · Epic 500 XP · Legendary 1,000 XP). One box every 24 hours with a live countdown timer.
- **XP & Tier System** — Earn XP to climb 8 tiers from Newcomer to Legend.
- **Achievements** — Track progress across 10 achievements tied to wallet activity.
- **Streak Milestones** — Bonus XP rewards at 7, 14, 30, 60, 90, 120, 180, and 365 day streaks.
- **Referral Program** — Share your Ledger referral link and track referral count.

## Quick Start

```bash
# Install dependencies
npm install

# Start dev server
npm run dev
```

The app opens at [http://localhost:5173](http://localhost:5173).

## Build for Production

```bash
npm run build
```

Output goes to `dist/`. Preview it locally with:

```bash
npm run preview
```

## Project Structure

```
ledger-gamification-hub/
├── index.html            # HTML entry point
├── package.json          # Dependencies & scripts
├── vite.config.js        # Vite configuration
├── README.md
└── src/
    ├── main.jsx          # React root mount
    └── App.jsx           # Full application (single-file component)
```

## Demo Notes

- **Loot box resets on every page reload** for demo purposes. In production, remove the `localStorage.removeItem` call in the App component's mount effect.
- **Tap the Ledger logo** (top-left of the wallet screen) to re-trigger the streak notification.
- **Tap the clock icon** (top-right) to open the Rewards Hub directly.

## Tech Stack

- React 18 (hooks only, no class components)
- Vite 6 (build tooling)
- Zero external UI libraries — all styling is inline JS objects
- Google Fonts: DM Sans + Space Mono
