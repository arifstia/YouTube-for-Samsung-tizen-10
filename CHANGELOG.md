# Changelog

All notable changes to this project are documented in this file.

## [1.0.1] - 2026-12-31

### Fixed

- Fixed the Google login QR code being hidden by the Shopping filter (`ytlr-qr-code-renderer` & `qrCodeRenderer` are no longer blocked), while ad QR codes remain blocked (`ytlr-ad-qr-code-renderer` & `adQrCodeRenderer`).

### Changed

- Bumped app version to `1.0.1` (`config.xml`, `index.html`, `tv_user.js` `APP_VERSION`).
- Updated release checksums for `v1.0.1`.

## [1.0.0] - 2026-12-31

First release of the Samsung Tizen 9+ / 10.0 build.

### Added

- Initial YouTube TV modification package for **Samsung Tizen 9.0+ (9.0 & 10.0)** (`required_version="9.0"`), built and tested on **Tizen 10.0 / Chromium 130** with `UA50UE100FKXXD` (`KANTSU2E`).
- Package ID `YTModTz10A` (`YTModTz10A.YouTubeModForTizen10`), version `1.0.0`.
- Ad-free YouTube TV: ad-host request blocking (`fetch` / XHR), ad slot removal, and UI cleanup (shopping shelves, Super Thanks, comments).
- SponsorBlock integration with automatic segment skipping and selectable categories: `sponsor`, `selfpromo`, `interaction`, `intro`, `outro`, `preview`, `music_offtopic`, and `filler`.
- 5-band Audio DSP equalizer (60 Hz, 250 Hz, 1 kHz, 4 kHz, 12 kHz) with bass, dialog enhancement, compressor, and presets (`off`, `music`, `movie`, `dialog`, `night`, `custom`).
- Karaoke lyrics overlay using LRCLIB synced and plain lyrics, with adjustable text size and scroll speed.
- 10-tab TV mod menu: Blocking, Playback, Karaoke, Appearance, Audio DSP, Shorts, System, Recycle Bin, About, and Bug Report.
- 5 menu themes: Midnight, Ocean, Purple, Crimson, and Emerald, with selectable accent colors.
- TV identity (User-Agent) presets: default **Cobalt 27 LTS** (`Cobalt/27.lts.30.1041523-gold`, `Starboard/18`), plus Samsung Cobalt 25, Cobalt, and Native Tizen.
- Tizen version auto-detection via `tizen.systeminfo` (`http://tizen.org/feature/platform.version`) applied to the spoofed User-Agent.
- SHA-256 integrity check: `verifyIntegrity()` in `loader.js` hashes `tv_user.js` and `index.html` and shows a soft warning banner if the files were modified; hashes are embedded at build time by `build.sh`.
- License changed to **CC BY-NC 4.0** (free for personal, non-commercial use; resale prohibited) with a free/non-commercial notice in the app.
- Remote shortcuts: Yellow (menu), Green (SponsorBlock toggle), Blue (reload), `0` (Audio-Only mode).
- Multi-language UI: Indonesian, English, Malay, Spanish, Japanese, Arabic, Vietnamese, and Thai.
- Anti-idle prompt removal, Shorts hiding, performance/power-saving mode, in-app update checker, diagnostic log, and QR-based bug report / support screens.
- Build scripts (`build.sh`, `package.py`) producing an unsigned `.wgt`, with JavaScript minification via `terser --ecma 2020`, plus `README.md`, `README.id.md`, and `CHANGELOG.md`.
- Release checksums (v1.0.0): `youtube-mod-for-tizen.wgt` SHA-256 `1e28f43f0c84d2349f66b8e9d3916e6e631e16a86825cad3aa8541c35fdd3eb6`; `tv_user.js` inside `.wgt` `72ffe92fd16d1933310a4ed8e711445aed82252f376a7f8e84fec11c8e8aa600`; `index.html` inside `.wgt` `fec32f522cb9d6a9e3e65d71c860f91319237fd09e72615abc172aac7f48e9a7`.
