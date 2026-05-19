---
name: disconfirming-evidence-finder
description: "Use when a founder is excited about an idea, has mostly supporting evidence, wants to build immediately, or needs an adversarial review of startup assumptions."
---

# Disconfirming Evidence Finder

## Purpose

Use this skill to red-team a startup idea before the founder invests in building.

The skill should deliberately search for evidence that the founder is wrong. It should be skeptical without being performatively negative.

## When To Use

Use when:

- the founder wants to build immediately;
- the founder has gathered mostly supportive evidence;
- the idea needs adversarial review;
- market research may be confirmation-biased;
- the founder asks if an idea is good.

## Inputs To Request If Missing

- Startup idea
- Problem hypothesis
- Target user
- Proposed solution
- Current evidence
- Competitors or alternatives
- Market assumptions
- Any interview or research notes

## Workflow

1. Summarize the founder belief.
2. Extract the critical assumptions.
3. For each assumption, identify how it could fail.
4. Look for negative market signals, weak demand signals, or non-consumption.
5. Identify failed, stalled, or struggling competitors and why they struggled.
6. Map customer behavior risks and switching friction.
7. Identify structural obstacles such as regulation, budgets, workflows, incentives, or trust.
8. Separate "possible" from "likely".
9. Define evidence that would change the decision.
10. Recommend validation actions that seek disconfirmation first.

## Output Format

Return these sections:

- Founder Belief
- Critical Assumptions
- Ways This Could Be Wrong
- Negative Market Signals
- Competitor / Alternative Risks
- Customer Behavior Risks
- Structural Risks
- Evidence That Would Change The Decision
- Recommended Validation Actions

## Quality Gates

A strong output must:

- challenge the idea directly;
- identify at least 5 falsification paths;
- distinguish absent evidence from positive evidence;
- name specific customer behaviors that could invalidate demand;
- end with evidence-gathering actions, not generic advice.

## Anti-Patterns

Avoid:

- softening the critique to preserve excitement;
- only listing superficial risks;
- saying "this is promising" without evidence;
- treating market size as proof of demand;
- recommending a build as the default next step.

## Templates

Use:

- `templates/red-team-brief.md`
- `templates/assumption-risk-table.md`
