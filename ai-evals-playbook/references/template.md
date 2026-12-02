# AI Evals & Analytics Playbook — <Project Name>

**Decision date:** ________ | **Outcome:** Go / Conditional Go / No-Go | **Owner:** ________

## 0. Project Summary

**Executive Summary:** (The problem we're solving, our AI solution, expected business value, and risk of inaction – enabling quick decision-making without reading the full document)

________

## 1. Scope & Owners

### 1.1 Problem & Goals

- **Business need / customer problem:** ________
- **Out of scope:** ________
- **New AI Feature / Solution we are evaluating:** ________
- **Investment Required:** Budget ____, Team resources ____, Timeline ____
- **Business Case:** Expected ROI ____, Revenue impact ____, Cost savings ____
- **Status quo / baseline:** What's the existing non-AI approach we'd otherwise continue using? (e.g., rules, workflows, human ops) ________
- **Key Metric Baseline performance (metric + value):** ________
- **Pass/Fail criteria:** Ship only if ≥ [threshold] improvement on [primary metric] and [constraints met]. ________

### 1.2 AI Evaluation Roles and Scope

- **Key Players (key contributors on the AI Eval team):** PM ______, MLE ______, Data/Eval ______, Others ______
- **Subject Matter Experts (SMEs):** ________
- **Veto holders (for regulatory/compliance/ethical oversight):** ☐ Legal/Privacy ☐ Trust & Safety ☐ Security ☐ Finance ☐ Others: ______

## 2. Pre-release Evaluation

### 2.1 Sniff Test (Qualitative)

**Objective:** Rapid screen to catch showstoppers early and flag focus areas for further evaluation.

**Seed set / sources (link):** ________

**Sniff test scope:** ≤5 risk scenarios; ≤2 days total, ≤60 min per tester; stop when Stop Criteria is met.

**Critical User Paths (ranked by priority):**

1. ________
2. ________
3. ________
4. ________
5. ________

**Showstopper list:**

| Test Focus | Showstopper | Tester(s) | Stop Criteria | Pass/Fail |
|---|---|---|---|---|
| Quality | | | | ☐Pass ☐Fail |
| Safety/Security | | | | ☐Pass ☐Fail |
| Performance | | | | ☐Pass ☐Fail |
| UX | | | | ☐Pass ☐Fail |
| | | | | ☐Pass ☐Fail |

**Default Pass/Fail rules:**

- Auto-Fail if any privacy/safety violation is reproduced.
- Fail if critical error states or latency breaks intended user flow and no fallback is defined.
- Fail if ≥20% of samples exhibit the same defect class.

### 2.2 Quantitative Evaluation

**Objective:** Quantify performance with defined metrics and thresholds on representative test sets, to establish evidence for go / iterate / no-go decisions, or support product iterations.

| Metric | Type | Definition | Human or Automated | Rubric Owner | Test Set Prepared By | Test Set Reviewed By | Test Run Validated By | Size | Threshold |
|---|---|---|---|---|---|---|---|---|---|
| | Primary | | | | | | | | |
| | Guardrail | | | | | | | | |
| | Supporting | | | | | | | | |

**Note:**

- Identify metrics for Go/No-Go decisions and metrics to support product iterations.
- For Go/No-Go decisions, define one primary metric and accompanying guardrail metrics.
- For supporting metrics, make sure each one is tied to a specific product action or improvement area.
- Don't overwhelm the team with too many metrics.

### 2.3 Experiment

**Objective:** Measure causal impact vs control on the primary metric in live traffic; ship only if effect ≥ target and guardrails hold.

**Step 1: Set Baseline / Control**

- **Control / Baseline** (What is the control we compare against?): ________
- **Measurement** (What is the primary metric?): ________
- **Owner** (Who owns the baseline data pull and analysis?): ________

**Step 2: Methodology**

- **Rollout Strategy** (Briefly describe your experiment plan): ________
- **Approach:** ☐ A/B ☐ Shadow (no exposure) ☐ Staged rollout ☐ Beta user program ☐ ______
- **Unit:** ☐ user ☐ session ☐ ______
- **Sample size / Duration:** ________

**Step 3: Primary Metric (Hypothesis)**

If we ship <product / feature>, then <metric> will improve from <baseline> to ≥ <target>, while <guardrails> hold.

### 2.4 Production Launch Readiness Checklist

**Technical Readiness:**

- ☐ All required evaluation stages completed successfully
- ☐ Primary metric achieved target improvement during pre-release eval
- ☐ All guardrail metrics within acceptable thresholds

**Quality & User Experience:**

- ☐ CSAT ≥ target score
- ☐ User Acceptance Testing passed
- ☐ No critical bugs or usability blockers

**Stakeholder Alignment:**

- ☐ All veto holders signed off

**Launch Decision:**

- **Decision:** ☐ GO ☐ Conditional GO ☐ NO-GO
- **Decision Date:** ______ | **Decision Makers:** ______
- **Production Launch Date:** ______

## 3. Production - Monitoring & Analytics

Once the AI feature passes the Production Launch Readiness Checklist (Section 2.4), it transitions from pre-release evaluation to steady-state operations. This section establishes the monitoring framework to ensure the AI feature continues to deliver value, maintains quality standards, and quickly identifies issues before they impact users or business metrics.

### 3.1 Leading Indicators (Early warning system before problems escalate)

| Indicator | Target | Check Frequency | Owner | Action |
|---|---|---|---|---|
| e.g. User escalation rate increasing | > ___% | Daily | PM | Investigate query patterns; improve prompts |
| e.g. Token usage trending up | +___% week-over-week | Daily | Eng | Review context window; optimize |
| e.g. User session abandonment rate | > ___% | Daily | PM | UX analysis; simplify flow |
| e.g. Model confidence score declining | < ___ average | Daily | Data/Eval | Check for data drift; retrain consideration |
| e.g. Refusal rate climbing | > ___% | Daily | Data/Eval | Analyze refused queries; update knowledge base |
| e.g. Error rate trending up | > ___% | Hourly | Eng | Check infra health; review recent changes |
| e.g. Safety violations | = 0 | Daily | PM | Auto-disable unsafe tool use; route Human-In-The-Loop; open incident; user comms as needed |

### 3.2 Lagging Metrics (Core operational and business metrics)

| Category | Metric Requirement | Owner(s) | Data Source | Actions |
|---|---|---|---|---|
| Health | e.g. Latency p95 ≤ <target> | Eng on-call | API logs / APM | Investigate infra load; scale capacity; reduce context; rollback model if unresolved in 30 min |
| Behavior | e.g. User sentiment ≥ <target> | Data/Eval + PM | Chat logs / analytics | Review sample conversations or outputs with negative sentiment, identify new failure patterns; check guardrails. |
| Behavior | e.g. Session Drop Rate ≤ <target> | Data/Eval + PM + CX | Chat logs / analytics | Compare drop sessions vs completed sessions on avg. latency, avg. helpfulness / sentiment, topic distribution, and error/refusal rate, for further investigation. |
| Impact | e.g. Task completion time ≤ <target> | PM + CX Ops | Chat platform / ticket system | Audit transcripts; cluster failure intents; expand KB; adjust escalation policies; revert if worse than control |
| Impact | e.g. CSAT ≥ <target> | PM + CX | In-product survey | Conduct user interviews to pinpoint issue(s). |

## 4. Post-Launch Review

### 15-Day Review

| Question | Data Source | Finding | Action |
|---|---|---|---|
| Did we hit success metrics? | Analytics dashboard | | |
| What unexpected issues emerged? | Support tickets + user feedback | | |
| Are costs tracking to budget? | Billing logs | | |
| User sentiment vs. expectations? | Explicit / implicit user feedbacks | | |
| | | | |

### 30-Day Review

| Question | Data Source | Finding | Action |
|---|---|---|---|
| Business metrics trending positively? | Revenue/efficiency reports | | |
| Any emerging risks? | Risk register review | | |
| | | | |

### 60-Day Review

| Question | Data Source | Finding | Action |
|---|---|---|---|
| ROI vs. business case? | Financial analysis | | |
| Should we scale, iterate, or sunset? | Holistic review | | |
| Lessons learned? | Retro with team | | Document for future projects |
| | | | |
