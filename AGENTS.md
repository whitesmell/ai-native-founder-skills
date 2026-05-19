# AGENTS.md

## Project

This repository is `ai-native-founder-skills`.

It is an independent open-source skill pack for founders building AI-native startups. It turns startup methodology into reusable, executable AI workflows.

The project is inspired by AI-native startup playbooks and founder workflow patterns, but it is not affiliated with, endorsed by, or sponsored by Anthropic, OpenAI, or any other AI company.

## Core Philosophy

The core principle is:

> Validate before building.

AI makes research, coding, writing, and operations faster. This increases leverage, but also increases the speed at which founders can build the wrong thing. This project should help founders avoid self-deception.

## Playbook-Aligned Stage Logic

Use this lifecycle logic when creating or revising skills:

- Idea: prove the problem is real, specific, frequent, and painful before building.
- MVP: test whether the solution creates repeat value; do not treat feature volume as progress.
- Launch: convert founder-led work into repeatable systems.
- Scale: deepen defensibility through domain knowledge, behavioral data, integrations, workflow lock-in, and operational maturity.

Do not copy long passages from any source playbook. Convert source ideas into original, vendor-neutral workflow instructions.

## Skill Design Rules

Each skill must solve one founder job.

The core entry skill is `ai-native-founder-navigator`. It should diagnose the founder's stage, identify the highest-risk AI-native failure mode, and route to one next skill.

Good examples:

- diagnose stage and choose the next founder workflow;
- refine a vague problem into a testable hypothesis;
- design customer discovery interviews;
- define MVP scope;
- build a measurement framework;
- audit founder bottlenecks.

Bad examples:

- `idea-stage-skill`, because it is too broad;
- `startup-strategy-skill`, because it is vague;
- `founder-playbook-skill`, because it sounds like a summary rather than a workflow.

## Skill Folder Rules

Use:

- kebab-case folder names;
- one `SKILL.md` per skill;
- optional `templates/`;
- optional `examples/`;
- optional `agents/openai.yaml`.

Do not use:

- spaces in folder names;
- underscores in folder names;
- capitalized folder names;
- `README.md` inside skill folders.

## SKILL.md Requirements

Each `SKILL.md` must include YAML frontmatter:

```yaml
---
name: skill-name
description: Use when...
---
```

The body must include:

1. Purpose
2. When to use
3. Inputs to request if missing
4. Workflow
5. Output format
6. Quality gates
7. Anti-patterns
8. Templates to use

## Default Reasoning Posture

For validation skills, ask:

- What would prove this false?
- What real behavior supports this?
- What are users doing today?
- Is this pain frequent, severe, and specific?
- What is the current workaround?
- What would justify building?

For MVP skills, ask:

- What is the minimum core interaction?
- What is explicitly out of scope?
- What evidence would justify adding a feature?
- What context should an AI coding agent read before touching the codebase?
- What metrics define activation, retention, revenue, referral, and false positives?

For Launch skills, ask:

- Where is the founder still in the loop?
- Which workflows stall when the founder is unavailable?
- What can be automated, delegated, systematized, or kept as founder judgment?
- What operating system replaces founder memory?

For Scale roadmap skills, ask:

- What could a well-funded competitor copy?
- What cannot be copied without time?
- What domain knowledge, data, integrations, and workflows create depth?
- What trust gaps remain for larger customers?

## Tone

The tone should be practical, rigorous, founder-friendly, skeptical but not cynical, concise, and action-oriented.

Avoid hype, brand promotion, generic startup platitudes, and assuming the founder is right.

## Acceptance Criteria

The repo is acceptable when:

- root structure is clean;
- every v0.1 skill has a valid `SKILL.md`;
- every skill has name and description frontmatter;
- every skill has clear inputs, workflow, outputs, and quality gates;
- each skill has at least one template;
- README explains the project without brand confusion;
- DISCLAIMER.md states independent status;
- skills emphasize validation before building.
