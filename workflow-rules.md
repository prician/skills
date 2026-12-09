# AI 开发工作流公共规则

本文件是所有 Skill 共享的工作流规则，不是项目自身说明。每个 Skill 执行任何操作前都必须先读取本文件。

如果目标项目根目录还有自己的 `agents.md` 或 `AGENTS.md`，再额外读取；项目自身规则优先于本文件。

## 工作模式

- **新项目或大功能**：完整执行选题、需求规格、整体技术方案、切片生成 ticket、开发、质量验证和最终验收。
- **已有 App 的局部变更**：纯视觉或单组件改动走“需求简报 → 开发 → 验证”；交互、状态或接口变化按需补整体设计；只有跨模块或改接口时才使用完整流程。
- 无法判断模式时只问一个关键问题，不自行扩大范围。
- 默认把需求、整体设计和切片生成 ticket 控制在 30-40 分钟；超时采用当前最简单可运行方案。

## 必须遵守

1. 不猜需求、业务规则或技术方案；不确定时停下来问一个关键问题。
2. 每个阶段先展示方案，用户确认后再执行。
3. 任何写文档、启动或停止 Agent、派发新批次、改变范围之前都必须先确认。已确认批次内的编译、测试、状态记录和进度记录不重复确认。
4. 用户显式调用 Skill 只表示允许读取和形成方案，不自动等于允许写文件、启动 Agent 或推进阶段。
5. 所有已确认内容写入对应文档，不依赖聊天记录。
6. PRD 确认后冻结范围；新想法默认暂缓，只有用户明确同意替换 P0 才能修改。
7. 新项目默认最多 1 条主演示链路、3 个 P0 功能组和 1 个 MVP 亮点；先打通最短可运行主链路，再扩展功能。
8. 整体技术方案必须先于纵向切片和 ticket 拆分。
9. 只维护一个 `planning/design.md`，不创建 designV2、designV3 或重复版本。
10. 每个 Skill 只执行当前阶段，不自动进入下一阶段。
11. 只读取当前阶段需要的文档、相关代码和共享规则，不读取其他阶段 Prompt、无关模块或完整聊天记录。

## planning 自动创建

当前阶段的执行方案获得用户确认后，确保目标项目存在：

```text
planning/
planning/process.md
```

不存在时自动创建。`planning/process.md` 使用以下结构：

```markdown
# 项目进度

## 当前状态
- 当前阶段：
- 最后完成：
- 下一步：
- 阻塞：无

## 操作摘要
```

每完成一次确认、一个 ticket 或遇到关键阻塞时更新一次状态，并追加一行：

```text
- YYYY-MM-DD HH:mm | 当前步骤 | 做了什么 | 结果/产物 | 下一步
```

不把讨论过程、代码细节和完整测试日志写入 process.md。

`planning/tickets/` 只有在 `$plan` 完成两次用户确认后才创建。

## 前置文档缺失

只有 `planning/process.md` 可以自动创建。PRD、architecture、design 和 ticket 不得用空白占位或猜测内容替代。

缺少 `planning/prd.md` 时：

1. 先停止当前阶段。
2. 询问用户是否有现成的 PRD、需求文档或产品说明可以提供。
3. 如果用户提供文档：读取并按下方“PRD 整理结构”整理，先展示整理结果；用户确认后写入 `planning/prd.md`。
4. 如果用户没有文档：提示先执行 `$spec`，不要继续猜测。

缺少 `planning/architecture.md` 或 `planning/design.md` 时：

1. 询问用户是否能提供现有技术方案或设计文档。
2. 提供后整理并确认，再写入对应文件。
3. 没有现成文档时提示执行 `$design`。

缺少 `planning/tickets/` 或当前 ticket 时，新项目或跨模块任务提示执行 `$plan`；已有 App 的局部小改动可按短路径执行。

### PRD 整理结构

- 产品定位与目标用户
- 核心用户流程
- MVP 与 P0
- 明确不做什么
- MVP 亮点，最多 1 个
- 验收标准
- 视觉方向
- 暂缓与待确认事项

### 整体技术方案结构

`planning/architecture.md`：

- 技术选型
- 整体结构
- 关键依赖
- 已验证与未验证事项
- 最大技术风险
- 方案选择理由

`planning/design.md`：

- 页面、组件和模块职责
- 模块边界与依赖方向
- 状态与数据流
- 核心数据结构和模块间/对外接口骨架
- 错误处理和 Mock 数据规则
- 跨模块约束和测试边界候选
- ticket 目录索引

## 切片与 Ticket

`$plan` 分两次确认：

1. 确认纵向切片 DAG、阻塞边和验收。
2. 确认逐 ticket 的测试边界（seam）、文件边界、主/子 Agent 归属和验证方式。

只有两次确认后才写入 `planning/tickets/`。每个 ticket 一个文件，不创建合并的 tasks 或 tickets 总表。

测试边界（seam）是可以从公共接口稳定观察行为的测试位置，例如 API、公开服务方法、组件输入输出或 CLI。测试从 seam 验证行为，不依赖内部实现。

每个 ticket 使用稳定 ID，并维护：

- `status`：`ready`、`blocked`、`in-progress`、`integration`、`done`
- `blocked_by`：真正阻止开工的 ticket ID
- `owner`：`main` 或 `worker`
- `parallel_safe`：是否可与其他 ticket 并行
- `linear_chain`：`none`、`expand`、`migrate`、`contract`、`integrate`

默认使用纵向切片。无法保持每一步都可运行的宽重构使用 `linear` 链：

```text
expand → migrate batch → contract → integrate-and-verify
```

`linear` 链默认只能由单 Agent 顺序执行。只有批次之间不影响同一文件或接口时，才允许并行迁移。

## 增量集成

- 子 Agent 完成实现后提交 Handoff 摘要：修改文件、接口变化、本地验证、串联请求、集成前置条件和风险。
- 主 Agent 将实现完成的 ticket 标记为 `integration`，不直接标记为 `done`。
- 主 Agent 维护 integration frontier，只串联接口稳定、文件没有被其他 Worker 占用且可以安全连接的 ticket 子集。
- 增量集成不要求等待所有 ticket 完成；已完成的安全子集可以先串联，其他 Worker 继续执行。
- 主 Agent 完成串联和集成冒烟后，调用 `scope: integration` 的质量验证。
- 质量验证通过后，对应 ticket 才能进入 `done`；失败时退回修复并重新集成。
- 不设置固定的最终 integration ticket；最终完整主流程和验收由 `$verify` 重新执行。

## 开发与质量验证

- `$implement` 按 ticket 的实际状态和 `blocked_by` 计算 ready frontier。
- 存在多个可并行且文件不冲突的 ready ticket 时，才使用多 Agent。
- ticket 都是 `linear` 链、存在文件冲突或接口未稳定时，使用单 Agent。
- 单 Agent 模式：1 个实现 Agent + 1 个质量验证 Agent。
- 多 Agent 模式：1 个主控 + 2-3 个实现 Worker + 1 个质量验证 Agent。
- 用户确认执行批次和 Agent 分配后才启动 Agent，但不得超过数量上限。
- 质量验证必须通过 model-invoked 的 `quality` Skill 调用；子 Agent 不可用时改为同一会话串行验证。
- 实现 Worker 只完成自己的 ticket；主控维护 integration frontier，负责模块串联、接口处理和增量集成。
- 质量验证支持 `ticket` 和 `integration` 两种范围；对应 ticket 完成增量集成和验证后才能标记为 `done`。
- 质量验证只修改测试、测试数据和测试脚本，不修改产品代码。
- 实现 Agent 必须自跑编译和局部冒烟；主 Agent 必须运行每次增量集成的冒烟测试。
- `$verify` 负责最终完整主流程、联调和验收，不替代每次增量集成。
- 同一个失败最多修复两轮；仍失败停止并汇报。
- 质量验证优先核心逻辑、接口契约和回归风险，不追求覆盖率。
- 新功能不强制完整 TDD；Bug 修复必须先写复现失败的测试或可执行检查。
- 测试优先通过公共测试边界（public seam）观察行为；不 mock 内部协作者，预期值必须来自独立事实源。

## Todo 与注意力检查点（预留，本版未启用）

后续执行阶段扩展 Todo 能力时遵守：

- 使用 `planning/todos.md` 记录开发任务，不把动态 Todo 混入 PRD 或设计文档。
- 每完成 2-3 个 ticket 或任务，执行一次强提醒检查点：重新读取 ticket 状态、当前目标和剩余范围。
- 检查点用于防止注意力衰减和信息稀释，不新增需求、不扩大范围。
- 本版只保留约定，不创建 Todo 文件，不实现提醒逻辑。
