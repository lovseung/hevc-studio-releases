# HoDol HEVC Studio

영상을 HEVC(H.265) 10비트 등으로 인코딩하는 Windows 프로그램의 배포 저장소입니다. 실행 파일과 업데이트 정보만 올립니다. v1.4.2까지의 이름은 Stacy HEVC Studio였습니다.

## 내려받기
처음 받을 때는 [v1.4.7](https://github.com/lovseung/hevc-studio-releases/releases/tag/v1.4.7)에서 하나를 고릅니다. 기능은 같습니다. 켜면 최신 버전으로 업데이트할 수 있습니다(3MB 이하).

| 파일 | 설명 |
|---|---|
| `HoDol_HEVC_Studio_Setup_v<버전>.exe` | 설치형 (관리자 권한 필요 없음) |
| `HoDol_HEVC_Studio_Portable_v<버전>.exe` | 설치 없이 바로 실행 |

- Windows 10/11용이며 ffmpeg가 들어 있어 따로 설치할 것이 없습니다.
- 코드 서명이 없어 처음 실행할 때 SmartScreen 창이 뜰 수 있습니다. [추가 정보] → [실행]을 누르면 됩니다.
- v1.4.3부터 자동 업데이트를 지원합니다. v1.4.2 이하는 한 번 직접 내려받아 주세요. 설치형은 그대로 실행하면 업데이트되고 설정이 유지됩니다.
- `update.json`은 프로그램이 새 버전을 확인할 때 읽는 파일입니다. 직접 내려받을 필요는 없습니다.

## 라이선스
- 들어 있는 ffmpeg / ffprobe 9.0.1은 GPL v3로 배포됩니다: [ffmpeg-LICENSE.txt](ffmpeg-LICENSE.txt), 소스: https://github.com/FFmpeg/FFmpeg/commit/bf1b838f2a
- 아이콘과 화면 디자인: [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md)

제작: HoDol
