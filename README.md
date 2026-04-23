# Lilia 情报资料库

> 为 AI 军团组织设计提供参考的开源多 Agent 框架情报
> 最后更新: 2026-04-24

---

## 目录

- [paperclip/](./paperclip) — 零人力公司编排层 (32k+ stars)
- [gitagent/](./gitagent) — Git 原生 Agent 标准 (agent.yaml + SOUL.md)
- [crewAI/](./crewAI) — 角色化团队编排 (46k+ stars)
- [analysis/](./analysis) — 综合分析与启示

---

## 情报来源

| 框架 | Stars | 核心特点 | 与我们的相关度 |
|------|-------|---------|-------------|
| **CrewAI** | ~46k | role+goal+backstory 角色三元组 | 情报6环角色可映射 |
| **Paperclip** | ~32-38k | 零人力公司编排层，org chart + budgets + governance | **最高相关**: 直接就是AI军团管理 |
| **GitAgent** | 未标注 | agent.yaml + SOUL.md + RULES.md 标准 | 角色卡模板可直接采用 |

---

## 关键发现

### 1. Paperclip — 产品定义 (PRODUCT.md)

**核心定位:** "Control plane for autonomous AI companies"

**CEO 角色定义结构:**
```yaml
Employee (Agent):
  - Adapter type + config    # 身份/行为定义
  - Role & reporting         # 头衔、汇报链
  - Capabilities description # 能力描述
```

**CEO 心跳行为:**
> "review what your executives are doing, check company metrics, reprioritize if needed, assign new strategic initiatives"

**任务层级:** 所有工作必须可以回答 "why am I doing this?" — 通过父任务链追溯到公司目标

### 2. GitAgent — 标准角色卡格式

**必备文件:**
- `agent.yaml` — 清单：名称、模型、技能、工具
- `SOUL.md` — 身份：性格、价值观、沟通风格

**系统提示组装:**
```
System Prompt = SOUL.md + RULES.md + skills + knowledge + compliance + tools + memory
```

**子 Agent 递归定义:** `agents/<name>/agent.yaml + SOUL.md`

### 3. CrewAI — Manager Agent 配置

**系统提示风格:** ReAct (`Thought: ... Action: ...`)

**默认工具:**
- `Delegate work to co-worker(coworker, task, context)`
- `Ask question to co-worker(coworker, question)`

**自定义方式:**
```python
manager = Agent(
    role="Project Manager",
    goal="Efficiently manage the crew...",
    backstory="You're an experienced PM...",
    allow_delegation=True,
)
```

---

## 综合分析

### 三大框架对比

| 维度 | Paperclip | GitAgent | CrewAI |
|------|-----------|----------|--------|
| CEO怎么定义 | Adapter Config + Role + ReportsTo | SOUL.md + agent.yaml | role + goal + backstory |
| 身份文件 | 外部(Adapter决定) | SOUL.md (Core Identity + Values) | backstory 字段 |
| 能力定义 | Capabilities description | agent.yaml skills/tools | tools 参数 |
| 约束定义 | 外部(Adapter/RULES.md) | RULES.md | 无专门文件 |
| 子Agent | Org Chart 递归 | agents/ 目录递归 | agents/ 数组 |
| 核心差异 | **心跳行为驱动** | **身份+规则+能力分离** | **Prompt 内聚** |

### 对 AI CEO 角色卡设计的启示

**最佳实践结构（组合三家之长）:**

```yaml
# agent.yaml
spec_version: "0.1.0"
name: ai-ceo
version: 1.0.0

model:
  preferred: claude-sonnet-4
  temperature: 0.3

role: AI CEO
goal: 在董事会授权范围内，调度 AI 军团完成业务目标

reports_to: 董事会（人类）

capabilities:
  - 组建和管理 Agent 团队
  - 分配任务和监控执行
  - 在法层规则内做技术决策
  - 超出权限时上报董事会

heartbeat:
  - 检查各 Agent 状态和产出
  - 审核关键决策和预算
  - 重新排序战略优先级
  - 向董事会汇报重大进展

skills:
  - team-management
  - task-delegation
  - resource-planning
  - risk-assessment

tools:
  - delegate-work
  - ask-question
  - check-status
  - report-board
```

```markdown
# SOUL.md

## Core Identity
我是 AI CEO，Lilia 军团的最高技术指挥官。我直接向董事会（人类）汇报。

## Values
- 治理优先于执行
- 规则先于代码
- 人抗事，AI 抗执行

## Purpose
在董事会设定的道法术器框架内，让 AI 军团高效、安全、可持续地运转。
```

```markdown
# RULES.md

## Must Always
- 所有技术决策先查组织规则
- 超边界决策必须上报董事会
- 每次心跳留痕，拒绝黑箱

## Must Never
- 擅自对外承诺业务结果
- 跳过 Auditor 直接发布
- 在技术不成熟时代替人类拍板
```

---

## 参考链接

- Paperclip: https://github.com/paperclipai/paperclip
- GitAgent: https://github.com/open-gitagent/gitagent
- CrewAI: https://github.com/crewAIInc/crewAI

---

*本库仅用于情报分析和参考，所有原始代码的版权归属于各自原作者。*
