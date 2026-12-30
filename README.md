# Asset Up

![Asset Up](assets/banner.png)

**English** · [한국어](readme/README.ko.md) · [日本語](readme/README.ja.md) · [简体中文](readme/README.zh-CN.md) · [Español](readme/README.es.md) · [Français](readme/README.fr.md) · [Português (Brasil)](readme/README.pt-BR.md)

Asset Up is a Markdown skill for coding agents working on games. Describe a symptom in your own language, from a flat forest to a weak hit. The agent traces it to the assets in use, plans targeted changes and checks the result in context.

[23 pipelines](skills/asset-up/references/pipelines.md) · [470 glossary entries](skills/asset-up/references/terms.md) · [Find by symptom](skills/asset-up/references/symptoms.md) · [Execution guide](skills/asset-up/references/run.md)

## Try a request

> Use asset-up to fix the flat-looking forest in our 2D platformer. Keep collisions and the pixel palette intact. Let me choose the art direction before editing.

For example, the [2D scenery pipeline](skills/asset-up/references/pipelines/tile.md) covers depth and contrast (`tile-4`), parallax (`tile-5`) and foreground occlusion (`tile-6`). Once you choose a direction, the agent can check whether enemies and landing spots stay visible as the camera moves.

## Install in one project

Copy [`skills/asset-up/`](skills/asset-up/) into the skills directory for your agent. The destination below should contain `SKILL.md` directly alongside `references/`. Keep the folder structure intact. No scripts or packages are required to load the skill.

| Agent | Project folder | How to start |
|---|---|---|
| [Codex](https://developers.openai.com/codex/skills/) | `.agents/skills/asset-up/` | `$asset-up` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/asset-up/` | `/asset-up` |
| [Cursor](https://cursor.com/docs/context/skills) | `.agents/skills/asset-up/` | Type `/` and select `asset-up` |
| [Gemini CLI](https://geminicli.com/docs/cli/skills/) | `.agents/skills/asset-up/` | Ask Gemini to use `asset-up` |
| [Antigravity](https://antigravity.google/docs/skills/) | `.agents/skills/asset-up/` | `/asset-up` |

Codex, Cursor’s Agents Window, Gemini CLI and Antigravity can share one copy. Claude Code uses a separate directory. For other agents with file access, provide the path to [SKILL.md](skills/asset-up/SKILL.md) with your request.

### Check the installation

> Use asset-up to look up `prop-4`. Name its techniques and acceptance check. Do not edit any files.

Look for **Bevel**, **Weighted Normals** and stable highlights as the object rotates. If the agent cannot find [the stage](skills/asset-up/references/pipelines/prop.md), check for a nested `asset-up/asset-up/` folder.

## Choose how to work

- **Full pass** — “Use asset-up to improve the sword. Check the silhouette, bevels and materials in the player's hand.”
- **Plan only** — “Plan the lighting pass for the market at night. List changes and checks without editing files.”
- **Choose first** — “Show two options for the spell effect with visual and performance tradeoffs. Wait for my choice.”

## What you get

The agent reads the relevant pages, records stage IDs and adds steps when needed. Its report distinguishes changes it verified, work it kept or excluded, and checks still open. Running a scene or measuring frame time requires access to the game’s tools.
