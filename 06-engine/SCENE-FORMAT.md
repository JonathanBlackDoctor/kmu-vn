---
module: SCENE-FORMAT
hierarchy: 4
depends-on:
  - 06-engine/ARCHITECTURE.md
  - 00-master/CONVENTIONS.md
outputs:
  - 시나리오 .md → 씬 JSON 변환 스펙
  - 시나리오 작가 + Claude Code가 따를 정확한 문법
status: draft
---

# 06-engine/SCENE-FORMAT.md

> 시나리오 .md (사람이 쓰기 쉬운 형식) → 씬 JSON (엔진이 실행하는 형식) 변환 명세.
> 변환 도구: `scripts/compile-scene.ts` (Claude Code가 작성).

## 1. 시나리오 .md 문법

CONVENTIONS.md §3 표기를 그대로 사용. 추가 디렉티브:

```markdown
# Scene: ch01_intro
# Hint: chapter=1, time="2026-03-02 morning"

[BG: 캠퍼스_낮 fade]
[BGM: 일상]

[지문] 본과 1학년 첫 등교날 아침. 캠퍼스에 봄볕이 가득하다.

[CHARACTER: 윤모 center default fade]

[구윤모 모놀로그] 진짜로... 본과 1학년이 됐네.
[구윤모 모놀로그] 분당에서 KTX 타고 내려온 게 어제 같은데.

[SFX: 카톡_알림]

[구윤모] 어 카톡.

[KAKAO]
- {speaker:박재훈} 야 윤모 어디?
- {speaker:구윤모} 본관 앞ㅇㅇ
- {speaker:박재훈} ㄱㄱ 강의실
[/KAKAO]

[CHOICE]
- "재훈한테 빨리 갈게"  → +2 H_friend → next: ch01_classroom_a
- "주변 더 둘러본다"     → next: ch01_courtyard
[/CHOICE]
```

### 1.1 디렉티브 일람

| 디렉티브 | 형식 | 설명 |
|---|---|---|
| `# Scene:` | `# Scene: scene_id` | 씬 ID (필수, 첫 줄) |
| `# Hint:` | `# Hint: chapter=N, time="..."` | 메타 (선택) |
| `[BG: 이름 transition]` | `fade`, `cut` | 배경 |
| `[BGM: 트랙]` | trackName + optional `volume=0.7 fade=2` | 음악 |
| `[BGM_STOP fade]` | optional fade | 음악 정지 |
| `[SFX: 사운드]` | | 효과음 |
| `[CHARACTER: 이름 위치 표정 transition]` | 위치: left/center/right, transition: fade/slide | 캐릭터 등장 |
| `[CHARACTER_HIDE: 이름 transition]` | | 캐릭터 퇴장 |
| `[CG: 이미지 cgId]` | | 이벤트 CG 풀스크린 |
| `[CG_HIDE]` | | CG 닫기 |
| `[VIDEO: 파일 skipable=true]` | | VEO 영상 재생 |
| `[캐릭터명] 대사` | `(감정)` 가능 | 일반 대사 |
| `[캐릭터명 모놀로그] 텍스트` | `(망상 시작)` 등 subtype | 모놀로그 |
| `[지문] 텍스트` | | 3인칭 서술 |
| `[KAKAO] ... [/KAKAO]` | 안에 메시지 리스트 | 카톡 모달 |
| `[KAKAO_TIMER: 30] ... [/KAKAO]` | 답장 타이머 활성 | H4 거절 핵심 |
| `[CHOICE] ... [/CHOICE]` | 리스트로 선택지 | 분기 |
| `[FLAG: key=value]` | 플래그 설정 | |
| `[INC: H1 +5]` | 호감도 변동 | |
| `[KEY: H1 ch3_first]` | 키 선택지 통과 기록 | |
| `[JUMP: scene_id]` | 다른 씬으로 점프 | |
| `[IF: condition] ... [ELSE] ... [/IF]` | 조건 분기 | |
| `[EVALUATE_BRANCH]` | Ch.5 종료 자동 분기 | |
| `[ENDING: END_H1_TRUE]` | 엔딩 호출 | |

### 1.2 카톡 메시지 문법

```
[KAKAO]
- {speaker:차세린, delay:500} 학생, 길 잃었나요?
- {speaker:구윤모, typing:true} 아... 견학생인데요
- {speaker:차세린, delay:1500} 아하, 이쪽 아니에요. 따라오세요
[/KAKAO]
```

답장 타이머:
```
[KAKAO_TIMER: 30]
- {speaker:나서윤} 오늘 잘 들어가셨어요?
[CHOICE_KAKAO]
- "잘 들어왔어요!" → +3 H4 → next: continue
- (타임아웃) → +late_reply_count → -3 H4 → next: continue
[/CHOICE_KAKAO]
[/KAKAO_TIMER]
```

### 1.3 선택지 문법

```
[CHOICE]
- "선택지 텍스트 1" → +5 H1 → +1 H2 → next: scene_id_a
- "선택지 텍스트 2 (키 선택지)" → +10 H1 → KEY:H1:ch3_first → next: scene_id_a
- "선택지 텍스트 3"  → -2 H1 → next: scene_id_b
[/CHOICE]
```

`→ next:`가 같으면 후속 분기는 같지만 호감도만 다른 경우.

## 2. 컴파일된 씬 JSON 형식

```json
{
  "id": "ch01_intro",
  "meta": {
    "chapter": 1,
    "time": "2026-03-02 morning"
  },
  "commands": [
    { "type": "BG", "image": "bg_kmu_main", "transition": "fade" },
    { "type": "BGM", "track": "bgm_daily" },
    { "type": "NARRATION", "text": "본과 1학년 첫 등교날 아침. 캠퍼스에 봄볕이 가득하다." },
    { "type": "CHARACTER", "id": "yunmo", "sprite": "yunmo_default", "position": "center", "transition": "fade" },
    { "type": "MONOLOGUE", "speaker": "구윤모", "text": "진짜로... 본과 1학년이 됐네." },
    { "type": "MONOLOGUE", "speaker": "구윤모", "text": "분당에서 KTX 타고 내려온 게 어제 같은데." },
    { "type": "SFX", "sound": "sfx_katalk_notify" },
    { "type": "DIALOGUE", "speaker": "구윤모", "speakerId": "yunmo", "text": "어 카톡." },
    {
      "type": "KAKAO",
      "messages": [
        { "sender": "side_jaehoon", "text": "야 윤모 어디?" },
        { "sender": "yunmo", "text": "본관 앞ㅇㅇ" },
        { "sender": "side_jaehoon", "text": "ㄱㄱ 강의실" }
      ]
    },
    {
      "type": "CHOICE",
      "choices": [
        {
          "text": "재훈한테 빨리 갈게",
          "effects": [{ "type": "FLAG_INC", "key": "H_friend", "delta": 2 }],
          "next": "ch01_classroom_a"
        },
        {
          "text": "주변 더 둘러본다",
          "next": "ch01_courtyard"
        }
      ]
    }
  ]
}
```

## 3. 컴파일러 (`scripts/compile-scene.ts`)

```typescript
// 사용: npx tsx scripts/compile-scene.ts docs-internal/03-story/scenes/*.md → src/scenes/*.scene.json

interface CompilerOptions {
  inputDir: string;     // .md 시나리오 폴더
  outputDir: string;    // .scene.json 출력 폴더
  validateOnly?: boolean;
}

function compileScene(mdContent: string): SceneJSON {
  const lines = mdContent.split('\n');
  const commands: SceneCommand[] = [];
  let id = '';
  let meta: any = {};
  
  for (let i = 0; i < lines.length; i++) {
    const line = lines[i].trim();
    if (line.startsWith('# Scene:')) { id = line.replace('# Scene:', '').trim(); continue; }
    if (line.startsWith('# Hint:')) { meta = parseMetaHint(line); continue; }
    
    const cmd = parseLine(line, lines, i);
    if (cmd) commands.push(cmd);
  }
  
  return { id, meta, commands };
}
```

## 4. 변수 표현식 (조건 분기)

`[IF:]`에서 사용 가능한 표현식:

```
[IF: H1 >= 60]
[IF: H1 >= 60 AND key_choices.H1 includes 'ch4_care']
[IF: late_reply_count >= 3]
[IF: visited_scenes includes 'ch04_seoyoon_meet']
```

파서는 안전한 평가만 (eval 금지). 화이트리스트 연산자.

## 5. 검증 룰 (컴파일 시 체크)

- 씬 ID 중복 없음
- 모든 `next:` 또는 `JUMP:` 가 실제 존재하는 씬 가리킴
- 모든 자산 (`BG`, `BGM`, `SFX`, `CHARACTER` 스프라이트, `CG`, `VIDEO`)이 매니페스트에 존재
- 모든 `KEY:` 가 BRANCH-GRAPH.md 키 매트릭스에 존재
- `[CHOICE]`의 모든 분기가 `next:` 가짐
- `[KAKAO_TIMER:]` 안에는 반드시 `[CHOICE_KAKAO]`로 분기 닫힘
- `[ENDING:]` 호출이 BRANCH-GRAPH.md 15개 ID 중 하나

## 6. 작가용 헬퍼 매크로 (선택)

자주 쓰는 패턴 단축:

```
[PERV_PAIR_START]
... 망상 모놀로그 ...
[PERV_PAIR_AWARE]
... 자기자각 ...
[PERV_PAIR_RECOVER]
... 정상복귀 ...
[/PERV_PAIR]
```

→ 컴파일러가 `MONOLOGUE` 명령 3개로 변환 + subtype 자동 부여.

## 7. 사용자 검증

- [ ] .md 문법 직관적인가?
- [ ] 컴파일 워크플로 (Claude Code가 .md → JSON 변환) OK?
- [ ] 답장 타이머 카톡 문법 OK?
