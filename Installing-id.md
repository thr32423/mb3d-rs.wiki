# Instalasi

<!-- languages:start -->
[[English|Installing]] · [[Deutsch|Installing-de]] · [[Español|Installing-es]] · [[Français|Installing-fr]] · **Bahasa Indonesia** · [[Italiano|Installing-it]] · [[Nederlands|Installing-nl]] · [[Polski|Installing-pl]] · [[Português|Installing-pt]] · [[Kaszëbsczi|Installing-csb]] · [[العربية|Installing-ar]] · [[اردو|Installing-ur]] · [[हिन्दी|Installing-hi]] · [[日本語|Installing-ja]] · [[한국어|Installing-ko]] · [[简体中文|Installing-zh-CN]] · [[繁體中文|Installing-zh-TW]]
<!-- languages:end -->

mb3d-rs tidak perlu diinstal: unduh arsip untuk sistem Anda dari
[rilis terbaru](https://github.com/thr32423/mb3d-rs/releases/latest), ekstrak, lalu jalankan **Mandelbulb3D**.
Folder itu tersusun seperti instalasi Mandelbulb3D, dengan formula, map,
dan 80 contoh file parameter dari MB3D.

## Windows

1. Unduh `mb3d-rs-windows-x64.zip` dan ekstrak (klik kanan ▸ *Extract all*).
2. Jalankan `Mandelbulb3D.exe` di folder hasil ekstrak.
3. Jika Windows menampilkan *Windows protected your PC*, klik *More info* ▸ *Run anyway*.
   Program ini tidak ditandatangani dengan sertifikat berbayar; lihat
   [Apakah aman dijalankan?](https://github.com/thr32423/mb3d-rs/blob/master/docs/i18n/README.id.md#is-it-safe-to-run-check-it-yourself) di README.

Untuk memperbarui, ekstrak versi baru di atas folder lama: pengaturan dan
Riwayat Anda di folder itu tetap ada (lihat *Letak file Anda* di bawah).

## macOS

1. Unduh `mb3d-rs-macos-arm64.tar.gz` (Apple silicon, M1 dan yang lebih baru) atau
   `mb3d-rs-macos-x64.tar.gz` (Intel) dan ekstrak.
2. macOS memblokir program unduhan yang tidak ditandatangani. Di folder hasil ekstrak, jalankan sekali
   di Terminal: `xattr -dr com.apple.quarantine .`
3. Jalankan **Mandelbulb3D**.

## Linux

Tiga cara, pilih salah satu:

- **Skrip unduhan** (juga untuk memperbarui nanti): `curl -fsSL https://raw.githubusercontent.com/thr32423/mb3d-rs/master/download.sh | sh`
  menaruh program di `~/mb3d-rs`, menambahkan Mandelbulb3D ke menu aplikasi, serta
  perintah `Mandelbulb3D` dan `mb3d`. Jalankan lagi untuk memperbarui;
  `sh ~/mb3d-rs/download.sh --uninstall` menghapus entri menu dan perintah-perintah itu.
- **Paket:** `sudo apt install ./mb3d-rs-linux-x64.deb` (Debian, Ubuntu, Mint) atau
  `sudo dnf install ./mb3d-rs-linux-x64.rpm` (Fedora, RHEL, Rocky; openSUSE: `sudo zypper install`).
- **Arsip:** ekstrak `mb3d-rs-linux-x64.tar.gz` lalu jalankan `./Mandelbulb3D`.

Program Linux berjalan di distribusi kira-kira dari tahun 2018 ke atas (Ubuntu 18.04,
Debian 10, RHEL 8, dan yang lebih baru).

## Letak file Anda

**Arsip unduhan dan skrip unduhan** menyimpan semuanya di folder
program, seperti Mandelbulb3D: `Mandelbulb3D.ini`, preset,
`History`, `BigRenders`, `Meshes`, dan `ShaderCache`.

**Paket yang terpasang** (`.deb`, `.rpm`, folder yang tidak bisa Anda tulisi) memakai
folder pengguna Anda sebagai gantinya:

| Apa | Linux | Windows |
|---|---|---|
| Pengaturan dan preset | `~/.config/mb3d-rs` | `%APPDATA%\mb3d-rs` |
| Riwayat, Render besar, mesh | `~/.local/share/mb3d-rs` | `%APPDATA%\mb3d-rs` |
| Cache shader, render yang belum selesai | `~/.cache/mb3d-rs` | `%LOCALAPPDATA%\mb3d-rs` |

**Formula, map, dan tema buatan Anda sendiri atau yang lebih baru** masuk ke `M3Formulas`,
`M3Maps`, dan `Themes` di `~/.local/share/mb3d-rs` (Windows
`%APPDATA%\mb3d-rs`), apa pun cara instalasi Anda. Semuanya dipakai di samping
yang bawaan dan menggantikan file bawaan dengan nama yang sama.

Berikutnya: [Memulai](https://github.com/thr32423/mb3d-rs/blob/master/GETTING_STARTED.md).
