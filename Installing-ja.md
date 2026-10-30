# インストール

<!-- languages:start -->
[[English|Installing]] · [[Deutsch|Installing-de]] · [[Español|Installing-es]] · [[Français|Installing-fr]] · [[Bahasa Indonesia|Installing-id]] · [[Italiano|Installing-it]] · [[Nederlands|Installing-nl]] · [[Polski|Installing-pl]] · [[Português|Installing-pt]] · [[Kaszëbsczi|Installing-csb]] · [[العربية|Installing-ar]] · [[اردو|Installing-ur]] · [[हिन्दी|Installing-hi]] · **日本語** · [[한국어|Installing-ko]] · [[简体中文|Installing-zh-CN]] · [[繁體中文|Installing-zh-TW]]
<!-- languages:end -->

mb3d-rs はインストール不要です。[最新リリース](https://github.com/thr32423/mb3d-rs/releases/latest)からお使いのシステム用のアーカイブをダウンロードし、展開して **Mandelbulb3D** を起動します。フォルダは Mandelbulb3D のインストールと同じ構成で、MB3D の数式、マップ、
80 個のサンプルパラメータファイルが入っています。

## Windows

1. `mb3d-rs-windows-x64.zip` をダウンロードして展開します（右クリック ▸ *すべて展開*）。
2. 展開したフォルダ内の `Mandelbulb3D.exe` を起動します。
3. Windows に *Windows によって PC が保護されました* と表示されたら、*詳細情報* ▸ *実行* をクリックします。このプログラムは有料の証明書で署名されていません。README の
   [実行しても安全？](https://github.com/thr32423/mb3d-rs/blob/master/docs/i18n/README.ja.md#is-it-safe-to-run-check-it-yourself) を参照してください。

更新するには、新しいバージョンを古いフォルダの上に展開します。そのフォルダにある設定と
History はそのまま残ります（下の *ファイルの保存場所* を参照）。

## macOS

1. `mb3d-rs-macos-arm64.tar.gz`（Apple silicon、M1 以降）または
   `mb3d-rs-macos-x64.tar.gz`（Intel）をダウンロードして展開します。
2. macOS は署名のないダウンロードしたプログラムをブロックします。展開したフォルダで、ターミナルから一度だけ次を実行します：`xattr -dr com.apple.quarantine .`
3. **Mandelbulb3D** を起動します。

## Linux

3 つの方法があります。どれか 1 つを選んでください。

- **ダウンロードスクリプト**（後の更新にも使えます）：`curl -fsSL https://raw.githubusercontent.com/thr32423/mb3d-rs/master/download.sh | sh`
  でプログラムを `~/mb3d-rs` に置き、Mandelbulb3D をアプリケーションメニューに追加し、
  `Mandelbulb3D` と `mb3d` コマンドを作ります。もう一度実行すると更新されます。
  `sh ~/mb3d-rs/download.sh --uninstall` でメニュー項目とコマンドを取り除きます。
- **パッケージ：** `sudo apt install ./mb3d-rs-linux-x64.deb`（Debian、Ubuntu、Mint）または
  `sudo dnf install ./mb3d-rs-linux-x64.rpm`（Fedora、RHEL、Rocky。openSUSE では `sudo zypper install`）。
- **アーカイブ：** `mb3d-rs-linux-x64.tar.gz` を展開して `./Mandelbulb3D` を起動します。

Linux 版のプログラムは、2018 年ごろ以降のディストリビューション（Ubuntu 18.04、
Debian 10、RHEL 8 以降）で動作します。

## ファイルの保存場所

**ダウンロードしたアーカイブとダウンロードスクリプト** では、Mandelbulb3D と同じくすべてをプログラムのフォルダに保存します：`Mandelbulb3D.ini`、プリセット、
`History`、`BigRenders`、`Meshes`、`ShaderCache`。

**インストールしたパッケージ**（`.deb`、`.rpm`、書き込めないフォルダ）では、代わりにユーザーフォルダを使います。

| 内容 | Linux | Windows |
|---|---|---|
| 設定とプリセット | `~/.config/mb3d-rs` | `%APPDATA%\mb3d-rs` |
| History、大判レンダリング、メッシュ | `~/.local/share/mb3d-rs` | `%APPDATA%\mb3d-rs` |
| シェーダーキャッシュ、未完了のレンダリング | `~/.cache/mb3d-rs` | `%LOCALAPPDATA%\mb3d-rs` |

**自作の数式や新しい数式、マップ、テーマ** は、どの方法でインストールした場合も、
`~/.local/share/mb3d-rs`（Windows では `%APPDATA%\mb3d-rs`）の `M3Formulas`、
`M3Maps`、`Themes` に置きます。これらは付属のものに加えて使われ、同じ名前の付属ファイルを置き換えます。

次へ：[はじめに](https://github.com/thr32423/mb3d-rs/blob/master/GETTING_STARTED.md)。
