---
name: implement
description: "按 ticket 阻塞图协调主 Agent、子 Agent 和质量验证完成开发。仅在用户显式调用时使用。"
disable-model-invocation: true
---

# 开发执行

## 执行前

1. 完整读取 `../workflow-rules.md`。
2. 如果目标项目根目录存在 `agents.md` 或 `AGENTS.md`，再完整读取。
3. 确保目标项目存在 `planning/` 和 `planning/process.md`；不存在时按共享规则创建。
4. 读取 `planning/prd.md`、`planning/design.md`、`planning/tickets/` 中的 ticket 状态，当前可执行 ticket 指向的相关代码，以及已有的 `planning/todos.md`。
5. 如果 PRD 缺失，停止开发并提示先执行 `$spec`。
6. 如果整体技术方案缺失，提示先执行 `$design`。
7. 如果 ticket 计划缺失，提示先执行 `$plan`。
8. 已有 App 的局部小改动没有 ticket 时，只读取需求简报或相关设计段落；仍应先确认执行范围。
9. 不读取无关 ticket、其他阶段 Prompt 或完整聊天记录。
10. 不修改已确认范围，不自动进入 `$verify`。
11. 不根据聊天记录猜测任务进度；以 ticket、`todos.md` 和实际产物为准。

## 执行前确认

启动任何 Agent、写入产品或测试文件、切换 ticket 批次之前，先向用户展示：

- 当前可执行的 ready ticket
- 执行模式：单 Agent 或多 Agent
- 每个 Agent 负责的 ticket 和文件范围
- 每个 ticket 的自然执行任务和当前执行者
- ticket 内每 12 个任务、主 Agent 每 4 个主控任务或约 45 分钟的注意力检查点
- 本轮预计运行的验证命令
- 本轮不会处理的范围

用户确认后才开始执行，并创建或更新 `planning/todos.md`。已确认批次内的编译、测试、ticket 状态更新、Todo 更新和进度记录不需要逐次重复确认；新增范围、接口变化或新 Agent 批次必须重新确认。

## Ticket 调度

1. 以 ticket 文件中的实际 `status` 和 `blocked_by` 为准，不凭聊天记录判断。
2. `ready` 表示所有 blocker 都已 `done`，可以开始。
3. `blocked`、存在未完成 blocker 或依赖图有环时，不得派发。
4. Worker 完成实现后，先报告 Handoff 摘要；主控把 ticket 标记为 `integration`，不能直接标记为 `done`。
5. 主控维护 integration frontier：在状态为 `integration` 的 ticket 中，选择接口稳定、文件没有被其他 Worker 占用且可以安全串联的子集。
6. 增量集成不要求等待所有 ticket 完成。主控可以先串联已完成的 0、1，同时让 2、3 继续执行。
7. 主 Agent 串联完成并运行集成冒烟后，交给质量验证的 `integration` 范围测试；通过后逐项确认验收标准，并在 ticket 的 `Acceptance result` 中记录证据和验收结论，结论为通过才把 ticket 标记为 `done`。
8. 质量验证失败时，将 ticket 退回 `in-progress` 或保持 `integration`，修复后重新串联和验证。
9. 同一文件、同一接口或同一状态源存在冲突的 ticket 必须串行。
10. `linear_chain` 非 `none` 的宽重构链默认使用单 Agent 顺序执行。
11. 没有 ready ticket 但仍有未完成 ticket 时，先检查是否有可执行的 integration frontier；没有则停止并报告阻塞。

## 模式选择

- 存在多个 `parallel_safe: true` 且文件边界不冲突的 ready ticket：使用多 Agent 模式。
- ticket 都是 `linear_chain`、文件冲突或接口尚未稳定：使用单 Agent 模式。
- 用户调用环境没有子 Agent 能力：使用单 Agent 模式，并明确说明。
- 单 Agent 模式下 ticket 的 `owner` 只作为建议，实际由主实现 Agent 执行；切换归属需在执行前确认。
- 无法判断时只问一个关键问题，不要自行扩大 Agent 数量。

Agent 数量上限：

- 单 Agent 模式：1 个实现 Agent + 1 个质量验证 Agent。
- 多 Agent 模式：1 个主控 + 2-3 个实现 Worker + 1 个质量验证 Agent。

用户确认执行模式后才创建 Agent。质量验证必须通过 model-invoked 的 `quality` Skill 调用，不能跳过。

## 执行任务与注意力检查点

`planning/todos.md` 只记录当前执行所需的状态：

```markdown
# 开发执行任务

## 主 Agent 执行状态
- 当前目标：
- 当前批次：
- 当前主控任务：
- 下一步具体动作：
- 主控任务累计：
- 上次主控检查时间：
- 待执行检查点：

## T02：ticket 标题
- 当前执行者：
- 当前任务：
- 下一步具体动作：
- 上次局部检查位置：

### 执行任务
- [x] T02-1 任务结果
- [ ] T02-2 任务结果
```

- 任务只按自然工作边界拆分，不为凑数硬拆；单 Agent 和 Worker 都使用同一任务清单。
- 每完成一个任务，更新状态并累计 ticket 内任务数；达到 12 个时在下一个安全边界执行局部检查。
- 每完成一个主控任务，更新主控任务累计；达到 4 个或距上次检查约 45 分钟时执行全局检查。
- 切换 ticket 时局部计数归零，主 Agent 计数跨 ticket 保留。
- 中途达到阈值时标记 `待执行检查点`，到安全边界立即执行，不打断正在运行的测试或文件修改。

检查前先更新 `todos.md` 的当前任务和下一步具体动作。检查后由主 Agent 更新计数、基线和续跑位置；只有主 Agent 可以写共享 `todos.md`。

局部检查输出：

```text
🛑 TICKET ATTENTION CHECKPOINT
- 触发原因：当前 ticket 已完成 12 个任务
- 原始 ticket 目标与文件边界：
- 已完成任务及实际验证：
- 剩余任务：
- 发现的偏差或遗漏：
- 恢复后的下一步：
```

全局检查输出：

```text
🛑 MAIN ATTENTION CHECKPOINT
- 触发原因：4 个主控任务 / 约 45 分钟
- 原始需求目标与冻结范围：
- 当前 ticket 与实际状态：
- 正在运行的 Worker / 质量验证：
- 已完成但未处理的事项：
- 发现的偏差或遗漏：
- 恢复后的下一步：
```

两种检查最后都必须输出：

```text
🔄 CONTEXT RESTORED
原始任务：...
当前位置：...
剩余事项：...
活跃事项：...
下一步：...
结论：按原计划继续 / 按纠偏后的计划继续 / 停止询问
```

恢复时不能机械执行检查前的下一步，必须确认它仍然符合最新 ticket、代码和验证结果。检查点可以纠正执行顺序和状态；新增需求、修改接口或 ticket 范围仍需用户确认。

## Quality Kickoff

每个 ticket 或同一批次的 ticket 开始前生成：

```text
### Quality Kickoff
- scope：ticket 或 integration
- 当前 ticket 或集成批次：
- 关键行为：
- 接口或测试边界（seam）：
- 允许修改的测试文件：
- 禁止修改的产品文件：
- 测试命令：
- 当前状态：
- 期望结果：
```

质量验证 Agent 使用新上下文时，只接收 Quality Kickoff、必要的项目规则、相关 design 章节、相关 ticket、当前代码和 diff。`integration` 范围还需要接收本次集成涉及的 ticket ID、接口变化和主链路范围。

## 单 Agent 模式

1. 展示执行范围和验证计划，取得用户确认。
2. 拆分当前 ticket 的自然执行任务并写入 `planning/todos.md`。
3. 创建 `scope: ticket` 的 Quality Kickoff，并调用 `quality` Skill；没有子 Agent 时记录为串行质量验证。
4. Bug 修复 ticket 先由质量验证写复现检查并确认修复前失败，再进入实现；其他 ticket 可直接实现。
5. 实现当前 ticket，只修改 ticket 允许的文件；每完成 12 个任务执行一次局部注意力检查。
6. 运行局部编译和最关键的冒烟测试。
7. 填写 Handoff 摘要，将 ticket 状态改为 `integration`。
8. 由同一个实现 Agent 完成主 Agent 的串联工作并运行集成冒烟；每完成 4 个主控任务或约 45 分钟执行一次全局注意力检查。
9. 创建 `scope: integration` 的 Quality Kickoff，让质量验证运行集成批次的主流程和回归检查。
10. 根据失败结果修复并重跑；同一个失败最多修复两轮，仍失败时停止并汇报。
11. 质量验证通过后逐项确认验收标准，写入 `Acceptance result` 证据和验收结论；结论为通过后将 ticket 标记为 `done`，再进入下一个 ready ticket。

纯视觉改动仍要走质量验证，但优先截图、渲染或冒烟检查；没有合理的单元测试边界（seam）时，说明原因。

## 多 Agent 模式

### 主控 Agent

主控负责：

- 读取 ticket 状态并维护 ready frontier。
- 读取 `integration` ticket 的 Handoff 摘要，维护 integration frontier。
- 按 ticket 的 `owner`、`parallel_safe` 和文件边界分配 Worker。
- 创建 `scope: ticket` 和 `scope: integration` 的 Quality Kickoff，并启动质量验证。
- 处理接口变更、文件冲突、模块串联和集成。
- 在集成安全时立即串联已完成子集，不等待所有 Worker 结束。
- 维护 `planning/todos.md`、任务计数、续跑快照和注意力检查点。
- 检查新需求是否越界；默认暂缓。
- 只由主控更新共享 ticket 状态、`planning/todos.md` 和 `planning/process.md`。
- 不重复开发已经分配给 Worker 的文件。

### Worker Prompt 模板

```text
你是 {ticket 对应的实现角色}。
先读取目标项目的 agents.md / AGENTS.md（如果存在）、planning/process.md、planning/design.md 对应章节和当前 ticket。

只负责：{ticket ID 和标题}
只允许修改：{ticket 中列出的文件或目录}
禁止修改：PRD、接口契约、其他 ticket、测试文件和其他 Agent 的文件
接口依据：{design.md 对应章节}
验证命令：{ticket 中的验证方式}
完成标准：{ticket 的验收标准}
执行任务：{todos.md 中当前 ticket 的任务清单}

每完成 12 个 ticket 内任务，在安全边界执行局部注意力检查：
重读当前 ticket 的验收标准、Out of scope、文件边界和相关 design 章节，检查是否做偏、漏做或越界。
检查后报告 CONTEXT RESTORED：原始任务、当前位置、剩余事项和恢复后的下一步。
达到阈值时先标记待检查，不打断正在运行的命令。

遇到接口不清、依赖未完成或阻塞超过 10 分钟，停止并汇报，不要猜。
完成后报告 Handoff：ticket ID、实现摘要、修改文件、接口或契约变化、本地验证、验收标准逐项自验结果与证据、请求串联的内容、集成前置条件、风险。
```

### 多 Agent 执行顺序

1. 主控计算 ready frontier，展示本轮 Worker 和质量验证计划，取得用户确认。
2. Bug 修复 ticket 先由质量验证写复现检查并确认修复前失败，再启动对应 Worker。
3. 其他 ticket 同时启动本轮 Worker，并运行 `scope: ticket` 的质量验证。
4. Worker 实现 ticket，只修改自己的文件范围，并运行局部编译、冒烟和必要测试；每完成 12 个 ticket 内任务执行局部注意力检查并报告续跑位置。
5. Worker 完成并提交 Handoff 摘要后，主控把 ticket 标记为 `integration`，再计算 integration frontier。
6. 主控选择可安全串联的 ticket 子集，完成接口对接、文件合并和集成冒烟；其他 Worker 可以继续执行。
7. 主控创建 `scope: integration` 的 Quality Kickoff，让质量验证测试本次集成批次，不修改产品代码。
8. 质量验证通过后，主控逐项确认验收标准并写入对应 ticket 的 `Acceptance result`；验收结论为通过时将 ticket 标记为 `done`；失败则退回修复并重新集成。
9. 主控每完成 4 个主控任务或距上次检查约 45 分钟，执行全局注意力检查；检查前保存续跑快照，检查后恢复明确下一步。
10. 出现新的 ready ticket 时，先展示下一批计划，确认后再派发。
11. 所有 ticket 完成后停止当前批次；最终完整主流程和验收由 `$verify` 重新执行。
12. 同一个失败最多修复两轮；仍失败时停止并汇报实际结果。

## 测试边界

- 新功能不强制完整 TDD，不要求每个行为先写失败测试。
- Bug 修复 ticket 必须先写复现失败的测试或可执行检查，确认在修复前失败，再修改产品代码。
- 质量验证可以准备契约和回归检查，但不得为尚未完成的行为批量编写想象出来的测试。
- 测试优先通过公共测试边界（public seam）观察行为；不 mock 内部协作者，不依赖私有方法或内部调用次数。
- 预期值必须来自 PRD、design、已知样例或独立事实源，不能用实现自身的逻辑重算。
- 只 mock 外部系统边界；能用真实测试数据库或真实组件时优先使用。

## 文件所有权

- 实现 Agent 只修改当前 ticket 允许的产品文件。
- 质量验证 Agent 只修改测试、测试数据和测试脚本。
- 主控负责协调、接口、集成胶水代码和已完成 ticket 的集成修改。
- 主控不能修改 Worker 正在负责的文件。
- 主控将 ticket 标记为 `integration` 后，才能接管其文件进行串联。
- 同一文件不能同时分配给两个 Agent。

## 进度记录

每完成一个 ticket、一次用户确认或遇到关键阻塞时，更新 `planning/process.md`：

- 更新当前状态。
- 追加一行简短摘要。
- 不为每个小函数、每次测试或每个文件修改单独记录。
- 同时更新对应 ticket 的 `status`。
- 每完成一个开发任务或主控任务时，更新 `planning/todos.md`，不写 `process.md`。
- 每次注意力检查后，只在 `process.md` 追加一行检查结论。

## 完成条件

所有当前批次 ticket 完成后停止并汇报，不自动进入 `$verify`。

已有 App 的小改动完成后，提示用户进行针对性验证或显式调用 `$verify`。
