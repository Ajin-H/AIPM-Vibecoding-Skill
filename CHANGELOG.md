# Changelog

版本号遵循 [语义化版本](https://semver.org/lang/zh-CN/)。

---

## [1.2.0] — 2026-05-04

### Fixed
- P.1 触发关键词收窄：仅当明确提及 "vibe coding" 时启动（移除"AI 能直接执行的 PRD"等宽泛触发词）
- P.2 工作流重构：4 阶段重命名为需求理解与确认 → 产品架构确认 → PRD 逐模块撰写 → 二次确认与自查，每阶段增加目的说明
- P.3 示例防偏：示例全部改为占位符格式（`[做什么]`），新增 ⚠️ 警告禁止直接复用内容
- 自查清单计数修正：Specification 从 6 项修正为 7 项，总分从 18 修正为 19（前端描述、Step 4 报告、Section 7、最终输出同步修正）

## [1.1.0] — 2026-05-04

### Added
- P.2 行为规范新增**状态矩阵**（loading/empty/error/success 四态）
- P.3 数据结构输出独立 `docs/data_model.ts`（AI 可直接 import）
- P.2 行为规范新增**就近兜底编号**标注（如 `[E2] API 失败 → toast`）
- 文件结构增加 data_model.ts（不在 P 模块超 200 行时拆入 TECH.md）
- 自查清单从 17 项扩展到 18 项（+状态矩阵 +就近兜底编号）

### Removed
- P.3 数据规范 DO/DON'T 中移除"版本号字段必填"规则

## [1.0.0] — 2026-05-04

### Added
- 4 步引导工作流（前置确认 → 架构确认 → 5 模块撰写 → 自查二审）
- 5 个核心 PRD 模块：Context / Scope / Specification / Acceptance / Guardrails
- 17 项自查清单
- 主动 + 被动两种触发模式
- 3 个跨平台示例（Web / iOS / 微信小程序）
- 占位符模板（templates/prd-template.md）
- 输出文件解耦设计（PRD.md 默认单文件，超长自动拆分 DESIGN.md / TECH.md）
