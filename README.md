# 🔞 성인 전용 (19+) · LAT 한글패치

LAT 비공식 한글패치입니다. 성인용 게임의 대사와 이미지를 포함합니다.

**대상:** Steam판 LAT

스토리 대사 2,984개와 메뉴·UI 334개를 한국어로 옮기고, 언어 선택에 '한국어'를 추가합니다. 글자가 들어간 그림 31장을 한글로 바꿔 한국어를 고를 때만 쓰고, Noto Sans KR 글꼴을 적용합니다.

## 받기

- [LAT-Korean-Patch-v1.0.zip](https://github.com/m4k2g1p9-coder/lat-korean-patch/releases/download/v1.0/LAT-Korean-Patch-v1.0.zip)

[Releases](https://github.com/m4k2g1p9-coder/lat-korean-patch/releases)에서도 받을 수 있습니다.

## 설치

1. 게임을 완전히 종료합니다.
2. ZIP을 새 폴더에 모두 풉니다. 안에 든 `data.zip`은 풀지 않습니다.
3. `설치.cmd`를 실행합니다. Steam 라이브러리에서 게임 폴더를 자동으로 찾고, 못 찾으면 경로를 묻습니다.
4. 처음 실행하면 나오는 언어 선택 화면(또는 타이틀·옵션의 언어 메뉴)에서 '한국어'를 고릅니다.

되돌리려면 `원상복구.cmd`를 실행합니다. Steam 업데이트 전에는 먼저 원상복구하세요. 게임 버전이 달라 설치가 멈추면 패치도 새 버전이 필요합니다.

## 설치기 구조

ZIP에는 게임 데이터가 들어 있지 않습니다. `data.zip`에는 바뀌는 파일마다 원본 대비 차분(B4K1 형식)과 SHA-256 목록(`manifest.json`)만 있습니다.

- `patch.ps1 -Mode Install`: 원본 SHA-256을 확인하고 임시 파일로 한글 파일을 만든 뒤, 해시가 맞을 때만 원본을 `_ko_patch_backup`에 보관하고 교체합니다. 버전이 다른 파일이 하나라도 있으면 아무것도 바꾸지 않습니다.
- `patch.ps1 -Mode Restore`: 백업을 되돌리고 패치가 추가한 파일만 지웁니다.
- `patch.ps1 -Mode Check`: 상태만 보여 줍니다.
- `tools/kpkg.py`: 원본 폴더와 패치 결과 폴더에서 `data.zip`을 만드는 도구입니다.

설치기는 Windows 기본 PowerShell 5.1만 사용합니다.

## 라이선스

한글 글꼴은 Noto 글꼴(SIL Open Font License 1.1)을 씁니다. 비공식 팬 번역이며, 원작의 모든 권리는 원 저작권자에게 있습니다.

오류는 [Issues](https://github.com/m4k2g1p9-coder/lat-korean-patch/issues)로 알려 주세요.
