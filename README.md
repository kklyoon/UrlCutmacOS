# UrlCut for macOS

[![Latest Release](https://img.shields.io/github/v/release/kklyoon/UrlCutmacOS?label=Latest%20Version&color=blue)](https://github.com/kklyoon/UrlCutmacOS/releases/latest)
[![macOS](https://img.shields.io/badge/Platform-macOS-lightgrey.svg)](https://github.com/kklyoon/UrlCutmacOS)

UrlCut macOS 공식 배포 및 OTA(Sparkle) 피드 저장소입니다.

---

## 📥 다운로드 (Download)

- **최신 릴리즈 다운로드**: [UrlCut.dmg (v1.0.40)](https://github.com/kklyoon/UrlCutmacOS/releases/download/v1.0.40/UrlCut.dmg)
- **전체 릴리즈 목록**: [GitHub Releases](https://github.com/kklyoon/UrlCutmacOS/releases)

---

## 🚀 설치 방법

1. 위의 **[UrlCut.dmg]** 링크를 클릭하여 다운로드합니다.
2. 다운로드된 `UrlCut.dmg` 파일을 더블 클릭하여 엽니다.
3. `UrlCut.app` 아이콘을 **Applications (응용 프로그램)** 폴더로 드래그 앤 드롭합니다.
4. Launchpad 또는 응용 프로그램 폴더에서 UrlCut을 실행합니다.

> **참고 (미인증 앱 경고 발생 시)**:
> 개발자 서명이 없는 경우, 터미널에서 다음 명령어를 실행하여 격리 속성을 해제할 수 있습니다:
> ```bash
> xattr -cr /Applications/UrlCut.app
> ```

---

## 🔄 자동 업데이트 (OTA Feed)

UrlCut macOS 앱은 **Sparkle** 프레임워크 기반 OTA 자동 업데이트를 지원합니다.
- **Sparkle Appcast Feed URL**: `https://raw.githubusercontent.com/kklyoon/UrlCutmacOS/main/appcast.xml`

---

## 📝 최신 변경 사항 (v1.0.40)

- 대시보드, 설정, 링크 카드 및 입력 다이얼로그 UX 디자인을 개편했습니다.
- 링크 상단 고정(Pin), 정렬/플랫폼 필터, 폴더 이름 변경 및 삭제 실행 취소(Undo) 기능을 추가했습니다.
- 클립보드 URL 분석 배너와 링크 카드의 도메인·경로 요약 표시를 개선했습니다.
- 시스템 설정 연동을 포함한 3단 테마 모드 및 다크 모드 화면 대비를 개선했습니다.
- iOS Share Extension UI 및 폴더블·대화면을 위한 네이티브 툴바를 개선했습니다.
- 2열 그리드에서 긴 이모지 제목 오버플로우가 발생하던 문제와 카드 하단 액션 바 정렬을 수정했습니다.

