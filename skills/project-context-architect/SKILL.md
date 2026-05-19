---
name: project-context-architect
description: "Use when starting an MVP, using AI coding agents, creating AGENTS.md or PROJECT_CONTEXT.md, or preventing project drift across coding sessions."
---

# Project Context Architect

## Purpose

Use this skill before AI-assisted coding begins.

The goal is to give coding agents durable project context: product intent, architecture principles, constraints, accepted tradeoffs, non-goals, and session routines.

## When To Use

Use when:

- starting an MVP build;
- using AI coding agents across multiple sessions;
- the project lacks persistent architecture context;
- repeated sessions are causing drift;
- the founder needs `AGENTS.md`, `PROJECT_CONTEXT.md`, `CLAUDE.md`, or similar agent context.

## Inputs To Request If Missing

- Product description
- Validated problem
- Target user
- Expected scale for the next 6 months
- Tech stack
- Architecture preferences
- Dependencies to avoid
- Security and data constraints
- Non-goals
- Known tradeoffs

## Workflow

1. Summarize product intent and current stage.
2. Restate the validated problem and MVP scope.
3. Define architecture principles.
4. Define coding conventions and dependency constraints.
5. Define security, privacy, and data-handling rules.
6. Define non-goals and scope boundaries.
7. Document accepted tradeoffs and what would trigger revisiting them.
8. Define session start and end routines.
9. Generate project context files.
10. Generate a session log template.

## Output Format

Return:

- `PROJECT_CONTEXT.md`
- optional `AGENTS.md`
- optional `CLAUDE.md`
- `session-log.md`

## Quality Gates

A strong output must:

- be readable by AI coding agents;
- preserve product intent;
- include architecture constraints;
- include what not to do;
- include security and data boundaries;
- include session update instructions;
- reduce re-explaining between coding sessions.

## Anti-Patterns

Avoid:

- generic coding standards only;
- long essays without actionable rules;
- ignoring security and data boundaries;
- letting the agent infer architecture from scratch;
- omitting session-end update routines.

## Templates

Use:

- `templates/PROJECT_CONTEXT.md`
- `templates/AGENT_CONTEXT.md`
- `templates/session-log.md`
