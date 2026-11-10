# Drop-in Figure Placeholders Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Make every report figure automatically appear when its named PNG is placed in the figures directory, while showing an informative placeholder until then.

**Architecture:** A single file-aware LaTeX macro in the report preamble owns both image and fallback rendering. Section files declare only a filename stem, caption, label, and optional placeholder height.

**Tech Stack:** XeLaTeX, LaTeX `graphicx`, `float`, and `tcolorbox`

**Spec:** `docs/superpowers/specs/2026-11-10-drop-in-figure-placeholders-design.md`

## Global Constraints

- Use PNG images under `report_latex_src/figures/`.
- Preserve all `[CHÈN]` table cells.
- Do not fabricate evidence or measured values.
- Keep compilation compatible with XeLaTeX from `report_latex_src/`.

## Review Focus

- Missing PNG: compilation succeeds and the exact expected path appears in the placeholder.
- Present PNG: compilation succeeds and the placeholder text for that figure disappears.
- Compilation from `report_latex_src/`: relative image lookup resolves correctly.
- Duplicate identifiers: every filename stem and LaTeX label is unique.
- Tall evidence figures: optional placeholder heights remain effective.

---

### Task 1: Add file-aware figure rendering and migrate all placeholders

**Files:**
- Modify: `report_latex_src/report.tex`
- Modify: `report_latex_src/sections/01-overview.tex`
- Modify: `report_latex_src/sections/03-basic-configuration.tex`
- Modify: `report_latex_src/sections/04-static-routing.tex`
- Modify: `report_latex_src/sections/05-ripv2.tex`
- Modify: `report_latex_src/sections/06-ospf.tex`
- Modify: `report_latex_src/sections/07-bgp.tex`
- Modify: `report_latex_src/sections/08-bgp-policy.tex`
- Modify: `report_latex_src/sections/09-failure-testing.tex`
- Modify: `report_latex_src/sections/10-advanced-tasks.tex`

**Interfaces:**
- Consumes: Existing `graphicx`, `float`, and `evidencebox` definitions.
- Produces: `\reportfigure[height]{filename-stem}{caption}{label}`.

- [ ] **Step 1: Record the failing source checks**

Run: `rg -n "\\placeholder" report_latex_src`

Expected: existing placeholder definition and calls are found.

- [ ] **Step 2: Implement `\reportfigure[height]{filename-stem}{caption}{label}`**

In `report_latex_src/report.tex`, replace the old generic macro with a conditional `\IfFileExists` implementation. The present-file branch uses `\includegraphics[width=\textwidth,height=0.82\textheight,keepaspectratio]`, and both branches emit the supplied caption and label.

- [ ] **Step 3: Migrate every visual placeholder**

Replace each section call with a unique descriptive filename stem and label while preserving its Vietnamese description as the caption. Keep the existing 7 cm and 6 cm custom heights where specified.

- [ ] **Step 4: Verify source invariants**

Run: `rg -n "\\placeholder|\\reportfigure|\[CHÈN\]" report_latex_src/sections report_latex_src/report.tex`

Expected: no section uses `\placeholder`; all prior visual slots use `\reportfigure`; table markers remain.

- [ ] **Step 5: Compile the missing-image state**

Run: `xelatex -interaction=nonstopmode -halt-on-error report.tex` twice from `report_latex_src/`.

Expected: both runs exit 0 with placeholders for missing PNGs and resolved figure references.

- [ ] **Step 6: Test the present-image branch**

Temporarily copy a small valid PNG to one expected filename, compile once, confirm the corresponding missing-file text is absent from extracted PDF text or the log, then remove only that temporary PNG.

Expected: compilation exits 0 and selects the real-image branch.

- [ ] **Step 7: Review the diff**

Run: `git diff --check` and `git diff -- report_latex_src docs/superpowers`

Expected: no whitespace errors, unrelated edits, removed table markers, or duplicate figure identifiers.

