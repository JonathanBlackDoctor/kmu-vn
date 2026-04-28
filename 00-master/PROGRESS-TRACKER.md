# 00-master/PROGRESS-TRACKER.md

> 모든 모듈 진행 상황을 한 눈에. 작업 완료 시 즉시 업데이트.

**범례**: ⬜ 미시작 | 🟦 작업중 | 🟨 검토대기 | ✅ 완료 (1차 골격)

---

## 현재 상태: **W1~W6 모든 .md 골격 완성 (1차)**

다음 단계: 사용자 검증 → Claude Code 시나리오 풀 텍스트 작성 → 이미지/영상/사운드 생성

---

## W1: 기반 (위계 1)

### 01-research
- ✅ `01-research/kmu-medical-school.md` — 골격 (Claude Code가 채울 영역)
- ✅ `01-research/medical-life-realism.md` — 골격
- ✅ `01-research/reference-vn-analysis.md` — 골격

### 02-characters
- ✅ `02-characters/goo-yunmo.md` — 카톡 분석 결과 풀 반영
- ✅ `02-characters/side-characters.md` — 동기 4명, 교수 3명, 단톡 명세
- ✅ `02-characters/heroines/H1-cha-serin.md`
- ✅ `02-characters/heroines/H2-yoon-hajeong.md`
- ✅ `02-characters/heroines/H3-han-seol.md`
- ✅ `02-characters/heroines/H4-na-seoyoon.md` ⚠️ 거절 엔딩 메커니즘 명세 포함
- ✅ `02-characters/heroines/H5-jang-yuna.md`

### 03-story (1차)
- ✅ `03-story/STORY-BIBLE.md` — 세계관, 시간선, 톤
- ✅ `03-story/BRANCH-GRAPH.md` — 15개 엔딩 매트릭스 + 알고리즘

---

## W2: 시나리오 (위계 2) — 비트 시트 골격

- ✅ `03-story/route-common.md` — 프롤로그 + Ch.1~5 비트 시트
- ✅ `03-story/route-H1-cha-serin.md` — Ch.6 + 4종 엔딩
- ✅ `03-story/route-H2-yoon-hajeong.md` — Ch.6 + 4종 엔딩
- ✅ `03-story/route-H3-han-seol.md` — Ch.6 + 3종 엔딩 (BAD 없음)
- ✅ `03-story/route-H4-na-seoyoon.md` ⚠️ 거절 카톡 엔딩 8단계 연출 명세
- ✅ `03-story/route-H5-jang-yuna.md` — Ch.6 + 트루 엔딩
- ✅ `03-story/route-female-pc.md` — 서브 모드 4챕터 + 3종 엔딩

> ⚠️ **W2 다음 작업**: 위 골격을 Claude Code가 풀 텍스트(대사·지문·선택지)로 확장.

---

## W3: 이미지/영상 프롬프트 (위계 3)

- ✅ `04-image-prompts/PROMPT-GUIDE.md` — 작성 규칙
- ✅ `04-image-prompts/sprites/sprite-list.md`
- ✅ `04-image-prompts/backgrounds/bg-list.md` — 배경 15장
- ✅ `04-image-prompts/event-cgs/cg-list.md` — 이벤트 CG 20장
- ✅ `04-image-prompts/veo-videos/video-list.md` — VEO 영상 12개

### 사용자 직접 작업 (W3 본 작업)
- ⬜ Gemini Nano Banana 2로 이미지 생성 (~98장)
- ⬜ 이미지 후처리 (CG 갤러리용 워터마크 crop)
- ⬜ VEO 3.1 Fast로 영상 생성 (12개)

---

## W4: 엔진/UI (위계 4)

- ✅ `05-ui-design/UI-SPEC.md`
- ✅ `05-ui-design/COLOR-TOKENS.md`
- ✅ `05-ui-design/ANIMATION-SPEC.md`
- ✅ `06-engine/ARCHITECTURE.md`
- ✅ `06-engine/SCENE-FORMAT.md`
- ✅ `06-engine/STATE-SCHEMA.md`

### 다음 작업 (W4 코드)
- ⬜ 엔진 코드 스켈레톤 (`src/engine/`)
- ⬜ UI 컴포넌트 (`src/ui/`)
- ⬜ 카톡 메신저 컴포넌트
- ⬜ CG/BGM/엔딩 갤러리 컴포넌트

### 사용자 직접 작업
- ⬜ BGM 8트랙 큐레이션 (DOVA-Syndrome 등)
- ⬜ SFX 라이브러리 수집

---

## W5: 콘텐츠 통합 (위계 5)

- ✅ `07-content-integration/INTEGRATION-PLAN.md`
- ⬜ 시나리오 .md → 씬 JSON 변환 도구 (Claude Code 작성)
- ⬜ 이미지/사운드 자산 폴더 정리 + 매니페스트
- ⬜ 모든 씬 통합 후 풀 플레이 검증

---

## W6: QA + 배포 (위계 6)

- ✅ `08-qa-deployment/QA-PLAN.md`
- ✅ `08-qa-deployment/DEPLOYMENT.md`
- ⬜ Playwright E2E 테스트 작성 (15개 엔딩)
- ⬜ 빌드 검증 스크립트
- ⬜ GitHub Actions 워크플로우
- ⬜ 모바일 반응형 QA
- ⬜ 성능 최적화
- ⬜ GitHub Pages 활성화 + 도메인
- ⬜ **출시** 🎉

---

## 사용자 검증 대기 항목 (각 모듈 하단 체크리스트)

각 .md 파일 하단에 [ ] 체크리스트 있음. 우선순위:

1. **02-characters/goo-yunmo.md §7** — 자취 vs 기숙사, 카톡 패턴, 보직, 본가 이동 등
2. **02-characters/heroines/H1~H5 §13** — 가명/시각모티브/연령차/출신지
3. **03-story/STORY-BIBLE.md §10** — 게임 제목 확정 등
4. **03-story/BRANCH-GRAPH.md §8** — 15개 엔딩 분포

---

## 상시

- ⬜ 카톡 분석 결과를 사용자가 검증
- ⬜ `00-master/CHANGELOG.md` 변경 발생 시 기록
- ⬜ 매주 진행률 리뷰
