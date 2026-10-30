# Installation

<!-- languages:start -->
[[English|Installing]] · **Deutsch** · [[Español|Installing-es]] · [[Français|Installing-fr]] · [[Bahasa Indonesia|Installing-id]] · [[Italiano|Installing-it]] · [[Nederlands|Installing-nl]] · [[Polski|Installing-pl]] · [[Português|Installing-pt]] · [[Kaszëbsczi|Installing-csb]] · [[العربية|Installing-ar]] · [[اردو|Installing-ur]] · [[हिन्दी|Installing-hi]] · [[日本語|Installing-ja]] · [[한국어|Installing-ko]] · [[简体中文|Installing-zh-CN]] · [[繁體中文|Installing-zh-TW]]
<!-- languages:end -->

mb3d-rs braucht keine Installation: Laden Sie das Archiv für Ihr System aus der
[neuesten Version](https://github.com/thr32423/mb3d-rs/releases/latest) herunter, entpacken Sie es und starten Sie **Mandelbulb3D**.
Der Ordner ist aufgebaut wie eine Mandelbulb3D-Installation, mit den Formeln
und Maps von MB3D und 80 Beispiel-Parameterdateien.

## Windows

1. Laden Sie `mb3d-rs-windows-x64.zip` herunter und entpacken Sie es (Rechtsklick ▸ *Alle extrahieren*).
2. Starten Sie `Mandelbulb3D.exe` im entpackten Ordner.
3. Wenn Windows *Der Computer wurde durch Windows geschützt* anzeigt, klicken Sie auf *Weitere Informationen* ▸ *Trotzdem ausführen*.
   Das Programm ist nicht mit einem kostenpflichtigen Zertifikat signiert; siehe
   [Ist es sicher?](https://github.com/thr32423/mb3d-rs/blob/master/docs/i18n/README.de.md#is-it-safe-to-run-check-it-yourself) im README.

Zum Aktualisieren entpacken Sie die neue Version über den alten Ordner: Ihre
Einstellungen und die History in diesem Ordner bleiben erhalten (siehe *Wo Ihre Dateien liegen* unten).

## macOS

1. Laden Sie `mb3d-rs-macos-arm64.tar.gz` (Apple Silicon, M1 und neuer) oder
   `mb3d-rs-macos-x64.tar.gz` (Intel) herunter und entpacken Sie es.
2. macOS blockiert unsignierte heruntergeladene Programme. Führen Sie im
   entpackten Ordner einmal im Terminal aus: `xattr -dr com.apple.quarantine .`
3. Starten Sie **Mandelbulb3D**.

## Linux

Drei Wege, wählen Sie einen:

- **Das Download-Skript** (aktualisiert auch später): `curl -fsSL https://raw.githubusercontent.com/thr32423/mb3d-rs/master/download.sh | sh`
  legt das Programm in `~/mb3d-rs` ab, fügt Mandelbulb3D dem Anwendungsmenü hinzu und
  richtet die Befehle `Mandelbulb3D` und `mb3d` ein. Führen Sie es zum Aktualisieren erneut aus;
  `sh ~/mb3d-rs/download.sh --uninstall` entfernt den Menüeintrag und die Befehle.
- **Ein Paket:** `sudo apt install ./mb3d-rs-linux-x64.deb` (Debian, Ubuntu, Mint) oder
  `sudo dnf install ./mb3d-rs-linux-x64.rpm` (Fedora, RHEL, Rocky; openSUSE: `sudo zypper install`).
- **Das Archiv:** entpacken Sie `mb3d-rs-linux-x64.tar.gz` und starten Sie `./Mandelbulb3D`.

Die Linux-Programme laufen auf Distributionen ab etwa 2018 (Ubuntu 18.04,
Debian 10, RHEL 8 und neuer).

## Wo Ihre Dateien liegen

**Heruntergeladene Archive und das Download-Skript** behalten alles im
Ordner des Programms, wie Mandelbulb3D es tut: `Mandelbulb3D.ini`, die Vorgaben,
`History`, `BigRenders`, `Meshes` und `ShaderCache`.

**Installierte Pakete** (`.deb`, `.rpm`, ein Ordner, in den Sie nicht schreiben können) verwenden
stattdessen Ihre Benutzerordner:

| Was | Linux | Windows |
|---|---|---|
| Einstellungen und Vorgaben | `~/.config/mb3d-rs` | `%APPDATA%\mb3d-rs` |
| History, große Renderings, Meshes | `~/.local/share/mb3d-rs` | `%APPDATA%\mb3d-rs` |
| Shader-Cache, unfertige Renderings | `~/.cache/mb3d-rs` | `%LOCALAPPDATA%\mb3d-rs` |

**Eigene oder neuere Formeln, Maps und Designs** kommen nach `M3Formulas`,
`M3Maps` und `Themes` in `~/.local/share/mb3d-rs` (Windows
`%APPDATA%\mb3d-rs`), gleich, wie Sie installiert haben. Sie werden neben den
mitgelieferten verwendet und ersetzen eine mitgelieferte Datei gleichen Namens.

Weiter: [Erste Schritte](https://github.com/thr32423/mb3d-rs/blob/master/GETTING_STARTED.md).
