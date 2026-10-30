# 安装

<!-- languages:start -->
[[English|Installing]] · [[Deutsch|Installing-de]] · [[Español|Installing-es]] · [[Français|Installing-fr]] · [[Bahasa Indonesia|Installing-id]] · [[Italiano|Installing-it]] · [[Nederlands|Installing-nl]] · [[Polski|Installing-pl]] · [[Português|Installing-pt]] · [[Kaszëbsczi|Installing-csb]] · [[العربية|Installing-ar]] · [[اردو|Installing-ur]] · [[हिन्दी|Installing-hi]] · [[日本語|Installing-ja]] · [[한국어|Installing-ko]] · **简体中文** · [[繁體中文|Installing-zh-TW]]
<!-- languages:end -->

mb3d-rs 无需安装：从
[最新版本](https://github.com/thr32423/mb3d-rs/releases/latest)下载适合您系统的压缩包，解压后启动 **Mandelbulb3D**。文件夹的结构与 Mandelbulb3D 的安装目录相同，带有 MB3D 的公式、贴图和 80 个示例参数文件。

## Windows

1. 下载 `mb3d-rs-windows-x64.zip` 并解压（右键单击 ▸ *全部解压缩*（*Extract all*））。
2. 启动解压出的文件夹中的 `Mandelbulb3D.exe`。
3. 如果 Windows 显示 *Windows 已保护你的电脑*（*Windows protected your PC*），请点击*更多信息*（*More info*）▸ *仍要运行*（*Run anyway*）。本程序没有用付费证书签名；参见 README 中的
   [运行它安全吗？](https://github.com/thr32423/mb3d-rs/blob/master/docs/i18n/README.zh-CN.md#is-it-safe-to-run-check-it-yourself)。

更新时，把新版本解压到旧文件夹上覆盖即可：该文件夹中您的设置和
History 都会保留（参见下文的*您的文件在哪里*）。

## macOS

1. 下载 `mb3d-rs-macos-arm64.tar.gz`（Apple 芯片，M1 及更新）或
   `mb3d-rs-macos-x64.tar.gz`（Intel）并解压。
2. macOS 会阻止未签名的下载程序。在解压出的文件夹中，在终端里运行一次：`xattr -dr com.apple.quarantine .`
3. 启动 **Mandelbulb3D**。

## Linux

三种方式，任选其一：

- **下载脚本**（以后也可用来更新）：`curl -fsSL https://raw.githubusercontent.com/thr32423/mb3d-rs/master/download.sh | sh`
  会把程序放到 `~/mb3d-rs`，把 Mandelbulb3D 添加到应用程序菜单，并创建
  `Mandelbulb3D` 和 `mb3d` 命令。再次运行即可更新；
  `sh ~/mb3d-rs/download.sh --uninstall` 会移除菜单项和命令。
- **软件包：** `sudo apt install ./mb3d-rs-linux-x64.deb`（Debian、Ubuntu、Mint）或
  `sudo dnf install ./mb3d-rs-linux-x64.rpm`（Fedora、RHEL、Rocky；openSUSE：`sudo zypper install`）。
- **压缩包：** 解压 `mb3d-rs-linux-x64.tar.gz` 并启动 `./Mandelbulb3D`。

Linux 版程序可在约 2018 年以后的发行版上运行（Ubuntu 18.04、
Debian 10、RHEL 8 及更新版本）。

## 您的文件在哪里

**下载的压缩包和下载脚本**把所有内容都保存在程序文件夹中，与 Mandelbulb3D 一样：`Mandelbulb3D.ini`、预设、
`History`、`BigRenders`、`Meshes` 和 `ShaderCache`。

**安装的软件包**（`.deb`、`.rpm`、您无法写入的文件夹）则改用您的用户文件夹：

| 内容 | Linux | Windows |
|---|---|---|
| 设置和预设 | `~/.config/mb3d-rs` | `%APPDATA%\mb3d-rs` |
| History、大图渲染、网格 | `~/.local/share/mb3d-rs` | `%APPDATA%\mb3d-rs` |
| 着色器缓存、未完成的渲染 | `~/.cache/mb3d-rs` | `%LOCALAPPDATA%\mb3d-rs` |

**您自己的或较新的公式、贴图和主题**放在 `~/.local/share/mb3d-rs`（Windows
上为 `%APPDATA%\mb3d-rs`）中的 `M3Formulas`、
`M3Maps` 和 `Themes` 里，无论您用哪种方式安装。它们会与自带的那些一起使用，并替换同名的自带文件。

下一步：[入门指南](https://github.com/thr32423/mb3d-rs/blob/master/GETTING_STARTED.md)。
