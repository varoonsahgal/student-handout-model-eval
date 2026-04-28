# Module 01: AI Fundamentals for Evaluation

## Overview

Before you can evaluate a large language model, you need to understand what "evaluation" actually means — and why it is so easy to get wrong.

This module builds the foundation. You will learn the four core metrics that underpin almost all classification evaluation: **accuracy**, **precision**, **recall**, and **F1**. You will compute them from scratch, using only Python and your own reasoning. No libraries, no shortcuts.

By the end of this module you will have experienced the most important "aha moment" in the entire course: **a model that scores 95% accuracy but is completely useless**. Once you feel that, the rest of the course will make a lot more sense.

Everything you build here carries forward. When you later evaluate EduBot — the AI-powered student support assistant at the center of this course — you will reach for these exact concepts.

---

## Why This Matters

Imagine you are about to launch EduBot. Students will rely on it for academic support. Your team trains a classifier to flag "urgent" student requests — the ones that need an immediate human response.

You run the model. It scores **95% accuracy**. The team celebrates.

Then, three weeks after launch, you discover it has **never flagged a single urgent case**. Students in crisis were silently ignored. The model was technically 95% accurate — because 95% of requests genuinely were not urgent, and the model just always predicted "not urgent."

This is the **accuracy paradox**, and it happens in real AI projects every day.

The lesson: **accuracy is just one metric, and in most real-world problems it is the wrong one to optimize**. Choosing the right metric is not a technical detail — it is a judgment call with real consequences.

This module teaches you to make that judgment.

---

## Learning Objectives

By the end of this module, you will be able to:

1. Define accuracy, precision, recall, and F1 in plain English — no formulas memorized under pressure
2. Build a confusion matrix from raw predictions and compute all four metrics by hand
3. Explain why accuracy alone is a misleading metric on imbalanced data
4. Choose the right metric for a given use case, and defend that choice
5. Articulate why these label-based metrics break down when evaluating LLMs

---

## Prerequisites

- You can read and run Python code in a Jupyter Notebook
- You can modify variables and re-run cells
- You do not need any machine learning background — this module assumes none

---

## Key Concepts

### 1. The Evaluation Problem

Any AI model produces outputs. The question is: **are those outputs good?**

For a traditional classifier — a model that puts inputs into categories — we have ground truth. We know what the right answer was. We can count how many times the model got it right and how many times it got it wrong.

But counting alone is not enough. *How* a model is wrong matters just as much as *how often* it is wrong.

Consider EduBot's urgent-flagging classifier:
- **Getting it wrong by missing an urgent case** → a student in crisis goes unanswered
- **Getting it wrong by over-flagging a routine case** → a human support agent wastes time

These two kinds of errors have very different costs. Evaluation metrics let you measure each type separately and make an informed decision.

---

### 2. The Confusion Matrix

The confusion matrix is the foundation of everything in this module. It captures all four possible outcomes when a binary classifier makes a prediction.

Suppose EduBot classifies each incoming student message as either **Urgent** (positive) or **Not Urgent** (negative). For each message, there are four possible outcomes:

| | **Model says: Urgent** | **Model says: Not Urgent** |
|---|---|---|
| **Actually Urgent** | True Positive (TP) | False Negative (FN) |
| **Actually Not Urgent** | False Positive (FP) | True Negative (TN) |

**Breaking it down:**

- **True Positive (TP):** The message was urgent, and the model correctly flagged it. 
- **True Negative (TN):** The message was not urgent, and the model correctly left it alone. 
- **False Positive (FP):** The message was not urgent, but the model flagged it anyway. A false alarm.
- **False Negative (FN):** The message was urgent, but the model missed it. The most dangerous error in this scenario.

> **Intuition check:** The word "False" means the model was wrong. The word "Positive" or "Negative" tells you what the model *predicted*. A False Negative = the model said Negative (not urgent), but it was wrong.

---

### 3. Accuracy

$$\text{Accuracy} = \frac{TP + TN}{TP + TN + FP + FN}$$

**Plain English:** Out of all predictions the model made, what fraction were correct?

Accuracy is intuitive and easy to explain. If your model is 90% accurate, it got 9 out of 10 predictions right. It sounds great.

The problem: accuracy does not care *which* predictions were wrong. It treats every error as equally bad. In reality, a missed urgent case (FN) is far more damaging than a false alarm (FP) — and accuracy cannot tell the difference.

**When accuracy is fine to use:** Class balance is roughly equal and the cost of each error type is similar (for example, classifying images of cats vs. dogs).

**When accuracy misleads you:** One class is much more common than the other, or the cost of one error type is much higher than the other. This is the situation EduBot faces.

---

### 4. Precision

$$\text{Precision} = \frac{TP}{TP + FP}$$

**Plain English:** When the model says "Urgent," how often is it actually right?

Precision measures the quality of positive predictions. A high-precision model does not raise many false alarms. When it flags something, you can trust it.

**When precision matters most:** False alarms are expensive. Example: a spam filter that incorrectly marks real emails as spam. Every false positive has a cost (deleted legitimate email), so you want the model to be conservative — only flag something when it is very confident.

> **Precision vs. Recall in one line:** Precision protects you from false alarms. Recall protects you from missed disasters. In most high-stakes systems, missed disasters are more costly — which is why recall tends to dominate in safety-critical applications.

---

### 5. Recall

$$\text{Recall} = \frac{TP}{TP + FN}$$

**Plain English:** Out of all the truly urgent cases, how many did the model actually catch?

Recall measures coverage. A high-recall model does not miss many real positives. It casts a wide net.

**When recall matters most:** Missing a real case is catastrophic. Example: medical diagnosis for a serious condition, fraud detection, or — in our scenario — catching urgent student support requests. You would rather flag too many things and investigate than miss a real case entirely.

> **The precision-recall tension:** Improving recall usually hurts precision, and vice versa. If you lower the threshold for flagging "urgent," you catch more real urgent cases (better recall) but also trigger more false alarms (worse precision). This trade-off is fundamental, and there is no universally correct answer — it depends on what failure costs more.
>
> **The mechanism behind this tradeoff:** You control it by adjusting the model's confidence threshold — a number, not a formula. Lower the threshold → more things get flagged → recall goes up, precision goes down. This means the precision-recall tradeoff is ultimately a business decision about acceptable error rates, not a math problem. Someone with domain knowledge has to decide what the threshold should be, and own the consequences.

---

### 6. F1 Score

$$\text{F1} = 2 \cdot \frac{\text{Precision} \times \text{Recall}}{\text{Precision} + \text{Recall}}$$

**Plain English:** A single number that balances precision and recall.

The F1 score is the **harmonic mean** of precision and recall. Unlike a simple average, the harmonic mean penalizes extreme imbalance — if either precision or recall is very low, F1 will be low too, even if the other is high.

This makes F1 a useful summary metric when you care about both precision and recall and do not have a strong reason to favor one over the other.

**When to use F1:** When you need a single score to compare models and both false positives and false negatives matter, but you do not have a clear reason to weight one more heavily.

> **Why harmonic mean and not arithmetic mean?** If precision is 90% and recall is 10%, the arithmetic average is 50% — which sounds mediocre but usable. The harmonic mean gives 18% — correctly signaling that the model has a serious problem. F1 uses the harmonic mean precisely because it refuses to hide extreme imbalances. A model with one catastrophically low metric cannot disguise that behind a high score on the other.

**When not to use F1:** When the stakes for one error type are clearly higher. In that case, optimize directly for precision or recall — do not average them away.

---

### 7. Metric Selection by Use Case

There is no universal "right" metric. The right metric depends on what failure costs more.

| Scenario | Worst Error | Optimize For |
|---|---|---|
| Fraud detection | Missing fraud (FN) | Recall |
| Spam filter | Blocking real email (FP) | Precision |
| Medical screening | Missing disease (FN) | Recall |
| Content moderation | Removing legitimate content (FP) | Precision |
| EduBot urgent flagging | Missing an urgent request (FN) | Recall |

**Rule of thumb:** Ask yourself, *"Which is worse — a false alarm or a missed case?"* That answer tells you which metric to prioritize.

---

### 8. The Accuracy Paradox (The "Aha Moment")

Here is the scenario that will reframe how you think about model evaluation.

Suppose 950 out of 1,000 student messages in a given week are routine. Only 50 are genuinely urgent.

A lazy model learns one simple rule: **always predict "Not Urgent."**

Let us count the confusion matrix:
- TP = 0 (it never predicts "Urgent")
- TN = 950 (all routine messages correctly labeled "Not Urgent")
- FP = 0 (no false alarms)
- FN = 50 (every urgent case missed)

Now compute the metrics:

$$\text{Accuracy} = \frac{0 + 950}{0 + 950 + 0 + 50} = \frac{950}{1000} = 95\%$$

$$\text{Recall} = \frac{0}{0 + 50} = 0\%$$

**95% accuracy. 0% recall. The model is completely useless for its actual job.**

This is the accuracy paradox. It is not a hypothetical edge case — it is exactly what happens when you deploy a classifier on an imbalanced dataset and only monitor accuracy. The model "optimizes" itself to predict the majority class and scores great on the metric you chose, while catastrophically failing at the task you actually care about.

> **This is why metric selection is not optional.** It is one of the most consequential decisions in the entire evaluation process.

---

### 9. Bridge to LLMs

Everything so far assumed something that LLMs do not offer: **a single correct label**.

For EduBot's urgency classifier, every message has a ground-truth label — it either is or is not urgent, and we can count correct and incorrect predictions.

But what about this EduBot interaction:

> **Student:** "I'm really struggling with my thesis and I don't know what to do."  
> **EduBot:** "Thesis writing can be challenging! Here are three strategies that many students find helpful..."

Is that response good? Is it accurate? Does it have high recall?

These questions do not have clean answers. There is no single "correct" response. The output is a paragraph, not a label. The failure modes are different — hallucination, vagueness, missing the emotional subtext, providing outdated resources.

This is the fundamental challenge that the rest of this course addresses: **how do you evaluate something when there is no label to compare against?**

The metrics you learned today are not wasted — they will reappear in adapted forms throughout the course. But they are not sufficient. Module 02 will start building the tools you need for open-ended LLM evaluation.

> **What "adapted forms" looks like in practice:** When you evaluate retrieval-augmented systems later in this course, you will encounter metrics called "faithfulness" and "coverage" — which are precision and recall wearing different clothes. Faithfulness asks: of what the model stated, how much was actually grounded in the sources? Coverage asks: of what mattered in the sources, how much did the model use? The terminology changes. The underlying question — *which kind of error costs more here?* — never does.

---

## Example Walkthrough

Let us work through a concrete example. EduBot has flagged (or not flagged) five student messages this week. Here are the results:

| Message | Actual | EduBot Predicted |
|---|---|---|
| "Can you help me find the library hours?" | Not Urgent | Not Urgent |
| "I'm failing three classes and I'm scared I'll lose my scholarship" | Urgent | Not Urgent |
| "What's the format for citations in APA?" | Not Urgent | Urgent |
| "I haven't slept in four days and I can't cope anymore" | Urgent | Urgent |
| "When is the registration deadline?" | Not Urgent | Not Urgent |

**Step 1: Build the confusion matrix**

Go through each row and classify the outcome:

| Message | Outcome |
|---|---|
| Library hours | TN — Not Urgent, correctly left alone |
| Failing three classes | **FN — Urgent, but missed** |
| APA citation format | FP — Not Urgent, but falsely flagged |
| Can't cope anymore | TP — Urgent, correctly flagged |
| Registration deadline | TN — Not Urgent, correctly left alone |

So: **TP = 1, TN = 2, FP = 1, FN = 1**

**Step 2: Compute the metrics**

$$\text{Accuracy} = \frac{1 + 2}{1 + 2 + 1 + 1} = \frac{3}{5} = 60\%$$

$$\text{Precision} = \frac{1}{1 + 1} = \frac{1}{2} = 50\%$$

$$\text{Recall} = \frac{1}{1 + 1} = \frac{1}{2} = 50\%$$

$$\text{F1} = 2 \cdot \frac{0.5 \times 0.5}{0.5 + 0.5} = 2 \cdot \frac{0.25}{1.0} = 50\%$$

**Step 3: Interpret the results**

Accuracy is 60% — the model got three out of five right. But look more carefully:

- The model **missed one urgent case** (the student failing three classes and fearing scholarship loss). That is a FN — arguably the most serious error EduBot can make.
- The model **falsely flagged a routine citation question**. That sends a human support agent to investigate a non-urgent request.

With only five samples, these numbers will swing wildly in real data. But the exercise illustrates the process: **build the matrix, compute the metrics, then think about what the numbers actually mean for the application.**

In the notebook, you will do this with a larger dataset — and you will hit the accuracy paradox yourself.

---

## Common Mistakes and Misunderstandings

**"95% accuracy means the model is good."**  
Not necessarily. Always ask: what is the class distribution? If 95% of samples belong to one class, a model that predicts that class every time will score 95% accuracy while being completely useless. Check recall on the minority class.

**Confusing precision and recall.**  
Use this anchor: *Precision is about the predictions you make. Recall is about the reality you cover.*
- Precision: of what I predicted positive, how many were actually positive?
- Recall: of what was actually positive, how many did I predict?

A sharper image: a **sniper** maximizes precision — never fires unless certain. A **search-and-rescue team** maximizes recall — sweeps every area to ensure nothing is missed. Most real systems have to choose which role they are actually playing, because trying to be both usually means being neither.

**Thinking F1 is always the right aggregate metric.**  
F1 treats precision and recall as equally important. That is often not true. If missing a real case is far worse than a false alarm (medical diagnosis, fraud, urgent student crises), optimize for recall, not F1.

**Treating the confusion matrix as a 2×2 grid with no meaning.**  
Every cell has a real-world consequence. Before computing any metric, pause and ask: "What does a False Negative actually mean in this context? What does a False Positive mean?" This is the habit that separates good evaluators from people who just run numbers.

**Assuming these metrics transfer directly to LLMs.**  
They do not. LLMs produce free-form text, not class labels. The concepts carry forward — precision and recall will reappear in adapted forms — but you cannot simply plug an LLM's outputs into this framework. That is what Module 02 addresses.

---

## Before You Start the Lab

**What the lab asks you to do:**

In the lab (`labs/module-01-lab.md`), you will build your own Jupyter notebook using a 10-row fraud detection dataset. You will:

1. Label each prediction as TP, FP, TN, or FN row by row
2. Compute accuracy, precision, recall, and F1 using only basic Python arithmetic
3. Print and interpret the results — and defend your metric choice in writing
4. Work through the accuracy paradox: a 100-transaction dataset where accuracy = 95% and recall = 0%
5. Find and fix a bug in a fraud alert function that uses the wrong formula
6. Apply the same evaluation logic to EduBot's urgency classifier

The example notebook (`code/module-01-example.ipynb`) is a complete worked reference — it walks through the same fraud detection dataset with all steps finished and running. Use it to check your thinking after you attempt each task, or as a reference if you get stuck.

**What you should do before opening the notebook:**

- Re-read the confusion matrix section of this handout. Make sure you can classify a prediction as TP/FP/TN/FN without looking it up.
- Know the four formulas. You do not need to memorize them cold, but you should understand *why* each formula computes what it claims to compute.
- Come in with a question: *"For EduBot's urgent-flagging task, which metric do I actually care about most, and why?"* The lab will ask you to answer it.

**What you do not need:**

- Any installed libraries beyond standard Python
- Any prior ML experience
- To have computed these metrics before — that is exactly what you are about to do

**The goal of the lab is not to get correct answers.**  
The goal is to build physical intuition by computing the numbers yourself. When you later see these metrics in evaluation dashboards, scoring rubrics, and LLM benchmarks, you will know what they actually mean — because you computed them by hand.

---

## Key Takeaways

- **Accuracy measures overall correctness** — but it can be deeply misleading when classes are imbalanced or when one type of error costs more than another.
- **Precision measures confidence in positive predictions** — when the cost of false alarms is high, optimize for precision.
- **Recall measures coverage of real positive cases** — when the cost of missing a real case is high, optimize for recall.
- **F1 balances precision and recall** — useful for a single summary score, but only when both error types matter equally.
- **The accuracy paradox is real** — a model that always predicts the majority class can score 95% accuracy while achieving 0% recall on the class that actually matters.
- **Metric selection is a judgment call** — it depends on the application, the cost of each error type, and what failure means in your context.
- **In production, what you measure determines what your model optimizes for** — if your team monitors only accuracy, the model will silently succeed at hitting that number while failing at the actual task. The metric you choose is a contract with your model. Choose the wrong one and the model will find a way to honor it while doing nothing useful.
- **These metrics assume labels exist** — LLMs generate open-ended text, not class labels. The intuition you built here is foundational, but LLM evaluation requires a fundamentally different approach. Module 02 starts building that.
