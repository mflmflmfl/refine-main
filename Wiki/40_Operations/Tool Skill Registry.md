---
title: 工具与 Skill 资产登记
type: operation
status: active
domain:
  - ad-safety
tags:
  - 工具
  - skill
  - 资产
updated: 2026-04-20
---

# 工具与 Skill 资产登记

## 目的

这页定义“工具和 Skill 应该放在哪里、怎么管”，避免能力散落在群聊、私有脚本和口头经验里。

## 放置原则

1. 知识解释类内容放 `Wiki/`
2. 可执行工具资产放 `Skills/`
3. 每个工具或 skill 都要在这页登记，包含用途、输入、输出、依赖和 owner

## 建议目录

- `Skills/rule-query/`
  - 查询规则原文、规则版本、规则差异
- `Skills/ad-content-query/`
  - 查询广告素材、上下文信息、审核结果与链路状态
- 未来可扩展：
  - `Skills/case-clustering/`
  - `Skills/strategy-eval/`
  - `Skills/rollback-check/`

## 一条实操边界

如果某能力可以被复用超过 2 次，就不应只写在某个分析页里，而应沉淀成 `Skills/` 下的资产并在本页登记。

## 建议登记字段

- 名称
- 目标问题
- 输入参数
- 输出结构
- 数据源
- 依赖权限
- 失败模式
- owner
- 最近验证时间
- 关联页面

## 当前优先建设的两个 Skill

1. 规则原文查询
   - 目标：快速确认某条规则当前版本、原文、更新历史
   - 价值：避免策略讨论建立在过期规则上
2. 广告内容查询
   - 目标：快速获取广告内容、命中链路、最终处理结果
   - 价值：提升 casebook 沉淀和根因分析效率

## 相关页面

- [策略能力水位](Strategy%20Capability%20Level.md)
- [研究待办](../60_Queues/Research%20Backlog.md)
