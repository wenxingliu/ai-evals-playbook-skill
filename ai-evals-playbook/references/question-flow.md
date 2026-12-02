# Question Flow

The ordered list of questions for the guided interview. Ask them **one at a time**, in this order. Each entry gives:

- **Q**: what to ask. Reword it to fit the user's project; don't read it out robotically.
- **Fills**: where the answer goes in `template.md`.
- **Why**: a one-line reason you can share if the user is unsure why it matters.
- **Hint**: a short pointer on what a good answer looks like, shown with the question. Examples in a hint are generic illustrations, never a ready-made answer for the user's project.
- **Push back if**: answers that are too weak to use. Ask one follow-up, then accept and move on, marking it `TBD` if still unclear.

Skip a question when an earlier answer already covers it. Say what you're pre-filling ("I'll use *automated resolution rate* from earlier as the primary metric") and let the user correct it.

## Contents
- Part A: Kickoff (Q0)
- Part B: 1.1 Problem & Goals (Q1–Q8)
- Part C: 1.2 Roles (Q9–Q11)
- Part D: 2.1 Sniff Test (Q12–Q15)
- Part E: 2.2 Quantitative Evaluation (Q16–Q20)
- Part F: 2.3 Experiment (Q21–Q25)
- Part G: 2.4 Launch Readiness (Q26)
- Part H: 3.1 Leading Indicators (Q27–Q28)
- Part I: 3.2 Lagging Metrics (Q29–Q30)
- Part J: 4. Post-Launch Review (Q31)
- Part K: 0. Executive Summary (Q32)
- Final consistency checks

---

## Part A: Kickoff

**Q0.** What AI feature or product are we writing this playbook for? Give me a sentence or two, plus a short project name. (If you have a PRD, spec or doc, feel free to paste it.)
- **Fills:** title; seeds 1.1.
- **Note:** If the user pastes a document, read it and extract candidate answers for later questions. Still go one question at a time, but turn each question into a confirmation: "From your doc, the baseline looks like *6h median resolution*. Is that right?" Confirming is much faster than answering from scratch.

## Part B: 1.1 Problem & Goals

**Q1.** What business need or customer problem does this solve, and what does it cost today?
- **Fills:** Business need / customer problem
- **Why:** Every later metric should trace back to this problem.
- **Hint:** Frame it as *who* has the problem, *how often*, and *what it costs* (time, money, tickets, churn).
- **Push back if:** It's phrased in terms of technology ("we want to use GenAI") rather than a user or business pain.

**Q2.** What is explicitly out of scope for this launch?
- **Fills:** Out of scope
- **Why:** It prevents scope creep in the test sets and stops people arguing later about what "done" means.
- **Hint:** Think about adjacent use cases, other languages or regions, other user segments, or other channels.

**Q3.** Describe the AI solution itself. What does it do, where does it sit in the product, and what model or vendor does it use?
- **Fills:** New AI Feature / Solution we are evaluating

**Q4.** What's the investment: budget, team resources and timeline? (Rough numbers are fine; say "TBD" for anything unknown.)
- **Fills:** Investment Required
- **Note:** Never invent these numbers.

**Q5.** What's the business case: expected ROI, revenue impact or cost savings?
- **Fills:** Business Case
- **Why:** The 60-day review checks the actual result against this number.
- **Hint:** A simple formula is enough, e.g. volume affected × cost per unit. If the user gives inputs, you may do the arithmetic for them.

**Q6.** If we *didn't* build this, what would the team keep doing? (Rules, manual work, an existing tool, or nothing?)
- **Fills:** Status quo / baseline
- **Why:** It becomes the control in the experiment (2.3).
- **Push back if:** "Nothing exists." There is almost always a manual process or a "do nothing" path, so name it.

**Q7.** What's the one key metric you most want to move, and what is its value today?
- **Fills:** Key Metric Baseline performance
- **Push back if:** No number has been measured yet. Record it as `TBD — owner, due date` rather than estimating.

**Q8.** What result would make this worth shipping? Complete the sentence: "Ship only if ≥ ___ improvement on ___, and ___ are met."
- **Fills:** Pass/Fail criteria
- **Hint:** Tie the threshold to the business case (Q5), and add 1–2 constraints such as safety or cost.
- **Push back if:** It names more than one primary metric, or has no threshold.

→ **Checkpoint:** show the completed 1.1 section and save the file.

## Part C: 1.2 Roles

**Q9.** Who's on the core eval team? (PM, MLE/eng lead, data/eval lead, anyone else?)
- **Fills:** Key Players

**Q10.** Which subject-matter experts can judge whether an output is actually correct?
- **Fills:** SMEs
- **Push back if:** Nobody is named for a domain where correctness needs expertise (medical, legal, finance, specialist support).

**Q11.** Who can veto the launch? (Legal/Privacy, Trust & Safety, Security, Finance, others?)
- **Fills:** Veto holders (check the boxes)
- **Format:** A multi-select question works well here.
- **Hint:** Base it on the risk: PII or regulated data → Legal/Privacy; open-ended or user-facing generation → T&S; tool use or data access → Security; significant spend → Finance.

→ **Checkpoint:** show the completed 1.2 section and save the file.

## Part D: 2.1 Sniff Test

Before Q12, tell the user what the sniff test is: a quick, hands-on screen for showstoppers, limited to ≤5 scenarios, ≤2 days in total and ≤60 min per tester.

**Q12.** Where will the first test examples come from? (Production logs, support tickets, cases written by SMEs, adversarial prompts?) Include a link if you have one.
- **Fills:** Seed set / sources

**Q13.** What are the most important user journeys, ranked by priority? (Up to 5.)
- **Fills:** Critical User Paths #1–#5
- **Hint:** Concrete tasks, ranked by traffic × business importance.
- **Push back if:** It lists categories ("billing") instead of tasks ("customer disputes a double charge").

**Q14.** For each test focus (Quality, Safety/Security, Performance, UX), what is the one failure that would stop the launch?
- **Fills:** Showstopper column
- **Note:** This is one of the few places you may ask for four rows in a single turn (one per focus area), because four separate questions here feel tedious.
- **Hint:** A showstopper is binary and observable: a single test either reproduces it or it doesn't.
- **Push back if:** A showstopper isn't binary or observable ("answers should be good").

**Q15.** Who tests each area, and when do they stop? (e.g. "after 30 samples, or at the first reproducible PII leak")
- **Fills:** Tester(s), Stop Criteria
- **Note:** Leave Pass/Fail unchecked. The three default Pass/Fail rules stay unless the user wants stricter ones.

→ **Checkpoint:** show the completed 2.1 section and save the file.

## Part E: 2.2 Quantitative Evaluation

**Q16.** What is the single primary metric for the Go/No-Go decision, how exactly is it computed, and what threshold must it meet?
- **Fills:** Primary row: Metric, Definition, Threshold
- **Note:** Start from the key metric in Q7/Q8 (confirm it with the user), then ask for the precise definition.
- **Hint:** Precise enough that two people would compute the same number.

**Q17.** What must *not* get worse? Name 2–4 guardrails (e.g. hallucination rate, safety violations, latency, cost per request, refusal rate), each with a threshold.
- **Fills:** Guardrail rows

**Q18.** Which supporting metrics would change what the team builds next? For each one: if it drops, what would you do?
- **Fills:** Supporting rows
- **Push back if:** A metric has no linked action, or there are more than about 5 of them. Remind the user not to overwhelm the team.

**Q19.** For each metric, is it scored by humans, an LLM judge, or code? And who owns the rubric, prepares the test set, reviews it, and validates the run?
- **Fills:** Human or Automated, Rubric Owner, Prepared By, Reviewed By, Validated By
- **Note:** The user can answer for all metrics in one reply. Names should come from Q9/Q10, and you can point that out.
- **Push back if:** An LLM judge has no human calibration, or one person both prepares and reviews the same test set.

**Q20.** How big is each test set, and how is it sampled?
- **Fills:** Size
- **Hint:** Use roughly 100–200+ examples for the primary metric, and more for rare-failure guardrails. Recommend stratifying by user path (Q13) and including adversarial cases.

→ **Checkpoint:** show the metric table and save the file.

## Part F: 2.3 Experiment

**Q21.** In the live test, what do we compare against? (Usually the status quo from Q6.) And who pulls the baseline data?
- **Fills:** Control / Baseline, Owner; Measurement is pre-filled from Q16 (or its online counterpart).

**Q22.** Which rollout approach fits: A/B test, Shadow (runs silently, no user exposure), Staged rollout, Beta program, or something else?
- **Fills:** Approach
- **Format:** A single-select question with a one-line trade-off per option. A/B measures causal impact; Shadow is safest but can't measure user behavior; Staged limits the blast radius; Beta gives early qualitative signal.

**Q23.** Should we randomize by user or by session?
- **Fills:** Unit
- **Hint:** Use user when outcomes carry across sessions or the experience must stay consistent; session for one-off interactions.

**Q24.** What sample size and how long a duration? (What's the smallest improvement worth detecting?)
- **Fills:** Sample size / Duration, Rollout Strategy
- **Hint:** At least 1–2 full weeks to cover weekly cycles. If the user gives you the baseline rate and the minimum detectable effect, offer a rough sample-size calculation.

**Q25.** Confirm the hypothesis. Assemble it from the user's own answers (no new content): "If we ship <X>, then <metric> will improve from <baseline> to ≥ <target>, while <guardrails> hold."
- **Fills:** Step 3 hypothesis

→ **Checkpoint:** show the completed 2.3 section and save the file.

## Part G: 2.4 Launch Readiness

**Q26.** Have any evaluations been run yet?
- If **no** (the usual case): leave the checklist and Decision blank, pre-fill the veto holders from Q11, and move on. Tell the user this section gets completed once results come in.
- If **yes**: go through the checklist items one at a time, asking for the evidence behind each. Then ask for the Decision (GO / Conditional GO / NO-GO), the decision makers and the dates. For a Conditional GO, ask for each condition with its owner and deadline.
- **Note:** Never pre-fill a GO.

## Part H: 3.1 Leading Indicators

**Q27.** Show the template's example leading indicators (these are part of the template, not your suggestions). Which of these apply to your feature? Remove any that don't, and add any feature-specific ones (e.g. tool-call failure rate for agents, empty-retrieval rate for RAG).
- **Fills:** Indicator rows
- **Note:** Keep "Safety violations = 0" for any user-facing generative feature. Make sure every guardrail from Q17 is monitored here or in 3.2.

**Q28.** For each remaining indicator: what's the alert threshold, how often is it checked, and who owns it? The user can fill all the remaining indicators in one reply; show a table with those columns left blank.
- **Fills:** Target, Check Frequency, Owner, Action

## Part I: 3.2 Lagging Metrics

**Q29.** Let's define the core production metrics, at least one per category: **Health** (e.g. p95 latency), **Behavior** (e.g. sentiment, session drop rate), and **Impact** (e.g. task completion time, CSAT). Which ones matter for you?
- **Fills:** Metric Requirement rows
- **Note:** Impact metrics must map back to the business case (Q5). Higher-is-better metrics use ≥ targets.

**Q30.** For each one: who owns it, where does the data come from, and what's the response plan when it misses target?
- **Fills:** Owner(s), Data Source, Actions
- **Push back if:** The data source doesn't exist yet. In that case add "instrument X" as an action item.

## Part J: 4. Post-Launch Review

**Q31.** Here are the default 15/30/60-day review questions. Are there 1–2 project-specific questions you'd add to each checkpoint? And can you confirm the data sources?
- **Fills:** Question and Data Source rows (Finding/Action stay blank before launch).
- **Note:** If the feature has already launched, go through each review question one at a time to fill in findings and actions, comparing actuals with the thresholds from Q8 and Q16.

## Part K: 0. Executive Summary

**Q32.** Write the Executive Summary using only the user's answers so far (add nothing new), in 4–6 sentences: the problem and its cost, the AI solution, the expected value (with numbers), the risk of inaction, and the current decision status. Then ask: "Anything you'd change?"
- **Fills:** 0. Project Summary; also the Owner and Outcome in the header line.

---

## Final consistency checks

Run these after Q32 and report the results to the user. Fix what you can; anything else becomes an open item.
1. The primary metric is the same in 1.1 Pass/Fail, the 2.2 Primary row, the 2.3 hypothesis, and the 2.4 checklist.
2. Every 2.2 guardrail is monitored in 3.1 or 3.2.
3. The 2.3 control matches the 1.1 status quo (or the difference is explained).
4. Every 1.2 veto holder is part of the 2.4 sign-off.
5. The 3.2 Impact metrics and the section 4 ROI question trace back to the 1.1 Business Case.
6. Every owner named in later sections appears in 1.2.
7. Unknowns are written as `TBD — owner, due date`, not invented.
