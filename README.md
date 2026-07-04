<p align="center">
  <img src="banner-github.png" alt="MANSEM FIGHT CLUB" width="100%">
</p>

<h1 align="center">MANSEM FIGHT CLUB — $MANSEM</h1>

<p align="center">
  <b>Avenge the Draw.</b> A Punch-Out–style boxing game + meme-GIF lab for the Solana community.<br>
  No judges. No scorecards. Only KOs.
</p>

<p align="center">
  🥊 Play free in the browser · 🎭 Make a meme GIF · 🕹️ No download · 🟢 Every punch prints a candle · 💊 Points → $MANSEM
</p>

---

## What is this?

**MANSEM FIGHT CLUB** is a browser boxing game wrapped around a Solana memecoin
(**$MANSEM**). You fight as **The Black Bull** — the human-faced minotaur from the
"Ansem black bull" meme — and climb a ladder of bear opponents to finally *settle the
draw*. Every punch prints a candlestick on the arena jumbotron; a knockout gives you a
shareable **NO MORE DRAWS** card. Points you earn in the ring convert to **$MANSEM** at
launch.

> **Launch:** Monday July 6, 2026 · 2:00 PM UTC · fair launch on Pump.fun.

## Features

- **Free movement** — walk the ring SmackDown-style with WASD/arrows; the bears roam, chase, and circle you too.
- **Dodge by moving** — when the bear telegraphs, actually step away; a big step at the last moment is a **PERFECT** dodge that opens a punish window.
- **Combos** — chain `JAB → KICK → KNEE`; land named finishers (**CASHOUT**, **BULL RUSH**, **ONE-TWO KICK**). Strikes are frame-tuned to land the instant you press.
- **Dual RAGE meters** — under each fighter's HP bar. Fill yours for a 5-hit bull-rush flurry; if the bear fills **his** first, RUN from his barrage (or fire your RAGE to cancel it).
- **Knockdown & get-up** — get dropped, mash to beat the 10-count. KO'd fighters stay on the canvas.
- **Real pain SFX** — sampled "argh!" grunts on every hit, long scream on a knockout (plus fully synthesized punches/bell/crowd).
- **Live candlestick chart** — green candle per hit landed, red per hit taken; KO sends it vertical.
- **Share cards** — auto-generated "NO MORE DRAWS" KO card; share to X for a bonus fight.
- **Choose your fighter** — play as **The Black Bull** (fight the bears) OR flip sides and play as **Barney the Bear** (fight a ladder of bulls). Mirror match at level 4.
- **Name your fighter + leaderboard** — pick a name, climb the global points/wins board (🥇🥈🥉, your row highlighted).
- **The Ladder — 7 levels** — Cub → Honey → Grizzly → Barney → Polar → Kodiak → **The Draw** (a giant, championship boss). Each level: more HP, harder hits, faster tells, quicker rage.
- **Play → Earn** — KO speed + health left = points; points → **$MANSEM** claims open 24h after launch (Phantom required).
- **Phantom or guest login**, daily tickets, leaderboard. Out-of-ticket guests are prompted to connect Phantom to keep fighting.
- **Storytelling landing page** — neon-green fight-night theme, live 3D hero (the Bull walking the ring), scroll sections with live dancing GLB characters.
- **🎭 MEME LAB** (`meme.html`) — a live 3D meme-GIF generator. Pick a bull (or bear) animation card, drag big draggable captions onto it (adjustable size + white/neon text color), choose a white/black/neon background, hit **🎲 SURPRISE ME** for a random preset caption, then download the GIF or share straight to 𝕏 — 100% client-side, no server, no app.

## Play locally

No hosting needed — the game runs in an offline demo mode (progress saved in your browser):

```bash
# double-click:
PLAY-LOCAL.command
# → opens http://localhost:8899
```

> 3D models require a web server; opening `index.html` directly via `file://` won't work.

## Tech stack

| Layer | Tech |
|-------|------|
| Rendering | **Three.js r147** (locally vendored), Draco-compressed GLB models |
| Frontend | Vanilla JS ES modules, HTML/CSS (Anton + Barlow Condensed) |
| Backend | PHP + MySQL (shared hosting) with automatic **localStorage demo** fallback |
| Wallet | Phantom (connect-only) + guest |
| Audio | Web Audio API (synthesized punches/bell/crowd + one sampled pain-grunt file played as slices) |
| Meme GIF export | **gif.js** (locally vendored, web-worker encoding) — captures live 3D frames + baked captions client-side |

## Deploy (Hostinger)

1. Upload everything in **`site/`** to `public_html/` (keep the folder structure:
   `js/`, `js/draco/`, `js/vendor/`, `css/`, `assets/`, `api/`, `config.js`).
2. Create a MySQL DB in hPanel and import **`site/api/schema.sql`** (phpMyAdmin → Import).
3. Edit **`site/api/config.php`** → set `DB_HOST / DB_NAME / DB_USER / DB_PASS`.
4. At launch: edit **`site/config.js`** (`CA`, `PUMP_URL`, socials) and set
   `CLAIMS_OPEN = true` in `api/config.php`.

Full notes: [`DEPLOY.md`](DEPLOY.md).

## Configuration

Everything brand-related lives in one file — **`site/config.js`**:

```js
window.CFG = {
  NAME: 'MANSEM FIGHT CLUB',
  TICKER: 'MANSEM',                    // shown as $MANSEM
  CA: 'SOON',                          // paste contract address at launch
  PUMP_URL: 'https://pump.fun',        // your coin page
  LAUNCH_UTC: '2026-07-06T14:00:00Z',  // countdown target
  SOCIALS: { x: '...', telegram: '...', github: '...' },
  // ...
};
```

## Project structure

```
4.blackbullansem/
├── site/                 ← the deployable website
│   ├── index.html        ← landing page
│   ├── fight.html        ← the game
│   ├── meme.html         ← the MEME LAB (GIF generator)
│   ├── config.js         ← EDIT THIS (ticker/CA/socials/launch)
│   ├── css/style.css
│   ├── js/               ← game engine (game.js, hero3d.js, ring.js, crowd.js, chars.js, meme.js, …)
│   │   ├── vendor/       ← Three.js r147 + loaders + gif.js
│   │   └── draco/        ← Draco decoder
│   ├── assets/           ← models, logo, banners, character art
│   │   └── sfx/          ← pain-punch.mp3 (8 sampled hit grunts, played as slices)
│   └── api/              ← PHP backend (api.php, config.php, schema.sql)
├── PLAY-LOCAL.command    ← local preview launcher
├── DEPLOY.md             ← deploy guide
├── PRD.md                ← product requirements
├── banner-x.png          ← X / Twitter banner
├── banner-github.png     ← GitHub banner
└── logo.png              ← project logo
```

## Controls

| Key | Action |
|-----|--------|
| `W A S D` / arrows | Walk freely around the ring (hold) — moving during the bear's tell = dodge |
| `J` (or `Space`) | Jab · also mash to get up when downed |
| `K` | Kick |
| `L` | Knee |
| `R` / `Enter` | RAGE COMBO — 5-hit flurry (when your meter is full; also cancels the bear's rage) |

## Links

- 𝕏 Twitter · Telegram · GitHub — *(set in `config.js`)*

---

<sub>Parody fan game — not affiliated with Ansem (@blknoiz06) or BitBoy. Not financial advice. DYOR.</sub>
