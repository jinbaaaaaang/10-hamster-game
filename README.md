# 🐹 10 HAMSTER GAME 🐹
**Select two hamsters whose numbers sum to 10!**

[![Demo Video](https://img.youtube.com/vi/2CZJEuAVNBw/maxresdefault.jpg)](https://youtu.be/2CZJEuAVNBw)
[![Demo Video](https://img.shields.io/badge/▶_Demo_Video-YouTube-ffb6c1?style=for-the-badge&labelColor=ffb6c1)](https://youtu.be/2CZJEuAVNBw)

---

## Overview

**10 Hamster Game**은 Logisim-evolution으로 구현한 디지털 논리 회로 기반 퍼즐 게임입니다.  
4×10 격자에 배치된 햄스터들 중, **합이 10이 되는 두 햄스터를 골라내는** 게임입니다.  
모든 합이 10인 쌍을 선택하면 게임이 종료됩니다.

---

## Tech Stack

| 항목 | 내용 |
|------|------|
| 툴 | [Logisim-evolution v3.9.0](https://github.com/logisim-evolution/) |
| 파일 형식 | `.circ` (XML 기반 회로 파일) |
| 주요 소자 | DotMatrix, LED, Hex Digit Display, D Flip-Flop, Register, Decoder |

---

## How to Play

### 시작하기
1. **POR 버튼**을 누른 뒤 즉시 **START 버튼**을 누릅니다.

### 게임 진행
2. 방향 버튼 (`UP` / `DOWN` / `LEFT` / `RIGHT`)으로 커서를 이동하여 첫 번째 햄스터를 선택하고, **Select Number 버튼**을 누릅니다.
3. 같은 방법으로 두 번째 햄스터를 선택합니다.
4. **Sum Number 버튼**을 눌러 두 햄스터의 합이 10인지 확인합니다.
5. 합이 10인 쌍을 모두 선택하면 게임 종료입니다. 🎉

### 초기화
- 새 숫자를 선택하기 전에 **"Select Number Reset" 버튼**을 눌러 **First** 표시등이 켜졌는지 확인하세요.
- 게임 전체를 다시 시작하려면 **Game Reset 버튼**을 누르세요.

---

## Controls

| 버튼 | 기능 |
|------|------|
| `POR` | 전원 초기화 |
| `START` | 게임 시작 |
| `UP / DOWN / LEFT / RIGHT` | 커서 이동 |
| `Select Number` | 햄스터 선택 (첫 번째 / 두 번째) |
| `Sum` | 선택한 두 숫자의 합 확인 |
| `Select Number Reset` | 선택 초기화 (First 상태로 되돌림) |
| `Game Reset` | 게임 전체 초기화 |

---

## Circuit Components

회로는 다음 서브 모듈들로 구성됩니다:

- **`CursorController`** — 방향 입력에 따라 커서 위치를 제어
- **`displayHexLED`** / **`displayLED`** — 숫자 및 상태 표시
- **`decoder2to4`** / **`decoder3to8`** / **`decoder4to16`** — 위치 디코딩
- **`fruitsSelect`** — 햄스터(숫자) 선택 로직
- **`sum10`** — 두 선택값의 합이 10인지 검증
- **`blink_state`** / **`blockSel`** — 선택 상태 및 깜빡임 제어

---

## File Structure

```
10-hamster-game/
├── 10_hamster_game.circ   # Logisim-evolution 회로 파일
└── README.md
```

---

## Getting Started

1. [Logisim-evolution v3.9.0](https://github.com/logisim-evolution/logisim-evolution/releases)을 다운로드합니다.
2. `10_hamster_game.circ` 파일을 Logisim-evolution으로 엽니다.
3. 시뮬레이션을 실행하고 How to Play 순서에 따라 게임을 즐기세요!
