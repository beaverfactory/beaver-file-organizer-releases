# 비버 파일정리

Mac에서 여러 파일의 이름을 한 번에 바꾸고 날짜·확장자·유형별로 정리하는 무료 앱입니다. 변경할 이름과 위치를 미리 확인하고 직접 적용할 수 있습니다.

[![비버 파일정리 시연 영상 보기](./assets/BeaverFileOrganizer-YouTube-thumbnail.jpg)](https://youtu.be/nR2TWKbJdGw)

[한국어 시연 영상 보기 · YouTube](https://youtu.be/nR2TWKbJdGw) · 시연 영상은 0.2.0 개발 검수본이며, 현재 배포 버전은 0.2.3입니다.

## 다운로드

**[비버 파일정리 0.2.3](https://github.com/beaverfactory/beaver-file-organizer-releases/releases/tag/v0.2.3) · macOS 15 이상**

Apple 메뉴의 [‘이 Mac에 관하여’](https://support.apple.com/ko-kr/116943)에서 ‘칩’에 Apple이 표시되면 Apple Silicon용을, ‘프로세서’에 Intel이 표시되면 Intel Mac용을 받으세요.

| Mac 종류 | 설치 파일 | SHA-256 확인용 파일 |
| --- | --- | --- |
| Apple Silicon | [arm64 DMG · 6.07 MB](https://github.com/beaverfactory/beaver-file-organizer-releases/releases/download/v0.2.3/BeaverFileOrganizer-0.2.3-arm64.dmg) | [arm64 체크섬](https://github.com/beaverfactory/beaver-file-organizer-releases/releases/download/v0.2.3/BeaverFileOrganizer-0.2.3-arm64.dmg.sha256) |
| Intel Mac | [x86_64 DMG · 6.11 MB](https://github.com/beaverfactory/beaver-file-organizer-releases/releases/download/v0.2.3/BeaverFileOrganizer-0.2.3-x86_64.dmg) | [x86_64 체크섬](https://github.com/beaverfactory/beaver-file-organizer-releases/releases/download/v0.2.3/BeaverFileOrganizer-0.2.3-x86_64.dmg.sha256) |

**Intel 빌드는 Apple M1의 Rosetta에서 검수했습니다. 실제 Intel Mac 설치와 실행은 확인하지 못했습니다.**

두 빌드는 로컬 임시 서명을 사용합니다. Apple Developer ID 서명과 공증을 받지 않아 Gatekeeper가 실행을 차단할 수 있습니다. [Apple의 앱 실행 안내](https://support.apple.com/ko-kr/102445)

DMG를 열어 ‘비버 파일정리’를 ‘응용 프로그램’ 폴더로 복사하세요. 사용 중인 버전이 있다면 기존 앱을 보존한 뒤 진행하세요.

<details>
<summary>다운로드 파일의 SHA-256 확인</summary>

DMG와 해당 체크섬 파일을 같은 폴더에 저장하세요. 터미널에서 그 폴더로 이동한 뒤 받은 파일에 맞는 명령 하나를 실행하세요. 파일명 옆에 `OK`가 표시되면 일치합니다.

**Apple Silicon**

```sh
shasum -a 256 -c BeaverFileOrganizer-0.2.3-arm64.dmg.sha256
```

**Intel Mac**

```sh
shasum -a 256 -c BeaverFileOrganizer-0.2.3-x86_64.dmg.sha256
```

| DMG | SHA-256 |
| --- | --- |
| arm64 | `5368b84051af30ffd465a494ac06b7a591eedb738a1ee1ee87dc285cb9f4331b` |
| x86_64 | `2842c17f7b8d8acc393b0a8d249a77253d0424da7a9dee60bda83a0ac3d9d803` |

</details>

## 사용 방법

1. **이름 일괄 변경**에서 파일이나 폴더를 선택한 뒤 접두어·접미어, 문자열 치환, 번호 매기기를 지정하세요. 확장자 유지 여부는 환경설정에서 정할 수 있습니다.
2. **파일 분류**에서 날짜·확장자·유형을 선택하세요. 사진과 영상은 확인 가능한 촬영일로 연도별·월별 분류를 할 수 있습니다.
3. **AI 파일 정리**에서는 한국어로 정리 방식을 요청할 수 있습니다. 이 Mac에 설치된 Ollama와 `gemma3:1b`가 필요합니다. AI는 선택한 파일 이름이나 확장자 정보를 바탕으로 계획을 제안합니다. 일반 이름 변경과 분류에는 모델이 필요하지 않습니다.
4. 미리보기에서 변경 전후와 충돌 여부를 확인한 다음 적용하세요. 같은 볼륨에서 실행한 이름 변경과 이동은 **작업 기록**에서 복원 가능 여부를 확인할 수 있습니다.

0.2.3에서는 되돌리기가 중단되면 원래 위치와 옮긴 위치를 대조합니다. 이미 복원된 파일은 다시 옮기지 않습니다. 결과가 불분명하거나 읽을 수 없는 작업 기록은 **확인 필요**로 표시합니다.

네 기능 화면에 처음 들어갈 때 사용법을 안내합니다. 다시 보려면 환경설정에서 **튜토리얼 초기화**를 누르세요. 다음에 각 화면을 열면 안내가 다시 표시됩니다.

## 파일을 옮기기 전에

- 바탕화면 정리는 직접 선택한 폴더의 일반 파일만 대상으로 합니다. 휴지통 이동은 후보를 선택하고 확인한 경우에만 실행합니다. 복원은 Finder 휴지통에서 확인하세요.
- 외장 저장소에는 원본을 보존하고 복사한 파일을 검증합니다. 지원하는 대상은 로컬 APFS와 HFS+입니다. 외장 사본과 휴지통 이동은 앱의 작업 기록에서 되돌릴 수 없습니다.

## 검증 범위

macOS 15.7.1의 Apple M1에서 arm64와 Rosetta x86_64로 각각 합성 테스트 73건을 통과했습니다. 격리한 두 검수용 앱에서 손상된 기록의 구분, 복원 취소와 재확인, 원래 이름과 파일 내용의 복원, 중복 복원 차단을 확인했습니다. 두 DMG를 읽기 전용으로 열어 임시 폴더에 복사한 앱도 빌드본과 대조했습니다.

이번 검수에서는 실제 Intel Mac과 다른 Mac에서의 설치, 실제 시스템 휴지통, 물리 외장하드, Finder에서 앱으로 직접 끌어 놓기와 Dock 아이콘 표시를 확인하지 못했습니다.

## 문의

[이메일로 문의하기](mailto:support@beaverfactory.kr) · support@beaverfactory.kr · [GitHub 이슈](https://github.com/beaverfactory/beaver-file-organizer-releases/issues)

이슈는 공개됩니다. 개인 파일, 계정 정보, 실제 파일 경로를 제외하고 macOS 버전과 재현 순서를 알려주세요.
