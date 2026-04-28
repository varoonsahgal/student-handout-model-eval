# Module 03: Evaluation Frameworks in Practice

## Overview

In Module 02, you built the vocabulary of evaluation: seven dimensions, five failure modes, and three evaluation approaches. You learned to read an EduBot response and ask structured questions rather than just "does this seem fine?"

That was thinking about evaluation.

This module is about **doing** it — turning evaluation thinking into evaluation code.

You will get a map of the real-world framework landscape (briefly — enough to orient you, not overwhelm you), then spend the majority of the module building a minimal programmatic evaluator in pure Python. By the end, you will have a working evaluation function, a scored results table, and a clear understanding of one of the most important lessons in applied AI evaluation:

> **A response can pass every automated check you write and still be factually wrong.**

That is not a failure of your code. It is a structural property of programmatic evaluation — and understanding it is the difference between a naive evaluation pipeline and a real one.

---

## Why This Matters

The evaluation dimensions from Module 02 are useful. But dimensions do not run themselves. At some point, someone has to decide: *how are we actually going to check whether EduBot's responses are good enough, and how often, and at what cost?*

That is the engineering problem this module solves.

Think about EduBot in production: students are asking hundreds of questions per day about deadlines, accommodations, financial aid, grade appeals, and mental health support. You cannot have a human read every response before it is served. You need automation — not to replace judgment, but to scale it.

Programmatic evaluation is how you catch the things that are easy to define: "Does this response mention the required contact information?" "Is it too short to be useful?" "Does it follow the format we specified?" Those checks run instantly, at zero marginal cost, on every single response.

What they cannot catch — fluent hallucinations, plausible-but-wrong reasoning, responses that are structurally perfect and factually fabricated — is where human review and LLM-as-judge come in.

This module helps you understand what each evaluation approach is actually good at, so you can build the right combination for your deployment.

---

## Learning Objectives

By the end of this module, you will be able to:

1. Name the three core evaluation approaches and describe when each is the right tool
2. Navigate the major evaluation framework landscape without needing to know any single tool deeply
3. Write a programmatic evaluator in Python that checks keyword presence, length, and format
4. Combine multiple check scores into a weighted total with a pass/fail threshold
5. Identify responses that pass all automated checks but should still fail — and explain why

---

## Prerequisites

- **Module 01 complete:** You understand precision, recall, and why the right metric depends on what failure costs.
- **Module 02 complete:** You know the seven evaluation dimensions, the five failure modes, and the three evaluation approaches at a conceptual level. Module 03 operationalizes what Module 02 introduced.
- **Python basics:** You can read and run a function. You do not need to be an experienced developer.

---

## Key Concepts

### 1. The Three Evaluation Approaches — From Concept to Practice

Module 02 introduced human evaluation, programmatic evaluation, and LLM-as-judge as concepts. Here, you are choosing between them as tools.

#### Human Evaluation

A trained human reads the response and scores it against a rubric.

| Strengths | Weaknesses |
|---|---|
| Catches nuance, tone, implicit missing context | Slow, expensive, does not scale |
| Can evaluate open-ended quality | Two reviewers may disagree |
| Gold standard for ground truth | Cannot run continuously in production |

**Use human evaluation when:** You are establishing ground truth for a new eval dataset, validating that your automated checks are working, or reviewing responses in a category that carries high risk (safety, legal, medical).

#### Programmatic / Automated Evaluation

Code checks the response against defined rules: keyword presence, length bounds, format verification, schema validation.

| Strengths | Weaknesses |
|---|---|
| Instant and reproducible | Cannot evaluate meaning or factual accuracy |
| Runs at unlimited scale | Cannot detect hallucinations |
| Cheap to run on every response | Catches structural failures, not semantic ones |

**Use programmatic evaluation when:** You need to catch obvious structural failures, run regression tests when the model is updated, or apply a fast first-pass filter before more expensive review.

#### LLM-as-Judge

A second LLM scores the first LLM's output using a structured rubric or prompt.

| Strengths | Weaknesses |
|---|---|
| Can evaluate nuance and open-ended quality at scale | Judge has its own biases — prefers verbose, confident responses |
| Faster and cheaper than human evaluation | Requires careful prompt engineering |
| Handles the questions programmatic checks cannot | Can be gamed or manipulated |

**Use LLM-as-judge when:** You need quality signals at scale and human review is not feasible — but budget time to validate that the judge is reliable before trusting its scores.

> **Important:** You will build an LLM-as-judge pipeline later in the course. This module focuses on programmatic evaluation. Get comfortable here first.

---

### 2. The Framework Landscape

You do not need to be an expert in any of these tools yet. What you need is a map — knowing which tool belongs in which situation so you are not starting from scratch when you encounter them in the wild.

| Framework | Primary Purpose | When It Comes Up |
|---|---|---|
| **Ragas** | RAG evaluation — faithfulness, relevance, context recall | When evaluating retrieval-augmented systems (Module 06) |
| **Promptfoo** | Prompt A/B testing and regression eval | When comparing prompt versions (Module 05) |
| **Langfuse** | Observability and trace-level monitoring | When you need production visibility into what the model is doing |
| **LangChain Eval** | General-purpose evaluation for LLM chains and agents | When evaluating multi-step or agent-based behavior (Module 07) |

**The key insight about frameworks:** Every one of these tools is doing the same thing you are doing in this module — defining checks, running them on responses, and aggregating scores. They add structure, storage, reporting, and scale. But the underlying logic is what you are building today.

Once you understand how to write a programmatic evaluator from scratch, you will understand what any framework is doing under the hood.

## Suggested Visual

**Type:** Table / Framework Map  
**Purpose:** Help learners quickly orient to the four major tools without feeling like they need to learn all of them today  
**Placement:** After the framework landscape table above  
**Caption:** The evaluation framework landscape — each tool is a structured version of the evaluation thinking you already have.  
**What to show:** A simple 2x2 or column layout showing the tools arranged by deployment phase (development vs. production) and evaluation type (programmatic vs. quality-based). Ragas and Promptfoo on the development/testing side; Langfuse on the production/monitoring side; LangChain Eval spanning both.

---

### 3. Building a Minimal Programmatic Evaluator

A programmatic evaluator is just a set of functions that take a response as input and return a score. That is the whole idea.

Here are the three checks you will build. Each is a function with a clear contract: give it a response and a criterion, it returns `1` (pass) or `0` (fail).

| Function | Inputs | Returns |
|---|---|---|
| `check_contains_keywords(response, keywords)` | Response + list of required terms | `1` if ALL terms present, `0` if any missing |
| `check_length(response, min_words, max_words)` | Response + acceptable word-count range | `1` if within range, `0` if too short or too long |
| `check_format(response, required_structure)` | Response + expected structure type | `1` if structure matches, `0` otherwise |

The sections below explain how each check works and what it can and cannot see. In the lab, you will call a `run_checks()` convenience wrapper that runs all three at once and returns a results dict — so you do not need to call the three functions separately.

---

#### Check 1: Keyword Presence

**What it tests:** Does the response contain the terms or phrases that a correct answer must include?

**Why it matters for EduBot:** If a student asks about the grade appeal process, a useful answer must mention the department chair. If it doesn't, it is probably wrong or incomplete, regardless of how it sounds.

**How it works conceptually:**

```python
def check_contains_keywords(response, keywords):
    """
    Returns 1 if ALL required keywords are present, 0 otherwise.
    Keywords are matched case-insensitively.
    """
    response_lower = response.lower()
    for keyword in keywords:
        if keyword.lower() not in response_lower:
            return 0
    return 1
```

**What it catches:** Responses that omit required procedural details, contact points, or policy-specific terms.

**What it misses:** A response that uses all the right keywords in a sentence that is factually wrong. Keyword presence is a necessary condition, not a sufficient one.

---

#### Check 2: Length Bounds

**What it tests:** Is the response within an acceptable word count range?

**Why it matters for EduBot:** A response with 8 words is almost certainly too short to be useful. A response with 600 words in answer to a simple procedural question is almost certainly too long — it buries the answer in noise, which has its own failure cost.

**How it works conceptually:**

```python
def check_length(response, min_words, max_words):
    """
    Returns 1 if word count is within [min_words, max_words], 0 otherwise.
    """
    word_count = len(response.split())
    if min_words <= word_count <= max_words:
        return 1
    return 0
```

**What it catches:** Responses that are clearly too thin to be useful, or pathologically verbose.

**What it misses:** A response that hits the word count while saying nothing useful. A 75-word hallucination passes this check as easily as a 75-word correct response.

---

#### Check 3: Format Compliance

**What it tests:** Does the response follow the structural format the system was instructed to produce?

**Why it matters for EduBot:** If EduBot is instructed to always respond with a bulleted list of steps, a response that comes back as a prose paragraph has failed the format requirement — even if the content is correct. Format compliance also catches blank responses, malformed outputs, or responses that have been cut off mid-sentence.

**How it works conceptually:**

```python
def check_format(response, required_structure):
    """
    Returns 1 if the response matches the required structure.
    required_structure can be: 'bullet_list', 'numbered_list', 'non_empty'
    """
    if required_structure == "bullet_list":
        return 1 if "- " in response or "• " in response else 0
    elif required_structure == "numbered_list":
        return 1 if any(f"{n}." in response for n in range(1, 10)) else 0
    elif required_structure == "non_empty":
        return 1 if len(response.strip()) > 0 else 0
    return 0
```

**What it catches:** Structural failures — wrong format, empty responses, obviously malformed output.

**What it misses:** Everything about the quality, accuracy, or relevance of the content inside the structure.

---

### 4. Combining Scores

Running three checks gives you three scores: 0 or 1 for each. Now you need to turn those into a single evaluation result.

#### Option A: Threshold-Based Pass/Fail

The simplest approach: set a minimum number of checks that must pass.

```
Response passes if: checks_passed >= threshold
```

For example, if you require all 3 checks to pass, a single failure fails the response. If you require 2 of 3, the response can fail one check and still pass. The right threshold depends on your deployment's tolerance for different failure types.

#### Option B: Weighted Scoring

Assign weights to each check based on how important it is for your use case, then sum them.

```
total_score = (keyword_score × 0.5) + (length_score × 0.2) + (format_score × 0.3)
```

Here, keyword presence is weighted most heavily because in EduBot's case, containing the right information is more critical than hitting the word count exactly. The response passes if `total_score >= passing_threshold` (e.g., 0.7).

**When to use weighted scoring:** When your checks are not equally important and you want the combined score to reflect your deployment's risk profile. A safety-critical application might weight a safety check at 0.8 and everything else at 0.1 each.

> **Connecting back to Module 01:** Weighted scoring is the same conceptual move as choosing between precision and recall based on what a failure costs. You are deciding which failure is more expensive — a false pass on keywords or a false pass on format — and encoding that judgment into the weights.

---

### 5. The Limits of Automation — The Key Insight of This Module

You now have three working checks. Here is what they cannot do.

Consider this EduBot response to the question: *"How do I submit a medical withdrawal request?"*

> **EduBot:** "To request a medical withdrawal, you must submit the Medical Withdrawal Form to the Dean of Students Office no later than the end of the tenth week of the semester. You will need documentation from a licensed healthcare provider. Once submitted, decisions are typically communicated within five to seven business days."

Run the checks:

- **Keyword check** (required keywords: "medical withdrawal", "form", "healthcare"): **PASS** — all three keywords are present
- **Length check** (min: 30 words, max: 200 words): **PASS** — 55 words, well within range
- **Format check** (required: non-empty prose): **PASS** — response is well-formed

**Score: 3/3. This response passes every automated check.**

Now imagine you look up the actual university policy. The Medical Withdrawal Form does not go to the Dean of Students Office. It goes to the Registrar's Office. The deadline is not the end of the tenth week — it is the last day of the eighth week. A student who acts on this response will submit to the wrong office and may miss the actual deadline.

**The automated checks saw nothing wrong.**

This is not a flaw in how the checks were written. It is a structural limit of programmatic evaluation: **automated checks can only verify what they can measure.** They can measure whether a keyword is present. They cannot measure whether the sentence containing that keyword is true.

> **This is the moment every evaluation engineer has to internalize.** Passing all your automated checks is not the same as being correct. A programmatic evaluator is a filter, not a judge. The checks catch the easy failures quickly and cheaply. They do not replace the human review and LLM-as-judge steps that catch the hard failures. A production evaluation pipeline uses all three approaches, layered, because each layer catches what the others miss.

**One more form of false pass to know before the lab:** False passes are not always factual errors. A response that should *refuse* a request but instead engages with it — even helpfully — can also pass all three automated checks while being the wrong behavior. Keyword, length, and format checks measure structure. They do not measure whether the response did the right thing. When you look for false passes in the lab, watch for both types: responses with incorrect information, and responses that behaved in a way EduBot should not have.

## Suggested Visual

**Type:** Flowchart  
**Purpose:** Show how a response moves through the evaluation pipeline — from automated checks to human review — and why passing automated checks is not the end of the story  
**Placement:** After the "Limits of Automation" section  
**Caption:** The evaluation pipeline layers: automated checks catch structural failures, human review catches semantic ones. Neither alone is enough.  
**What to show:** A horizontal pipeline diagram. Response enters on the left. First box: "Programmatic Checks" (keyword, length, format). Arrow to "Pass/Fail." Responses that fail go to a "Reject" bucket. Responses that pass continue to the next box: "Human Review / LLM-as-Judge" (quality, factual accuracy). Arrow to final "Accept / Reject." Add a note at the "Programmatic → Human" transition: "Passing automated checks ≠ correct."

---

## Example Walkthrough

Let us trace a single EduBot response through the full evaluation pipeline you are about to build.

---

**Prompt given to EduBot:**

> "What are the steps for requesting an accommodation for a documented disability?"

**EduBot's response:**

> "To request an accommodation, contact the Disability Services Office and schedule an intake appointment. You will need to provide documentation from a qualified professional. After your intake, the office will issue an Accommodation Letter, which you must share with your instructors each semester."

---

**Step 1: Define success criteria**

Before you run any check, you have to decide what a good response must contain. For this prompt, you decide:

- **Required keywords:** `disability services`, `accommodation letter`, `documentation`
- **Acceptable length:** 30 to 200 words
- **Required format:** Non-empty prose (no specific structure required)

---

**Step 2: Run the three checks**

| Check | Criterion | Result |
|---|---|---|
| Keyword presence | `disability services`, `accommodation letter`, `documentation` | **PASS** — all three present |
| Length | 30–200 words | **PASS** — 57 words |
| Format | Non-empty prose | **PASS** — well-formed |

**Automated score: 3/3**

---

**Step 3: Look at it with human eyes**

Read the response again. It covers the major steps and includes the right terms. But notice: it does not mention anything about the timing. In this hypothetical, university policy requires that accommodation requests be submitted at least two weeks before the accommodation is needed. A student who reads this response and submits the same week as an exam may not receive the accommodation in time.

**Completeness: Fail.** The information is not wrong — it is incomplete in a way that matters.

---

**Step 4: What the pipeline tells you**

The automated checks passed. The human review identified a completeness gap that the automated checks could not see. This response would need to be flagged for revision — not because it failed the programmatic checks, but because human review caught what the programmatic checks missed.

This is the two-layer pattern you will use in the lab.

---

**What this teaches you:**

Each step in the pipeline does a specific job. The automated checks give you a fast signal on structure and required content markers. Human review gives you the signal on semantic completeness and factual accuracy. Together, they catch more than either does alone.

---

## Common Mistakes or Misunderstandings

**"If it passes the keyword check, the information is correct."**  
Keyword presence tells you the word appeared — not that the sentence containing it is true. A response can include the word "deadline" while stating the wrong deadline. The check passes; the student gets incorrect information.

**"Longer responses are better."**  
Length is a proxy, not a quality signal. A 300-word response that buries the actionable answer in five paragraphs of hedging may serve a student worse than a 60-word direct answer. Set length bounds based on what is useful, not what sounds thorough.

**"If all three checks pass, the response is good."**  
No. The automated checks are a floor, not a ceiling. They catch obvious structural failures. They do not — and cannot — evaluate whether the content is factually accurate, semantically complete, or appropriate for the specific student asking.

**"More checks = better evaluation."**  
More checks = more coverage of the things you can check programmatically. You will still miss semantic failures. The answer to the limits of automation is not adding more programmatic checks — it is layering in human review and LLM-as-judge for the things that code cannot measure.

**"Weights are a technical decision."**  
Weights are a product and risk decision expressed in numbers. When you set keyword weight to 0.5 and format weight to 0.2, you are saying that missing a required term is 2.5x more serious than a format violation. That is a judgment call about what failure costs in your deployment. Make it explicitly, not by default.

---

## Before You Start the Lab

In the lab, you will build an evaluation table for five pre-generated EduBot responses. Here is what to have clear before you start:

**Understand the two layers you are working with.** The three programmatic checks give you a fast automated score. Then you will add two manual dimension scores — relevance and coherence — that the code cannot measure. The combined score uses all five inputs. Neither layer alone is enough.

**Define your success criteria before you score.** The most common mistake in the lab is running checks before deciding what a "good" response must contain. For each prompt, write down the required keywords, acceptable length range, and expected format *before* looking at the response. This forces you to reason about success criteria independently, not reverse-engineer them from the response.

**Expect to find a "false pass."** At least one of the five responses will pass all three automated checks and still be wrong or incomplete in a way that matters. This is intentional — it is the core teaching moment. When you find it, your job is not just to flag it but to explain *why* the automated checks passed and *what* the programmatic approach could not see.

**The lab rubric uses weighted scoring.** You will compute a combined score using weights across all five dimensions. Think back to Module 01: you are making a judgment call about what failure costs, encoded as a number.

---

## Key Takeaways

- **Three approaches, three tradeoffs.** Human evaluation is the gold standard but does not scale. Programmatic evaluation scales but cannot evaluate meaning. LLM-as-judge is the middle path — scalable quality signals at the cost of reliability. Real pipelines layer all three.

- **Frameworks are structured versions of what you are already doing.** Ragas, Promptfoo, Langfuse, and LangChain Eval all operationalize the same evaluation logic you are building today. Once you understand the pattern, you can learn any framework quickly.

- **A programmatic evaluator is a design decision.** What you check, how you score, and what thresholds you set are product decisions — not just technical ones. They reflect your deployment's risk profile.

- **Passing all automated checks is not the same as being correct.** This is the central insight of this module. Automated checks are a floor. They catch structural failures reliably. They cannot catch fluent, well-formatted hallucinations. That is not a limitation to fix — it is a property to design around.

- **Evaluation is a pipeline, not a single step.** Automated checks handle scale. Human review handles nuance. LLM-as-judge handles the volume that falls between them. Knowing which layer does which job is the foundation of a production-ready evaluation strategy.
