# Time-Windowed Chat & Refinement Harvest

Loaded during Step 1 of `design-retro` whenever the user asks to gather design refinements from a specific time window, date range, past session, or thread.

## 1. Resolve the Time Window & Scope

Convert the user's request into explicit local timestamps before searching:
- **Relative ranges** (`"last 2 hours"`, `"today"`, `"yesterday afternoon"`): resolve against current local time and state the resolved bounds in your summary.
- **Explicit dates/times** (`"2026-12-01 14:00 to 18:00"`, `"this week"`): convert to inclusive local bounds (`YYYY-MM-DD HH:MM`).
- **Default project scope**: restrict thread and git searches to the **current project/workspace** by default. Expand with `allProjects: true` only when the user explicitly asks for cross-project history.

## 2. Source Discovery Order

Check available sources in order and pair them with git UI diffs and `.design-review/iter-1..N` artifacts when present:

### A. T3 Code MCP Threads (When Available)
1. Call `t3_thread_list` (scoped to the current project unless cross-project was requested) or `t3_thread_search` with UI/feature keywords.
2. Select threads active inside or overlapping the resolved window.
3. Read each matching thread with `t3_thread_read` (`view: "messages"` first to stay token-efficient; switch to `view: "activity"` only when exact edit diffs, tool outputs, or attached image paths are needed).

### B. Local Agent Session Logs (CLI / IDE Fallback or Specific Harness)
When thread MCP is unavailable or the user specifies another harness, inspect local logs filtered by timestamp:
- **Antigravity**: `<appDataDir>/brain/<conversation-id>/.system_generated/logs/transcript.jsonl` — filter by `created_at` ISO timestamp; inspect `USER_INPUT`, edit calls, and attached image paths in `media`.
- **Claude Code**: `~/.claude/projects/<project-slug>/*.jsonl` — filter files by `LastWriteTime` around the window, then filter JSONL entries by timestamp.
- **Codex**: `~/.codex/sessions/YYYY/MM/DD/rollout-*.jsonl` — scan matching `YYYY/MM/DD` directories and filter entries by timestamp.
- **Cursor**: check local workspace/global agent transcript files if present; otherwise rely on git diffs below or ask for exported snippets.

### C. Git Refinement Diffs (Companion & Grounding Check)
Inside a git repo, pair chat nudges with commit/working-tree diffs so short prompts (`"tighten spacing"`, `"less boxy"`) map to exact CSS/layout changes:
- Run `git log --since="<start>" --until="<end>" --stat`.
- Inspect diffs on UI/style files (`*.tsx`, `*.jsx`, `*.css`, `*.scss`, `*.html`, `*.vue`, `*.svelte`, `tailwind.config.*`, `DESIGN.md`) plus uncommitted `git diff`.

### D. Phase 4 Critic-Loop Thrashing (`.design-review/iter-1..N`)
When `.design-review/iter-1` through `iter-N` exist inside the project/window:
- Trace which layout, visual-fit, contrast, or typography flaws persisted across `3+` iterations or triggered Phase 4's plateau guard.
- Tag persistent loop items as **Early-Phase Misses** so `design-retro` can propose promoting them upstream into `elvtd/SKILL.md` or `phases/01–03`.

## 3. Signal Extraction & Noise Filtering

- **Capture**: explicit visual critiques, layout/aesthetic rejections, repeated nudges on one region, stated taste rules, Figma/PNG shares mid-thread, `DESIGN.md` edits, and final UI diffs.
- **Skip**: package installs, backend/API debugging, build/type error loops, and raw tool chatter unrelated to UI/design.

### Chronological Collapse (Final State Wins)
When a single component iterated `A -> B -> C` across multiple turns:
1. Record the correction count (`2+` nudges on one element = **multi-turn thrashing**, a high-severity signal).
2. Discard rejected intermediate attempts (`A`, `B`).
3. Promote only the **final accepted direction (`C`)** into Step 2.

## 4. Evidence Format & Honest Gaps

Format every harvested finding consistently:

`[YYYY-MM-DD HH:MM | Thread/Session/Iter] Refinement: "<short user quote or diff>" -> Final state: <accepted outcome>`

Disclose unreachable sources explicitly rather than guessing: external browser chats (web ChatGPT/Claude not exported locally), deleted/missing screenshots, or unreadable directories.
