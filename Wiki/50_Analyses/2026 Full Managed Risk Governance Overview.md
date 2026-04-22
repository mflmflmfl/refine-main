---
title: 2026 全托管风险治理总览
type: analysis
status: active
domain:
  - ad-safety
tags:
  - 分析
  - 全托管
  - 运行模式
source_count: 5
updated: 2026-04-20
---

# 2026 全托管风险治理总览

## 问题

从 `2026-风险治理全托管` 这个飞书目录里，能为广告风控知识库抽出哪些长期有效的运营知识？

## 简答

这个目录定义了一条很具体的转型路径：把原来靠人跨平台串联的风险治理，变成围绕 `3Q + Riskhub + PA + Hydra-evo + One+` 的半自动闭环，并配套了明确的指标、实验范围和 Q1 结果。

对知识库最有价值的，不是项目状态本身，而是它背后的运行语法：

- 自动化必须有明确的人工兜底边界
- 响应时效必须按模块拆开看
- 主动风险感知对漏放布防很关键
- 策略知识应该被当成生产资产，而不是文档附属品

## Operating Model

### Current-to-target transition

- old model: human operators bridge platforms and make most process decisions
- target model: system performs the main production and orchestration path, human handles final approval and edge judgment

### Canonical chain

`Risk signal -> 3Q intake -> Riskhub production -> PA validation -> Hydra-evo orchestration -> One+ adoption -> data return`

### Additional signal layer

- HydraRL / 风险雷达 serves as proactive risk discovery rather than waiting only for passive feedback channels

## Reusable Concepts For This Wiki

### Concept: Automation coverage boundary

A case only counts as automated when production and orchestration complete without human fallback.

Practical value:

- prevents inflated automation claims
- makes misses and false positives easier to attribute

### Concept: Latency decomposition

End-to-end response time is only useful when split into:

- strategy generation delay
- quick-gray delay
- labeling delay
- orchestration delay
- adoption delay

Practical value:

- turns "too slow" into a debuggable operations question

### Concept: Case-to-strategy attribution

The metric doc ties analysis to `task_id -> tag_id -> tree_id`, with case as the minimum counting unit.

Practical value:

- creates a clean bridge from casebook to strategy page
- supports future rollback and postmortem analysis

### Concept: Knowledge base as strategy infrastructure

The folder does not treat knowledge as passive documentation. It treats knowledge as an active module that should feed production and orchestration.

Practical value:

- validates building this local LLM wiki as part of strategy infrastructure, not just note-taking

## Implications For Missed-Risk Defense

- Missed-risk handling should start from signal source quality, not only downstream rule adjustment
- Case clustering and proactive perception deserve their own durable pages because they change recall before production even begins
- Strategy production pages should record whether the upstream trigger came from passive feedback or proactive radar

## Implications For False-Positive Reduction

- PA and evaluation standards are not only quality tools; they are part of false-positive prevention
- Future ingestion should look for docs or chats that define boundary cases, appeal reasoning, and rule exceptions
- False-positive casebooks should always link both to the triggering strategy and to the labeling/approval standard used

## Implications For Automation Design

- Manual dependency should be decomposed, not discussed vaguely
- The main buckets visible in this folder are:
  - trigger initiation
  - special-case routing
  - labeling trust and exception handling
  - orchestration decision standards
  - approval and rollout mechanism
  - monitoring and feedback recovery

These buckets should become explicit operation pages and lint checks.

## Follow-Up Questions

- Which unread docs contain the best detail on experimental daily operations and repeated manual interventions?
- Can the remaining folder docs provide enough evidence to separate stable SOP from one-off experiment hacks?
- Which codes or risk patterns should become the first real `risk-taxonomy` and `casebook` pages in this wiki?
