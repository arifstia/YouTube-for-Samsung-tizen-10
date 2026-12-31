# YouTube for Samsung Tizen 10

[English](README.md)

![Versi](https://img.shields.io/badge/versi-v1.0.1-red)
![Target](https://img.shields.io/badge/target-Samsung%20Tizen%209.0%2B%20%2F%2010.0-1428A0)
![Platform](https://img.shields.io/badge/platform-Tizen%20TV-blue)
![Lisensi](https://img.shields.io/badge/lisensi-CC%20BY--NC%204.0-orange)

Paket modifikasi YouTube TV tanpa iklan untuk **Samsung Tizen 9.0+ (9.0 & 10.0)**, dibangun dan diuji pada **Tizen 10.0 / Chromium 130** dengan **Samsung `UA50UE100FKXXD`** (`KANTSU2E`, platform `2103.1`).

> **Gratis & non-komersial.** Aplikasi ini dibagikan gratis di bawah lisensi **CC BY-NC 4.0**. Memperjualbelikan, mengganti nama untuk dijual, atau membundelnya dalam produk berbayar dilarang. Sumber resmi: `github.com/arifstia/YouTube-for-Samsung-tizen-10`.
>
> Ini adalah build pribadi yang tidak resmi. Tidak berafiliasi dengan, tidak didukung oleh, dan tidak disponsori oleh YouTube maupun Samsung. Gunakan dengan risiko sendiri dan hanya pada TV milik Anda.

## Fitur

- **YouTube TV tanpa iklan** — memblokir permintaan ke host iklan yang dikenal di lapisan `fetch` / XHR, menghapus slot dan banner iklan, serta membersihkan elemen UI yang mengganggu seperti rak belanja, Super Thanks, dan komentar.
- **SponsorBlock** — mengambil segmen lewati dari `sponsor.ajay.app` dan melewatinya secara otomatis. Kategori: `sponsor`, `selfpromo`, `interaction`, `intro`, `outro`, `preview`, `music_offtopic`, dan `filler`.
- **Audio DSP 5-band** — ekualizer Web Audio dengan band 60 Hz, 250 Hz, 1 kHz, 4 kHz, dan 12 kHz, ditambah opsi bass, penguat dialog, dan kompresor. Preset: `off`, `music`, `movie`, `dialog`, `night`, dan `custom`.
- **Lirik Karaoke** — lirik tersinkron dan polos dari LRCLIB ditampilkan di atas video, dengan ukuran teks dan kecepatan gulir yang bisa diatur.
- **Menu TV 10 tab** — Pemblokiran, Pemutaran, Karaoke, Tampilan, Audio DSP, Shorts, Sistem, Recycle Bin, Tentang, dan Lapor Bug. Dibuka dengan tombol **Kuning** di remote.
- **5 tema menu** — Midnight, Ocean, Purple, Crimson, dan Emerald, masing-masing dengan pilihan warna aksen.
- **Preset identitas TV (User-Agent)** — default **Cobalt 27 LTS** (`Cobalt/27.lts.30.1041523-gold`, Starboard/18), dengan pilihan **Samsung Cobalt 25**, **Cobalt**, dan **Native Tizen**. Versi Tizen yang ditulis ke UA yang dipalsukan dideteksi otomatis saat aplikasi dibuka lewat `tizen.systeminfo` (`http://tizen.org/feature/platform.version`).
- **Cek integritas SHA-256** — `verifyIntegrity` di `loader.js` menghitung hash `tv_user.js` dan `index.html` dengan `crypto.subtle` lalu membandingkannya dengan hash yang ditanam saat build. Jika salah satu file dimodifikasi, banner peringatan ditampilkan dan aplikasi ditandai jelas sebagai bukan rilis resmi.
- **Pintasan remote** — Kuning membuka menu mod, Hijau menyalakan/mematikan SponsorBlock, Biru memuat ulang aplikasi, dan `0` mengaktifkan mode Audio Only.
- **UI multibahasa** — Indonesia, Inggris, Melayu, Spanyol, Jepang, Arab, Vietnam, dan Thailand.
- **Perbaikan QR login Google** — kode QR login Google (`ytlr-qr-code-renderer` / `qrCodeRenderer`) tidak lagi ikut tersembunyi oleh filter Shopping, sementara QR iklan (`ytlr-ad-qr-code-renderer` / `adQrCodeRenderer`) tetap diblokir.
- **Lainnya** — penghapus prompt anti-idle, penyembunyi Shorts, mode performa/hemat daya, dan pemeriksa pembaruan di dalam aplikasi.

## Kompatibilitas

| Item | Nilai |
| --- | --- |
| OS target | Samsung Tizen 9.0+ (`required_version="9.0"`) |
| Diuji pada | Tizen 10.0 / Chromium 130 |
| TV uji | Samsung `UA50UE100FKXXD` (`KANTSU2E`, `2103.1`) |
| Identitas TV default | Cobalt 27 LTS (`27.lts.30`, `Starboard/18`) |
| Versi | `1.0.1` |
| Package ID | `YTModTz10A` |
| Application ID | `YTModTz10A.YouTubeModForTizen10` |
| Format paket | `.wgt` (unsigned di rilis) |
| Lisensi | CC BY-NC 4.0 (gratis, non-komersial) |

## Instalasi

File `.wgt` yang dilampirkan pada rilis GitHub **masih unsigned**. TV Samsung tidak akan memasangnya apa adanya; Anda perlu menandatanganinya dengan sertifikat Samsung terlebih dahulu.

1. Unduh `youtube-mod-for-tizen.wgt` dari [rilis v1.0.1](https://github.com/arifstia/YouTube-for-Samsung-tizen-10/releases/tag/v1.0.1).
2. Tandatangani paket menggunakan **Tizen Studio** (Certificate Manager + Package Manager) atau **[Apps2Samsung](https://apps2samsung.com/)**:
   - Dengan Tizen Studio: buat atau gunakan sertifikat TV Samsung, lalu tandatangani `youtube-mod-for-tizen.wgt` dengan `tizen package -t wgt -s <certificate-profile> -- youtube-mod-for-tizen.wgt`.
   - Dengan Apps2Samsung: tandatangani `.wgt` memakai akun Samsung Anda, lalu pasang ke TV melalui jaringan yang sama.
   - Tautan resmi Apps2Samsung: [Website](https://apps2samsung.com/) · [GitHub](https://github.com/Apps2Samsung/Apps2Samsung) · [Releases](https://github.com/Apps2Samsung/Apps2Samsung/releases).
3. Aktifkan **Developer Mode** di TV:
   - Buka **Aplikasi**, masukkan `12345` di remote, nyalakan **Developer Mode**, lalu reboot TV.
   - Catat alamat IP TV (Pengaturan → Umum → Jaringan → Status Jaringan → Pengaturan IP).
4. Pasang `.wgt` yang sudah ditandatangani menggunakan Tizen Studio / Apps2Samsung, atau secara manual lewat **Tizen CLI**:

```bash
# Hubungkan ke TV lewat jaringan
sdb connect <TV_IP>

# Tandatangani paket yang sudah diunduh dengan profil sertifikat TV Samsung
tizen package -t wgt -s <certificate-profile> -- youtube-mod-for-tizen.wgt

# Pasang paket yang sudah ditandatangani (device id dari `sdb devices` atau `tizen device list`)
tizen install -n youtube-mod-for-tizen.wgt -t <device-id>
```

5. Jalankan **YouTube mod for tizen 10** dari layar Aplikasi TV.

## Build dari source

Kebutuhan: `bash`, Python 3, dan opsional `terser` (untuk minifikasi JavaScript).

```bash
git clone https://github.com/arifstia/YouTube-for-Samsung-tizen-10.git
cd YouTube-for-Samsung-tizen-10
./build.sh
```

`build.sh` menyalin `config.xml`, `icon.png`, `index.html`, `loader.js`, dan `tv_user.js` ke `dist/`, meminifikasi `tv_user.js` dengan `terser --ecma 2020` (atau menyalinnya tanpa minifikasi jika `terser` tidak terpasang), menghitung SHA-256 dari `dist/tv_user.js` dan `dist/index.html` lalu menanamkannya ke `dist/loader.js` (mengganti `__AUTO_TV_SHA256__` dan `__AUTO_INDEX_SHA256__`), kemudian meminifikasi `loader.js` dengan `terser --ecma 2020` dan mengemas hasilnya menjadi `youtube-mod-for-tizen-10.wgt` memakai `package.py`.

Periksa sintaks JavaScript tanpa build:

```bash
node --check loader.js
node --check tv_user.js
```

> File `.wgt` hasil `build.sh` masih unsigned. Tandatangani dulu sebelum dipasang di TV.

## Cek integritas

Saat aplikasi dibuka, `loader.js` menjalankan `verifyIntegrity()` yang menghitung SHA-256 dari `tv_user.js` dan `index.html` memakai `crypto.subtle.digest`, lalu membandingkannya dengan hash yang tertanam di `loader.js`. Jika salah satu file tidak cocok (misalnya karena paket dimodifikasi atau dibongkar-pasang tanpa build ulang), banner peringatan ditampilkan beberapa detik yang menyatakan aplikasi telah dimodifikasi, bukan rilis resmi, gratis, dan dilarang diperjualbelikan, sebelum aplikasi lanjut dibuka.

Checksum resmi untuk rilis `v1.0.1`:

| File | SHA-256 |
| --- | --- |
| `youtube-mod-for-tizen.wgt` | `7771e2d32797c73b39c3d0a7c5883d1b814d5d5d53eff32a4a82121acd59fe1d` |
| `tv_user.js` (di dalam `.wgt`) | `e46717e59ff9ab617d25bdc8bf113a1fa84c8e3c86a4abac2ca529d14839955b` |
| `index.html` (di dalam `.wgt`) | `5f1bd3168dc61fcbf6a3286e43512f6e6aeff25a79d9e1fc343736a4a8290899` |

Cek ini berupa peringatan lunak, bukan blokir keras: membantu mengenali salinan yang dimodifikasi, tetapi tidak mencegah aplikasi yang sudah diubah tetap berjalan.

## Lisensi

Proyek ini dilisensikan di bawah **Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)**. Lihat file [LICENSE](LICENSE) untuk ringkasan dan <https://creativecommons.org/licenses/by-nc/4.0/legalcode> untuk teks hukum lengkapnya.

- **Gratis** — boleh dipakai dan dibagikan untuk keperluan pribadi dan non-komersial.
- **Dilarang diperjualbelikan** — tidak boleh dijual, dibundel dalam produk berbayar, atau dipakai secara komersial tanpa izin tertulis dari pemilik repository.
- **Atribusi** — cantumkan `arifstia` dan tautkan kembali ke <https://github.com/arifstia/YouTube-for-Samsung-tizen-10>.

## Struktur repositori

| File | Fungsi |
| --- | --- |
| `config.xml` | Konfigurasi widget Tizen (metadata paket, privilege, metadata key) |
| `index.html` | Layar loading dan shell window |
| `loader.js` | Bootstrap ES5: mengatur User-Agent, memeriksa integritas file, membuka window YouTube TV, menyuntikkan `tv_user.js` |
| `tv_user.js` | User script TV utama: blokir iklan, SponsorBlock, Audio DSP, karaoke, menu TV, terjemahan |
| `assets/buy-me-a-coffee.jpg` | Gambar QR dukungan yang ditampilkan di menu |
| `icon.png` | Ikon aplikasi |
| `build.sh` / `package.py` | Skrip build, penanaman SHA-256, dan pengemasan `.wgt` |
| `README.md` / `README.id.md` | Dokumentasi (Inggris / Indonesia) |
| `CHANGELOG.md` | Riwayat rilis |
| `LICENSE` | Lisensi CC BY-NC 4.0 |

## Pemecahan masalah

- **Muncul peringatan "aplikasi telah dimodifikasi"** — `tv_user.js` atau `index.html` yang terpasang tidak cocok dengan hash di `loader.js`. Unduh ulang rilis resmi; jangan pakai salinan yang dimodifikasi.
- **4K/HDR terlihat kurang tajam** — ganti preset identitas TV di *Sistem → Identitas TV (User-Agent)* ke **Native Tizen**. Perubahan User-Agent perlu menutup dan membuka ulang aplikasi.
- **Lirik tidak ditemukan** — karaoke memakai basis data LRCLIB; lagu instrumental atau lagu yang jarang mungkin tidak punya data.
- **Gagal memasang** — pastikan `.wgt` ditandatangani dengan sertifikat Samsung dan TV dalam Developer Mode.
- **Lapor bug** — gunakan tab *Bug Report & Ideas* di aplikasi atau buka issue: <https://github.com/arifstia/YouTube-for-Samsung-tizen-10/issues/new>.

## Penafian

Proyek ini disediakan untuk keperluan edukasi dan pribadi yang non-komersial di bawah CC BY-NC 4.0. Tidak berafiliasi dengan YouTube maupun Samsung. Semua merek dagang adalah milik pemiliknya masing-masing. Anda bertanggung jawab mematuhi ketentuan layanan platform yang Anda gunakan.
