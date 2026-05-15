# claude-gbs-mbti-demo

A small MBTI personality test built on **GB Studio 4.x**, used as the reference project for the [`gbs`](https://github.com/gbs-toolkit/claude-gbs-plugin) Claude Code plugin.

The repo is itself the GB Studio project tree plus the design docs needed to (re)generate the quiz with Claude.

## Quick start

```
git clone https://github.com/gbs-toolkit/claude-gbs-mbti-demo.git
cd claude-gbs-mbti-demo
cp .mcp.json.example .mcp.json
# edit .mcp.json and fill in OPENAI_API_KEY (or another sprite provider key)
```

Then in Claude Code:

```
/plugin marketplace add https://github.com/gbs-toolkit/claude-gbs-marketplace
/plugin install gbs@gbs-toolkit
```

Re-open the project once Claude has loaded the plugin and ask it to `list_scenes` — that confirms the MCP server is wired correctly.

The full GB Studio bootstrap (creating the empty project, the four scenes, the seven variables) is documented in [`SETUP.md`](./SETUP.md).

## Layout

```
.
├── CLAUDE.md                 # demo-specific Claude context (loaded automatically)
├── MBTI_DEMO_PLAN.md         # design plan
├── SETUP.md                  # GB Studio GUI bootstrap runbook
├── design/
│   ├── questions.json        # 20-question bank
│   ├── personality-types.json # 16 type descriptions
│   └── scoring.md            # algorithm description
├── gbsproj/demo/             # GB Studio project root
└── .mcp.json.example         # MCP config template (real .mcp.json is gitignored)
```

## Variables

| Symbol | Purpose | Range |
|---|---|---|
| `curQ` | Current question index | 0..N-1 |
| `diffEI` / `diffSN` / `diffTF` / `diffJP` | Running per-axis score | -6..+6 |
| `lastChoice` | Last `EVENT_CHOICE` result | 0..1 |
| `resultType` | Final type (0..15 encoded) | 0..15 |

See `CLAUDE.md` for the rationale. Game Boy variables are 16-bit signed; we use signed diffs (E = +1, I = -1) instead of 8 separate counters to keep the count small and tie-breaks trivial (`diff == 0`).

## Scene graph

```
title  →  intro  →  quiz (re-entered N times)  →  result
```

Both `quiz` and `result` are **single scenes** that dispatch on a variable (`curQ`, `resultType`) — no per-question or per-type scene duplication.

## License

MIT — see [LICENSE](./LICENSE).
