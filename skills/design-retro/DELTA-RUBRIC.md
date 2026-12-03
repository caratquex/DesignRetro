# Before-vs-After Delta Rubric (`elvtd` Aligned)

Loaded during Step 2 of `design-retro`. Inspect every available Before, `iter-1..N`, and After artifact across `elvtd`'s five visual axes, tagging each concrete delta as **Lacking**, **Redundant**, or **Better Approach** (and marking **Critic Blind Spot** or **Early-Phase Miss** when applicable).

## 5 `elvtd`-Aligned Visual Comparison Axes

### 1. Page Rhythm, Equal Edges & Spatial Proximity
- **Page Rhythm variety**: distinct cadence across `opening`, `focal`, `supporting`, `contrast-break`, and `closer` bands without consecutive monotonous grids (`data-rhythm` + `data-layout` duplicates).
- **Equal edges & vertical axes**: shared outer container width and gutter from `header` through a unified closing `footer`, consistent vertical text lines, uniform image aspect ratios per row, zero horizontal overflow across `1440`, `768`, and `390`.
- **Spacing & proximity**: `4px` base / `8px` primary grid where group separation strictly exceeds inner item gaps (`4–8px` related, `12–16px` siblings, `24–32px` groups, `48–96px` sections), parent-controlled flex/grid `gap`, symmetric non-compounded padding, and `>= 44px` mobile / `>= 24px` web touch targets.

### 2. Viewport-Fit Hero, 3D Models & Focal Visuals
- **Hero framing**: fits cleanly inside `100svh` across `1440`, `768`, and `390` — H1 `<= 3` lines, concise lead, max 2 actions, text first on mobile, real product/subject visual ending whole above the fold or bleeding full-width cleanly.
- **All-section visual fit**: across *every* section (hero and lower bands), 3D models, interactive canvases, diagrams, and focal visuals scale proportionally to active viewport width and height with zero top, bottom, or side clipping (unless an intentional full-bleed background crop).

### 3. Grayscale Value Hierarchy & 60/30/10 Color
- **B&W value separation**: inspect the grayscale view first — focal points, primary CTAs, surface steps, and gradients must hold clear light-to-dark separation (`OKLCH ΔL >= 0.20`) rather than flattening into uniform gray.
- **60/30/10 color discipline**: 60% dominant base surface, 30% secondary surface/structural ink, 10% deliberate accent reserved for focal affordances.
- **Section separation**: open whitespace or full-width ground shifts rather than hairlines, boxed grounds, or floating overlays.

### 4. Typography, Restraint & Plain Editorial Copy
- **Type pairing & scale**: intentional Display + multi-weight Main (`>= 4` weights) pairing, `>= 1.25x` scale steps, unitless `line-height`, proportional `em` tracking (`-2%` = `-0.02em`, tight negative tracking on `40px+` headings), `<= 65ch` measure, `tabular-nums`, and zero fixed-height text clipping.
- **Open canvas & flat hierarchy**: minimal card framing and single-layer unnested surfaces; direct H1 + copy without filler tags or eyebrow pills.
- **Plain editorial copy**: natural headings and labels; reserve code-style punctuation (`//`, middle dots, leading hyphens) strictly for briefs requesting a code aesthetic.

### 5. Content & Visual Anchoring (Anti-Slop)
- Authentic product/subject visuals and scannable copy replacing gratuitous gradients, purple-blue hero washes, uniform 3-card grids, decorative noise, or symmetry-everything templates.

## Auto-Discovered `elvtd` Inputs & Figma Quota Tiers

### Phase 4 Captures (`.design-review/iter-N/`)
- When present and no manual Before PNG is supplied, load the latest `.design-review/iter-N/` set (`1440`, `768`, `390`, section visuals, B&W grayscale) as the Before baseline.
- Scan `iter-1` through `iter-N` to spot issues that required `3+` iterations or triggered the plateau guard (**Early-Phase Miss**) and flaws the user still fixed afterward (**Critic Blind Spot**).

### Figma Extraction & Quota Tiers (Mirroring Phase 6)
- **Tier 1 — Community Plugin Bridge** (`figma-console-mcp` / `claude-talk-to-figma-mcp`): extract exact Auto Layout gaps/padding, `Spacing` variables, composite type styles, fills, radii, and strokes directly.
- **Tier 2 — Official Remote Figma MCP**: check `.design-agent/figma-cache/<fileKey>-<nodeId>.json` **first**; never re-read an unchanged node, and read parent frames rather than individual child layers to protect Starter `20/mo` quotas.
- **Tier 3 — PNG Screenshots + Dev Mode**: compare proportions, alignment axes, relative spacing ratios, element/chrome counts, and grayscale value jumps without fabricating pixel numbers; cross-check generated CSS/code when present.

## Evidence Standard

Format every visual finding strictly as:

`[Viewport/Region] Before: <observed state> -> After: <observed state>`

Discard any observation not grounded in visible captures, cached/extracted Figma specs, or generated CSS.
