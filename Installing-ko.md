# 설치

<!-- languages:start -->
[[English|Installing]] · [[Deutsch|Installing-de]] · [[Español|Installing-es]] · [[Français|Installing-fr]] · [[Bahasa Indonesia|Installing-id]] · [[Italiano|Installing-it]] · [[Nederlands|Installing-nl]] · [[Polski|Installing-pl]] · [[Português|Installing-pt]] · [[Kaszëbsczi|Installing-csb]] · [[العربية|Installing-ar]] · [[اردو|Installing-ur]] · [[हिन्दी|Installing-hi]] · [[日本語|Installing-ja]] · **한국어** · [[简体中文|Installing-zh-CN]] · [[繁體中文|Installing-zh-TW]]
<!-- languages:end -->

mb3d-rs는 설치가 필요 없습니다.
[최신 릴리스](https://github.com/thr32423/mb3d-rs/releases/latest)에서 시스템에 맞는 압축 파일을 다운로드하고, 압축을 푼 뒤 **Mandelbulb3D**를 실행하십시오.
폴더는 Mandelbulb3D 설치 폴더처럼 구성되어 있으며, MB3D의 공식, 맵, 예제 파라미터
파일 80개가 들어 있습니다.

## Windows

1. `mb3d-rs-windows-x64.zip`을 다운로드하고 압축을 푸십시오(마우스 오른쪽 클릭 ▸ *모두 압축 풀기*).
2. 풀린 폴더에서 `Mandelbulb3D.exe`를 실행하십시오.
3. Windows에 *Windows의 PC 보호*가 표시되면 *추가 정보* ▸ *실행*을 클릭하십시오.
   이 프로그램은 유료 인증서로 서명되어 있지 않습니다. README의
   [실행해도 안전한가요?](https://github.com/thr32423/mb3d-rs/blob/master/docs/i18n/README.ko.md#is-it-safe-to-run-check-it-yourself)를 참고하십시오.

업데이트하려면 새 버전을 이전 폴더 위에 압축 해제하십시오. 그 폴더에 있는 설정과
History는 그대로 남습니다(아래 *파일이 저장되는 위치* 참고).

## macOS

1. `mb3d-rs-macos-arm64.tar.gz`(Apple silicon, M1 이상) 또는
   `mb3d-rs-macos-x64.tar.gz`(Intel)를 다운로드하고 압축을 푸십시오.
2. macOS는 서명되지 않은 다운로드 프로그램을 차단합니다. 풀린 폴더에서 터미널로
   다음을 한 번 실행하십시오: `xattr -dr com.apple.quarantine .`
3. **Mandelbulb3D**를 실행하십시오.

## Linux

세 가지 방법 중 하나를 고르십시오.

- **다운로드 스크립트**(나중에 업데이트도 합니다): `curl -fsSL https://raw.githubusercontent.com/thr32423/mb3d-rs/master/download.sh | sh`
  는 프로그램을 `~/mb3d-rs`에 넣고, Mandelbulb3D를 응용 프로그램 메뉴에 추가하며
  `Mandelbulb3D`와 `mb3d` 명령을 만듭니다. 다시 실행하면 업데이트되고,
  `sh ~/mb3d-rs/download.sh --uninstall`은 메뉴 항목과 명령을 없앱니다.
- **패키지:** `sudo apt install ./mb3d-rs-linux-x64.deb`(Debian, Ubuntu, Mint) 또는
  `sudo dnf install ./mb3d-rs-linux-x64.rpm`(Fedora, RHEL, Rocky. openSUSE: `sudo zypper install`).
- **압축 파일:** `mb3d-rs-linux-x64.tar.gz`의 압축을 풀고 `./Mandelbulb3D`를 실행하십시오.

Linux 프로그램은 대략 2018년 이후의 배포판(Ubuntu 18.04, Debian 10, RHEL 8 이상)에서
실행됩니다.

## 파일이 저장되는 위치

**다운로드한 압축 파일과 다운로드 스크립트**는 Mandelbulb3D처럼 모든 것을 프로그램
폴더에 보관합니다: `Mandelbulb3D.ini`, 프리셋, `History`, `BigRenders`, `Meshes`,
`ShaderCache`.

**설치된 패키지**(`.deb`, `.rpm`, 쓰기 권한이 없는 폴더)는 대신 사용자 폴더를
사용합니다.

| 항목 | Linux | Windows |
|---|---|---|
| 설정과 프리셋 | `~/.config/mb3d-rs` | `%APPDATA%\mb3d-rs` |
| History, 큰 렌더링, 메시 | `~/.local/share/mb3d-rs` | `%APPDATA%\mb3d-rs` |
| 셰이더 캐시, 미완성 렌더링 | `~/.cache/mb3d-rs` | `%LOCALAPPDATA%\mb3d-rs` |

**직접 만든 공식이나 더 새로운 공식, 맵, 테마**는 설치 방법과 관계없이
`~/.local/share/mb3d-rs`(Windows에서는 `%APPDATA%\mb3d-rs`)의 `M3Formulas`,
`M3Maps`, `Themes`에 넣으십시오. 함께 제공되는 것에 더해 사용되며, 같은 이름의
제공 파일을 대체합니다.

다음: [시작하기](https://github.com/thr32423/mb3d-rs/blob/master/GETTING_STARTED.md).
