# ai-native-founder-skills

AI-native founder skills for validating ideas, scoping MVPs, auditing founder bottlenecks, and building defensible startup moats.

中文：把 AI 原生创业方法论，变成创始人可以反复调用的工作流。

[中文文档](./README.zh-CN.md)

## Why This Exists

AI makes it easy to research faster, code faster, and operate with fewer people. That is powerful, but it also makes it easier to build the wrong thing with confidence.

`ai-native-founder-skills` turns early-stage founder judgment into reusable AI workflows. The default posture is simple:

> Validate before building.

Use these skills to sharpen the problem, seek disconfirming evidence, define MVP scope, preserve coding-agent context, measure real traction, and reduce founder bottlenecks.

## What Makes This AI-Native?

AI-native does not mean "uses AI tools." It means the company is designed around reusable judgment loops, agent-readable context, and automated operating workflows from day one.

| Traditional startup workflow | AI-native startup workflow |
|---|---|
| Build speed is constrained by team size. | Build speed is compressed by AI agents. |
| The main risk is not shipping. | The main risk is shipping the wrong thing too fast. |
| Context lives in founder memory and team meetings. | Context must be written into skills, specs, agents, and workflows. |
| MVP scope is limited by engineering cost. | MVP scope needs explicit evidence gates because features are cheap to add. |
| Operations require early hires. | Operations can be systematized through AI workflows before hiring. |
| Moats usually come later. | Moats start early through domain context, behavioral data, integrations, and workflow lock-in. |

## Quick Start

Install all skills into your local Codex skills directory:

```bash
mkdir -p ~/.codex/skills
cp -R skills/* ~/.codex/skills/
```

Install only one skill:

```bash
mkdir -p ~/.codex/skills
cp -R skills/ai-native-founder-navigator ~/.codex/skills/
```

Start with the navigator:

```text
Use $ai-native-founder-navigator to diagnose my startup stage and choose the next founder skill:

[paste idea, product status, or traction notes here]
```

## Skill Pack

| Stage | Skill | Use it to |
|---|---|---|
| Core | `ai-native-founder-navigator` | Diagnose the startup stage, identify the main AI-native risk, and route to the next skill. |
| Idea | `problem-hypothesis-refiner` | Turn a vague idea into a falsifiable problem hypothesis. |
| Idea | `disconfirming-evidence-finder` | Find evidence that could invalidate the idea before you build. |
| Idea | `customer-discovery-designer` | Design interviews around past behavior, not future intent. |
| Idea | `competitor-red-team` | Argue why competitors, substitutes, and incumbents might win. |
| MVP | `mvp-scope-definer` | Define the core interaction, non-goals, and feature admission criteria. |
| MVP | `project-context-architect` | Create persistent context for AI coding agents before build sessions begin. |
| MVP | `measurement-framework-builder` | Define activation, retention, revenue, referral, false positives, and PMF signals before launch. |
| Launch | `founder-bottleneck-audit` | Identify what to automate, delegate, systematize, or keep as founder judgment. |

## Example Workflow

1. Start with `ai-native-founder-navigator`.
2. If the problem is vague, run `problem-hypothesis-refiner`.
3. If the evidence is too supportive, pressure-test with `disconfirming-evidence-finder`.
4. If user evidence is missing, design interviews with `customer-discovery-designer`.
5. If alternatives are underexplored, map threats with `competitor-red-team`.
6. Only after enough evidence, define scope with `mvp-scope-definer`.
7. Before coding, create durable context with `project-context-architect`.
8. Before launch, set metrics with `measurement-framework-builder`.
9. As traction grows, audit founder bottlenecks with `founder-bottleneck-audit`.

## What Each Skill Contains

Each skill is a small workflow folder:

```text
skills/
  ai-native-founder-navigator/
    SKILL.md
    agents/
      openai.yaml
    templates/
      stage-diagnosis.md
      founder-action-plan.md
```

Each `SKILL.md` includes:

- when to use the skill;
- inputs to request if missing;
- workflow steps;
- output format;
- quality gates;
- anti-patterns;
- templates for real founder work.

## Design Principles

- A prototype is not validation.
- Past behavior beats future intent.
- Scope must be earned by evidence.
- Metrics should be defined before launch.
- AI coding agents need durable project context.
- Founder attention is a scarce operating resource.
- Moats come from accumulated depth: domain knowledge, behavioral data, integrations, workflows, and operational maturity.

## Inspiration

This project is inspired by [The founder's playbook: Building an AI-native startup](https://claude.com/blog/the-founders-playbook), which frames the AI-native startup lifecycle around Idea, MVP, Launch, and Scale stages.

`ai-native-founder-skills` is not a summary of that playbook. It converts the broader lifecycle logic into original, vendor-neutral skill workflows that founders can run during real company-building work.

## What This Is Not

This is not:

- a summary of any single playbook;
- an official Anthropic, Claude, OpenAI, or AI-provider project;
- a pitch deck generator;
- a hype library;
- a tool that tells founders to keep building without evidence.

## Roadmap

Planned v0.2 skills:

- `scope-creep-guard`
- `pmf-signal-diagnoser`
- `technical-debt-triage`
- `security-review-brief`
- `moat-map-builder`
- `workflow-lockin-audit`
- `enterprise-readiness-gap-analysis`
- `domain-knowledge-codifier`

## Disclaimer

This is an independent open-source project. It is not affiliated with, endorsed by, or sponsored by Anthropic, OpenAI, or any other AI company.

See [DISCLAIMER.md](./DISCLAIMER.md) for details.
