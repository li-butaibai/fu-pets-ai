# 同步记录 · user-auth

- 日期：2026-12-27
- 状态：7 条 Story 已 `done`，两服务仓 feature 分支已合入 main

## 已同步

- `docs/business/user-auth.md`：业务范围 / 核心对象状态 / 关键规则
- `docs/technical/user-auth.md`：服务仓 / 数据模型 / 鉴权 / 统一响应 / 关键决策 / 坑

## 刻意未同步

- 原型 `prototype.html`、各 Story 的 spec、省市区 xlsx 数据源：保留在 `features/`，未复制进 `docs/`
- 已批准的 Story 细节：以 `features/` 为准，`docs/` 只留跨迭代结论

## 遗留 / 给 Infra 的建议

- `check-handoff.sh` 把 `stories/` 下的 `*-spec.md` 也算进 Story 计数（无 status → 其它），导致 `quality` / `sync-feature` 门禁误判「closed」。建议 Infra 在计数时排除 `*-spec.md`。
- `role.system` 是 MySQL 保留字，已改列名 `is_system`，后续新增字段注意规避保留字。
