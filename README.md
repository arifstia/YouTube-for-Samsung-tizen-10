# YouTube for Samsung Tizen 10

[Bahasa Indonesia](README.id.md)

![Version](https://img.shields.io/badge/version-v1.0.1-red)
![Target](https://img.shields.io/badge/target-Samsung%20Tizen%209.0%2B%20%2F%2010.0-1428A0)
![Platform](https://img.shields.io/badge/platform-Tizen%20TV-blue)
![License](https://img.shields.io/badge/license-CC%20BY--NC%204.0-orange)

An ad-free YouTube TV modification package for **Samsung Tizen 9.0+ (9.0 & 10.0)**, built and tested on **Tizen 10.0 / Chromium 130** with a **Samsung `UA50UE100FKXXD`** (`KANTSU2E`, platform `2103.1`).

> **Free & non-commercial.** This app is distributed free of charge under **CC BY-NC 4.0**. Selling, rebranding for sale, or bundling it in a paid product is prohibited. Official source: `github.com/arifstia/YouTube-for-Samsung-tizen-10`.
>
> This is a personal, unofficial build. It is not affiliated with, endorsed by, or supported by YouTube or Samsung. Use it at your own risk and only on TVs you own.

## Features

- **Ad-free YouTube TV** — blocks requests to known ad hosts at the `fetch` / XHR layer, removes ad slots and banners, and cleans up cluttered UI elements such as shopping shelves, Super Thanks, and comments.
- **SponsorBlock** — fetches skip segments from `sponsor.ajay.app` and skips them automatically. Categories: `sponsor`, `selfpromo`, `interaction`, `intro`, `outro`, `preview`, `music_offtopic`, and `filler`.
- **5-band Audio DSP** — Web Audio equalizer with bands at 60 Hz, 250 Hz, 1 kHz, 4 kHz, and 12 kHz, plus bass, dialog enhancement, and compressor options. Presets: `off`, `music`, `movie`, `dialog`, `night`, and `custom`.
- **Karaoke lyrics** — synced and plain lyrics from LRCLIB rendered over the video, with adjustable text size and scroll speed.
- **10-tab TV menu** — Blocking, Playback, Karaoke, Appearance, Audio DSP, Shorts, System, Recycle Bin, About, and Bug Report. Opens with the **Yellow** remote button.
- **5 menu themes** — Midnight, Ocean, Purple, Crimson, and Emerald, each with a selectable accent color.
- **TV identity presets (User-Agent)** — default **Cobalt 27 LTS** (`Cobalt/27.lts.30.1041523-gold`, Starboard/18), with **Samsung Cobalt 25**, **Cobalt**, and **Native Tizen** options. The Tizen version written into the spoofed UA is auto-detected at launch via `tizen.systeminfo` (`http://tizen.org/feature/platform.version`).
- **SHA-256 integrity check** — `verifyIntegrity` in `loader.js` hashes `tv_user.js` and `index.html` with `crypto.subtle` and compares them to the hashes embedded at build time. If either file is modified, a warning banner is shown and the app is clearly marked as not an official release.
- **Remote shortcuts** — Yellow opens the mod menu, Green toggles SponsorBlock, Blue reloads the app, and `0` toggles Audio-Only mode.
- **Multi-language UI** — Indonesian, English, Malay, Spanish, Japanese, Arabic, Vietnamese, and Thai.
- **Google login QR fix** — the Google sign-in QR code (`ytlr-qr-code-renderer` / `qrCodeRenderer`) is no longer hidden by the Shopping filter, while ad QR codes (`ytlr-ad-qr-code-renderer` / `adQrCodeRenderer`) stay blocked.
- **Plus** — anti-idle prompt removal, Shorts hiding, performance/power-saving mode, and an in-app update checker.

## Compatibility

| Item | Value |
| --- | --- |
| Target OS | Samsung Tizen 9.0+ (`required_version="9.0"`) |
| Tested on | Tizen 10.0 / Chromium 130 |
| Tested TV | Samsung `UA50UE100FKXXD` (`KANTSU2E`, `2103.1`) |
| Default TV identity | Cobalt 27 LTS (`27.lts.30`, `Starboard/18`) |
| Version | `1.0.1` |
| Package ID | `YTModTz10A` |
| Application ID | `YTModTz10A.YouTubeModForTizen10` |
| Package format | `.wgt` (unsigned in releases) |
| License | CC BY-NC 4.0 (free, non-commercial) |

## Installation

The `.wgt` attached to the GitHub release is **unsigned**. A Samsung TV will not install it as-is; you must sign it with a Samsung certificate before installing.

1. Download `youtube-mod-for-tizen.wgt` from the [v1.0.1 release](https://github.com/arifstia/YouTube-for-Samsung-tizen-10/releases/tag/v1.0.1).
2. Sign the package using **Tizen Studio** (Certificate Manager + Package Manager) or **[Apps2Samsung](https://apps2samsung.com/)**:
   - With Tizen Studio: create or use a Samsung TV certificate, then sign `youtube-mod-for-tizen.wgt` with `tizen package -t wgt -s <certificate-profile> -- youtube-mod-for-tizen.wgt`.
   - With Apps2Samsung: sign the `.wgt` with your Samsung account, then install it to the TV over the same network.
   - Apps2Samsung official links: [Website](https://apps2samsung.com/) · [GitHub](https://github.com/Apps2Samsung/Apps2Samsung) · [Releases](https://github.com/Apps2Samsung/Apps2Samsung/releases).
3. Enable **Developer Mode** on the TV:
   - Open **Apps**, enter `12345` on the remote, turn **Developer Mode** ON, then reboot the TV.
   - Note the TV's IP address (Settings → General → Network → Network Status → IP Settings).
4. Install the signed `.wgt` using Tizen Studio / Apps2Samsung, or manually with the **Tizen CLI**:

```bash
# Connect to the TV over the network
sdb connect <TV_IP>

# Sign the downloaded package with your Samsung TV certificate profile
tizen package -t wgt -s <certificate-profile> -- youtube-mod-for-tizen.wgt

# Install the signed package (device id from `sdb devices` or `tizen device list`)
tizen install -n youtube-mod-for-tizen.wgt -t <device-id>
```

5. Launch **YouTube mod for tizen 10** from the TV's Apps screen.

## Build from source

Requirements: `bash`, Python 3, and optionally `terser` (for JavaScript minification).

```bash
git clone https://github.com/arifstia/YouTube-for-Samsung-tizen-10.git
cd YouTube-for-Samsung-tizen-10
./build.sh
```

`build.sh` copies `config.xml`, `icon.png`, `index.html`, `loader.js`, and `tv_user.js` into `dist/`, minifies `tv_user.js` with `terser --ecma 2020` (falling back to copying it unchanged if `terser` is not installed), computes the SHA-256 of `dist/tv_user.js` and `dist/index.html` and embeds them into `dist/loader.js` (replacing `__AUTO_TV_SHA256__` and `__AUTO_INDEX_SHA256__`), then minifies `loader.js` with `terser --ecma 2020` and packages the result into `youtube-mod-for-tizen-10.wgt` using `package.py`.

Check the JavaScript syntax without building:

```bash
node --check loader.js
node --check tv_user.js
```

> The `.wgt` produced by `build.sh` is unsigned. Sign it before installing on a TV.

## Integrity check

At startup, `loader.js` runs `verifyIntegrity()`, which computes the SHA-256 of `tv_user.js` and `index.html` using `crypto.subtle.digest` and compares the results with the hashes embedded in `loader.js`. If a file does not match (for example, because the package was modified or unpacked/repacked without rebuilding), a warning banner is shown for a few seconds stating that the app has been modified, is not an official release, and is free and must not be sold, before the app continues to launch.

Official checksums for release `v1.0.1`:

| File | SHA-256 |
| --- | --- |
| `youtube-mod-for-tizen.wgt` | `7771e2d32797c73b39c3d0a7c5883d1b814d5d5d53eff32a4a82121acd59fe1d` |
| `tv_user.js` (inside `.wgt`) | `e46717e59ff9ab617d25bdc8bf113a1fa84c8e3c86a4abac2ca529d14839955b` |
| `index.html` (inside `.wgt`) | `5f1bd3168dc61fcbf6a3286e43512f6e6aeff25a79d9e1fc343736a4a8290899` |

The check is a soft warning, not a hard block: it helps identify modified copies but does not prevent a modified app from running.

## License

This project is licensed under **Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)**. See the [LICENSE](LICENSE) file for the summary and <https://creativecommons.org/licenses/by-nc/4.0/legalcode> for the full legal text.

- **Free** — you may use and share it for personal, non-commercial purposes.
- **No resale** — you may not sell it, bundle it in a paid product, or use it commercially without written permission from the repository owner.
- **Attribution** — credit `arifstia` and link back to <https://github.com/arifstia/YouTube-for-Samsung-tizen-10>.

## Repository layout

| File | Purpose |
| --- | --- |
| `config.xml` | Tizen widget configuration (package metadata, privileges, metadata keys) |
| `index.html` | Loading screen and window shell |
| `loader.js` | ES5 bootstrap: sets the User-Agent, verifies file integrity, opens the YouTube TV window, injects `tv_user.js` |
| `tv_user.js` | Main TV user script: ad blocking, SponsorBlock, Audio DSP, karaoke, TV menu, translations |
| `assets/buy-me-a-coffee.jpg` | Support QR image shown in the menu |
| `icon.png` | Application icon |
| `build.sh` / `package.py` | Build, SHA-256 embedding, and `.wgt` packaging scripts |
| `README.md` / `README.id.md` | Documentation (English / Indonesian) |
| `CHANGELOG.md` | Release history |
| `LICENSE` | CC BY-NC 4.0 license notice |

## Troubleshooting

- **"This app has been modified" warning** — the installed `tv_user.js` or `index.html` does not match the hashes embedded in `loader.js`. Re-download the official release; do not use modified copies.
- **4K/HDR looks soft** — switch the TV identity preset in *System → TV Identity (User-Agent)* to **Native Tizen**. Changing the User-Agent requires closing and reopening the app.
- **No lyrics found** — karaoke uses the LRCLIB database; instrumental or obscure tracks may have no match.
- **Failed to install** — make sure the `.wgt` is signed with a Samsung certificate and that the TV is in Developer Mode.
- **Report a bug** — use the in-app *Bug Report & Ideas* tab or open an issue: <https://github.com/arifstia/YouTube-for-Samsung-tizen-10/issues/new>.

## Disclaimer

This project is provided for educational and personal, non-commercial use under CC BY-NC 4.0. It is not affiliated with YouTube or Samsung. All trademarks belong to their respective owners. You are responsible for complying with the terms of service of any platform you use.
