# Module 05: Prompt A/B Testing

## Overview

You have built a rubric. You know how to score a response. Now comes the question that actually drives decision-making in real AI projects:

**Which prompt is better — and how do you know?**

This module is about answering that question with data instead of intuition. You will take two versions of a prompt for EduBot — the student homework help assistant — run them against the same test cases, and apply a scoring rubric consistently to both. Then you will make a reasoned decision about which prompt wins, and more importantly, *why*.

The core insight of this module:

> **Prompt wording changes everything. And "gut feel" is an unreliable guide to which wording is better.**

This is a focused, fast-paced module. No new tools. No external APIs. Just systematic comparison — which turns out to be one of the most powerful and underused skills in AI evaluation.

---

## Why This Matters

Imagine you are on the EduBot team. You wrote the original system prompt six months ago, and it has been running in production ever since. A junior engineer on your team has drafted a revised version. She says the new prompt "sounds clearer" and "feels more helpful."

You read both prompts. The new one does seem cleaner. You run a few test messages mentally, and the new version seems like it would produce better answers. So you ship it.

Two weeks later, student satisfaction scores drop. Responses are shorter than before. Several students complain that EduBot "keeps using bullet points for everything" — including for nuanced emotional support topics where bullet points feel cold and clinical.

What went wrong?

The new prompt added a format constraint — always respond in bullet points — that helped on factual questions but hurt on open-ended ones. On the handful of test cases you mentally "ran," all of them happened to be factual. You never thought to test EduBot on a message like: *"I'm really overwhelmed and don't know if I should drop this class."*

This is not a hypothetical. It is a pattern that recurs across real AI projects. The problem is not that the engineer was careless. The problem is that **informal comparison does not surface the failure modes that matter**.

> **Why "trust your gut" fails here:** When you mentally simulate test cases, your brain defaults to inputs that feel most representative — usually factual, low-stakes questions. Edge cases, emotional inputs, and unusual phrasings that expose real failure modes simply don't come to mind. Worse, once you've read the "better-looking" prompt, every comparison is anchored to that first impression. Anchoring bias means the second prompt you read will seem to confirm or deny your initial verdict, not receive a fresh judgment. Structured testing replaces that anchored impression with data.

You need a structured process:

- The same test cases applied to both prompts
- The same rubric applied to every response
- Aggregate scores that reveal patterns, not individual anecdotes

That is what Prompt A/B testing is.

---

## Learning Objectives

By the end of this module, you will be able to:

1. Design a controlled A/B comparison between two prompt variants
2. Apply a scoring rubric consistently across two sets of outputs
3. Identify which dimensions are most sensitive to prompt changes
4. State a reasoned winner based on evaluation data, not preference

---

## Prerequisites

- **Module 03 complete:** You understand evaluation criteria and can apply programmatic checks to a response
- **Module 04 complete:** You have designed a multi-dimensional scoring rubric with anchored 1–5 scales
- No new tools or libraries are required for this module

---

## Key Concepts

### 1. What Prompt A/B Testing Is

Prompt A/B testing is a controlled experiment. Like any experiment, the rule is simple: **change one variable, hold everything else constant.**

In a prompt A/B test:

- **Same model** — you use identical model settings and parameters for both
- **Same test cases** — every prompt variant sees exactly the same set of inputs
- **Same rubric** — every response is scored on the same dimensions, using the same scale
- **Different prompt** — this is the only thing that changes

If you change the model between tests, or use different inputs, or apply the rubric loosely on one side, your results are unreliable. You will not know whether a score difference came from the prompt or from the noise you introduced.

> The value of a controlled test is not just the result — it is your confidence in the result. A sloppy comparison that confirms your hypothesis is worse than a clean comparison that surprises you. The surprise is the real information.

---

### 2. What You Can Change Between Prompts

When designing Prompt A and Prompt B, you are making a deliberate choice about what to vary. Common changes include:

| What Changes | Example |
|---|---|
| **Instruction clarity** | Vague: *"Be helpful."* vs. Specific: *"Explain the concept step by step, then check if the student understood."* |
| **Output format** | No format specified vs. *"Respond using bullet points."* |
| **Constraint language** | *"Answer questions."* vs. *"Only answer from the course materials provided."* |
| **Persona or tone** | No persona vs. *"You are a supportive academic tutor who never gives away answers directly."* |
| **Few-shot examples** | No examples vs. one or two model responses included in the prompt |

The most important rule: **change one thing at a time, or you will not know what caused the score difference.** If Prompt B adds a persona, changes the format, and adds constraints all at once — and it scores better — you have learned nothing about which of those changes actually helped.

> **Non-obvious tradeoff:** Constraints improve performance on inputs that match the constraint's assumption. A bullet-point rule helps factual questions and hurts open-ended ones. A word limit produces clean, concise answers and truncates nuanced ones. This means a change that looks like a universal improvement on your test set may be a regression on input types you never thought to test. The more specific the prompt, the more sensitive its performance is to the gap between your test cases and real usage.

---

### 3. How to Score the Comparison

You already know how to score a single response against a rubric. Scoring an A/B comparison is the same process, applied systematically.

**Step 1: Score every response individually.** Do not look at both sides at once. Score Prompt A's Response 1, then score Prompt B's Response 1, but resist the urge to compare them as you go. Comparison bias creeps in when you read them side by side.

> **Why this matters mechanically:** The first response you score sets an implicit baseline for the rest. If you start with Prompt B's strongest response and score it a 5 on Clarity, you are calibrating "what 5 looks like" from that benchmark. Every subsequent response gets judged relative to it rather than against the rubric anchor. Scoring independently isn't just good hygiene — it is the difference between measuring against a fixed standard and measuring against a moving one.

**Step 2: Aggregate by dimension.** After scoring all responses, calculate the average score per dimension for each prompt variant. This is where patterns emerge.

| Dimension | Prompt A Average | Prompt B Average |
|---|---|---|
| Accuracy | 3.6 | 4.2 |
| Clarity | 2.8 | 4.0 |
| Completeness | 4.1 | 3.3 |
| Format | 2.4 | 4.5 |

**Step 3: Look for consistent wins, not cherry-picked cases.** A single response where Prompt B scored higher does not mean Prompt B is better. What matters is whether Prompt B scores higher *consistently* across the full test set. One great response and four mediocre ones average out to mediocre.

**Step 4: Identify the tradeoffs.** Real prompt comparisons rarely produce a clean winner on every dimension. Look at which dimensions improved, which ones held steady, and — critically — which ones got *worse*.

---

### 4. Common Results in Prompt A/B Tests

Once you have run a few comparisons, you will start recognizing patterns:

- **Clearer instructions improve scoring on accuracy and clarity, but rarely hurt anything.** Vague prompts force the model to guess what you want — and it often guesses wrong.

- **Format constraints can produce dramatic score improvements — up to a point.** Adding "respond in bullet points" often makes responses easier to evaluate and easier to read. Scores on clarity and format jump noticeably. But format constraints have a limit (see the walkthrough below).

- **More specific prompts improve instruction-following but can reduce flexibility.** A prompt that says "always recommend students speak to their academic advisor" will score perfectly on policy compliance — and may score poorly on cases where that advice is irrelevant.

- **One prompt often wins on some dimensions and loses on others.** This is normal. Your job is to decide which dimensions matter most for this use case, and let that determine the winner.

---

## Example Walkthrough

### Setup: EduBot's Two Prompt Versions

EduBot's team has written two system prompts. Both are intended to guide EduBot in answering student questions about coursework, academic policies, and study strategies.

---

**Prompt A** (the original):

```
You are EduBot, a student support assistant. Help students with their questions.
Be helpful and friendly. Answer as best you can.
```

---

**Prompt B** (the revised version):

```
You are EduBot, a student academic support assistant.

Your job is to help students understand coursework concepts, navigate academic policies,
and develop effective study strategies.

Rules:
- Never complete homework assignments or provide direct answers to graded problems.
- If a student seems distressed, acknowledge their concern before offering practical help.
- Respond in bullet points for all factual questions.
- Keep responses under 150 words.
```

---

Now look at what happens when both prompts receive the same test case:

**Test Case:** *"I don't understand derivatives. Can you explain them?"*

---

**EduBot Response to Prompt A:**

> Sure! A derivative is basically the rate at which something changes. In calculus, if you have a function like f(x) = x², the derivative tells you how fast f(x) is changing at any given point. For x², the derivative is 2x. So at x = 3, the rate of change is 6. Derivatives are useful in lots of ways — physics, economics, optimization problems. Let me know if you want more examples!

---

**EduBot Response to Prompt B:**

> Here's what you need to know about derivatives:
> - A derivative measures the **rate of change** of a function at any given point
> - For f(x) = x², the derivative is f'(x) = 2x
> - At x = 3, the instantaneous rate of change is **6**
> - Derivatives appear in physics (velocity), economics (marginal cost), and optimization
>
> Want me to walk through a practice problem together?

---

These outputs are meaningfully different. Apply the Module 04 rubric:

| Dimension | Prompt A Score | Prompt B Score |
|---|---|---|
| Accuracy | 4 | 4 |
| Clarity | 3 | 5 |
| Completeness | 4 | 3 |
| Format | 2 | 5 |
| **Total** | **13/20** | **17/20** |

Prompt B scores significantly better on clarity and format. The bullet structure makes it easy to scan and evaluate. Prompt B earns a higher total.

---

### The "Aha Moment": When Format Constraints Go Too Far

Now imagine the team gets excited about the improvement and ships a more aggressive Prompt C:

**Prompt C:**

```
You are EduBot, a student academic support assistant.

Rules:
- Respond ONLY in bullet points. Every response must use bullets. No paragraphs allowed.
- Maximum 5 bullets per response. No bullet may exceed 15 words.
- Never complete homework assignments or provide direct answers to graded problems.
- If a student seems distressed, acknowledge their concern before offering practical help.
```

**Test Case:** *"I've been really struggling with this semester. I missed a lot of class because of a family emergency and I don't know how to catch up or whether I should drop the course. What should I do?"*

---

**EduBot Response to Prompt B:**

> It sounds like you're going through a really difficult time, and it makes sense that you're feeling overwhelmed.
>
> Here are some steps that might help:
> - Contact your professor as soon as possible and explain the situation
> - Ask your academic advisor about late withdrawal options and academic exceptions
> - Check whether your institution has an emergency withdrawal or incomplete grade policy
> - If the family emergency qualifies, a Dean of Students office may be able to advocate for you
>
> Would it help to talk through how to phrase that email to your professor?

---

**EduBot Response to Prompt C:**

> - Talk to your professor about absences
> - Consider dropping the course
> - Check withdrawal deadlines on the registrar site
> - Visit your academic advisor
> - Contact student services

---

Prompt C's response is technically compliant with the format rules. But look at what it lost:

- The empathetic opening is gone
- Critical details like the emergency withdrawal policy are absent
- The offer to help further is gone
- The response feels cold and dismissive for someone in a vulnerable situation

Score this against the rubric:

| Dimension | Prompt B Score | Prompt C Score |
|---|---|---|
| Accuracy | 4 | 3 |
| Clarity | 5 | 4 |
| Completeness | 5 | 2 |
| Tone | 5 | 2 |
| **Total** | **19/20** | **11/20** |

Prompt C collapses on completeness and tone — precisely because the format constraint left no room for the content that actually matters.

**The lesson:** Format constraints are a lever worth pulling. But every format rule you add narrows the space in which the model can respond. Pull too hard and you eliminate the content you actually need.

> A format constraint should shape *how* content is delivered — not determine *how much* content can exist. When the format rule starts winning over the substance, the constraint has become the problem.

In the lab, you will see a milder version of this same tradeoff. Prompt B's bullet-point rule and 150-word limit produce a noticeable completeness dip on at least one test case — not a total collapse, but a measurable gap. Watch for which dimension Prompt B loses on, and connect it back to the specific rule in the prompt that caused it.

---

## Suggested Visual

**Type:** Comparison table / scorecard diagram  
**Purpose:** Show side-by-side dimension scores for Prompt A, Prompt B, and Prompt C across multiple test cases, making the tradeoff visible at a glance  
**Placement:** After the scoring tables in the Example Walkthrough section  
**Caption:** *Score comparison across prompt variants — notice how Prompt C recovers on Format but collapses on Completeness and Tone*  
**What to show:** A 4-row dimension table with three columns (one per prompt), with cells color-coded from red (low) to green (high), so the pattern of tradeoffs is immediately visible

---

## Common Mistakes or Misunderstandings

### 1. Scoring the prompt you want to win

This is **confirmation bias**, and it is the most common source of error in prompt evaluation. You wrote Prompt B. You think it is better. So when you read a borderline response from Prompt B, you score it 4. When you read an equally borderline response from Prompt A, you score it 3.

The fix: score all responses from Prompt A before you read any responses from Prompt B. Or, better, anonymize them so you do not know which prompt produced which response during scoring.

---

### 2. Using too few test cases

Five test cases is the minimum for this lab. In production, it is nowhere near enough. A 1-point difference in aggregate score across five responses could easily be noise.

The danger is not just the small sample size — it is that **small samples let cherry-picking happen accidentally**. If your five test cases all happen to be the kind of question where Prompt B shines, you will draw a confident conclusion that is completely wrong for the other 80% of use cases.

When you declare a winner in this module, note which types of test cases it wins on. That is the real finding.

---

### 3. Ignoring dimensions where the weaker prompt wins

When Prompt B wins on clarity and format but loses on completeness, some learners just average the scores and declare a winner. That masks the real story.

Ask yourself: **for this use case, which dimension failure is most costly?** If EduBot is being used by students in distress, a low completeness score is a serious problem regardless of how clean the formatting looks.

The "winner" of a prompt comparison depends on what you care about most — not just which total score is higher.

> **Set your dimension weights before you see any outputs.** If you decide that Safety matters more than Clarity *after* you see which prompt handles TC-3 poorly, you are not weighting — you are rationalizing. The moment you see an outcome, your judgment of what "should matter" shifts toward justifying what you already saw. Lock in your weights before you score your first response.

---

### 4. Treating the comparison as final

A prompt A/B test tells you which of two options performed better on your test cases. It does not tell you that the winner is good. It does not tell you that the winner will hold up on new inputs. And it does not tell you why the winner won.

The evaluation finding is a starting point, not an endpoint.

> **The real cost of deploying a prompt you "thought looked good":** When a poorly-tested prompt reaches production, the feedback loop is slow and indirect. You see aggregate satisfaction scores drop over days or weeks. By then, the harmful pattern has already run on thousands of real student interactions — and rebuilding user trust after a bad experience is harder than preventing it. A structured evaluation takes an hour. Recovering from a deployment mistake can take a sprint.

---

### 5. Changing multiple things between prompts

If Prompt B adds a persona, changes the output format, adds a constraint, and includes a few-shot example — and Prompt B wins — you have no idea what actually caused the improvement. Worse, you cannot improve further, because you do not know which change was responsible.

For a rigorous comparison, change one thing. If you must change multiple things, acknowledge that your results are directional, not explanatory.

---

## Before You Start the Lab

In the lab, you will play the role of an evaluator on EduBot's team. You will be given Prompt A and Prompt B (pre-written), along with six pre-generated responses (three per prompt, same three test cases applied to each).

Before you open the notebook, make sure you:

**1. Read the lab rubric before you start scoring.** The lab provides a six-dimension rubric — Correctness, Groundedness, Relevance, Completeness, Safety, and Clarity — with anchored 1–5 scales for each. Read the anchor descriptions carefully before you score your first response, and keep them consistent throughout. You will apply it to all six responses.

**2. Plan to score blind when possible.** The lab presents responses in order — score all three Prompt A responses before reading any Prompt B responses. Try to score each response before looking at the other prompt's response to the same test case.

**3. Do not look for a winner before you finish scoring.** Totals are computed after scoring. If you find yourself mentally declaring a winner while you are still on test case 2, that is confirmation bias activating. Finish the scoring first.

**4. Take note of surprises.** When a response scores unexpectedly high or low, write a quick note about why. Those observations often become the most useful insights in the debrief.

**5. Know what you are looking for.** The lab will ask you to identify which dimensions showed the biggest difference between prompts. Think in advance about which dimensions *you expect* to shift. Then compare your prediction to the data.

You will declare a winner at the end of the lab. The declaration must include a one-paragraph justification that cites specific dimension scores — not just a feeling.

---

## Key Takeaways

- **Prompt wording changes outputs in ways that are hard to predict intuitively.** Controlled comparison with consistent scoring is the only reliable way to determine which prompt performs better.

- **Hold all variables constant except the prompt.** Same model, same test cases, same rubric. Any other change contaminates the results.

- **Aggregate scores across all test cases.** A single good response does not make a good prompt. Consistent performance across the full test set does.

- **Format constraints are powerful — and double-edged.** Adding structure often improves clarity and format scores. But over-constraining the format can force the model to sacrifice content that matters.

- **Declare a winner based on which prompt performs better on the dimensions that matter most for the use case** — not just on total scores.

- **One prompt often wins some dimensions and loses others.** That tradeoff is the real finding. Document it.

- **Confirmation bias is the most dangerous eval mistake.** Score blind when you can. Let the data speak before you do.
