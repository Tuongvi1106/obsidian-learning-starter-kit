---
name: weekly-study-plan
description: >-
  Use this skill when the user asks to create or update a weekly study schedule
  (typically 5 days per week for a single module) in `docs/lich-hoc-*.md` based
  on `docs/roadmap.md`, `docs/template-lich-hoc.md`, and pending `backlog-*`
  topics in `wiki/`.
---

# Weekly Study Plan Generator (4 Pillars — Single-Module & Vertical Mastery)

Generate a complete, validated weekly study schedule (`docs/lich-hoc-tuan-X.md` for Core Trunk or `docs/lich-hoc-track-T-tuan-W.md` for Track 1–N) that enforces single-module cohesion, prerequisite-cluster vertical mastery, and seamless integration with `study-day-init` and NotebookLM MCP across any learning domain.

> **Model Tier Tip:** Planning a schedule requires cross-checking `docs/roadmap.md`, prerequisite Core Trunk clusters, `wiki/**/00-index-*.md` backlogs, depth ceilings, and strict char budgets — works best on **`Claude Sonnet 5.5 (High)`** or **`Gemini 4 Neon (High)`** (or **`Claude Opus 5.5 (High)`** / **`Gemini 4 Neon (XHigh)`** for major roadmap refactors). If the user is on a Flash/Low model, mention this briefly in 1 line without blocking execution.

## Inputs to Read First

1. Read [CLAUDE.md](../../../../../CLAUDE.md) (especially §5 and §12.7–12.11).
2. Read [docs/roadmap.md](../../../../../docs/roadmap.md) and [docs/template-lich-hoc.md](../../../../../docs/template-lich-hoc.md).
3. Inspect the previous week's schedule file (if any) and `wiki/**/00-index-*.md` to determine exact module completion status, Prerequisite Clusters, and pending backlogs.
4. **Mandatory for Track Deep-Dive (`🚀 TRACK-DEEP-DIVE`):** Scan `Bảng 2 (backlog-*)` across relevant `wiki/**/00-index-*.md` pages (both default and NotebookLM `[Đề xuất bổ sung]` items) and absorb matching Core Trunk backlog items directly into the target module's lessons so they are explicitly paid down.

## Authoring Rules (4 Pillars)

1. **Prerequisite Cluster & Sequential Vertical Track Routing (Pillar 1):**
   - Check the active target Track in `docs/roadmap.md` and actual progress in `wiki/`.
   - If any `🌱 CORE-TRUNK` module in the target Track's **Direct Prerequisite Cluster (`Cụm Core Trunk Phụ Thuộc Trực Tiếp`)** is still incomplete, schedule that Core Trunk module first (unless the user explicitly instructs otherwise).
   - **Backward-Compatibility Fallback:** If a forked/legacy `docs/roadmap.md` does not explicitly declare `Cụm Core Trunk Phụ Thuộc Trực Tiếp`, infer the directly related `Core Trunk` modules from the Track's description or close any partially completed module using the `< 5`-day Short Closure Exception without forcing the user to rewrite their `roadmap.md`.
   - Once inside a Track (`🚀 TRACK-DEEP-DIVE`), progress **vertically and sequentially** through its Skill Modules (`1.1` → `1.2`...) until 100% of that Track and its associated backlogs are complete before moving to the next Track.
2. **Single-Module Cohesion & Canonical 5-Day Multiples (Pillar 2 & Pillar 4):**
   - **1 schedule file = Strictly 1 Skill Module (`Đầu kiến thức / Học phần`).** Never mix two or more unrelated modules or domains into the same weekly schedule file.
   - Design every new module as a **multiple of 5 days** (`Ngày 1`..`Ngày 5` for a 5-day module, or split cleanly into `Part 1` 5 days + `Part 2` 5 days = 10 days).
   - **Short Closure Exception (`< 5` days):** Only when a module is partially skipped via the user's `Baseline` or already partially completed from an earlier schedule, create 1 short single-module schedule containing only the exact remaining days (`< 5` days) to close it cleanly without diluting theory, then resume canonical 5-day weeks.
3. **Dual-Mode Depth Control & Elastic Backlog Absorption (Pillar 3):**
   - `🌱 CORE-TRUNK`: Lock ceiling to Tier 1 (`🌱`) + Tier 2 (`💡`). Use **2–4 authoritative core sources** per day. Push advanced Tier 3 (`👑`) topics into `🎒 DEEP-DIVE BACKLOG` with explicit target Track.
   - `🚀 TRACK-DEEP-DIVE`: Unlock all 3 tiers (`🌱 → 💡 → 👑`), include explicit `Tên NotebookLM gợi ý` and `File lưu sau khi /export: raw/<slug>.md`.
   - **Thematic Inline Absorption + Elastic Scaling (`5 → 10` days):** Absorb matching `🎒 Deep-Dive Backlog` items directly into the Skill Module of the same topic. If Core Topics + absorbed Backlog items exceed safe depth for 5 days (> 3–4 deep concepts/day or `Lesson Scope > 1,400` chars), automatically split that module into **2 weeks (10 days: Part 1 & Part 2, 5 days each)** instead of cramming.
4. **Support All 4 Official NotebookLM Source Types:**
   Declare sources cleanly under `### Nguồn tài liệu (nạp vào NotebookLM)` (or `### Tài liệu official (nạp vào NotebookLM)`):
   - **Web / YouTube URL:** `- [Tên tài liệu](https://...)`
   - **Local File (43 supported formats: `.pdf`, `.docx`, `.pptx`, `.epub`, `.md`, `.txt`, `.csv`, images, audio/video):** `- [Chương 1 PDF](sources/chuong-1.pdf)` or `` `sources/bai-giang.pptx` ``
   - **Google Drive (Docs / Slides / Sheets / PDF):** paste the standard `https://docs.google.com/...` or `https://drive.google.com/file/d/...` URL (or `drive:<doc|slides|sheets|pdf>:<ID>`)
   - **Pasted Text:** add `#### 📝 Nguồn Text: <Tiêu đề>` followed by a fenced code block
5. **Use the `Lesson Scope` block:**
   - Put the day's `Buổi học`, `Track`/`Học phần`, `Mode`, `Depth ceiling`, `Nền tảng`/`Prerequisite`, `✅ CHECKLIST HÔM NAY`, and `🎒 DEEP-DIVE BACKLOG` inside a fenced ````text` block under `### Lesson Scope (tự động ghép vào Configure Chat — ≤ 1.400 ký tự)`.
   - Every day's `Lesson Scope` block **MUST be `<= 1,400` characters** so that `docs/notebooklm-system-prompt.md` (`<= 8,350` chars) + block stays strictly under NotebookLM's `10,000`-char `Configure Chat` limit.
6. **Seamless Vietnamese documentation (`CLAUDE.md` §12.8):** No meta-edit notes inside the schedule file.

## Mandatory Automated Verification

Before handing the schedule back to the user, run the cross-platform validator (`python` on Windows or `python3` on macOS/Linux):

```bash
python .agents/plugins/notebooklm-study/scripts/study_helper.py check-week docs/<new-schedule-file>.md
```

Verify that `"all_ok": true`:
- `day_count == 5` for standard weeks (or the exact remaining day count `< 5` for a documented Short Closure Exception / explicit user request).
- Every day's `scope_chars <= 1400` and `merged_chars <= 10000`.
- Every URL returns HTTP **`200 OK`**, every local file exists with a valid official extension, and every Drive/Text source is valid. Fix any failed source and re-run `check-week` until `"all_ok": true`.

## Output to User

Present a concise summary table of the days (module focus, topic, source count & types, char count, validation status) with a clickable link to the created file, and remind the user they can spin up any day with a short prompt (e.g., *"Tạo bài W1D1"*).
