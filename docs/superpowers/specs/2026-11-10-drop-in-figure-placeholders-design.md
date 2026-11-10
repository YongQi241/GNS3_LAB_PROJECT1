# Drop-in Figure Placeholders Design

## Intent

Make every report figure replaceable by copying a correctly named PNG into `report_latex_src/figures/`, without editing the section source again.

## Goals

- Give every existing visual placeholder a stable filename, caption, and LaTeX label.
- Render the image automatically when its PNG exists.
- Render a clear placeholder containing the expected file path when the PNG is absent.
- Preserve the current report layout and Vietnamese descriptions.

## Non-goals

- Do not replace `[CHÈN]` markers inside tables; those represent measured values rather than figures.
- Do not invent screenshots, outputs, or experimental results.
- Do not add image formats or dependencies beyond the existing `graphicx` package.

## Constraints

- Source images use PNG filenames under `report_latex_src/figures/`.
- The report must continue to compile with XeLaTeX from `report_latex_src/`.
- Placeholder height remains configurable for unusually tall figures.

## Approaches

1. Keep generic boxes and manually replace each command with `\includegraphics`. This requires repeated source edits and does not meet the drop-in goal.
2. Use a shared file-aware macro with stable filenames. This is the selected approach because replacing a figure requires only copying a PNG.
3. Use one macro per figure. This makes filenames explicit but duplicates rendering logic throughout the preamble.

## Selected Design

Define `\reportfigure` in `report.tex`. It accepts an optional placeholder height plus a filename stem, caption, and label. It checks `figures/<stem>.png`: when present it emits a normal floating figure with `\includegraphics`; when absent it emits a framed placeholder naming that exact path. Replace every existing `\placeholder` call with `\reportfigure` and a unique kebab-case filename stem.

