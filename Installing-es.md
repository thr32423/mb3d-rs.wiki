# Instalación

<!-- languages:start -->
[[English|Installing]] · [[Deutsch|Installing-de]] · **Español** · [[Français|Installing-fr]] · [[Bahasa Indonesia|Installing-id]] · [[Italiano|Installing-it]] · [[Nederlands|Installing-nl]] · [[Polski|Installing-pl]] · [[Português|Installing-pt]] · [[Kaszëbsczi|Installing-csb]] · [[العربية|Installing-ar]] · [[اردو|Installing-ur]] · [[हिन्दी|Installing-hi]] · [[日本語|Installing-ja]] · [[한국어|Installing-ko]] · [[简体中文|Installing-zh-CN]] · [[繁體中文|Installing-zh-TW]]
<!-- languages:end -->

mb3d-rs no necesita instalación: descargue el archivo comprimido para su sistema de la
[última versión](https://github.com/thr32423/mb3d-rs/releases/latest), descomprímalo e inicie **Mandelbulb3D**.
La carpeta está organizada como una instalación de Mandelbulb3D, con las
fórmulas y los mapas de MB3D y 80 archivos de parámetros de ejemplo.

## Windows

1. Descargue `mb3d-rs-windows-x64.zip` y descomprímalo (clic derecho ▸ *Extraer todo*).
2. Inicie `Mandelbulb3D.exe` en la carpeta descomprimida.
3. Si Windows muestra *Windows protegió su PC*, pulse *Más información* ▸ *Ejecutar de todas formas*.
   El programa no está firmado con un certificado de pago; véase
   [¿Es seguro ejecutarlo?](https://github.com/thr32423/mb3d-rs/blob/master/docs/i18n/README.es.md#is-it-safe-to-run-check-it-yourself) en el README.

Para actualizar, descomprima la nueva versión sobre la carpeta antigua: sus ajustes y
el Historial de esa carpeta se conservan (véase *Dónde están sus archivos* más abajo).

## macOS

1. Descargue `mb3d-rs-macos-arm64.tar.gz` (Apple silicon, M1 y posteriores) o
   `mb3d-rs-macos-x64.tar.gz` (Intel) y descomprímalo.
2. macOS bloquea los programas descargados sin firmar. En la carpeta descomprimida, ejecute una vez
   en Terminal: `xattr -dr com.apple.quarantine .`
3. Inicie **Mandelbulb3D**.

## Linux

Tres formas; elija una:

- **El script de descarga** (también actualiza más adelante): `curl -fsSL https://raw.githubusercontent.com/thr32423/mb3d-rs/master/download.sh | sh`
  pone el programa en `~/mb3d-rs`, añade Mandelbulb3D al menú de aplicaciones y
  los comandos `Mandelbulb3D` y `mb3d`. Vuelva a ejecutarlo para actualizar;
  `sh ~/mb3d-rs/download.sh --uninstall` quita la entrada del menú y los comandos.
- **Un paquete:** `sudo apt install ./mb3d-rs-linux-x64.deb` (Debian, Ubuntu, Mint) o
  `sudo dnf install ./mb3d-rs-linux-x64.rpm` (Fedora, RHEL, Rocky; openSUSE: `sudo zypper install`).
- **El archivo comprimido:** descomprima `mb3d-rs-linux-x64.tar.gz` e inicie `./Mandelbulb3D`.

Los programas de Linux funcionan en distribuciones de aproximadamente 2018 en adelante (Ubuntu 18.04,
Debian 10, RHEL 8 y posteriores).

## Dónde están sus archivos

**Los archivos comprimidos descargados y el script de descarga** guardan todo en la
carpeta del programa, como hace Mandelbulb3D: `Mandelbulb3D.ini`, los ajustes predefinidos,
`History`, `BigRenders`, `Meshes` y `ShaderCache`.

**Los paquetes instalados** (`.deb`, `.rpm`, una carpeta en la que no puede escribir) usan
en su lugar sus carpetas de usuario:

| Qué | Linux | Windows |
|---|---|---|
| Ajustes y ajustes predefinidos | `~/.config/mb3d-rs` | `%APPDATA%\mb3d-rs` |
| Historial, Renders grandes, mallas | `~/.local/share/mb3d-rs` | `%APPDATA%\mb3d-rs` |
| Caché de shaders, renders sin terminar | `~/.cache/mb3d-rs` | `%LOCALAPPDATA%\mb3d-rs` |

**Las fórmulas, mapas y temas propios o más nuevos** van en `M3Formulas`,
`M3Maps` y `Themes` dentro de `~/.local/share/mb3d-rs` (en Windows
`%APPDATA%\mb3d-rs`), sea cual sea la forma de instalación. Se usan además de los
incluidos y sustituyen a un archivo incluido del mismo nombre.

Siguiente: [Primeros pasos](https://github.com/thr32423/mb3d-rs/blob/master/GETTING_STARTED.md).
