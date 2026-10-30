# Alur kerja pencahayaan

<!-- languages:start -->
[[English|Lighting-workflow]] · [[Deutsch|Lighting-workflow-de]] · [[Español|Lighting-workflow-es]] · [[Français|Lighting-workflow-fr]] · **Bahasa Indonesia** · [[Italiano|Lighting-workflow-it]] · [[Nederlands|Lighting-workflow-nl]] · [[Polski|Lighting-workflow-pl]] · [[Português|Lighting-workflow-pt]] · [[Kaszëbsczi|Lighting-workflow-csb]] · [[العربية|Lighting-workflow-ar]] · [[اردو|Lighting-workflow-ur]] · [[हिन्दी|Lighting-workflow-hi]] · [[日本語|Lighting-workflow-ja]] · [[한국어|Lighting-workflow-ko]] · [[简体中文|Lighting-workflow-zh-CN]] · [[繁體中文|Lighting-workflow-zh-TW]]
<!-- languages:end -->

Cara kerja yang baik: render gambar secara polos, lalu coba pencahayaannya,
dan tambahkan bagian-bagian yang lambat di akhir.

## 1. Render

Atur tampilan dan formulanya, lalu **Hitung 3D**. Jika bayangan keras,
ambient occlusion, atau refleksi diaktifkan, semua itu dihitung setelah
render utama; baris di samping bilah menunjukkan tahapnya dan sisa waktu
untuk seluruh gambar.

## 2. Coba cahayanya

Buka **Pencahayaan** dan ubah sesuatu; setiap perubahan langsung terlihat:

- **Warna, intensitas, spekular, difus:** langsung digambar ulang dengan
  bayangan keras seperti yang sudah dihitung.
- **Menggeser cahaya** (Sudut X cahaya / Sudut Y cahaya, atau cahaya posisional): gambar
  langsung berubah; bayangan dari cahaya itu untuk sementara tetap di tempat
  semula.
- **Refleksi dan depth of field** ditinggalkan selama Anda mengubah sesuatu.

Jika Anda membiarkan pencahayaan selama satu setengah detik, program
menambahkan lagi refleksi dan depth of field serta menghitung ulang bayangan
dari cahaya yang Anda geser. Baris itu memberi tahu apa yang menyusul
(*reflections next*, *shadows next*) dan apa yang sedang berjalan
(*adding reflections*, *redoing shadows*). Perubahan baru menghentikannya,
sehingga slider selalu merespons.

## 3. Pascaproses

Jendela **Pascaproses** menghitung bayangan keras (pilih cahayanya dengan
*HS*), ambient occlusion, refleksi, dan depth of field secara eksplisit,
juga untuk sebagian area yang dipilih saja.

## 4. Simpan

Simpan setelah baris di samping bilah kosong lagi: saat itu refleksi dan
bayangan sudah ada di gambar. *Simpan gbr* menyimpan gambar; *Simpan m3i*
menyimpan seluruh hasilnya, sehingga Anda bisa mengubah pencahayaan lagi
nanti.

## Render yang dihentikan

Render yang Anda hentikan (setelah 10 detik pertamanya) tetap disimpan.
Anda boleh mengubah pencahayaan sementara itu: **Hitung 3D** berikutnya
untuk gambar yang sama bertanya apakah akan melanjutkannya, dan render
berlanjut dari tempatnya berhenti. Lihat
[render yang belum selesai](https://github.com/thr32423/mb3d-rs/blob/master/docs/i18n/README.id.md#good-to-know-1) di README.
