# Instalação

<!-- languages:start -->
[[English|Installing]] · [[Deutsch|Installing-de]] · [[Español|Installing-es]] · [[Français|Installing-fr]] · [[Bahasa Indonesia|Installing-id]] · [[Italiano|Installing-it]] · [[Nederlands|Installing-nl]] · [[Polski|Installing-pl]] · **Português** · [[Kaszëbsczi|Installing-csb]] · [[العربية|Installing-ar]] · [[اردو|Installing-ur]] · [[हिन्दी|Installing-hi]] · [[日本語|Installing-ja]] · [[한국어|Installing-ko]] · [[简体中文|Installing-zh-CN]] · [[繁體中文|Installing-zh-TW]]
<!-- languages:end -->

O mb3d-rs não precisa de instalação: baixe o arquivo compactado para o seu sistema da
[versão mais recente](https://github.com/thr32423/mb3d-rs/releases/latest), descompacte-o e inicie o **Mandelbulb3D**.
A pasta é organizada como uma instalação do Mandelbulb3D, com as
fórmulas, os mapas e 80 arquivos de parâmetros de exemplo do MB3D.

## Windows

1. Baixe `mb3d-rs-windows-x64.zip` e descompacte-o (botão direito ▸ *Extrair tudo*).
2. Inicie `Mandelbulb3D.exe` na pasta descompactada.
3. Se o Windows mostrar *O Windows protegeu o computador*, clique em *Mais informações* ▸ *Executar assim mesmo*.
   O programa não é assinado com um certificado pago; veja
   [É seguro rodar?](https://github.com/thr32423/mb3d-rs/blob/master/docs/i18n/README.pt.md#is-it-safe-to-run-check-it-yourself) no README.

Para atualizar, descompacte a nova versão sobre a pasta antiga: as suas configurações e o
Histórico nessa pasta permanecem (veja *Onde ficam os seus arquivos* abaixo).

## macOS

1. Baixe `mb3d-rs-macos-arm64.tar.gz` (Apple Silicon, M1 e posteriores) ou
   `mb3d-rs-macos-x64.tar.gz` (Intel) e descompacte-o.
2. O macOS bloqueia programas baixados sem assinatura. Na pasta descompactada, rode uma vez
   no Terminal: `xattr -dr com.apple.quarantine .`
3. Inicie o **Mandelbulb3D**.

## Linux

Três formas, escolha uma:

- **O script de download** (também atualiza depois): `curl -fsSL https://raw.githubusercontent.com/thr32423/mb3d-rs/master/download.sh | sh`
  coloca o programa em `~/mb3d-rs`, adiciona o Mandelbulb3D ao menu de aplicativos e
  cria os comandos `Mandelbulb3D` e `mb3d`. Rode-o de novo para atualizar;
  `sh ~/mb3d-rs/download.sh --uninstall` remove o item do menu e os comandos.
- **Um pacote:** `sudo apt install ./mb3d-rs-linux-x64.deb` (Debian, Ubuntu, Mint) ou
  `sudo dnf install ./mb3d-rs-linux-x64.rpm` (Fedora, RHEL, Rocky; openSUSE: `sudo zypper install`).
- **O arquivo compactado:** descompacte `mb3d-rs-linux-x64.tar.gz` e inicie `./Mandelbulb3D`.

Os programas para Linux rodam em distribuições de cerca de 2018 em diante (Ubuntu 18.04,
Debian 10, RHEL 8 e mais novas).

## Onde ficam os seus arquivos

**Os arquivos compactados baixados e o script de download** guardam tudo na
pasta do programa, como faz o Mandelbulb3D: `Mandelbulb3D.ini`, as predefinições,
`History`, `BigRenders`, `Meshes` e `ShaderCache`.

**Os pacotes instalados** (`.deb`, `.rpm`, uma pasta em que você não pode gravar) usam
em vez disso as suas pastas de usuário:

| O quê | Linux | Windows |
|---|---|---|
| Configurações e predefinições | `~/.config/mb3d-rs` | `%APPDATA%\mb3d-rs` |
| Histórico, Renders grandes, malhas | `~/.local/share/mb3d-rs` | `%APPDATA%\mb3d-rs` |
| Cache de shaders, renders inacabados | `~/.cache/mb3d-rs` | `%LOCALAPPDATA%\mb3d-rs` |

**As suas próprias fórmulas, mapas e temas, ou versões mais novas deles,** vão em `M3Formulas`,
`M3Maps` e `Themes` em `~/.local/share/mb3d-rs` (Windows
`%APPDATA%\mb3d-rs`), qualquer que seja a forma de instalação. Eles são usados além dos
que vêm com o programa e substituem um arquivo incluído de mesmo nome.

A seguir: [Primeiros passos](https://github.com/thr32423/mb3d-rs/blob/master/GETTING_STARTED.md).
