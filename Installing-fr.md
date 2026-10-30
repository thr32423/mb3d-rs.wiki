# Installation

<!-- languages:start -->
[[English|Installing]] · [[Deutsch|Installing-de]] · [[Español|Installing-es]] · **Français** · [[Bahasa Indonesia|Installing-id]] · [[Italiano|Installing-it]] · [[Nederlands|Installing-nl]] · [[Polski|Installing-pl]] · [[Português|Installing-pt]] · [[Kaszëbsczi|Installing-csb]] · [[العربية|Installing-ar]] · [[اردو|Installing-ur]] · [[हिन्दी|Installing-hi]] · [[日本語|Installing-ja]] · [[한국어|Installing-ko]] · [[简体中文|Installing-zh-CN]] · [[繁體中文|Installing-zh-TW]]
<!-- languages:end -->

mb3d-rs ne demande aucune installation : téléchargez l'archive pour votre
système depuis la [dernière version](https://github.com/thr32423/mb3d-rs/releases/latest), décompressez-la et lancez **Mandelbulb3D**.
Le dossier est organisé comme une installation de Mandelbulb3D, avec les
formules et les cartes de MB3D et 80 fichiers de paramètres d'exemple.

## Windows

1. Téléchargez `mb3d-rs-windows-x64.zip` et décompressez-le (clic droit ▸ *Extraire tout*).
2. Lancez `Mandelbulb3D.exe` dans le dossier décompressé.
3. Si Windows affiche *Windows a protégé votre ordinateur*, cliquez sur *Informations complémentaires* ▸ *Exécuter quand même*.
   Le programme n'est pas signé avec un certificat payant ; voir
   [Peut-on l'exécuter sans risque ?](https://github.com/thr32423/mb3d-rs/blob/master/docs/i18n/README.fr.md#is-it-safe-to-run-check-it-yourself) dans le README.

Pour mettre à jour, décompressez la nouvelle version par-dessus l'ancien
dossier : vos réglages et votre historique dans ce dossier restent (voir
*Où se trouvent vos fichiers* plus bas).

## macOS

1. Téléchargez `mb3d-rs-macos-arm64.tar.gz` (Apple silicon, M1 et suivants) ou
   `mb3d-rs-macos-x64.tar.gz` (Intel) et décompressez-le.
2. macOS bloque les programmes téléchargés non signés. Dans le dossier
   décompressé, lancez une fois dans le Terminal : `xattr -dr com.apple.quarantine .`
3. Lancez **Mandelbulb3D**.

## Linux

Trois façons, choisissez-en une :

- **Le script de téléchargement** (fait aussi les mises à jour plus tard) : `curl -fsSL https://raw.githubusercontent.com/thr32423/mb3d-rs/master/download.sh | sh`
  place le programme dans `~/mb3d-rs`, ajoute Mandelbulb3D au menu
  d'applications ainsi que les commandes `Mandelbulb3D` et `mb3d`. Relancez-le pour mettre à jour ;
  `sh ~/mb3d-rs/download.sh --uninstall` retire l'entrée de menu et les commandes.
- **Un paquet :** `sudo apt install ./mb3d-rs-linux-x64.deb` (Debian, Ubuntu, Mint) ou
  `sudo dnf install ./mb3d-rs-linux-x64.rpm` (Fedora, RHEL, Rocky ; openSUSE : `sudo zypper install`).
- **L'archive :** décompressez `mb3d-rs-linux-x64.tar.gz` et lancez `./Mandelbulb3D`.

Les programmes Linux fonctionnent sur les distributions à partir de 2018
environ (Ubuntu 18.04, Debian 10, RHEL 8 et plus récentes).

## Où se trouvent vos fichiers

**Les archives téléchargées et le script de téléchargement** gardent tout
dans le dossier du programme, comme le fait Mandelbulb3D : `Mandelbulb3D.ini`,
les préréglages, `History`, `BigRenders`, `Meshes` et `ShaderCache`.

**Les paquets installés** (`.deb`, `.rpm`, un dossier dans lequel vous ne
pouvez pas écrire) utilisent plutôt vos dossiers utilisateur :

| Quoi | Linux | Windows |
|---|---|---|
| Réglages et préréglages | `~/.config/mb3d-rs` | `%APPDATA%\mb3d-rs` |
| Historique, Grands rendus, maillages | `~/.local/share/mb3d-rs` | `%APPDATA%\mb3d-rs` |
| Cache des shaders, rendus inachevés | `~/.cache/mb3d-rs` | `%LOCALAPPDATA%\mb3d-rs` |

**Vos propres formules, cartes et thèmes, ou des versions plus récentes**,
vont dans `M3Formulas`, `M3Maps` et `Themes` dans `~/.local/share/mb3d-rs`
(Windows `%APPDATA%\mb3d-rs`), quelle que soit la façon dont vous avez
installé. Ils sont utilisés en plus de ceux qui sont fournis et remplacent un
fichier fourni de même nom.

Ensuite : [Premiers pas](https://github.com/thr32423/mb3d-rs/blob/master/GETTING_STARTED.md).
