# Installeren

<!-- languages:start -->
[[English|Installing]] · [[Deutsch|Installing-de]] · [[Español|Installing-es]] · [[Français|Installing-fr]] · [[Bahasa Indonesia|Installing-id]] · [[Italiano|Installing-it]] · **Nederlands** · [[Polski|Installing-pl]] · [[Português|Installing-pt]] · [[Kaszëbsczi|Installing-csb]] · [[العربية|Installing-ar]] · [[اردو|Installing-ur]] · [[हिन्दी|Installing-hi]] · [[日本語|Installing-ja]] · [[한국어|Installing-ko]] · [[简体中文|Installing-zh-CN]] · [[繁體中文|Installing-zh-TW]]
<!-- languages:end -->

mb3d-rs hoeft niet te worden geïnstalleerd: download het archief voor uw systeem van de
[nieuwste release](https://github.com/thr32423/mb3d-rs/releases/latest), pak het uit en start **Mandelbulb3D**.
De map is ingedeeld als een Mandelbulb3D-installatie, met de
formules en maps van MB3D en 80 voorbeeldparameterbestanden.

## Windows

1. Download `mb3d-rs-windows-x64.zip` en pak het uit (rechtsklik ▸ *Alles uitpakken*).
2. Start `Mandelbulb3D.exe` in de uitgepakte map.
3. Als Windows *Windows heeft uw pc beschermd* toont, klik dan op *Meer info* ▸ *Toch uitvoeren*.
   Het programma is niet ondertekend met een betaald certificaat; zie
   [Is het veilig om uit te voeren?](https://github.com/thr32423/mb3d-rs/blob/master/docs/i18n/README.nl.md#is-it-safe-to-run-check-it-yourself) in de README.

Om bij te werken pakt u de nieuwe versie uit over de oude map: uw instellingen en
History in die map blijven bewaard (zie *Waar uw bestanden staan* hieronder).

## macOS

1. Download `mb3d-rs-macos-arm64.tar.gz` (Apple silicon, M1 en nieuwer) of
   `mb3d-rs-macos-x64.tar.gz` (Intel) en pak het uit.
2. macOS blokkeert niet-ondertekende gedownloade programma's. Voer in de uitgepakte map eenmaal
   in Terminal uit: `xattr -dr com.apple.quarantine .`
3. Start **Mandelbulb3D**.

## Linux

Drie manieren, kies er een:

- **Het downloadscript** (werkt later ook bij): `curl -fsSL https://raw.githubusercontent.com/thr32423/mb3d-rs/master/download.sh | sh`
  zet het programma in `~/mb3d-rs`, voegt Mandelbulb3D toe aan het programmamenu en
  maakt de opdrachten `Mandelbulb3D` en `mb3d`. Voer het opnieuw uit om bij te werken;
  `sh ~/mb3d-rs/download.sh --uninstall` verwijdert het menu-item en de opdrachten.
- **Een pakket:** `sudo apt install ./mb3d-rs-linux-x64.deb` (Debian, Ubuntu, Mint) of
  `sudo dnf install ./mb3d-rs-linux-x64.rpm` (Fedora, RHEL, Rocky; openSUSE: `sudo zypper install`).
- **Het archief:** pak `mb3d-rs-linux-x64.tar.gz` uit en start `./Mandelbulb3D`.

De Linux-programma's draaien op distributies vanaf ongeveer 2018 (Ubuntu 18.04,
Debian 10, RHEL 8 en nieuwer).

## Waar uw bestanden staan

**Gedownloade archieven en het downloadscript** houden alles in de
map van het programma, zoals Mandelbulb3D dat doet: `Mandelbulb3D.ini`, de voorinstellingen,
`History`, `BigRenders`, `Meshes` en `ShaderCache`.

**Geïnstalleerde pakketten** (`.deb`, `.rpm`, een map waarin u niet kunt schrijven) gebruiken
in plaats daarvan uw gebruikersmappen:

| Wat | Linux | Windows |
|---|---|---|
| Instellingen en voorinstellingen | `~/.config/mb3d-rs` | `%APPDATA%\mb3d-rs` |
| History, Grote renders, meshes | `~/.local/share/mb3d-rs` | `%APPDATA%\mb3d-rs` |
| Shadercache, onvoltooide renders | `~/.cache/mb3d-rs` | `%LOCALAPPDATA%\mb3d-rs` |

**Uw eigen of nieuwere formules, maps en thema's** horen in `M3Formulas`,
`M3Maps` en `Themes` in `~/.local/share/mb3d-rs` (Windows
`%APPDATA%\mb3d-rs`), op welke manier u ook installeerde. Ze worden gebruikt naast de
meegeleverde bestanden en vervangen een meegeleverd bestand met dezelfde naam.

Verder: [Aan de slag](https://github.com/thr32423/mb3d-rs/blob/master/GETTING_STARTED.md).
