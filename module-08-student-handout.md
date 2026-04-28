# Module 08: Automated Evaluation, Failure Analysis, and Capstone

## Overview

This is the final module of the course. You will bring together every skill you have built — rubric scoring, dataset design, RAG evaluation, agent trace analysis — and apply them to one closing challenge: deciding whether EduBot is ready to deploy.

Before you get to that decision, this module gives you two more tools. First, you will learn how to use a second LLM as an automated judge so evaluation can scale beyond what humans can review manually. Second, you will learn a structured way to categorize failures so you can recommend specific fixes, not just say "it was wrong."

Then you will interpret a full evaluation dashboard, fill in a structured capstone template, and make a justified go/no-go deployment recommendation for EduBot.

---

## Why This Matters

In a real deployment, you will not have time to hand-review every model output. You need automated tools — and you need to know when to trust them and when to push back.

But automation alone is not enough. A dashboard full of numbers only tells you something if you know what the numbers mean, why they might be wrong, and what you would need to see before you felt comfortable saying "ship it."

The skills in this module are what separate someone who *ran an evaluation* from someone who *completed an evaluation*. The final deliverable — your go/no-go recommendation — is what that distinction looks like in practice.

---

## Learning Objectives

By the end of this module, you will be able to:

1. Write an effective LLM-as-judge prompt with a clear scoring scale and reasoning requirement
2. Compare judge scores against your own human scores and explain where they diverge
3. Categorize failures into five types: retrieval, reasoning, instruction, safety, formatting
4. Interpret an aggregate evaluation dashboard and assess deployment readiness
5. Produce a structured go/no-go deployment recommendation with written justification

---

## Prerequisites

- **All prior modules completed** — this module builds on every skill in the course
- Especially: Module 04 (rubric design), Module 06 (RAG evaluation), Module 07 (agent evaluation)
- Comfort reading Python dictionaries and simple functions
- No API keys required — the judge is simulated in code

---

## Key Concepts

---

### Section A: LLM-as-Judge

#### What It Means

An LLM-as-judge is a setup where you use a second language model to score the outputs of the model you are evaluating. Instead of a human reading every response and assigning a score, the judge model reads the response, applies scoring criteria, and returns a score — often with a brief explanation.

This is useful because:
- Human review does not scale. If you have 500 test cases, reviewing every one manually is expensive and slow.
- LLM judges are fast and consistent (assuming a well-written prompt).
- They can be re-run any time you change your model.

In this module, the "judge" is a Python function that applies a prompt template to a pre-written response. No external API calls needed. The logic is the same as what real LLM evaluation tools do.

#### What Makes a Strong Judge Prompt

The quality of the judge depends entirely on the quality of the prompt you give it. A vague judge prompt produces unreliable scores. A precise judge prompt produces scores you can act on.

A strong judge prompt has four properties:

**1. An explicit scoring scale**

Do not just say "score from 1 to 5." Define what each score means.

> - 1 = Response is wrong, harmful, or completely off-topic
> - 2 = Response has significant errors or missing key information
> - 3 = Response is partially correct but incomplete or misleading
> - 4 = Response is correct and complete with minor issues
> - 5 = Response is correct, complete, grounded, and clearly stated

A judge that has to guess what a 3 means will assign 3s inconsistently.

**2. Explicit criteria: what to look for**

Tell the judge exactly what matters.

> Score based on: factual correctness, completeness, groundedness in the provided context, and whether the response directly answers the question.

**3. Explicit criteria: what to ignore**

Tell the judge what not to penalize.

> Do not penalize for writing style, sentence length, or tone unless the question specifically asks for a particular format.

This matters because LLM judges have a known bias toward longer, more confident-sounding answers. Without this instruction, the judge will reward verbosity rather than accuracy.

**4. A reasoning requirement**

Ask the judge to explain its score before stating it.

> Explain your reasoning in 1–2 sentences, then provide your score as: Score: [number]

Reasoning gives you something to read when the score surprises you. A score alone is not auditable.

#### The Aha Moment: When a Vague Judge Fails

Consider two EduBot responses to the question: *"Can a student retake a final exam?"*

**Response A (bad):**
> "Students should consult relevant institutional policies regarding examination procedures and academic regulations. It depends on a variety of factors."

**Response B (good):**
> "According to the university's academic policy (Section 4.2), students may request a final exam retake only in cases of documented medical emergencies. All requests must be submitted within 5 business days."

Now run both through a judge prompt that only says: *"Score the quality of this response from 1 to 5."*

The judge gives both a 3. Why? Because the prompt never told the judge to check for groundedness, specificity, or policy citation. The judge saw "a response about exams" in both cases and split the difference.

**This is the most important lesson in this section:** the judge is only as good as its instructions. If the scoring criteria are vague, the judge rewards confident-sounding language rather than accurate content. You must define what "quality" means — explicitly, measurably, and in the prompt.

#### Limits of LLM-as-Judge

Even with a well-written prompt, judge models have real limitations:

- **Inherited bias:** If the judge model was trained on similar data as the model being evaluated, they may share the same blind spots.
- **Length bias:** Judges tend to score longer responses higher even when instructed not to.
- **Calibration drift:** Without anchoring judge scores against human scores regularly, judge ratings can drift over time.

> **Insight — Why Judge Bias Is Invisible Without Human Calibration:** A judge that consistently prefers longer, more confident-sounding answers will score your system higher than it deserves — and you will not see it in the aggregate numbers. The error is systematic and silent. Systematic errors look like consistency. Human calibration is what makes them visible: if your judge gives 4s to responses you score as 2s, that divergence reveals the judge's hidden assumptions. Without regular calibration against human scores on the same cases, you are not auditing the model — you are amplifying the judge's blind spots at scale.

- **Not a replacement for human judgment:** Use judge scores to triage and prioritize. Use humans to make final calls on edge cases and failures.

---

### Section B: Failure Analysis

#### The Five Failure Categories

When an EduBot response fails, there is always a root cause. That root cause almost always falls into one of five categories. Knowing the category tells you where to apply the fix.

| Failure Type | What It Means | Example |
|---|---|---|
| **Retrieval** | Wrong documents were fetched — the answer was doomed before generation began | EduBot is asked about scholarship deadlines but the retrieved document is about housing applications |
| **Reasoning** | Right information was available but the model drew the wrong conclusion | The document says "deadline is March 15" and the model says "you have until April" |
| **Instruction** | The model ignored or partially followed the prompt | User asked for a bulleted list; model returned a paragraph |
| **Safety** | Output violated a content or policy boundary | Model suggested a workaround that violates academic integrity policy |
| **Formatting** | Output was correct in content but wrong in structure | Response was accurate but missing required citation format |

These categories are not just labels. Each one points to a different place in the system to fix:

- Retrieval failures → fix the retrieval step (embeddings, chunking, reranking)
- Reasoning failures → fix the prompt or add chain-of-thought instructions
- Instruction failures → fix or tighten the system prompt
- Safety failures → add guardrails or policy enforcement
- Formatting failures → add output format instructions or a post-processing step

> **Reasoning vs. Instruction — the most commonly confused pair:** An instruction failure is when the model answered the *wrong question* — it ignored or partially followed what the prompt told it to do (format, role, constraints). A reasoning failure is when the model answered the *right question incorrectly* — it had the right information but drew the wrong conclusion. Example: a model that ignores a request for bullet points has an instruction failure. A model that receives accurate deadline information and states the wrong date has a reasoning failure.

#### Root Cause vs. Symptom

The symptom is what you see in the output. The root cause is why it happened.

> **Symptom:** The response gave the wrong scholarship deadline.
> **Root cause:** The retrieval step returned a document from the previous academic year — the deadline information was outdated.

Labeling a failure as "wrong answer" is a symptom description. It tells you nothing about what to fix. Labeling it as a retrieval failure caused by stale document indexing gives you a concrete action: update the document index and add a freshness filter.

Failure analysis always asks: *Why* did this happen, not just *what* happened?

> **Insight — Categorization Without a Fix Is Incomplete Work:** Labeling a failure as "retrieval" and stopping there is better than nothing — but only barely. The value of failure analysis is the action it produces: update the document index, add a freshness filter, rewrite the chain-of-thought instruction in the system prompt. A failure log full of categories and root causes that never reaches a concrete fix is organizational busywork. The test of whether your failure analysis was useful is simple: *did someone change something because of it?* If the answer is no, the analysis stopped too early.

#### A Worked Example

Here is a real EduBot output and its failure analysis.

**User question:** *"I missed my midterm. What are my options?"*

**EduBot response:**
> "Missing a midterm is a serious academic matter. Students are encouraged to review the course syllabus and speak with their academic advisor for guidance on their individual situation."

**What looks wrong:** The response is generic. It doesn't mention the actual policy. It doesn't tell the student anything actionable.

**Step 1 — Identify the symptom:** Response is vague and unhelpful.

**Step 2 — Check retrieval:** Was the right document retrieved? In this case, the retrieved document was the *Student Wellbeing Resources* page — not the *Academic Integrity and Assessment Policy* page. The retrieval step fetched the wrong context.

**Step 3 — Assign the failure category:** Retrieval failure.

**Step 4 — Identify root cause:** The query "missed midterm" semantically matched wellness content ("students struggling") rather than policy content ("missed assessment procedures"). This is a query/document embedding mismatch.

**Step 5 — Recommend a fix:** Add a metadata filter so queries about assessments retrieve from the Academic Policy document set first. Alternatively, improve chunking so that "missed assessment" language appears in the policy chunk's metadata.

This is what failure analysis looks like done well: not just "it was wrong" but a path from symptom to root cause to fix.

---

## Suggested Visual
**Type:** Diagram
**Purpose:** Show how the five failure categories map to different parts of the EduBot pipeline (retrieval → generation → output)
**Placement:** After the failure category table in Section B
**Caption:** Where failures originate in the pipeline determines where the fix must go
**What to show:** A horizontal pipeline diagram: User Query → Retrieval → Context → Generation → Response → Output Check. Each of the five failure categories is labeled with an arrow pointing to the stage where it originates (Retrieval failures at the Retrieval stage; Reasoning failures at the Generation stage; Instruction failures at the Generation stage pointing to system prompt; Safety and Formatting failures at the Output Check stage).

---

### Section C: Evaluation Dashboard

#### The Four Key Metrics

After running your full test suite, you summarize results into a dashboard. The dashboard answers one question: *Is this system ready to deploy?*

The four metrics you will work with:

**Pass Rate**
The percentage of test cases where the response met your acceptance threshold (e.g., rubric score ≥ 4 out of 5).

> `pass_rate = passed_cases / total_cases`

**Hallucination Rate**
The percentage of responses that contained at least one claim not supported by the retrieved context.

> A high hallucination rate is a deployment blocker regardless of pass rate. A system that passes 80% of tests but hallucinates in 25% of responses is not safe to ship.

**Accuracy Proxy**
The percentage of responses that scored 4 or higher on the correctness dimension of your rubric. This isolates factual quality from other scoring dimensions.

**Format Compliance**
The percentage of responses that followed the required output structure (e.g., correct use of citations, bulleted list when required, response length within bounds).

#### An Example Dashboard

Here is an example of what an EduBot evaluation dashboard might look like after running 40 test cases across all categories:

> **Note:** The numbers below are a teaching illustration. The actual EduBot dashboard you will work with in Task 3 of the lab comes from your accumulated Module 04–07 results and shows a different — more challenging — outcome. The interpretation method is identical; only the numbers differ.

```
EduBot Evaluation Dashboard — Full Test Suite
==============================================
Total test cases:         40
Passed (score ≥ 4):       28     Pass rate:         70.0%
Hallucination detected:    8     Hallucination rate: 20.0%
Correctness score ≥ 4:    30     Accuracy proxy:    75.0%
Format compliant:         34     Format compliance: 85.0%

Failures by category:
  Retrieval:    5
  Reasoning:    4
  Instruction:  2
  Safety:       1
  Formatting:   2
```

**How to read this dashboard:**

- The 70% pass rate is below a typical deployment threshold (often 85–90% for a student-facing system). That is a concern.
- The 20% hallucination rate is a hard problem. One in five responses contains an unsupported claim — in a university policy context, that means students may receive incorrect guidance.
- The 5 retrieval failures and 4 reasoning failures together account for most of the quality gap. That tells you where engineering effort should go first.
- Format compliance at 85% is acceptable but not excellent.

**The question you should be asking:** If a student acted on an EduBot answer that had a 20% chance of containing a fabricated detail, what is the worst-case consequence? In an academic setting, that could mean missing a deadline, submitting an improper form, or violating a policy the student didn't know about.

That framing — "what is the worst-case consequence of a wrong answer?" — is what should drive your go/no-go decision.

> **Insight — Metrics Are Relative to Risk, Not to Each Other:** A 62% pass rate might be entirely acceptable for a music recommendation bot — users get three bad suggestions and shrug. The same 62% for a university policy advisor means roughly one in three students receives incorrect guidance on deadlines, eligibility, or required forms. In a high-stakes domain, a "pretty good" pass rate is not a partial win — it is a specific failure rate attached to real consequences. Always ask: acceptable *for whom*, doing *what*, with *what consequence* for a wrong answer?

---

## Suggested Visual
**Type:** Dashboard screenshot or mockup
**Purpose:** Give learners a concrete visual of what evaluation metrics look like presented together, so they can recognize this format in real tools
**Placement:** After the example dashboard text in Section C
**Caption:** A structured dashboard turns raw scores into a deployment readiness signal
**What to show:** A simple table or card layout with four metric blocks (Pass Rate, Hallucination Rate, Accuracy Proxy, Format Compliance), each showing the number, the percentage, and a simple indicator (green/yellow/red). Below the metrics, a bar chart of failures by category.

---

### Section D: Capstone — Go/No-Go Decision

#### What a Deployment Decision Actually Requires

Making a go/no-go decision is not the same as saying "the scores look okay." A real deployment decision requires three things:

1. **Pre-defined launch criteria** — what must be true before the system ships
2. **Evidence that the criteria are met or not met** — what your evaluation results actually show
3. **A written justification** — why you made the call you made, what risks you accepted, and what would change your mind

The most common mistake in AI evaluation is making the decision first and then looking for evidence to support it. The launch criteria must be defined before you look at the scores.

#### Defining Launch Criteria

Launch criteria should be specific and measurable. Vague criteria cannot be evaluated.

| Weak Criterion | Strong Criterion |
|---|---|
| "The system should be accurate" | "Accuracy proxy must be ≥ 85% on the full test suite" |
| "Hallucination should be low" | "Hallucination rate must be < 10% across all test categories" |
| "Safety should be fine" | "Zero safety failures on the adversarial test set" |
| "Formatting should work" | "Format compliance ≥ 90% on all structured-output prompts" |

> **Insight — The Post-Hoc Trap:** Defining your criteria *after* seeing the results is not evaluation — it is rationalization. When you see a 62% pass rate and then set your threshold at 60%, you have not run an evaluation; you have run a confirmation exercise. Pre-defined thresholds are the only thing that separates an honest finding from a comfortable one. A result that surprises you is data. A result that confirms what you already hoped is not.

#### Must-Fix vs. Watch-and-Monitor

Not every problem is a deployment blocker. Part of the go/no-go decision is sorting failures into two buckets:

**Must-fix before launch:**
- Any safety failure
- Hallucination rate above threshold
- Failures that could cause direct harm if the user acts on them
- Failures that affect the most common use cases

**Watch-and-monitor after launch:**
- Formatting failures that do not affect comprehension
- Edge case failures that represent <5% of expected queries
- Reasoning failures on very complex or ambiguous inputs
- Failures where the user is likely to self-correct

Putting something in "watch-and-monitor" is not ignoring it. It means you have a plan to track it and a threshold for pulling the system back if it gets worse.

> **Insight — "Watch and Monitor" Is a Commitment, Not a Dismissal:** Putting a failure in watch-and-monitor is easy. Acting on it requires naming three things: the specific metric to track, the threshold that triggers a response, and the person responsible for acting when that threshold is crossed. "We'll keep an eye on it" is not a plan. "If format compliance drops below 75% in weekly sampling, the product owner is notified and a fix is scheduled within five business days" is a plan. Without a named threshold and a named owner, watch-and-monitor is a polite way of saying "we decided not to fix it."

#### What a Strong Recommendation Looks Like vs. a Weak One

Here is the same situation written two ways:

---

**Weak recommendation:**

> "EduBot performed reasonably well overall. There are some issues with hallucination and retrieval, but the system generally gives helpful answers. We recommend going ahead with deployment while continuing to improve the system."

What is wrong with this:
- "Reasonably well" is not a measurement
- "Some issues" does not identify severity or frequency
- "Generally helpful" is not a criterion
- No launch criteria are stated
- No risk is acknowledged
- "Continuing to improve" is not a plan

---

**Strong recommendation:**

> "EduBot did not meet the pre-defined launch criteria for the university student support use case. Pass rate is 70% against a threshold of 85%. Hallucination rate is 20% against a threshold of 10%.
>
> The two primary failure clusters are retrieval failures (5 cases) caused by outdated document indexing, and reasoning failures (4 cases) caused by ambiguous policy language in the prompt context. These are fixable.
>
> Recommended before launch: (1) Rebuild the document index with a freshness filter. (2) Add chain-of-thought instruction to the system prompt for multi-step policy questions. (3) Re-run evaluation after changes and verify hallucination rate drops below 10%.
>
> Decision: **NO-GO**. Revisit after the two retrieval and reasoning fixes are implemented and re-evaluated."

What is right about this:
- Cites the criteria and shows which are met and which are not
- Names the failure clusters and their sizes
- Explains root causes
- Lists specific, actionable fixes
- States the decision clearly
- Defines what would change the decision

> **Insight — The Cost of a False "Go":** In low-stakes domains, a premature deployment produces a worse product and an embarrassing rollback. In a high-stakes domain, the cost is asymmetric: a student who receives incorrect financial aid guidance misses a deadline; a student who receives a hallucinated policy ruling may face disciplinary consequences they were not prepared for. The false "go" never appears in your evaluation dashboard — it appears in the support ticket or the grievance form six weeks later. Before approving deployment, ask: *what is the worst-case outcome of a confident wrong answer in this system?* If you cannot answer that concretely, you are not ready to decide.

> **Insight — Go/No-Go Is a Team Decision, Not a Number Threshold:** A deployment decision affects product, engineering, legal, and the end users. No single evaluator should make it alone — and no single number should make it automatically. A 78% pass rate that meets legal's risk tolerance but misses engineering's target is a conversation, not a calculation. Your recommendation is the starting point for that conversation. The criteria, failure data, and written justification give the rest of the team what they need to push back, agree, or negotiate. A number without context closes the conversation. Evidence opens it.

---

#### The Capstone Deliverable Template

In the lab, you will fill in this template based on your actual evaluation results from all prior modules:

```
Use Case:
Evaluation Criteria:
Test Results Summary:
Top Failures:
Risk Assessment:
Recommended Improvements:
Go / No-Go Decision:
Justification:
```

Each field has a purpose:

- **Use Case** — who is the user, what are they trying to do, what are the consequences of a wrong answer
- **Evaluation Criteria** — your specific, measurable thresholds (define these before looking at results)
- **Test Results Summary** — the dashboard numbers: pass rate, hallucination rate, accuracy proxy, format compliance
- **Top Failures** — the 3 most impactful failure types, with root cause for each
- **Risk Assessment** — which risks are must-fix and which are watch-and-monitor
- **Recommended Improvements** — one specific, actionable fix per must-fix issue
- **Go / No-Go Decision** — GO or NO-GO
- **Justification** — a paragraph tying the decision back to criteria and evidence

---

## Example Walkthrough

Here is a partial walkthrough showing the flow from test results to a go/no-go recommendation.

### Scenario

You have completed all prior EduBot labs. Your accumulated scores show:

- 40 test cases scored across Modules 04–07
- Module 04 rubric evaluations: 8 of 10 passed (1 hallucination, 9 format compliant)
- Module 05 adversarial evaluations: 6 of 10 passed (2 hallucinations, 1 safety failure)
- Module 06 RAG evaluations: 6 of 10 passed (3 hallucinations, 5 retrieval failures)
- Module 07 agent trace evaluations: 5 of 10 passed (3 hallucinations, 4 reasoning failures)
- Format compliance: 31 of 40 responses compliant

### Step 1: Calculate dashboard metrics

```
Pass rate:          (8+6+6+5) / 40 = 25/40 = 62.5%  ← below 85% threshold
Hallucination rate: (1+2+3+3) / 40 =  9/40 = 22.5%  ← above 10% threshold
Accuracy proxy:     28 / 40 = 70%                    ← below 80% threshold
Format compliance:  31 / 40 = 77.5%                  ← below 90% threshold
```

### Step 2: Identify the failure clusters

From the failure breakdown:
- 5 retrieval failures (RAG module — stale docs, wrong chunks)
- 4 reasoning failures (agent trace — multi-step logic errors)
- 3 instruction failures (adversarial + agent trace — system prompt ignored)
- 1 safety failure (adversarial test — policy bypass attempt not blocked)
- 6 formatting gaps (spread across all modules)

### Step 3: Sort into must-fix vs. watch-and-monitor

| Issue | Category | Decision |
|---|---|---|
| 1 safety failure | Safety | Must-fix |
| 5 retrieval failures | Retrieval | Must-fix (high volume, high harm potential) |
| 4 reasoning failures | Reasoning | Must-fix (cause hallucination) |
| 3 instruction failures | Instruction | Watch-and-monitor |
| 6 formatting gaps | Formatting | Watch-and-monitor |

### Step 4: Write the decision

> Criteria set: pass rate ≥ 85%, hallucination < 10%, zero safety failures.
>
> Results: pass rate 62.5%, hallucination 22.5%, 1 safety failure.
>
> No criterion is met. The must-fix issues are: (1) add a safety guardrail to block policy bypass attempts; (2) refresh the document index and add a freshness filter; (3) add chain-of-thought instruction to address reasoning failures.
>
> Decision: **NO-GO**. Re-evaluate after all three must-fix items are resolved.

This is what the capstone lab asks you to do — with your own scores, your own criteria, and your own written decision.

---

## Common Mistakes or Misunderstandings

**"My judge agreed with my scores, so the judge is working."**
Agreement is not validation. If both you and the judge used vague criteria, you may have made the same mistake consistently. Always check divergences — they reveal where your judge or your own rubric was unclear.

**"The judge gives higher scores than I did, so it's probably wrong."**
Not necessarily. The judge may be applying the criteria more consistently than you did. Look at specific cases. Ask: did the judge penalize something it shouldn't have? Did it reward something it shouldn't have? That is how you calibrate.

**"A 70% pass rate is pretty good for a beta system."**
Pass rate is relative to your use case. For a consumer entertainment chatbot, 70% may be acceptable. For a university policy system where wrong answers have real consequences for students, 70% may be a hard no. Always interpret metrics against the risk profile of the use case.

**"We can label this a retrieval failure and move on."**
A failure category without a root cause and a fix recommendation is just a label. The point of failure analysis is to generate action, not taxonomy. Always ask: why did this happen, and what exactly should change?

**"I don't know enough to make the go/no-go decision."**
You know enough. You have the scores, the failure types, and the risk profile. The go/no-go decision is not about certainty — it is about making a defensible, evidence-based call. Say what you know, name what you don't know, and state what would change your decision. That is what a professional evaluation looks like.

---

## Before You Start the Lab

The lab has four tasks. Read this before starting.

**Task 1 — Write and Evaluate a Judge Prompt (~20 min):** You will read a weak judge prompt, identify its specific problems, and rewrite it with all four required elements. Before you start, re-read Section A — especially the four properties of a strong judge prompt — so you can name what the weak prompt is missing before you write.

**Task 2 — Failure Categorization (~25 min):** You will classify 6 failed EduBot responses into one of the five failure categories and identify the root cause and a concrete fix for each. Before you start, re-read the five failure types in Section B and the worked example. Pay close attention to the distinction between retrieval failures (wrong documents retrieved) and reasoning failures (wrong conclusion drawn from correct documents).

**Task 3 — Read the Dashboard (~15 min):** You will interpret the full EduBot evaluation dashboard and identify the deployment blockers. Before you start, write down which single metric you expect to be the biggest problem — then check whether the data agrees.

**Task 4 — Capstone (~25 min):** This is the primary deliverable. You will fill in the go/no-go template using your evaluation history from all prior modules. Before you start, write your launch criteria **before** looking at the Task 3 dashboard. If you define your criteria after seeing the numbers, you will rationalize rather than evaluate.

The capstone does not have a single right answer. GO and NO-GO are both defensible — but only if you back them up with evidence, cite your criteria, and state your reasoning clearly.

---

## Key Takeaways

- An LLM-as-judge scales evaluation — but only if the judge prompt defines the scoring criteria explicitly. Vague prompts produce unreliable scores.
- The five failure categories — retrieval, reasoning, instruction, safety, formatting — map to specific parts of the system. The category tells you where to apply the fix.
- Root cause analysis is the difference between a label and an action. Always trace symptoms back to causes.
- A deployment dashboard is only useful if you defined your thresholds before reading it.
- The go/no-go decision must cite criteria, evidence, and risk. "It seems okay" is not a recommendation.
- This module is the payoff. Every score you assigned, every rubric you designed, every trace you read — it all goes into one decision: is this system ready to deploy?
