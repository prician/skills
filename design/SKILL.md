---
name: design
description: "确认技术架构、接口契约、文件所有权和测试边界。仅在用户显式调用时使用。"
disable-model-invocation: true
---

# 架构与接口契约

## 执行前

1. 完整读取 `../workflow-rules.md`。
2. 如果目标项目根目录存在 `agents.md` 或 `AGENTS.md`，再完整读取。
3. 确保目标项目存在 `planning/` 和 `planning/process.md`；不存在时按共享规则创建。
4. 读取 `planning/prd.md` 和 `planning/design.md` 中的相关部分。
5. 如果 PRD 缺失，停止设计并询问用户是否能提供现成 PRD 或需求文档；按共享规则整理、确认并写入后，才继续。
6. 如果用户没有文档，提示先执行 `$requirements`，不要猜测需求。
7. 已有 App 的局部变更先检查相关代码；纯视觉且不涉及接口时，说明本阶段可跳过。
8. 只做设计，不开始编码，不自动进入开发。

## 架构设计

先判断是否真的需要后端或额外服务，不要默认必须有。

`planning/architecture.md` 只保留：

- 技术选型
- 整体结构
- 关键依赖
- 已验证与未验证事项
- 最大技术风险
- 方案选择理由

不写实施进度、测试数量、Agent 执行记录或历史方案演变。已有 App 只有技术栈、依赖或架构确实变化时才更新。

如果用户提供现成架构或设计文档，先读取，按共享规则整理，展示结果并确认后再写入。

## 详细设计与接口契约

`planning/design.md` 只保留开发需要的内容：

- 页面、组件和模块职责
- 数据与状态流向
- 数据结构和 API/组件接口
- 错误处理和 Mock 数据规则
- 每个纵向切片的实现边界
- 文件所有权表
- 测试 seam、测试命令和验收标准
- 每个 Worker 允许修改和禁止修改的文件
- QA 允许修改的测试文件、禁止修改的产品文件，以及 QA Kickoff 所需信息

文件所有权必须明确到目录或文件。主控不能和 Worker 同时拥有同一文件。

## 文档规则

- 只维护一个 `planning/design.md`。
- 不创建 designV2、designV3、design.md.md 或其他重复版本。
- 方案变化直接修改唯一文件，历史交给 Git。
- 不把执行记录写入 design.md。

## 完成条件

先向用户展示方案。只有用户确认后：

1. 创建或更新 `planning/architecture.md`。
2. 创建或更新 `planning/design.md`。
3. 更新 `planning/process.md` 的当前状态并追加一行摘要。
4. 提示下一步使用 `$develop`。`$develop` 会自行创建开发和 QA Agent，不需要用户再单独安排测试。
