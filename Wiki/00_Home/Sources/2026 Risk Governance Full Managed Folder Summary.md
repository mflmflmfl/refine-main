---
title: 2026 风险治理全托管目录摘要
type: source-summary
status: active
domain:
  - ad-safety
tags:
  - 资料
  - 全托管
  - 项目总览
source_count: 5
updated: 2026-04-20
---

# 2026 风险治理全托管目录摘要

## 资料信息

- 标题：`2026-风险治理全托管`
- 位置：飞书 wiki 目录
- 目录 token：`ONC3wjnAdiyyW9k1o2Cc3TTcnee`
- 类型：包含 10 个 docx 节点和 1 个 sheet 节点的目录

## 为什么重要

- 这个目录不是抽象方案，而是一套真实广告风控自动化项目的操作材料集合
- 里面同时覆盖了项目背景、实验方案、指标体系、跨模块串联设计和 Q1 复盘
- 它和这个知识库最核心的三类问题直接相关：
  - 漏放之后如何补布防
  - 误伤之后如何避免再次发生
  - 策略生产如何减少对人的依赖

## Directory Inventory

### Core documents already reviewed

- `项目文档-风险治理全托管`
  - master overview of background, goals, modules, and end-to-end positioning
- `【已完成】PRD-风险治理全托管实验方案`
  - experiment-oriented product and integration design for Q1
- `【round1】风险治理全托管指标体系-2026.01`
  - formal metric design and attribution rules
- `【done】风险治理全托管串联工作盘点`
  - module-by-module integration checklist and ownership mapping
- `2026Q1-风险治理全托管季度总结`
  - Q1 outcome review, module progress, and Q2 direction

### Additional nodes in the folder not yet deeply read

- `风险治理全托管-项目双周报`
- `全托管实验checklist&实验信息-2026.02`
- `全托管实验日会`
- `全托管实验明细数据整理`
- `风险治理全托管-2026OKR`
- `3Q平台需展示的表格信息` (sheet)

## Core Thesis

The project reframes ad-safety risk governance from a human-coordinated chain of tools into a system-managed closed loop.

The target state is:

- risk signal arrives
- system triggers strategy production
- system completes evaluation and orchestration
- human only performs final approval or boundary judgment

This is not just "tooling optimization". It is an operating model change from `机辅人` to `系统主导 + 人工关键决策`.

## Problem Framing Captured In The Folder

The documents repeatedly point to three structural issues in the current workflow:

1. Flow breaks between modules force heavy manual coordination.
2. Single-point automation exists, but coverage is weak and critical steps still require human fallback.
3. Governance assets are fragmented across platforms, so each治理 case behaves like a fresh start.

One quantitative anchor appears early in the project docs:

- day-clear risk cases were taking about `17.5h / case` end to end

That number matters because it gives the project a concrete optimization target rather than a vague "be more automated".

## End-To-End Operating Chain

Across the reviewed documents, the full-managed chain is consistently described as:

1. `3Q` receives or aggregates risk signals and cases
2. `Riskhub` performs strategy production
3. `PA` performs machine labeling / quality validation
4. `Hydra-evo` performs strategy orchestration
5. `One+` handles上线 approval / adoption
6. status and effect data flow back to the governance platform

Additional active signal source:

- `HydraRL / 风险雷达` can provide extra proactive risk cases beyond passive feedback channels

## Major Modules And Their Roles

### Risk perception

- Adds proactive discovery capacity for hidden, clustered, or fast-mutating risks
- Intended to feed additional high-confidence cases into production and orchestration
- Important because missed-risk defense depends on earlier signal detection, not just faster downstream handling

### Strategy production

- Converts risk cases into usable single-risk detection artifacts such as tags
- A core bottleneck for both missed-risk defense and false-positive control
- Q1 docs emphasize trigger standardization, special handling for radar-originated cases, and timestamp instrumentation

### PA labeling

- Used as an automated quality layer between production and orchestration
- Intended to reduce annotation dependence and improve decision consistency
- Output includes violation status, reasoning, and violation points

### Strategy orchestration

- Consumes production output and integrates it into strategy trees
- Critical to whether generated capability becomes actual online defense
- Documents note both effect-oriented and efficiency-oriented modes, but also highlight latency and decision-standard gaps

### Strategy knowledge base

- Positioned as the reusable asset layer connecting production, orchestration, and accumulated governance knowledge
- Current gap: project has validated algorithmic benefit, but not yet formed a fully automated engineering maintenance pipeline

## Metric System Worth Retaining

The metric document gives a strong reusable structure for this domain. The most important metrics are:

- `风险自动化覆盖率`
  - how much of incoming risk can pass through production and orchestration without human fallback
- `风险响应时效`
  - strategy online coverage time minus risk-case occurrence time
- `独立召回率`
  - still debated, but intended to describe unique value brought by fully automated strategy output

Constraint metrics:

- `status_precision` target around `95%`
- `code_precision` target around `80%`
- strategy cost as an observation guardrail

Two especially useful knowledge assets from the metric doc:

- time-latency decomposition:
  - strategy generation
  - quick gray
  - labeling
  - orchestration
  - adoption
- attribution rule:
  - case is the minimum analysis unit
  - map via `task_id -> tag_id -> tree_id`

These are durable enough to become standard schema for future casebooks and operations pages.

## Q1 Experiment Scope

The experiment plan narrows scope to two high-priority codes:

- `1000397` medical effect / promise
- `1000547` general exaggerated efficacy

Q1 target shape:

- run through `risk perception -> strategy production -> strategy orchestration`
- improve response time from `17.5H -> 14H`
- achieve `>70%` automation coverage for target risk cases
- keep effect and cost not worse than baseline

Experiment structure in the docs:

- automated experiment group
- automated + proactive perception experiment group
- online baseline control group

This is useful because it shows how the team separated "full automation alone" from "full automation plus proactive signal".

## Q1 Outcome Captured In The Summary Doc

The Q1 retrospective claims an MVP-level end-to-end path was successfully run.

What appears to have advanced:

- platform-level chain from signal reception to production, labeling, orchestration, and manual approval
- Riskhub production speed and success rate improved materially
- Hydra-evo gained multiple orchestration modes and showed offline cost benefit
- PA reached near-best human QA level on selected codes

What still looks incomplete:

- module capability quality still needs work before broader rollout
- platform support for monitoring, evaluation, and feedback is not yet robust enough
- cross-module trigger logic and long-term governance mechanism remain experimental rather than standardized

## Most Durable Takeaways For This Wiki

1. Human dependence is not one thing.
   It breaks down into trigger judgment, evidence collection, production design, labeling trust, orchestration decision, and rollout approval.

2. Missed-risk defense depends on signal quality as much as downstream strategy quality.
   The folder repeatedly ties proactive perception to end-to-end governance gain.

3. "Automation coverage" needs a hard boundary.
   If production or orchestration falls back to humans, the case does not count as automated.

4. A strategy knowledge base is treated as a first-class module, not documentation exhaust.
   That aligns strongly with the LLM Wiki approach being built here.

## Affected Pages

- [Ad Safety Map](../../70_Maps/Ad%20Safety%20Map.md)
- [Strategy Production Pipeline](../../40_Operations/Strategy%20Production%20Pipeline.md)
- [Research Backlog](../../60_Queues/Research%20Backlog.md)

## Contradictions Or Tensions

- The project wants minute-level long-term response, but Q1 still relies on manual approval and multiple experimental shortcuts.
- Independent recall is proposed as a value metric, but the metric doc itself questions whether its directionality matches business goals.
- The strategy knowledge base is recognized as essential, but engineering automation for maintaining it is still unfinished.

## Open Questions

- Which of the remaining unread docs contain the strongest evidence about false-positive reduction rather than missed-risk response?
- How exactly should repeated human boundary decisions from chats and dailies be normalized into the knowledge base?
- Which trigger, labeling, or orchestration failures most often force manual fallback today?
