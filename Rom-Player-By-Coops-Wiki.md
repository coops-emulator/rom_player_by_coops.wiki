Welcome to the rom_player_by_coops wiki!

# ROM Player by Coops — Features

> Assessed directly from the `in dev update` source drop (build `20260828204515`, i.e. 2026‑08‑28). This page reflects what the code actually does, not just what the README claims — differences between the two are called out explicitly under [Assessment Notes](#assessment-notes).

**Live:** [romplayerbycoops.pages.dev](https://romplayerbycoops.pages.dev) · **License:** GPL-3.0 · **Type:** Installable PWA, single-page app (`index.html`, ~7,400 lines)

---

## Table of Contents
- [Supported Systems](#supported-systems)
- [Core Emulation Features](#core-emulation-features)
- [Library Management](#library-management)
- [BIOS Management](#bios-management)
- [Themes & Display](#themes--display)
- [Linkup Room (P2P File Sharing)](#linkup-room-p2p-file-sharing)
- [Accounts, Premium & Cloud Sync](#accounts-premium--cloud-sync)
- [Onboarding, Updates & Housekeeping](#onboarding-updates--housekeeping)
- [PWA / Offline / Infrastructure](#pwa--offline--infrastructure)
- [Tech Stack](#tech-stack)
- [Assessment Notes](#assessment-notes)

---

## Supported Systems

Emulation is split between the new **`coops_emulator_backbone`** wrapper (`emulator-backbone.js`, vendored) and legacy direct `EJS_*` wiring for anything the backbone doesn't cover yet.

### Verified via the backbone (`CORE_REGISTRY`)
| System | Cores | BIOS |
|---|---|---|
| NES | nestopia, fceumm | — |
| SNES | snes9x, bsnes | — |
| Game Boy / Color | gambatte | — |
| Game Boy Advance | mgba | Optional |
| Nintendo 64 | mupen64plus_next, parallel_n64 | — |
| Nintendo DS | melonds, desmume2015 | Optional |
| Sega Genesis / Mega Drive | genesis_plus_gx | — |
| Sega CD | genesis_plus_gx | **Required** |
| Sega 32X | picodrive | — |
| Sega Saturn | yabause | **Required** |
| Sega Game Gear | genesis_plus_gx | — |
| Sega Master System | smsplus, genesis_plus_gx | — |
| PlayStation 1 | mednafen_psx_hw, pcsx_rearmed | Optional |
| PlayStation Portable | ppsspp | Optional — **beta**, threaded core |
| Atari 2600 | stella2014 | — |
| Atari 7800 | prosystem | — |
| Atari Lynx | handy | Optional |
| PC Engine / TurboGrafx-16 | mednafen_pce | — |
| Neo Geo Pocket | mednafen_ngp | — |
| WonderSwan / Color | mednafen_wswan | — |
| ColecoVision | gearcoleco | — |
| 3DO | opera | **Required** |
| Commodore 64 | vice_x64sc | — |
| Arcade (FBNeo) | fbneo | — |
| Neo Geo | fbneo | **Required** |

### Legacy direct wiring (backbone doesn't cover these yet)
- Virtual Boy
- Intellivision
- Vectrex
- MSX — ⚠️ see [Assessment Notes](#assessment-notes), the mapped core no longer exists upstream

### PSP is flagged beta in the UI
Launching a PSP game shows: *"PSP emulation is in beta — expect occasional crashes, slowdowns, or graphical glitches, especially in 3D-heavy games."* It's also pinned to EmulatorJS's `nightly` channel rather than the stable release, since PSP won't boot on the stable build (dated code comment, 2026‑08‑27).

---

## Core Emulation Features
- **Save states** — manual save/load slots with thumbnails (`saveToSlot`, `loadFromSlot`, `deleteSlot`, screenshot capture on save).
- **Rewind** — buffer size tuned per system (PS1: 512MB, GBA/SNES: 256MB, others use a default profile).
- **Cover art** — auto-fetched from the libretro thumbnail CDN, with a manual override/upload option per game.
- **Fullscreen** — native fullscreen plus a pseudo-fullscreen mode for iOS (notch-aware), with a tap-to-reveal action bar.
- **Gamepad support** — connection detection with a one-time "connect a controller" prompt.
- **Keyboard shortcuts** — full cheat-sheet overlay (press `?` in-app).
- **Mute toggle**, in-game control panel, and a relaunch-with-different-core flow (`openRelaunchModal`) for ROMs that can map to more than one system.
- **System auto-detection by file extension**, with a manual system-picker for ambiguous extensions (e.g. `.bin`, `.iso`, `.cue`).

## Library Management
- ROM **metadata** stored in IndexedDB; ROM **binaries** stored in OPFS (Origin Private File System) for fast local access — ROM files never leave the device.
- Playtime tracking, session counts, "recently played," favourites, rename, and per-game detail view.
- **Duplicate detection** on import (`findLikelyDuplicate`).
- **Library export/import** — exports metadata only (playtime, favourites, settings) as JSON, deliberately excluding ROM binaries to keep it small and avoid any copyright concern.
- **Stats dashboard**: total play time, games played, session count, favourites count, top-5 games by play time, and a 60-day GitHub-style play heatmap. ⚠️ Gated behind Premium (see notes below).

## BIOS Management
- Per-system BIOS upload, stored locally in OPFS only (never transmitted).
- Required for: Sega CD, Saturn, 3DO, Neo Geo.
- Optional for: GBA, PS1, PSP, NDS, Atari Lynx.
- Live status indicator per system (`renderBiosStatus`, `hasBios`, `getBiosForCore`).

## Themes & Display
- Preset themes: Deep Space (default), NES, SNES, Game Boy, N64, Genesis, GBA, PS1.
- **Custom theme editor** — HSL/hex colour pickers with live preview, saved locally (`saveCustomTheme`, `_applyCustomVars`).
- Adjustable game-holder sizing, including a mobile-specific height calculation.
- A small "Coops" easter egg: entering the username `coops` triggers a gold-styled input with a starburst animation.

## Linkup Room (P2P File Sharing)
Built on **PeerJS**, no server involved in the actual transfer:
- Host/join via short room codes (`rxHost`, `rxJoin`, `rxGenCode`).
- Live member list and a shared file grid showing transfer progress per peer.
- Send full ROMs (with metadata) directly from your library, plus in-room chat.
- Download received files, or copy the room code to invite others.

## Accounts, Premium & Cloud Sync
- **Auth** via Supabase (email/password modal — sign in / sign up / sign out).
- **Premium gates:** cloud save-state sync, cross-device library sync, cloud ROM storage, and the stats dashboard.
- **Cloud storage backend is Dropbox**, not the "Drive/Dropbox" the README advertises — see [Assessment Notes](#assessment-notes). Integration includes OAuth (PKCE flow via `_generateCodeVerifier`/`_generateCodeChallenge`), ROM scanning, downloading, and save-state upload, proxied through the Cloudflare edge worker so the app secret never ships client-side.
- **Premium unlocking:**
  - **Redeem codes** — hashed, single-use codes validated server-side against Supabase (`functions/redeem-code.js`, mirrored in `_worker.js` for Cloudflare Pages).
  - **Stripe subscriptions** — backend webhook (`stripe-webhook.js`) is fully wired to flip `is_premium` on `checkout.session.completed` / cancel it on `customer.subscription.deleted`, but the in-app "Subscribe" button currently just shows *"Stripe coming soon — use a redeem code for now."* Stripe is deployed but not yet exposed to users.
- Storage-persistence request on first run (`requestStoragePersistence`) and a one-time migration path from old `localStorage` data into the new IndexedDB/OPFS scheme.

## Onboarding, Updates & Housekeeping
- First-run interactive tutorial (`showTutorial`, multi-page).
- "What's New" changelog popup shown after updates.
- **Self-updating PWA**: `checkForUpdates` polls `version.json`, shows an update banner, and `applyUpdate` clears the service-worker cache and reloads — version timestamps (`YYYYMMDDHHMMSS` UTC) are stamped simultaneously into `index.html`, `sw.js`, and `version.json` by `deploy.sh` to avoid stale-cache bugs.
- Storage-usage checker and manual cache-clearing tools (art cache vs. full cache).
- Install banner with platform-specific instructions (iOS "Add to Home Screen" vs. desktop/Android install prompt).

## PWA / Offline / Infrastructure
- Full offline support via a service worker (`sw.js`) with app-shell caching.
- Manifest with maskable + standard icons, standalone display mode, purple (`#7c6af7`) theme colour.
- **Cross-origin isolation for PSP only**: `Cross-Origin-Opener-Policy: same-origin` + `Cross-Origin-Embedder-Policy: credentialless` (deliberately *not* `require-corp` — a documented, previously-shipped incident where `require-corp` broke *every* core's boot, not just PSP's, because the EmulatorJS/jsDelivr CDNs don't send `Cross-Origin-Resource-Policy`). Configured identically for both hosting targets: `_headers` (Cloudflare Pages) and `netlify.toml` (Netlify).
- `serve-coi.js` — a minimal local Node static server that sends the same COOP/COEP headers, for local testing.
- Deployable to **either** Cloudflare Pages (`_worker.js` handles all routing — Dropbox OAuth proxy, redeem codes, static assets) **or** Netlify (`netlify/functions`, `netlify.toml`) from the same codebase.

## Tech Stack
| Layer | Choice |
|---|---|
| Emulation | [EmulatorJS](https://emulatorjs.org) (libretro cores) |
| Emulation wrapper | `coops_emulator_backbone`, vendored as `emulator-backbone.js` |
| P2P transfer | PeerJS 1.5.4 (CDN) |
| Auth / DB | Supabase (`@supabase/supabase-js` ^2.39.0) |
| Payments | Stripe (webhook wired, checkout not yet live) |
| Cloud storage | Dropbox API (OAuth2 + PKCE) |
| Hosting | Cloudflare Pages (primary) or Netlify |
| Local storage | IndexedDB (metadata) + OPFS (ROM/BIOS binaries) |
| Offline | Service Worker + Web App Manifest |

---

## Assessment Notes
Discrepancies and risk areas found by comparing the README against the actual code (`index.html`, `emulator-backbone.js`, `_worker.js`, `_headers`/`netlify.toml`):

1. **"Drive/Dropbox" cloud storage is Dropbox-only.** The README's Premium table lists "Cloud ROM storage (Drive/Dropbox)," but there is no Google Drive code anywhere in the app — only a full Dropbox OAuth/scan/download/upload implementation. Google Drive is either aspirational or a stale README line.
2. **Stripe is built but not switched on.** The webhook backend (`stripe-webhook.js`) is complete and correctly flips premium status both ways, but the "Subscribe" button in the app is a stub that tells users to use a redeem code instead. Worth confirming whether this is intentional soft-launch sequencing or a forgotten wire-up.
3. **Undocumented systems.** The backbone's `CORE_REGISTRY` includes **3DO, Atari 7800, Commodore 64, and Arcade (FBNeo)** — none of which appear in the README's "Supported Systems" table at all.
4. **MSX is likely broken, not just "unmapped."** The code comment says MSX was intentionally removed from the backbone because its previously-mapped `bluemsx` core "no longer exists in EmulatorJS's live core listing" (verified 2026‑08‑12). The README still lists MSX as supported via legacy direct wiring — but if the upstream core is gone, direct wiring won't help either. This should be verified against a live MSX ROM launch before it's advertised as working.
5. **PSP is beta and on a non-standard release channel.** It's the only system pinned to EmulatorJS's `nightly` build (rather than stable) and the only one requiring cross-origin isolation, both called out with fairly detailed, dated engineering comments — a sign this integration is still actively being stabilized rather than finished.
6. **Stats Dashboard isn't listed as a Premium feature in the README**, but the code gates it behind `_isPremium` exactly like cloud sync. Minor documentation gap.
7. **`gbc` system mapping was recently fixed.** A dated comment (2026‑08‑13) notes GBC previously used an incorrect `system: "gbc"` value that broke boots; it was corrected to route through the `gb` system id, which is what EmulatorJS actually expects.
8. **Two parallel hosting configs are kept in sync by hand.** The COOP/COEP header rationale is duplicated verbatim between `_headers` (Cloudflare) and `netlify.toml` — functionally fine today, but a future header change only applied to one file would silently break PSP on the other host.

None of the above are blocking — the app is in active, fast-moving development (build timestamps show near-daily deploys through late August 2026) — but they're the gaps worth closing before calling any of these "done": Drive support, Stripe checkout, and MSX.
