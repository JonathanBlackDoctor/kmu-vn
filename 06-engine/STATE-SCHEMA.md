---
module: STATE-SCHEMA
hierarchy: 4
depends-on:
  - 06-engine/ARCHITECTURE.md
  - 03-story/BRANCH-GRAPH.md
outputs:
  - 게임 상태 스키마 (저장/로드 호환)
  - localStorage 키 명세
status: draft
---

# 06-engine/STATE-SCHEMA.md

> 모든 저장 가능한 상태의 정확한 스키마.
> 변경 시 마이그레이션 필요 → `version` 필드로 관리.

## 1. 저장 슬롯 구조

| 키 (localStorage) | 내용 |
|---|---|
| `kmu-vn-autosave` | 자동저장 1슬롯 (Zustand persist) |
| `kmu-vn-save-1` | 수동저장 슬롯 1 |
| `kmu-vn-save-2` | 수동저장 슬롯 2 |
| `kmu-vn-save-3` | 수동저장 슬롯 3 |
| `kmu-vn-save-4` | 수동저장 슬롯 4 |
| `kmu-vn-save-5` | 수동저장 슬롯 5 |
| `kmu-vn-save-6` | 수동저장 슬롯 6 |
| `kmu-vn-settings` | 환경설정 |
| `kmu-vn-meta` | 갤러리 해금 등 영구 데이터 (게임 새로 시작해도 유지) |

## 2. 메인 게임 상태 (`SaveSlot` 타입)

```typescript
export interface SaveSlot {
  version: 1;
  savedAt: string;           // ISO 8601
  thumbnail?: string;        // dataURL, 슬롯 표시용 (BG 캡처)
  preview: {
    chapter: string;         // "Ch.3"
    sceneTitle: string;      // "동산병원 견학"
    timeInGame: string;      // "2026-04-08 14:30"
    excerpt: string;         // 마지막 대사 30자
    activeHeroine?: HeroineId; // 현재 1위 (UI 힌트, 결정 전이면 undefined)
  };
  flags: GameFlags;
  history: HistoryEntry[];
  currentSceneId: string;
  currentCommandIndex: number;
  audio: {
    bgmTrack: string | null;
    bgmTime: number;
  };
}

export interface GameFlags {
  // 호감도 (0~100)
  H1: number;
  H2: number;
  H3: number;
  H4: number;
  H5: number;
  
  // 동률 결정용 (마지막 +값 받은 순서)
  last_increment_order: HeroineId[];
  
  // 카톡 답장 시스템 (H4 거절 핵심)
  late_reply_count: number;
  
  // 키 선택지 통과 기록
  key_choices: {
    H1: string[];
    H2: string[];
    H3: string[];
    H4: string[];
    H5: string[];
  };
  
  // 진행 상태
  current_chapter: ChapterId;
  visited_scenes: string[];   // 백로그/스킵 가속
  
  // 챕터별 핵심 이벤트 플래그
  flag_anatomy_first_done: boolean;       // Ch.2 카데바 첫 대면 끝
  flag_dongsan_visit_done: boolean;       // Ch.3 견학 완료
  flag_seoyoon_first_meet: boolean;
  flag_first_kakao_serin: boolean;
  // ...
  
  // 서브 모드용
  mode: 'main' | 'female_pc';
  player_name?: string;       // female_pc 모드에서 사용자가 입력
}

export type ChapterId = 'prologue' | 'ch01' | 'ch02' | 'ch03' | 'ch04' | 'ch05' | 'ch06' | 'ending';
export type HeroineId = 'H1' | 'H2' | 'H3' | 'H4' | 'H5';

export interface HistoryEntry {
  speaker: string;
  text: string;
  type: 'dialogue' | 'monologue' | 'narration';
  sceneId: string;
  timestamp: number;
}
```

## 3. 환경설정 (`Settings` 타입)

```typescript
export interface Settings {
  version: 1;
  
  // 음량 (0~1)
  bgmVolume: number;
  sfxVolume: number;
  voiceVolume: number;       // 보이스 안 쓰지만 예약
  
  // 텍스트
  textSpeed: 'slow' | 'normal' | 'fast' | 'instant';
  autoAdvanceDelay: number;  // ms (1000~5000)
  
  // UI
  textboxOpacity: number;    // 0.5~1.0
  
  // 기타
  skipUnseenText: boolean;   // 미열람 텍스트도 스킵 가능 여부 (기본 false)
  reduceMotion: boolean;     // 애니메이션 줄이기 (접근성)
}

export const DEFAULT_SETTINGS: Settings = {
  version: 1,
  bgmVolume: 0.7,
  sfxVolume: 0.8,
  voiceVolume: 1.0,
  textSpeed: 'normal',
  autoAdvanceDelay: 2000,
  textboxOpacity: 0.85,
  skipUnseenText: false,
  reduceMotion: false,
};
```

## 4. 영구 메타 (`MetaData` — 새 게임에도 유지)

```typescript
export interface MetaData {
  version: 1;
  
  // 갤러리 해금
  unlocked_endings: EndingId[];
  unlocked_cgs: string[];     // CG ID 리스트
  unlocked_bgms: string[];    // BGM 트랙 리스트
  
  // 통계
  total_play_count: number;
  total_play_time_seconds: number;
  ending_first_seen_at: Record<EndingId, string>;  // ISO 8601
  
  // 챕터 선택 해금 (1회 클리어 후)
  unlocked_chapters: ChapterId[];
  
  // 첫 클리어 여부 (오프닝 무비 스킵 등 트리거)
  has_cleared_once: boolean;
}
```

## 5. 마이그레이션 전략

```typescript
function migrate(raw: any): SaveSlot {
  if (!raw.version) {
    // v0 → v1
    return { ...defaultSaveSlot(), ...migrateV0(raw), version: 1 };
  }
  if (raw.version === 1) return raw;
  throw new Error(`Unknown save version: ${raw.version}`);
}
```

## 6. 직렬화 / 역직렬화

```typescript
// JSON.stringify + 압축은 일단 안 함 (저장 슬롯이 ~100KB 미만 예상)
function saveSlot(slotIndex: 1 | 2 | 3 | 4 | 5 | 6, state: GameState): void {
  const slot: SaveSlot = {
    version: 1,
    savedAt: new Date().toISOString(),
    thumbnail: captureThumbnail(),
    preview: buildPreview(state),
    flags: state.flags,
    history: state.history.slice(-50),  // 최근 50개만
    currentSceneId: state.currentSceneId,
    currentCommandIndex: state.currentCommandIndex,
    audio: {
      bgmTrack: state.audio.bgmTrack,
      bgmTime: state.audio.bgmTime,
    },
  };
  localStorage.setItem(`kmu-vn-save-${slotIndex}`, JSON.stringify(slot));
}

function loadSlot(slotIndex: number): SaveSlot | null {
  const raw = localStorage.getItem(`kmu-vn-save-${slotIndex}`);
  if (!raw) return null;
  return migrate(JSON.parse(raw));
}
```

## 7. 자동저장 트리거

다음 시점에 자동저장:
- 챕터 시작 시
- 선택지 직후
- 카톡 모달 종료 시
- 5분마다 (안전장치)

디바운스: 5초 내 중복 저장 금지.

## 8. localStorage 용량 한계

- 일반 브라우저: 5~10MB per origin
- 슬롯 6개 × 100KB = 600KB → 충분
- 메타: ~50KB
- 설정: ~5KB
- **총 사용량 < 1MB 예상**

만약 초과 가능성 있을 때:
- `history`를 더 작게 (최근 30개)
- `visited_scenes`를 비트맵 또는 Set 압축

## 9. 사용자 검증

- [ ] 저장 슬롯 6개 + 자동 1개 OK?
- [ ] `late_reply_count`가 거절 트리거 핵심으로 잘 정의됨?
- [ ] 영구 메타와 슬롯 분리 OK (새 게임 시작해도 갤러리 유지)?
