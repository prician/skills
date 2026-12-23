---
name: ask-prician
description: "读取项目当前进度和 planning 产物，判断当前阶段并告诉用户下一步该调用哪个 Skill；不会修改文件或推进流程。仅在用户显式调用时使用。"
disable-model-invocation: true
---

# 工作流下一步导航

## 执行前

1. 完整读取 `../workflow-rules.md`（相对本 `SKILL.md` 所在目录）。
2. 如果目标项目根目录存在 `agents.md` 或 `AGENTS.md`，再完整读取。
3. 本 Skill 只读：不得创建或修改文件，不得启动 Agent，不得调用或推进下一阶段。
4. 如果存在，读取 `planning/process.md`、`planning/todos.md` 和 `planning/tickets/` 中与状态相关的信息；只确认 `planning/prd.md`、`planning/architecture.md`、`planning/design.md` 是否存在，不读取无关文档和代码。
5. 如果 `planning/process.md` 与实际产物或 ticket 状态冲突，不得静默猜测；列出冲突证据，并只问一个确认问题。

## 判断方式

1. 先以 `planning/process.md` 的最近状态作为入口。
2. 再按 `../workflow-rules.md` 的“状态判断与下一步”核对实际产物和 ticket 状态。
3. 无法判断是新项目还是已有 App 局部变更时，先确认模式，不自行扩大流程。
4. 当前阶段已明确完成时，直接推荐下一步 Skill；仍缺前置产物或存在阻塞时，明确说明缺口。
5. 不推荐单独调用 `$quality`；它通常由 `$implement` 自动调用，除非用户明确提出只做质量验证。

## 输出格式

只输出以下内容，保持简短：

```text
当前阶段：
判断依据：
下一步：
执行前确认：
冲突/阻塞：
```

“下一步”只给出一个明确 Skill（例如 `spec`、`plan`、`implement` 或 `verify`），并按当前宿主输出调用语法（见 `../workflow-rules.md` 的 Skill 调用方式）。如果最终验收已完成，写“无后续阶段”。

## 完成条件

输出下一步建议后立即停止。不要自动调用推荐的 Skill，不要更新 `planning/process.md`，也不要执行任何阶段动作。
