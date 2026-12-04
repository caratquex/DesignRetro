# Design Retro: ODDJOINT (`D:\DesignAgentTest3`)

- **Date**: 2026-12-04
- **Time Window / Threads Harvested**: `D:\DesignAgentTest3` session (`01:25`, `12:06`, `12:10` MYT notes & `paper.css`)
- **Before (Generated / Phase 4)**: `D:\DesignAgentTest3\.design-review\match-desktop.png`, `wireframe-comparison.png`
- **After (Redesign / Final State)**: `D:\DesignAgentTest3\poster-comparison.png`, `D:\DesignAgentTest3\paper.css:174`, `D:\DesignAgentTest3\DESIGN.md`
- **Canonical `elvtd` Path**: `D:\design-agent\skills\elvtd`
- **Project `DESIGN.md`**: `D:\DesignAgentTest3\DESIGN.md`

## 3-Lens Delta Summary

### Lacking
- `[12:06 MYT | paper.css:174 & match-desktop.png]` Decorative/attached tile modules broke apart across sizes and occluded intro copy (`"a bird, a lamp, and a ..."` covered by `.title-tail`/`.joint-tail` tiles), while local target-comp differences (nav fill, text weight/color, lamp treatment, tile joins) lacked a region-by-region fidelity check before recapture.

### Redundant
- `[01:25 MYT | wireframe-comparison.png]` Generic labeled placeholder boxes (`[Wading bird]`, `[Desk lamp]`) hid the type-to-subject spatial interplay central to a campaign cover, forcing a full second wireframe pass (`poster-comparison.png`).

### Better Approach
- `[poster-comparison.png & paper.css:174]` Second wireframe round used simplified grayscale silhouettes + realistic copy length (**Type nest**) to validate wrapping and reading order early, and `paper.css` later reserved flow space via `padding-bottom` on `.cover h1` across viewport widths (browser zoom still unverified).

## Critic Blind Spots & Early-Phase Thrashing

- **Critic Blind Spots**: `match-desktop.png` scored `9.4/10` yet visibly shows decorative tiles covering the intro copy. Fixed by routing the visual check into `elvtd/CRITIC_PROMPT.md` (line 15) alongside upstream prevention in `SKILL.md` (line 39) and capture/zoom guidance in `phases/04-review.md` (line 8).
- **Meta-findings on `design-retro`**: Prior run targeted the installed `~/.agents/skills/elvtd/` copy instead of canonical `D:\design-agent\skills\elvtd\`, routed a Critic Blind Spot only to `phases/04-review.md`, and had a missing `~/.claude/skills/design-retro` junction.

## Accepted Changes

| # | Change Summary | Scope | Target File | Action |
| --- | --- | --- | --- | --- |
| 1 | Reserve layout flow space for decorative/attached graphics across widths & zoom | Global `elvtd` | `D:\design-agent\skills\elvtd\SKILL.md` (L39) | Replace |
| 2 | Flag decorative tiles/ornaments overlapping text/controls or breaking apart (visual-only) | Global `elvtd` | `D:\design-agent\skills\elvtd\CRITIC_PROMPT.md` (L15) | Replace |
| 3 | Add breakpoint/wrap + browser-zoom check for decorative graphics; log region-by-region comp deltas | Global `elvtd` | `D:\design-agent\skills\elvtd\phases\04-review.md` (L8, L13) | Replace |
| 4 | Allow simplified grayscale silhouettes in Phase 2 when type-to-subject interplay is central | Global `elvtd` | `D:\design-agent\skills\elvtd\phases\02-wireframe.md` (L12) | Replace |
| 5 | Canonical repo lock-first lookup, Critic Blind Spot routing invariant, compactness bar (`<= 25` words / `Current:` -> `Proposed:`) | `design-retro` | `D:\RetroDesignSkill\skills\design-retro\SKILL.md`, `RULE-CRAFT.md` | Replace |
| 6 | Synced `~/.agents/skills/elvtd` + `~/.agents/skills/design-retro` and restored `~/.claude/skills/design-retro` junction | Environment | `~/.agents/skills/*`, `~/.claude/skills/design-retro` | Sync / Link |

## Skipped One-Offs

- ODDJOINT-specific tile proportions, `paper.css` `--joint-cell` math, Tektur + Bricolage Grotesque font pairing, and pink hinge pin specs stay scoped inside `D:\DesignAgentTest3\DESIGN.md`.
