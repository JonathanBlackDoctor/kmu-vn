---
module: UI-SPEC
hierarchy: 4
depends-on:
  - 00-master/MASTER-PLAN.md
  - 06-engine/ARCHITECTURE.md
outputs:
  - 모든 UI 화면 명세 (메뉴, 게임, 카톡, 갤러리)
  - 텍스트박스 정확한 치수
  - 모바일 반응형 룰
status: draft
---

# 05-ui-design/UI-SPEC.md

## 1. 디자인 토큰 (CSS 변수)

```css
:root {
  /* Color */
  --color-bg: #FFE4EC;             /* 메인 파우더 핑크 */
  --color-accent: #FFB8D1;         /* 핑크 액센트 */
  --color-accent-hover: #FFA0BD;
  --color-text: #3A2E3F;           /* 메인 텍스트 */
  --color-text-light: #6B5B70;
  --color-mint: #A8DADC;           /* 민트 강조 */
  --color-mint-dark: #7CC4C7;
  
  /* Textbox */
  --color-textbox-bg: rgba(58, 46, 63, 0.85);
  --color-textbox-text: #FFF8FA;
  --color-textbox-name: #FFE4EC;
  --color-textbox-name-bg: var(--color-mint);
  
  /* Layout */
  --textbox-bottom: 40px;
  --textbox-width: 86%;
  --textbox-height: 28%;
  --textbox-padding: 28px 40px;
  --textbox-radius: 16px;
  
  /* Typography */
  --font-main: 'Pretendard', -apple-system, sans-serif;
  --font-size-text: 22px;
  --font-size-name: 24px;
  --font-size-monologue: 21px;
  --line-height: 1.6;
  --letter-spacing: -0.2px;
  
  /* UI Controls */
  --btn-padding: 10px 20px;
  --btn-radius: 8px;
  --btn-bg: rgba(255, 184, 209, 0.9);
  --btn-bg-hover: rgba(255, 160, 189, 1);
  --btn-text: #3A2E3F;
  
  /* Animation */
  --transition-fast: 150ms ease;
  --transition-normal: 300ms ease;
  --transition-slow: 600ms ease;
  
  /* Z-index 레이어 */
  --z-bg: 0;
  --z-character: 10;
  --z-cg: 50;
  --z-textbox: 100;
  --z-controls: 110;
  --z-menu: 200;
  --z-modal: 300;
  --z-toast: 400;
}

@media (max-width: 768px) {
  :root {
    --textbox-bottom: 20px;
    --textbox-width: 92%;
    --textbox-height: 38%;
    --textbox-padding: 18px 24px;
    --font-size-text: 18px;
    --font-size-name: 20px;
    --font-size-monologue: 17px;
  }
}
```

## 2. 화면 구성 (메인 게임 화면)

```
┌────────────────────────────────────────────────────┐
│ [메뉴]                              [Auto Skip Save]│ <- 우상단/우하단 미니
│                                                    │
│                                                    │
│         [BG (1920×1080)]                          │
│                                                    │
│       [Character Layer]                           │
│                                                    │
│  ┌────┐                                           │
│  │이름│                                           │
│  ├──────────────────────────────────────────────┐│
│  │ 텍스트가 한 글자씩 타이핑되어 나옵니다...   ▼││
│  └──────────────────────────────────────────────┘│
│                                                    │
└────────────────────────────────────────────────────┘
```

### 2.1 텍스트박스 (확정 사양)

- 위치: 화면 하단 고정
- 너비: `var(--textbox-width)` (PC 86%, 모바일 92%)
- 높이: `var(--textbox-height)` (PC 28%, 모바일 38%)
- 좌우 중앙 정렬
- 하단 마진: `var(--textbox-bottom)` (PC 40px, 모바일 20px)
- 배경: `var(--color-textbox-bg)` (반투명 다크)
- 모서리: `var(--textbox-radius)` (16px)
- 텍스트 컬러: `var(--color-textbox-text)`
- 폰트: Pretendard, `var(--font-size-text)`, line-height 1.6

### 2.2 화자명 박스

- 텍스트박스 좌측 상단에서 살짝 튀어나옴 (top: -16px)
- 패딩: 6px 18px
- 배경: `var(--color-textbox-name-bg)` (민트)
- 텍스트: `var(--color-text)` (다크)
- 폰트: `var(--font-size-name)`, weight 600

### 2.3 모놀로그 스타일

- 화자명 박스 X
- 텍스트박스 자체는 동일하되, 텍스트 색이 약간 흐림 (#FFE4EC)
- 폰트: italic (모놀로그 표시)
- 좌측 상단에 "─ 구윤모의 마음 ─" 작은 라벨 (선택)

### 2.4 변태 망상 시 추가 효과

- `subtype: 'perv_start'`: 텍스트박스 배경 살짝 흔들림 (subtle wobble), 텍스트 색 핑크빛
- `subtype: 'self_aware'`: 화면 한 번 깜빡 (white flash 100ms), SFX `sfx_realize.mp3`
- `subtype: 'recover'`: 정상 모놀로그 톤으로 복귀

## 3. 미니 컨트롤 (우하단)

PC: 우하단 가로 일렬 5개 버튼
- Auto / Skip / Save / Load / Log / Settings(⚙)

모바일: 햄버거 메뉴(우상단) 토글 → 위 버튼 세로 일렬

각 버튼: 32×32px (PC), 28×28px (모바일), 둥근 사각형, 반투명 핑크 배경

## 4. 메인 메뉴 (타이틀 화면)

```
┌────────────────────────────────────────┐
│                                         │
│       [타이틀 로고 또는 텍스트]          │
│       성서로맨스: 본과 1학년의 봄         │
│                                         │
│                                         │
│         ▶ 새 게임                        │
│           이어하기                       │
│           갤러리                         │
│           환경설정                       │
│           종료                           │
│                                         │
│                            v0.1.0       │
└────────────────────────────────────────┘
```

- 배경: 캠퍼스 벚꽃 야경 (`bg_campus_night_blossom`)
- 메뉴 우측 정렬 (또는 중앙)
- 파스텔 핑크 액센트 + 화이트 텍스트
- 호버: 텍스트 좌측에 ▶ 추가, 배경 살짝 어두워짐
- 처음 진입 시 오프닝 무비 자동 재생 (1회 후 스킵 가능)

## 5. 모드 선택 화면

새 게임 누르면:

```
┌────────────────────────────────────────┐
│       플레이 모드 선택                   │
│                                         │
│   ┌─────────────┐    ┌─────────────┐   │
│   │             │    │             │   │
│   │ 구윤모으로   │    │ 구윤모와    │   │
│   │   플레이     │    │   플레이    │   │
│   │             │    │             │   │
│   │  (4시간)     │    │   (20분)   │   │
│   └─────────────┘    └─────────────┘   │
│                                         │
└────────────────────────────────────────┘
```

서브 모드 선택 시 → 이름 입력 화면 → 게임 시작.

## 6. 카톡 메신저 모달

풀스크린 모달. 모바일에서 자연스러운 채팅 UI.

```
┌────────────────────────────────────────┐
│ ←  차세린                          ⋮    │ <- 헤더
├────────────────────────────────────────┤
│                                         │
│  [차세린] 학생, 어제 잘 들어갔어요?     │
│   ─────  오후 10:23                     │
│                                         │
│                       오후 10:25 ─────  │
│                          네 잘 들어왔어요│
│                                              ↑
│  [차세린] 다음 견학도 화이팅 :)        │  내 메시지(우측)
│   ─────  오후 10:30                     │
│                                         │
│  ⏳ 답장 시간 25초                      │ <- ReplyTimer (H4 한정)
│                                         │
├────────────────────────────────────────┤
│  [선택지 1]                             │
│  [선택지 2]                             │
└────────────────────────────────────────┘
```

### 6.1 디자인 룰

- 카카오톡과 다른 색상 (라이선스 회피): 노란 배경 X → **파우더 핑크 배경**
- 메시지 버블: 본인은 우측 민트(`#A8DADC`), 상대는 좌측 화이트(`#FFFFFF`)
- 프로필 아이콘: 캐릭터 default 스프라이트의 얼굴만 추출한 원형 (사용자 후처리 필요)
- 등장 애니메이션: 메시지가 아래에서 위로 슬라이드 + 페이드 (300ms)
- 타이핑 인디케이터: "..." 점 3개 페이드 반복

### 6.2 ReplyTimer (H4 거절 트리거)

- 타이머 활성 시 화면 하단에 progress ring + 카운트다운
- 만료 시:
  - SFX `sfx_timer_out.mp3`
  - `late_reply_count++`
  - `affection_H4 -= 3`
  - 카톡에 "(답장하지 못함)" 회색 텍스트 표시
  - 다음 씬으로 자동 진행

## 7. 갤러리 화면

탭 구조: CG / BGM / 엔딩

### 7.1 CG 갤러리

- 그리드 4열 (PC), 2열 (모바일)
- 해금된 CG는 풀컬러, 미해금은 회색 자물쇠
- 클릭 → 풀스크린 보기 (워터마크 자른 `*_full.webp` 사용)
- 풀스크린에서 ←→ 키로 다음/이전 CG

### 7.2 BGM 갤러리

- 리스트 (트랙명 + 사용 챕터)
- 해금된 트랙만 재생 가능
- 재생 중인 트랙은 민트 배경 강조

### 7.3 엔딩 리스트

- 15개 슬롯 그리드
- 해금된 엔딩만 제목 + 썸네일 표시
- 클릭 → 엔딩 영상 + 텍스트 다시보기

## 8. 환경설정

- 음량 슬라이더 3종 (BGM/SFX/Voice)
- 텍스트 속도 라디오 4종
- 자동진행 딜레이 슬라이더 (1~5초)
- 텍스트박스 투명도 슬라이더
- "미열람 텍스트도 스킵 가능" 체크박스
- "애니메이션 줄이기" 체크박스 (접근성)
- "데이터 초기화" 버튼 (확인 모달 + 메타 데이터까지 삭제)

## 9. 애니메이션 룰

- 페이드 트랜지션: 300ms ease
- 슬라이드 트랜지션: 300ms ease-out
- 텍스트 타이핑: 글자당 30ms (보통), 15ms (빠름), 60ms (느림), 0ms (즉시)
- 캐릭터 등장: fade 또는 slide-from-side
- 캐릭터 깜빡임/표정 변경: 100ms 크로스페이드
- 페이지 전환: 500ms 페이드

상세 → `ANIMATION-SPEC.md`

## 10. 모바일 가로모드 강제

- 세로 감지 시 토스트: "가로로 회전해주세요 🔄"
- 게임은 일시정지

## 11. 사용자 검증

- [ ] 텍스트박스 디자인 (28% 높이) OK?
- [ ] 카톡 UI 핑크 배경 OK?
- [ ] 갤러리 4열 그리드 OK?
- [ ] 모바일 가로모드 강제 OK? (또는 세로 지원도)
