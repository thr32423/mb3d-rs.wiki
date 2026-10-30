# 스웜 설정

<!-- languages:start -->
[[English|Swarm-setup]] · [[Deutsch|Swarm-setup-de]] · [[Español|Swarm-setup-es]] · [[Français|Swarm-setup-fr]] · [[Bahasa Indonesia|Swarm-setup-id]] · [[Italiano|Swarm-setup-it]] · [[Nederlands|Swarm-setup-nl]] · [[Polski|Swarm-setup-pl]] · [[Português|Swarm-setup-pt]] · [[Kaszëbsczi|Swarm-setup-csb]] · [[العربية|Swarm-setup-ar]] · [[اردو|Swarm-setup-ur]] · [[हिन्दी|Swarm-setup-hi]] · [[日本語|Swarm-setup-ja]] · **한국어** · [[简体中文|Swarm-setup-zh-CN]] · [[繁體中文|Swarm-setup-zh-TW]]
<!-- languages:end -->

여러 컴퓨터가 공유 폴더를 통해 그림, 애니메이션, 일괄 처리 하나를 함께
렌더링합니다. 프로그램은 네트워크 연결을 열지 않으며, 공유는 폴더가 담당합니다.
README의 개요:
[여러 컴퓨터에서 렌더링하기](https://github.com/thr32423/mb3d-rs/blob/master/docs/i18n/README.ko.md#rendering-on-several-computers-the-swarm).

## 단계별 설정

1. **모든 컴퓨터가 쓸 수 있는 폴더를 만드십시오**: NAS의 공유, Windows 공유, Samba
   또는 NFS.
2. **Linux에서는 폴더로 마운트하십시오**. 예:
   `sudo mount -t cifs //192.168.0.10/Public /mnt/share -o username=me,uid=$(id -u),gid=$(id -g)`.
   파일 관리자에서만 연 공유(`smb://…`)는 프로그램이 사용할 수 있는 폴더가
   아닙니다.
3. **모든 컴퓨터에 같은 버전의 mb3d-rs를 설치하십시오.** 다른 버전을 쓰는 컴퓨터는
   목록에는 나타나지만 참여하지 않습니다.
4. **각 컴퓨터에서:** 도구 탭 ▸ **스웜**에서 공유 폴더를 고르고(경로는 컴퓨터마다
   달라도 됩니다), 컴퓨터 이름을 정한 뒤 **이 컴퓨터 공유**에 체크하십시오.
5. 아무 컴퓨터에서나 **평소처럼 렌더링하십시오**: 3D 계산, 대형 렌더링, 몬테카를로,
   애니메이션 메이커, 일괄 처리. 상태 줄에 공유 상황이 표시됩니다. 예:
   *kitchen-pc와(과) 공유 중: 렌더링을 컴퓨터 2대가 나눠 맡습니다*.

## 명령줄에서

도움을 줄 각 컴퓨터에서 `mb3d swarm worker /mnt/share/mb3d-swarm --name kitchen-pc`를
실행한 뒤 `mb3d big.m3p --tiles 4x3 --swarm /mnt/share/mb3d-swarm`을 실행하십시오(또는
`animate`, `batch`, `montecarlo`에 `--swarm`). `mb3d swarm list FOLDER`는
누가 참여 중인지와 작업이 얼마나 진행되었는지 보여 줍니다.

## 잘 되지 않을 때

- **다른 컴퓨터들이 놀고 있음:** Samba로 폴더를 제공하면서 그 폴더를 직접 사용하는
  컴퓨터는 다른 컴퓨터들이 오래된 목록을 계속 갖고 있게 만듭니다.
  `/etc/samba/smb.conf`에서 `[global]`에 `smb3 directory leases = no`를,
  공유 섹션에 `oplocks = no`, `level2 oplocks = no`를 설정하고, Samba를 다시
  시작한 뒤(`sudo systemctl restart smb`) 다른 컴퓨터에서 공유를 다시 마운트하십시오.
- **컴퓨터가 목록에는 있지만 아무것도 맡지 않음:** 같은 버전을 실행하는지
  확인하십시오.
- **느림:** 타일은 완전한 이미지 버퍼로 전달됩니다(아주 큰 그림이면 수백 MB). 빠른
  공유가 도움이 됩니다.
