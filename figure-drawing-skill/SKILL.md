---
name: figure-drawing-skill
description: The user's own habits for drawing publication figures (top-venue ML paper, matplotlib or PPTX) with an AI drawing agent. Covers first-time setup questions (palette, font, sizes, output folder), the shared style module, layout taste, text and number fidelity, data-reading rules, iteration and delivery. Use whenever the user asks to draw, redraw, polish or batch-produce paper figures (teasers, result plots, Pareto plots, case-study panels, prompt boxes, method diagrams), or hands over a figure spec file (SPEC.md, *FIGS*.md). Scope is drawing and rendering. Deciding what a figure must show, writing its spec and caption, and checking it against the prose belong to paper-workflow-skill, which is used alongside.
---

# Figure Drawing Skill

How the user wants figures drawn. These rules come from drawing about 40 figures for one CVPR paper: a teaser, motivation plots, a method diagram, result and Pareto plots, case-study panels and prompt boxes. Specific colors and paths belong to each project. Ask for them once and record them, as described in section 0.

Reply to the user in Chinese, conclusion first, briefly. Translate sub-agent reports before relaying them. Code, file names and the figures' own text stay in English.

## With paper-workflow-skill

The two skills are used together, and each rule has one owner:
- **paper-workflow-skill (writing side):** decides what each figure must show, picks the cases and the quoted sentences, writes the spec, writes captions and prose, and checks delivered figures against the text.
- **This skill (drawing side):** owns the visual style (`references/default-style.md`, `style.py`), the layout, the rendering, the in-figure fidelity checks and the delivery report (§6).
- **Shared rules, stated the same way in both:** Chinese replies, verbatim quotes, numbers at the displayed precision, no semicolons or dashes, positive phrasing, and no cluster data without permission.

The hand-off runs: spec → trial figure → user approval → batch → delivery report → writing-side check, then captions and prose are aligned. When one agent plays both roles, it still writes the spec first and the delivery report last, so the check is never skipped.

The spec states intent. Improve the design where it helps (§5), but keep its facts, quotes and numbers, and report every layout deviation with its reason.

This skill's style takes precedence over generic chart guidance, e.g. a dataviz skill's default palette or chart-form rules.

---

## 0. First drawing in a new project: set up once

If the project already has a `style.py` or recorded choices in memory, reuse them and skip this step. Otherwise, before the first figure, ask the user in one short message and wait for answers. Propose the user's defaults from `references/default-style.md` for each item, so the user only confirms or edits:

1. **Palette**: 6 base colors plus 3 extension colors, all muted (grey-blue, grey-pink, peach, grey-green, lavender, sand, teal type). Also ask for:
   - one dark emphasis color for "ours" (a navy), used for text and markers;
   - one dark contrast color for the baseline or errors (a deep rose);
   - text ink (near-black, never #000), secondary grey, rule grey, paper white.
2. **Semantic color maps**: anything that recurs across figures gets one fixed color, such as components, method types or benchmark groups. After that it never changes. Method types are coded by both color and marker shape.
3. **Font**: one font family for everything, e.g. Arial. Ask about a hand-drawn font only for a method diagram, and even then it must be one font, clean and legible.
4. **Sizes**: the venue's column width and full width (CVPR: 3.25 in and 6.875 in), and the minimum font size at final print size (6 to 6.5 pt).
5. **Display names**: the method name and the official model and benchmark names, given as a mapping from data ids (old ids in CSVs) to display names.
6. **Output**: the figure folder, and the format, which is always PDF plus a 600 dpi PNG.

Then write `style.py` in the scripts folder. It holds:
- the palette constants and semantic maps;
- the font setup, with `pdf.fonttype 42` so fonts are embedded and editable;
- the display-name map;
- `text_width(fig, s, **kw)`, which measures a rendered string in inches;
- `save(fig, name)`, which writes the PDF and the 600 dpi PNG.

Every figure script imports it. Record the choices in memory so later sessions reuse them without asking again.

---

## 1. Code organisation

- **One script per figure**, all in one scripts folder, all importing `style.py`. Scripts read the data CSVs and write only to the output folder.
- **A shared kit when a series shares a look**, e.g. `case_kit.py` for case panels or `prompt_kit.py` for prompt boxes. Each figure is then a small module with a `main()`, and a runner can re-render all or selected figures, e.g. `fig_cases.py S2 S10`. Parallel agents must not edit the kit. They work around kit limits locally and report them.
- **Draw in inches on one full-figure axis**: `ax.set_xlim(0, W); ax.set_ylim(H, 0)`, with y pointing down. Place every panel, label and arrow by explicit coordinates. Measure text with `text_width` and lay it out; never guess. This gives full control over spacing and alignment, which `subplots` does not.
- **Asserts as guards**:
  - every key number in the figure is asserted against the data file at render time;
  - text that might overflow its box is asserted to fit, so a failing render beats a silently clipped label.
- **Redesigns go to new files** (`_v3`, `_cards`, `_bands`). Never overwrite a figure the user approved. The user decides which version replaces it.
- When a spec revises a figure (v2), update the module and the runner's figure list. Leave retired outputs on disk; do not delete them.

---

## 2. Layout taste (the most frequent feedback)

- **No large empty areas.** Fill a sparse side panel with a meaningful key number, or shrink the figure. If one region of a layout is always half empty, choose another layout. Example: a horizontal (a)|(b)|(c) layout beat a vertical one whose right column was sparse.
- **Balanced whitespace.** Spacing between blocks and rows is even. Text inside cards is centred vertically in its free band. No text touches a box edge. Titles get breathing room above the content.
- **Line pitch at least 1.2 times the font size** for multi-line text. Dense, tight text was the main complaint about a teaser draft.
- **One color element per meaning.** Do not repeat a component color as chip plus marker plus legend in the same spot. A labelled card whose header tab carries the color is enough.
- **Group with light background blocks**, e.g. one light card per case, instead of borders everywhere. When the user asks for background blocks, offer two variants and let them choose.
- **Read in a clear logical order**: left to right, numbered cards, arrows, timelines. Information must never look scattered.
- **Restraint.** "整洁得体，不要花里胡哨" (clean and decent, nothing fancy). Show only what carries the point. Drop decorative paths, ids and duplicate labels. Before adding an element, ask whether a reader needs it; when unsure, propose dropping it.
- **Edges aligned** across rows and panels: same cell widths in every row of a multi-row figure, shared y ranges where comparison matters (e.g. per row of a 2×2 grid), y tick labels only on the left column.
- **Full width when single column cramps the labels.** Say so when proposing it.
- **Explanations go in the caption**, not in the figure. This covers what hatching means, how to read a score bar and data notes. The figure itself holds labels, numbers and short captions of 8 words or fewer under nodes.
- **Overlay on images**:
  - Draw only what a method actually produced.
  - Use fixed overlay colors: reference = green dashed, baseline = rose, ours = navy, lw 0.8.
  - To point at a location use a white dashed box or a small white arrow. Never use rings or circles, because they read as a method's annotation.
  - Medical images keep their original pixels with no filters.
- **Correctness marks** use both symbol and color (✓/✗ badges), never color alone. When a result is not binary, e.g. 0.24 → 0.71, use grey and navy score badges instead of ✓/✗.

---

## 3. Text inside figures

- **Verbatim quotes.** Text quoted from a prompt, skill, note or model output is copied exactly. The only allowed edit is "…" for an omission, including at the start or end of a fragment cut from inside a sentence. LaTeX prompt listings, which the writing side typesets, use `[...]` instead. Keep capitalisation and final punctuation. Check every quote with `grep` in the source before drawing.
- **Quote what made the difference**: the sentence that matches what the run actually did. Pick a general rule rather than a sentence that names the task's specific items, which reads as if it were written for the question.
- **No semicolons or dashes in figure sentences**, the same as in the prose. Skill or prompt text quoted verbatim keeps its own punctuation.
- **Avoid "no X" claims.** Phrase captions and summary lines positively.
- **Numbers**:
  - match the tables to the displayed precision;
  - compute differences from the displayed two-decimal values, so 64.94 − 62.36 = 2.58, not 2.57 from the raw values.
  - Gains carry a sign (+9.30). Use the minus sign (−), not a hyphen, on axes.
- **Score definitions differ by benchmark.** State which score is shown (aggregate, fractional reward, AUROC, checks passed), and report it so the caption can say it.
- **Step counts** are defined once, e.g. the 1-based index into the logged tool calls including all tools, and used the same way in every figure.

---

## 4. Data and fidelity rules

- **Spec says X, data says Y: draw Y and report the mismatch.** Never bend data toward the spec or the story. Typical mismatches are a count over the wrong window, a paraphrase sold as a quote, a mislabelled image or a wrong failure mechanism.
- **Read only small files**: summaries, verifier scores and manifests. Never open huge logs or base64 dumps. To verify a sentence, `grep -n` the phrase and look only at matching lines.
- **Open only the images the spec names.** Never traverse image folders or run recursive find or grep on slow or network mounts.
- **Outside the project, read only the files the spec names.** Ask before touching any other path. Other cluster data comes from the user or the cluster agent. Do not fetch it yourself.
- **Parallel calls return out of order.** Pair images with their calls by call id or tool-result order, not by call order. When it matters, verify with metadata or pixel similarity.
- **Honest framing of failures**:
  - Describe a failure by its verified mechanism, e.g. "the roster listed the patient, but a missed match left no case".
  - Do not use a flattering story the data does not support, e.g. "sources were missing".
  - Keep failure figures restrained, as boundaries rather than defects.

---

## 5. Workflow per figure

1. **Read the spec and the data.** Restate the figure's one-sentence point. Note what you would do differently. The user welcomes better design ideas instead of literal spec following, so propose them briefly.
2. **Trial first for a series.** Draw the one figure that has every element of the series, e.g. images, overlays, chips, quotes and score bars. Let the user approve it, then batch the rest with the same kit.
3. **Look at every render.** Read the PNG, and crop zoomed regions with PIL to check small text, overlays and overlaps. Do at least two visual passes per figure.
4. **Fix and re-render** until nothing is clipped, crowded or empty. Typical fixes: move a label off a crowded point (with a short grey leader line), widen a column, rebalance gaps, shorten a caption.
5. **Batch with sub-agents only after the template is approved.** Give each agent:
   - the spec sections and the kit;
   - the approved reference PNG to match;
   - the data rules and the verbatim-quote rule;
   - the rule not to edit shared files;
   - the request to report size, spot-checked numbers, spec mismatches and layout deviations.
   Then review every returned figure yourself and fix cross-figure inconsistencies centrally, e.g. a font below the floor or a punctuation rule.
6. **Back up before changing an approved figure** (copy the PNG and the script to a temp folder) so a regression can be compared or reverted.

---

## 6. Delivery report (to the user, in Chinese, short)

Write it so the writing side can check it directly against the prose. For each figure:
- output paths and actual size (W × H in), so the writing side knows the height and which files to upload;
- what changed;
- the numbers checked and their source files, and which score is shown;
- each quote with its source file and the grep line it was checked against;
- every spec mismatch, with what was drawn instead;
- every deviation from the spec layout, with the reason;
- anything not verified.

Add a few lines for the writing side: facts the caption or text must not contradict, and appendix tables to update. Ask only for decisions that are genuinely the user's, with a recommendation.

For many figures, also write a hand-off file next to the spec. It lists sizes, how to read the figures, per-figure facts and pending spec corrections.

---

## 7. Figure-type notes

- **Teaser**: Before → edit → After cases in a grid, plus a compact results panel. Each edit is one patch card with a colored tab and short rule text. A legend row lists all components once.
- **Result scatter or Pareto**:
  - color and shape by type, marker area for a third variable, with a size legend;
  - a dashed step frontier with a lightly shaded dominated region;
  - an arrow from the base to ours with "+gain" and "+cost%";
  - label only the methods the text discusses.
- **Multi-panel line plots**: each panel's y range fits its own data with an 8% margin, unless comparison needs sharing. The main panel is wider with thicker lines. Annotate gaps with a bracket placed where it does not collide with value labels.
- **Case-study panels**: title bar (benchmark chip, task, scores) → task bar → (a) baseline | (b) the edit | (c) ours.
  - Nodes sit on a timeline, with step heads and one-line captions, and a score strip at the bottom.
  - Text-only cases use cards (tool-call, order, rubric, chat bubble).
  - Screenshots are cropped to the relevant region with a 0.5 pt grey frame.
- **Prompt boxes** (only when the user asks for drawn prompt figures; by default prompts are LaTeX `tcolorbox` listings typeset by the writing side):
  - verbatim text; the stage color in the header; highlighted rule sentences with numbered side notes;
  - shared blocks are shown once and referenced by name, not by file path;
  - two-column flow that continues across columns at paragraph or JSON-line boundaries;
  - a self-check that the displayed text equals the source after whitespace normalisation.
- **Method diagram** (often editable PPTX): numbered sub-cards and arrows, one font, refined icons, a clear reading order.
