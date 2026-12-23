# Workflow Skills

面向 Codex、Claude Code 和 omp 的轻量开发工作流。

每个阶段先展示方案，确认后再写文件或启动 Agent，开发任务按 ticket 依赖图执行。

## 特性

- 6 个阶段 Skill，覆盖选题、规格、整体方案与切片、开发、质量验证和验收；另有只读的 `$ask-prician` 提示下一步
- 新项目和已有 App 局部迭代使用不同路径
- 共享 `workflow-rules.md`，避免每个 Skill 重复维护
- 当前阶段确认后自动创建 `planning/` 和 `planning/process.md`
- PRD、整体设计或 ticket 缺失时先询问用户，不自行编造
- PRD 确认后可选择 Dribbble 风格参考，提供 3-5 个设计链接
- 切片写成 ticket，并记录 `Blocked by`
- `$implement` 按 ticket 状态调度单 Agent 或多 Agent，并创建质量验证 Agent
- ticket 完成后可增量串联，不必等待全部开发结束
- 质量验证可并行运行，失败后自动修复并重跑，同一失败最多两轮
- ticket 内每 12 个任务执行局部注意力检查，主 Agent 每 4 个主控任务或约 45 分钟执行全局检查
- 注意力检查点强制保存续跑快照、重读目标和检查偏差，再恢复明确下一步
- 忘记当前进度时可调用 `$ask-prician`，读取 planning 状态并提示下一步，不修改文件

## Skills

| Skill | 用途 |
|---|---|
| `$choose` | 比较题目并辅助确定最终选题 |
| `$spec` | 梳理需求、PRD、已有应用变更简报和视觉方向 |
| `$plan` | 先确认整体技术方案、模块边界和核心接口，再生成纵向切片 DAG 并为每个 ticket 生成独立执行文件 |
| `$implement` | 按 ticket 阻塞图协调主 Agent、子 Agent 和质量验证完成开发 |
| `$quality` | 独立编写并运行针对性测试、契约测试和关键回归检查 |
| `$verify` | 执行最终联调、回归、验收和演示检查 |
| `$ask-prician` | 读取 planning 进度和产物，提示下一步该调用哪个 Skill |

## 版本

- **v1**：支持从选题、需求、设计、切片、开发、质量验证到验收的基础闭环，并提供单/多 Agent 开发。
- **v2**：将整体设计前置，加入依赖切片、tickets 和任务图调度。
- **v2.1**：加入 ticket 内任务与主 Agent 双维度注意力检查点、续跑快照和上下文恢复。
- **v2.2**：新增只读 `$ask-prician`，用于恢复当前进度并提示下一步 Skill。
- **v2.3**：升级需求规格流程，加入 frontier 访谈、User Stories、术语和验收追溯。
- **v2.4**：改为依赖纵向切片直达独立验收，开发 Agent负责单测与全量测试门禁，质量 Agent按批次做粗粒度验收。
- **v2.5**：合并 `$design` 与 `$plan`；`$plan` 按「整体技术方案 → 纵向切片 DAG → 逐 ticket 明细」三个阶段推进，消除两者的职责重叠。
- **v2.6（当前）**：支持 omp；可直接通过 omp marketplace 安装，Skill 调用、自动调用和下一步提示按宿主语法输出。

## 工作流

### 新项目

```text
→ $choose
→ $spec
→ $plan
→ $implement
→ $verify
```

`$implement` 会在执行过程中通过 model-invoked 的 `$quality` 完成质量验证。

### 已有 App 的局部变更

纯视觉或单组件改动：

```text
→ $spec
→ $implement
→ $verify
```

涉及交互、状态或接口变化时按需插入 `$plan` 的整体方案阶段；需要跨模块并行时再继续到切片与 ticket。

PRD 主体确认后，Skill 会询问是否需要设计风格建议；需要时从 Dribbble 提供 3-5 个参考，用户最终确认后写入 PRD。

### 忘记当前进度

任何阶段都可以调用 `$ask-prician`。它读取 `planning/process.md`、ticket 状态和关键产物，只告诉你当前阶段和下一步该调用哪个 Skill，不会修改文件或自动推进流程。

## 整体方案与切片

`$plan` 分三个阶段，每段获得确认后才继续：

1. 整体技术方案：确认后写入 `planning/architecture.md` 和 `planning/design.md`。
2. 纵向切片 DAG：确认阻塞边和验收标准。
3. 逐 ticket 明细：确认每个 ticket 的文件边界、主/子 Agent 归属和验证方式。

阶段三确认后在 `planning/tickets/` 中为每个 ticket 创建独立文件，不创建合并的 tasks 或 tickets 总表。主 Agent 只派发所有 blocker 都已完成的 ticket。

宽重构使用 `expand → migrate → contract → integrate-and-verify` 的 `linear` 链，不强行制造可独立演示的中间切片；这类工作默认由单 Agent 顺序执行。

### 增量集成

子 Agent 完成 ticket 后提交 Handoff 摘要。主 Agent 可以把接口稳定、文件不冲突的已完成子集先串联，其他 Worker 继续执行；串联后交给质量验证的 `integration` 范围测试。最终完整主流程仍由 `$verify` 重新验收。

## 自动创建的文件

工作流会在阶段确认后创建 `process.md`，并在 `$implement` 执行方案确认后创建 `todos.md`：

```text
planning/
├── process.md
└── todos.md
```

其他文档只在信息足够并得到用户确认后生成：

```text
planning/
├── prd.md
├── architecture.md
├── design.md
├── tickets/
│   ├── 01-*.md
│   └── 02-*.md
├── process.md
└── todos.md
```

如果 PRD、架构或设计文档缺失，Skill 会先询问用户是否能提供现成文档。不会创建空白占位内容并假装已经完成。

## 开发与质量验证

`$implement` 支持两种执行模式：

### 单 Agent

```text
1 个实现 Agent + 1 个质量验证 Agent
```

适用于已有 App 的小需求、单组件迭代、宽重构链，以及无法安全并行的 ticket。

### 多 Agent

```text
1 个主控 + 2-3 个实现 Worker + 1 个质量验证 Agent
```

只用于多个 ready ticket 可以并行且文件边界不冲突的场景。

质量验证 Agent 独立运行针对性测试、契约测试和关键回归，不修改产品代码。新功能不强制完整 TDD；Bug 修复必须先写复现失败的测试或可执行检查。

### 注意力检查点

`$implement` 会为每个 ticket 拆分自然执行任务，并在 `planning/todos.md` 中维护任务状态和续跑位置。ticket 内每完成 12 个任务执行局部检查；主 Agent 每完成 4 个主控任务或约 45 分钟执行全局检查。检查前保存续跑快照，检查时重读目标、范围和实际状态，检查后恢复明确下一步，防止长任务中的注意力衰减和目标漂移。

## 安装

```bash
git clone https://github.com/prician/skills.git
cd skills
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
cp -R choose spec plan implement quality verify ask-prician \
  "${CODEX_HOME:-$HOME/.codex}/skills/"
cp workflow-rules.md "${CODEX_HOME:-$HOME/.codex}/skills/"
```

所有 Skill 必须和 `workflow-rules.md` 放在同一级目录。安装后重新打开 Codex 会话：

```text
$spec
```

### Claude Code

```bash
claude plugin marketplace add prician/skills
claude plugin install ai-dev-workflow-skills@prician
```

### omp

```bash
omp plugin marketplace add prician/skills
omp plugin install ai-dev-workflow-skills@prician
```

Claude Code 使用 `/choose`、`/spec` 等斜杠命令；Codex 使用 `$choose`、`$spec`；omp 使用 `/skill:choose`、`/skill:spec`（模型自动调用读取 `skill://choose`、`skill://quality`）。

下文的 `$choose`、`$spec` 等表示 Skill 名称；实际调用语法按当前宿主输出，见 `workflow-rules.md` 的「Skill 调用方式」。

## 目录结构

```text
.
├── workflow-rules.md
├── choose/
│   ├── SKILL.md
│   └── agents/openai.yaml
├── spec/
├── plan/
├── implement/
├── quality/
├── verify/
└── ask-prician/
```

`workflow-rules.md` 是所有 Skill 共享的工作流规则。每个 Skill 执行前都会先读取它（相对该 Skill 的 `SKILL.md` 所在目录）。

## 设计原则

- 不猜需求：不确定时按当前 frontier 成组提问，并为每题给出推荐答案
- 确认后执行：阶段动作、文件写入和新 Agent 批次先展示再执行
- 范围冻结：PRD 确认后，新需求默认暂缓
- 先整体后切片：整体技术方案先于 ticket 拆分
- 先主链路：优先打通最短可运行流程，再扩展功能
- 单一契约源：`design.md` 管接口和约束，ticket 管执行状态
- 最小上下文：子 Agent 只读取自己的 ticket 和相关契约
- 如实汇报：未验证、失败和阻塞项必须单独列出

## 适用场景

适合：

- 实现产品 MVP
- 已有项目的小功能或单组件迭代
- 需要多个 Agent 并行开发的独立模块
- 希望开发过程中自动包含质量验证的工作流

不适合：

- 需要完整企业级审批流程的项目
- 没有明确需求边界的大型重构
- 需要长期多人协作和复杂发布治理的项目

## License

MIT
