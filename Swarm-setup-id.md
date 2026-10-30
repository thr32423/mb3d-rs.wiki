# Menyiapkan swarm

<!-- languages:start -->
[[English|Swarm-setup]] · [[Deutsch|Swarm-setup-de]] · [[Español|Swarm-setup-es]] · [[Français|Swarm-setup-fr]] · **Bahasa Indonesia** · [[Italiano|Swarm-setup-it]] · [[Nederlands|Swarm-setup-nl]] · [[Polski|Swarm-setup-pl]] · [[Português|Swarm-setup-pt]] · [[Kaszëbsczi|Swarm-setup-csb]] · [[العربية|Swarm-setup-ar]] · [[اردو|Swarm-setup-ur]] · [[हिन्दी|Swarm-setup-hi]] · [[日本語|Swarm-setup-ja]] · [[한국어|Swarm-setup-ko]] · [[简体中文|Swarm-setup-zh-CN]] · [[繁體中文|Swarm-setup-zh-TW]]
<!-- languages:end -->

Beberapa komputer merender satu gambar, animasi, atau batch bersama-sama
melalui folder bersama. Program tidak membuka koneksi jaringan: folder itulah
yang melakukan pembagian. Ikhtisarnya di README:
[Merender di beberapa komputer](https://github.com/thr32423/mb3d-rs/blob/master/docs/i18n/README.id.md#rendering-on-several-computers-the-swarm).

## Langkah demi langkah

1. **Buat folder yang bisa ditulisi setiap komputer**: share di NAS, share
   Windows, Samba, atau NFS.
2. **Di Linux, mount sebagai folder**, misalnya
   `sudo mount -t cifs //192.168.0.10/Public /mnt/share -o username=me,uid=$(id -u),gid=$(id -g)`.
   Share yang hanya dibuka di pengelola file (`smb://…`) bukanlah folder yang
   bisa dipakai program.
3. **Pasang versi mb3d-rs yang sama di setiap komputer.** Komputer dengan
   versi lain tercantum tetapi tidak ikut serta.
4. **Di setiap komputer:** tab Alat ▸ **Swarm**, pilih folder bersama (path-nya
   boleh berbeda di tiap komputer), beri nama komputer, lalu centang
   **Bagikan komputer ini**.
5. **Render seperti biasa** di komputer mana pun: Hitung 3D, Render besar, Monte Carlo,
   Pembuat animasi, atau batch. Baris status menunjukkan pembagiannya, misalnya
   *Berbagi dengan kitchen-pc: render dibagi di antara 2 komputer*.

## Di baris perintah

`mb3d swarm worker /mnt/share/mb3d-swarm --name kitchen-pc` di setiap komputer pembantu,
lalu `mb3d big.m3p --tiles 4x3 --swarm /mnt/share/mb3d-swarm` (atau
`animate`, `batch`, `montecarlo` dengan `--swarm`). `mb3d swarm list FOLDER`
menunjukkan siapa saja yang ikut dan sejauh mana tugas-tugasnya.

## Jika tidak berhasil

- **Komputer lain tetap menganggur:** komputer yang menyajikan folder dengan Samba
  dan memakainya sendiri membuat komputer lain menyimpan daftar isi yang lama. Di
  `/etc/samba/smb.conf` atur `smb3 directory leases = no` di `[global]` serta
  `oplocks = no`, `level2 oplocks = no` di bagian share, restart Samba
  (`sudo systemctl restart smb`) dan mount ulang share di komputer-komputer lain.
- **Sebuah komputer tercantum tetapi tidak mengambil apa pun:** periksa apakah komputer itu
  menjalankan versi yang sama.
- **Lambat:** tile dikirim sebagai buffer gambar penuh (ratusan MB untuk gambar
  yang sangat besar); share yang cepat membantu.
