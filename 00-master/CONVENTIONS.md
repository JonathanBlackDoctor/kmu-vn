# 00-master/CONVENTIONS.md

> **모든 모듈 .md 작업 및 코드 작업이 따라야 하는 공통 규칙.**
> 마스터 플랜과 충돌 시 마스터 플랜이 우선한다.

---

## 1. .md 모듈 헤더 양식 (필수)

모든 모듈 .md 최상단에 다음 YAML 프론트매터를 둔다:

```markdown
---
module: H1-cha-serin
hierarchy: 1
depends-on:
  - 00-master/MASTER-PLAN.md
  - 00-master/CONVENTIONS.md
  - 02-characters/goo-yunmo.md
outputs:
  - 차세린 캐릭터 시트
  - 차세린 스프라이트 표정 8종 명세
  - 차세린 루트 트루엔딩 트리거 조건
status: draft
---
```

`status` 값: `draft` → `in-progress` → `review` → `done`

---

## 2. 작업 단위 원칙

- **하나의 .md = 하나의 책임 (Single Responsibility)**
- 다른 모듈의 영역을 침범하지 않는다
- 작업 결과는 정해진 파일에만 쓴다
- 다른 모듈의 .md를 수정해야 한다고 판단되면, 작업 끝에 "변경 제안" 섹션에 기록만 하고 직접 수정 금지

---

## 3. 텍스트/시나리오 컨벤션

### 3.1 화자 표기

```
[차세린] (미소 지으며) 안녕? 처음 보는 얼굴이네.
[구윤모 모놀로그] 어... 진짜 미인이시다. 저런 분이랑 같이...
[구윤모] 안녕하세요!
[지문] 강의실 문이 끼익 소리를 내며 열렸다.
```

### 3.2 모놀로그/지문 구분

- `[캐릭터명] (감정/행동) 대사` — 일반 대사
- `[캐릭터명 모놀로그] 내면 독백` — 1인칭 모놀로그 (구윤모 한정으로 자주 사용)
- `[지문] 서술` — 3인칭 서술
- `[SFX: 카톡 알림]` — 효과음 큐
- `[BG: 강의실_낮]` — 배경 변경 큐
- `[CG: 차세린_첫만남]` — 이벤트 CG 큐
- `[BGM: 일상]` — BGM 변경 큐

### 3.3 변태 망상 시퀀스 페어 룰

`[구윤모 모놀로그]` 안에서 망상 폭주 시 반드시 **자기자각 → 정상복귀** 페어를 둔다. 단독 폭주 금지.

```
[구윤모 모놀로그] (망상 시작) ...아니 잠깐, 차세린 누나 가운 단추가 살짝...
[구윤모 모놀로그] (자기자각) ...아 미친. 내가 지금 무슨 생각을. 시발 정신 차려라.
[구윤모 모놀로그] (정상복귀) 환자 차트만 봐. 차트만.
```

페어 빈도: **챕터당 1~2회**, 그 이상 금지.

### 3.4 구윤모 말투 룰 (카톡 분석 반영)

- 평균 짧음 (대사 1줄 평균 15자 이하 지향)
- 친구 사이: "ㅇㅇ", "ㄱㄱ", "ㅇㅋ", "ㄴㄴ", "ㄷㄷ" 자주
- 어미: "~는데", "~지?", "~임?", "~잖아", "~던데", "~겠다"
- ㅋ 폭격: 친구 카톡엔 ㅋㅋㅋㅋ 자주, 히로인에겐 절제
- ㅎ/ㅠ는 거의 안 씀 (시크함)
- 이모지 거의 안 씀
- 처음 만난 사이엔 존댓말 ("안녕하세요!"), 친해지면 빠르게 반말화

### 3.5 히로인 말투 차별화

- **차세린**: 차분, 어른, "~군요", "~네", 학술적 톤 가끔
- **윤하정**: 동기 반말, 츤데레 ("~잖아", "~거든?"), 똑똑한 척 가끔
- **한설**: 조용, 살짝 어른 ("~예요", "~죠"), 말끝 흐림
- **나서윤**: 약간 도시적, "~ㅇㅇ?", 카톡 답장이 짧고 늦음 (의도적), 차도녀 톤
- **장유나**: 직진 후배, "선배~!", 활기, "~거든요!", 이모지 자주

---

## 4. 분기/호감도 변수 명명

```javascript
flags: {
  affection_H1: 0,    // 차세린 호감도 0~100
  affection_H2: 0,    // 윤하정
  affection_H3: 0,    // 한설
  affection_H4: 0,    // 나서윤
  affection_H5: 0,    // 장유나
  
  // 이벤트 플래그
  flag_anatomy_first_done: false,
  flag_seoyoon_late_reply_count: 0,  // 거절 엔딩 트리거
  flag_seorin_late_night_lab: false,
  // ...
}
```

호감도 변동은 시나리오에서 명시:
```
[CHOICE]
- 자신 있게 말한다 → +5 H1
- 머뭇거린다 → +1 H1
- 농담으로 넘긴다 → -2 H1
[/CHOICE]
```

---

## 5. 파일 명명 규칙

### 5.1 이미지

```
sprites/
  yunmo_default.webp           # 평소
  yunmo_smile.webp             # 미소
  yunmo_blush.webp             # 홍조
  yunmo_panic.webp             # 당황
  yunmo_sad.webp               # 슬픔
  yunmo_serious.webp           # 진지
  yunmo_perv.webp              # 변태 망상 (눈빛 흐림)
  yunmo_recover.webp           # 자기자각 (놀란 얼굴)
  
  serin_default.webp
  serin_smile.webp
  ... (히로인 5명 각각 8종)

bg/
  bg_lecture_day.webp
  bg_anatomy_lab.webp
  bg_dongsan_lobby.webp
  ...

cg/
  cg_serin_first_meet.webp     # 워터마크 가려지는 버전 (게임용)
  cg_serin_first_meet_full.webp # 워터마크 잘라낸 버전 (CG 갤러리용)
  ...
```

### 5.2 사운드

```
bgm/
  bgm_main_theme.mp3
  bgm_daily.mp3
  bgm_comic.mp3
  bgm_tension.mp3
  bgm_romantic.mp3
  bgm_sad.mp3
  bgm_climax.mp3
  bgm_katalk.mp3

sfx/
  sfx_click.mp3
  sfx_katalk_notify.mp3
  sfx_pageturn.mp3
  ...
```

### 5.3 영상

```
video/
  video_opening.mp4
  video_meet_serin.mp4
  video_meet_hajeong.mp4
  video_meet_seol.mp4
  video_meet_seoyoon.mp4
  video_meet_yuna.mp4
  video_true_serin.mp4
  ...
  video_reject_seoyoon.mp4     # 거절 엔딩
```

---

## 6. 코드 컨벤션 (TypeScript)

- TypeScript strict mode
- 모든 export에 명시적 타입
- 함수형 컴포넌트, hooks
- 매직 스트링 금지 → const enum 또는 const 객체
- 시나리오 스크립트는 코드와 분리 (`/scenes/*.json` 또는 `*.scene.ts`)
- 절대 import 경로: `@/engine/...`, `@/scenes/...`

---

## 7. 저작권/사생활 가드레일

- 카톡 원문은 게임에 그대로 노출하지 않는다
- 카톡 빈번 사건은 일반화하여 픽션화 (예: "친구가 OO에서 술 먹다 사고" → 게임에선 "동기 회식에서 일어난 해프닝")
- 실명 친구 이름 사용 금지 (게임 내 동기는 모두 가공된 이름)
- 차세린 등 가명 히로인은 실존 인물과 머리스타일·소속 등 1단계 이상 변형
- 의대명(계명대), 병원명(동산의료원), 지명(성서, 분당) 사용은 OK (사용자 본인 의대 + 본인 출신지)

---

## 8. 12세 등급 가드레일

- 노출 묘사 X
- 폭력 묘사 X (해부학 카데바도 직접 시각화 X — 분위기/소품으로만)
- 음주 OK (의대생 회식 자연스러움) 단 만취/추태 폭주 X
- 욕설: "시발", "ㅁㅊ" 정도까지 OK, 그 이상 X
- 변태 망상은 텍스트만 + 자기자각 페어 필수 + 챕터당 1~2회

---

## 9. 빌드/CI 룰

- 모든 PR (또는 push to main)은 GitHub Actions 통과해야 함
- 통과 조건:
  1. `npm run build` 성공
  2. `npm run lint` 0 에러
  3. `npm run test` 통과
  4. 빌드 검증 스크립트 (자산 누락, 분기 도달성) 통과
  5. Playwright E2E (랜덤 1개 엔딩 자동 플레이) 통과

---

## 10. PROGRESS-TRACKER.md 업데이트

매 작업 완료 시 `00-master/PROGRESS-TRACKER.md`의 해당 항목 status 업데이트.
