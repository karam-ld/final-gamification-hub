# Agents

Brief context for coding agents working in this repository.

## What this is

Ledger Gamification Hub: a gamification side-panel concept (XP, loot boxes, achievements, streaks, referral) framed inside a Ledger Live–style wallet shell. Implementation is a **single-page** Vite + React app.

## Entrypoints

| File | Role |
|------|------|
| `index.html` | HTML shell, `#root`, theme color |
| `src/main.jsx` | React 18 `createRoot`, `StrictMode` |
| `src/App.jsx` | Entire UI: tokens, data, styles, hub panel, wallet mock, toasts |

## Commands

- `npm install` — install dependencies
- `npm run dev` — Vite dev server (default port 5173 per `vite.config.js`)
- `npm run build` — production build to `dist/`
- `npm run preview` — preview production build

## Demo / state notes

- On mount, `App.jsx` removes `localStorage` key `ledger_loot_last_opened` so the loot box is always available after reload (demo only).
- User-facing README: `README.md` (humans). Persistent AI hints: `.cursor/rules/*.mdc`.

## Constraints

- **Do not** change runtime behavior or user-visible strings unless the task requires it.
- **Do not** split `App.jsx` or reorganize the repo structure without an explicit request; Cursor rules in `.cursor/rules` mirror this.
- Match existing patterns: inline styles, `T` / `s`, functional components, section comments.
