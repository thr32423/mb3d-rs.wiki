# Nastôw roju

<!-- languages:start -->
[[English|Swarm-setup]] · [[Deutsch|Swarm-setup-de]] · [[Español|Swarm-setup-es]] · [[Français|Swarm-setup-fr]] · [[Bahasa Indonesia|Swarm-setup-id]] · [[Italiano|Swarm-setup-it]] · [[Nederlands|Swarm-setup-nl]] · [[Polski|Swarm-setup-pl]] · [[Português|Swarm-setup-pt]] · **Kaszëbsczi** · [[العربية|Swarm-setup-ar]] · [[اردو|Swarm-setup-ur]] · [[हिन्दी|Swarm-setup-hi]] · [[日本語|Swarm-setup-ja]] · [[한국어|Swarm-setup-ko]] · [[简体中文|Swarm-setup-zh-CN]] · [[繁體中文|Swarm-setup-zh-TW]]
<!-- languages:end -->

Czile kòmpùtrów renderëje wespół jeden òbrôzk, animacjã abò seriã przez
dzelony katalog. Programa nie òtmikô niżódnégò sécowégò pòłączeniô:
dzelenié robi katalog. Przezérk w README:
[Renderowanié na wielu kòmpùtrach](https://github.com/thr32423/mb3d-rs/blob/master/docs/i18n/README.csb.md#rendering-on-several-computers-the-swarm).

## Krok pò krokù

1. **Zrobi katalog, do jaczégò kòżdi kòmpùtr mòże pisac**: ùdostãpnienié
   na NAS-u, ùdostãpnienié Windowsa, Samba abò NFS.
2. **Na Linuksu zamòntëjë gò jakno katalog**, na przëkłôd
   `sudo mount -t cifs //192.168.0.10/Public /mnt/share -o username=me,uid=$(id -u),gid=$(id -g)`.
   Ùdostãpnienié òtemkłé leno w menedżerze lopków (`smb://…`) nie je
   katalogã, jaczi programa mòże brëkòwac.
3. **Zainstalëjë tã samą wersjã mb3d-rs na kòżdim kòmpùtrze.** Kòmpùtr z
   jinszą wersją je wëpisóny, ale nie bierze ùdzélu.
4. **Na kòżdim kòmpùtrze:** karta Nôrzãdła ▸ **Rój**, wëbierzë dzelony
   katalog (jegò stegna mòże bëc jinszô na kòżdim kòmpùtrze), daj
   kòmpùtrowi miono ë zaznaczë **Dzelë nen kòmpùtr**.
5. **Renderëjë jak zwëczajno** na jaczim lubòsc z nich: Rechùj 3D,
   Wiôldżi render, Monte Carlo, Twòrzenié animacje abò seriô. Linijka
   stanu pòkazëje dzelenié, na przëkłôd *Dzelenié z kitchen-pc: renderë
   są dzeloné midzë 2 kòmpùtrë*.

## W rédce pòlétów

`mb3d swarm worker /mnt/share/mb3d-swarm --name kitchen-pc` na kòżdim
pòmòcniku, pòtemù `mb3d big.m3p --tiles 4x3 --swarm /mnt/share/mb3d-swarm` (abò
`animate`, `batch`, `montecarlo` z `--swarm`). `mb3d swarm list FOLDER`
pòkazëje, chto je w roju ë jak dalekò są robòtë.

## Czej to nie dzejô

- **Jinszé kòmpùtrë stoją bez robòtë:** kòmpùtr, jaczi ùdostãpniwô
  katalog przez Sambã ë sóm gò brëkùje, pòzwôlô jinszim trzëmac stôrą
  lëstã. W `/etc/samba/smb.conf` nastôw `smb3 directory leases = no` w
  `[global]` ë `oplocks = no`, `level2 oplocks = no` w ùdostãpnienim,
  zrëszë Sambã znowa (`sudo systemctl restart smb`) ë zamòntëjë
  ùdostãpnienié znowa na jinszich.
- **Kòmpùtr je wëpisóny, ale nick nie bierze:** sprawdzë, czë mô tã samą
  wersjã.
- **Pòwòlno:** kachle jidą jakno pôłné bùforë òbrôzka (setczi MB dlô
  baro wiôldżich òbrôzków); chùtczi ùdostãpnienié pòmôgô.
