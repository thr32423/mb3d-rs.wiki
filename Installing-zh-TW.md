# 安裝

<!-- languages:start -->
[[English|Installing]] · [[Deutsch|Installing-de]] · [[Español|Installing-es]] · [[Français|Installing-fr]] · [[Bahasa Indonesia|Installing-id]] · [[Italiano|Installing-it]] · [[Nederlands|Installing-nl]] · [[Polski|Installing-pl]] · [[Português|Installing-pt]] · [[Kaszëbsczi|Installing-csb]] · [[العربية|Installing-ar]] · [[اردو|Installing-ur]] · [[हिन्दी|Installing-hi]] · [[日本語|Installing-ja]] · [[한국어|Installing-ko]] · [[简体中文|Installing-zh-CN]] · **繁體中文**
<!-- languages:end -->

mb3d-rs 不需要安裝：從[最新版本](https://github.com/thr32423/mb3d-rs/releases/latest)下載適用於您系統的壓縮檔，解壓縮後啟動 **Mandelbulb3D** 即可。資料夾的配置就像 Mandelbulb3D 的安裝目錄，包含 MB3D 的公式、貼圖以及 80 個範例參數檔。

## Windows

1. 下載 `mb3d-rs-windows-x64.zip` 並解壓縮（按右鍵 ▸ *解壓縮全部*）。
2. 在解壓縮出來的資料夾中啟動 `Mandelbulb3D.exe`。
3. 如果 Windows 顯示 *Windows 已保護您的電腦*，請按*其他資訊* ▸ *仍要執行*。這個程式沒有使用付費憑證簽署；請參閱 README 中的
   [執行它安全嗎？](https://github.com/thr32423/mb3d-rs/blob/master/docs/i18n/README.zh-TW.md#is-it-safe-to-run-check-it-yourself)。

要更新時，把新版本解壓縮到舊資料夾上覆蓋即可：該資料夾中的設定和
History 都會保留（請參閱下方的*您的檔案放在哪裡*）。

## macOS

1. 下載 `mb3d-rs-macos-arm64.tar.gz`（Apple silicon，M1 及更新機型）或
   `mb3d-rs-macos-x64.tar.gz`（Intel）並解壓縮。
2. macOS 會封鎖未簽署的下載程式。請在解壓縮出來的資料夾中，用「終端機」執行一次：`xattr -dr com.apple.quarantine .`
3. 啟動 **Mandelbulb3D**。

## Linux

三種方式，任選一種：

- **下載指令碼**（之後也能用來更新）：`curl -fsSL https://raw.githubusercontent.com/thr32423/mb3d-rs/master/download.sh | sh`
  會把程式放在 `~/mb3d-rs`，把 Mandelbulb3D 加入應用程式選單，並建立
  `Mandelbulb3D` 與 `mb3d` 指令。再執行一次即可更新；
  `sh ~/mb3d-rs/download.sh --uninstall` 會移除選單項目和指令。
- **套件：**`sudo apt install ./mb3d-rs-linux-x64.deb`（Debian、Ubuntu、Mint）或
  `sudo dnf install ./mb3d-rs-linux-x64.rpm`（Fedora、RHEL、Rocky；openSUSE：`sudo zypper install`）。
- **壓縮檔：**解壓縮 `mb3d-rs-linux-x64.tar.gz` 並啟動 `./Mandelbulb3D`。

Linux 版程式可在約 2018 年以後的發行版上執行（Ubuntu 18.04、
Debian 10、RHEL 8 及更新版本）。

## 您的檔案放在哪裡

**下載的壓縮檔與下載指令碼**會把所有東西都放在程式資料夾中，與 Mandelbulb3D 相同：`Mandelbulb3D.ini`、預設組、
`History`、`BigRenders`、`Meshes` 與 `ShaderCache`。

**安裝的套件**（`.deb`、`.rpm`、您無法寫入的資料夾）則改用您的使用者資料夾：

| 內容 | Linux | Windows |
|---|---|---|
| 設定與預設組 | `~/.config/mb3d-rs` | `%APPDATA%\mb3d-rs` |
| History、大型渲染、網格 | `~/.local/share/mb3d-rs` | `%APPDATA%\mb3d-rs` |
| 著色器快取、未完成的渲染 | `~/.cache/mb3d-rs` | `%LOCALAPPDATA%\mb3d-rs` |

**您自己的或較新的公式、貼圖與主題**請放到 `~/.local/share/mb3d-rs` 中的 `M3Formulas`、
`M3Maps` 與 `Themes`（Windows 為
`%APPDATA%\mb3d-rs`），不論您以哪種方式安裝。它們會與隨附的檔案一併使用，並取代隨附的同名檔案。

下一步：[入門指南](https://github.com/thr32423/mb3d-rs/blob/master/GETTING_STARTED.md)。
