---
name: slice
description: "把已确认 PRD 拆成纵向切片、依赖和并行开发计划。仅在用户显式调用时使用。"
disable-model-invocation: true
---

# MVP 切片与并行计划

## 执行前

1. 完整读取 `../workflow-rules.md`。
2. 如果目标项目根目录存在 `agents.md` 或 `AGENTS.md`，再完整读取。
3. 确保目标项目存在 `planning/` 和 `planning/process.md`；不存在时按共享规则创建。
4. 读取 `planning/prd.md`。
5. 如果 PRD 缺失，停止切片并询问用户是否能提供现成 PRD 或需求文档；按共享规则整理、确认并写入后，才继续。
6. 如果用户没有文档，提示先执行 `$requirements`，不要自行生成 PRD。
7. 已有 App 的单个组件迭代可以跳过本阶段。

## 目标

把 PRD 拆成可在有限时间内逐步验收的纵向切片，不按前端、后端、数据库横向拆。

## 输出

先向用户展示，确认后写入 `planning/design.md` 的“MVP 切片与并行计划”部分，不新增 tasks.md 或 plan.md。

计划至少包含：

1. 一条最短可演示主链路。
2. 3-6 个纵向切片，每个写清用户可见结果、依赖、验收标准、测试 seam 和 QA 启动条件。
3. 第一个 walking skeleton，并明确前 50% 开发时间先跑通什么。
4. P0 与暂缓范围。
5. 建议的 Agent 分工和文件所有权，默认最多 3 个开发 Worker 和 1 个 QA。
6. 每个切片开始时生成 QA Kickoff，让 QA 与开发同时启动。

## 禁止事项

- 不写完整技术架构。
- 不展开函数、数据库表或 API 字段。
- 不设计多个并行版本。
- 不为了并行增加没有必要的 Agent。

## 完成条件

只有用户确认切片后：

1. 创建或更新 `planning/design.md`。
2. 更新 `planning/process.md` 的当前状态并追加一行摘要。
3. 提示下一步使用 `$design`，不要自动执行。
