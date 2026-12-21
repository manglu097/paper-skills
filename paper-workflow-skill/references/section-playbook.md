# Section playbook

What each section must achieve in the user's papers. Write in this order and keep one story throughout.

## Abstract
- The order is: setting with its medical or domain context, then the gap, then what we do (one sentence that tells the reader immediately what the method is), then two or three key mechanisms, then results with numbers, then generalization.
- Concise and readable on its own. Do not map every challenge one to one.
- Keep it domain-specific. Do not write it so generically that it could fit any field.
- Keep the line count when polishing.

## Introduction
- **P1, background:** the field moves from answering to acting, interactive benchmarks, and what success requires.
- **P2:** current systems and the role of the component we target (e.g. the harness).
  - Then the specific lack in this domain, e.g. general harnesses are missing and existing ones are hand-designed for specific environments and tasks.
  - Then the promise of self-evolution.
  - End with an open question that leads into our study ("when, how, and where … remains unclear").
- **P3, our empirical study and its findings with numbers:** the challenges come from the study, each backed by a measured number. The literature only supports them.
- **P4, the method:** one design per challenge, using the same names as the challenges. Then the results summary.
- **Contributions:** three or four bullets. Phrase them positively. Call the method a framework if it is one.

## Related work
- Organize it by theme, with natural transitions between themes.
- Each theme ends with a turn that states our difference and advantage.
- About 40–50 references: top venues or influential recent arXiv papers, all verified to exist.

## Motivation study (e.g. "When, How, What")
- Three research questions answered with data. Each subsection has bold run-in findings and ends with a takeaway box.
- Keep it lean. Use few subfigures (at most 2–3 panels per figure), and do not steal the results section's thunder.
- Put the exact definitions behind each number in the appendix, e.g. variance decomposition, failure taxonomy, review counts.

## Method
- Write it as a paper, not a report. The structure:
  - **Problem setup and notation:** objects, agents, the update rule, and the goal.
  - **One subsection per contribution,** each with a numbered equation and a sentence on why it addresses its challenge.
- Echo the intro, related work and motivation. Do not narrate a pipeline.
- Implementation detail goes to the appendix via `\cref`.
- Keep notation consistent across the main text, the appendix, the algorithm and the hyperparameter table.

## Experiments
- **Settings:** datasets with ID and OOD modes, baselines grouped by type, a fair-comparison sentence (same executor, toolset, split, feedback and call limit), implementation details, and the key hyperparameters.
- **Main results:**
  - one big table, plus OOD, continual evolution and a qualitative comparison;
  - then ablations, plus analyses such as test-time scaling under a matched budget and the Pareto trade-off of performance and cost.
- **One display per experiment,** a table or a figure, never both.
- Each paragraph starts with a bold claim, then gives numbers, then the reason.
- Reference papers are inspiration only. Do not copy mechanisms our method does not have.

## Appendix
- **Order:** details of the motivation study, method details (with the algorithm), implementation, datasets, baselines and metrics, further experiments, ablations, sensitivity, limitations, case studies, prompts.
- **Put a clickable table of contents** on the first appendix page, inside the supplementary title block (built by hand if any heading lives inside `\twocolumn[...]`).
- **Further experiments:** only analyses that support a main-text claim, e.g. evolver vs executor capability, cost in all settings, execution reliability, continual evolution of comparable methods. Drop analyses the user decides against (e.g. sub-scores).
- **Hyperparameters:** say the defaults were set on a small validation set before testing, and that the sensitivity analysis examines the plateau around them. Never imply tuning on the test set.
- **Case studies, as figures:**
  - Success cases use (a) the baseline trajectory, (b) the harness edit quoted verbatim, (c) our trajectory.
  - Failure cases are few and phrased as limits of perception or of task specification. Never let a failure case contradict a main-text claim, e.g. a "solved tasks stay solved" case that regresses badly.
  - Avoid cases whose quoted edit looks tailored to the test question. Do not over-specify which split cases come from.
- **Prompts:**
  - Use `tcolorbox` listings inline in LaTeX, quoted verbatim. Keep only the important templates and judge prompts, with multiple judges in one figure separated by dashed lines.
  - Captions say only what each prompt does.
  - Omissions use an inline `[...]` that does not stand out.
- **Limitations:** gentle and general (see SKILL.md §2).

## Final passes
- Check every section against the review checklist.
- Make sure every number in the prose equals the displayed table value.
- Make sure each figure matches its text.
