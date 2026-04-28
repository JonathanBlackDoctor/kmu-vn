---
module: ANIMATION-SPEC
hierarchy: 4
depends-on:
  - 05-ui-design/UI-SPEC.md
outputs:
  - 모든 애니메이션의 정확한 스펙 (트리거, duration, easing)
status: draft
---

# 05-ui-design/ANIMATION-SPEC.md

## 1. 글로벌 룰

- 기본 easing: `ease` (`cubic-bezier(0.25, 0.1, 0.25, 1)`)
- duration 토큰:
  - `--transition-fast`: 150ms
  - `--transition-normal`: 300ms
  - `--transition-slow`: 600ms
- `prefers-reduced-motion: reduce` 시 모든 애니메이션을 0ms로 단축 (즉시 전환)

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}
```

## 2. 텍스트 타이핑

- 글자당 등장:
  - `slow`: 60ms
  - `normal`: 30ms
  - `fast`: 15ms
  - `instant`: 0ms (즉시 전체 표시)
- 사용자 클릭 시 즉시 전체 표시 (스킵)
- 다음 클릭으로 다음 명령 진행

## 3. 캐릭터 등장

- `transition: fade` → opacity 0→1, 300ms ease
- `transition: slide` → translateX(-30px)→0, opacity 0→1, 400ms ease-out
- 위치별 좌표 (1920×1080 기준):
  - left: x = 480
  - center: x = 960
  - right: x = 1440
- 모바일은 자동으로 스케일 조정

## 4. 캐릭터 표정 변경

같은 위치에서 스프라이트만 변경:
- 크로스페이드: 100ms
- 두 이미지 동시에 페이드 (이전: 1→0, 새것: 0→1)

## 5. 배경 트랜지션

- `fade`: 600ms ease
- `cut`: 0ms
- 챕터 전환 시 white flash 200ms 추가

## 6. CG 표시

- 등장: 풀스크린 페이드 인 500ms
- 표시 중: 스킵 가능 (클릭 시 다음 텍스트로)
- 닫힘: 페이드 아웃 400ms

## 7. 카톡 모달

- 모달 등장: 화면 우측에서 슬라이드 인, 400ms ease-out
- 메시지 등장:
  - 새 메시지 버블: 아래에서 위로 슬라이드(20px) + 페이드 인, 300ms ease-out
  - 첫 메시지부터 마지막까지 0.5~1.5초 간격 (메시지 텍스트 길이에 비례)
- 타이핑 인디케이터: "..." 점 3개가 0.4초마다 깜빡 (점 1→점2→점3 순차 페이드)
- 모달 닫힘: 우측으로 슬라이드 아웃 + 페이드, 300ms

## 8. ReplyTimer (H4 거절 핵심)

- ProgressRing: 60도/초 시계방향 채워짐 (남은 시간 비례)
- 마지막 5초:
  - 링 컬러 빨갛게 변환 (`--color-danger`)
  - 0.5초마다 살짝 펄스 (scale 1→1.05→1)
- 만료:
  - 링 fade out 200ms
  - 화면 하단 "답장 시기를 놓쳤습니다" 토스트 800ms 표시
  - SFX `sfx_timer_out.mp3`

## 9. 변태 망상 시퀀스 효과

| subtype | 효과 |
|---|---|
| `perv_start` | 텍스트박스 hue-rotate 살짝 (5deg, 핑크빛), 0.5초 wobble |
| `self_aware` | 화면 white flash 100ms (opacity 0.3 max), SFX `sfx_realize` |
| `recover` | 정상 톤 복귀, 0.3초 fade |

## 10. 메뉴 / 화면 전환

- 메뉴 항목 호버: 좌측 ▶ 표시 슬라이드 인 + 텍스트 색 살짝 강조, 150ms
- 화면 전환 (메뉴 → 게임 등): 500ms 페이드
- 모달 등장: 백그라운드 dim 300ms + 모달 슬라이드 in 300ms

## 11. 갤러리

- 그리드 항목 호버: scale 1.03, 200ms
- 풀스크린 보기: 그리드 → 풀스크린 모달 페이드 400ms
- 다음/이전 CG: 좌우 슬라이드 300ms

## 12. 엔딩 시퀀스 (특수)

### 거절 엔딩 (H4) 정확한 타이밍

```
[페이드 인 검은 화면] 0~500ms
[카톡 모달 등장] 500~900ms
[BGM 페이드 인 sad] 500~2500ms
[메시지 1번 등장] 1500ms ("답장이 너무 늦어서 미안해ㅠㅠ")
[메시지 2번 등장] 2400ms ("그날 만나서 얘기하고 시간 잘 보냈는데")
[메시지 3번 등장] 3400ms ("더 진행하기엔 무리가 있을거 같아..")
[메시지 4번 등장] 4500ms ("좋은 인연 만나길 바랄게 🥺🥺")
[2초 정지] 4500~6500ms
[화면 페이드 아웃 검은색] 6500~7500ms
[엔딩 타이틀 페이드 인 "BAD ENDING — 답장이 늦어서"] 7500~8500ms
[2초 표시] 8500~10500ms
[영상 video_reject_seoyoon.mp4 재생] 10500~17500ms (7초)
[엔딩 크레딧 텍스트] 17500ms~
[갤러리 해금 토스트] 엔딩 크레딧 시작 후 1초
```

### 트루엔딩 (5종 공통 구조)

```
[CG 페이드 인] 0~500ms
[BGM 클라이맥스 페이드 인] 0~2000ms
[모놀로그/대사 진행] 변동
[영상 페이드 인] 영상 시작
[영상 재생] 7초
[엔딩 타이틀 등장] 영상 끝 후 500ms
[크레딧 롤] ~30초
```

## 13. 사용자 검증

- [ ] 글자별 타이핑 속도 OK?
- [ ] 거절 엔딩 타이밍 (총 17.5초) 적정?
- [ ] reduced-motion 접근성 처리 OK?
