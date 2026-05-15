# MBTI demo — Claude context

This is a demo MBTI personality test built on GB Studio 4.x, running on Game Boy hardware.

The `gbs` plugin (installed via the `claude-gbs-marketplace`) supplies the GB Studio MCP tools and the `safety-rules` / `gbvm-scripting` / `dialogue-and-ui` / `sprite-generation` / `actor-patterns` / `scene-design` / `debugging-rom` skills — read those whenever a task touches the GB Studio project. This file adds demo-specific context only.

## Language decision

**English only in v1.** No Chinese / CJK text anywhere — not in `design/*.json`, not in scripts, not in scene / actor names. Default GB Studio Latin-1 font is used. See the `dialogue-and-ui` skill for the character-width constraints.

Rationale: custom font tiles consume the same 192-tile (DMG) / 384-tile (CGB) budget that backgrounds use. Chinese support would cut background art budget or require a C plugin for VRAM paging. Both out of scope for v1.

CJK localisation is a possible stretch goal; any such work will live in a separate `mbti-demo-zh/` project, not by modifying this one.

## Variable allocation

This demo owns a fixed set of global variables. **Do not add to this list without updating `MBTI_DEMO_PLAN.md`.**

| Variable symbol | Purpose | Range |
|---|---|---|
| `curQ` | Current question index (0-based) | 0..N-1 where N = total questions |
| `diffEI` | Running E/I score (E = +1, I = -1) | -6..+6 |
| `diffSN` | Running S/N score | -6..+6 |
| `diffTF` | Running T/F score | -6..+6 |
| `diffJP` | Running J/P score | -6..+6 |
| `lastChoice` | Last `EVENT_CHOICE` result (0 or 1) | 0..1 |
| `resultType` | Final type (0..15 encoded) | 0..15 |

Using signed diffs rather than 8 separate score counters keeps the count low and makes tie-break logic trivial (`diff == 0`).

## Scene graph

See `MBTI_DEMO_PLAN.md` for full design. In brief:

```
title → intro → quiz (reused N times) → result
```

The `quiz` scene is **one scene**, re-entered for each question. It dispatches on `curQ` via `EVENT_SWITCH`.
The `result` scene is **one scene**, dispatching on `resultType` via `EVENT_SWITCH` (16 branches).

## Art direction

DMG monochrome (4 greys). No CGB targeting in v1 — keeps palette / tile logic simple. A CGB variant, if ever needed, gets its own project directory.

## Data files

- `design/questions.json` — question bank (20 items)
- `design/personality-types.json` — 16 type descriptions
- `design/scoring.md` — algorithm description for humans

These are pure data. You may edit them directly (they're not engine files).

## What this project does NOT need yet

- Custom fonts
- Music / SFX (v1 silent)
- Save file / SRAM (quiz is one-shot; restarting starts over)
- Multiple difficulty modes
- Result sharing / code export

If the user asks for any of the above, raise it as a scope expansion before implementing.
