# Unity_12 - 3D 공굴리기 게임

![Unity](https://img.shields.io/badge/Unity-2022.3.5f1-000000?logo=unity&logoColor=white)
![C#](https://img.shields.io/badge/C%23-script-512BD4)
![Platform](https://img.shields.io/badge/Platform-Windows%2064--bit-0078D6)
![Type](https://img.shields.io/badge/Type-Learning%20Project-brightgreen)

> 공을 굴려 아이템을 모두 모으고 결승점에 도착하는 3D 게임입니다.

## 프로젝트 소개

Unity 입문 학습을 위해 골드메탈의 유튜브 강좌를 따라 만든 프로젝트입니다.
기본 코드는 강의를 따라 작성했고, 캐릭터 모델 등 디자인 일부를 바꿨습니다.

물리 이동, 충돌 처리, 카메라 추적, 장면 전환, UI, 빌드까지 게임 하나를 완성하는 흐름을 익히는 것이 목표였습니다.

> 이 저장소에는 **Windows 실행 파일(빌드 결과물)만** 있으며, Unity 프로젝트 원본과 C# 소스는 포함되어 있지 않습니다.

## 주요 기능

- **물리 기반 이동**: `Rigidbody`에 힘을 가해 공을 굴립니다.
- **1단 점프**: 바닥에 닿아야 다시 점프할 수 있습니다.
- **아이템 수집**: 회전하는 아이템을 먹으면 효과음이 나고 개수가 올라갑니다.
- **카메라 추적**: 일정한 거리를 유지하며 플레이어를 따라갑니다.
- **결승점 판정**: 아이템을 모두 모으면 다음 스테이지, 덜 모으면 현재 스테이지를 다시 시작합니다.
- **낙하 처리**: 맵 아래로 떨어지면 스테이지를 다시 시작합니다.
- **UI 표시**: 모은 아이템 수와 스테이지의 전체 아이템 수를 보여줍니다.
- **스테이지 3개**: 마지막 스테이지를 깨면 처음으로 돌아갑니다.

## 기술 스택

| 구분 | 내용 |
|---|---|
| 엔진 | Unity 2022.3.5f1 |
| 언어 | C# |
| 물리 | `Rigidbody`, Collision / Trigger 이벤트 |
| UI | Unity UI (`Canvas`, `Text`, `Image`) |
| 장면 관리 | `SceneManager` |
| 에셋 | Kawaii Slimes |

### 주요 스크립트

| 스크립트 | 역할 |
|---|---|
| `PlayerBall` | 이동, 점프, 아이템 획득, 결승점 판정 |
| `GameManagerLogic` | 아이템 개수 UI, 낙하 시 재시작 |
| `CameraMove` | 카메라 추적 |
| `ItemCan` | 아이템 회전 |

## 시작하기

### 요구 사항
- Windows 64-bit
- Unity 설치는 필요 없습니다.

### 설치 및 실행

```bash
git clone https://github.com/SeomunSol/Unity_12.git
```

`Unity_12/guru_12/guru_12/guru__12.exe`를 실행합니다.
`guru__12_Data` 폴더 등 주변 파일이 함께 있어야 합니다.

### 조작법

| 키 | 동작 |
|---|---|
| 방향키 / `W` `A` `S` `D` | 이동 |
| `Space` | 점프 |

## 폴더 구조

```text
Unity_12/
├── README.md
├── .gitignore
└── guru_12/
    └── guru_12/
        ├── guru__12.exe              # 게임 실행 파일
        ├── UnityPlayer.dll           # Unity 런타임
        ├── UnityCrashHandler64.exe
        ├── MonoBleedingEdge/         # Mono 런타임
        └── guru__12_Data/
            ├── Managed/              # 컴파일된 DLL (게임 코드: Assembly-CSharp.dll)
            ├── Resources/
            └── level0 ~ level2       # 스테이지 3개
```

## 학습한 내용

강의의 챕터 순서입니다.

1. 계획하기
2. 플레이어 이동과 점프
3. 아이템과 효과음, 태그
4. 카메라
5. 결승점
6. 장면 이동
7. 스테이지 추가
8. 유저 인터페이스
9. 빌드

## 출처

- 강의: 골드메탈, [기초만 꾹꾹 눌러담은 3D 게임 만들기 [유니티 입문 강좌 BE1]](https://www.youtube.com/watch?v=pTc1dakebow)
- 강의 채널: [@goldmetal](https://www.youtube.com/@goldmetal)
- 캐릭터 모델: Kawaii Slimes 에셋

## 라이선스 및 기여

개인 학습용 프로젝트로, 별도의 오픈소스 라이선스를 지정하지 않았습니다.
강의 내용과 외부 에셋의 권리는 각 원저작자에게 있습니다.

외부 기여는 받지 않지만, 오류나 의견은 Issue로 남겨주세요.
