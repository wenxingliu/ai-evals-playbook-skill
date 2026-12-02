# ai-evals-playbook

This skill is used in the Maven course **[AI Evals Certification: Master Building Reliable AI](https://maven.com/ai-evals-and-analytics/ai-evals-analytics-playbook)**.

A Claude Code skill that walks you through the **AI Evals & Analytics Playbook** in a guided interview. It asks one question at a time, about 33 in total (Q0–Q32), and writes your answers into a finished, shareable eval plan for an AI or LLM feature launch.

It works like an eval coach sitting next to you. Each question comes with a hint about why it matters and what a good answer looks like. When an answer is too vague to use, the coach asks one gentle follow-up. The coach does **not** write your answers for you: you think the plan through, and the skill keeps it structured and consistent.

Author: [Stella Wenxing Liu](https://github.com/wenxingliu)

## What you end up with

A Markdown file, `AI Evals Playbook - <Project Name>.md`, that follows the playbook template:

| Section | What it covers |
|---|---|
| 0. Project Summary | Executive summary built only from your answers |
| 1.1 Problem & Goals | Customer problem, scope, solution, investment, business case, baseline, Pass/Fail criteria |
| 1.2 Roles | Core eval team, subject-matter experts, veto holders |
| 2.1 Sniff Test | Seed examples, critical user paths, showstoppers, testers and stop criteria |
| 2.2 Quantitative Evaluation | One primary metric, guardrails, supporting metrics, scoring method, owners, test-set sizes |
| 2.3 Experiment | Control, rollout approach, randomization unit, sample size and duration, hypothesis |
| 2.4 Launch Readiness | Go/No-Go checklist and decision (left blank until real results exist) |
| 3.1 / 3.2 Monitoring | Leading indicators with alert thresholds; Health / Behavior / Impact metrics |
| 4. Post-Launch Review | 15-, 30- and 60-day review questions and data sources |

After the last question, the skill runs a set of consistency checks. For example, it confirms that the primary metric is the same everywhere it appears and that every guardrail is monitored. It then offers a Word version via `pandoc`.

## Install

The skill itself is the `ai-evals-playbook/` subfolder; this README sits outside it and is not part of the skill. Claude Code only loads skills from a `.claude/skills/` folder, so link the subfolder into one.

Available in every project:

```bash
ln -s ~/dev/ai-evals-playbook-skill/ai-evals-playbook ~/.claude/skills/ai-evals-playbook
```

Available in one project only (for example, a course folder):

```bash
mkdir -p "<project>/.claude/skills"
ln -s ~/dev/ai-evals-playbook-skill/ai-evals-playbook "<project>/.claude/skills/ai-evals-playbook"
```

You can copy the subfolder instead of linking it. A link means edits made here apply right away.

## Use

1. Open Claude Code in the folder where you want the playbook saved.
2. Type `/ai-evals-playbook`, or just ask something like *"help me write an eval plan for our support chatbot"*. The skill also triggers on its own.
3. Answer each question. If you have a PRD or spec, paste it in at the first question (Q0). The skill pulls candidate answers from it, so most later questions become quick yes/no confirmations.

Plan on **20–40 minutes**. You can answer in English or Chinese; section headings stay in English unless you ask otherwise.

### Commands you can say at any time

| Say | What happens |
|---|---|
| `not sure` | One more hint from a different angle; if still unsure, the answer is recorded as `TBD — owner, due date` |
| `skip` | Recorded as `TBD`, moves on |
| `go back` / `change my answer to Q7` | Updates that answer and anything that depends on it |
| `show progress` | Shows the playbook so far |
| `pause` | Saves the file; ask to *continue the playbook* later to resume |

### Saving and resuming

The file is saved at the end of each section (after Q8, Q11, Q15, Q20, Q25 and so on), not after every answer. When you start the skill again in the same folder, it finds the existing `AI Evals Playbook - *.md` and offers to pick up at the first unanswered question.

## Built-in rules

- **No invented facts.** Budgets, baselines, ROI, names and dates come only from you. Anything unknown is recorded as `TBD — owner, due date`.
- **The launch decision is never pre-filled.** Section 2.4 stays blank until you report real evaluation results.
- **Template defaults are kept** unless you deliberately change them: the sniff test is capped at 5 scenarios, 2 days and 60 minutes per tester; there is exactly one primary metric plus guardrails; and every supporting metric must be tied to an action.

## Files

```
README.md                                       This file (not part of the skill)
ai-evals-playbook/                              The skill folder: link or copy this into .claude/skills/
├── SKILL.md                                    Interview rules: one question per turn, turn format, user commands, saving, finishing
└── references/
    ├── question-flow.md                        The ordered questions Q0–Q32, each with hint, rationale and "push back if" criteria, plus final consistency checks
    └── template.md                             The blank playbook that defines the output structure
```

## Customizing

All paths below are inside `ai-evals-playbook/`.

- **Change or reorder questions:** edit `references/question-flow.md`. Keep each question's "Fills" line pointing to a real field in the template.
- **Change the output structure:** edit `references/template.md`, then update the matching "Fills" lines in the question flow.
- **Change coaching style or rules:** edit `SKILL.md`.

## Dependencies

| Dependency | Needed for | Notes |
|---|---|---|
| Claude Code (CLI, desktop or IDE) | Everything | The skill uses the structured multiple-choice question tool when it's available and falls back to listing options inline |
| `pandoc` (optional) | Word export | `brew install pandoc`. Without it, the skill falls back to the docx skill |
