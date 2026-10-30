# Pemecahan masalah dan FAQ

<!-- languages:start -->
[[English|Troubleshooting-and-FAQ]] · [[Deutsch|Troubleshooting-and-FAQ-de]] · [[Español|Troubleshooting-and-FAQ-es]] · [[Français|Troubleshooting-and-FAQ-fr]] · **Bahasa Indonesia** · [[Italiano|Troubleshooting-and-FAQ-it]] · [[Nederlands|Troubleshooting-and-FAQ-nl]] · [[Polski|Troubleshooting-and-FAQ-pl]] · [[Português|Troubleshooting-and-FAQ-pt]] · [[Kaszëbsczi|Troubleshooting-and-FAQ-csb]] · [[العربية|Troubleshooting-and-FAQ-ar]] · [[اردو|Troubleshooting-and-FAQ-ur]] · [[हिन्दी|Troubleshooting-and-FAQ-hi]] · [[日本語|Troubleshooting-and-FAQ-ja]] · [[한국어|Troubleshooting-and-FAQ-ko]] · [[简体中文|Troubleshooting-and-FAQ-zh-CN]] · [[繁體中文|Troubleshooting-and-FAQ-zh-TW]]
<!-- languages:end -->

## Render pertama dengan formula baru terasa lambat

Shader kartu grafis untuk formula-formula itu dikompilasi pada render
pertama; baris status bertuliskan *shader dikompilasi* dengan sisa waktunya,
dan prosesor merender sementara itu. Render berikutnya dengan formula yang
sama langsung dimulai (driver menyimpan shader yang sudah dikompilasi).

## Windows menampilkan "Windows protected your PC"

Klik *More info* ▸ *Run anyway*. Program ini tidak ditandatangani dengan
sertifikat berbayar; cara memeriksanya sendiri ada di README:
[Apakah aman dijalankan?](https://github.com/thr32423/mb3d-rs/blob/master/docs/i18n/README.id.md#is-it-safe-to-run-check-it-yourself).

## macOS mengatakan program rusak atau tidak bisa dibuka

Jalankan `xattr -dr com.apple.quarantine .` sekali di folder hasil ekstrak (lihat
[[Instalasi|Installing-id]]).

## Gambarnya sedikit berbeda dari Mandelbulb3D

Strukturnya sama, tetapi tidak identik per bit: MB3D menghitung dengan presisi 80 bit,
program ini dengan 64 bit, dan kartu grafis dengan presisi tunggal (zoom
yang dalam beralih ke presisi ganda dengan sendirinya). Monte Carlo dan MutaGen memakai
bilangan acaknya sendiri.

## "Not calculated: … memory"

Gambar tidak muat di memori bebas. **Render besar** (tab Alat)
menghitungnya dalam tile yang disimpan satu per satu, tanpa menahan seluruh gambar,
juga di beberapa komputer.

## Mengubah pencahayaan terasa lambat / refleksi menghilang

Sejak 0.2.64 perubahan pencahayaan langsung terlihat dan refleksi kembali
dengan sendirinya setelah sesaat; lihat [[Alur kerja pencahayaan|Lighting-workflow-id]].

## Komputer di swarm tetap menganggur

Lihat [[Menyiapkan swarm|Swarm-setup-id]] ▸ *Jika tidak berhasil*.

## Di mana render yang belum selesai, pengaturan, dan formula saya?

Lihat [[Instalasi|Installing-id]] ▸ *Letak file Anda*.

## Hal lain

Cari di [issues](https://github.com/thr32423/mb3d-rs/issues) atau buka issue baru, dengan sistem Anda,
versi mb3d-rs (judul jendela), dan file parameter jika Anda bisa membagikannya.
