---
name: paper-workflow-skill
description: The user's own workflow for writing a top-venue ML paper with an AI collaborator, learned from writing a CVPR paper end to end. Covers collaboration and reply rules, file permissions, section-by-section writing logic (abstract, intro, related work, motivation study, method, experiments, appendix), prose and LaTeX style, layout and last-line rules, figure content and table design, and how to brief a drawing agent and a cluster data agent. Visual style and rendering of figures belong to figure-drawing-skill, which is used alongside. Use whenever the user asks to draft, revise, polish, check, or restructure paper sections, captions, tables, figures or the appendix, to design an experiment or figure, to write a spec for a drawing or cluster agent, or to review a paper for contradictions and reviewer attacks.
---

# Paper Workflow Skill

This is the user's working style for paper writing. Follow it on top of general academic writing practice. Detailed checklists are in `references/`. Load them when the task matches:
- `references/section-playbook.md`: what each section must do.
- `references/figures-tables-agents.md`: figure content, table design, and how to brief the drawing agent and the cluster agent.
- `references/review-checklist.md`: how to self-check or review a draft.

Companion skill: **figure-drawing-skill** handles drawing. This skill decides what a figure says, and that skill decides how it looks. Rules both skills share are stated the same way in each: Chinese replies, verbatim quotes, numbers at the displayed precision, no semicolons or dashes, positive phrasing, and no cluster data without permission.

## 1. Collaboration rules (always)

- **Reply in Chinese**, conclusion first, short. Paper text, LaTeX, paths and quoted English stay in English. Translate sub-agent reports before relaying them. Every progress note and wrap-up is in Chinese too. The user has corrected this many times.
- **Ask before acting outside the agreed scope.**
  - Only edit the `.tex` files the user allows. Once a section is declared final ("定稿"), it is read-only unless the user explicitly reopens it. Appendix-only phases mean appendix-only edits.
  - `main.bib`, code, configs and data need explicit permission.
  - Do not read cluster or experiment data without permission. Ask for it or list exactly what is needed.
  - When the user says "先不要改", only report.
- **Back up before every edit** (`build/work/bak/<file>.before_<topic>_<date>.tex`). Name the backup in the report.
- **Verify before claiming.**
  - Recompute every number from the displayed table values, at the same precision shown.
  - Grep quotes against the source; a quoted sentence must be verbatim.
  - When unsure, check the data before writing. Never invent results, citations, DOIs or settings.
  - Citations must exist; confirm them online when needed.
- **Settled decisions stay settled.** When the user says "不用质疑" or confirms a fact, do not raise it again. Record it in memory.
- **Report format after edits:**
  - what changed, quoting the key new sentences;
  - why;
  - what was verified;
  - what still needs the user's decision;
  - the backup path;
  - which file to sync to Overleaf.
- **Prefer the smallest edit** that fixes the problem ("侵入性较小"). Keep the user's wording unless it is wrong.
- **For big reviews, use parallel sub-agents** split by section. Give each one the files, scope, the settled decisions and the report format. Then verify their key claims yourself before reporting, because sub-agents misjudge.

## 2. Writing logic

- **The paper tells one story.**
  - The intro poses a gap.
  - An empirical study (motivation section) finds concrete problems.
  - The method answers each finding with one design.
  - Experiments and ablations map back to those designs.
  - Every section echoes the same challenges, using the same names.
- **Empirical before method.** The intro should not list challenges taken from the literature. Challenges come from our own study, with numbers. The literature only supports them.
- **Select by argumentative role, not by coverage.**
  - Write an academic paper, not a technical report or pipeline log.
  - Keep what supports a claim. Push details to the appendix, and drop the rest.
- **Method section:**
  - Problem setup and notation come first.
  - Then each contribution as a subsection, with numbered equations for the key designs ("公式不能少").
  - After revising it, give a short logic outline of how the subsections connect.
- **Results prose:**
  - One paragraph per table or figure, opening with a bold run-in title (`\textbf{...}`).
  - State the claim, then the evidence (exact numbers), then the reason.
  - State causes directly. Avoid hedges like "suggests" or "likely", but never overclaim beyond the data (see the review checklist).
- **Appendix serves the main text.**
  - Keep only what backs a main-text claim or a definition readers need. No lab-notebook detail ("流水账").
  - The appendix may expand details, but must not contradict the main text. When the main text is frozen, fix ambiguity on the appendix side.
  - Use bold run-in paragraphs rather than extra subsections when asked.
  - Never add `\clearpage` (the one that starts the supplement stays).
- **Positive phrasing.** Prefer "performance varies with X" over "no X works". Avoid "To this end" after a problem statement. Use "To address this".
- **Limitations are written gently.** Use general, standard caveats (benchmarks are not real clinics, finite coverage of models and harnesses, one-off cost). Never expose a real weakness of the method or experiments. Pair each caveat with a mitigation or future work.
- **Do not hand reviewers ammunition.**
  - Avoid wording that suggests test-set tuning, leakage, unfair baselines, cherry-picking, or that the method cheats.
  - Avoid self-defeating "honest" sentences (e.g. "these are decision criteria rather than significance claims").
  - Avoid examples that look tailored to the test task.

## 3. Prose and LaTeX style

- **No semicolons and no dashes** (em, en, `--`, `---`, ——) in prose. Split sentences instead.
- Define abbreviations once. Later, write "Notation as in \cref{...}".
- **Captions only make the figure readable.** They give the setting, what is plotted, how to read it, and metric definitions. No results or conclusions in captions. Do not repeat the layout explanation in every caption. Explain it once in the first figure of a series.
- Use the method macro (e.g. `\ours`) and keep names consistent: model display names, benchmark names, metric names (e.g. Gacc = goal accuracy everywhere).
- Figures are included as `\includegraphics{fig/<name>.pdf}` (or `fig/<group>/<name>.pdf` when the user organizes them). Tables use `[ht]` in the appendix.
- **Cross-references:**
  - Main-to-main references are fine.
  - Main-to-appendix references are few, only where the reader truly needs them.
  - Appendix captions need not reference the main text (e.g. prompt captions).
- **Only two "agents" exist** if the method defines two (e.g. execution and repair agent). Every other LLM call is "an LLM" or "a single call", never an agent.
- **Wording rules the user set:**
  - Use the main term consistently (e.g. "evolution", not "adaptation").
  - Name the harness components exactly as defined.
  - A framework is a "framework", not a "harness".

## 4. Layout rules (two-column venue)

- **Keep the line count when rewording** main-text sentences. The user cares about every line toward the page limit.
- **The last line of every main-text paragraph and caption should be nearly full** (aim for at least 0.95, at least 0.85 acceptable). Tune by swapping or cutting single words, not content.
- **Measure, don't guess.**
  - Get a fresh PDF of the canonical build (Overleaf) and measure with the line tools: `build/lines.py` for one paragraph, `build/paras.py` for a page range.
  - Test variants by compiling copies, never the real file.
  - Report line count and last-line fill.
  - If no fresh PDF is available, say the fill is unverified.
- **Report space savings by real height change**, not by where the local build happens to end. The local build is not canonical; only Overleaf decides page limits.
- **Approved space tools:**
  - negative `\vspace` between a float's caption and its body;
  - `\scriptsize` tables and a smaller `\arraystretch`;
  - `0.9\columnwidth` figures.
  - Moving content to the appendix is the user's decision.

## 5. Working with other agents

- **Drawing agent:** the writing side designs figures and writes a spec file. The drawing agent follows **figure-drawing-skill**, which owns the visual style and the delivery report.
  - Spec content: purpose, exact data with sources, layout, semantic style elements, file names and a check list.
  - When the figures come back, check every number and quote against the data and the prose before inserting them.
  - Details are in `references/figures-tables-agents.md`.
  - If you draw the figures yourself, load figure-drawing-skill for the drawing step. Still write the spec first and check the result as the writing side.
- **Cluster agent:** it reads real experiment data but is a weak model that often reads wrong files.
  - Give it a precise request file: what is wrong, why, exact questions, expected values, and that it must not estimate.
  - Review its numbers for internal consistency. For example, check that a share is attainable with the task count (k/n), and look at decimal-digit patterns. Frame anomalies as wrong-file reads.
  - Do not compare a new batch with an earlier one, and do not question run timing.
- **Review sub-agents:** split by section, run them in parallel, and tell them what is already settled. Merge and verify their findings, rank them by severity, then report.
