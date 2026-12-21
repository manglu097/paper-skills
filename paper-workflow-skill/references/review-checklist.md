# Review checklist

Use this to self-check a section before handing it back, or when the user asks for a full review. Report only substantive issues, ranked by severity. Skip trivia.

## A. Internal consistency
- Every number in the prose equals the displayed table or figure value. Recompute differences at the displayed precision; e.g. 66.75 − 62.51 = 4.24, so write 4.24, not 4.25 from the raw data.
- Counts add up: splits, tasks, runs, shares, totals in tables versus the prose.
- The same metric, symbol, threshold or definition is identical everywhere: main text, appendix, algorithm, hyperparameter table, captions.
- Monotonic claims ("X follows Y", "every", "never", "only") are true for every row. Otherwise soften them ("broadly", "most").
- Claims of "best everywhere" or "never below" hold in every setting.

## B. Consistency with the main text
- The appendix never contradicts the main text. If the main text is frozen, resolve the conflict on the appendix side (define, qualify, expand).
- Mechanism claims match the method as described. Typical traps:
  - "must keep solved tasks solved" versus an allowed $B_{\max}$ break;
  - "append-only" versus allowed modifications;
  - "global edits run in full" versus "every patch passes Fork Replay";
  - "each benchmark evolves its own harness" versus "repairs some benchmarks at the expense of others".
- Examples quoted from runs fit the method's claims (e.g. local edits act on trigger).

## C. Reviewer-attack scan
- **Test-set leakage:** hyperparameters "chosen from" an analysis on the test split; held-out data visible to the optimizer (e.g. "consider all member tasks" in a repair prompt); test failures reaching the repair agent.
- **Unfairness:** baselines not given the same budget, feedback or backbone; judge model from the same family as one backbone (add "all comparisons are within one backbone").
- **Overclaims:** causal explanations the data do not support; a counterexample exists in the same table; a "no stronger model needed" claim without evidence.
- **Self-defeating sentences:** honest asides that hand reviewers ammunition (small samples, no significance, a checker that "cannot decide 88%", "upper bounds" in the wrong direction).
- **Circular claims:** "derived independently" or "not fixed in advance" when the setup already assumed it.
- **Cherry-picking or tailoring:** case studies whose quoted edit names the exact test answer; failure cases that contradict a headline claim.
- **Impossible values:** shares not attainable as k/n; token or cost numbers off by orders of magnitude for the stated definition.
- **Undefined terms:** metric naming that differs from common use (e.g. pass@k meaning completion); symbols used before they are defined.

## D. Not appropriate for the appendix
- Engineering bookkeeping (container sizes, ports, commit chains), unless it is needed for fairness.
- Exhaustive tables that support no claim.
- Repeating what a main-text figure already shows.

## E. Text versus figure (case studies, qualitative figures)
- Every number, step count, quote and component label in the prose appears in the figure.
- The quoted rule in the prose is the one shown in panel (b), and it is verbatim.
- The figure shows no claim the prose does not make, and the prose makes no claim the figure cannot show (add "not shown" or drop it).

## F. Style pass
- No semicolons or dashes in the prose.
- Abbreviations are defined once.
- Captions carry no results.
- Only the defined agents are called "agents".
- Names are consistent.
- References resolve, `\begin`/`\end` are balanced, and figure files exist.
