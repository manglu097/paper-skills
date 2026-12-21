# AI research paper skills

Two companion skills for writing and drawing a top-venue ML paper with an AI collaborator, distilled from one CVPR paper written end to end.

| Skill | Side | What it covers |
|---|---|---|
| [`paper-workflow-skill`](paper-workflow-skill/SKILL.md) | Writing | Collaboration and reply rules, file permissions, section-by-section logic (abstract, intro, related work, motivation, method, experiments, appendix), prose and LaTeX style, layout and last-line rules, table design, how to brief drawing and data agents, self-review checklist |
| [`figure-drawing-skill`](figure-drawing-skill/SKILL.md) | Drawing | First-time setup (palette, font, sizes, output folder), shared style module, layout taste, text and number fidelity, data-reading rules, trial and batch workflow, delivery report, notes per figure type |

The two are used together. The writing side decides what a figure shows, writes its spec and caption, and checks it against the prose. The drawing side owns visual style, rendering and the delivery report. Color values live only in `figure-drawing-skill/references/default-style.md`.

## Install

Claude Code discovers skills in `~/.claude/skills/<name>/SKILL.md` (personal, all projects) or `<project>/.claude/skills/<name>/SKILL.md` (project-level).

```bash
git clone https://github.com/<user>/paper-skills.git /tmp/paper-skills
mkdir -p ~/.claude/skills
cp -R /tmp/paper-skills/paper-workflow-skill /tmp/paper-skills/figure-drawing-skill ~/.claude/skills/
```

Or symlink the two folders if you keep the clone around:

```bash
ln -s /tmp/paper-skills/paper-workflow-skill ~/.claude/skills/paper-workflow-skill
ln -s /tmp/paper-skills/figure-drawing-skill ~/.claude/skills/figure-drawing-skill
```

## Structure

```
paper-workflow-skill/
  SKILL.md
  references/
    section-playbook.md
    figures-tables-agents.md
    review-checklist.md
figure-drawing-skill/
  SKILL.md
  references/
    default-style.md
```
