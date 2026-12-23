# Cinderbound patch notes

[Back to Cinderbound](README.md) · [Download a release](https://github.com/ryanburrett/Cinderbound-Releases/releases)

## [Alpha 0.1.8](https://github.com/ryanburrett/Cinderbound-Releases/releases/tag/alpha-0.1.8) · 23 December 2026

- **3D Camp asset optimization (Phase 4):** decimated the 4 environment GLBs (`Landmark_*` protected, −66.9% triangles) and all 5 seated character GLBs (all 61 bones, skins, UVs, and Mastery dye/fitting nodes preserved, −65.1% triangles), and resized all 28 `3600×2040` projection textures to `2400×1360` (−55.6% estimated VRAM).
- **Smaller download & faster loads:** fresh install drops from **649 MiB → 591 MiB** (**−96.6 MiB** unpacked on disk), cutting cold load **−28.4%** and warm biome swaps **−39.3%** in testing with near-identical visual quality.
- **Smooth upgrades:** existing Alpha 0.1.7 installations download only **6 of 41 packs (41.8 MiB)**, reuse the 287 unchanged files locally, preserve saves, and automatically clean up the old media folder after verification.

## [Alpha 0.1.7](https://github.com/ryanburrett/Cinderbound-Releases/releases/tag/alpha-0.1.7) · 23 December 2026

- Added in-game **Report an issue** (Camp Menu & Map Menu, below **Tutorial** / **Return to Camp**) and **Tools → Cinderbound → Report Bug**, opening a shared report dialog that attaches system/game diagnostics automatically and submits directly without needing a GitHub account (with an **Open on GitHub** fallback).
- Added a hand-painted dark-fantasy beetle icon (`icons_support_v1.png`) for the in-game bug report button.
- Removed the `TEMP WIP` overlay from Open Horizon arrival screens on **Continents 1–4** (Continents 5–50 and the Continent 50 ending remain marked `TEMP WIP` until dedicated art is added).
- Updated the media pack set (`alpha-0.1.7`, 41 packs, 649 MiB) for the new icon; existing saves are preserved and Cinderbound prompts before updating game files.

## [Alpha 0.1.6](https://github.com/ryanburrett/Cinderbound-Releases/releases/tag/alpha-0.1.6) · 23 December 2026

- Added **Changelog** to the **Tools → Cinderbound** menu (right below **Settings…**) so you can open these patch notes directly in your browser.
- Existing installations keep their saves and reuse verified Alpha 0.1.1 game files (no new media download required).

## [Alpha 0.1.5](https://github.com/ryanburrett/Cinderbound-Releases/releases/tag/alpha-0.1.5) · 23 December 2026

- Fixed a Windows **AnkiWeb update error** (`PermissionError: Access is denied` on `user_files`) by closing Cinderbound’s SQLite save handle whenever the add-on is idle and releasing stopped music file handles. Future one-click updates in Anki now work without holding Shift.
- *Upgrading from Alpha 0.1.1–0.1.4 on Windows?* Hold **Shift** while opening Anki once before running **Tools → Add-ons → Check for Updates**, then restart normally.
- Existing installations keep their saves and reuse verified Alpha 0.1.1 game files (no new media download required).

## [Alpha 0.1.4](https://github.com/ryanburrett/Cinderbound-Releases/releases/tag/alpha-0.1.4) · 23 December 2026

- Added a **3D Camp quality** setting in **Tools → Cinderbound → Settings… → Game** (`Auto`, `High`, `Balanced`, `Low`). `Auto` now defaults to `Balanced` on laptops, integrated GPUs and entry/mid-tier cards, reserving `High` for desktop RTX 3070+ / RX 6800+ GPUs.
- Improved 3D Camp performance and pacing: frame-driven captures, cached Camp HUD, lighter shadows/shaders/particles, warm biome caching, automatic pause when minimised, and vsync-safe 60 / 45 / 30 FPS adaptive pacing (`Low` holds a clean locked 30 FPS). Software WebGL renderers fall back cleanly to 2D.
- Added a **Tools → Cinderbound** submenu with **Open Cinderbound (`Ctrl+Shift+G`)** (updates automatically if you change the shortcut) and **Settings…**.
- Added the game version label to the bottom-left of the Main Menu.
- Simplified **Reviews per Turn** in **Tools → Cinderbound → Settings… → Study** to `20`, `50 (Standard)` or `100`. Existing custom values snap to the nearest choice.
- Fixed a download resume soft-lock, forge auto-repeat tempers, `Escape`/`Enter` in the embedded Tracked decks picker, mobile sync `+1 s` rollover credit, Wizard `Stormcaller`/`Prismatic Arc` shield scaling, thorns-triggered `Rage` duration, full-HP respite after Continent clears, pre-revealed Named Drum visits, class-selection weapon/skill tooltip overlap, 3D Venture guide tracking, music partial-init handling, missing-media paint guards and 1,000,000+ attribute formatting.
- Existing installations keep their saves and reuse verified Alpha 0.1.1 game files (no new media download required).

## 22 December 2026 · Alpha 0.1.3 on AnkiWeb

[Cinderbound is now on AnkiWeb](https://ankiweb.net/shared/info/600518460) for Anki Desktop 26.11+ on Windows. Open **Tools → Add-ons → Get Add-ons** and enter `600518460`.

Already playing Alpha 0.1.3 from GitHub? You have the same game. Keep your existing installation and follow the [update instructions](README.md#how-do-i-update).

## 22 December 2026 · New player guide

**Documentation update.** The game is still on Alpha 0.1.3. No download is needed.

- The front page now shows the game in action, from your Anki review screen to Camp, battles and Mastery.
- Added instructions for installation, mobile review credit, offline play, backups and updates.
- Added quick links to report a bug, download the matching source code and read these patch notes.
- Added an optional Buy Me a Coffee button to the [player guide](README.md#support-cinderbound).

## [Alpha 0.1.3](https://github.com/ryanburrett/Cinderbound-Releases/releases/tag/alpha-0.1.3) · 22 December 2026

- Removed developer controls and recording tools from the player build. Battle history, replay and puzzle hints remain available.
- Added a matching source archive with instructions for rebuilding the add-on.
- Existing installations keep their saves and reuse verified Alpha 0.1.1 game files.

## [Alpha 0.1.2](https://github.com/ryanburrett/Cinderbound-Releases/releases/tag/alpha-0.1.2) · 22 December 2026

- Open a character’s Field Journal in Camp to inspect gear, stats and skills alongside the Party Bags.
- Fixed reward comparisons hiding the other reward card.
- Battles start at 1× by default. Your chosen speed carries over between fights in the same window.
- Removed the separate gear practice button from the title screen. You can still practise through the Camp tutorial.

## [Alpha 0.1.1](https://github.com/ryanburrett/Cinderbound-Releases/releases/tag/alpha-0.1.1) · 22 December 2026

- The installer opens automatically when game files are missing. The window and buttons now adapt to your display.
- Added **Tools → Cinderbound** for tracked decks, keyboard shortcuts, study pace, graphics, sound and battle speed.
- Added **Delete save** to the main menu. Confirm your hero’s name to start over without deleting Anki cards or review history.

## [Alpha 0.1](https://github.com/ryanburrett/Cinderbound-Releases/releases/tag/alpha-0.1) · 21 December 2026

- First public test build for Anki Desktop on Windows. Reviews in tracked decks earn Turns for your adventure.
- Added a first-launch download so you can keep studying while the game files install.
