---
status: approved
type: user-story
---

# 登录鉴权

- 业务设计：`../business/user-auth.md`
- 技术方案：`../technical/technical-design.md`

## 业务上下文

用户用账号密码登录，签发 access/refresh 双 token；access 过期用 refresh 轮换；登出撤销 refresh；获取当前用户信息（含角色/权限聚合）。前端登录页与路由守卫接真实后端。

## 用户故事

作为平台用户，我想要用账号密码登录并获取访问令牌，以便安全地访问受保护的社区功能。

## 验收标准

### AC1：登录成功

- Given 存在启用账号 admin / 123456
- When POST `/api/auth/login`
- Then 返回 `{accessToken, refreshToken}`

### AC2：密码错误

- Given 密码错误
- When POST `/api/auth/login`
- Then 返回 400「用户名或密码错误」

### AC3：禁用账号不能登录

- Given 账号状态为禁用
- When POST `/api/auth/login`
- Then 返回 400「账号已被禁用」

### AC4：刷新轮换

- Given 一个有效 refresh token
- When POST `/api/auth/refresh`
- Then 返回新 access + 新 refresh，旧 refresh 失效

### AC5：登出撤销

- Given 一个有效 refresh token
- When POST `/api/auth/logout`
- Then 该 refresh 被撤销，之后用它刷新返回 401

### AC6：获取当前用户

- Given 一个有效 access token
- When GET `/api/auth/profile`
- Then 返回 `{id, username, nickname, avatar, roles[], permissions[]}`，其中 permissions 为该用户经角色聚合的权限点

### AC7：前端登录页接真实后端

- Given 前端登录页
- When 输入正确 / 错误凭据并提交
- Then 正确则进入目标页，错误则显示「用户名或密码错误」，且全局主色为百度蓝 `#4E6EF2`

## 依赖

- 依赖：01-foundation
- 解耦约定：下游只用 01 产出的「用户表 + 种子账号 + JWT 基础设施」；本 Story 不重复建表

## 技术约束

- 登录失败返回 400 而非 401（避免触发前端 401 刷新）
- 前端复用 `api/auth.ts` 与 HTTP 层（Bearer 注入、401 单飞刷新）
- 主色统一：Element Plus 主色变量全局覆盖为 `#4E6EF2`

## 决策记录

| 选择 | 谁做的 | 理由 |
|---|---|---|
| 40002/40003 复用 01 已映射的 Spring `BadCredentialsException`/`DisabledException`，不另建领域异常 | AI | 不改已批准验收，收敛改动面 |
| `/api/auth/**` 从整段放行收窄为仅 login/refresh 公共，profile/logout 走鉴权 | AI | 符合技术方案「profile/logout 登录即可」 |
| logout 对未知/已撤销 refresh 幂等返回成功 | AI | AC 未规定失效分支，避免破坏性行为 |
| 前端 refresh 保留在 `src/utils/http/refresh.ts`（裸 axios），不在 `auth.ts` 重复封装 | AI | 避免 401 单飞刷新递归 |
| 后端 profile 返回 Long id，前端 `UserProfile.id` 由 string 改 number | AI | 对齐真实后端契约 |
