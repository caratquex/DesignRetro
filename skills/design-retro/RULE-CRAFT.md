# Rule Craft & Routing Guide (`elvtd` Architecture)

Loaded during Steps 4 and 6 of `design-retro`. Every accepted finding belongs in **one authoritative destination**, written using **`writing-for-agents`** principles so `elvtd` stays pure Markdown, compact, and high-signal.

## 1. Exact `elvtd` Routing Matrix (Global vs. Project)

Route each reusable finding to its single matching layer:

| Finding Type / Scope | Destination | Notes |
| --- | --- | --- |
| Mechanical CSS/token/a11y/overflow violations (`off-palette hex`, `wrong spacing unit`, `horizontal overflow`, `missing alt/focus`) | **Target Web Project** (`tokens`, Tailwind `@theme`, Stylelint/ESLint, Playwright DOM audit) | Keep `skills/elvtd/` pure Markdown with zero scripts or npm dependencies |
| Universal generative defaults (layout, rhythm, visual-fit, copy, restraint across all projects) | **`elvtd/SKILL.md`** (`Shared System Defaults`) | Keep compact; merge or replace existing bullets rather than stacking |
| **Critic Blind Spot** (visible flaw the user fixed manually that Phase 4's blind critic missed or scored `>= 9.0`) | **`elvtd/CRITIC_PROMPT.md`** *(mandatory)* + optional mechanical check / `SKILL.md` rule | Must obey Section 2 guardrails; never route exclusively to `phases/04-review.md` |
| Concrete spacing (`4px`/`8px`), type scales, tracking/leading ratios, CSS tokens, Figma variables | **`elvtd/UI_DESIGN_SYSTEM.md`** | Reference recipes and numeric tables |
| Phase workflow bugs, missed `impeccable`/`web-design-guidelines` handoffs, or **Early-Phase Misses** promoted from `3+` Phase 4 loops | **`elvtd/phases/01–06*.md`** | Process & delegation fixes |
| Brand/client-specific taste, allowed font exceptions (`Inter`, `Geist`, etc.), or one-project tweaks | **Active Project `DESIGN.md`** (`## Overrides`) | Never pollute global `elvtd` with single-project brand choices |
| Missing Figma MCP/bridge, cache misses, or missing viewport captures | **Information Access / Tooling** | Setup pointers (`docs/figma-mcp-setup.md`, screenshot hooks) |

## 2. `CRITIC_PROMPT.md` Hard Guardrails (Mandatory)

Every proposed edit to `elvtd/CRITIC_PROMPT.md` must pass all three checks:
1. **Visual-only phrasing**: describe strictly what is visible in `1440`/`768`/`390`/section/B&W screenshots — never CSS properties, DOM attributes, or code internals.
2. **Preserve blindness**: never mention `9.0/10`, quality thresholds, exit criteria, or iteration numbers.
3. **Tight line budget (~35–40 lines max, between projects only)**: fold new visual checks into existing criteria bullets or tighten older wording; never propose mid-project edits.

## 3. Delegation Check (`impeccable` & `web-design-guidelines`)

`elvtd` delegates craft polish, anti-slop distilling, motion, hardening, and WCAG/UX audits to **`impeccable`** and **`web-design-guidelines`**. Before adding a new craft or accessibility rule to `elvtd`:
- Check if the miss happened because Phase 4 skipped or under-triggered those skills (for example, failing to run `impeccable polish` or `web-design-guidelines` before presenting).
- When so, propose a sharper trigger/handoff inside `elvtd/phases/04-review.md` instead of duplicating their rules inside `elvtd`.

## 4. Writing Strong Rules (Aligned with `writing-for-agents`)

Prompt the **target visual structure** positively and observably. Negation-only rules ("don't use X") activate the forbidden habit in context without specifying what to build instead; pair any unavoidable hard ban with its exact positive replacement.

- **Compactness bar:** keep every net prose addition `<= 25` words, fold new clauses into existing bullets (target zero net new bullets in `SKILL.md` and `CRITIC_PROMPT.md`), and always show exact `Current:` -> `Proposed:` diffs.

| Weak (Avoid) | Why It Fails | Strong Rewrite (Example Pattern) |
| --- | --- | --- |
| "Use clean, modern typography and good hierarchy." | Vague adjectives produce generic defaults. | "Pair an intentional Display face with `>= 4` Main weights, `>= 1.25x` scale steps, and `-0.02em` to `-0.04em` tracking on `40px+` headings." |
| "Don't put everything in SaaS cards with borders and shadows." | Negation-only; leaves the target layout unstated. | "Render hero and secondary bands directly on the open canvas using single-layer surfaces and whitespace/ground shifts rather than nested card boxes." |
| "Remember to check 3D models on mobile." | Soft reminder; lacks observable pass bar. | "Scale every 3D canvas and focal visual proportionally to viewport width and height so the full subject stays unclipped at `1440`, `768`, and `390`." |
| "On Dec 3 the hero had too many pills and `//` tags." | Historical diary note wastes context. | "Lead straight with the primary H1 and natural editorial copy; reserve code punctuation (`//`, `·`) strictly for code-aesthetic briefs." |

### Distilling Chat-Harvested Refinements
- **Elevate thrashing**: `2+` user corrections on one element in chat (or `3+` critic iterations in `.design-review/iter-1..N`) is top-priority evidence of a missing mechanical check, an ignored `elvtd` rule, or an early-phase miss.
- **Keep rules stateless**: collapse conversational nudges (`A -> B -> C`) into one crisp, positive rule describing `C`.

## 5. Active `elvtd` Hygiene & Anti-Sediment Checklist

Before proposing any edit to `elvtd`:
1. **Check existing rules first**: if `elvtd` already stated the rule and the session violated it, diagnose *why* (buried in dense prose, vague adjective, negation backfire, missing mechanical check, or skipped `impeccable`/`web-design-guidelines` pass) rather than adding `"IMPORTANT:"`.
2. **Merge in place**: sharpen or replace the existing bullet instead of appending another bullet to `Shared System Defaults`.
3. **Resolve contradictions**: reconcile conflicts between `SKILL.md`, `CRITIC_PROMPT.md`, and `UI_DESIGN_SYSTEM.md`.
4. **Prune bloat & no-ops**: flag redundant lines, stale instructions, or prose that repeats what automated project checks or delegated skills already enforce.
