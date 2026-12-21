# Default style (the user's choices so far)

Propose these in the setup step (SKILL.md §0). The user confirms or edits them once per project. This file is the only place the color values are written down. paper-workflow-skill points here instead of repeating them.

## Palette
- **Base, muted:** #7899B5 deep grey-blue, #B0CBDE mid grey-blue, #DDE9EE light grey-blue, #DCA99F grey-pink, #EED0BE light peach, #ABC5B8 grey-green. #DDE9EE is too light for nodes. Use it as the low end of a sequential scale.
- **Extensions**, used in this order before inventing any new muted color: #BDB3D2 grey-lavender, #D8CAA2 sand, #8FB3B4 grey-teal.
- **Emphasis:** navy #4F6F8C for ours (text, markers, overlays). Deep rose #B9776B for the baseline or errors.
- **Ink:** text #2E3A46, secondary #7D868F, rules and hatch #C9CFD4, paper #F6F9FA. Never pure black or pure red.

## Semantic map (example from MED_Harness)
Harness components c1–c8 keep these colors in every figure:

| c1 System prompt | c2 Guardrails | c3 Long-term memory | c4 Tool guidance | c5 Sub-agents | c6 Skills | c7 Scripts | c8 Plugins/hooks |
|---|---|---|---|---|---|---|---|
| #7899B5 | #DCA99F | #ABC5B8 | #B0CBDE | #EED0BE | #BDB3D2 | #D8CAA2 | #8FB3B4 |

A new project defines its own maps the same way, in `style.py`, before the first figure that needs them.

## Font and sizes
- Arial for everything, embedded with `pdf.fonttype 42`. If Arial is missing, install it, or fall back to the metric-compatible Liberation Sans.
- CVPR single column 3.25 in, full width 6.875 in. At least 6 to 6.5 pt at print size. Line pitch at least 1.2 times the font size.

## Output and names
- PDF plus a 600 dpi PNG with the same base name, written to the project's figure folder. In MED_Harness this is `fig_cr/`, with scripts in `fig_cr/scripts/` and the shared `style.py` there.
- Display names come from a map in `style.py`. Example: the old CSV id `DeepSeek-Flash` is shown as `DeepSeek-V4.1-Flash`, and `GPT-6-Luna` stays as is.
- The LaTeX side includes figures as `fig/<name>.pdf` or `fig/<group>/<name>.pdf` on Overleaf. Keep base names stable across revisions so only the file needs re-uploading. Redesigns get a new name (SKILL.md §1).
