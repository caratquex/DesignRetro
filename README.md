# Design Retro (`design-retro`)

A standalone, Matt Pocock-inspired **design retrospective skill** (`mattpocock/skills` `/retro` adapted for UI/web design) built to pair cleanly as a **separate companion skill** with **`elvtd`**.

## Two-Skill Architecture

- **`elvtd`** (separate skill) — executes your 6-phase design workflow (`discover`, `wireframe`, `explore`, `review`, `ship`, `figma`), delegating craft polish and a11y checks to `impeccable` and `web-design-guidelines`.
- **`design-retro`** (this repo) — invoked between builds or after manual redesigns to analyze **Before vs. After** visual diffs, **`.design-review/iter-1..N`** thrashing, and **time-windowed chat/git refinements**, proposing sharp upgrades back into `elvtd`, your active project's `DESIGN.md`, and project guardrails.

## 1-to-1 Routing into `elvtd` & Project Scope

`/design-retro` splits every reusable insight between **global `elvtd`** (universal taste/process) and **project-specific `DESIGN.md` (`## Overrides`)**, routing each finding to one exact target:

- **`elvtd/SKILL.md` (`Shared System Defaults`)** — high-leverage universal generative defaults.
- **`elvtd/CRITIC_PROMPT.md` (`Critic Blind Spot`)** — visible flaws the blind critic missed or scored `>= 9.0` (strictly visual-only, threshold-blind, and kept within ~35–40 lines).
- **`elvtd/UI_DESIGN_SYSTEM.md`** — `4px`/`8px` spacing proximity, typography scale/tracking/leading, CSS token recipes, and Figma variable mappings.
- **`elvtd/phases/01–06*.md`** — workflow fixes, upstream promotions from `3+` Phase 4 critic loops (**Early-Phase Misses**), and `impeccable`/`web-design-guidelines` delegation fixes.
- **Target Web Project** — mechanical checks (CSS/Tailwind token locks, Stylelint/ESLint, Playwright DOM audits) so `skills/elvtd/` stays pure Markdown.
- **Project `DESIGN.md` (`## Overrides`)** — brand/client-specific aesthetics and font/palette exceptions.

## The Workflow Loop

```txt
elvtd Phases 1–6 (.design-review/iter-N/ + .design-agent/figma-cache/)
        │
        ▼
human redesign (Figma / PNG)  AND/OR  time-windowed chat + git refinements
        │
        ▼
/design-retro (auto-discovers iter-N & cache -> 3-lens audit + blind spots + hygiene)
        │
        ├──► Global elvtd repo (SKILL.md / CRITIC_PROMPT.md / UI_DESIGN_SYSTEM.md / phases/)
        │       └──► Sync check for unlinked installed copies (~/.agents/skills/elvtd)
        ├──► Project DESIGN.md (## Overrides)
        └──► Project mechanical checks (tokens / lint / Playwright DOM audit)
```

## Included Files

| File | Role |
| --- | --- |
| [`skills/design-retro/SKILL.md`](skills/design-retro/SKILL.md) | User-invoked (`/design-retro`) 6-step retrospective workflow paired with `elvtd` |
| [`skills/design-retro/DELTA-RUBRIC.md`](skills/design-retro/DELTA-RUBRIC.md) | `elvtd`-aligned 5-axis visual comparison rubric, `.design-review/iter-N/` auto-discovery, and cache-first Figma tiers |
| [`skills/design-retro/SESSION-HARVEST.md`](skills/design-retro/SESSION-HARVEST.md) | Current-project time-windowed chat, JSONL session log, `iter-1..N` thrashing, and git UI diff harvesting |
| [`skills/design-retro/RULE-CRAFT.md`](skills/design-retro/RULE-CRAFT.md) | `elvtd` routing matrix, `CRITIC_PROMPT.md` guardrails, `impeccable`/`web-design-guidelines` delegation check, and hygiene pruning |
| [`skills/design-retro/agents/openai.yaml`](skills/design-retro/agents/openai.yaml) | Agent UI metadata (`allow_implicit_invocation: false`) |
| [`retros/TEMPLATE.md`](retros/TEMPLATE.md) | Centralized optional retro archive template outside agent skill context |

## Quick Start

### Option A: Visual Redesign / Phase 4 Critic Retro
> Run `/design-retro` comparing `.design-review/iter-3/` (or `before.png`) against my redesigned `after.png` (or Figma frame). Surface any Critic Blind Spots, check whether `elvtd` already had rules that were ignored, and propose a batch diff for `elvtd` and `DESIGN.md`.

### Option B: Time-Windowed Chat & Thrashing Harvest
> Run `/design-retro` for today `13:00–16:00` in this project. Grab all UI refinements from chat history, git UI diffs, and `.design-review/iter-*`, collapse back-and-forth tweaks to final accepted intent, and propose ranked upgrades for `elvtd`.

`/design-retro` always presents a **3-Lens Delta Summary + numbered batch proposal** and waits for your approval (e.g., `accept 1, 2, 4; tweak 3; drop 5`) before editing any file. After updating a canonical `elvtd` git repo, it also checks and syncs unlinked installed copies (`~/.agents/skills/elvtd`).

## Installation

Junction-install (recommended) or symlink `skills/design-retro` alongside `elvtd` so updates stay synced automatically:
- **Shared `.agents` / Codex / Cursor / Antigravity**: `~/.agents/skills/design-retro` -> `<repo>/skills/design-retro`
- **Claude Code**: `~/.claude/skills/design-retro` -> `<repo>/skills/design-retro`
