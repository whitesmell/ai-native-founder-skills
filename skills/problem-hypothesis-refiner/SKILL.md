---
name: problem-hypothesis-refiner
description: "Use when a founder has a vague startup idea, suspected customer problem, target persona, or early validation question and needs a specific, falsifiable problem hypothesis before building."
---

# Problem Hypothesis Refiner

## Purpose

Use this skill to turn a founder's idea into a problem hypothesis that can be tested before any MVP is built.

The goal is not to make the idea sound compelling. The goal is to state exactly who has the problem, when it happens, how painful it is, what they do today, and what evidence would justify moving forward.

## When To Use

Use when the founder says things like:

- "I have a startup idea..."
- "Can this become a product?"
- "Help me validate this."
- "Who is the target user?"
- "Is this problem worth solving?"

## Inputs To Request If Missing

- Startup idea
- Suspected target user or ICP
- Problem scenario
- Current workaround
- Why existing solutions fail
- Frequency of the problem
- Severity or cost of the problem
- Evidence already collected

## Workflow

1. Restate the idea in plain language.
2. Separate the proposed solution from the underlying problem.
3. Draft the narrowest plausible ICP.
4. Define the concrete situation where the problem occurs.
5. Identify frequency, severity, current workaround, and switching trigger.
6. Convert the idea into a falsifiable problem hypothesis.
7. List assumptions that must be true.
8. Define evidence required before building.
9. Define evidence that would disconfirm or narrow the hypothesis.
10. Recommend a validation plan and a build threshold.

## Output Format

Return these sections:

- Testable Problem Hypothesis
- ICP Draft
- Problem Scenario
- Current Workaround
- Frequency And Severity
- Assumptions That Must Be True
- Evidence Needed Before Building
- Disconfirming Evidence To Seek
- Validation Plan
- Build / Do Not Build Recommendation

## Quality Gates

A strong output must:

- name an exact user segment;
- describe a concrete situation;
- include frequency and severity;
- identify the current workaround;
- list falsifiable assumptions;
- make clear that a prototype is not validation;
- avoid recommending an MVP without evidence.

## Anti-Patterns

Avoid:

- vague personas like "small businesses";
- broad problems like "communication is hard";
- treating interest as demand;
- accepting future-intent claims as validation;
- recommending construction before the founder has a real evidence threshold.

## Templates

Use:

- `templates/problem-hypothesis-canvas.md`
- `templates/validation-plan.md`
