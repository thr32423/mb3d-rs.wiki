# Instalacja

<!-- languages:start -->
[[English|Installing]] · [[Deutsch|Installing-de]] · [[Español|Installing-es]] · [[Français|Installing-fr]] · [[Bahasa Indonesia|Installing-id]] · [[Italiano|Installing-it]] · [[Nederlands|Installing-nl]] · **Polski** · [[Português|Installing-pt]] · [[Kaszëbsczi|Installing-csb]] · [[العربية|Installing-ar]] · [[اردو|Installing-ur]] · [[हिन्दी|Installing-hi]] · [[日本語|Installing-ja]] · [[한국어|Installing-ko]] · [[简体中文|Installing-zh-CN]] · [[繁體中文|Installing-zh-TW]]
<!-- languages:end -->

mb3d-rs nie wymaga instalacji: pobierz archiwum dla swojego systemu z
[najnowszego wydania](https://github.com/thr32423/mb3d-rs/releases/latest), rozpakuj je i uruchom **Mandelbulb3D**.
Folder jest ułożony jak instalacja Mandelbulb3D, z formułami i mapami MB3D
oraz 80 przykładowymi plikami parametrów.

## Windows

1. Pobierz `mb3d-rs-windows-x64.zip` i rozpakuj go (prawy przycisk myszy ▸ *Wyodrębnij wszystkie*).
2. Uruchom `Mandelbulb3D.exe` w rozpakowanym folderze.
3. Jeśli Windows pokaże *System Windows ochronił ten komputer*, kliknij *Więcej informacji* ▸ *Uruchom mimo to*.
   Program nie jest podpisany płatnym certyfikatem; zob.
   [Czy uruchamianie jest bezpieczne?](https://github.com/thr32423/mb3d-rs/blob/master/docs/i18n/README.pl.md#is-it-safe-to-run-check-it-yourself) w README.

Aby zaktualizować, rozpakuj nową wersję na stary folder: Twoje ustawienia i
historia w tym folderze zostają (zob. *Gdzie są Twoje pliki* poniżej).

## macOS

1. Pobierz `mb3d-rs-macos-arm64.tar.gz` (Apple silicon, M1 i nowsze) lub
   `mb3d-rs-macos-x64.tar.gz` (Intel) i rozpakuj.
2. macOS blokuje niepodpisane pobrane programy. W rozpakowanym folderze uruchom raz
   w Terminalu: `xattr -dr com.apple.quarantine .`
3. Uruchom **Mandelbulb3D**.

## Linux

Trzy sposoby, wybierz jeden:

- **Skrypt pobierania** (później też aktualizuje): `curl -fsSL https://raw.githubusercontent.com/thr32423/mb3d-rs/master/download.sh | sh`
  umieszcza program w `~/mb3d-rs`, dodaje Mandelbulb3D do menu aplikacji oraz
  polecenia `Mandelbulb3D` i `mb3d`. Uruchom go ponownie, aby zaktualizować;
  `sh ~/mb3d-rs/download.sh --uninstall` usuwa pozycję menu i polecenia.
- **Pakiet:** `sudo apt install ./mb3d-rs-linux-x64.deb` (Debian, Ubuntu, Mint) lub
  `sudo dnf install ./mb3d-rs-linux-x64.rpm` (Fedora, RHEL, Rocky; openSUSE: `sudo zypper install`).
- **Archiwum:** rozpakuj `mb3d-rs-linux-x64.tar.gz` i uruchom `./Mandelbulb3D`.

Programy dla Linuksa działają na dystrybucjach mniej więcej od 2018 roku
(Ubuntu 18.04, Debian 10, RHEL 8 i nowsze).

## Gdzie są Twoje pliki

**Pobrane archiwa i skrypt pobierania** trzymają wszystko w folderze
programu, tak jak Mandelbulb3D: `Mandelbulb3D.ini`, presety,
`History`, `BigRenders`, `Meshes` i `ShaderCache`.

**Zainstalowane pakiety** (`.deb`, `.rpm`, folder, do którego nie możesz zapisywać)
używają zamiast tego Twoich folderów użytkownika:

| Co | Linux | Windows |
|---|---|---|
| Ustawienia i presety | `~/.config/mb3d-rs` | `%APPDATA%\mb3d-rs` |
| Historia, Duże rendery, siatki | `~/.local/share/mb3d-rs` | `%APPDATA%\mb3d-rs` |
| Pamięć podręczna shaderów, niedokończone rendery | `~/.cache/mb3d-rs` | `%LOCALAPPDATA%\mb3d-rs` |

**Własne lub nowsze formuły, mapy i motywy** trafiają do `M3Formulas`,
`M3Maps` i `Themes` w `~/.local/share/mb3d-rs` (Windows
`%APPDATA%\mb3d-rs`), niezależnie od sposobu instalacji. Są używane obok
dołączonych i zastępują dołączony plik o tej samej nazwie.

Dalej: [Pierwsze kroki](https://github.com/thr32423/mb3d-rs/blob/master/GETTING_STARTED.md) (po angielsku).
