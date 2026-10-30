# Installazione

<!-- languages:start -->
[[English|Installing]] · [[Deutsch|Installing-de]] · [[Español|Installing-es]] · [[Français|Installing-fr]] · [[Bahasa Indonesia|Installing-id]] · **Italiano** · [[Nederlands|Installing-nl]] · [[Polski|Installing-pl]] · [[Português|Installing-pt]] · [[Kaszëbsczi|Installing-csb]] · [[العربية|Installing-ar]] · [[اردو|Installing-ur]] · [[हिन्दी|Installing-hi]] · [[日本語|Installing-ja]] · [[한국어|Installing-ko]] · [[简体中文|Installing-zh-CN]] · [[繁體中文|Installing-zh-TW]]
<!-- languages:end -->

mb3d-rs non richiede installazione: scarica l'archivio per il tuo sistema
dall'[ultima versione](https://github.com/thr32423/mb3d-rs/releases/latest), estrailo e avvia **Mandelbulb3D**.
La cartella è organizzata come un'installazione di Mandelbulb3D, con le
formule e le mappe di MB3D e 80 file di parametri di esempio.

## Windows

1. Scarica `mb3d-rs-windows-x64.zip` ed estrailo (clic destro ▸ *Estrai tutto*).
2. Avvia `Mandelbulb3D.exe` nella cartella estratta.
3. Se Windows mostra *Windows ha protetto il PC*, clicca *Ulteriori informazioni* ▸ *Esegui comunque*.
   Il programma non è firmato con un certificato a pagamento; vedi
   [È sicuro da eseguire?](https://github.com/thr32423/mb3d-rs/blob/master/docs/i18n/README.it.md#is-it-safe-to-run-check-it-yourself) nel README.

Per aggiornare, estrai la nuova versione sopra la vecchia cartella: le tue
impostazioni e la History in quella cartella restano (vedi *Dove si trovano i tuoi file* più sotto).

## macOS

1. Scarica `mb3d-rs-macos-arm64.tar.gz` (Apple silicon, M1 e successivi) oppure
   `mb3d-rs-macos-x64.tar.gz` (Intel) ed estrailo.
2. macOS blocca i programmi scaricati non firmati. Nella cartella estratta, esegui una volta
   nel Terminale: `xattr -dr com.apple.quarantine .`
3. Avvia **Mandelbulb3D**.

## Linux

Tre modi, scegline uno:

- **Lo script di download** (aggiorna anche in seguito): `curl -fsSL https://raw.githubusercontent.com/thr32423/mb3d-rs/master/download.sh | sh`
  mette il programma in `~/mb3d-rs`, aggiunge Mandelbulb3D al menu delle applicazioni e
  i comandi `Mandelbulb3D` e `mb3d`. Eseguilo di nuovo per aggiornare;
  `sh ~/mb3d-rs/download.sh --uninstall` rimuove la voce di menu e i comandi.
- **Un pacchetto:** `sudo apt install ./mb3d-rs-linux-x64.deb` (Debian, Ubuntu, Mint) oppure
  `sudo dnf install ./mb3d-rs-linux-x64.rpm` (Fedora, RHEL, Rocky; openSUSE: `sudo zypper install`).
- **L'archivio:** estrai `mb3d-rs-linux-x64.tar.gz` e avvia `./Mandelbulb3D`.

I programmi per Linux funzionano sulle distribuzioni dal 2018 circa in poi (Ubuntu 18.04,
Debian 10, RHEL 8 e successive).

## Dove si trovano i tuoi file

**Gli archivi scaricati e lo script di download** tengono tutto nella
cartella del programma, come fa Mandelbulb3D: `Mandelbulb3D.ini`, i preset,
`History`, `BigRenders`, `Meshes` e `ShaderCache`.

**I pacchetti installati** (`.deb`, `.rpm`, una cartella in cui non puoi scrivere) usano
invece le tue cartelle utente:

| Cosa | Linux | Windows |
|---|---|---|
| Impostazioni e preset | `~/.config/mb3d-rs` | `%APPDATA%\mb3d-rs` |
| History, Render grandi, mesh | `~/.local/share/mb3d-rs` | `%APPDATA%\mb3d-rs` |
| Cache degli shader, render non terminati | `~/.cache/mb3d-rs` | `%LOCALAPPDATA%\mb3d-rs` |

**Formule, mappe e temi tuoi o più recenti** vanno in `M3Formulas`,
`M3Maps` e `Themes` dentro `~/.local/share/mb3d-rs` (su Windows
`%APPDATA%\mb3d-rs`), qualunque sia il modo in cui hai installato. Vengono usati oltre a
quelli forniti e sostituiscono un file fornito con lo stesso nome.

Prossimo passo: [Primi passi](https://github.com/thr32423/mb3d-rs/blob/master/GETTING_STARTED.md).
