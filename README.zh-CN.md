# ai-native-founder-skills

面向 AI 原生创业者的技能包：用于验证想法、定义 MVP 范围、审计创始人瓶颈，并逐步构建可防守的创业壁垒。

把 AI 原生创业方法论，变成创始人可以反复调用的工作流。

[English](./README.md)

## 为什么需要这个项目

AI 让调研、写代码和运营都变得更快，也让小团队可以做过去需要更多人才能完成的事。但这也带来一个新风险：创始人可能更快、更自信地构建一个错误的东西。

`ai-native-founder-skills` 将早期创业中的关键判断转化为可复用的 AI 工作流。默认原则很简单：

> 先验证，再构建。

你可以用这些 skills 来打磨问题、寻找反证、定义 MVP 范围、沉淀 AI 编码代理需要的项目上下文、衡量真实牵引力，并减少创始人成为运营瓶颈的风险。

## 什么是 AI 原生

AI 原生不只是“使用 AI 工具”。它意味着公司从第一天起就围绕可复用的判断循环、agent 可读取的上下文，以及自动化运营工作流来设计。

| 传统创业工作流 | AI 原生创业工作流 |
|---|---|
| 构建速度受团队规模限制。 | 构建速度被 AI agents 大幅压缩。 |
| 主要风险是迟迟无法发布。 | 主要风险是太快构建了错误的东西。 |
| 上下文存在创始人记忆和团队会议里。 | 上下文必须写入 skills、specs、agents 和 workflows。 |
| MVP 范围受工程成本限制。 | 因为功能很便宜，MVP 范围必须有明确证据门槛。 |
| 运营通常需要较早招聘。 | 运营可以先通过 AI 工作流系统化，再决定是否招聘。 |
| 壁垒通常后期才出现。 | 壁垒从早期的领域上下文、行为数据、集成和工作流锁定开始积累。 |

## 快速开始

安装全部 skills 到本地 Codex skills 目录：

```bash
mkdir -p ~/.codex/skills
cp -R skills/* ~/.codex/skills/
```

只安装一个 skill：

```bash
mkdir -p ~/.codex/skills
cp -R skills/ai-native-founder-navigator ~/.codex/skills/
```

建议先从 navigator 开始：

```text
Use $ai-native-founder-navigator to diagnose my startup stage and choose the next founder skill:

[在这里粘贴你的创业想法、产品状态或牵引力记录]
```

## Skill 列表

| 阶段 | Skill | 用途 |
|---|---|---|
| Core | `ai-native-founder-navigator` | 诊断创业阶段、识别主要 AI 原生风险，并路由到下一步 skill。 |
| Idea | `problem-hypothesis-refiner` | 将模糊想法转化为可证伪的问题假设。 |
| Idea | `disconfirming-evidence-finder` | 在构建前寻找可能推翻想法的证据。 |
| Idea | `customer-discovery-designer` | 围绕真实过往行为设计客户访谈，而不是询问未来意愿。 |
| Idea | `competitor-red-team` | 论证为什么竞争对手、替代方案或既有玩家可能会赢。 |
| MVP | `mvp-scope-definer` | 定义核心交互、明确不做什么，以及功能准入标准。 |
| MVP | `project-context-architect` | 在编码前为 AI coding agents 创建持久项目上下文。 |
| MVP | `measurement-framework-builder` | 在发布前定义激活、留存、收入、推荐、误导性信号和 PMF 判断标准。 |
| Launch | `founder-bottleneck-audit` | 识别哪些工作应该自动化、委派、系统化，哪些必须保留为创始人判断。 |

## 推荐使用流程

1. 先运行 `ai-native-founder-navigator`。
2. 如果问题还很模糊，运行 `problem-hypothesis-refiner`。
3. 如果证据过于单向支持想法，用 `disconfirming-evidence-finder` 做反向压力测试。
4. 如果缺少用户证据，用 `customer-discovery-designer` 设计客户访谈。
5. 如果替代方案还没看清楚，用 `competitor-red-team` 映射竞争威胁。
6. 只有在证据足够时，再用 `mvp-scope-definer` 定义 MVP 范围。
7. 编码前，用 `project-context-architect` 创建持久项目上下文。
8. 发布前，用 `measurement-framework-builder` 设定指标。
9. 牵引力增长后，用 `founder-bottleneck-audit` 审计创始人瓶颈。

## 每个 Skill 包含什么

每个 skill 都是一个小型工作流目录：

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

每个 `SKILL.md` 包含：

- 什么时候使用；
- 缺少哪些输入时需要补问；
- 工作流步骤；
- 输出格式；
- 质量门槛；
- 反模式；
- 可直接用于创业工作的模板。

## 设计原则

- 原型不是验证。
- 真实过往行为胜过未来意愿。
- 范围必须由证据换来。
- 指标应该在发布前定义。
- AI coding agents 需要持久项目上下文。
- 创始人注意力是一种稀缺运营资源。
- 壁垒来自持续积累的深度：领域知识、行为数据、集成、工作流和运营成熟度。

## 灵感来源

本项目受到 [The founder's playbook: Building an AI-native startup](https://claude.com/blog/the-founders-playbook) 启发。该 playbook 将 AI 原生创业生命周期划分为 Idea、MVP、Launch 和 Scale 阶段。

`ai-native-founder-skills` 不是这份 playbook 的摘要，而是将其中更广泛的生命周期逻辑转化为原创、厂商中立、可运行的 founder skill 工作流。

## 这个项目不是什么

这个项目不是：

- 某个 playbook 的摘要；
- Anthropic、Claude、OpenAI 或任何 AI 厂商的官方项目；
- pitch deck 生成器；
- 炒作型创业建议库；
- 一个不看证据就鼓励创始人继续构建的工具。

## 路线图

计划中的 v0.2 skills：

- `scope-creep-guard`
- `pmf-signal-diagnoser`
- `technical-debt-triage`
- `security-review-brief`
- `moat-map-builder`
- `workflow-lockin-audit`
- `enterprise-readiness-gap-analysis`
- `domain-knowledge-codifier`

## 免责声明

这是一个独立开源项目。它不隶属于、不代表、也未获得 Anthropic、OpenAI 或任何其他 AI 公司背书或赞助。

详见 [DISCLAIMER.md](./DISCLAIMER.md)。
