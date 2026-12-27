---
status: approved
type: user-story
---

# 角色管理

- 业务设计：`../business/user-auth.md`
- 技术方案：`../technical/technical-design.md`

## 业务上下文

角色后台可创建、编辑、删除、配置权限点；预置「管理员」「普通用户」不可删除、不可改名；删除被用户使用的角色禁止；改角色权限后已登录用户下次请求立即生效。

## 用户故事

作为管理员，我想要创建角色并为其配置权限点，以便批量授予用户菜单访问权限。

## 验收标准

### AC1：角色列表（含权限点）

- Given 已登录且有 `role:manage` 权限
- When GET `/api/roles`
- Then 返回角色列表（code/名称/system/权限点集合）

### AC2：新建角色

- Given code 唯一
- When POST `/api/roles`
- Then 创建角色并可勾选权限点

### AC3：编辑角色（code 不可改）

- Given 一个角色
- When PUT `/api/roles/{id}`（改名称/权限点）
- Then 保存生效；尝试改 code 被拒绝

### AC4：预置角色保护

- Given 预置「管理员」「普通用户」
- When 尝试删除或改名
- Then 返回 409 禁止

### AC5：删除被使用角色禁止

- Given 一个已被用户分配的角色
- When DELETE `/api/roles/{id}`
- Then 返回 409 禁止删除

### AC6：改权限后下次请求立即生效

- Given 一个已登录用户，其角色权限被修改
- When 该用户下一次发起请求
- Then 按新权限聚合生效（无权限则 403）

### AC7：前端角色管理页

- Given 进入「权限管理 > 角色管理」菜单
- When 列表/新建/编辑（勾选权限点）/删除
- Then 各操作按上面结果呈现，路由受 `role:manage` 权限控制，三级标签切换正常

## 依赖

- 依赖：01-foundation、02-login-auth、05-permission-mgmt
- 解耦约定：下游只用 05 产出的「权限点字典」作为勾选数据源；不重复实现权限点增删

## 技术约束

- 删除前查 user_role 引用；改权限即时生效靠每请求实时聚合（01 的过滤器）

## 决策记录

| 选择 | 谁做的 | 理由 |
|---|---|---|
| 角色 code 校验 `^[a-z0-9]+$`（小写英文/数字，无下划线） | dev-run（06） | 已定决策「角色 code 英文小写」；示例 operator/admin/user 满足，与权限点小写字符合并 |
| POST `/api/roles` 的 `permissionIds` 允许为空集，仅校验每个 id 存在于权限点字典 | dev-run（06） | 业务流程「新建录入 code/名称，编辑勾选权限点」；空集不设非空约束 |
| GET `/api/roles` 返回 `permissionIds`（权限点 id 集合），名称/展示由前端用 05 的权限点字典映射 | dev-run（06） | 技术设计允许「或 permissionIds」；不在角色接口重复携带权限点字典 |
| PUT 仅收 `{name, permissionIds}`，code 结构上不可改；请求体夹带 code 被 Jackson 默认忽略 | dev-run（06） | 与 05「code 不可改」同款做法，不改已批准错误码表；AC3 用「PUT 后 code 不变」验证 |
| 预置角色（system=true）可改权限点、不可改名/删除；改名判定为 name 与当前值不同 → 40907 | dev-run（06） | 业务示例「给普通用户勾选 item:read」要求预置角色权限可改；AC4 仅禁删除/改名 |
| 角色页勾选数据源复用 05 的 `GET /api/permissions`（`permission:manage`），不放宽该端点 | dev-run（06） | 种子 admin 同时持有 `role:manage`+`permission:manage` 可闭环；把 `/api/permissions` 的 GET 额外放行 `role:manage` 属改 05 已批准安全契约，不做 |
| 前端按已批准原型落地「系统配置 > 用户管理 / 权限管理 > 角色管理 / 权限点管理」三级导航，三级以内容区横向标签呈现 | dev-run（06） | 原型与业务设计既定结构；04/05 的平铺菜单重组路由层级，不删页面、不改其页内逻辑 |
