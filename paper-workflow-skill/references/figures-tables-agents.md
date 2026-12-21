# Figures, tables, and agent briefs

## Figure design (writing side)
Visual style and rendering belong to **figure-drawing-skill**: palette, semantic colors, font, sizes, layout taste, overlays and output. Its `references/default-style.md` holds the color values. Do not restate them in a spec. Name the semantic element instead, e.g. "c3 Long-term memory chip". The writing side decides:
- **The point:** one sentence per figure, tied to the claim it supports.
- **The content:** which cases, numbers and quoted sentences appear, chosen by argumentative role (`section-playbook.md`, Appendix).
- **The panel count:** fewer panels, more integrated figures. One display per experiment.
- **The placement:** single column or full width, and the target height against the page budget.
- **The caption and the prose.** Notes on how to read the figure go in the caption, so ask the drawing side to keep them out of the figure.

## Table style
- **Best and second best** go in separate rounded pills (`\bestcell` blue bold, `\secondcell` rose) with white gaps between them, never joined cell fills. The exception is one method's several rounds, which get one vertical band.
- **Add information:**
  - a baseline type column;
  - the gain over the base model (subscripts plus a "vs. H0" row);
  - logos for models and harnesses;
  - category icons above the benchmark names.
- If every column is full of ties (e.g. 100.00), shade only the Avg. column and say so in the caption.
- In the appendix, use `[ht]`. A wide multi-setting table can be `table*`.

## Experiment and figure design files
- Each figure group gets a folder with a `SPEC.md`, the data CSVs and a short README. One display per experiment.
- The README is short: bullets with the purpose, the expected trend (labelled as expectation, not result), the data fields, and the checks.

## Briefing the drawing agent (spec file)
Write one markdown file per batch, e.g. `app/<topic>/FIGS_*.md`. Include:
1. **Overview table:** each figure, whether it is new, changed or unchanged, and its output file name.
2. **Per figure:**
   - The point the figure must make, in one sentence.
   - The data source paths, with the exact numbers already verified, so the agent need not hunt for them.
   - The layout: size, panels, what goes where, and the target height.
   - Exact text: quotes verbatim from the source, plus the rule "only '…' may be used to shorten".
   - Style details that matter by semantic name, e.g. which component chip or the score bars, and which score is shown (aggregate, fractional reward, AUROC, checks passed).
   - Why a choice was made, when it is not obvious, e.g. why memory rather than skill is quoted.
3. **Data reading rules:** the drawing side already applies them (figure-drawing-skill §4). State only what is specific to this batch: the exact files it may open, any image paths, and what must not be opened.
4. **Delivery:** ask for the delivery report in figure-drawing-skill §6. State the output folder and file names, and ask for a trial figure first when the batch shares a kit.
5. **Retired files:** list which old figures are no longer cited.

After delivery, read the delivery report, then view every PNG. Check numbers, step counts, quotes and claims against the prose and the data. Then align the prose (and captions) with the figure: name the component the figure shows, describe the sentence actually quoted. Update figure heights in the page budget, and list the new files the user must upload to Overleaf.

## Briefing the cluster agent (data request)
- **For each table to fill:** a CSV template with headers and rows prefilled, plus a README with the meaning of each field, its source file and field name, the aggregation, the precision, and a check row that must equal a known main-table value.
- **State expected trends** only as sanity checks, with the rule "if the measurement disagrees, the measurement wins; never tune data to match".
- **For suspected errors:** write `REQUEST_<topic>.md` with what the paper says now, why it looks wrong (with arithmetic), the possible explanations, numbered questions, and what the writing side will change afterwards. Do not change anything until it is confirmed.

## Reviewing cluster numbers
- **Attainability:** a share over n tasks must equal k/n. For example, 95.00 is impossible with n=108, where the nearest values are 94.44 and 95.37.
- **Decimal-digit patterns:** placeholders show few distinct decimals or uniform last digits.
- **Internal consistency:** prefilled main-table values match, units and orders of magnitude are plausible (tokens per task times the number of runs), oracle ≥ selection.
- When the user confirms a number is right but the definition is unclear, **fix the definition** (e.g. "per candidate patch") rather than the number.
