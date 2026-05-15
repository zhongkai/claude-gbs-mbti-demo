# MBTI Demo — design plan

A compact MBTI personality quiz running on Game Boy hardware, built with GB Studio 4.x.

This document is the single source of truth for demo design decisions. If you change a design choice here, also reflect it in `CLAUDE.md` (same directory) and, if it affects plugin assumptions, in the root `CLAUDE.md`.

## Goals and non-goals

**Goals**
- Complete a personality quiz on real Game Boy hardware (or emulator).
- Show all 16 MBTI result types.
- Demonstrate the plugin workflow: patch scripts from Claude, build, run in emulator, screenshot-verify.

**Non-goals (v1)**
- Scientifically rigorous MBTI (we're using a compact 20-question form, not the 93-item MBTI-M).
- Multi-language support. English only (see `CLAUDE.md`).
- Saving / sharing results.
- Audio.

## Question bank

**Size**: 20 questions, 5 per dimension.

Classical MBTI inventories use 60–93 questions. 5 per dimension is below what the real MBTI publisher considers reliable, but sufficient for demo purposes and manageable on hardware.

**Per-question shape** (see `design/questions.json`):

```jsonc
{
  "id": "q01",                                 // stable id used by scripts; format q\d{2}
  "dimension": "EI",                           // one of "EI" | "SN" | "TF" | "JP"
  "prompt": "At a party, you tend to:",        // ≤ ~36 chars (2 lines of 18) — see dialogue-and-ui
  "choiceA": {
    "text": "Mingle with many",                // ≤ 14 chars (fits EVENT_CHOICE)
    "scores": "E"                              // which side of the dimension this answers
  },
  "choiceB": {
    "text": "Talk deeply w/ few",              // ≤ 14 chars
    "scores": "I"
  }
}
```

**Dimension rule**: `choiceA.scores` and `choiceB.scores` must be the two letters of the `dimension`, one each. Validator: if `dimension == "EI"`, then `{choiceA.scores, choiceB.scores} == {"E", "I"}`.

**Character budgets**: enforced by the `dialogue-and-ui` skill. `prompt` fits in 2 lines (≤ 18 chars each). Each `choice*.text` ≤ 14 chars to leave room for the `EVENT_CHOICE` cursor arrow.

## Personality types

16 types, from the 4 binary dimensions: `[E|I][S|N][T|F][J|P]` → ISTJ, ISFJ, …, ENTP, ENTJ.

**Per-type shape** (see `design/personality-types.json`):

```jsonc
{
  "code": "INTJ",                 // 4-letter canonical
  "index": 0,                     // 0..15, see encoding below
  "nickname": "The Architect",    // ≤ 18 chars
  "blurb": [                      // array of up to 3 lines, each ≤ 18 chars
    "Strategic and",
    "independent.",
    "Loves plans."
  ]
}
```

The result scene renders: nickname as a title line, then blurb lines in the dialogue box.

**Encoding** (for the `resultType` variable, 0..15):
```
resultType = (E?0:1)*8 + (S?0:1)*4 + (T?0:1)*2 + (J?0:1)
```
- Bit 3 = E/I: 0=E, 1=I
- Bit 2 = S/N: 0=S, 1=N
- Bit 1 = T/F: 0=T, 1=F
- Bit 0 = J/P: 0=J, 1=P

So `resultType = 0` is `ESTJ`, `resultType = 15` is `INFP`. Full mapping in `design/personality-types.json`.

## Scoring algorithm

See `design/scoring.md` for the prose version. In brief:

1. Initialize `diffEI = diffSN = diffTF = diffJP = 0`.
2. For each answered question with dimension `D` (e.g. "EI"):
   - If the chosen option scores the positive letter (E for EI, S for SN, T for TF, J for JP), `diffD += 1`.
   - Otherwise `diffD -= 1`.
3. After the last question, compute `resultType` per the encoding above.
4. **Tie-break** (`diff == 0`): default to the **positive** letter (E / S / T / J). Rationale: no user-facing "indecisive" branch; pick stably.

Range analysis:
- 5 questions per dimension → `diffD ∈ [-5, +5]`.
- Well within `int16` range. No overflow risk.

## Scene graph

```
┌──────┐   A   ┌───────┐   A   ┌──────────┐  (loop N=20)   ┌────────┐   A   ┌─────┐
│ title│──────▶│ intro │──────▶│   quiz   │──────────────▶│ result │──────▶│ end │
└──────┘       └───────┘       └──────────┘                └────────┘       └─────┘
                                     ▲                                         │ A
                                     └─────────── SWITCH_SCENE self ───────────┘
                                                                               ▼
                                                                    (back to title)
```

### Scene: `title`
- Type: `logo` (splash-style) or `topdown` with decorative BG.
- onInit: show title "MBTI TEST" + "Press A" prompt.
- onInput A: `SWITCH_SCENE → intro`.

### Scene: `intro`
- Type: `topdown`.
- onInit: show 2-3 dialogue boxes explaining the quiz rules.
- Last text event: advance to `quiz`.
- Optional: reset all variables (`curQ=0`, `diff* = 0`) here, in case the user restarted from the end.

### Scene: `quiz` (the crucial one)

Reused 20 times via self `SWITCH_SCENE`. onInit script outline:

```
SWITCH on curQ:
  case 0:
    EVENT_CHOICE  (event id in source: EVENT_CHOICE, file: src/lib/events/eventTextChoice.js)
      text: "<prompt of q01>"
      trueText: "<choiceA of q01>"         # upper option, writes 1 to variable
      falseText: "<choiceB of q01>"        # lower option, writes 0 to variable
      variable: lastChoice
    IF lastChoice == 1 (A/trueText)  →  adjust diff* per q01.choiceA.scores
    ELSE (lastChoice == 0, B/falseText) →  adjust diff* per q01.choiceB.scores
  case 1: ... (same pattern for q02) ...
  ...
  case 19: ... (q20) ...

EVENT_VARIABLE_INCREMENT curQ

IF curQ >= 20  →  SWITCH_SCENE → result   (also computes resultType first, see below)
ELSE           →  SWITCH_SCENE → quiz (self)
```

**Computing `resultType`** is inserted between the last increment and the result jump:

```
# bit 3 = E/I : 0 if E, 1 if I  ⇒  0 if diffEI > 0 else 1
VARIABLE_MATH: tmp = diffEI + 0        (copy)
VARIABLE_MATH: tmp = sign-then-map     # using IF_VALUE chain

(equivalent nested IFs)
resultType = 0
IF diffEI <= 0: resultType += 8     # I
IF diffSN <= 0: resultType += 4     # N
IF diffTF <= 0: resultType += 2     # F
IF diffJP <= 0: resultType += 1     # P
```

Note: tie-break rule says `diff == 0 → positive letter`, so the condition is `<= 0` for the negative letter and `> 0` for positive. The above uses `<= 0` for I/N/F/P which gives tie → E/S/T/J. Correct.

**Consideration**: this single init script will be large (20 question cases × ~10 events each + scoring ≈ 250 events). Well under `MAX_NESTED_SCRIPT_DEPTH = 5` since the depth is 2 (switch → case body), but verify the engine's per-script event count tolerance on build. If build complains, factor question handling into a CustomEvent that takes `questionIndex` as an arg — same logic, less script bloat in the scene.

### Scene: `result`
- Type: `topdown`.
- onInit: `SWITCH on resultType` (16 cases), each case shows the corresponding type code + nickname + blurb.
- After the result dialogue ends: prompt "Press A to restart" → `SWITCH_SCENE → title`.
- Reset `curQ` and `diff*` variables here so a restart runs clean.

## Variable allocation (final)

| Symbol | Scope | Type | Purpose |
|---|---|---|---|
| `curQ` | global | int16 | question cursor 0..20 |
| `diffEI` | global | int16 | signed E/I running score |
| `diffSN` | global | int16 | signed S/N running score |
| `diffTF` | global | int16 | signed T/F running score |
| `diffJP` | global | int16 | signed J/P running score |
| `lastChoice` | global | int16 | most recent EVENT_CHOICE result |
| `resultType` | global | int16 | 0..15 final type code |

7 globals. Well under any variable cap the engine enforces.

## SRAM / save

**No SRAM usage in v1.** The quiz is short enough that a player completes it in one sitting. Restarting from the result screen clears variables and starts over.

If the user later wants a "keep history" feature, we can add MBC5 SRAM persistence (32 KB available) storing last N results by index. Out of scope now.

## Art direction

- **Mode**: DMG (4 greys: `E8F8E0`, `B0F088`, `509878`, `202850` — the classic palette).
- **Tile budget**: stay well under 192 per scene. Title scene may use more due to decorative logo; quiz scene minimal since dialogue dominates; result scene minimal.
- **No sprites required** until we decide to add a player avatar on the title / result scenes for flavour. v1 can omit a player sprite entirely by using scene type `logo` for title and immobile player on others.

## Open questions

1. Real type descriptions — 16 blurbs fitting the 3×18 char budget. Placeholder in `personality-types.json`.
2. Whether to factor the per-question logic into a CustomEvent (decide after first build-size test).
3. Title / result scene background art. Possibly placeholder text-only screens for v1.

`EVENT_CHOICE` in 4.x: event source is `src/lib/events/eventTextChoice.js`; picking the upper/`trueText` option writes **1**, picking the lower/`falseText` option writes **0** (via `.UI_MENU_LAST_0` flag in `scriptBuilder.ts::textChoice`). The 20 question items live in `design/questions.json`.
