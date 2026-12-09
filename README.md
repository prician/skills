# Workflow Skills

一套面向 Codex 和 Claude Code 的轻量 AI 开发工作流 Skill，用于把产品想法从选题、需求、切片、设计推进到开发、自动 QA 和最终验收。

这套 Skill 的重点不是增加流程数量，而是减少无效上下文、控制范围膨胀，并让开发 Agent 在内部自动协调测试。

## 特性

- 7 个可独立调用的阶段 Skill
- 新项目和已有 App 局部迭代使用不同路径
- 共享工作流规则，避免每个 Skill 重复维护
- 目标项目自动创建 `planning/` 和 `planning/process.md`
- PRD、架构或设计缺失时先询问用户，不自行编造
- PRD 确认后可选择 Dribbble 风格参考，自动提供 3-5 个设计链接
- `$develop` 自动创建开发和 QA Agent
- QA 与开发并行运行，失败自动修复并重跑，最多两轮
- 每个阶段只读取当前任务需要的文档和代码

## Skills

| Skill | 用途 |
|---|---|
| `$choose` | 比较题目并辅助确定最终选题 |
| `$requirements` | 梳理需求、PRD、已有应用变更简报，以及可选的 Dribbble 风格参考 |
| `$slice` | 把 PRD 拆成纵向切片、依赖和 QA 启动条件 |
| `$design` | 确认技术架构、接口契约、文件所有权和测试 seam |
| `$develop` | 自动协调开发 Agent 和 QA Agent 完成开发 |
| `$qa` | 编写并运行针对性测试；可被 `$develop` 自动调用 |
| `$verify` | 执行最终联调、回归、验收和演示检查 |

## 工作流

### 新项目

```text
$choose
→ $requirements
→ $slice
→ $design
→ $develop
→ $verify
```

### 已有 App 的局部变更

纯视觉或单组件改动：

```text
$requirements
→ $develop
→ $verify
```

涉及交互、状态或接口变化时，按需插入 `$design`。

PRD 确认后，Skill 会询问是否需要设计风格建议；需要时从 Dribbble 提供 3-5 个参考，用户确认后写入 PRD。

## 自动创建的文件

Skill 会在目标项目中自动创建：

```text
planning/
└── process.md
```

其他文档只在信息足够并得到用户确认后生成：

```text
planning/
├── prd.md
├── architecture.md
├── design.md
└── process.md
```

如果 PRD、架构或设计文档缺失，Skill 会先询问用户是否能提供现成文档。不会创建空白占位内容并假装已经完成。

## 开发与 QA

`$develop` 支持两种模式：

### 单开发 Agent

```text
1 个主开发 Agent + 1 个 QA
```

适用于已有 App 的小需求、单组件或单卡片迭代。

### 多 Agent

```text
1 个主控 + 2-3 个开发 Worker + 1 个 QA
```

适用于新项目或可以拆成多个独立模块的大功能。

QA 在开发开始时同步启动。开发 Agent 负责实现和主流程冒烟测试，QA 负责针对性单元测试、组件测试、接口契约测试和关键回归。

## 安装

```bash
git clone https://github.com/prician/skills.git
cd skills
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
cp -R choose requirements slice design develop qa verify \
  "${CODEX_HOME:-$HOME/.codex}/skills/"
cp workflow-rules.md "${CODEX_HOME:-$HOME/.codex}/skills/"
```

所有 Skill 必须和 `workflow-rules.md` 放在同一级目录。安装后重新打开 Codex 会话：

```text
$requirements
```

### Claude Code

```bash
claude plugin marketplace add prician/skills
claude plugin install ai-dev-workflow-skills@prician
```

Claude Code 使用 `/choose`、`/requirements` 等斜杠命令；Codex 使用 `$choose`、`$requirements`。

## 目录结构

```text
.
├── workflow-rules.md
├── choose/
│   ├── SKILL.md
│   └── agents/openai.yaml
├── requirements/
├── slice/
├── design/
├── develop/
├── qa/
└── verify/
```

`workflow-rules.md` 是所有 Skill 共享的工作流规则。每个 Skill 执行前都会先读取它。

## 设计原则

- 不猜需求：不确定时只问一个关键问题
- 范围冻结：PRD 确认后，新需求默认暂缓
- 先主链路：前 50% 开发时间优先打通可演示流程
- 最小上下文：只读取当前阶段需要的文档和相关代码
- 单一设计文档：不生成 designV2、designV3 等重复版本
- 自动 QA：开发无论大小都要经过测试闭环
- 如实汇报：未验证、失败和阻塞项必须单独列出

## 适用场景

适合：

- 实现产品 MVP
- 已有项目的小功能或单组件迭代
- 需要多个 Agent 并行开发的独立模块
- 希望开发过程中自动包含 QA 的 Codex 工作流

不适合：

- 需要完整企业级审批流程的项目
- 没有明确需求边界的大型重构
- 需要长期多人协作和复杂发布治理的项目

## 状态

这是第一版工作流 Skill。真实多 Agent 闭环和不同项目场景仍需要继续实际测试和迭代。

## License

MIT
