---
module: bg-list
hierarchy: 3
depends-on:
  - 04-image-prompts/PROMPT-GUIDE.md
  - 03-story/STORY-BIBLE.md
outputs:
  - 배경 15장 전체 프롬프트
status: draft
---

# 04-image-prompts/backgrounds/bg-list.md

> 모든 배경: **16:9 (1920×1080), 인물 없음, 풍경/실내만**.
> 하단 28%는 텍스트박스로 가려지므로 **상단 72%에 시각 정보 집중**.

## 공통 STYLE 라인

```
soft anime / K-drama background art, gentle pastel palette,
warm natural lighting unless specified, painterly style with crisp details,
no people, no text, no signature, no watermark,
empty space at the bottom for visual UI overlay
```

---

## 1. `bg_kmu_main.webp` — 계명대 의대 본관 외경 (낮)

```
SUBJECT: Korean university medical school main building exterior
SETTING: spring afternoon, sunny clear sky with light clouds, blooming cherry blossom trees in foreground, modern brick + glass academic building, wide pedestrian path, no people visible
STYLE: soft K-drama campus aesthetic, warm golden-hour leaning daylight, painterly with sharp architectural lines, gentle pastel palette, peaceful atmosphere
NEGATIVE: people, students, characters, text, signage detail, blurry, watermark
```

## 2. `bg_lecture_day.webp` — 본과1 강의실 (낮)

```
SUBJECT: empty modern Korean medical school lecture hall, tiered seating, large whiteboard at front, projector screen
SETTING: bright daylight through large windows on the right side, empty wooden desks with notebooks left behind, peaceful empty atmosphere
STYLE: clean architectural anime background, soft natural light, warm cream + soft blue palette
NEGATIVE: people, characters, text on board, watermark
```

## 3. `bg_anatomy_lab.webp` — 해부학 실습실 입구 (분위기만)

```
SUBJECT: clinical anatomy lab corridor entrance, frosted glass double doors with simple sign, tile floor, sterile fluorescent lighting
SETTING: empty corridor, no actual lab interior visible (door closed), serious quiet atmosphere, lab coats hanging on hooks at side
STYLE: muted cool palette, slight melancholy, painterly anime style, NO graphic medical content visible
NEGATIVE: cadaver, body, blood, organs, people, characters, graphic medical imagery
```
> ⚠️ 12세 가드레일: 카데바 직접 묘사 X. **문 닫힌 복도까지만**.

## 4. `bg_library_day.webp` — 도서관 자습실 (낮)

```
SUBJECT: large university library reading room, long study tables with desk lamps, tall bookshelves in background
SETTING: quiet afternoon, soft daylight through tall windows, empty seats with textbooks and laptops left, scholarly atmosphere
STYLE: warm wooden tones, painterly anime background, soft beige + brown palette, cozy study mood
NEGATIVE: people, characters, watermark
```

## 5. `bg_library_night.webp` — 도서관 자습실 (저녁/밤)

```
SUBJECT: same library reading room as bg_library_day but at night
SETTING: late evening / midnight, individual desk lamps glowing warm yellow, dark windows, only a few lamps lit suggesting late-night studying, empty seats but feeling of recent occupation (open books, coffee cups)
STYLE: warm low-light atmosphere, painterly anime background, deep amber + brown palette, intimate quiet study mood
NEGATIVE: people, characters, watermark
```

## 6. `bg_dongsan_lobby.webp` — 동산병원 로비

```
SUBJECT: modern Korean university hospital lobby, polished floor, reception desk in distance, indoor plants, large windows
SETTING: midday, bright clean sterile light, sparse people in distance (silhouettes only, blurred), professional medical atmosphere
STYLE: clean architectural anime, cool blue + white palette, slight sterile feel softened by warm wood accents
NEGATIVE: clear faces of people, text on signs, watermark
```

## 7. `bg_dongsan_hallway.webp` — 동산병원 내과 의국 복도

```
SUBJECT: modern hospital ward hallway, doors with name plates (text not readable), nursing station in distance
SETTING: late afternoon, fluorescent lighting, slightly worn but clean professional atmosphere, empty hallway
STYLE: muted clinical palette, slight golden hour softening through window at end of hall, painterly anime
NEGATIVE: people, readable text, watermark
```

## 8. `bg_campus_cafe.webp` — 캠퍼스 카페 실내

```
SUBJECT: cozy university campus cafe interior, wooden tables, espresso machine in background, chalk menu board (text not readable), large windows
SETTING: late afternoon golden hour light, empty seats, warm yellow lighting, plants on counter
STYLE: cozy K-drama cafe aesthetic, warm beige + caramel palette, soft anime background
NEGATIVE: people, readable text, watermark
```

## 9. `bg_campus_night_blossom.webp` — 캠퍼스 야경 (벚꽃)

```
SUBJECT: empty Korean university campus walkway lined with cherry blossom trees at night
SETTING: spring evening, blossoms in soft pink, scattered street lamps casting warm yellow glow, blossom petals drifting in air
STYLE: dreamy K-drama romance aesthetic, soft pink + warm yellow palette, painterly anime, slight bokeh from light sources
NEGATIVE: people, characters, watermark
```

## 10. `bg_bundang_home.webp` — 분당 본가 거실 (밤)

```
SUBJECT: cozy Korean upper-middle-class apartment living room, modern furniture, family photos on wall (faces not visible / abstract), large window showing Bundang city night view
SETTING: late evening, warm interior lighting, empty sofa with throw blanket, hint of recent presence, peaceful homey atmosphere
STYLE: warm interior palette, K-drama family home aesthetic, soft browns + creams + warm yellow, painterly anime
NEGATIVE: people, characters, readable text, watermark
```

## 11. `bg_studio_room.webp` — 자취방 (책상 앞)

```
SUBJECT: small modern Korean studio apartment, desk by window with laptop and books, single bed visible in side, simple clean decor
SETTING: late evening, desk lamp glowing warm, soft city light through window, studious lonely vibe
STYLE: cozy single-room palette, soft beige + cream + warm yellow, painterly anime, intimate
NEGATIVE: people, characters, watermark
```

## 12. `bg_yeungnam_pharm.webp` — 영남대 약대 앞

```
SUBJECT: Korean university campus building entrance, "PHARMACY" suggested by simple architectural style (no readable signage), modern brick building, broad concrete pedestrian area
SETTING: late afternoon, soft daylight, scattered students in far distance (silhouettes), spring atmosphere
STYLE: clean campus architectural anime, soft blue + cream palette
NEGATIVE: clear faces, readable text, watermark
```

## 13. `bg_dongseong_street.webp` — 대구 동성로 데이트 거리

```
SUBJECT: bustling Korean modern shopping street at evening, neon signs (text not readable), cafes, street trees with fairy lights
SETTING: golden hour transitioning to evening, warm street lamps lit, scattered people in distance (silhouettes/bokeh), romantic urban vibe
STYLE: K-drama urban romance aesthetic, warm magenta + amber palette, slight bokeh, painterly anime
NEGATIVE: clear faces in foreground, readable text, watermark
```

## 14. `bg_festival.webp` — 의대 축제장 (낮)

```
SUBJECT: outdoor university festival booth area, white tents, decorative banners (text not readable), strung lights between trees, food stalls in distance
SETTING: bright sunny afternoon, lively festive atmosphere, no specific people in foreground (silhouettes far back)
STYLE: vibrant cheerful palette, bright pastel banners, painterly anime, warm sunny mood
NEGATIVE: clear faces in foreground, readable text on banners, watermark
```

## 15. `bg_mt_pension.webp` — MT 펜션 (저녁)

```
SUBJECT: Korean countryside vacation rental cabin / pension, wooden deck with lit lanterns, BBQ setup in foreground (no food shown), lush green forest behind
SETTING: dusk, warm string lights, cozy intimate retreat atmosphere, hint of evening sky in pink-orange gradient
STYLE: warm cabin aesthetic, soft amber + forest green palette, painterly anime, peaceful
NEGATIVE: people, characters, watermark
```

---

## 추가 (모달용 미니 배경)

- `bg_katalk_room.webp` — 카톡 모달용 빈 거실/방, 모바일 화면 비치는 분위기 (옵션, 카톡 모달이 자체 UI라면 불필요)

## 사용자 검증

- [ ] 15장 목록 OK?
- [ ] 카데바 묘사 회피 (bg_anatomy_lab) 적정?
- [ ] 텍스트 가독성 회피 (모든 간판/책 등) 명시 충분?
