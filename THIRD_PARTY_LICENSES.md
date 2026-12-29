# 외부 자료 라이선스

## 아이콘: Lucide 1.94.0 (https://github.com/lucide-icons/lucide)

일부 아이콘은 Feather에서 왔습니다. 아래는 원문입니다.

```
ISC License

Copyright (c) 2026 Lucide Icons and Contributors

Permission to use, copy, modify, and/or distribute this software for any
purpose with or without fee is hereby granted, provided that the above
copyright notice and this permission notice appear in all copies.

THE SOFTWARE IS PROVIDED "AS IS" AND THE AUTHOR DISCLAIMS ALL WARRANTIES
WITH REGARD TO THIS SOFTWARE INCLUDING ALL IMPLIED WARRANTIES OF
MERCHANTABILITY AND FITNESS. IN NO EVENT SHALL THE AUTHOR BE LIABLE FOR
ANY SPECIAL, DIRECT, INDIRECT, OR CONSEQUENTIAL DAMAGES OR ANY DAMAGES
WHATSOEVER RESULTING FROM LOSS OF USE, DATA OR PROFITS, WHETHER IN AN
ACTION OF CONTRACT, NEGLIGENCE OR OTHER TORTIOUS ACTION, ARISING OUT OF
OR IN CONNECTION WITH THE USE OR PERFORMANCE OF THIS SOFTWARE.

---

The following Lucide icons are derived from the Feather project:

airplay, alert-circle, alert-octagon, alert-triangle, aperture, arrow-down-circle, arrow-down-left, arrow-down-right, arrow-down, arrow-left-circle, arrow-left, arrow-right-circle, arrow-right, arrow-up-circle, arrow-up-left, arrow-up-right, arrow-up, at-sign, calendar, cast, check, chevron-down, chevron-left, chevron-right, chevron-up, chevrons-down, chevrons-left, chevrons-right, chevrons-up, circle, clipboard, clock, code, columns, command, compass, corner-down-left, corner-down-right, corner-left-down, corner-left-up, corner-right-down, corner-right-up, corner-up-left, corner-up-right, crosshair, database, divide-circle, divide-square, dollar-sign, download, external-link, feather, frown, hash, headphones, help-circle, info, italic, key, layout, life-buoy, link-2, link, loader, lock, log-in, log-out, maximize, meh, minimize, minimize-2, minus-circle, minus-square, minus, monitor, moon, more-horizontal, more-vertical, move, music, navigation-2, navigation, octagon, pause-circle, percent, plus-circle, plus-square, plus, power, radio, rss, search, server, share, shopping-bag, sidebar, smartphone, smile, square, table-2, tablet, target, terminal, trash-2, trash, triangle, tv, type, upload, x-circle, x-octagon, x-square, x, zoom-in, zoom-out

The MIT License (MIT) (for the icons listed above)

Copyright (c) 2013-present Cole Bemis

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## Uiverse
화면의 단추, 카드, 스위치, 탭, 입력칸, 슬라이더, 진행 막대, 상태 표시는 Uiverse 공식 공개 저장소(https://github.com/uiverse-io/galaxy, 커밋 `adbd2ad`, MIT)의 디자인을 WPF로 다시 만든 것이다. 작성자 이름과 허가 문구는 `src/HoDolHEVCStudio.ps1` 안의 주석에도 있어 배포하는 실행 파일에 함께 들어간다. 지우지 않는다.

| 키 | 원본 (작성자 / 파일) | 가져온 점 | WPF에서 바꾼 점 | 적용 위치 |
| --- | --- | --- | --- | --- |
| `UvBtnPrimary` | AlimurtuzaCodes / Buttons/average-liger-0 | 세로 보라 그라데이션, 안쪽 윗줄 1px 빛, 아랫줄 어두운 띠, 올리면 고리와 떠오름 | 180px 글로우와 별 제거, 떠오름 1px, 고리 2px | `BtnStart`(전체 인코딩). 그라데이션은 여기만 |
| `UvBtn` | VassoD / Buttons/hard-panther-41 | 옅은 1px 테두리, 올리면 흰 막만 짙어짐 | 배경 흐림과 밑줄 제거, 단색 면, 누르면 1px 내려감 | `BtnBase`와 그것을 잇는 `BtnSmall`, `BtnTiny` |
| `UvBtnDanger` | hamoode-taha-04 / Buttons/red-cobra-61 | 평소에는 테두리, 올리면 빨강으로 채움 | 네온 그림자와 크기·자간 변화 제거 | `BtnStop` |
| `UvModeCard` | Yaya12085 / Radio-buttons/silent-liger-85 | 2px 강조 테두리, 모서리 표시가 커지며 나타남, 올리면 빈 동그라미 | 오른쪽 위로 옮기고 체크 추가, 테두리를 겹친 막으로 처리해 내용이 밀리지 않음 | 모드 카드 A~I |
| `UvSwitch` | PriyanshuGupta28 / Toggle-switches/new-dog-15 | 안쪽 3px 손잡이, 단색 보라 켜짐, 올림 색 | 기존 크기 40x22, 색 전환을 겹친 막의 투명도로 | `Switch` 전부 |
| `UvFocus` | 위와 같음 | 초점일 때 바깥 고리 | 키보드로 옮길 때만 보임 | 단추, 카드, 스위치, 탭 |
| `UvSeg`, `UvSegRow` | Yaya12085 / Radio-buttons/rude-mouse-79 | 받침 안에서 고른 칸만 단색 면, 굵은 글씨, 0.15초 | 어두운 받침, 보라 칸, 1px 테두리 | `Seg`, `SegRow` |
| `UvSideTab` | Pradeepsaranbishnoi / Radio-buttons/heavy-dragonfly-92 | 글자색과 별도로 움직이는 선택 표시, 0.25초 ease-out | 미끄러지는 알약 대신 밑줄이 가운데에서 펴짐 | 오른쪽 탭 `SideTab` |
| `UvSlider` | Galahhad / Inputs/happy-dodo-17, satisshTechie / Inputs/sharp-hound-14 | 올리면 막대가 굵어짐(앞), 손잡이 둘레의 옅은 원(뒤) | 손잡이 14px, 4→6px, 보라 | 모든 `Slider` |
| `UvTextBox` | benjimich / Inputs/lucky-baboon-4 | 초점이면 보라 2px 테두리와 더 어두운 바탕 | 테두리를 겹쳐 글자가 밀리지 않음, `InputBg` 유지 | 모든 `TextBox`, `MultiBox` |
| `UvProgress`, `UvRowProgress` | gagan-gv / loaders/yellow-panther-46, vk-uiux / loaders/neat-goat-26 | 채움과 같은 색의 옅은 통로(앞), 지나가는 밝은 띠(뒤) | 폭은 실제 값, 띠는 흰색 최대 26%, 2.4초, 20fps | `PbCurrent`는 움직임, `PbOverall`과 목록 줄은 움직임 없음 |
| `UvSpinner` | mrhyddenn / loaders/massive-newt-28 | 1.2초에 한 바퀴 도는 고리 | 10px, 글자색 호, 20fps | 상태 열 '분석 중', '인코딩 중' |
| `UvDone` | elijahgummer / Checkboxes/foolish-bulldog-87 | 선이 그려지는 체크 | 초록 원, 0.35초, 한 번 | 상태 열 '완료'(멈춘 그림), 완료 요약 창(`Tag="draw"`) |

빈 목록의 점선 상자는 Yaya12085 / Forms/nasty-wolverine-41 의 모양을 참고했다.

```
MIT License

Copyright (c) 2023 Uiverse.io

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
