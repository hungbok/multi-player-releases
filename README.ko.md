# MultiPlayer

<p align="center"><img src="https://raw.githubusercontent.com/hungbok/multi-player-releases/main/assets/icon.png" width="112" alt="MultiPlayer"></p>

[다운로드](https://github.com/hungbok/multi-player-releases/releases/latest) · [English](README.md) · [日本語](README.ja.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

영상을 2개에서 8개까지 한꺼번에 띄워 **똑같은 프레임**끼리 비교하는 Windows 프로그램입니다. 인코딩한 영상을 원본과 견주거나, 서로 다른 버전에서 어디가 어떻게 바뀌었는지 찾을 때 씁니다. 개발자: **HungBok**.

<p align="center"><img src="https://raw.githubusercontent.com/hungbok/multi-player-releases/main/assets/main-ko.png" width="820" alt="MultiPlayer 창"></p>

## 기능

- **어긋나지 않는 재생**: 모든 영상을 한 번에 그립니다. 하나라도 준비되지 않으면 모두 기다리므로 느려질 수는 있어도 서로 어긋나지 않습니다. 같은 **시간** 또는 같은 **프레임 번호**를 기준으로 맞춥니다. 프레임률이 다르거나 가변(VFR)인 영상도 됩니다.
- **끌어 놓기**: 원하는 칸에 영상을 끌어 놓습니다. 여러 개나 폴더를 놓으면 빈 칸을 채우고 칸을 늘립니다. 이름을 끌면 자리를 바꾸고, 칸 사이의 선을 끌면 크기를 바꿉니다.
- **세 가지 보기**: 나란히, 두 영상을 겹치고 선으로 나누기, 하나만 크게 보고 숫자 키로 바꾸기. 확대와 이동은 모든 영상에 똑같이 적용됩니다.
- **차이 보기**: 기준 영상과 다른 부분만 밝게, 1~32배로 키워서 보여 줍니다. 색 그대로 또는 히트맵으로 볼 수 있습니다.
- **전체 분석**: 영상 전체를 훑어 달라진 구간을 타임라인에 표시하고 `N` 키로 바로 이동합니다. 자막 한 단어 같은 작은 변화도 화질 저하와 구분해 찾습니다.
- **숫자로 확인**: 프레임마다 PSNR과 SSIM(밝기 기준, FFmpeg과 같은 방식), 프레임 종류(I/P/B)와 크기, 비트레이트를 보여 줍니다.
- **오프셋**: 앞부분 길이가 다른 버전은 한 영상만 프레임 단위로 밀어 맞춥니다.
- 구간 반복, 0.1~4배속, 들을 영상과 오디오 트랙 고르기, 화면과 프레임을 PNG로 저장, 전체 화면을 지원합니다.
- MP4, MKV, MOV, AVI, WebM, TS 등 FFmpeg이 읽는 형식과 H.264, HEVC, AV1, VP9, ProRes 등을 지원합니다. 그래픽 카드로 디코딩하고, 할 수 없는 형식은 CPU로 처리합니다. HDR은 일반 화면에 맞춰 보여 줍니다.
- **그대로 이어서**: 열었던 영상과 위치, 창의 크기와 자리, 칸 크기, 모든 설정을 기억해 다음에 똑같이 엽니다.
- 5개 언어(한국어·영어·일본어·중국어 간체·번체)를 지원합니다.

<p align="center"><img src="https://raw.githubusercontent.com/hungbok/multi-player-releases/main/assets/split-en.png" width="820" alt=""></p>

## 설치

1. Windows 10(1809)/11 64비트가 필요합니다.
2. [Releases](https://github.com/hungbok/multi-player-releases/releases/latest)에서 `MultiPlayer-Setup-x.y.z.exe`를 받아 실행합니다. 현재 사용자용으로 설치되며 관리자 권한이 필요 없습니다.
3. 코드 서명이 없어 SmartScreen 안내가 나올 수 있습니다. **추가 정보 → 실행**을 누르세요. 이 페이지에서 받은 파일만 사용하세요.

## 업데이트

시작할 때와 4시간마다 새 버전을 확인해 이 페이지에서 미리 받아 둡니다(설정에서 끌 수 있습니다). 창 위의 **다시 시작하여 업데이트**를 누르면 바로 바뀌고, 누르지 않으면 프로그램을 닫을 때 조용히 설치됩니다. 받은 파일은 SHA-256으로 확인합니다.

## 단축키

| 키 | 동작 |
| --- | --- |
| `Space` | 재생 / 일시정지 |
| `← →` | 1프레임 (Shift 10프레임, Ctrl 5초) |
| `1 … 8, Tab` | 영상 고르기 |
| `Q / W / E` | 나란히 / 겹쳐서 / 하나씩 |
| `D` | 기준 영상과의 차이 |
| `A, N, Shift+N` | 전체 분석, 다음 차이, 이전 차이 |
| `R` | 고른 영상을 기준으로 |
| `, .` | 고른 영상만 1프레임씩 옮기기 |
| `T` | 시간 / 프레임 기준 바꾸기 |
| `휠, Z, 0` | 확대, 원래 크기, 맞춤 |
| `[ ] \` | 구간 시작, 끝, 해제 |
| `I` | 영상 정보 |
| `Ctrl+G` | 시간이나 프레임으로 이동 |
| `Ctrl+S` | 화면 저장 |
| `F11` | 전체 화면 |

## 개인정보

영상은 이 PC 안에서만 처리합니다. 인터넷 연결은 업데이트 확인뿐이며 GitHub의 작은 파일 하나를 읽습니다. 다른 다운로드와 마찬가지로 GitHub는 접속한 IP 주소를 알 수 있습니다. 설정은 `%APPDATA%\MultiPlayer`에 있습니다.

## 알아 두기

- 4K 영상 여러 개는 그래픽 카드 메모리를 많이 씁니다. 그래픽 카드가 다른 일로 바쁘면 설정에서 하드웨어 디코딩을 끄거나 다른 그래픽 카드를 고르는 편이 빠를 수 있습니다.
- 크기가 다른 영상은 기준 영상의 크기에 맞춰 비교합니다.
- Dolby Vision 정보는 쓰지 않으므로 프로필 5 영상은 색이 다르게 보입니다.
- 프로그램에 들어 있는 오픈 소스의 라이선스는 설치 폴더의 `THIRD-PARTY-NOTICES.txt`에 있습니다.
