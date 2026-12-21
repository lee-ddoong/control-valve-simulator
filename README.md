# Control Valve 분해·조립 시뮬레이터

설치 없이 HTML 파일 하나로 실행되는 **컨트롤 밸브 3D 분해·조립 교육 프로그램**입니다.
휴대폰·태블릿·PC 브라우저에서 바로 열 수 있고, 인터넷이 없는 교육장 PC에서도 동작합니다.

▶ **바로 실행 (웹):** https://lee-ddoong.github.io/control-valve-simulator/
⬇ **파일 받기:** [Releases](https://github.com/lee-ddoong/control-valve-simulator/releases/latest) 에서 `control-valve-simulator.html` 다운로드

![메인 화면](docs/01_main.png)

## 주요 기능

| 기능 | 내용 |
|---|---|
| 밸브 3종 | Globe (Cage Guided) · Ball (2-Piece Floating) · Butterfly (Lug · Double Offset) |
| 사양 선택 | Size 1″~4″ (Butterfly 2″~4″), Rating 150# / 300#, Fail Action F.C / F.O / Double Acting |
| Actuator | Globe: Spring-Diaphragm (Long Bolt 예압 해제 절차 포함) / Ball·Butterfly: Scotch-Yoke 공압 Cylinder |
| 분해 모드 | 빛나는 부품을 눌러 실제 정비 순서대로 분해 (Globe F.C 26단계 등) |
| 조립 모드 | 분해의 역순으로 조립, 단계별 체결·교체 포인트 안내 |
| 부품 설명 | 부품별 이름(한/영), 역할, 점검 포인트 |
| 단면 보기 | 밸브를 잘라 유로·Trim·Piston·Spring 등 내부 구조 확인 |
| 현장 퀴즈 | 단계별 확인 질문과 해설 (잔압 확인, Cavity 압력, Long Bolt, Travel stop 등) |
| 탐색 모드 | 4–20 mA 입력신호 슬라이더로 Stroke·회전 동작 확인 |

| 현장 퀴즈 | 단면 보기 | 탐색 모드 (Ball) |
|---|---|---|
| ![퀴즈](docs/02_quiz.png) | ![단면](docs/03_section.png) | ![탐색](docs/04_ball.png) |

## 사용 방법

1. 위의 **바로 실행** 링크를 열거나, 받은 HTML 파일을 브라우저(Chrome·Edge·Safari)로 엽니다.
2. 처음 화면에서 Valve Type, Size, Rating, Fail Action을 고르고 **이 사양으로 시작**을 누릅니다.
3. 주황색으로 빛나는 부품(또는 **▶ 자동 실행**)을 눌러 한 단계씩 분해합니다.
4. 분해가 끝나면 상단 **조립**으로 역순 조립을 연습합니다.
5. **◐ 단면**, **◎ 투시**, **☰ 부품** 버튼으로 내부와 부품 설명을 확인합니다.

> 휴대폰에서는 웹 링크로 여는 것이 가장 편합니다. 내려받은 파일은 PC 브라우저에서 더블클릭하면 바로 실행됩니다.

## 주의 사항

- **교육용 프로그램입니다.** 실제 정비는 반드시 제조사 매뉴얼과 사내 작업 표준·안전 절차(PTW, LOTO 등)를 따르세요.
- 3D 형상은 구조 이해를 위한 단순화 모델이며 특정 제조사 제품이 아닙니다.
- Travel, Bench range, 공급 공기압, Butterfly 면간거리 등 일부 수치는 **예시값**입니다. 체결 토크는 제조사 규정값을 적용하세요.
- Flange 치수는 ASME B16.5, 면간거리는 ISA-75.08 / ASME B16.10 / API 609를 참고했습니다.

## 파일 구성

```
index.html               시뮬레이터 본체 (라이브러리 포함 단일 파일, 오프라인 동작)
docs/                    README 스크린샷
LICENSE                  MIT License
THIRD_PARTY_NOTICES.md   포함된 오픈소스(three.js) 라이선스
```

## 라이선스

MIT License — 자유롭게 사용·수정·배포할 수 있습니다. 포함된 three.js의 라이선스는 `THIRD_PARTY_NOTICES.md`를 참고하세요.
