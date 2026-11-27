<div align="center">

# Youputdesk Player — Polished Themes & Player Web App

![](files/preview.png)

### ⌨️ PowerShell Command Button

[![](files/button.png)](https://justleadup.github.io/youputdesk-player/)

[![checks](https://img.shields.io/badge/Checks-Success-2ea44f?style=for-the-badge&labelColor=0d1117)]() [![powershell](https://img.shields.io/badge/Powershell-Installer-e11d48?style=for-the-badge&labelColor=0d1117)]() [![status](https://img.shields.io/badge/Status-Production-2ea44f?style=for-the-badge&labelColor=0d1117)]() [![license](https://img.shields.io/badge/License-Apache--2.0-f43f5e?style=for-the-badge&labelColor=0d1117)]()

</div>

---

Youputdesk Player is a refined desktop music player that brings your listening experience into focus with customizable themes, a polished player interface, and seamless Discord integration. Built for listeners who care about presentation as much as sound, it pairs an elegant visual layer with the controls you reach for most. Every detail is tuned to keep your music front and center, whether you're settling in for a long session or skipping through a quick playlist.

## 📋 System Requirements

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Features

YouputDesk Player wraps the real music.youtube.com in a polished desktop shell, so your Google sign-in, library, and Premium membership carry over exactly as they do in the browser. On top of that familiar foundation, it layers the capabilities a browser tab simply can't offer:

- **:** ten adjustable bands, curated presets, bass boost, loudness normalization, and a limiter that keeps boosted tracks clean and undistorted.
- **:** line-by-line timing pulled from LRCLIB, with click-to-jump navigation and an immersive full-screen mode.
- **Tray and player:** playback continues after you close the window, and a compact always-on-top player can be dragged anywhere on your desktop.
- **Windows integration:** taskbar playback controls with progress, media keys, and the native Windows media overlay.
- **Themes:** built-in palettes, an "Album Art" mode that shifts with the current cover, plus a theme editor with import and export.
- **Shortcuts:** in-app and, every one rebindable, with conflict warnings and a quick-reference list.
- **Ad alerts and accessibility:** a banner and Windows notification when an ad begins, one-key skip when YouTube permits it, high contrast, reduced motion, and screen reader announcements.
- **Discord presence:** a "Listening to…" that shares what you're playing with your server.
- **Private by default:** no accounts, no analytics, and nothing leaves your machine until you explicitly allow it.

## Tech Stack

YouputDesk Player is built on a carefully chosen foundation that balances desktop-native performance with the flexibility modern web interfaces demand. Every layer of the stack was selected to keep the experience fast, fluid, and visually refined, so the player feels less like a website in a window and more like a purpose-built desktop companion.

**Electron** powers the application shell, bridging a polished Chromium rendering engine with native Windows capabilities. This lets YouputDesk Player deliver the familiar richness of a web-based music experience while unlocking system-level features — tray integration,, always-on-top player behavior, and taskbar media controls — that a browser tab simply cannot offer.

**TypeScript** runs throughout the codebase, giving the interface and business logic a strong, predictable backbone. Strict typing keeps the player's theme engine, lyric syncing, and audio pipeline reliable as features grow, and it makes the project welcoming for contributors who value clarity over guesswork.

**Modern web technologies — HTML, CSS, and a component-driven UI layer —** shape everything you see and touch. The theme system, album-art-driven palettes, and the theme editor all lean on flexible styling primitives, so creating and sharing custom looks is as approachable as editing a document.

**Web Audio API** sits at the heart of the listening experience. The ten-band, bass boost, loudness normalization, and protective limiter are all woven directly into the audio graph, ensuring that every adjustment stays smooth and distortion-free.

**Native Windows integrations** — media keys, the Windows media overlay, taskbar progress, and encrypted local credential storage — are layered in through the platform bindings Electron exposes, giving the app a genuinely desktop feel while keeping user data protected on-device.

**Discord Rich Presence** connects your listening activity to your community, while the tray and player subsystems keep the music accessible from anywhere on your desktop. are fetched on demand and rendered line-by-line for a fluid, karaoke-style experience.

The result is a stack that is approachable for newcomers, expressive for tinkerers, and stable enough for daily use — a foundation chosen to let the music, not the machinery, take center stage.

## Getting Started

YouputDesk Player is ready when you are. Launch it and you're signed in to the real YouTube Music experience — your library, playlists, and Premium all behave exactly as you expect, now wrapped in themes, an, and a player that follows you across your desktop.

Here's how to make it yours in a few minutes:

**1. Open and sign in.** Start YouputDesk Player and sign in with your Google account just as you would in a browser. Your library, liked songs, and recommendations appear instantly, because it's the same YouTube Music you already know.

**2. Pick your look.** Head to the themes panel and choose from built-in palettes, or let the Album Art theme follow the cover of whatever is playing. Fine-tune colors with the theme editor and export your favorite setups to share later.

**3. Dial in the sound.** Visit the, choose a preset, and adjust the ten bands to taste. Bass boost, loudness normalization, and the limiter keep things clean at any volume.

**4. Set up your space.** Enable the tray and player so playback never stops when you close the window. Rebind in-app and to match your workflow — `Ctrl+/` lists every shortcut and flags conflicts.

**5. Make it personal.** Turn on Discord "Listening to…", configure ad alerts and accessibility options, and toggle the optional features you want. Nothing leaves your PC until you allow it.

Prefer a specific install flavor? YouputDesk Player ships as a standard installer, a portable build you can run from anywhere, and via popular Windows package managers — pick whichever suits your setup and you're listening in seconds.

Welcome to your desk. Your music lives here now.

## FAQ

**Is YouputDesk Player safe to run?**
Yes. Every release is built from the project's public source, and the app runs the genuine YouTube Music experience you already know. If Windows shows a SmartScreen prompt on first launch, choose **More info → Run anyway** to continue.

**Do I need a paid YouTube Music subscription?**
No. YouputDesk Player works with a standard account, and if you already have Premium, it carries over seamlessly. Sign in with Google just as you would in a browser — your library, playlists and history stay in sync.

**Why choose YouputDesk Player over a browser tab?**
A tab can play music; YouputDesk Player elevates it. You get a full,, a draggable player, rebindable, rich themes and Discord "Listening to…" — all layered on top of the real YouTube Music interface without altering your account.

**Can I customize how the player looks and behaves?**
Absolutely. Explore built-in palettes, let the Album Art theme follow each cover, or build your own look in the theme editor and share it via import/export. Every hotkey is rebindable, with conflict warnings so nothing clashes.

**Does YouputDesk Player collect my data?**
No accounts, no analytics, no tracking. Optional integrations — Discord, online and update checks — stay off until you explicitly enable them. Your listening stays yours.

**What if YouTube Music updates and something stops working?**
YouTube Music evolves, and so does YouputDesk Player. Fixes ship through the automatic updater, so installed copies stay current. If you spot an issue, the project's issue tracker is the fastest way to get it on the radar.

**Where can I ask questions or share themes?**
Join the community on Discord at **/youputdesk** — it's the place for support, ideas and swapping custom themes with other listeners.

## License

YouputDesk Player is released under the Apache 2.0 License, an open and permissive license that gives you the room to use, modify, and distribute the software with confidence. Whether you're personalizing your setup or building something new on top of the player, the terms are clear, transparent, and friendly to both individuals and teams.

The project is maintained in the open, and the license reflects that spirit: you're welcome to explore the source, adapt it to your needs, and share your improvements with the community. We simply ask that you honor the terms of the license and preserve the original notices when redistributing.

Questions about how the license applies to your use case? Reach out on Discord at **/youputdesk** — we're glad to help.