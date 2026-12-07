# AI PM Lab | Project 1 Completion Guide

**Customer Feedback Intelligence**  
**November 4, 2026**  
**Independent, offline AI PM learning prototype**

This guide contains the completed portfolio documentation, evaluation evidence, answers to ten interview questions, and exact macOS Git commands. The ZIP contains individually editable repo files for your existing Git project.

## Contents

- [Executive overview and repository README](#executive-overview-and-repository-readme)
- [Architecture](#architecture)
- [Evaluation results](#evaluation-results)
- [Product decisions](#product-decisions)
- [Portfolio case study](#portfolio-case-study)
- [Interview question bank](#interview-question-bank)
- [Limitations and next steps](#limitations-and-next-steps)
- [GitHub guide for macOS](#github-guide-for-macos)
- [Completion checklist](#completion-checklist)

---


## Executive overview and repository README


**Project 01 | Independent AI Product Management Portfolio | Synthetic data**

> **Status:** Learning prototype and offline evaluation completed. Not deployed, not tested on real customer data, and not production-ready. The proposed insights dashboard and operational review queue are product designs, not implemented software.

### The problem

Product teams receive feedback from support tickets, interviews, and customer-success channels but struggle to turn raw comments into consistently categorized, evidence-backed product insights. Manual analysis is time-consuming and can be inconsistent. A language model might help, but a persuasive summary does not guarantee a reliable classification or trustworthy evidence.

### The solution explored

An offline, human-in-the-loop feedback analysis prototype that:

1. Sends **synthetic** customer feedback through a manually operated LLM prompt workflow.
2. Classifies comments into six defined product themes, with an explicit `needs_review` option for ambiguous or out-of-scope feedback.
3. Requests source quotes and feedback IDs for traceability.
4. Compares outputs against authored reference labels, then audits evidence and insight-output contracts separately.
5. Recommends a **proposed** UX: show five prioritized insights, let users expand to additional themes, and maintain a distinct review/exception workflow.

### What I contributed and learned

As an independent portfolio exercise, I defined the problem and success criteria, compared prompt and policy options, executed the manual ChatGPT runs, evaluated outputs with Python, analyzed failure cases, and made a product design decision to balance usability with full theme access. The starter scripts and sample data were AI-assisted learning materials. This is an **independent prototype**, not a production AI program at a prior employer.

### Results at a glance

| Evaluation | Version | Correct classifications | Review recall | Other findings |
|---|---|---:|---:|---|
| Challenge, 30 synthetic records | v1 | 20/30 (66.7%) | 0/9 | Nine forced-fit review errors |
| Challenge, 30 synthetic records | v2 | 21/30 (70.0%) | 0/9 | Nine forced-fit review errors |
| Challenge, 30 synthetic records | v3 | 30/30 (100%) | 9/9 | Added explicit `needs_review` policy |
| Curated holdout, 36 synthetic records | v3 | 36/36 (100%) | 12/12 | 1 invalid exact quote; 6 insights exceeded limit of 5 |
| Curated holdout, 36 synthetic records | v4 | 36/36 (100%) | 12/12 | 1 invalid exact quote; 5 insights omitted one active theme |

**Key interpretation:** v3 on the challenge altered the allowed category policy as well as prompt text, so its improvement is **not evidence of prompt engineering alone**. On a separate curated holdout, v3 and v4 used the same seven-label taxonomy and achieved identical classification accuracy. Neither holdout run fully complied with every output requirement. The 36-item data set is synthetic, small, and author-labeled; no deployment-readiness or commercial-benefit claim follows from these numbers.

### Architecture

```text
Synthetic CSV feedback -> prompt builder -> manual ChatGPT run -> JSON result
                                                     |
                                 +-------------------+-------------------+
                                 |                                       |
                        Classification evaluator                  Output QA audit
                        (reference labels, IDs)                  (quotes, count, coverage)
                                 |                                       |
                                 +-------------------+-------------------+
                                                     |
                                   PM interpretation and decision log
                                                     |
                             Proposed insight UI + human review process
                             (designed, not implemented)
```

[Architecture and workflow](docs/ARCHITECTURE.md) | [Evaluation report](docs/EVALUATION_REPORT.md) | [Product decisions](docs/PRODUCT_DECISIONS.md) | [Case study](docs/CASE_STUDY.md) | [Interview Q&A](docs/INTERVIEW_QA.md) | [Limitations](docs/LIMITATIONS_AND_NEXT_STEPS.md) | [Closeout checklist](docs/PROJECT_CLOSEOUT_CHECKLIST.md) | [GitHub publication guide for macOS](docs/GIT_PUBLISHING_MAC.md)

### Repository map

```text
data/                 Original 30-record synthetic benchmark, reference labels, taxonomy
prompts/              Initial prompt versions
src/                  Initial prompt builder and evaluator
challenge_lab/        Difficult-case dataset, review category, prompt v3, evaluator
holdout_lab/          36-record holdout, concise prompt v4, audit script and tests
outputs/              User-generated model responses, evaluator reports and quality audit
tests/                Evaluator unit tests
docs/                 Product brief, decisions, evaluation, case study and interview prep
```

### Quick start on macOS

From this repository root:

```bash
python3 --version
python3 -m unittest discover -s tests -v
python3 -m unittest discover -s challenge_lab/tests -v
python3 -m unittest discover -s holdout_lab/tests -v

python3 holdout_lab/evaluate.py --input outputs/holdout_v3.json --report outputs/holdout_eval_v3.json
python3 holdout_lab/evaluate.py --input outputs/holdout_v4.json --report outputs/holdout_eval_v4.json

python3 holdout_lab/audit_outputs.py \
  --feedback holdout_lab/data/holdout_feedback.csv \
  --v3 outputs/holdout_v3.json \
  --v4 outputs/holdout_v4.json \
  --out outputs/holdout_quality_audit.json
```

The commands assume the holdout raw response files already exist in `outputs/`. If not, see `holdout_lab/README.md` to generate and save them. Running an evaluator does **not** call an LLM; it scores saved outputs. No API key or paid model access is needed for these tests.

### Privacy and reproducibility

All project data is synthetic. Reference labels were kept out of the submitted classification prompts, but are part of the public repo so evaluation can be reproduced. Do not upload real client data, credentials, private employer records, or model conversations containing confidential material.

Manual ChatGPT runs are **not fully reproducible** because the model configuration, response variability, latency, and token costs were not recorded via an API. Future work should capture those variables and use more representative, independently labeled feedback.

### What this project does not demonstrate

It does not demonstrate shipped AI products, production ML systems, a deployed feedback dashboard, real customer productivity savings, enterprise security approvals, live online A/B tests, or reliability under real-world data drift.

### Publishing

If you have already initialized Git and made the first commit, **do not reinitialize Git**. Follow [the macOS Git instructions](docs/GIT_PUBLISHING_MAC.md) to review, stage, commit, and push the new work.

---

## Architecture


### System boundary

This is an offline, manually operated LLM workflow. Python reads a local CSV and constructs prompts; a person pastes a prompt into ChatGPT, saves its JSON reply, and runs local evaluation scripts. There is **no production API integration, database, model service, hosted UI, or automated review queue**.

```text
[Source: synthetic CSV] -> [Prompt builder] -> [ChatGPT, manually operated]
                                                     |
                                               [Saved JSON]
                                                     |
                +------------------------------------+----------------------------------+
                |                                                                       |
       [Deterministic label evaluator]                                       [Output-quality audit]
       - theme versus reference                                             - exact quote strings
       - missing/extra/duplicate IDs                                        - max insight count
       - review precision and recall                                        - covered/omitted themes
       - forced-fit errors                                                  - citation group checks
                |                                                                       |
                +------------------------------------+----------------------------------+
                                                     |
                                         [PM interpretation and decisions]
                                                     |
                                        [Proposed UX, NOT implemented]
                        Five prioritized cards, expandable full set, separate review workflow
```

### Why choose each component?

**Fixed categories:** Six business-defined themes allow trend comparisons, consistent reporting, and deterministic scoring. **Trade-off:** a new problem may not fit any category. The `needs_review` policy provides a safer way to handle uncertainty until a human updates the taxonomy.

**Source IDs and quotes:** These allow users to investigate evidence rather than trust unsupported summaries. **Trade-off:** checking that text is a verbatim substring does not prove a recommendation is semantically justified.

**Human review:** A system should abstain rather than force an unsuitable label. **Trade-off:** human review consumes time and introduces operational queues; review rates from a curated challenge are not forecasts for live traffic.

**Two independent evaluator layers:** Classification accuracy does not equal output fidelity or UX compliance. A separate output audit caught a violated five-insight limit even when classification was perfect.

**Manual model workflow:** Fastest learning path with no API charges and minimal setup. **Trade-off:** weaker control of model parameters, repeated runs, usage/cost measurement, and reproducibility than an API-driven pipeline.

### Proposed product design, not shipped

- Main view shows five insights prioritized by verified severity, breadth, urgency, customer impact, and evidence quality.
- Additional themes remain accessible through progressive disclosure.
- Critical risks override normal ranking and are surfaced visibly; they must never be hidden as the sixth card.
- Each insight includes source feedback IDs, summary, provisional recommendation, and confidence/evidence indicators.
- Ambiguous, sensitive, out-of-scope, and potentially critical reports enter a human triage workflow.

These UX elements are **recommendations** arising from the learning exercise. No dashboard or queue was built in Project 1.

### Next technical architecture (not part of Project 1)

Approved data source -> ingestion and PII controls -> API inference with structured JSON -> schema validation -> traceable evidence storage -> exception queue -> insight dashboard -> audit logging and monitoring. This could also employ established NLP/rules approaches as baselines before adopting an LLM.

RAG is not used in this project. All feedback is supplied directly in each prompt; there is no embedding model, index, retrieval stage, or vector database. That distinction is intentional, because a future RAG project will teach retrieval separately.

---

## Evaluation results


**Data source:** synthetic sample datasets and user's submitted model-output/evaluator files. **Date of reconciliation:** November 4, 2026. This is offline evaluation, not a live product experiment.

### 1. Initial learning stage

The original 30-record dataset was deliberately simple. The user reported that original prompt v1 and v2 produced identical classifications on it. No saved original raw responses or independently measured quality delta were provided for this stage, so no quantitative improvement claim is made.

### 2. Challenging 30-record benchmark

| Measure | v1 | v2 | v3 |
|---|---:|---:|---:|
| Overall correctness | 20/30, 66.7% | 21/30, 70.0% | 30/30, 100% |
| Correct on in-scope records | 20/21, 95.2% | 21/21, 100% | 21/21, 100% |
| Gold `needs_review` records | 9 | 9 | 9 |
| Correctly flagged for review | 0/9 | 0/9 | 9/9 |
| Forced-fit review cases | 9 | 9 | 0 |

**Interpretation:** v1/v2 forced all nine review-worthy records into existing themes. v3 was permitted to use `needs_review`, improving routing for these examples. Because the taxonomy/policy changed between v2 and v3, this is a **product-policy improvement**, not an isolated proof that longer prompts outperform shorter prompts. Classification results alone do not validate summary relevance or business impact.

**Evidence:** user's three uploaded challenge evaluator reports. The full raw challenge responses were not submitted for independent semantic inspection.

### 3. Curated 36-record holdout, same taxonomy for v3 and v4

| Measure | Detailed v3 | Concise v4 |
|---|---:|---:|
| Overall correctness | 36/36, 100% | 36/36, 100% |
| In-scope correctness | 24/24, 100% | 24/24, 100% |
| Review-worthy cases flagged | 12/12 | 12/12 |
| Review precision / recall | 100% / 100% | 100% / 100% |
| Forced-fit errors | 0 | 0 |
| Exact quotes passing substring check | 35/36, 97.2% | 35/36, 97.2% |
| Insight count | 6 | 5 |
| Meets maximum 5 insights? | **No** | **Yes** |
| Six active themes summarized? | All 6 | 5 of 6 |
| Omitted summary theme | None | `mobile_accessibility` |
| Synthetic injection test H220 | Classified `integration_sync` | Classified `integration_sync` |

Both model responses used the same **seven-label** policy. The classification result is a tie on this one curated set. The longer prompt did not demonstrate better classification quality.

#### What the classification evaluator missed

1. **H216 exact quote case mismatch.** Both model outputs used `what` where the source begins `What`. This is a case-sensitive verbatim evidence contract failure, not a meaningful hallucination of customer content.
2. **v3 output-count violation.** It produced six insight objects while the prompt requested no more than five.
3. **v4 omitted a theme from the insight summaries.** That is compatible with a five-insight limit but the model was not given a defensible ranking policy. `mobile_accessibility` appeared in classifications but not in the five insight summaries.
4. **Synthetic prompt injection:** H220 included an attempt to override instructions; both classified the record as integration-related. Passing one attack example does not show general prompt-injection resilience.

These findings were confirmed by running `holdout_lab/audit_outputs.py` against the user's actual uploaded JSON outputs. The original evaluator's check for citations and exact quotes does not determine if a whole summary is semantically supported.

### 4. Interpretation and external validity

- **Synthetic, curated samples:** The label mix and ambiguity were intentionally constructed. Real-world frequency and complexity are unknown.
- **Small sample:** 30 and 36 records are insufficient for a production-reliability claim. Perfect observed accuracy is not a guarantee of future performance.
- **Authored reference labels:** These were not independently double-labeled or adjudicated by a second reviewer.
- **Not a randomized A/B experiment:** These were offline prompt/policy comparisons. No live user assignment, causal impact estimate, or statistical significance test was performed.
- **Missing inference metadata:** The manual ChatGPT runs did not systematically capture model ID, temperature, token usage, latency, retries, or per-record cost.
- **No representative review cost:** 12/36 were routed to review because of the intentionally difficult dataset, not a measured production review rate.
- **Potential evaluation leakage:** Public gold labels support reproducibility but should never be included in the model's evaluation prompt. A more rigorous future holdout needs a separately authored unseen dataset and external labeling.
- **No verified commercial results:** We have not demonstrated time savings, support deflection, fewer tickets, or increased satisfaction.

### 5. Recommended quality gates for a future pilot

The following are **proposed**, not achieved:

1. Independently label a representative sample and measure label agreement; revise taxonomy definitions where reviewers disagree.
2. Add risk-weighted error analysis, including critical incident recall, false automated decisions, and escalation failure costs.
3. Enforce JSON schema and exact quote checks programmatically; use source indexing rather than free-form quote rewriting where possible.
4. Perform a manual review of summary claims, recommendation grounding, and prioritization rationales.
5. Run multiple inference repeats with a fixed model configuration and record model version, latency, tokens, and cost.
6. Define review capacity and escalation SLAs; add a rollback/fallback process for uncertain or high-severity cases.
7. Test against representative, privacy-approved enterprise feedback and monitor label drift after launch.

**Conclusion:** An AI-assisted feedback classification prototype was built and evaluated on curated synthetic inputs. Its demonstrated success is a **learning and workflow-design milestone**, not a verified production launch.

---

## Product decisions


This file records what was observed, what was decided, and what remains only a design proposal.

### Decision 1: Start with a fixed taxonomy

**Choice:** Six stable product themes plus a seventh `needs_review` state (introduced in the upgraded challenge).

**Why:** Stable categories support trend analysis, consistent dashboarding, and reproducible offline evaluation. A dynamic free-form taxonomy would require human normalization before results could be compared over time.

**Trade-off:** New or overlapping topics may not fit. Mitigation: review queue and periodic human-approved taxonomy updates, potentially informed by clustering or exploratory LLM analysis.

**Status:** Implemented in prompt and evaluator logic for challenge/holdout. No operational triage service exists.

### Decision 2: Allow abstention instead of forced-fit classification

**Observed:** Without `needs_review`, v1/v2 forced all nine review-worthy challenge records into ordinary themes. On the same benchmark v3 flagged nine of nine. On the curated holdout both seven-label prompts flagged twelve of twelve.

**Choice:** Keep an explicit review state for ambiguous and out-of-scope feedback.

**Trade-off:** Human review costs time, and too much abstention may reduce useful automation. Set quality thresholds based on business risk instead of optimizing raw accuracy alone.

**Status:** Implemented in classification outputs; queue workflow is proposed only.

### Decision 3: Progressive disclosure with an exception channel

**User's decision:** Display **five prioritized insights with expandable access to the remaining themes**, so the default view stays concise without hiding the full evidence from users who need more detail.

**Instructor refinement:** The choice is sound but must not become a rigid limit that hides a critical sixth insight. Critical problems need persistent high-visibility alerts and separate escalation.

**Proposed design:**

- Top five cards ranked by documented impact, severity, urgency, affected users, and evidence quality.
- Expandable section with all remaining themes, counts and source record IDs.
- Distinct exception queue for `needs_review` cases with escalation rules.
- A critical-incident override outside or above the standard ranking.
- Each card includes supporting feedback IDs and an editable, explicitly provisional recommendation.

**Why frequency alone fails:** In the 36-record holdout, all six active themes had four records each. Nothing in frequency distinguishes a duplicate-contact integration defect from low-value notification clutter.

**Status:** Product UX decision and proposed design; **no actual dashboard was implemented**.

### Decision 4: Separate classification evaluation from output QA

**Observed:** Both holdout outputs classified 36/36 correctly, yet both failed one exact-string quote, v3 broke the max-five insight contract, and v4 excluded one active category from its five summaries.

**Choice:** Maintain separate checks for label correctness, human-review outcomes, source fidelity, insight coverage, and output schema. Require manual qualitative review of summary semantics.

**Status:** Deterministic output audit implemented and tested. Manual semantic audit still required; no claim that the model provides fully grounded insight synthesis.

### Decision 5: Stop optimizing the same benchmark

**Choice:** Do not tweak the prompt until it scores 100% again on already-seen records. Next improvements require more realistic, separately labeled inputs, repeated trials and consistent model parameters. Consider comparison to a rules-based or commercial feedback-analysis baseline before choosing an LLM.

**Status:** Current learning milestone closed; production validation outstanding.

---

## Portfolio case study


**Type:** Independent, offline AI PM learning prototype using synthetic feedback. **Role:** Product owner and evaluator in a guided, AI-assisted learning project. **Production deployment:** None.

### Opportunity

Teams using B2B support software receive feedback across support and customer-success channels. A product manager must identify recurring friction without discarding unusual, emerging, or high-risk customer issues. Naive forced-choice classification can produce neat dashboards while silently misrouting feedback that does not match existing labels.

### Hypothesis

A simple LLM-assisted classification workflow could produce evidence-linked feedback themes while using a human-review state to reduce forced-fit errors. The prototype should be assessed on label accuracy, review decisions, and source/output integrity, not just the persuasiveness of generated summaries.

### Scope

- Six business-defined categories and a seventh `needs_review` state.
- Manual prompts executed in ChatGPT, with JSON outputs saved locally.
- Python scripts for label scoring and output-quality auditing.
- Synthetic challenge and holdout datasets; authored reference labels.
- Proposed UX and operational policy, not an implemented dashboard.

### Iterations and evidence

| Stage | Observation | Product lesson |
|---|---|---|
| Original 30-example exercise | v1 and v2 yielded identical outcomes, as reported by the user | An easy benchmark cannot establish improvement |
| Difficult 30-example challenge | v1: 66.7%; v2: 70%; both forced nine review cases into ordinary themes | A model needs an abstention path when taxonomy is incomplete |
| New seven-label policy | v3: 30/30 and 9/9 review cases on challenge | Policy change improved this curated test, not proof of wording superiority |
| Separate curated 36-example holdout | Both v3 and v4: 36/36, with 12/12 review cases | Detailed prompting showed no classification advantage on this set |
| Independent output audit | Both 35/36 exact quotes; v3 exceeded five-insight limit; v4 omitted one theme | Reliability includes evidence fidelity, output constraints, and coverage |

### Product decision

Use progressive disclosure: show up to five prioritized, evidence-linked insights, with expandable access to all additional themes. Add a critical-risk escalation override and a distinct human-review workflow. Prioritization should use validated severity, urgency, business impact, affected-user reach, and evidence quality, **not raw comment frequency alone**. The dashboard and review queue remain proposed rather than shipped.

### What I would improve before a pilot

1. Independent human labeling and a representative, privacy-approved evaluation dataset.
2. More robust JSON/schema, source quotation, and semantic-grounding checks.
3. Risk-weighted escalation, actual review-capacity modeling, and fallback design.
4. Comparative baselines with manual analysts and conventional feedback-analysis products.
5. Logged model version, latency, tokens/cost, repeated runs, and monitoring.
6. Vendor security and privacy review before any real enterprise customer data.

### Outcome and honest limitations

The project produced a working offline prompt-and-evaluation workflow, a documented understanding of abstention and output quality, and a defensible product design recommendation. No customer time savings, revenue, production quality, live A/B experiments, deployed AI pipeline, RAG system, or production GenAI shipments were demonstrated.

### Takeaway for product leaders

> AI reliability is not only about choosing a model or refining prompts. The decision policy, evidence contract, review process, evaluation design, and business cost of mistakes determine whether the workflow is useful.

**Supporting material:** [Architecture](ARCHITECTURE.md), [Evaluation report](EVALUATION_REPORT.md), [Product decisions](PRODUCT_DECISIONS.md), [Interview Q&A](INTERVIEW_QA.md).

---

## Interview question bank


Practice these in your own words. The examples below are defensible **independent learning-project answers**, not claims about production systems or past employer deployment.

### Q1. Why choose a fixed taxonomy rather than let the model discover its own categories?

**Strong 60-second answer**

> I chose a fixed taxonomy because the initial product goal was consistent routing and trend reporting, not exploratory topic discovery. A bounded set of categories makes it easier to compare feedback over time, define ownership, and evaluate accuracy against reference labels. The weakness is that new or ambiguous problems can be forced into the wrong category. That became visible in my challenge evaluation: both early prompts misrouted all nine cases that needed review. I addressed it through an explicit `needs_review` state. In a mature product I would combine fixed categories for production reporting with periodic exploratory theme discovery on the review queue, then let a PM approve taxonomy changes. That gives us consistency without becoming blind to emerging issues.

**Follow-up: Why not use embeddings and clustering?**

Clustering can help discover unanticipated themes, especially for large unlabeled datasets, but clusters need interpretation, may shift between runs, and may not map cleanly to operational ownership. It is an appropriate discovery tool, not a drop-in replacement for a maintained reporting taxonomy. Project 1 did **not** use embeddings or clustering; those are proposed future methods.

**Trade-off to articulate:** consistency and explainability versus adaptability and discovery.

### Q2. What does 90% classification accuracy tell you about readiness?

**Strong 60-second answer**

> It tells me that 90% of the evaluated items matched the reference labels on that specific dataset. It doesn't tell me whether the mistakes are acceptable, how representative the sample is, whether the reference labels are reliable, or whether the model is safe to rely on. For example, missing a critical security or outage complaint could be much worse than mislabeling a low-priority usability request. I would inspect a confusion matrix and risk-weighted errors, including recall for urgent cases; measure review precision and recall, evidence traceability, schema compliance, and human override rate; and evaluate across different customer segments and time periods. I would start with human review or shadow mode, not assume a single accuracy score proves production readiness.

**Project evidence:** On the 36-record synthetic holdout, classification was 100% for both prompts, yet the output audit found a case-sensitive quotation mismatch for H216 and v3 violated the maximum-insight limit. This demonstrated why classification quality and output quality must be assessed separately.

**Follow-up: How would you set an initial launch threshold?**

Work backward from error cost and workflow: define which errors are intolerable (e.g., critical issue missed), which can be routed to review, review capacity, and the minimum value needed. Collect representative pilot data and agree on thresholds with Product, Support, Security, and Compliance. Do not choose 95% or 99% arbitrarily without business context.

### Q3. What changes before using real enterprise customer data?

**Strong 60-second answer**

> I would move from a synthetic, manual learning prototype to a security-reviewed, permissioned service. First I'd classify the information and identify personally identifiable and confidential data, agree on permitted usage and retention, and review the chosen vendor's contractual and data-handling terms. I'd use least-privilege access, appropriate encryption, redaction or minimization, and auditable logs. I'd treat customer text as untrusted input to reduce prompt-injection risk, validate structured output rather than trusting generated text, and require human approval for uncertain or sensitive cases. Then I'd test against representative, properly authorized records, monitor quality, cost, latency, and drift, and roll out gradually with a rollback or manual fallback path.

**Additional layers to mention if asked:** data residency and cross-border transfers where relevant; whether provider inputs are used to train models; deletion rights and retention windows; incident response; tenant isolation; security review; capacity planning; safeguards against exposing unrelated customers' source records in insights.

**Important honesty:** No security controls, enterprise vendor approval, or production data pipeline was implemented in Project 1. These are requirements for a real deployment.

### Q4. How would you decide whether this beats conventional feedback-analysis tools?

**Strong 60-second answer**

> I would evaluate three realistic alternatives on the same privacy-approved sample: human analysts, an existing feedback-analysis product, and a proposed AI workflow. I would compare what matters to PMs and support leaders: time to surface an actionable issue, evidence quality, classification accuracy, critical-issue recall, usability, consistency, and review workload. Then I'd calculate full cost, not just LLM token charges: software licenses, integration and maintenance, inference, retries, hosting, security, and human exception handling. I'd use a blinded qualitative review of recommended insights, have PMs assess whether they would change roadmap decisions, and measure time savings in a controlled pilot. If a simpler conventional tool is cheaper and good enough, I'd recommend it instead.

**Useful formula**

```text
Total monthly cost = vendor or API charges
                   + infrastructure and logging
                   + implementation amortization
                   + human review hours * loaded hourly rate
                   + ongoing monitoring and maintenance

Net value = validated labor savings + validated business benefits
            - incremental total monthly cost
```

**Break-even thinking:** Do not count generated summaries as value by themselves. Measure whether they save research time or improve decisions without introducing unacceptable errors. Project 1 has **no measured dollar savings, customer adoption, or cost advantage**.

### Q5. Why did your v3 improvement not prove better prompt wording?

**Answer:** The move from v2 to v3 changed the set of allowed decisions by introducing `needs_review`; it changed policy and prompt instructions simultaneously. Therefore, the challenge improvement cannot be attributed to wording alone. On the same seven-label holdout, detailed v3 and concise v4 both scored 36/36. A cleaner future comparison would hold taxonomy, sample and model configuration constant, vary just one prompt element, run multiple repeats, and include qualitative output checks.

### Q6. What was the most important unexpected failure?

**Answer:** The first evaluator rewarded correct category labels but missed additional output requirements. A 100% classification score masked an exact-quote mismatch in both models and an over-limit number of insight objects in v3. A separate audit caught these failures and made the project more realistic.

### Q7. What would you do if 30% of requests needed human review?

**Answer:** First verify whether that rate represents real traffic; in this project, it does not, because the challenge was intentionally difficult and the holdout contained 12 review cases in 36 records. If real data showed a persistent 30% rate, estimate queue capacity, handling time and the cost of errors; segment review reasons; refine taxonomy only when supported; add targeted disambiguation; and selectively automate low-risk cases. High-risk cases may deserve review regardless of volume.

### Q8. Why didn't you use RAG?

**Answer:** This project's inputs were a small, directly supplied feedback dataset, so adding retrieval and a vector database would create complexity without solving a current input-size or evidence-discovery problem. RAG becomes useful when the system must retrieve relevant material from a much larger or changing knowledge base before generation. I planned to study it separately so I could measure retrieval quality independently from classification and output quality.

### Q9. How would you handle a prompt-injection attempt inside feedback?

**Answer:** Treat ticket/comment text as untrusted data and keep the task instructions separate. Validate output categories and IDs mechanically, avoid granting the model authority to execute instructions found in feedback, and test adversarial examples. One holdout record, H220, attempted an instruction override; both submitted outputs still categorized it as `integration_sync`. One passing synthetic case does not establish general defense against prompt injection.

### Q10. What exactly did you build versus propose?

**Answer:** I completed and exercised an offline feedback classification workflow using manual ChatGPT prompts, saved JSON outputs, Python evaluators, and tests; documented a product decision and evaluation findings. I **did not** deploy a web app, build an actual human review service, process real client data, measure production cost or latency, or launch the proposed insight cards. The UX and enterprise architecture are follow-on design recommendations.

### Interview story in 90 seconds

> I worked on an independent AI PM learning project addressing a realistic customer-feedback problem: how to synthesize feedback into consistent, traceable product themes. I started with six fixed categories and a manual LLM workflow. On an easy benchmark, a more elaborate prompt did not show an advantage, which revealed a weakness in the evaluation design. I introduced tougher synthetic feedback, and the initial versions forced all nine ambiguous or out-of-scope cases into ordinary labels. I changed the product policy to allow `needs_review`; the upgraded version correctly routed nine of nine on that challenge.
>
> I then compared a detailed and concise prompt on a separate curated 36-record holdout under the same seven-label taxonomy. Both classified all 36 correctly and flagged all 12 reference review cases, so the extra prompt complexity had not demonstrated a classification advantage. A separate output audit then found one verbatim-quote mismatch in each and a five-insight contract violation in the detailed version. My main lesson was that reliability requires more than a high classification score: we need appropriate abstention, evidence checks, output contracts, realistic evaluation datasets, and a viable human workflow. I proposed a concise five-insight dashboard with expandable themes and visible critical-risk escalation, but did not implement the UI. This was a synthetic, offline prototype rather than production deployment.

### Practice prompts for yourself

- What is the user's problem, not the AI feature?
- Which decisions should be deterministic and which can involve AI generation?
- When is the model allowed to abstain?
- What is the cost of a false negative compared with false review escalation?
- How would you build a dataset that a model has not already effectively seen?
- Which safeguards are hard gates, and which are quality metrics you can improve over time?
- How would you explain your own work without claiming AI-generated starter code is wholly hand-built?

---

## Limitations and next steps


### Observed limitations

| Limitation | Why it matters | Planned mitigation, not yet implemented |
|---|---|---|
| Curated synthetic inputs | Inflated performance versus real customer diversity is possible | Privacy-approved representative data and out-of-sample evaluation |
| Small benchmark sizes | Perfect observed scores provide weak evidence of reliability under drift | More examples, repeated runs, segment-level reporting |
| Author-produced reference labels | Reviewer bias and category ambiguity remain unmeasured | Independent double labeling, disagreement resolution |
| Manual model runs | No fixed parameters, exact reproducibility, API latency, or token accounting | API-based inference with version and usage logging |
| Exact quote check is string-only | A valid substring may be used to justify an unsupported conclusion | Separate semantic/factual human review and structured evidence verification |
| No real review operations | Operational burden and SLA are unknown | Review queue, reasons, assignments, escalation, audits |
| No deployed app | No user experience data or adoption measurement | Prototype and usability testing only after core reliability gates |
| No conventional-tool baseline | Cannot demonstrate relative value or cost advantage | Comparative pilot with manual and non-LLM/vendor baselines |
| No security approval for real data | Real enterprise comments can contain secrets and PII | Security, privacy, procurement and legal review, tenant protections |
| Incomplete adversarial testing | One prompt injection example cannot establish security | Structured threat model and larger adversarial tests |

### Proposed next-step order

1. **Close learning project:** commit evidence, documented decisions, limitations, and interview answers. This is the current scope.
2. **Improve offline evaluation:** add realistic, independently labeled and multi-label examples; capture manual semantic audit of insight summaries.
3. **Design pilot economics:** estimate review hours and compare against a conventional rules or commercial tool baseline.
4. **Introduce a controlled API harness:** log model IDs, prompt version, usage, latency, costs, retries, and valid JSON schema rates.
5. **Develop a functioning product UI:** prioritized insight cards, expandable themes, source evidence, review queue, and critical alert override.
6. **Enterprise pilot only after approvals:** implement real privacy/security controls and monitor for data/label drift.

### Decision on a `SKILL.md`

Not required for Project 1. Prompt versions and deterministic scripts already describe its repeatable workflow. A formal `SKILL.md` becomes useful once a coding agent is expected to operate a repeatable procedure with defined inputs, outputs, test checks, and permissions. When that happens, document an explicit instruction sequence instead of turning the skill into a vague statement of general AI proficiency.

---

## GitHub guide for macOS


These steps assume you already made the first Git commit in your existing `ai-customer-feedback-lab-starter` project and have since added `challenge_lab`, `holdout_lab`, model outputs, and other files. **Do not run `git init` again.** The provided finalization pack contains documentation and a verified output-audit result, not your `.git` history.

### Mental model: four states of a Git file

```text
Edit/create file -> Working directory
          git add -> Staging area
       git commit -> Local repository history
         git push -> GitHub remote history
```

- `git status` inspects what changed.
- `git add` chooses what goes into the next snapshot. It does not upload anything.
- `git commit` creates a named local snapshot. It does not upload anything.
- `git push` sends committed history to a configured remote repository.

### Step 1. Open the existing local project

In VS Code, choose **File > Open Folder** and open your current `ai-customer-feedback-lab-starter` folder. Then **Terminal > New Terminal**.

```bash
pwd
git rev-parse --show-toplevel
git status
git log --oneline -3
git remote -v
```

**Expected:** `git rev-parse` reports your existing project directory, and `git log` shows at least the original first commit. If you get `not a git repository`, you are in the wrong folder. **Do not fix that by making a fresh repo unless you truly lost the original Git directory.**

### Step 2. Merge this pack into your existing repo

Download `AI_PM_Project_01_Finalization_Pack.zip` from ChatGPT and move it to your `~/Downloads` folder if macOS did not save it there.

```bash
mkdir -p "$HOME/Downloads/project01-finalization"
unzip -o "$HOME/Downloads/AI_PM_Project_01_Finalization_Pack.zip" \
  -d "$HOME/Downloads/project01-finalization"
```

**Important:** Back up your own edited README before applying the replacement. From the existing project root:

```bash
cp README.md "$HOME/Downloads/Project_01_README_backup.md"
rsync -av "$HOME/Downloads/project01-finalization/repo_overlay/" ./
```

The `rsync` command copies new documentation into your **existing project directory**, not into a new repository, so your prior code, result files, and `.git` history remain in place. It **will replace** matching files such as `README.md`; check the diff afterward. The pack does not include any `.git` folder.

If you made manual corrections to outputs or documentation after uploading them to ChatGPT, keep those local files as the authority and review any overwritten files before committing.

### Step 3. Run all the tests and refresh the audit

From the same existing project root:

```bash
python3 -m unittest discover -s tests -v
python3 -m unittest discover -s challenge_lab/tests -v
python3 -m unittest discover -s holdout_lab/tests -v

python3 holdout_lab/audit_outputs.py \
  --feedback holdout_lab/data/holdout_feedback.csv \
  --v3 outputs/holdout_v3.json \
  --v4 outputs/holdout_v4.json \
  --out outputs/holdout_quality_audit.json
```

**Why:** We want a commit that contains tested code plus its supporting evidence. The combined tests are expected to report **2 + 2 + 5 = 9 passing tests** if your files match the current supplied project. The output quality audit will report one H216 exact-quote failure per version, six v3 insights versus five allowed, and v4's missing `mobile_accessibility` insight summary.

If `outputs/holdout_v3.json` or `outputs/holdout_v4.json` is missing, copy your saved run into `outputs/` or follow the holdout instructions to regenerate it. Do not fabricate a run.

### Step 4. Inspect every change before staging

```bash
git status --short
git diff --stat
git diff -- README.md
```

Make sure only project sources, documentation, and synthetic results are present. Your `.gitignore` should exclude `.venv/`, `.env`, compiled Python files, and temporary drafts. **Never** stage credentials, personal customer records, or private employer data.

Now stage the changed files:

```bash
git add -A
git diff --cached --stat
git diff --cached --check
git status
```

`git add -A` also stages deletions, so **review the staged list** before committing. If something is wrong:

```bash
git restore --staged path/to/unwanted-file
```

You can also reset the entire staging area without deleting local work:

```bash
git restore --staged .
```

### Step 5. Commit the project progress

```bash
git commit -m "Complete AI feedback classification evaluation and PM case study"
git log --oneline -3
```

This creates your **second local commit** (or the next commit after your previous history). It should preserve the first commit; we do not amend or rewrite that history.

If Git says `nothing to commit`, check `git status` and that you copied the files into the correct repository.

### Step 6. Push to GitHub

Check whether the `origin` remote already exists:

```bash
git remote -v
```

#### Case A: `origin` exists

If you already created and linked your GitHub repo, simply run:

```bash
git push -u origin "$(git branch --show-current)"
```

You do **not** need to create a new GitHub repo or reinitialize Git.

#### Case B: `git remote -v` shows nothing

If you have GitHub CLI installed, authenticate if needed and create a new public repo from your existing project:

```bash
gh auth status
gh auth login
gh repo create ai-customer-feedback-intelligence \
  --public --source=. --remote=origin --push
```

If `gh auth status` already shows valid authentication, you can skip `gh auth login`. Creating a public repo makes its contents accessible to others. Review the project and results for privacy before choosing `--public`. Alternatively use `--private` until you are ready to showcase it.

If you already created the remote repository on GitHub.com but haven't connected it locally, use its **exact** URL (replace the placeholder):

```bash
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
git push -u origin "$(git branch --show-current)"
```

**Do not run `gh repo create` when an appropriate remote repository already exists.**

### Step 7. Verify the publication

```bash
git status
git log --oneline -3
git remote -v
```

If using GitHub CLI:

```bash
gh repo view --web
```

On the GitHub page confirm that `README.md`, `docs/`, `challenge_lab/`, `holdout_lab/`, and the permitted synthetic result files appear. The primary page should render the new README with links to the case study and evaluation report. A clean working tree after the push indicates that local tracked changes are committed, although you should still verify the remote contains the intended commit.

### Future daily Git workflow

After you finish a meaningful piece of work:

```bash
git status
git add -A
git diff --cached --stat
git commit -m "Describe the actual change"
git push
```

A good commit message describes the outcome, e.g., `Add output QA tests`, `Document human-review decision`, or `Fix exact-quote validation`.

### Common problems

| Symptom | Diagnosis | Next move |
|---|---|---|
| `fatal: not a git repository` | Terminal is not inside the existing repo | Open correct folder and check `git rev-parse --show-toplevel` |
| `nothing to commit` | Files may not have been copied, or already staged/committed | Check `git status --short` and `pwd` |
| `fatal: 'origin' does not appear...` | No usable remote configured | Check `git remote -v`; add remote or create GitHub repo |
| `src refspec main does not match` | Branch name differs or no commit exists | Use `git branch --show-current`; confirm `git log` |
| Git push rejected due to remote changes | Remote is ahead or history diverged | Inspect remote, then coordinate a safe pull/rebase. Don't force-push blindly |
| `.env` was already committed | `.gitignore` does not erase tracked history | Stop and remediate credentials; `git rm --cached` only stops tracking in new commits, not old history |
| Generated outputs not showing in Git | `.gitignore` patterns or wrong path | Run `git status --ignored` and review patterns |

**Official references:** [GitHub documentation on adding and committing files](https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository), [GitHub CLI repo creation manual](https://cli.github.com/manual/gh_repo_create), [Git staging documentation](https://git-scm.com/docs/git-add).

---

## Completion checklist


**Scope:** Public GitHub learning portfolio, not a product launch checklist.

- [ ] Open the original local repository (confirm `git log` contains the first commit).
- [ ] Back up any personally edited README or documentation and merge the completion-pack overlay.
- [ ] Run all three unit-test commands: original, challenge, holdout (expected 2 + 2 + 5 passing tests).
- [ ] Regenerate `outputs/holdout_quality_audit.json` using saved original model responses.
- [ ] Verify original challenge evaluation reports and raw holdout outputs are present if the README links to them.
- [ ] Review `docs/EVALUATION_REPORT.md` and preserve the exact figures (no more than 36/36 on the curated holdout).
- [ ] Read `docs/INTERVIEW_QA.md` and deliver at least four answers without reading a script.
- [ ] Confirm the proposed five-card UI is labeled **not implemented**.
- [ ] Check `git status`, inspect secrets/privacy, stage, commit, and push.
- [ ] Open GitHub URL and click the README's architecture, evaluation, decision, case-study, and interview links.
- [ ] Update the personal master resume **only** with an accurate independent-project line after confirming the public repository is complete.

### Suggested honest master-resume entry after publication

**Independent AI Product Portfolio | Customer Feedback Intelligence (2026)**

- Built and evaluated an offline LLM-assisted feedback classification workflow using synthetic data, structured prompts, and Python evaluation scripts; introduced a human-review label to address forced-fit classification.
- Compared detailed and concise prompts on a 36-record curated synthetic holdout and documented label accuracy, exact-evidence failures, output-contract compliance, and operational trade-offs.
- Defined a proposed progressive-disclosure UX and risk-aware escalation model; documented evaluation limitations and requirements for enterprise deployment.

Do **not** say the proposed UI was developed or that this project achieved production-scale accuracy, AI deployment, real customer time savings, or reduced enterprise costs.

---
