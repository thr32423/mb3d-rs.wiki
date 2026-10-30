# Instalacjô

<!-- languages:start -->
[[English|Installing]] · [[Deutsch|Installing-de]] · [[Español|Installing-es]] · [[Français|Installing-fr]] · [[Bahasa Indonesia|Installing-id]] · [[Italiano|Installing-it]] · [[Nederlands|Installing-nl]] · [[Polski|Installing-pl]] · [[Português|Installing-pt]] · **Kaszëbsczi** · [[العربية|Installing-ar]] · [[اردو|Installing-ur]] · [[हिन्दी|Installing-hi]] · [[日本語|Installing-ja]] · [[한국어|Installing-ko]] · [[简体中文|Installing-zh-CN]] · [[繁體中文|Installing-zh-TW]]
<!-- languages:end -->

mb3d-rs nie brëkùje instalacje: zladëjë archiwùm dlô swòjégò systemù z
[nôwnowszégò wëdaniô](https://github.com/thr32423/mb3d-rs/releases/latest), rozpakùjë gò ë zrëszë **Mandelbulb3D**.
Katalog je ùłożony jak instalacjô Mandelbulb3D, z fòrmùłama ë mapama
MB3D ë 80 przëkładowima lopkama parametrów.

## Windows

1. Zladëjë `mb3d-rs-windows-x64.zip` ë rozpakùjë gò (prawi klik ▸ *Extract all*).
2. Zrëszë `Mandelbulb3D.exe` w rozpakòwónym katalogù.
3. Jeżlë Windows pòkôże *Windows protected your PC*, klikni *More info* ▸ *Run anyway*.
   Programa nie je pòdpisónô płaconym certifikatã; òbaczë
   [Czë ji ùżëcé je bezpieczné?](https://github.com/thr32423/mb3d-rs/blob/master/docs/i18n/README.csb.md#is-it-safe-to-run-check-it-yourself) w README.

Żebë zaktualizowac, rozpakùjë nową wersjã na stôri katalog: twòje nastawë
ë History w tim katalogù òstôwają (òbaczë *Dze są twòje lopczi* niżi).

## macOS

1. Zladëjë `mb3d-rs-macos-arm64.tar.gz` (Apple silicon, M1 ë nowszé) abò
   `mb3d-rs-macos-x64.tar.gz` (Intel) ë rozpakùjë gò.
2. macOS blokùje niepòdpisóné zladowóné programë. W rozpakòwónym katalogù pùscë rôz
   w Terminalu: `xattr -dr com.apple.quarantine .`
3. Zrëszë **Mandelbulb3D**.

## Linux

Trzë spòsobë, wëbierzë jeden:

- **Skript zladënkù** (pózni téż aktualizëje): `curl -fsSL https://raw.githubusercontent.com/thr32423/mb3d-rs/master/download.sh | sh`
  kładze programã w `~/mb3d-rs`, dodôwô Mandelbulb3D do menu aplikacjów ë
  kòmandë `Mandelbulb3D` ë `mb3d`. Pùscë gò znowa, żebë zaktualizowac;
  `sh ~/mb3d-rs/download.sh --uninstall` rëmô zôpis z menu ë kòmandë.
- **Paczét:** `sudo apt install ./mb3d-rs-linux-x64.deb` (Debian, Ubuntu, Mint) abò
  `sudo dnf install ./mb3d-rs-linux-x64.rpm` (Fedora, RHEL, Rocky; openSUSE: `sudo zypper install`).
- **Archiwùm:** rozpakùjë `mb3d-rs-linux-x64.tar.gz` ë zrëszë `./Mandelbulb3D`.

Programë dlô Linuksa dzejają na distribucjach òd kòl 2018 rokù (Ubuntu 18.04,
Debian 10, RHEL 8 ë nowszé).

## Dze są twòje lopczi

**Zladowóné archiwa ë skript zladënkù** trzimają wszëtkò w katalogù
programë, tak jak Mandelbulb3D: `Mandelbulb3D.ini`, gòtowé nastawë,
`History`, `BigRenders`, `Meshes` ë `ShaderCache`.

**Zainstalowóné paczétë** (`.deb`, `.rpm`, katalog, do jaczégò nie mòżesz pisac)
brëkùją place tegò twòjich katalogów brëkòwnika:

| Co | Linux | Windows |
|---|---|---|
| Nastawë ë gòtowé nastawë | `~/.config/mb3d-rs` | `%APPDATA%\mb3d-rs` |
| History, Wiôldżé renderë, siatczi | `~/.local/share/mb3d-rs` | `%APPDATA%\mb3d-rs` |
| Pamiãc pòdrãcznô shaderów, nieskùńczoné renderë | `~/.cache/mb3d-rs` | `%LOCALAPPDATA%\mb3d-rs` |

**Twòje gwôsné abò nowszé fòrmùłë, mapë ë témë** jidą do `M3Formulas`,
`M3Maps` ë `Themes` w `~/.local/share/mb3d-rs` (Windows
`%APPDATA%\mb3d-rs`), wszëtkò jedno, jak je zainstalowóné. Są brëkòwóné òkróm
dostôwionëch ë zastãpiwają dostôwiony lopk z tim samim mionã.

Dali: [Pierszé krokë](https://github.com/thr32423/mb3d-rs/blob/master/GETTING_STARTED.md).
