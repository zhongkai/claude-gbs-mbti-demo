# MBTI demo — GB Studio GUI setup runbook

Follow this end-to-end the first time you set the project up in GB Studio 4.x. Everything after step 7 is driven by Claude + the `gbs` plugin.

This runbook's job is to produce the **minimum** authored skeleton that the plugin can then populate: correct scenes, correct variables, correct start scene. Art and scripting land later via `patch_script`.

Steps **3**, **5**, and **6** can also be driven from the plugin (`create_scene` / `create_variable` / `set_start_scene`) — see the "Plugin alternative" callouts in each step. The GUI path is still the fastest way to produce the very first project file (steps 1–2 must be done in the GUI; GB Studio itself generates the `.gbsproj` + default singletons).

---

## Prerequisites

- [ ] GB Studio 4.x installed (download: https://www.gbstudio.dev/).
  - macOS: install the .dmg, drag to `/Applications`. The CLI entry the plugin needs lives at
    `/Applications/GB Studio.app/Contents/Resources/app/out/cli/gb-studio-cli.js` — verify that path exists.
- [ ] mGBA installed for `run_emulator` / `screenshot` (`brew install mgba` on macOS, ≥ 0.10).
- [ ] `node` ≥ 18 on PATH (for the MCP server).
- [ ] This repo cloned; you are reading this at `<repo-root>/SETUP.md`.
- [ ] `gbs` plugin installed in Claude Code:
  ```
  /plugin marketplace add https://github.com/gbs-toolkit/claude-gbs-marketplace
  /plugin install gbs@gbs-toolkit
  ```
- [ ] `.mcp.json` created from the template (see [Plugin configuration](#plugin-configuration) below).

---

## Plugin configuration

The plugin's MCP server reads `GBS_PROJECT_ROOT` and the sprite-provider env vars from the project-level `.mcp.json`. A template is shipped as `.mcp.json.example`:

```bash
cp .mcp.json.example .mcp.json
# then edit .mcp.json and fill in your OPENAI_API_KEY (or another provider key)
```

`.mcp.json` is gitignored, so your API key never leaves the machine. `GBS_PROJECT_ROOT` defaults to `./gbsproj/demo` — leave it alone unless you move the project.

---

## Step 1 — Create the project in GB Studio

1. Open GB Studio.
2. **File → New Project**.
3. Template: **Sample Project** — `Blank` has zero scenes which GBS sometimes refuses to save; `Sample Project` is the fastest viable seed.
4. Project name: `demo`.
5. Save location: `<repo-root>/gbsproj/` — **create this directory first** if GB Studio's file dialog won't. End state should be `gbsproj/demo/demo.gbsproj` plus a `project/` and `assets/` subdirectory next to it.
6. After creation, close the project once (File → Close), then re-open it — this forces GB Studio to normalize the per-resource file layout on disk.

**Checkpoint 1**: from the repo root, run

```
ls gbsproj/demo
# should show: demo.gbsproj  project/  assets/
ls gbsproj/demo/project
# should show at least: scenes/  variables.gbsres  settings.gbsres
```

If you see a single monolithic `.json` instead of per-resource files, you opened an older GB Studio (3.x). Stop and upgrade.

---

## Step 2 — Delete the sample content, keep the shell

The Sample Project ships with multiple scenes, actors, and scripted dialogue. We want just the structure, not the content.

In GB Studio's scene tree panel (left sidebar):

1. Delete every scene **except one**. You can't have zero scenes. Keep the simplest one and rename it to `temp` — you'll replace it in step 3.
2. In the assets panel, leave the default backgrounds/sprites alone for now (we'll overwrite in step 4). Do not delete them — GB Studio will recreate placeholder references which may be inconsistent.

---

## Step 3 — Create the four scenes

We need exactly 4 scenes. In the GB Studio scene panel:

| # | Name | Type | Purpose |
|---|---|---|---|
| 1 | `title` | `logo` | Splash + "Press A" |
| 2 | `intro` | `topdown` | Rules + start button |
| 3 | `quiz` | `topdown` | One scene, re-entered 20x; dispatches on `curQ` |
| 4 | `result` | `topdown` | One scene, 16-way switch on `resultType` |

For each:

1. **Add Scene** button (plus icon in scene panel).
2. Set its **Type** in the inspector (right panel).
3. Set its **Name** — the name you pick becomes the on-disk folder name via the slugifier (`title` → `project/scenes/title/`), so **use lowercase ASCII with no spaces**.
4. Size: leave at defaults (20×18 tiles = one screen) for all four — nothing scrolls.

After adding all four, delete the leftover `temp` scene from step 2.

**Plugin alternative** (after step 1–2 are done in the GUI): ask Claude to run

```
create_scene name="title" type="LOGO"
create_scene name="intro" type="TOPDOWN"
create_scene name="quiz" type="TOPDOWN"
create_scene name="result" type="TOPDOWN"
```

Then `set_start_scene` in step 6 and `set_variable`s in step 5 complete the bootstrap without reopening GB Studio. You still need to assign a background through the GUI (step 4) — background import is not plugin-side.

**Checkpoint 3**: in the repo,

```
ls gbsproj/demo/project/scenes
# should show exactly: intro/  quiz/  result/  title/
```

---

## Step 4 — Placeholder backgrounds

Every scene needs a background. For v1 we use a single flat placeholder for all scenes — final art lands later.

1. In GB Studio, **Assets → Backgrounds → + Add Background**.
2. Drop in a 160×144 PNG filled with one of the DMG palette colors (e.g. `#E8F8E0`). If you don't have one handy, use Preview / any image editor to create one. Save it as `assets/backgrounds/placeholder.png` under the project dir.
3. Set this background on all four scenes in the inspector.

You can replace this with real art later; the plugin is not opinionated about it.

---

## Step 5 — Create the 7 global variables

Open **View → Variables** (or the Variables panel). Add the following **with the exact symbol names** — the plugin's `set_variable` / `patch_script` calls reference these by id, but the symbol names make the GBVM output readable.

| Display name | Symbol |
|---|---|
| curQ | `cur_q` |
| diffEI | `diff_e_i` |
| diffSN | `diff_s_n` |
| diffTF | `diff_t_f` |
| diffJP | `diff_j_p` |
| lastChoice | `last_choice` |
| resultType | `result_type` |

GB Studio may lowercase symbols automatically — that's fine. Don't delete or rename GB Studio's built-in variables (e.g. `$temp0`).

**Plugin alternative**: ask Claude to call `create_variable` seven times (`curQ`, `diffEI`, `diffSN`, `diffTF`, `diffJP`, `lastChoice`, `resultType`). Symbols are auto-derived (camelCase → snake_case) so the output matches the table above. Ids are auto-assigned as the next numeric strings.

**Checkpoint 5**: after saving the project (**Cmd+S** / **Ctrl+S**), from the repo:

```
cat gbsproj/demo/project/variables.gbsres | python3 -c "
import json,sys; d=json.load(sys.stdin)
print('\n'.join(v['name']+' -> '+v['symbol'] for v in d['variables']))
"
```

should print the 7 names + symbols above (plus any built-ins).

---

## Step 6 — Set the start scene

1. Right-click the `title` scene in the scene panel → **Set Start Scene**.
2. In the inspector, set the player start position to any tile (1,1 is fine — `title` is a logo scene so the player sprite is hidden anyway).
3. Save.

**Plugin alternative**: `list_scenes` → grab the `title` scene id → `set_start_scene sceneId=<id>`. Player start position still needs the GUI (not in plugin scope).

**Checkpoint 6**:

```
grep startSceneId gbsproj/demo/project/settings.gbsres
# should print the UUID of the title scene
```

---

## Step 7 — Verify the plugin can see the project

With `.mcp.json` configured (it points `GBS_PROJECT_ROOT` at `./gbsproj/demo`), start a Claude session in the repo and ask:

```
Use list_scenes and then read the start scene.
```

You should get back four scenes with the expected names. If you get `Scene not found` or an empty list, the `GBS_PROJECT_ROOT` is pointing at the wrong dir — it must be the directory **containing** `<name>.gbsproj`, i.e. `gbsproj/demo/`, not `gbsproj/`.

Then ask:

```
Run build_rom with target=rom.
```

First build is 20–60 s. Success = a `.gb` file in `gbsproj/demo/build/` (or wherever `GBS_ROM_OUT` points). If it fails, `read_compile_log` will surface the reason.

---

## Step 8 — Hand off to the plugin

From this point you do not need to touch the GB Studio GUI. Claude can:

- Write the `quiz` scene's onInit script from `design/questions.json` (20-case switch on `curQ`, EVENT_CHOICE + branch to diff-update + increment + self-jump or jump-to-result).
- Write the `result` scene's onInit script from `design/personality-types.json` (16-case switch on `resultType`).
- Seed `curQ=0` / `diff*=0` via `set_variable` at the top of the start scene's init.
- `build_rom` after each change.
- `run_emulator` + `screenshot` to verify dialogue layout.

**Re-opening in GB Studio is safe.** Files written by the plugin's atomic writes conform to upstream's `_resourceType`-wrapped shape, so GB Studio's file watcher picks up changes cleanly.

---

## Troubleshooting

- **"Scene not found" from list_scenes**: project root wrong (see step 7).
- **"saveScene: no existing scene folder for id …"**: tried to write a scene before it existed. Create scenes in the GUI first.
- **"No existing file for actor id …"**: tried to edit an actor that doesn't exist yet. Use `create_actor` to add one, or create it through the GUI.
- **`build_rom` "ROM too large"**: remove unused backgrounds/sprites in the GUI; GBS 4.x does not tree-shake assets.
- **mGBA window pops up instead of running headless**: you launched `mgba-qt` instead of `mgba` (SDL CLI). Set `GBS_MGBA_BIN` explicitly to `$(brew --prefix)/bin/mgba`.

---

## Why this manual step exists

`create_scene` / `create_actor` / `create_trigger` / `create_variable` / `create_custom_event` / `set_start_scene` mean steps 3, 5, and 6 are driveable from the plugin (see the "Plugin alternative" callouts in each step). The GUI path is still documented because:

1. Steps 1–2 (project creation + sample-content cleanup) still require GB Studio itself — the plugin does not generate `.gbsproj` metadata, singleton defaults, or handle sample-content deletion.
2. Step 4 (placeholder background) requires the asset pipeline; background / sprite / palette / prefab import is intentionally out of scope.
3. Visual layout (player start, scene positioning on the map) is easier to verify in the GUI.
