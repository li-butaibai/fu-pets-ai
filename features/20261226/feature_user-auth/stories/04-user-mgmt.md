---
status: approved
type: user-story
---

# 用户管理

- 业务设计：`../business/user-auth.md`
- 技术方案：`../technical/technical-design.md`

## 业务上下文

管理员对用户增删改查、启用/禁用、重置密码、分配角色、软删除；内置 admin 受保护；用户名创建后不可改；禁用立即踢下线。

## 用户故事

作为管理员（运营），我想要管理用户（增删改查、启用/禁用、重置密码、分配角色、软删除），以便维护平台账号的有序与安全。

## 验收标准

### AC1：分页查询 + 关键字

- Given 已登录且有 `user:manage` 权限
- When GET `/api/users?page&size&keyword`
- Then 返回分页用户列表（用户名/昵称/省市区/角色/状态）

### AC2：新建用户

- Given 用户名未占用、密码合规、角色存在
- When POST `/api/users`
- Then 创建用户并分配角色

### AC3：编辑用户（用户名不可改）

- Given 一个用户
- When PUT `/api/users/{id}`（改昵称/省市区/角色）
- Then 保存生效；尝试改用户名被拒绝

### AC4：禁用立即踢下线

- Given 一个已登录用户
- When POST `/api/users/{id}/disable`
- Then 该用户下一次请求返回 401，且其 refresh 被撤销

### AC5：启用恢复

- Given 一个禁用用户
- When POST `/api/users/{id}/enable`
- Then 该用户可重新登录

### AC6：重置密码

- Given 一个用户
- When POST `/api/users/{id}/reset-password`（新密码合规）
- Then 新密码可登录、旧密码失效

### AC7：软删除（不可恢复）

- Given 一个用户
- When DELETE `/api/users/{id}`
- Then 用户状态为软删除、不可登录、数据保留、不可恢复

### AC8：admin 保护

- Given 内置 admin 账号
- When 尝试禁用/删除/降权 admin
- Then 返回 409 禁止

### AC9：前端用户管理页

- Given 登录后进入「用户管理」菜单
- When 搜索/新建/编辑/启停/重置密码/删除
- Then 各操作按上面结果呈现，且路由受 `user:manage` 权限控制

## 依赖

- 依赖：01-foundation、02-login-auth
- 解耦约定：下游只用 02 产出的「登录态 + hasAuthority 权限校验」；不重复实现登录/过滤器

## 技术约束

- 用户名唯一且不可改；软删除为终态
- admin 保护用服务端强制校验（username=admin 或 system 标记）

## 决策记录

| 选择 | 谁做的 | 理由 |
|---|---|---|
| 用户表单需要角色选项，而 `GET /api/roles` 属 Story 05 且尚未实现：本 Story 只新增只读 `GET /api/roles`（id/code/name/system，`role:manage` 校验）供角色选择器使用 | dev-run（04） | 不改已批准验收、非破坏性；Story 05 再补增删改与权限点，不冲突 |
| admin 保护仅针对内置 `username=admin`：禁用/删除/降权（编辑时移除 `admin` 角色）→ 40906；不做「至少保留一个管理员」 | dev-run（04） | 按已批准技术约束「username=admin 或 system 标记」的最小实现 |
| PUT 请求体允许携带可选 `username`，仅当与现值不同时抛 40908 | dev-run（04） | 否则「用户名不可改」的 40908 错误码无法被任何请求触发，AC3 不可测 |
