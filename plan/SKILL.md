---
name: plan
description: "先确认整体技术方案与核心接口，再拆成带阻塞依赖的纵向切片，并为每个 ticket 生成独立执行文件。仅在用户显式调用时使用。"
disable-model-invocation: true
---

# 整体方案与切片计划

## 执行前

1. 完整读取 `../workflow-rules.md`（相对本 `SKILL.md` 所在目录）。
2. 如果目标项目根目录存在 `agents.md` 或 `AGENTS.md`，再完整读取。
3. 确保目标项目存在 `planning/` 和 `planning/process.md`；不存在时按共享规则创建。
4. 读取 `planning/prd.md`、已有的 `planning/architecture.md`、`planning/design.md`、`planning/tickets/` 和相关代码；把 PRD 的 P0 User Story、验收标准、Deferred ID、Out of Scope 和测试观察点作为输入。
5. 如果 PRD 缺失，停止本阶段，询问用户是否能提供现成 PRD 或需求文档；按共享规则整理、确认并写入后才继续；用户没有文档时提示先执行 `spec` Skill（按当前宿主给出调用语法），不要猜测需求。
6. PRD 中已确认的产品决策、暂缓项和 Out of Scope 不得被技术方案静默覆盖；发生冲突时停止并询问用户。
7. 已有 App 的单个组件迭代且不涉及跨模块依赖或接口变化时，可以跳过本阶段。
8. 本 Skill 按三个阶段推进：整体技术方案 → 纵向切片 DAG → 逐 ticket 细化。每一段都必须先展示，等用户确认后再进入下一段。
9. 本阶段只做方案、切片、ticket 和执行计划，不写产品代码，不自动进入开发。
10. 所有写入、生成 ticket 和 Agent 分配方案都必须先展示并取得用户确认。

## 目标

先确认足够稳定的整体技术方向和核心接口，避免切片依赖尚未决定的模块边界；再把已确认需求和技术边界变成可计算的 ticket DAG：主 Agent 能根据阻塞关系找到可开工任务，子 Agent 能只读取一个 ticket 和相关上下文完成工作。

## 阶段一：整体技术方案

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

阶段一不写：

- ticket 明细和 Agent 分工
- 逐切片测试命令
- 逐文件修改清单
- 实施进度和 Agent 执行记录

文档规则：

- 只维护一个 `planning/design.md`。
- 不创建 designV2、designV3、design.md.md 或其他重复版本。
- 方案变化直接修改唯一文件，历史交给 Git。
- 不把执行记录写入 design.md。

阶段一完成后，向用户展示整体方案并等待确认。确认后创建或更新 `planning/architecture.md`、`planning/design.md`，更新 `planning/process.md`，再进入阶段二。

## 阶段二：纵向切片 DAG

先把 PRD 拆成纵向切片，不按前端、后端、数据库横向拆。

每个切片至少包含：

- 稳定 ID，例如 `T01`
- 标题
- 用户可见结果
- 追溯的 User Story ID
- 验收标准
- `Blocked by`
- 初始状态：`ready` 或 `blocked`
- 是否有 `linear` 宽重构链
- 生命周期：`ready/blocked → in-progress → verifying → done`

切片规则：

1. 默认每个切片贯穿完成该用户行为所需的各层，能够独立演示或验证。
2. 第一个可开工切片优先形成 walking skeleton：用最小实现跑通从入口到结果的最短端到端主链路，先确认各层能串起来，再扩展功能。
3. 以 3-6 个切片为软目标，实际数量以每个切片能否在一个 fresh context 内完成为准。
4. 只有真正阻止开工的 ticket 才写入 `Blocked by`，不要把所有相关内容都算作阻塞。
5. 存在同一文件、同一接口或同一状态源修改时，增加顺序边，让后片直接基于前片已验收的实现开发，不能假装可以并行。
6. 所有 blocker ID 必须存在，依赖图不能有环，至少有一个 `ready` 节点。
7. 宽重构使用 `linear` 链：先 expand，再分批迁移，最后 contract，并增加最终回归验证步骤；这条链不承诺每个中间 ticket 都能独立演示，但每个迁移批次必须保持现有行为不回归。

宽重构的典型例子：

- 全库重命名字段或符号
- 统一共享类型或数据协议
- 批量替换接口调用方式

这类工作不强行做普通纵向切片。`linear` 链默认只能由单 Agent 顺序执行，只有批次彼此独立且不影响同一文件时，才允许并行迁移。

阶段二完成后，向用户展示：

- 最短可演示主链路
- walking skeleton
- 全部切片及其 ID、结果、验收、`Blocked by`
- P0、Deferred ID 与 Out of Scope
- `linear` 链和原因

等待用户确认。用户未确认前，不进入阶段三，也不写 ticket。

## 阶段三：逐切片细化并生成 ticket

只有阶段二确认后，才逐切片补齐执行信息。

每个 ticket 至少确定：

- 建议归属：主 Agent 或子 Agent
- 是否可并行以及原因
- 开发单测边界：ticket 内由实现 Agent编写的单测文件和行为范围；完成后必须运行全量单测
- 独立验收边界：质量 Agent优先验证的契约、集成、关键流程或回归行为；不重复逐 ticket运行全量单测
- 测试边界（seam）：可从公共接口稳定观察行为的测试位置；优先沿用 PRD 的测试观察点，新增或降低 seam 时说明理由并重新确认
- 验证方式或测试命令
- 允许修改的文件或目录
- 禁止修改的文件
- 需要读取的 design 契约章节
- Definition of Done
- 明确不做什么

细化规则：

1. 每个 ticket 必须能在一个 fresh context 内完成；超出时继续拆分。
2. 子 Agent ticket 必须有明确文件边界，且不能与正在并行的其他 ticket 交叉。
3. 无法保证文件隔离或接口稳定的工作必须拆分或标记为串行，不由主 Agent默认编写串联代码。
4. `linear` 链、同文件冲突和接口未冻结的任务必须标记为不可并行。
5. ticket 引用对应 User Story、Acceptance Criteria 和 `planning/design.md` 的契约章节，不复制完整接口内容。
6. ticket 不写会快速过期的实现步骤或大段代码；需要保留的决策片段除外。
7. 同一个 ticket 只能有一个核心用户结果。
8. 实现 Agent完成实现、开发单测和全量单测后进入 `verifying`。质量 Agent按批次独立验证粗粒度行为，主 Agent逐项确认验收标准后，才能进入 `done`。
9. Deferred 项不进入当前 ticket；要恢复必须先更新 PRD 并获得用户确认。

阶段三完成后，向用户展示：

- ticket 文件清单
- 每个 ticket 的建议归属和并行性
- 文件冲突与串行约束
- 需要写入或更新的文件

再次等待用户确认。用户未确认前，不创建或修改任何 ticket 文件。

## Ticket 文件格式

确认后，在 `planning/tickets/` 下为每个 ticket 创建独立文件，不创建合并的 tasks 或 tickets 总表。

文件名使用 `NN-slug.md`，按依赖顺序编号，编号从 `01` 开始。

```markdown
---
id: T01
status: ready
blocked_by: []
owner: main
parallel_safe: true
linear_chain: none
---

# T01: Ticket 标题

## What to build

从用户或调用方视角描述这个 ticket 完成后可观察到的结果。

## Acceptance criteria

- [ ] 验收标准 1
- [ ] 验收标准 2

## Verification

- 测试边界（seam）：
- 开发单测范围：
- 独立验收范围：
- 验证方式或命令：

## File boundary

- 允许修改：
- 禁止修改：

## Context

- design 契约章节：
- User Story：
- Acceptance Criteria：
- 其他上下文：

## Out of scope

- 本 ticket 明确不做的事项

## Handoff

- 实现摘要：
- 修改文件：
- 接口或契约变化：
- 开发单测与全量单测结果：
- 验收标准逐项自验结果与证据：
- 依赖接口的验收状态：
- 风险：

## Acceptance result

- [ ] AC1：通过 / 失败
  - 证据：
- 验收结论：通过 / 不通过
- 主 Agent确认：
```

状态只使用 `ready`、`blocked`、`in-progress`、`verifying`、`done`。

`linear_chain` 使用 `none`、`expand`、`migrate`、`contract`、`integrate`。

## 完成条件

用户确认 ticket 明细后：

1. 创建 `planning/tickets/`，并按 ticket 拆分文件。
2. 在 `planning/design.md` 中维护 ticket 目录索引，只链接 ticket 文件，不复制 ticket 内容。
3. 更新 `planning/process.md` 的当前状态并追加一行摘要。
4. 提示下一步使用 `implement` Skill，并按当前宿主给出调用语法（见 `../workflow-rules.md`），不要自动执行。

## 禁止事项

- 不跳过阶段一直接切片或创建 ticket。
- 不绕过已确认的整体技术方案。
- 不设计多个并行版本。
- 不为并行增加没有必要的 Agent。
- 不在用户确认前创建 ticket 或启动后续执行。
- 不写产品代码，不自动进入开发或下一阶段。
