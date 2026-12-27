---
status: approved
type: user-story
---

# 权限点管理

- 业务设计：`../business/user-auth.md`
- 技术方案：`../technical/technical-design.md`

## 业务上下文

权限点字典后端维护、后台可增删；code 格式「资源:动作」、创建后不可改；删除被角色引用的权限点时禁止。

## 用户故事

作为管理员，我想要维护权限点字典（增删改查），以便为菜单配置可分配的访问权限。

## 验收标准

### AC1：权限点列表

- Given 已登录且有 `permission:manage` 权限
- When GET `/api/permissions`
- Then 返回权限点列表（code/名称）

### AC2：新增权限点

- Given code 唯一且符合「资源:动作」格式
- When POST `/api/permissions`
- Then 创建成功并出现在列表

### AC3：编辑仅名称

- Given 一个权限点
- When PUT `/api/permissions/{id}`（改名称）
- Then 名称更新；尝试改 code 被拒绝

### AC4：删除被引用禁止

- Given 一个已被某角色分配的权限点
- When DELETE `/api/permissions/{id}`
- Then 返回 409 禁止删除

### AC5：前端权限点管理页

- Given 进入「权限点管理」菜单
- When 列表/新增/编辑/删除
- Then 各操作按上面结果呈现，路由受 `permission:manage` 权限控制

## 依赖

- 依赖：01-foundation、02-login-auth
- 解耦约定：下游只用 02 产出的「登录态 + 权限校验」；本 Story 产出「权限点字典」供 06 使用

## 技术约束

- code 唯一、创建后不可改；删除前查 role_permission 引用

## 决策记录

| 选择 | 谁做的 | 理由 |
|---|---|---|
| code 格式用 `^[a-z0-9]+:[a-z0-9]+$`（小写字母/数字、单冒号分隔）在请求 DTO 用 `@Pattern` 校验，非法 → 40001 | dev-run（05） | 对齐「小写 `资源:动作`」约束与已有 `@Pattern` 校验惯例；示例 code（`user:manage`/`item:read`/`pet:read`）均满足 |
| PUT 仅收 `{name}`，code 结构上不可改；请求体若夹带 code 会被 Jackson 默认忽略（`FAIL_ON_UNKNOWN_PROPERTIES=false`），code 保持不变 | dev-run（05） | 技术设计未给「权限点 code 不可改」分配独立错误码（仅 40903 冲突、40905 引用），不改已批准错误码表、不做破坏性契约变更；AC3 用「PUT 后 code 不变」验证 |
| 删除前用原生 SQL 数 `role_permission`（`permission_id=?`）引用，>0 → 40905 | dev-run（05） | 已定决策「删除前查 role_permission 引用」；`role_permission` 是纯关联表无 JPA 实体，原生计数最轻 |
