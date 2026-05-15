# MBTI scoring algorithm

Prose companion to the `resultType` computation described in `../MBTI_DEMO_PLAN.md`. This document is for humans reasoning about correctness; the engine-side implementation lives in the `quiz` scene's onInit script.

## Inputs

- 20 answered questions, 5 per dimension (EI / SN / TF / JP).
- Each question has exactly two choices; each choice scores one of the two letters of its dimension.
- User's answers arrive one at a time through `EVENT_CHOICE`, which writes 0 (choiceA) or 1 (choiceB) to `lastChoice`.

## State

Four signed running scores, one per dimension, all initialized to 0:

| Variable | Positive letter | Negative letter |
|---|---|---|
| `diffEI` | E | I |
| `diffSN` | S | N |
| `diffTF` | T | F |
| `diffJP` | J | P |

A positive diff means the user leans toward the positive letter; negative means negative letter; zero is a tie.

## Per-question update

For a question `q` in dimension `D`:

1. Read `lastChoice` (0 or 1) from the EVENT_CHOICE result.
2. Let `picked = q.choiceA.scores` if `lastChoice == 0`, else `q.choiceB.scores`.
3. If `picked` is the positive letter of `D`, `diffD += 1`. Otherwise `diffD -= 1`.

Since each question contributes ±1 and there are 5 questions per dimension, `diffD` is always in `[-5, +5]`. `int16` is overkill but matches the engine default; no overflow risk.

## Final mapping

After all 20 questions, compute the 4-bit `resultType`:

```
resultType = 0
if diffEI <= 0: resultType += 8   # bit 3 → I
if diffSN <= 0: resultType += 4   # bit 2 → N
if diffTF <= 0: resultType += 2   # bit 1 → F
if diffJP <= 0: resultType += 1   # bit 0 → P
```

So `resultType = 0` → ESTJ, `resultType = 15` → INFP. Full table in `personality-types.json`.

## Tie-break

When a dimension's diff is exactly 0, the test could go either way. We resolve ties by defaulting to the **positive letter** (E, S, T, J). This is why the conditions above use `<= 0` for the negative letters rather than `< 0`.

Rationale:

- The UI has no "indecisive" branch — there are exactly 16 result types, not 81 (with 5 "neutral" shades per dim).
- Picking stably (always the same letter on tie) keeps the test reproducible: same answers → same type.
- The positive-letter default is arbitrary but documented; a future "horoscope mode" could randomize, but v1 is deterministic.

## Worst-case / edge cases

- **All answers on one side of every dimension**: `diffEI = ±5`, etc. Result is unambiguous. No issue.
- **All dimensions tied**: every `diffD = 0`. Result is ESTJ (all positive letters via tie-break). Unlikely with 5 questions per dim (would require each dim's answers to split 2.5/2.5, which is impossible with 5 discrete answers) — so this case cannot occur in practice with the current question count. Kept in the doc so a future refactor that adds "skip question" or even-numbered dims doesn't silently break the invariant.
- **Fewer than 20 questions answered**: out of scope. The scene graph does not let the user exit the quiz scene early.

## Why signed diffs rather than 8 separate counters

Two reasons:

1. **Variable count**: 4 diff variables vs 8 per-letter counters. Stays under any engine variable cap and keeps the UI variable panel readable.
2. **Tie detection**: `diffD == 0` is a single compare. With 8 counters, a tie is `countE == countI`, requiring a temp variable or a compound expression per dimension.

The only thing we lose is being able to display per-letter scores at the end ("You scored 4 E, 1 I"). v1 doesn't surface that, so no loss. If a future round wants to show the bars, we can derive `countE = (5 + diffEI) / 2` and `countI = (5 - diffEI) / 2` on the fly — no schema change.

## Verification checklist

When the `quiz` scene's scoring script is written, verify:

- [ ] All 4 diff variables are reset to 0 on scene entry to `intro` (so a restart from the end clears prior state).
- [ ] Every question's scoring branch updates **exactly one** diff variable.
- [ ] The diff update matches the question's `dimension` — don't accidentally bump `diffEI` for an `SN` question.
- [ ] The final `resultType` assignment uses `<= 0` (not `< 0`) for the tie-break rule to hold.
- [ ] After scoring, `SWITCH_SCENE → result` is the only exit; no fall-through.
