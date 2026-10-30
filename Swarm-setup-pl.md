# Konfiguracja roju

<!-- languages:start -->
[[English|Swarm-setup]] · [[Deutsch|Swarm-setup-de]] · [[Español|Swarm-setup-es]] · [[Français|Swarm-setup-fr]] · [[Bahasa Indonesia|Swarm-setup-id]] · [[Italiano|Swarm-setup-it]] · [[Nederlands|Swarm-setup-nl]] · **Polski** · [[Português|Swarm-setup-pt]] · [[Kaszëbsczi|Swarm-setup-csb]] · [[العربية|Swarm-setup-ar]] · [[اردو|Swarm-setup-ur]] · [[हिन्दी|Swarm-setup-hi]] · [[日本語|Swarm-setup-ja]] · [[한국어|Swarm-setup-ko]] · [[简体中文|Swarm-setup-zh-CN]] · [[繁體中文|Swarm-setup-zh-TW]]
<!-- languages:end -->

Kilka komputerów renderuje razem jeden obraz, animację lub zadanie wsadowe
przez wspólny folder. Program nie otwiera żadnego połączenia sieciowego:
dzieleniem zajmuje się folder. Przegląd w README:
[Renderowanie na kilku komputerach](https://github.com/thr32423/mb3d-rs/blob/master/docs/i18n/README.pl.md#rendering-on-several-computers-the-swarm).

## Krok po kroku

1. **Utwórz folder, do którego każdy komputer może zapisywać**: udział na
   NAS-ie, udział Windows, Samba lub NFS.
2. **W Linuksie zamontuj go jako folder**, na przykład
   `sudo mount -t cifs //192.168.0.10/Public /mnt/share -o username=me,uid=$(id -u),gid=$(id -g)`.
   Udział otwarty tylko w menedżerze plików (`smb://…`) nie jest folderem,
   którego program może użyć.
3. **Zainstaluj tę samą wersję mb3d-rs na każdym komputerze.** Komputer z
   inną wersją jest wyświetlany na liście, ale nie bierze udziału.
4. **Na każdym komputerze:** zakładka Narzędzia ▸ **Swarm**, wybierz wspólny
   folder (jego ścieżka może się różnić między komputerami), nadaj
   komputerowi nazwę i zaznacz **Udostępnij ten komputer**.
5. **Renderuj jak zwykle** na którymkolwiek z nich: Oblicz 3D, Duży render,
   Monte Carlo, Kreator animacji albo zadanie wsadowe. Wiersz stanu pokazuje
   udostępnianie, na przykład *Udostępnianie z kitchen-pc: rendery są dzielone między 2 komputery*.

## W wierszu poleceń

`mb3d swarm worker /mnt/share/mb3d-swarm --name kitchen-pc` na każdym
pomocniku, potem `mb3d big.m3p --tiles 4x3 --swarm /mnt/share/mb3d-swarm`
(albo `animate`, `batch`, `montecarlo` z `--swarm`). `mb3d swarm list FOLDER`
pokazuje, kto jest w roju i jak daleko są zadania.

## Jeśli to nie działa

- **Inne komputery pozostają bezczynne:** komputer, który udostępnia folder
  przez Sambę i sam z niego korzysta, pozwala innym trzymać starą listę
  jego zawartości. W `/etc/samba/smb.conf` ustaw `smb3 directory leases = no`
  w `[global]` oraz `oplocks = no`, `level2 oplocks = no` w sekcji udziału,
  zrestartuj Sambę (`sudo systemctl restart smb`) i ponownie zamontuj udział
  na pozostałych komputerach.
- **Komputer jest na liście, ale nic nie bierze:** sprawdź, czy działa na
  nim ta sama wersja.
- **Wolno:** kafelki są przesyłane jako pełne bufory obrazu (setki MB dla
  bardzo dużych obrazów); szybki udział pomaga.
