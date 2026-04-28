---
module: BRANCH-GRAPH
hierarchy: 1
depends-on:
  - 00-master/MASTER-PLAN.md
  - 03-story/STORY-BIBLE.md
  - 02-characters/heroines/H1~H5
outputs:
  - 전체 분기 그래프 (machine-readable)
  - 15개 엔딩 도달 조건
  - 빌드 검증 스크립트의 입력 데이터
status: draft
---

# 03-story/BRANCH-GRAPH.md

## 1. 분기 그래프 구조

```
[Title] → [Mode Select]
              ├─ "구윤모로 플레이" → [Prologue]
              └─ "구윤모와 플레이" → [Female PC Route]

[Prologue] → [Ch.1 공통] → [Ch.2 공통] → [Ch.3 공통] → [Ch.4 공통] → [Ch.5 평가]
                                                                          ├─ H1 1위 → [Ch.6 H1 분기] → 엔딩
                                                                          ├─ H2 1위 → [Ch.6 H2 분기] → 엔딩
                                                                          ├─ H3 1위 → [Ch.6 H3 분기] → 엔딩
                                                                          ├─ H4 1위 → [Ch.6 H4 분기] → 엔딩 ⚠️
                                                                          ├─ H5 1위 → [Ch.6 H5 분기] → 엔딩
                                                                          └─ All <30 → [홀로 여름] (단독 엔딩)
```

## 2. 엔딩 목록 (15개)

| 코드 | 엔딩명 | 분류 | 조건 |
|---|---|---|---|
| `END_H1_TRUE` | 차세린 트루 | TRUE | H1 1위 + ≥80 + 키 3개 통과 |
| `END_H1_HAPPY` | 차세린 해피 | HAPPY | H1 1위 + ≥60 + 키 2개 |
| `END_H1_NORMAL` | 차세린 노멀 | NORMAL | H1 1위 + ≥40 |
| `END_H1_BAD` | 차세린 배드 | BAD | H1 1위 + <40 |
| `END_H2_TRUE` | 윤하정 트루 | TRUE | H2 1위 + ≥80 + 키 3개 |
| `END_H2_HAPPY` | 윤하정 해피 | HAPPY | H2 1위 + ≥60 + 키 2개 |
| `END_H2_NORMAL` | 윤하정 노멀 | NORMAL | H2 1위 + ≥40 |
| `END_H2_BAD` | 윤하정 배드 | BAD | H2 1위 + <40 |
| `END_H3_TRUE` | 한설 트루 | TRUE | H3 1위 + ≥80 + 키 3개 |
| `END_H3_HAPPY` | 한설 해피 | HAPPY | H3 1위 + ≥60 + 키 2개 |
| `END_H3_NORMAL` | 한설 노멀 | NORMAL | H3 1위 + ≥40 |
| `END_H4_TRUE` | 나서윤 트루 | TRUE | H4 1위 + ≥80 + 키 3개 + late_reply ≤2 |
| `END_H4_NORMAL` | 나서윤 노멀 | NORMAL | H4 1위 + 50~79 |
| `END_H4_REJECT` | **나서윤 거절 카톡** ⚠️ | REJECT | **H4 1위 + <50 + late_reply ≥3** |
| `END_H5_TRUE` | 장유나 트루 | TRUE | H5 1위 + ≥80 + 키 3개 |

= 15개 엔딩 정확히.

> 참고: H3 BAD, H5 NORMAL/BAD는 의도적으로 제외 (분량 조절). H4의 BAD 자리를 거절 엔딩이 흡수.

## 3. 엔딩 데이터 (코드용 JSON)

```json
{
  "endings": [
    {
      "id": "END_H1_TRUE",
      "heroine": "H1",
      "type": "TRUE",
      "conditions": {
        "main_heroine": "H1",
        "affection_min": 80,
        "key_choices_required": 3
      },
      "video": "video_true_serin.mp4",
      "cg": "cg_serin_true",
      "bgm": "bgm_climax",
      "title": "차세린 트루 엔딩 — 분당의 봄"
    },
    {
      "id": "END_H4_REJECT",
      "heroine": "H4",
      "type": "REJECT",
      "conditions": {
        "main_heroine": "H4",
        "affection_max": 49,
        "late_reply_count_min": 3
      },
      "video": "video_reject_seoyoon.mp4",
      "cg": "cg_seoyoon_reject",
      "bgm": "bgm_sad",
      "title": "BAD ENDING — 답장이 늦어서",
      "special_dialogue": "REJECT_KAKAO_TEXT"
    }
    // ... 나머지 13개
  ]
}
```

## 4. 호감도 변동 표 (시나리오 작성 시 참조)

| 선택지 강도 | 변동값 | 빈도 |
|---|---|---|
| 매우 좋은 답변 (키 선택지) | +10 | 챕터당 1회 |
| 좋은 답변 | +5 | 챕터당 2~3회 |
| 평범한 답변 | +1 | 일반 |
| 부적절한 답변 | -2 | 일반 |
| 매우 부적절 | -5 | 챕터당 0~1회 |
| 늦장 답장 (H4 한정) | -3 + late_reply_count++ | 일반 |

총 가능 호감도: 5챕터 × (키1 + 좋은2 + 평범1) = 5×(10+10+1) = 105 → 80 도달 가능 (실제로는 다른 히로인에게도 점수가 나뉘므로 한 명에게 집중해야 80 가능)

## 5. 키 선택지 매트릭스

| 챕터 | H1 키 | H2 키 | H3 키 | H4 키 | H5 키 |
|---|---|---|---|---|---|
| Ch.2 | - | "괜찮아? 천천히 해" | "정말 죄송합니다" | - | - |
| Ch.3 | "공부 열심히 할게요" | - | - | - | "활기차네, 너" |
| Ch.4 | "괜찮으세요? 좀 쉬세요" | 족보 공유 | "선생님, 식사하셨어요?" | (답장 빠름 유지) | - |
| Ch.5 | - | - | - | (답장 빠름 유지) | "지금 자야 돼, 너도 자" |
| Ch.6 | "누나" 호칭 | "너랑 있으면 멍해져" | "와… 다른 분 같으세요" | (3개 키 통과) | "윤모라고 불러" |

## 6. 분기 결정 알고리즘 (Ch.5 종료 시)

```typescript
function determineMainHeroine(state: GameState): MainBranch {
  const aff = {
    H1: state.flags.affection_H1,
    H2: state.flags.affection_H2,
    H3: state.flags.affection_H3,
    H4: state.flags.affection_H4,
    H5: state.flags.affection_H5,
  };
  
  const max = Math.max(...Object.values(aff));
  
  // 모두 <30이면 단독 엔딩 — 단, MASTER-PLAN 검증 필요 (현재 15개 한정)
  if (max < 30) {
    return "ALL_LOW"; // 향후 16번째 엔딩 추가 시 활성
  }
  
  // 1위 결정 (동률 시 마지막에 +값 받은 히로인)
  const winner = findWinnerByLastIncrement(aff, state.flags.lastIncrementOrder);
  return winner; // "H1"~"H5"
}

function determineEnding(branch: MainBranch, state: GameState): EndingId {
  if (branch === "H4") {
    if (state.flags.affection_H4 < 50 && state.flags.late_reply_count >= 3) {
      return "END_H4_REJECT";
    }
    if (state.flags.affection_H4 < 50) return "END_H4_REJECT"; // fallback도 거절로
    if (state.flags.affection_H4 < 80) return "END_H4_NORMAL";
    if (countKeyChoices(state, "H4") >= 3) return "END_H4_TRUE";
    return "END_H4_NORMAL";
  }
  
  // 다른 히로인들
  const aff = state.flags[`affection_${branch}`];
  const keys = countKeyChoices(state, branch);
  
  if (aff >= 80 && keys >= 3) return `END_${branch}_TRUE`;
  if (aff >= 60 && keys >= 2) return `END_${branch}_HAPPY` as EndingId;
  if (aff >= 40) return `END_${branch}_NORMAL` as EndingId;
  return `END_${branch}_BAD` as EndingId;
}
```

## 7. 도달성 검증 (CI 빌드 시 실행)

빌드 시 자동 실행되는 검증:
1. 모든 15개 엔딩이 적어도 1개 경로로 도달 가능한지 확인
2. 모든 분기 노드가 어떤 엔딩으로든 종착하는지 확인 (고립 노드 없음)
3. 호감도 변수가 모든 경로에서 정의되어 있는지 확인

## 8. 사용자 검증

- [ ] 15개 엔딩 분포 OK?
- [ ] H4의 BAD가 거절 엔딩으로 흡수되는 구조 OK?
- [ ] 키 선택지 매트릭스 적정?
- [ ] "All <30" 단독 엔딩 추가할지 결정 (현재 비활성)
