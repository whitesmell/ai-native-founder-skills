---
name: ai-native-founder-navigator
description: "Use when a founder is unsure where to start, needs an AI-native startup stage diagnosis, wants to choose the next skill, or needs to assess readiness to move from Idea to MVP to Launch."
---

# AI-Native Founder Navigator

## Purpose

Use this as the entry skill for the pack.

The goal is to diagnose the founder's current stage, identify the highest-risk assumption or bottleneck, and route the work to the next best skill. It should prevent a founder from jumping to building just because AI makes building cheap.

## When To Use

Use when:

- the founder does not know which skill to run first;
- the founder gives a broad company, idea, MVP, launch, or scale situation;
- the founder asks "what should I do next?";
- the founder wants to know whether they are ready to build, launch, or scale;
- the founder needs a short action plan across multiple skills.

## Inputs To Request If Missing

- Startup idea or product description
- Current stage: Idea, MVP, Launch, Scale, or unknown
- Target user or ICP
- Evidence already collected
- Current product status
- Current traction or metrics
- Biggest known concern
- What the founder wants to do next

## Stage Diagnosis

Use these stage tests:

| Stage | Evidence the founder should have | Common false move |
|---|---|---|
| Idea | Specific user, painful problem, current workaround, disconfirming evidence, customer conversations | Building a prototype and treating it as validation |
| MVP | Validated problem, core interaction, explicit non-goals, agent-readable project context, measurement plan | Adding features because they are cheap to build |
| Launch | Repeat usage, initial PMF signals, production readiness, support and feedback processes | Keeping every workflow routed through founder memory |
| Scale | Repeatable growth, mature operations, defensible data, workflow lock-in, enterprise trust posture | Expanding before systems and moat depth can support it |

## Workflow

1. Summarize the founder's current situation.
2. Diagnose the likely stage and confidence level.
3. Identify the missing evidence required to move to the next stage.
4. Identify the highest-risk AI-native failure mode:
   - building before validation;
   - confirmation bias accelerated by research tools;
   - zero-friction scope creep;
   - agentic technical debt from missing context;
   - false PMF from launch spikes or vanity metrics;
   - founder bottleneck from un-systematized operations.
5. Choose the next best skill.
6. Explain why that skill is next.
7. Produce a short founder action plan.

## Skill Routing

Route to:

- `problem-hypothesis-refiner` when the problem, ICP, frequency, severity, or workaround is vague.
- `disconfirming-evidence-finder` when the founder has mostly supportive evidence or wants to build immediately.
- `customer-discovery-designer` when the next evidence should come from user conversations.
- `competitor-red-team` when alternatives, incumbents, substitutes, or differentiation are underexplored.
- `mvp-scope-definer` when enough problem evidence exists and the founder needs build scope.
- `project-context-architect` before AI-assisted coding starts or when agent sessions are drifting.
- `measurement-framework-builder` before launch or when traction might be misread.
- `founder-bottleneck-audit` when work, decisions, support, reporting, or feedback depend too heavily on the founder.

## Output Format

Return these sections:

- Current Stage Diagnosis
- Evidence Already Present
- Missing Evidence / Stage Gate
- Highest-Risk AI-Native Failure Mode
- Recommended Next Skill
- Why This Skill Is Next
- Founder Action Plan
- Do Not Do Yet

## Quality Gates

A strong output must:

- choose one primary next skill;
- explain why other tempting next steps should wait;
- identify the evidence required before building, launching, or scaling;
- distinguish AI-native leverage from AI-native risk;
- produce a short action plan the founder can run immediately.

## Anti-Patterns

Avoid:

- recommending multiple skills without prioritization;
- treating "we can build it quickly" as a reason to build;
- assuming the founder's stated stage is accurate;
- skipping evidence gates;
- giving generic startup advice without routing to a concrete workflow.

## Templates

Use:

- `templates/stage-diagnosis.md`
- `templates/founder-action-plan.md`
