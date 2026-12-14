---
name: design
description: "确认整体技术方案、模块边界、核心接口和主要风险。仅在用户显式调用时使用。"
disable-model-invocation: true
---

# 整体技术方案

## 执行前

1. 完整读取 `../workflow-rules.md`。
2. 如果目标项目根目录存在 `agents.md` 或 `AGENTS.md`，再完整读取。
3. 确保目标项目存在 `planning/` 和 `planning/process.md`；不存在时按共享规则创建。
4. 读取 `planning/prd.md`、已有架构与设计文档，以及相关代码；把 PRD 的术语、P0 User Story、产品行为决策、暂缓/Out of Scope 和测试观察点作为设计输入。
5. 如果 PRD 缺失，停止设计并询问用户是否能提供现成 PRD 或需求文档；按共享规则整理、确认并写入后，才继续。
6. 如果用户没有文档，提示先执行 `$spec`，不要猜测需求。
7. PRD 中已确认的产品决策、暂缓项和 Out of Scope 不得被技术方案静默覆盖；发生冲突时停止并询问用户。
8. 已有 App 的局部变更先检查相关代码；纯视觉或单组件改动不涉及接口时，说明本阶段可跳过。
9. 先完成整体方案，再进入切片和任务拆分；本阶段不拆 ticket、不分配 Worker、不开始编码。
10. 不自动进入下一阶段。

## 目标

在纵向切片前确认足够稳定的整体技术方向，避免切片依赖尚未决定的模块边界和核心接口。

## 输出

先向用户展示方案。只有用户确认后才写入。

`planning/architecture.md` 只保留：

- 技术选型
- 整体结构
- 关键依赖
- 已验证与未验证事项
- 最大技术风险
- 方案选择理由

`planning/design.md` 只保留整体设计所需内容：

- 页面、组件和模块职责
- 模块边界与依赖方向
- 数据与状态流向
- 核心数据结构以及模块间/对外接口骨架
- 错误处理和 Mock 数据规则
- 跨模块约束和测试边界候选；优先沿用 PRD 的测试观察点，新增或降低 seam 时说明理由
- 后续切片必须遵守的设计约束

本阶段不写：

- ticket 明细和 Agent 分工
- 逐切片测试命令
- 逐文件修改清单
- 实施进度和 Agent 执行记录

## 文档规则

- 只维护一个 `planning/design.md`。
- 不创建 designV2、designV3、design.md.md 或其他重复版本。
- 方案变化直接修改唯一文件，历史交给 Git。
- 不把执行记录写入 design.md。

## 完成条件

用户确认整体方案后：

1. 创建或更新 `planning/architecture.md`。
2. 创建或更新 `planning/design.md`。
3. 更新 `planning/process.md` 的当前状态并追加一行摘要。
4. 提示下一步使用 `$plan`，不要自动执行。
