# 비버 파일정리

Mac에서 여러 파일의 이름을 한 번에 바꾸고 날짜·확장자·유형별로 정리하는 무료 앱입니다. 변경할 이름과 위치를 미리 확인하고 직접 적용할 수 있습니다.

[![비버 파일정리 시연 영상 보기](./assets/BeaverFileOrganizer-YouTube-thumbnail.jpg)](https://youtu.be/nR2TWKbJdGw)

[한국어 시연 영상 보기 · YouTube](https://youtu.be/nR2TWKbJdGw) · 시연 영상은 0.2.0 개발 검수본이며, 현재 배포 버전은 0.2.2입니다.

## 다운로드

**[비버 파일정리 0.2.2 다운로드 · DMG, 6.05 MB](https://github.com/beaverfactory/beaver-file-organizer-releases/releases/download/v0.2.2/BeaverFileOrganizer-0.2.2-arm64.dmg)**  
[릴리스 정보](https://github.com/beaverfactory/beaver-file-organizer-releases/releases/tag/v0.2.2) · macOS 15 이상 · Apple Silicon 전용

이 버전은 로컬 임시 서명 빌드입니다. Apple Developer ID 서명과 공증을 받지 않아 macOS가 실행을 차단할 수 있습니다.

DMG를 열어 ‘비버 파일정리’를 ‘응용 프로그램’ 폴더로 복사하세요. 사용 중인 버전이 있다면 기존 앱을 보존한 뒤 진행하세요.

<details>
<summary>다운로드 파일의 SHA-256 확인</summary>

터미널에서 파일을 내려받은 폴더로 이동한 뒤 다음 명령을 실행하세요.

```sh
shasum -a 256 BeaverFileOrganizer-0.2.2-arm64.dmg
```

결과가 아래 값과 일치하는지 확인하세요.

```text
c173afdef4068f0171a0dbc0954482cd0d07ee1e51103edf9993cd1c55b56dfb
```
</details>

## 사용 방법

1. **이름 일괄 변경**에서 파일이나 폴더를 선택한 뒤 접두어·접미어, 문자열 치환, 번호 매기기를 지정하세요. 확장자 유지 여부는 환경설정에서 정할 수 있습니다.
2. **파일 분류**에서 날짜·확장자·유형을 선택하세요. 사진과 영상은 확인 가능한 촬영일로 연도별·월별 분류를 할 수 있습니다.
3. **AI 파일 정리**에서는 한국어로 정리 방식을 요청할 수 있습니다. 이 Mac에 설치된 Ollama와 `gemma3:1b`가 필요합니다. AI는 선택한 파일 이름이나 확장자 정보를 바탕으로 계획을 제안합니다. 일반 이름 변경과 분류에는 모델이 필요하지 않습니다.
4. 미리보기에서 변경 전후와 충돌 여부를 확인한 다음 적용하세요. 같은 볼륨에서 실행한 이름 변경과 이동은 **작업 기록**에서 복원 가능 여부를 확인할 수 있습니다.

네 기능 화면에 처음 들어갈 때 사용법을 안내합니다. 다시 보려면 환경설정에서 **튜토리얼 초기화**를 누르세요. 다음에 각 화면을 열면 안내가 다시 표시됩니다.

## 파일을 옮기기 전에

- 바탕화면 정리는 직접 선택한 폴더의 일반 파일만 대상으로 합니다. 휴지통 이동은 후보를 선택하고 확인한 경우에만 실행합니다. 복원은 Finder 휴지통에서 확인하세요.
- 외장 저장소에는 원본을 보존하고 복사한 파일을 검증합니다. 지원하는 대상은 로컬 APFS와 HFS+입니다. 외장 사본과 휴지통 이동은 앱의 작업 기록에서 되돌릴 수 없습니다.

## 검증 범위

macOS 15.7.1의 Apple Silicon Mac에서 합성 파일로 시험했습니다. 앱과 파일 처리 테스트 62건이 통과했습니다. 테마 전환, 튜토리얼 초기화, 분류 규칙 저장·취소를 실제 앱에서 확인했습니다. 외장 저장소 기능은 격리한 디스크 이미지로 시험했습니다.

다른 Mac에서의 설치, 물리 외장하드, Finder에서 앱으로 직접 끌어 놓는 동작과 Dock 아이콘의 실제 표시는 이번 검수에서 확인하지 못했습니다.

## 문의

[이메일로 문의하기](mailto:support@beaverfactory.kr) · support@beaverfactory.kr · [GitHub 이슈](https://github.com/beaverfactory/beaver-file-organizer-releases/issues)

이슈는 공개됩니다. 개인 파일, 계정 정보, 실제 파일 경로를 제외하고 macOS 버전과 재현 순서를 알려주세요.
