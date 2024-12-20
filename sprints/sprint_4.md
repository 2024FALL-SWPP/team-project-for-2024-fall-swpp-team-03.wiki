# 스프린트 4

## 계획

## 작업 진행


### 에셋 커밋 기록
- [에셋 정리 시트](https://docs.google.com/spreadsheets/d/1oFWm3P8v-1VS19Ub4nAjRWvM8Q4Xpd5cmEWyAfkwICc/edit?gid=1152651607#gid=1152651607) 참조
- Start Scene 모델: 게임 시작 화면에서 보이는 공중섬 + 마법사의 타원 모델을 제작하였다.
  - branch: start_scene_modeling
  - commits:
    - [add: start scene](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-03/pull/51/commits/d02dba0bad63e6459003645139c600fd27308cca): start scene 생성. 모델 추가
  - 에셋 목록
    - 공중섬: [스케치펩 무료 모델](https://sketchfab.com/3d-models/floating-island-low-poly-vr-e03583671344487d8c853749f2de6d37)을 블렌더로 수정
    - 마법사 타워: [스케치펩 무료 모델](https://sketchfab.com/3d-models/xyz-homework-detailing-fantasy-tower-14b4caee67e2400797d30912f94688a6)을 블렌더로 수정
- UI: 게임 내 UI에 사용될 png 파일을 이번 스프린트에 제작, 커밋하였다.
  - branch: add_ui (start_scene_modeling에서 분기)
  - commits:
    - [add: logo png file](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-03/pull/54/commits/e099aeb9c627d67ee75a855d06ebbf7af71be2c8): "ALCHESLIME" 로고 추가
    - [fix: magic circle 4-parts version](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-03/pull/54/commits/e74a43cd1c01bccb701d34ffcc51266a9b5afdb1): 마지막 스테이지를 위해 마법진을 4개의 파트로 분리하여 추가
    - [add: ui png images](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-03/pull/54/commits/eb71f478840401c649f2e3ef84ceb7cb4d6d6471): UI에 사용될 png 이미지 추가
    - [add: start scene canvas](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-03/pull/54/commits/22a843f08df697bee9cfd4c0cfe287c40c6a0b92): start scene에 ui요소 배치된 캔버스 추가
    - [add: exit button scene](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-03/pull/54/commits/b29579793e6ac07eae67cffabfb11d8d1174f246): 스테이지 내에서 esc 눌렀을 때 나오는 일시정지 화면 캔버스 추가
    - [fix: make prefab](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-03/pull/54/commits/637c5ccc2edcd96520f84da03facc25238b70576): 캔버스에 배치되었던 요소들 그룹화 + 프리팹화
    - [add: basic ui](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-03/pull/54/commits/b14eb4fa8bb6bf3d3d2f79f614dfe71159bb00a7): 스테이지 내 UI 요소 (left-top menu, playtime placeholder 등) 추가
    - [add: stage screne](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-03/pull/54/commits/961921f5935010de77077a406d1d2efd0379b4a6): 스테이지 클리어 성공 / 실패 시 사용할 캔버스 요소 제작
    - [add: state screen](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-03/pull/54/commits/1439cb5c6779e2b4d22d3455f4265268542a0801): 스테이지 시작 시 / 로딩에 사용할 캔버스 요소 제작
    - [add: stage canvas](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-03/pull/54/commits/a6fd4adf60ec3e7e949ad1196d6e6f754f9690d8): 제작했던 캔버스 요소 들 프리팹화
  - UI 요소는 [Freepik 에셋](https://www.freepik.com/free-vector/set-game-menu-selection-rpg-adventure-game-including-menu-level-selection-options_14245091.htm)을 Inkscape로 수정하여 제작하였다.
  - 추가된 에셋 목록
    - button_basic: 기본 직사각형 버튼
    - button_square: 기본 정사각형 버튼
    - button_exit, button_next, button_pause, button_reset, button_rest, button_resume: button_square에 알맞은 아이콘 추가
    - left_top_menu: 왼쪽 상단 플레이어 재질과 남은 변화 횟수 표시
    - playtime_placeholder: 스테이지 내 플레이타임 표시
    - radial_{active, deactive, hover}_{left, right, bottom}: 재질 변화에 필요한 radial ui 각 요소
    - 그 외 title logo, start, clear 텍스트 이미지


### 

## 회고

## 조정

## 플래닝
