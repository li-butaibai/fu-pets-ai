---
status: approved
type: tech-story
---

# 账号与权限地基

- 业务设计：`../business/user-auth.md`
- 技术方案：`../technical/technical-design.md`

## 业务上下文

为账号与权限体系铺地基：建库表与种子数据、统一响应信封、JWT 签发/校验，以及「每请求实时聚合用户状态与权限」的鉴权过滤器。后续登录、注册、用户/角色/权限点管理都建立在此之上。

## 验收标准

### AC1：建出全部表与索引

- Given 一个空库（Flyway 已启用）
- When 启动应用执行迁移
- Then 存在 user_account / role / permission / user_role / role_permission / refresh_token / region 七张表，且 username、role.code、permission.code、token_hash 等唯一索引生效

### AC2：种子数据就位

- Given 迁移已执行
- When 查询种子表
- Then 存在 admin 账号、预置角色 admin（管理员）/user（普通用户，system=true）、权限点 user:manage/role:manage/permission:manage/item:read/pet:read，以及全量国标省市区数据

### AC3：统一响应信封（成功）

- Given 任一返回成功的端点
- When 客户端调用
- Then 响应体为 `{code:0, message:"ok", data:...}`

### AC4：统一响应信封（异常）

- Given 一个会抛业务异常的端点
- When 客户端调用
- Then 响应体为 `{code≠0, message, data:null}` 且 HTTP 状态正确（400/401/403/404/409/500）

### AC5：受保护端点无 token 返回 401

- Given 未携带 Bearer token
- When 访问受保护端点
- Then 返回 401 + `{code:40101}`

### AC6：每请求实时聚合权限

- Given 一个用户经角色拥有某权限点
- When 用其有效 access token 访问受保护端点
- Then SecurityContext 的 authorities 包含该用户聚合后的权限点 code（可被 hasAuthority 命中）

## 依赖

- 依赖：无
- 解耦约定：无

## 技术约束

- 后端六边形，收敛在 `com.fu.pets.identity` 限界上下文，端口适配器结构沿用 Todo 模板
- ArchUnit 锁「领域不依赖 Web / ORM / 适配器」
- 密码 BCrypt（强度 10）；access 用 jjwt HS256，refresh 用不透明串存 SHA-256 哈希
- 信封用 ResponseBodyAdvice（成功）+ @RestControllerAdvice（异常）

## 决策记录

| 选择 | 谁做的 | 理由 |
|---|---|---|
|  |  |  |
