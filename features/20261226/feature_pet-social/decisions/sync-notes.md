# 同步记录

日期：2026-12-29

## 同步了什么

- `docs/business/pet-social.md`：宠物社交业务沉淀（业务范围 / 核心对象状态 / 关键规则）。
- `docs/technical/pet-social.md`：技术要点（服务仓 / layer-first 架构 / 数据模型 / 关键决策 / 错误码）。
- `docs/project-standards/architecture.md`：后端 layer-first + presentation 架构规范（迭代中提前直接写入 docs）。

## 刻意未同步

- 13 条 Story 的 `*-spec.md`（dev-run 实现 spec，迭代过程产物，不进 docs）。
- `decisions/drill-notes.md`、`loop-run*.md`（需求补全 / 开发循环过程记录，不进 docs）。
- UI 原型 `prototypes/pet-social.html`（已批准原型，保留在 feature 目录）。
- 各 Story 决策记录里的临时说明（如「评论列表会话内累积」已由 S12 补后端端点解决）。

## 待后续 feature

- 圈子管理（宠物兴趣/同城圈子）——未来 feature 候选。
- identity 上下文内部仍是 feature-first 六边形（账号体系），如需统一成 layer-first 属另一次重构。
