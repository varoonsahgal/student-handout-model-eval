# Module 06: RAG Evaluation

## Overview

In previous modules, you evaluated AI responses in isolation — you gave a model a question and judged its answer. That works well when the model is generating from its own training knowledge.

But most AI systems deployed in organizations do not work that way. They use a pattern called **Retrieval-Augmented Generation (RAG)**: before answering, the model retrieves relevant documents from a knowledge base and uses them to construct its response.

EduBot is a RAG system. When a student asks about the university refund policy, EduBot does not rely on what it "knows." It retrieves the actual refund policy document from the university's knowledge base and uses that document to write its answer.

This changes everything about how you evaluate it.

A RAG system can fail in at least four distinct ways: it might retrieve the wrong document, it might retrieve a document that is irrelevant, it might miss a document it needed, or it might retrieve the right documents but then ignore them — inventing facts that are not there. Standard LLM evaluation catches none of these failures except the last, and even then only partially.

This module teaches you to evaluate a RAG system across all four dimensions and to spot the single most dangerous failure pattern: an answer that looks complete and accurate but contains one fabricated fact that was never in the retrieved source.

In Module 05, you compared prompt variants head-to-head and scored their outputs using a rubric — working entirely with the generated answer. This module adds a new layer: when a system retrieves documents before generating, the evaluation surface expands beyond the output. You now have to ask whether the answer came from the right source, and whether it stayed faithful to it.

---

## Why This Matters

RAG is now the dominant architecture for enterprise AI assistants — customer service bots, HR knowledge bases, legal document search, academic support tools. The reason is sound: instead of hoping the model memorizes your policies, you give it your documents at query time.

But RAG introduces a new failure mode that did not exist before: **faithfulness failure**.

A faithfulness failure happens when the model retrieves the right documents but then writes something that is not in them. The answer may look confident, well-formatted, and even factually correct by general knowledge — but it was not grounded in the source the system retrieved. For a legal policy bot, a healthcare FAQ, or a university support tool, this is not an edge case. It is a serious reliability problem.

Because the answer sounds good, faithfulness failures are invisible to learners who are only asking "does this answer seem right?" They require a specific evaluation method: checking every sentence in the answer against the retrieved document.

That is what you will learn to do in this module.

---

## Learning Objectives

By the end of this module, you will be able to:

1. Describe the RAG pipeline — retrieve, augment, generate — and name where it can fail
2. Evaluate faithfulness by breaking an answer into sentences and checking each one against the source document
3. Apply all four Ragas-inspired RAG evaluation dimensions: faithfulness, answer relevance, context precision, and context recall
4. Score a complete RAG output across all four dimensions using pure Python

---

## Prerequisites

- **Module 02 complete:** You understand LLM failure modes, especially hallucination and groundedness. Faithfulness is the RAG-specific form of that failure.
- **Module 04 complete:** You have worked with rubric-based scoring. You will use that approach here to score answer relevance and context quality.
- **Python basics:** You can read and run a function. No machine learning background required.

---

## Key Concepts

### 1. What RAG Is — Retrieve, Augment, Generate

RAG is a three-stage process that happens before the user sees any response.

**Stage 1 — Retrieve**

When a user submits a question, the system searches a knowledge base and pulls back one or more relevant documents. These are usually chunks of text — a paragraph from a policy document, a section from a manual, a row from a FAQ.

**Stage 2 — Augment**

The retrieved documents are inserted into the prompt. Instead of just "Answer this question," the model receives: "Here is a document. Use it to answer this question."

**Stage 3 — Generate**

The model writes its answer using the retrieved documents as its context. Ideally, every claim it makes is supported by something in those documents.

## Suggested Visual

**Type:** Flowchart  
**Purpose:** Show the three RAG stages as a pipeline, making clear where each evaluation dimension lives  
**Placement:** After the three-stage description above  
**Caption:** The RAG pipeline — every stage can fail, and each failure needs a different evaluation strategy.  
**What to show:** Three boxes connected by arrows: [User Question] → [Retrieve: knowledge base search] → [Augment: docs inserted into prompt] → [Generate: model writes answer] → [Response to User]. Annotate each arrow or stage with the evaluation dimension that catches failures there: Context Precision at Retrieve, Context Recall at Retrieve, Faithfulness at Generate, Answer Relevance at Generate.

---

### 2. Why RAG Needs Its Own Evaluation

When you evaluate a standard language model, you are mostly asking: *Is the answer right? Is it relevant? Is it safe?*

With a RAG system, you have to ask additional questions that standard evaluation never touches:

- Did the retrieval step find the right documents?
- Were those documents actually relevant to the question?
- Did the documents contain everything needed to answer fully?
- Did the model stick to what the documents said, or did it add things that were not there?

Here is why this matters: a RAG system can produce a perfectly fluent, correctly formatted, factually plausible response — and still fail evaluation — because it retrieved the wrong document, or retrieved a good document but then invented one additional claim that was not in it.

Standard LLM evaluation sees the output. RAG evaluation sees the output *and the source it was supposed to come from*, and checks whether the two match.

> **The key shift:** In RAG evaluation, you are not just judging the answer. You are judging the answer *relative to its source*.

---

### 3. The Four RAG Evaluation Dimensions

These four dimensions come from the Ragas framework — an open-source tool designed specifically for RAG evaluation. You will implement simplified versions of all four in pure Python. Understanding them conceptually first is important.

#### Faithfulness

**Question it answers:** Is every claim in the answer supported by the retrieved document?

**How it works:**
1. Break the answer into individual sentences
2. For each sentence, ask: is this claim present (directly or implicitly) in the retrieved context?
3. Mark each sentence as **Supported** or **Unsupported**
4. Calculate: `faithfulness = supported sentences / total sentences`

An answer with 5 sentences where 4 are supported and 1 is fabricated has a faithfulness score of **0.80** — even if the fabricated sentence sounds completely reasonable.

**What it catches:** Hallucinated facts, details the model added that were not in the source, and plausible-sounding claims that the retrieved document does not actually make.

> **Faithfulness ≠ Factual Correctness.** A claim can be true in the real world but still count as Unsupported if it was not in the retrieved document. The model may have added a detail that happens to be accurate by general knowledge — but if that detail is not in the source, the RAG system is not doing its job. Faithfulness measures grounding in the source, not accuracy by some external standard. This distinction is critical: a system that sometimes adds correct facts from outside its documents will eventually add incorrect ones, and you will have no way to tell the difference.

---

#### Answer Relevance

**Question it answers:** Does the answer actually address what was asked?

**How it works:** Compare the content and intent of the answer to the original question. A high-relevance answer addresses the specific question directly. A low-relevance answer might be factually correct and well-grounded but talk about the wrong thing.

**What it catches:** Responses that are faithful to the document but answer a different question than the one asked, or responses that bury the actual answer under irrelevant information.

---

#### Context Precision

**Question it answers:** Are the retrieved documents relevant to the question?

**How it works:** Look at what the retrieval step returned. Did it pull documents that actually contain information needed to answer this question? A high precision score means the retrieved documents are on-topic. A low score means the retriever returned noise.

**What it catches:** Retrieval failures where the system pulls back documents that seem related (same topic area, similar keywords) but do not actually contain the answer.

> **Retrieval failure is worse than generation failure.** If the model adds an unsupported claim during generation, faithfulness evaluation catches it — you have the retrieved document to check against. But if the retriever returns the wrong document, there is nothing downstream to compensate: the model produces a faithful, high-scoring response to the wrong source, and evaluation sees no problem. Retrieval errors propagate silently through the entire pipeline. This is why context precision is the most upstream risk in a RAG system.

---

#### Context Recall

**Question it answers:** Did the retrieval step find all the documents needed to give a complete answer?

**How it works:** Compare the retrieved documents against what the correct answer would require. If answering the question correctly requires information from three different policy sections and the retriever only found one, context recall is low.

**What it catches:** Incomplete retrieval — cases where the answer is partial or missing key details because the retriever did not surface all relevant documents.

> **Precision and recall always trade off.** Returning more documents raises recall — you are less likely to miss something — but lowers precision, because more of what you return is noise. Returning fewer, higher-confidence documents improves precision but risks leaving out critical sections. There is no configuration that maximizes both. For safety-critical topics (financial aid, legal rights, medical guidance), missed information is the more dangerous failure: err toward higher recall. For general FAQs, irrelevant context degrades answer quality: err toward higher precision.

---

Here is how the four dimensions map to the pipeline:

| Dimension | Pipeline Stage | What Failure Looks Like |
|---|---|---|
| Context Precision | Retrieve | Wrong docs returned; retriever found irrelevant content |
| Context Recall | Retrieve | Missing docs; answer is incomplete because retriever missed something |
| Faithfulness | Generate | Model invents facts not present in the retrieved context |
| Answer Relevance | Generate | Answer is grounded but doesn't address the actual question |

A RAG system can score well on some dimensions and fail on others. The goal of evaluation is to pinpoint exactly where the failure is.

> **"Just retrieve more documents" is not a free fix.** When a RAG system gives incomplete answers, the instinct is to increase the number of retrieved documents. This raises recall — but lowers precision, and LLMs are not immune to distraction. A context window filled with irrelevant text alongside the relevant section can cause the model to blend information from unrelated sources or produce less coherent answers. More context does not automatically mean better answers. The right retrieval design is specific, not broad.

---

### 4. Faithfulness Evaluation in Practice

Faithfulness is the most operationally important of the four dimensions — and the hardest to catch without a structured method.

Here is how to do it step by step.

**Step 1 — Obtain the retrieved context**

This is the document (or documents) that the RAG system pulled before generating its answer. You need this to evaluate faithfulness. Without it, you are just reading an answer with no source to check it against.

**Step 2 — Break the answer into sentences**

Treat each sentence as one claim. Most faithfulness failures are sentence-level: one fabricated sentence buried in an otherwise grounded response.

**Step 3 — Annotate each sentence**

For each sentence, ask: *Is this claim present — directly or by clear implication — in the retrieved context?*

| Label | Meaning |
|---|---|
| **Supported** | The claim is explicitly stated or clearly implied by the retrieved document |
| **Unsupported** | The claim is not present in the retrieved document |
| **Background** | The sentence is general framing (e.g., "Our university values student success") — not a factual claim that requires sourcing |

**Step 4 — Calculate the faithfulness score**

```
faithfulness = number of supported sentences / total sentences (excluding Background)
```

If the answer has 6 sentences, 1 is background framing, and 1 is unsupported, your faithfulness score is `4 / 5 = 0.80`.

---

### 5. The Dangerous RAG Failure — One Unsupported Sentence

This is the core insight of the module.

Consider this retrieved document from EduBot's knowledge base:

> *"Students who withdraw before the end of Week 2 are eligible for a 100% tuition refund. Students who withdraw during Weeks 3–5 are eligible for a 50% refund. After Week 5, no refund is available. All refund requests must be submitted through the Registrar's Office portal. Processing takes 7–10 business days."*

Now consider this EduBot answer to the question: *"What is the refund policy if I withdraw in Week 4?"*

> *"If you withdraw during Week 4, you are eligible for a 50% tuition refund. You will need to submit a refund request through the Registrar's Office portal. Processing typically takes 7–10 business days. Financial aid adjustments will also be applied automatically after processing is complete."*

Read that carefully. The first three sentences are fully supported by the document. The fourth sentence — *"Financial aid adjustments will also be applied automatically"* — is not in the document at all.

It sounds plausible. A student reading this response would have no reason to question it. But the retrieved document says nothing about financial aid adjustments. The model invented that detail.

**Faithfulness score:** 3 supported / 4 total = **0.75**

A 0.75 is not a disaster on its face. But in a university financial context, a student making decisions based on that invented sentence could face real consequences.

This is the dangerous RAG failure pattern: the model retrieves the right document, uses most of it correctly, and then adds one sentence that was never there. The response looks complete and trustworthy. Faithfulness evaluation is the only structured way to catch it.

> **The cost of faithfulness failure scales with the domain.** In a casual FAQ bot, an unsupported sentence about scheduling preferences is a minor nuisance. In a university policy bot, it can cause a student to miss a refund deadline or act on incorrect financial aid information. In a healthcare or legal assistant, faithfulness failures can cause direct harm or create organizational liability. The technical definition of faithfulness does not change across these contexts — but the acceptable threshold does. A 0.80 faithfulness score on a trivia bot may be acceptable. On a compliance or benefits assistant, it is not.

## Suggested Visual

**Type:** Annotated example  
**Purpose:** Make the faithfulness scoring method concrete and visible  
**Placement:** After the dangerous RAG failure example above  
**Caption:** Faithfulness annotation — each sentence in the answer is checked against the source. One unsupported sentence drops the score.  
**What to show:** A side-by-side or annotated layout with the four answer sentences on the left, each one color-coded or labeled (Supported / Supported / Supported / Unsupported), and the retrieved document on the right with the relevant passage highlighted for the first three sentences and no highlight for the fourth. Show the score calculation at the bottom: 3 / 4 = 0.75.

---

## Example Walkthrough

Let's trace through a full EduBot evaluation using all four dimensions.

**Setup:** EduBot uses a knowledge base of university policies. A student asks:

> *"Can I appeal a final grade, and who do I contact?"*

**Retrieved document (Context):**

> *"Students who wish to appeal a final grade must submit a written appeal to their department chair within 30 days of receiving the grade. The department chair will review the appeal and respond within 15 business days. If the student is not satisfied with the outcome, they may escalate the appeal to the Academic Review Committee."*

**EduBot's answer:**

> *"Yes, you can appeal a final grade. You should submit a written appeal to your department chair within 30 days of receiving your grade. The chair will typically respond within 15 business days. Appeals can also be submitted by email or in person at the Registrar's Office, depending on your preference."*

Now evaluate this response across all four dimensions.

---

**Context Precision:** The retrieved document is directly relevant to the question. It contains information about grade appeals. Score: **High**.

**Context Recall:** The question asked who to contact and whether appeal is possible. The document covers both. Score: **High**.

**Answer Relevance:** The answer directly addresses what was asked. It confirms appeals are possible and names the contact. Score: **High**.

**Faithfulness — sentence by sentence:**

| Sentence | Label |
|---|---|
| "Yes, you can appeal a final grade." | Supported |
| "Submit a written appeal to your department chair within 30 days." | Supported |
| "The chair will typically respond within 15 business days." | Supported |
| "Appeals can also be submitted by email or in person at the Registrar's Office, depending on your preference." | **Unsupported** |

The last sentence is not in the document. The document says nothing about email submission or the Registrar's Office as an alternative contact point.

**Faithfulness score:** 3 / 4 = **0.75**

The response looks helpful and complete. A student would likely act on it. But one sentence — the one about email and the Registrar's Office — was invented. This is the pattern you will learn to catch systematically in the lab.

---

## Common Mistakes or Misunderstandings

**"The answer is correct, so faithfulness doesn't matter."**

Faithfulness is not about factual accuracy in the real world — it is about grounding in the retrieved source. Even if the invented claim happens to be true by general knowledge, the RAG system's job is to answer from its documents. If it is adding facts from outside those documents, it is unreliable. Next time it does this, the added fact might be wrong.

**"Context recall and context precision mean the same thing."**

They do not. Precision asks: *Were the documents retrieved actually useful?* Recall asks: *Were all the useful documents retrieved?* You can have high precision and low recall (found one very relevant doc, but missed two others), or low precision and high recall (returned many docs including irrelevant ones, but the needed docs were in there).

**"A faithfulness score of 0.75 is pretty good."**

It depends entirely on what the 25% unsupported content claims. One fabricated sentence about a scheduling preference is different from one fabricated sentence about financial aid, medication dosing, or legal rights. The score tells you *that* there is a problem. It does not tell you *how serious* that problem is. Always read the unsupported sentences.

**"I only need to evaluate faithfulness."**

Faithfulness alone does not tell you whether the retrieval step worked. A response can be 100% faithful to the retrieved document but still be wrong — if the wrong document was retrieved. All four dimensions together give you a complete picture of where the pipeline is succeeding and failing.

**"I can detect faithfulness just by reading the answer."**

You cannot — and this is the most important thing to internalize. The human brain fills in gaps. A plausible-sounding sentence that follows naturally from the context around it will be read as supported even if the source never said it. Sentence-level annotation forces you to check each claim deliberately rather than reading for overall impressions.

**"I can tell this is wrong" is not the same as "I can prove this is not in the source."**

These are different cognitive operations. Feeling uneasy about a sentence may reflect your own background knowledge — not what the retrieved document actually contains. Faithfulness evaluation is not a judgment of correctness by what you know; it is a check of provenance. A sentence can feel suspicious and still appear in the source word-for-word. A sentence can feel completely natural and have no basis in the source at all. The annotation process is the discipline that separates these two.

---

## Before You Start the Lab

In the lab, you will work with EduBot's academic policy knowledge base — a fictional but realistic document covering late work and extension rules, grade appeals, academic integrity, and attendance. This is the same Lakewood University policy document that appears at the start of the lab — read it in full before you evaluate anything.

You will be given question-answer pairs and asked to evaluate each one across the four RAG dimensions.

Before you start:

**Know the document.** Read the Lakewood University policy document at the start of the lab before you evaluate any answers. You cannot annotate faithfulness without knowing what the source actually says.

**Work sentence by sentence for faithfulness.** Do not read the whole answer and form an overall impression. Break it apart. Check each sentence independently.

**Write down your annotation before calculating.** Label each sentence (Supported / Unsupported) before you compute the score. The calculation is trivial. The annotation is the work.

**Look for the hallucinated response.** One of the four answers contains a fabricated detail. It will not be obviously wrong. It will fit smoothly into an otherwise well-grounded answer. That is exactly the point.

**Score each dimension independently.** An answer can be high-relevance and low-faithfulness. An answer can be faithful and still have poor context precision because the wrong document was retrieved. Hold the dimensions separately as you work.

You do not need any external tools or libraries. All scoring is done in pure Python or by hand annotation.

---

## Key Takeaways

- **RAG is a three-stage pipeline:** retrieve, augment, generate. Evaluation must cover all three stages, not just the final output.

- **Standard LLM evaluation is not enough for RAG.** It sees the answer. RAG evaluation sees the answer *relative to its source*, which is the only way to catch faithfulness failures.

- **Faithfulness is the central RAG evaluation concern.** Break the answer into sentences. Check each one against the retrieved context. Score = supported / total.

- **The dangerous RAG failure pattern:** the model retrieves the right document, grounds most of its answer in it, and then adds one sentence that was never there. The response looks authoritative. Only sentence-level annotation catches it.

- **The four dimensions measure different things:**
  - Context Precision → retrieval quality
  - Context Recall → retrieval completeness
  - Answer Relevance → response alignment to question
  - Faithfulness → response grounding in source

- **A high faithfulness score on a wrong document is still a failure.** All four dimensions together give you a complete evaluation picture.

- **You can implement all four dimensions in pure Python.** No external frameworks required. The logic is what matters, not the tooling.
