# Installing

<!-- languages:start -->
**English** · [[Deutsch|Installing-de]] · [[Español|Installing-es]] · [[Français|Installing-fr]] · [[Bahasa Indonesia|Installing-id]] · [[Italiano|Installing-it]] · [[Nederlands|Installing-nl]] · [[Polski|Installing-pl]] · [[Português|Installing-pt]] · [[Kaszëbsczi|Installing-csb]] · [[العربية|Installing-ar]] · [[اردو|Installing-ur]] · [[हिन्दी|Installing-hi]] · [[日本語|Installing-ja]] · [[한국어|Installing-ko]] · [[简体中文|Installing-zh-CN]] · [[繁體中文|Installing-zh-TW]]
<!-- languages:end -->

mb3d-rs needs no installation: download the archive for your system from the
[latest release](https://github.com/thr32423/mb3d-rs/releases/latest), unpack it and start **Mandelbulb3D**.
The folder is laid out like a Mandelbulb3D installation, with MB3D's
formulas, maps and 80 example parameter files.

## Windows

1. Download `mb3d-rs-windows-x64.zip` and unpack it (right click ▸ *Extract all*).
2. Start `Mandelbulb3D.exe` in the unpacked folder.
3. If Windows shows *Windows protected your PC*, click *More info* ▸ *Run anyway*.
   The program is not signed with a paid certificate; see
   [Is it safe to run?](https://github.com/thr32423/mb3d-rs#is-it-safe-to-run-check-it-yourself) in the README.

To update, unpack the new version over the old folder: your settings and
History in that folder stay (see *Where your files are* below).

## macOS

1. Download `mb3d-rs-macos-arm64.tar.gz` (Apple silicon, M1 and later) or
   `mb3d-rs-macos-x64.tar.gz` (Intel) and unpack it.
2. macOS blocks unsigned downloaded programs. In the unpacked folder, run once
   in Terminal: `xattr -dr com.apple.quarantine .`
3. Start **Mandelbulb3D**.

## Linux

Three ways, pick one:

- **The download script** (also updates later): `curl -fsSL https://raw.githubusercontent.com/thr32423/mb3d-rs/master/download.sh | sh`
  puts the program in `~/mb3d-rs`, adds Mandelbulb3D to the application menu and
  the `Mandelbulb3D` and `mb3d` commands. Run it again to update;
  `sh ~/mb3d-rs/download.sh --uninstall` removes the menu entry and commands.
- **A package:** `sudo apt install ./mb3d-rs-linux-x64.deb` (Debian, Ubuntu, Mint) or
  `sudo dnf install ./mb3d-rs-linux-x64.rpm` (Fedora, RHEL, Rocky; openSUSE: `sudo zypper install`).
- **The archive:** unpack `mb3d-rs-linux-x64.tar.gz` and start `./Mandelbulb3D`.

The Linux programs run on distributions from about 2018 on (Ubuntu 18.04,
Debian 10, RHEL 8 and newer).

## Where your files are

**Downloaded archives and the download script** keep everything in the
program's folder, as Mandelbulb3D does: `Mandelbulb3D.ini`, the presets,
`History`, `BigRenders`, `Meshes` and `ShaderCache`.

**Installed packages** (`.deb`, `.rpm`, a folder you cannot write to) use
your user folders instead:

| What | Linux | Windows |
|---|---|---|
| Settings and presets | `~/.config/mb3d-rs` | `%APPDATA%\mb3d-rs` |
| History, Big renders, meshes | `~/.local/share/mb3d-rs` | `%APPDATA%\mb3d-rs` |
| Shader cache, unfinished renders | `~/.cache/mb3d-rs` | `%LOCALAPPDATA%\mb3d-rs` |

**Your own or newer formulas, maps and themes** go into `M3Formulas`,
`M3Maps` and `Themes` in `~/.local/share/mb3d-rs` (Windows
`%APPDATA%\mb3d-rs`), whichever way you installed. They are used besides the
shipped ones and replace a shipped file of the same name.

Next: [Getting started](https://github.com/thr32423/mb3d-rs/blob/master/GETTING_STARTED.md).
