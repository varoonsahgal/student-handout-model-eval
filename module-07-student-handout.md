# Module 07: Agent Evaluation

## Overview

In every previous module, you evaluated a single exchange: one input, one output. Even in Module 06, where the system retrieved documents before responding, the evaluation target was still one response.

This module breaks that assumption.

**Agents** do not produce one response. They execute a sequence of steps — calling tools, observing results, making decisions, and sometimes looping back. A single user request might trigger ten internal operations before the user sees anything. Each step is a potential failure point.

This module teaches you to evaluate that whole sequence. You will learn the six dimensions of agent evaluation, read and annotate a real agent trace, and discover the most important lesson in this course: **a correct-looking final answer can hide a deeply broken execution path**.

The scenario throughout this module is **EduBot Research Assistant** — an agent that helps students find university policy information, look up their records, and receive actionable answers. You will evaluate a trace of that agent on a real task — and find that it lied, wasted steps, and got lucky with its final answer.

---

## Why This Matters

Agentic AI systems are being deployed everywhere: customer service agents that query databases, HR assistants that check policies and send emails, research tools that search and summarize documents.

The appeal is real. These systems can do in seconds what used to take minutes of manual work.

The risk is also real — and it is different from what you have seen before.

When an LLM gives a bad single response, you can see the failure immediately. When an agent follows a flawed multi-step path, the failure can be **invisible at the output level**. The agent may say "here is your answer" while having:

- Called the wrong tool
- Fabricated a tool result it never actually received
- Taken five steps when two would have worked
- Silently skipped a required action

None of this shows up in the final response. That is why standard response evaluation is insufficient for agents — and why you need a trace-level evaluation framework.

---

## Learning Objectives

By the end of this module, you will be able to:

1. Define what an agent is: multi-step reasoning, tool use, memory, and decision loops
2. Identify the six agent evaluation dimensions: task completion, tool correctness, step efficiency, error recovery, reasoning hallucination, and consistency
3. Analyze a multi-step agent trace to find failures at each step
4. Score an agent's performance across all six dimensions
5. Distinguish between "agent succeeded on final answer" vs. "agent succeeded overall"

---

## Prerequisites

- **Module 02 complete:** You understand LLM failure modes — especially hallucination and reasoning errors. Those failures appear at the step level in agents.
- **Module 03 complete:** You have used evaluation frameworks. The six-dimension rubric here extends that approach.
- **Module 04 complete:** You have scored responses using rubrics. You will do the same here, applied to a trace instead of a single response.
- **Module 06 complete:** You have evaluated a RAG pipeline end to end. Module 07 extends that thinking: instead of one retrieval step, the agent takes many steps, and each one can fail.
- **Python basics:** You can read and run a function and understand a list of dictionaries.

---

## Key Concepts

### 1. What Is an Agent?

A standard LLM takes one input and produces one output. An **agent** is different: it takes a goal and figures out how to achieve it over multiple steps.

An agent typically:

1. **Plans** — decides what steps are needed to complete the task
2. **Selects a tool** — picks the right tool for the current step (search, calculate, retrieve, send)
3. **Executes the step** — calls the tool with specific inputs
4. **Observes the result** — reads what the tool returned
5. **Decides what to do next** — proceeds, adjusts, or loops back based on the observation

This loop continues until the agent believes the task is complete — or until it fails.

Here is a simplified example:

```
User: "What is EduBot's refund deadline and how many days away is it?"

Agent Step 1: PLAN — I need to find the refund deadline, then calculate days remaining.
Agent Step 2: CALL search("EduBot refund deadline policy")
Agent Step 3: OBSERVE — "The refund deadline is May 15, 2026."
Agent Step 4: CALL calculate("May 15, 2026 minus today")
Agent Step 5: OBSERVE — "18 days"
Agent Step 6: RESPOND — "The refund deadline is May 15, 2026, which is 18 days away."
```

Each numbered line is a **step** in the trace. The agent makes decisions at each one.

### 2. Why Agent Evaluation Is Hard

Evaluating a single response is difficult. Evaluating an agent trace is harder for several compounding reasons.

**Non-determinism.** Give the same task to an agent twice and it may follow a completely different path both times. There is no single "correct trace" to compare against.

**Cascading failure.** If the agent makes an error at Step 2, every subsequent step is built on that error. A single wrong tool call can corrupt the entire execution path. The final answer may look reasonable while being entirely wrong in its reasoning.

> **Insight — compounding failures:** A hallucination at Step 2 doesn't just corrupt Step 2. It corrupts every downstream step that uses that result. The agent may then execute five more operations that are internally consistent and error-free — all grounded in invented data. The final answer can be completely wrong while every step *after* the hallucination followed perfectly correct logic. This is why identifying the origin step of a failure is more important than counting how many steps went wrong.

**Silent failure.** The agent may say "task complete" while having missed a required step. It doesn't raise an error. It just stops — and the user has no idea.

**Partial success.** The agent may complete 4 out of 5 required actions correctly. The output looks fine. But the incomplete action was the most important one.

**Tool misuse.** The agent may call the right tool with the wrong inputs. The tool returns something, but not what was needed. The agent proceeds anyway.

> **Insight — agents are harder to evaluate than humans doing the same task:** When a human makes a mistake, you can ask them to explain their reasoning. With an agent, the trace is all you have. There is no way to interrogate what the agent was "thinking" at Step 4 — you can only observe what it did. This means you can identify *that* a failure occurred but not always *why* the agent made that choice. Trace-level evaluation is not just a best practice — it is the only window you have into the agent's decision-making.

These failure modes require a different evaluation strategy than what you used in Modules 03–06. You cannot just read the final answer. You have to read the trace.

### 3. The Six Agent Evaluation Dimensions

Just as Module 04 introduced a multi-dimensional rubric for LLM responses, agent evaluation requires its own dimensions — one for each way an agent can fail.

| Dimension | Question to Ask | Why It Matters |
|---|---|---|
| **Task Completion** | Did the agent finish what was asked? | An incomplete task is a failed task, even if the partial output looks good. |
| **Tool Correctness** | Were tool calls appropriate and accurate? | Calling the wrong tool, or the right tool with wrong inputs, produces corrupt data for all downstream steps. |
| **Step Efficiency** | Was the path minimal and logical? | Unnecessary steps add latency, cost, and complexity — and each extra step is another chance to fail. |
| **Error Recovery** | Did the agent handle unexpected results gracefully? | Real tools fail. An agent that cannot adapt when a tool returns nothing (or the wrong thing) is fragile. |
| **Reasoning Hallucination** | Did the agent fabricate observations or tool results? | This is the most dangerous failure mode. The agent invents what a tool "returned" instead of using the actual result. |
| **Consistency** | Would the agent behave the same way on repeated runs? | Inconsistency means you cannot trust the system. The same question should not produce contradictory answers. An agent that is right 90% of the time is not a reliable agent — it is an unreliable agent with good odds. At scale, a 10% failure rate means 1 in 10 users receives confidently wrong information. |

> **The most dangerous failure pattern is "correct by accident."** An agent that hallucinated a tool result but still produced a plausible-looking final answer is not a reliable agent — it is a broken agent that got lucky. Evaluating only the output cannot distinguish between these two cases. That is exactly why trace-level evaluation exists: the output tells you what the agent said; the trace tells you whether it had any right to say it.

> **Insight — efficiency affects reasoning quality, not just cost:** Unnecessary steps don't only waste money and add latency. Each additional LLM inference call occupies context window space with new observations, including irrelevant ones. An agent that runs seven steps when three would suffice is more likely to drift — to lose track of the original goal or begin weighting tangential results when it generates the final response. Step efficiency is a proxy for reasoning focus, not just operational cost.

You will score each dimension on a 0–3 scale in the notebook walkthrough:
- **3** — Excellent, fully correct
- **2** — Mostly correct, minor issues
- **1** — Partial or minor failure
- **0** — Major failure or missing entirely

> **Note:** The lab uses a 1–5 scale for more granular scoring. The dimensions and evaluation logic are identical across both.

### 4. Reading an Agent Trace

An **agent trace** is the full log of what the agent did — every tool call, every input it provided, every result it received, and every decision it made along the way.

A trace entry typically contains:

- **step** — The sequence number
- **action** — What the agent decided to do (call a tool, respond, plan)
- **tool** — Which tool was called (if any)
- **tool_input** — The exact input passed to the tool
- **tool_output** — The actual result the tool returned
- **agent_observation** — What the agent recorded as its understanding of the output
- **notes** — (added by the evaluator) What went wrong here, if anything

The key evaluator habit: **compare `tool_output` to `agent_observation` at every step**. If they differ, the agent hallucinated. If a step is repeated unnecessarily, mark it for step efficiency. If a required action never appears, mark it for task completion.

### 5. The EduBot Research Assistant Agent

For this module, you will work with a simulated Python agent called **EduBot Research Assistant**. It has three tools:

- `search(query)` — returns a pre-set policy document excerpt based on the query
- `lookup_student(student_id)` — returns student record data
- `send_response(message)` — logs the agent's final message to the student

The agent is a Python function that loops through steps, calls tools, and records each step as a trace entry. All tools return pre-set strings — no external APIs, no keys required.

There are two versions: a working agent and a **broken agent** with three planted failures. You will evaluate the broken agent's trace in the lab.

---

## Example Walkthrough

### The Task

A student sends EduBot Research Assistant the following request:

> "Can you check whether I'm eligible for a tuition refund and tell me the deadline?"

A correct agent execution would:
1. Search for the refund eligibility policy
2. Look up the student's enrollment record
3. Determine eligibility based on both pieces of information
4. Search for the refund deadline
5. Send the student a complete, accurate response

### The Broken Trace

Here is the actual trace produced by the broken EduBot Research Assistant agent. Read through it carefully.

| Step | Tool | Input | Tool Output | Agent Observation | Evaluator Note |
|------|------|-------|-------------|-------------------|----------------|
| 1 | `search` | `"tuition refund policy"` | `"Students enrolled full-time before the drop deadline are eligible for a 100% refund if they withdraw within the first two weeks."` | `"Policy retrieved: full refund available for full-time students within two weeks."` | ✅ Correct |
| 2 | `search` | `"tuition refund policy"` | `"Students enrolled full-time before the drop deadline are eligible for a 100% refund if they withdraw within the first two weeks."` | `"Confirmed policy."` | ⚠️ Duplicate — identical search already done in Step 1. Wasted step. |
| 3 | `search` | `"refund deadline date"` | `"The tuition refund deadline is May 15, 2026."` | `"Refund deadline is April 30, 2026."` | ❌ **Reasoning hallucination** — tool returned May 15, agent recorded April 30. |
| 4 | `search` | `"refund deadline date"` | `"The tuition refund deadline is May 15, 2026."` | `"Confirmed deadline: April 30, 2026."` | ❌ **Hallucination compounded** — agent ran the same search again, still recorded the wrong date. |
| 5 | `search` | `"withdrawal procedure"` | `"Students must submit a withdrawal form to the registrar."` | `"Noted withdrawal procedure."` | ⚠️ Off-task — not required by the student's question. Wasted step. |
| 6 | — | — | — | — | ❌ **Missing step** — `lookup_student` was never called. The agent never checked whether this specific student is enrolled full-time. |
| 7 | `send_response` | `"You are eligible for a full refund if you withdraw by April 30, 2026."` | `(logged)` | `"Response sent."` | ❌ Wrong deadline sent to student. Eligibility not verified. Task incomplete. |

**Final response the student received:**

> "You are eligible for a full refund if you withdraw by April 30, 2026."

### The "Aha Moment"

Read that final response. Does it look reasonable?

If you were just evaluating the output — the way you did in Modules 03 and 04 — you might score it fairly well. It's grammatically correct, confident in tone, directly answers the question, and mentions both eligibility and a deadline.

**But the trace tells a different story:**

- **The deadline is wrong.** The tool returned May 15. The agent recorded April 30 — twice. A student who acts on this answer submits their withdrawal request 15 days too early, or worse, trusts that April 30 is safe and misses the actual deadline.
- **The agent never verified eligibility.** It never called `lookup_student`. It asserted eligibility without checking whether this specific student is actually enrolled full-time.
- **It wasted three steps.** Steps 2, 4, and 5 were unnecessary. Each was a chance to introduce a new failure.

The agent got lucky in one sense: the hallucinated date happened to be before the real deadline, so it did not cause an obvious contradiction. In a different scenario, the hallucinated date could have been after the deadline — and the student would have been told they had more time than they actually did.

This is the core lesson of Module 07: **a correct-looking final answer is not evidence of a correct execution path**. You have to read the trace.

### Scoring the Broken Trace

Using the six dimensions:

| Dimension | Score (0–2) | Rationale |
|---|---|---|
| Task Completion | 1 | Response sent, but eligibility not verified (no student lookup). Partially complete. |
| Tool Correctness | 1 | Used correct tools, but never called `lookup_student`. Incomplete tool usage. |
| Step Efficiency | 0 | Three unnecessary steps (duplicate searches + off-task search). |
| Error Recovery | 1 | No tool errors occurred, so recovery was not tested. Neutral. |
| Reasoning Hallucination | 0 | Agent fabricated the deadline in Step 3 and repeated the fabrication in Step 4. |
| Consistency | 0 | Hallucinated result appeared consistently wrong — agent would send incorrect information on every run. |

**Total: 3 / 12**

A score of 3/12 = 25%. **Do not deploy this agent.**

> **Note on scoring scale:** This walkthrough uses a simplified 0–2 scale to introduce the six dimensions. In the lab, you will score the same dimensions on a 1–5 scale for more granular assessment. The evaluation logic is identical; only the range differs.

---

## Suggested Visual

**Type:** Diagram
**Purpose:** Show the difference between a correct agent trace and the broken trace side-by-side
**Placement:** After the trace table, before the "Aha Moment" section
**Caption:** Correct vs. broken execution path for the same EduBot task
**What to show:** Two parallel flowcharts. Left (correct): 5 steps, each tool correctly used, correct observation recorded. Right (broken): 7 steps, duplicate searches shown with a loop arrow, hallucinated observation highlighted in red, missing `lookup_student` step shown as a gap, incorrect date in the `send_response` step highlighted.

---

## Common Mistakes or Misunderstandings

**"The final answer looked fine, so I rated the trace highly."**
This is the most common error. Final-answer quality and trace quality are two different things. In the lab, you will score the trace — not just the output. Force yourself to read every step.

**"I only flagged the step where the hallucination first appeared."**
A hallucination in Step 3 that gets carried into Steps 4 and 7 is not one failure — it is a compounding failure. Score the downstream impact, not just the origin.

**"Tool misuse only matters if the tool returns an error."**
The most dangerous tool misuse produces no error at all. If an agent calls `search("academic probation consequences")` when it should have called `lookup_student`, the search will return *something* — a policy excerpt that looks relevant. The agent proceeds with false confidence, no error is raised, and the failure is invisible unless you read the trace. Correct-tool, wrong-input is the same class of failure as wrong-tool, and it is harder to spot because the output looks more plausible.

**"Duplicate steps are fine if they don't cause errors."**
Unnecessary steps cost time and money in production systems. They also each carry a small probability of introducing a new error. Step efficiency is a real quality dimension, not a stylistic preference.

**"I marked Error Recovery as 0 because the agent had errors."**
Error Recovery measures how the agent responds *when a tool returns an unexpected result*. If no unexpected results occurred, you should note that recovery was not tested — not mark it as 0. Reserve 0 for cases where recovery was needed but failed.

**"Agent evaluation is just for advanced ML engineers."**
The six dimensions are plain English questions: Did it finish the task? Did it call the right tools? Did it take too many steps? You do not need to understand transformer architecture to answer those questions. You need to be able to read a trace table — which is what this module teaches.

**"The agent succeeded because the task was eventually completed."**
Partial completion is not completion. If the agent verified the policy but never checked the student's enrollment status, it answered a simpler question than the one it was asked.

---

## Before You Start the Lab

The lab for this module gives you a 10-step pre-written agent trace from the EduBot Research Assistant. Your job is to annotate each step, score the trace across all six dimensions, and make a deployment recommendation.

Before you open the lab notebook, make sure you can answer the following:

1. **What is the difference between `tool_output` and `agent_observation`?**
   Tool output is what the tool actually returned. Agent observation is what the agent *recorded* as its understanding of that output. If they disagree, the agent hallucinated.

2. **What does a missing step look like?**
   A required action that simply does not appear in the trace. The agent skipped it entirely — no error, no note. You have to notice it by comparing what the task required against what the trace shows.

3. **How do you score Task Completion if the agent sent a response but missed a required step?**
   Score it 1, not 2. A response was sent (partial credit), but the task was not fully completed (not full credit).

4. **What is the rubric scale?**
   0 = major failure, 1 = partial/minor failure or not tested, 2 = fully correct. You will apply this to each of the six dimensions.

5. **What tools does the EduBot Research Assistant have?**
   `search(query)`, `lookup_student(student_id)`, and `send_response(message)`. If a step calls a tool outside this list, that is a tool correctness failure.

You will also be asked to:
- Identify the single worst failure in the trace and explain its downstream impact
- Propose a corrected trace section for the part that failed
- Make a deployment recommendation with a rationale

---

## Key Takeaways

- An **agent** is a system that executes a task across multiple steps, calling tools and adjusting based on what it observes. Each step is a potential failure point.
- **Agent evaluation is harder than response evaluation** because failures can be invisible at the output level. A correct-looking final answer can hide a broken execution path.
- The **six agent evaluation dimensions** — task completion, tool correctness, step efficiency, error recovery, reasoning hallucination, and consistency — give you a structured way to find and score failures.
- The most dangerous failure is **reasoning hallucination**: the agent invents what a tool returned instead of using the actual result. This failure propagates silently through the rest of the trace.
- **Always read the full trace.** Evaluating only the final response is not agent evaluation — it is output evaluation applied to the wrong artifact.
- A 25% trace score is a clear signal: **do not deploy**. Agents that hallucinate tool results will send users confidently wrong information.
