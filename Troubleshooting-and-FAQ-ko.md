# 문제 해결 및 FAQ

<!-- languages:start -->
[[English|Troubleshooting-and-FAQ]] · [[Deutsch|Troubleshooting-and-FAQ-de]] · [[Español|Troubleshooting-and-FAQ-es]] · [[Français|Troubleshooting-and-FAQ-fr]] · [[Bahasa Indonesia|Troubleshooting-and-FAQ-id]] · [[Italiano|Troubleshooting-and-FAQ-it]] · [[Nederlands|Troubleshooting-and-FAQ-nl]] · [[Polski|Troubleshooting-and-FAQ-pl]] · [[Português|Troubleshooting-and-FAQ-pt]] · [[Kaszëbsczi|Troubleshooting-and-FAQ-csb]] · [[العربية|Troubleshooting-and-FAQ-ar]] · [[اردو|Troubleshooting-and-FAQ-ur]] · [[हिन्दी|Troubleshooting-and-FAQ-hi]] · [[日本語|Troubleshooting-and-FAQ-ja]] · **한국어** · [[简体中文|Troubleshooting-and-FAQ-zh-CN]] · [[繁體中文|Troubleshooting-and-FAQ-zh-TW]]
<!-- languages:end -->

## 새 공식을 쓰는 첫 렌더링이 느립니다

그 공식들을 위한 그래픽 카드의 셰이더가 첫 렌더링 때 컴파일됩니다. 줄에 남은
시간과 함께 *셰이더 컴파일 중*이 표시되며, 그동안 프로세서가 렌더링합니다. 같은
공식으로 하는 이후의 렌더링은 바로 시작됩니다(드라이버가 컴파일된 셰이더를
보관합니다).

## Windows에 "Windows의 PC 보호"("Windows protected your PC")가 표시됩니다

*추가 정보* ▸ *실행*을 클릭하십시오. 이 프로그램은 유료 인증서로 서명되어 있지
않습니다. 직접 확인하는 방법은 README에 있습니다:
[실행해도 안전한가요?](https://github.com/thr32423/mb3d-rs/blob/master/docs/i18n/README.ko.md#is-it-safe-to-run-check-it-yourself).

## macOS에서 프로그램이 손상되었거나 열 수 없다고 합니다

풀린 폴더에서 `xattr -dr com.apple.quarantine .`을 한 번 실행하십시오
([[설치|Installing-ko]] 참고).

## 그림이 Mandelbulb3D와 조금 다릅니다

구조는 같지만 비트 단위로 같지는 않습니다. MB3D는 80비트 정밀도로, 이 프로그램은
64비트로, 그래픽 카드는 단정밀도로 계산합니다(깊은 확대에서는 저절로 배정밀도로
전환됩니다). 몬테카를로와 MutaGen은 자체 난수를 사용합니다.

## "Not calculated: … memory"

그림이 남은 메모리에 들어가지 않습니다. **대형 렌더링**(도구 탭)은 그림 전체를
메모리에 올리지 않고 타일을 하나씩 저장하며 계산하고, 여러 컴퓨터에서도 할 수
있습니다.

## 조명 변경이 느립니다 / 반사가 사라집니다

0.2.64부터 조명 변경은 바로 보이고, 반사는 잠시 뒤에 저절로 돌아옵니다.
[[조명 작업 흐름|Lighting-workflow-ko]]을 참고하십시오.

## 스웜의 컴퓨터들이 놀고 있습니다

[[스웜 설정|Swarm-setup-ko]] ▸ *잘 되지 않을 때*를 참고하십시오.

## 미완성 렌더링, 설정, 공식은 어디에 있나요?

[[설치|Installing-ko]] ▸ *파일이 저장되는 위치*를 참고하십시오.

## 그 밖의 문제

[이슈](https://github.com/thr32423/mb3d-rs/issues)를 검색하거나 새 이슈를 열어 주십시오.
시스템, mb3d-rs 버전(창 제목), 공유할 수 있다면 파라미터 파일도 함께 알려 주십시오.
