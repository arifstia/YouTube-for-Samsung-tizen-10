# Changelog

All notable changes to this project are documented in this file.

## [1.0.0] - 2026-12-31

First release of the Samsung Tizen 9+ / 10.0 build.

### Added

- Initial YouTube TV modification package for **Samsung Tizen 9.0+** (`required_version="9.0"`), built and tested on **Tizen 10.0 / Chromium 130** with `UA50UE100FKXXD` (`KANTSU2E`).
- Package ID `YTModTz10A` (`YTModTz10A.YouTubeModForTizen10`), version `1.0.0`.
- Ad-free YouTube TV: ad-host request blocking (`fetch` / XHR), ad slot removal, and UI cleanup (shopping shelves, Super Thanks, comments).
- SponsorBlock integration with automatic segment skipping and selectable categories: `sponsor`, `selfpromo`, `interaction`, `intro`, `outro`, `preview`, `music_offtopic`, and `filler`.
- 5-band Audio DSP equalizer (60 Hz, 250 Hz, 1 kHz, 4 kHz, 12 kHz) with bass, dialog enhancement, compressor, and presets (`off`, `music`, `movie`, `dialog`, `night`, `custom`).
- Karaoke lyrics overlay using LRCLIB synced and plain lyrics, with adjustable text size and scroll speed.
- 10-tab TV mod menu: Blocking, Playback, Karaoke, Appearance, Audio DSP, Shorts, System, Recycle Bin, About, and Bug Report.
- 5 menu themes: Midnight, Ocean, Purple, Crimson, and Emerald, with selectable accent colors.
- TV identity (User-Agent) presets: default **Cobalt 27 LTS** (`Cobalt/27.lts.30.1041523-gold`, `Starboard/18`), plus Samsung Cobalt 25, Cobalt, and Native Tizen.
- Tizen version auto-detection via `tizen.systeminfo` (`http://tizen.org/feature/platform.version`) applied to the spoofed User-Agent.
- Remote shortcuts: Yellow (menu), Green (SponsorBlock toggle), Blue (reload), `0` (Audio-Only mode).
- Multi-language UI: Indonesian, English, Malay, Spanish, Japanese, Arabic, Vietnamese, and Thai.
- Anti-idle prompt removal, Shorts hiding, performance/power-saving mode, in-app update checker, diagnostic log, and QR-based bug report / support screens.
- Build scripts (`build.sh`, `package.py`) producing an unsigned `.wgt`, with JavaScript minification via `terser --ecma 2020`, plus `README.md`, `README.id.md`, and `CHANGELOG.md`.
