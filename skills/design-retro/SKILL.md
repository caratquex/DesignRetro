---
name: design-retro
description: "Conduct a design retrospective from Before/After redesigns (Figma/PNG), Phase 4 captures, and/or time-windowed chat refinements, proposing targeted upgrades for elvtd and project DESIGN.md."
disable-model-invocation: true
---

The user has asked for a **design retrospective**. You are a standalone retrospective skill paired with **`elvtd`** (two separate skills). Upgrade the agent's **design environment** (`elvtd`, active project `DESIGN.md`, and project guardrails) from observed deltas and refinements—never patch the current UI screen directly.

## Inputs

Accept any combination of:

- **Visual Redesigns**: Before (auto-discover `.design-review/iter-N/` captures + `iter-1..N` history when present, or manual PNG/URL/code) + After (Figma URL/frame checked cache-first via `.design-agent/figma-cache/`, or exported PNG + Dev Mode specs) + critique notes.
- **Chat & Refinement History**: a time window (e.g., `"today 13:00–16:00"`, `"last 3 hours"`) or specific thread/session, defaulted to the current project via [`SESSION-HARVEST.md`](SESSION-HARVEST.md).
- **Paired Target (`elvtd`)**: locate the canonical git-tracked `skills/elvtd/` repo first by checking `~/.agents/.skill-lock.json` (`source` repo name) and scanning sibling/parent workspace folders (1–2 levels) before falling back to `~/.agents/skills/elvtd/`. If only an installed copy is found, warn explicitly in the proposal header so edits are not overwritten by future skill updates. Also inspect the active project's `DESIGN.md`, token files, and check scripts.

## Steps

1. **Load Writing Guide, Inputs & Existing `elvtd` System**
   - Invoke **`writing-for-agents`** (if installed) to govern all proposed skill and prompt prose.
   - Gather Before/After visuals (auto-checking `.design-review/iter-N/` and cache-first `.design-agent/figma-cache/` before any official Figma MCP call to protect Starter `20/mo` quotas). If a time window or past session/thread is requested, read [`SESSION-HARVEST.md`](SESSION-HARVEST.md).
   - Read `elvtd`'s four layers (`SKILL.md`, `CRITIC_PROMPT.md`, `UI_DESIGN_SYSTEM.md`, relevant `phases/01–06*.md`), plus the project's `DESIGN.md` and check scripts first so existing-but-ignored rules and unwired checks surface immediately.
   - If a Figma URL is supplied with no Tier 1/2 Figma MCP connected and no cache entry, ask for an exported PNG (plus Dev Mode specs) and log Figma bridge setup as an **Information Access** candidate.

2. **Run the 3-Lens Delta Audit (+ Blind Spots & Thrashing)**
   When comparing visual artifacts, read [`DELTA-RUBRIC.md`](DELTA-RUBRIC.md). Synthesize visual deltas, `.design-review/iter-1..N` critic-loop history, and harvested chat refinements under three lenses:
   - **Lacking**: hierarchy, rhythm, visual cues, micro-details, or states present in After or requested during refinement.
   - **Redundant**: chrome, filler badges/pills, nested containers, decorative borders/gradients, or visual noise stripped away.
   - **Better Approach**: structural or aesthetic patterns replaced outright (`Before pattern -> After pattern` or final accepted chat direction).
   Tag two high-leverage patterns explicitly:
   - **Critic Blind Spot**: visible flaws the user fixed manually that Phase 4's blind critic missed (or still scored `>= 9.0`).
   - **Early-Phase Miss**: issues that burned `3+` Phase 4 critic iterations (or hit the plateau guard) and belong upstream in `SKILL.md` or Phases 1–3.
   Anchor every item in exact viewport/region evidence or timestamped refinement evidence; discard generic advice.

3. **Separate Signal, Global vs. Project Scope & One-Offs**
   - Collapse multi-turn chat or critic iterations (`A -> B -> C`) to final accepted intent (`C`), flagging `2+` corrections on one region as high impact.
   - Split reusable rules into **Global `elvtd`** (applies across all future projects) vs. **Project `DESIGN.md` (`## Overrides`)** (brand/client-specific taste), discarding true one-offs.
   - Ask 1–3 brief clarifying questions only when a high-impact delta is ambiguous; proceed straight to Step 4 when intent is clear.

4. **Audit Hygiene, Delegation & Route Candidates**
   Read [`RULE-CRAFT.md`](RULE-CRAFT.md). Before proposing any new prose rule:
   - Check if `elvtd` **already stated the rule** and it was ignored — diagnose why (vague, buried, negation-only, contradictory, or missing project check) instead of restating it.
   - Check whether a craft or a11y miss happened because Phase 4 skipped or underused **`impeccable`** or **`web-design-guidelines`** — route to a `phases/04-review.md` delegation fix rather than duplicating their rules inside `elvtd`.
   Route every finding to its single exact destination: **Target Web Project** (mechanical CSS/token/DOM checks), **`elvtd/SKILL.md`**, **`elvtd/CRITIC_PROMPT.md`** (under its 3 hard guardrails), **`elvtd/UI_DESIGN_SYSTEM.md`**, **`elvtd/phases/01–06*.md`**, **Project `DESIGN.md`**, **Information Access**, or **`elvtd` Pruning / Refactor**. **Mandatory invariant:** every **`Critic Blind Spot`** must include a visual-only check in `elvtd/CRITIC_PROMPT.md` (plus any mechanical check or upstream rule)—never route a Critic Blind Spot exclusively to `phases/04-review.md`.

5. **Propose Candidates (Human-in-the-Loop Batch Gate)**
   Keep the whole proposal tight (~200–350 words before diffs). Present a 3-bullet **3-Lens Delta Summary** followed by one numbered **impact-ranked candidate list** showing:
   - **Title & Tag** (`Lacking` | `Redundant` | `Better Approach` | `Critic Blind Spot` | `Early-Phase Miss` | `Hygiene`)
   - **Evidence** (`[Viewport/Region]` Before -> After and/or `[timestamp | source]` refinement)
   - **Scope & Destination** (`Global elvtd` | `Project DESIGN.md` | `Project Check` -> exact file & line/section; warn if targeting an installed copy)
   - **Proposed Diff** (`Current:` -> `Proposed:`, keeping each net prose addition `<= 25` words and folding into existing bullets for zero net new bullets in `SKILL.md` / `CRITIC_PROMPT.md` per [`RULE-CRAFT.md`](RULE-CRAFT.md))
   Wait for single-message approval (e.g., `accept 1, 2, 4; tweak 3; drop 5`). Keep every target file untouched until approved.

6. **Merge Approved Candidates, Verify Sync & Optionally Archive**
   - Apply approved edits cleanly in place: consolidate overlapping rules, replace weaker phrasing, and prune stale lines rather than appending raw retro dumps.
   - **Installed-Copy Sync Guard**: after editing a canonical `elvtd` git repository, check whether installed skill copies (`~/.agents/skills/elvtd`, `~/.claude/skills/elvtd`) are unlinked plain copies rather than symlinks/junctions; if an unlinked copy drifted, sync it (or confirm syncing) so live agents get the updated skill immediately.
   - Offer to save a centralized retro log in `retros/YYYY-MM-DD-<slug>.md` using [`retros/TEMPLATE.md`](../../retros/TEMPLATE.md) (outside agent skill context).

## Reference

### Two-Skill Separation & `elvtd` Layers

- **`elvtd`** executes the 6-phase build/review workflow; **`design-retro`** audits post-run deltas/refinements and upgrades `elvtd` plus project guardrails between runs.
- Keep `elvtd` pure Markdown (zero scripts or npm dependencies); mechanical checks belong in the target web project.
- `elvtd` layers: `SKILL.md` (`Shared System Defaults`), `CRITIC_PROMPT.md` (blind screenshot critic), `UI_DESIGN_SYSTEM.md` (scales/tokens/Figma mapping), and `phases/01–06*.md` (process & delegation).
