# 슬기 브라우저 설치 파일

AI 에이전트가 들어 있는 브라우저 **슬기 브라우저**(Seulgi Browser)의 설치 파일을 받는 곳입니다. 소스 코드는 여기 없습니다.

소개와 다운로드: **https://mc-kakadu.github.io/sg-browser-releases/**

**[최신 버전 내려받기](https://github.com/MC-kakadu/sg-browser-releases/releases/latest)**: 페이지 아래 Assets에서 내 컴퓨터에 맞는 파일을 받습니다.

| OS | 파일 | 설치 |
| --- | --- | --- |
| Windows | [Microsoft Store](https://apps.microsoft.com/detail/9NS69NSQ51R9) | Windows판은 Microsoft Store에서만 받습니다. Microsoft가 서명한 앱이라 경고 없이 설치되고 Store가 업데이트합니다. |
| macOS (Apple 실리콘, M1 이후) | `SG-Browser-<버전>-arm64.dmg` | dmg를 열고 SG Browser를 응용 프로그램 폴더로 끌어 놓기 |
| macOS (인텔) | `SG-Browser-<버전>-x64.dmg` | 위와 같음 |
| Linux (우분투·데비안) | `SG-Browser-<버전>-amd64.deb` | `sudo apt install ./SG-Browser-<버전>-amd64.deb` |
| Linux (페도라·openSUSE 등) | `SG-Browser-<버전>-x86_64.rpm` | `sudo dnf install ./SG-Browser-<버전>-x86_64.rpm` |

아직 코드 서명이 없는 테스트 빌드라서 처음 설치할 때 운영체제가 경고를 띄웁니다. 맥에서 막히면 시스템 설정 > 개인정보 보호 및 보안에서 "그래도 열기"를 누릅니다.

## 업데이트

새 버전이 나오면 브라우저가 알림을 띄웁니다. 메뉴(⋮)나 설정의 "업데이트"를 누르면 윈도우는 새 설치 파일을 받아 설치하고 다시 시작합니다. 맥과 리눅스(deb·rpm)는 이 페이지에서 새 파일을 받아 설치합니다.

`latest*.yml`과 `.blockmap` 파일은 업데이트 확인용이라 받지 않아도 됩니다.
