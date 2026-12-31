# YouTube for Samsung Tizen 10

[English](README.md)

![Versi](https://img.shields.io/badge/versi-v1.0.0-red)
![Target](https://img.shields.io/badge/target-Samsung%20Tizen%2010.0%20%2F%20Chromium%20130-1428A0)
![Platform](https://img.shields.io/badge/platform-Tizen%20TV-blue)
![Lisensi](https://img.shields.io/badge/lisensi-MIT-green)

Paket modifikasi YouTube TV tanpa iklan yang dibangun khusus untuk **Samsung Tizen 10.0 / Chromium 130**. Diuji pada **Samsung `UA50UE100FKXXD`** (`KANTSU2E`, platform `2103.1`, Tizen 10.0).

> Ini adalah build pribadi yang tidak resmi. Tidak berafiliasi dengan, tidak didukung oleh, dan tidak disponsori oleh YouTube maupun Samsung. Gunakan dengan risiko sendiri dan hanya pada TV milik Anda.

## Fitur

- **YouTube TV tanpa iklan** — memblokir permintaan ke host iklan yang dikenal di lapisan `fetch` / XHR, menghapus slot dan banner iklan, serta membersihkan elemen UI yang mengganggu seperti rak belanja, Super Thanks, dan komentar.
- **SponsorBlock** — mengambil segmen lewati dari `sponsor.ajay.app` dan melewatinya secara otomatis. Kategori: `sponsor`, `selfpromo`, `interaction`, `intro`, `outro`, `preview`, `music_offtopic`, dan `filler`.
- **Audio DSP 5-band** — ekualizer Web Audio dengan band 60 Hz, 250 Hz, 1 kHz, 4 kHz, dan 12 kHz, ditambah opsi bass, penguat dialog, dan kompresor. Preset: `off`, `music`, `movie`, `dialog`, `night`, dan `custom`.
- **Lirik Karaoke** — lirik tersinkron dan polos dari LRCLIB ditampilkan di atas video, dengan ukuran teks dan kecepatan gulir yang bisa diatur.
- **Menu TV 10 tab** — Pemblokiran, Pemutaran, Karaoke, Tampilan, Audio DSP, Shorts, Sistem, Recycle Bin, Tentang, dan Lapor Bug. Dibuka dengan tombol **Kuning** di remote.
- **5 tema menu** — Midnight, Ocean, Purple, Crimson, dan Emerald, masing-masing dengan pilihan warna aksen.
- **Preset identitas TV (User-Agent)** — default **Cobalt 27** (`Cobalt/27.lts.30.1041523-gold`, Starboard/18), dengan pilihan **Samsung Cobalt 25**, **Cobalt**, dan **Native Tizen**. Versi Tizen pada UA yang dipalsukan dideteksi otomatis lewat `tizen.systeminfo` (`http://tizen.org/feature/platform.version`).
- **Pintasan remote** — Kuning membuka menu mod, Hijau menyalakan/mematikan SponsorBlock, Biru memuat ulang aplikasi, dan `0` mengaktifkan mode Audio Only.
- **UI multibahasa** — Indonesia, Inggris, Melayu, Spanyol, Jepang, Arab, Vietnam, dan Thailand.
- **Lainnya** — penghapus prompt anti-idle, penyembunyi Shorts, mode performa/hemat daya, dan pemeriksa pembaruan di dalam aplikasi.

## Kompatibilitas

| Item | Nilai |
| --- | --- |
| OS target | Samsung Tizen 10.0 |
| Mesin | Chromium 130 |
| TV uji | Samsung `UA50UE100FKXXD` (`KANTSU2E`, `2103.1`) |
| Package ID | `YTModTz10A` |
| Application ID | `YTModTz10A.YouTubeModForTizen10` |
| Format paket | `.wgt` (unsigned di rilis) |

## Instalasi

File `.wgt` yang dilampirkan pada rilis GitHub **masih unsigned**. TV Samsung tidak akan memasangnya apa adanya; Anda perlu menandatanganinya dengan sertifikat Samsung terlebih dahulu.

1. Unduh `youtube-mod-for-tizen.wgt` dari [rilis v1.0.0](https://github.com/arifstia/YouTube-for-Samsung-tizen-10/releases/tag/v1.0.0).
2. Tandatangani paket menggunakan **Tizen Studio** (Certificate Manager + Package Manager) atau **[Apps2Samsung](https://apps2samsung.com/)**:
   - Dengan Tizen Studio: buat atau gunakan sertifikat TV Samsung, lalu tandatangani `youtube-mod-for-tizen.wgt` dengan `tizen package -t wgt -s <certificate-profile> -- youtube-mod-for-tizen.wgt`.
   - Dengan Apps2Samsung: tandatangani `.wgt` memakai akun Samsung Anda, lalu pasang ke TV melalui jaringan yang sama.
   - Tautan resmi Apps2Samsung: [Website](https://apps2samsung.com/) · [GitHub](https://github.com/Apps2Samsung/Apps2Samsung) · [Releases](https://github.com/Apps2Samsung/Apps2Samsung/releases).
3. Aktifkan **Developer Mode** di TV (Aplikasi → masukkan `12345` di remote → Developer Mode ON → reboot), hubungkan Tizen Studio / Apps2Samsung ke IP TV, lalu pasang `.wgt` yang sudah ditandatangani.
4. Jalankan **YouTube mod for tizen 10** dari layar Aplikasi TV.

## Build dari source

Kebutuhan: `bash`, Python 3, dan opsional `terser` (untuk minifikasi JavaScript).

```bash
git clone https://github.com/arifstia/YouTube-for-Samsung-tizen-10.git
cd YouTube-for-Samsung-tizen-10
./build.sh
```

`build.sh` menyalin `config.xml`, `icon.png`, `index.html`, `loader.js`, dan `tv_user.js` ke `dist/`, meminifikasi kedua file JS dengan `terser --ecma 2020` (atau menyalinnya tanpa minifikasi jika `terser` tidak terpasang), lalu mengemas hasilnya menjadi `youtube-mod-for-tizen-10.wgt` memakai `package.py`.

Periksa sintaks JavaScript tanpa build:

```bash
node --check loader.js
node --check tv_user.js
```

> File `.wgt` hasil `build.sh` masih unsigned. Tandatangani dulu sebelum dipasang di TV.

## Struktur repositori

| File | Fungsi |
| --- | --- |
| `config.xml` | Konfigurasi widget Tizen (metadata paket, privilege, metadata key) |
| `index.html` | Layar loading dan shell window |
| `loader.js` | Bootstrap ES5: mengatur User-Agent, membuka window YouTube TV, menyuntikkan `tv_user.js` |
| `tv_user.js` | User script TV utama: blokir iklan, SponsorBlock, Audio DSP, karaoke, menu TV, terjemahan |
| `assets/buy-me-a-coffee.jpg` | Gambar QR dukungan yang ditampilkan di menu |
| `icon.png` | Ikon aplikasi |
| `build.sh` / `package.py` | Skrip build dan pengemasan `.wgt` |
| `README.md` / `README.id.md` | Dokumentasi (Inggris / Indonesia) |
| `CHANGELOG.md` | Riwayat rilis |
| `LICENSE` | Lisensi MIT |

## Pemecahan masalah

- **4K/HDR terlihat kurang tajam** — ganti preset identitas TV di *Sistem → Identitas TV (User-Agent)* ke **Native Tizen**. Perubahan User-Agent perlu menutup dan membuka ulang aplikasi.
- **Lirik tidak ditemukan** — karaoke memakai basis data LRCLIB; lagu instrumental atau lagu yang jarang mungkin tidak punya data.
- **Gagal memasang** — pastikan `.wgt` ditandatangani dengan sertifikat Samsung dan TV dalam Developer Mode.
- **Lapor bug** — gunakan tab *Bug Report & Ideas* di aplikasi atau buka issue: <https://github.com/arifstia/YouTube-for-Samsung-tizen-10/issues/new>.

## Penafian

Proyek ini disediakan untuk keperluan edukasi dan pribadi. Tidak berafiliasi dengan YouTube maupun Samsung. Semua merek dagang adalah milik pemiliknya masing-masing. Anda bertanggung jawab mematuhi ketentuan layanan platform yang Anda gunakan.
