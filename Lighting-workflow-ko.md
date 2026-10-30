# 조명 작업 흐름

<!-- languages:start -->
[[English|Lighting-workflow]] · [[Deutsch|Lighting-workflow-de]] · [[Español|Lighting-workflow-es]] · [[Français|Lighting-workflow-fr]] · [[Bahasa Indonesia|Lighting-workflow-id]] · [[Italiano|Lighting-workflow-it]] · [[Nederlands|Lighting-workflow-nl]] · [[Polski|Lighting-workflow-pl]] · [[Português|Lighting-workflow-pt]] · [[Kaszëbsczi|Lighting-workflow-csb]] · [[العربية|Lighting-workflow-ar]] · [[اردو|Lighting-workflow-ur]] · [[हिन्दी|Lighting-workflow-hi]] · [[日本語|Lighting-workflow-ja]] · **한국어** · [[简体中文|Lighting-workflow-zh-CN]] · [[繁體中文|Lighting-workflow-zh-TW]]
<!-- languages:end -->

좋은 작업 방법: 먼저 그림을 기본으로 렌더링한 다음 조명을 시험해 보고, 느린 부분은
마지막에 더합니다.

## 1. 렌더링

시점과 공식을 정한 뒤 **3D 계산**을 누르십시오. 하드 섀도, 앰비언트 오클루전,
반사가 켜져 있으면 주 렌더링 뒤에 계산됩니다. 막대 옆의 줄에 현재 단계와 그림 전체의
남은 시간이 표시됩니다.

## 2. 조명 시험하기

**조명**을 열고 설정을 바꾸십시오. 모든 변경이 바로 보입니다.

- **색, 세기, 스페큘러, 디퓨즈:** 계산된 하드 섀도를 그대로 둔 채 즉시 다시 그립니다.
- **조명 옮기기**(조명 X각 / 조명 Y각, 또는 위치 조명): 그림이 바로 바뀝니다. 그
  조명의 그림자는 당분간 원래 자리에 남습니다.
- **반사와 피사계 심도**는 설정을 바꾸는 동안 생략됩니다.

조명을 1.5초 동안 건드리지 않으면 프로그램이 반사와 피사계 심도를 다시 더하고, 옮긴
조명의 그림자를 다시 계산합니다. 줄에는 다음에 할 일(*reflections next*,
*shadows next*)과 진행 중인 일(*adding reflections*, *redoing shadows*)이
표시됩니다. 새로 변경하면 이 작업이 멈추므로 슬라이더는 언제나 바로 반응합니다.

## 3. 후처리

**후처리** 창에서 하드 섀도(*HS*로 조명 선택), 앰비언트 오클루전, 반사, 피사계
심도를 직접 계산합니다. 선택 영역에만 계산할 수도 있습니다.

## 4. 저장

막대 옆의 줄이 다시 비면 저장하십시오. 그때 반사와 그림자가 그림에 들어가 있습니다.
*그림 저장*은 그림을 저장하고, *Save m3i*는 결과 전체를 보관하므로 나중에 조명을 다시
바꿀 수 있습니다.

## 중지한 렌더링

중지한 렌더링은(처음 10초가 지난 뒤라면) 보관됩니다. 그동안 조명을 바꿔도 됩니다.
같은 그림으로 다음에 **3D 계산**을 누르면 이어서 할지 묻고, 멈춘 곳에서 계속합니다.
README의 [미완성 렌더링](https://github.com/thr32423/mb3d-rs/blob/master/docs/i18n/README.ko.md#good-to-know-1)을 참고하십시오.
