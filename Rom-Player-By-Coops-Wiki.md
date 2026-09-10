# 🎮 ROM Player by Coops

A browser-based retro gaming PWA. Drop in a ROM, hit play — no installs, no extensions required.

🔗 **Play now:** [romplayerbycoops.pages.dev](https://romplayerbycoops.pages.dev)

It's a PWA — open the link above, then use your browser's **"Install" / "Add to Home Screen"** prompt to get it as an app icon on desktop or mobile.

---

## 📖 Contents

- [Supported Systems](#-supported-systems)
- [Features](#-features)
- [Free vs Premium](#-free-vs-premium)
- [Tech Stack](#-tech-stack)
- [How It Works](#-how-it-works)
- [BIOS Requirements](#-bios-requirements)
- [Deployment](#-deployment)
- [Notes on Privacy & Storage](#-notes-on-privacy--storage)
- [Credits](#-credits)
- [Legal](#-legal)

---

## 🕹️ Supported Systems

| System | Notes |
|---|---|
| Nintendo NES | |
| Nintendo SNES | |
| Nintendo 64 | |
| Game Boy | |
| Game Boy Color | Color correction supported |
| Game Boy Advance | Color correction supported |
| Nintendo DS | BIOS optional |
| Virtual Boy | |
| PlayStation 1 | BIOS required |
| PlayStation Portable | BIOS optional |
| Sega Master System | |
| Sega Genesis / Mega Drive | |
| Sega CD | BIOS required |
| Sega Saturn | BIOS required |
| Sega 32X | |
| Sega Game Gear | |
| Neo Geo | |
| Neo Geo Pocket | |
| PC Engine / TurboGrafx-16 | |
| WonderSwan / WonderSwan Color | |
| Atari 2600 | |
| Atari Lynx | |
| ColecoVision | |
| Intellivision | |
| Vectrex | |
| MSX | |

---

## ✨ Features

### Core
- **Save states** — save and load anytime
- **Rewind** — per-core tuned buffers (PS1: 512MB, N64/GBA/SNES: 256MB, NES/GB/GBC/Genesis: 128MB). Disabled outright for PSP — it's already the heaviest core here, and a periodic full-state snapshot for rewind costs more than it's worth on it
- **CRT Screen Texture** — subtle scanlines, curved-edge vignette, and a theme-tinted phosphor glow layered into the background on every theme. Pure CSS, never sits on top of anything, toggleable off in Settings → App
- **Cover art** — auto-fetched via IGDB, with manual override support
- **Rename** — clean up a messy ROM filename from the game's detail menu; renaming automatically re-triggers a fresh cover art lookup under the new name
- **Fullscreen** — native + pseudo-fullscreen with iPhone notch support
- **Gamepad support** — plug in a controller and go
- **Keyboard shortcuts** — press `?` in-app for the cheat sheet
- **Offline play** — full PWA with service worker caching
- **Flexible sizing** — Mobile / Medium / Large / Fill / Custom game-window presets, with Mobile automatically filling the screen when your phone is rotated to landscape

### Library
- ROM library with metadata stored in IndexedDB
- ROM binaries stored in OPFS (unlimited, browser-managed storage) for fast local access
- Playtime tracking and game history
- If a game's metadata syncs to a new device without its ROM file, you'll be prompted to re-select it once — after that, it's remembered on that device

### BIOS Management
- Upload and store BIOS files locally (OPFS)
- **Required:** PS1, Sega CD, Saturn
- **Optional:** NDS, PSP

### Themes
- 8 free themes: Deep Space (default), Nintendo NES, Super Nintendo, Game Boy, Nintendo 64, Sega Genesis, Game Boy Advance, PlayStation
- 8 premium themes: DOOM, Dreamcast, Cyber Neon, Virtual Boy, GBA SP Cobalt, Sega Saturn, Neo Geo MVS, Famicom Disk
- Custom theme editor (premium) — pick your own background + accent colour with live preview

### Linkup Room
- P2P room (up to 4 people) via WebRTC/PeerJS — no server, direct peer-to-peer transfer
- **Share a save state** — pick from your saved states (with screenshot previews); the recipient is asked to confirm before it's applied to their Quick Save, and it's never guessed onto a game they don't own
- **Share a file** — screenshots, cheat files, config exports, anything else, straight to the recipient's device
- Does **not** share ROMs or game files of any kind, over Linkup Room or otherwise

---

## 💎 Free vs Premium

| Feature | Free | Premium |
|---|---|---|
| Play ROMs | ✅ | ✅ |
| Save states | ✅ | ✅ |
| Rewind | ✅ | ✅ |
| Cover art | ✅ | ✅ |
| Linkup Room | ✅ | ✅ |
| Save state slots | 3 | 10 |
| Cloud save sync | ❌ | ✅ |
| Library sync across devices | ❌ | ✅ |
| Cloud ROM storage (Dropbox) | ❌ | ✅ |

Premium is **$3 AUD/month** — or by invite/redeem code.

> **Note on cloud sync:** library sync (favourites, playtime, cover art choices) is metadata-only — it does **not** upload your ROM files. To also access your actual ROMs across devices, connect Dropbox under Premium; your ROM/save files live in your own Dropbox App Folder, which you manage and control directly. Deleting a game in-app removes it from your synced library data on Supabase (since you can't log in and clean that up yourself), but never touches your Dropbox storage — that's yours to manage if you want it gone too.

---

## 🛠️ Tech Stack

- **[EmulatorJS](https://emulatorjs.org)** (libretro cores) — the actual emulation engine. All emulation happens here; ROM Player is a frontend around it.
- **[coops_emulator_backbone](https://github.com/coops-emulator/coops_emulator_backbone)** — our own wrapper around EmulatorJS (`emulator-backbone.js`), used to boot every system it covers. Replaces hand-rolled `EJS_*` global wiring with a promise-based `loadGame()` API, a verified system-id registry, and actionable errors instead of silent black screens. Systems it doesn't cover yet (Virtual Boy, Intellivision, Vectrex, MSX) fall back to direct wiring.
- **PeerJS / WebRTC** — P2P file exchange (Linkup Room)
- **Supabase** — auth + user profiles + premium status + library metadata sync
- **Cloudflare Pages** — hosting + edge Worker (`_worker.js`) for Dropbox OAuth, redeem codes, IGDB cover art proxying, and Stripe webhooks
- **IndexedDB + OPFS** — local ROM library, save states, and cover art caching
- **Service Worker** — offline support + PWA caching, with resilient cache-first handling for EmulatorJS CDN assets

---

## ⚙️ How It Works

1. **Add a ROM** — drag/drop or pick a file. The system is auto-detected from the extension (you'll be asked to pick a console if the extension is ambiguous, e.g. `.bin`).
2. **ROM storage** — the file is written to OPFS (unlimited browser storage, never silently evicted like IndexedDB can be under storage pressure).
3. **Play** — EmulatorJS boots the matching libretro core via `coops_emulator_backbone`.
4. **Save states** — stored locally per game/slot; Premium users get cloud backup via Dropbox.
5. **Cover art** — automatically looked up via IGDB (proxied server-side through the Cloudflare Worker so no API key ever touches the browser), with a manual override option and cached locally.
6. **Cross-device continuity (Premium)** — library metadata (favourites, playtime, art choices) syncs via Supabase; ROM files themselves sync via Dropbox if connected. If you open your library on a new device before the ROM has synced, you'll be prompted to pick the file once — it's then stored locally on that device going forward.

---

## 💿 BIOS Requirements

| System | BIOS |
|---|---|
| PlayStation 1 | Required |
| Sega CD | Required |
| Sega Saturn | Required |
| Nintendo DS | Optional |
| PlayStation Portable | Optional |

BIOS files are uploaded and stored locally in OPFS — never transmitted anywhere.

**PSP notes:** runs on EmulatorJS's nightly core channel (the stable channel has a known hardware-rendering bug), and defaults its CPU core to JIT rather than the slower interpreter mode PPSSPP itself ships as the safe startup default — this measurably reduces audio grain during normal gameplay. Also runs threaded (requires the cross-origin isolation headers noted below) with rewind disabled outright.

---

## 🚀 Deployment

```bash
# Stamp a new version and deploy
./deploy.sh
```

Version timestamps are generated at deploy time (`YYYYMMDDHHMMSS` UTC) and written simultaneously to four places, which must always move together:

- `index.html` (`APP_VERSION`)
- `sw.js` (`CACHE_VERSION`)
- `version.json`
- The `emulator-backbone.js?v=` cache-bust reference in both `index.html` and `sw.js`

`deploy.sh` handles this automatically via `sed`. Never reuse an old timestamp — it causes cache/update bugs where the service worker keeps serving stale assets.

Cross-origin isolation (`Cross-Origin-Opener-Policy: same-origin` + `Cross-Origin-Embedder-Policy: credentialless`) is required for PSP's threaded core (SharedArrayBuffer). `credentialless` is used deliberately instead of `require-corp`, since `require-corp` silently breaks fetches to `cdn.emulatorjs.org` and `cdn.jsdelivr.net` (neither sends a `Cross-Origin-Resource-Policy` header).

---

## 🔒 Notes on Privacy & Storage

- ROM files are **never uploaded to any server** — everything stays on your device (or your own Dropbox, for Premium users who choose to connect it).
- BIOS files are stored locally in OPFS, never transmitted.
- Premium validation and cover art lookups are handled server-side via a Cloudflare Worker + Supabase — no third-party API keys are ever exposed to the browser.
- Deleting a game removes it from your device and (for Premium/signed-in users) from your synced library metadata on Supabase. It does not touch your Dropbox storage.

---

## 🙏 Credits

- **[EmulatorJS](https://emulatorjs.org)** does all the actual emulation — the libretro cores, the WASM runtime, the loader. ROM Player and `coops_emulator_backbone` are both just frontends around it. Full credit to the EmulatorJS project and the libretro cores it bundles.
- **[coops_emulator_backbone](https://github.com/coops-emulator/coops_emulator_backbone)** is our own EmulatorJS wrapper, developed alongside this app; `emulator-backbone.js` in this repo is a vendored build of it.
- **[libretro/common-overlays](https://github.com/libretro/common-overlays)** (CC BY 4.0) — vendored for controller skin artwork.

---

## ⚖️ Legal

ROM Player by Coops is an independent emulator project. It is not affiliated with, authorized, endorsed, or sponsored by Nintendo, Sony, Sega, SNK, Atari, NEC, Bandai, or any other hardware manufacturer or rights holder. All trademarks, system names, and brand names are the property of their respective owners.

ROM Player does not distribute, host, or facilitate the downloading of copyrighted ROM or BIOS files. Users are solely responsible for ensuring they have the legal right to use any software they load into the emulator.

This project is source-available under a proprietary license — see [LICENSE](https://github.com/coops-emulator/rom_player_by_coops/blob/main/LICENSE) for the full terms (viewing, forking for private/non-commercial experimentation, and contributions are permitted; this is not an open-source license and does not grant redistribution or commercial-use rights).

---

*Built by [Coops](https://github.com/coops-emulator)*
