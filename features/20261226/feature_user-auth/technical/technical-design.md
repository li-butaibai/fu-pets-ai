---
status: approved
---













# 高阶技术方案 · 账号与权限体系

> 对应业务设计：`features/20261226/feature_user-auth/business/user-auth.md`（approved）。
> 服务仓：后端 `repo/fu-pets-backend`（Spring Boot 4.2.1 / Java 21 / MySQL 8.4，六边形架构）；前端 `repo/fu-pets-community`（Vue 3 + TS + Vite）。

## API

### 统一响应信封

前后端对齐统一信封，成功 `code=0`，失败 `code≠0` 且带 `message`：

```json
{ "code": 0, "message": "ok", "data": { } }
```

| code | HTTP | 含义 | message 示例 |
|---|---|---|---|
| 0 | 200/201/204 | 成功 | "ok" |
| 40001 | 400 | 参数校验失败 | 字段错误拼接 |
| 40002 | 400 | 用户名或密码错误 | 「用户名或密码错误」 |
| 40003 | 400 | 账号已被禁用 | 「账号已被禁用」 |
| 40101 | 401 | 未认证 / access 失效 | 「未登录或登录已过期」 |
| 40102 | 401 | refresh 无效 / 已撤销 / 过期 | 「登录已过期，请重新登录」 |
| 40301 | 403 | 无权限 | 「无权限访问」 |
| 40401 | 404 | 资源不存在 | 「资源不存在」 |
| 40901 | 409 | 用户名已存在 | 「用户名已被占用」 |
| 40902 | 409 | 角色 code 已存在 | 「角色 code 已存在」 |
| 40903 | 409 | 权限点 code 已存在 | 「权限点 code 已存在」 |
| 40904 | 409 | 角色仍被用户使用 | 「该角色仍被用户使用，禁止删除」 |
| 40905 | 409 | 权限点仍被角色引用 | 「该权限点仍被角色引用，禁止删除」 |
| 40906 | 409 | 内置 admin 保护 | 「内置管理员不可禁用 / 删除 / 降权」 |
| 40907 | 409 | 预置角色保护 | 「预置角色不可删除 / 改名」 |
| 40908 | 409 | 用户名不可修改 | 「用户名创建后不可修改」 |
| 50000 | 500 | 系统错误 | 「系统错误」 |

领域异常 → code 映射（`@RestControllerAdvice` 统一归位）：

| 领域异常 | code | HTTP |
|---|---|---|
| 参数校验（MethodArgumentNotValidException 等） | 40001 | 400 |
| BadCredentialsException | 40002 | 400 |
| AccountDisabledException | 40003 | 400 |
| UnauthorizedException / TokenExpiredException | 40101 | 401 |
| InvalidRefreshTokenException | 40102 | 401 |
| AccessDeniedException | 40301 | 403 |
| NotFoundException | 40401 | 404 |
| UsernameConflictException | 40901 | 409 |
| RoleCodeConflictException | 40902 | 409 |
| PermissionCodeConflictException | 40903 | 409 |
| RoleInUseException | 40904 | 409 |
| PermissionInUseException | 40905 | 409 |
| ProtectedAdminException | 40906 | 409 |
| PresetRoleProtectedException | 40907 | 409 |
| UsernameImmutableException | 40908 | 409 |
| 其他 RuntimeException | 50000 | 500 |

实现：入站适配器返回领域 DTO，`ResponseBodyAdvice` 统一包信封；`@RestControllerAdvice` 统一把异常映射为上述 `{code,message,data:null}`。业务错误用领域异常表达（如 `UsernameConflict`、`RoleInUse`），由 handler 归位到 409/400。

> 登录失败用 400（而非 401），避免触发前端 `/auth/login` 的 401 刷新分支（前端拦截器只对 401 做刷新，且未排除 `/auth/login`）。

### 接口清单

公共（无需登录）：

| Method | Path | 说明 |
|---|---|---|
| POST | `/api/auth/register` | 自助注册：`{username,password,nickname,provinceCode,cityCode,districtCode}` |
| POST | `/api/auth/login` | `{username,password}` → `{accessToken,refreshToken}` |
| POST | `/api/auth/refresh` | `{refreshToken}` → 轮换后的 `{accessToken,refreshToken}` |
| GET | `/api/regions` | `?parentCode=` 取下一级省/市/区，供级联 |

登录后（`hasAuthority` 按菜单权限点）：

| Method | Path | 权限 | 说明 |
|---|---|---|---|
| GET | `/api/auth/profile` | 登录即可 | 当前用户 `{id,username,nickname,avatar,roles[],permissions[]}` |
| POST | `/api/auth/logout` | 登录即可 | `{refreshToken}`，撤销该 refresh |
| GET | `/api/users` | `user:manage` | 分页 `?page&size&keyword` |
| POST | `/api/users` | `user:manage` | 建用户（含角色、省市区） |
| GET | `/api/users/{id}` | `user:manage` | 详情 |
| PUT | `/api/users/{id}` | `user:manage` | 改昵称/省市区/角色/头像/手机/邮箱（不含用户名） |
| POST | `/api/users/{id}/disable` | `user:manage` | 禁用（踢下线） |
| POST | `/api/users/{id}/enable` | `user:manage` | 启用 |
| POST | `/api/users/{id}/reset-password` | `user:manage` | `{newPassword}` |
| DELETE | `/api/users/{id}` | `user:manage` | 软删除 |
| GET | `/api/roles` | `role:manage` | 角色列表（含权限点） |
| POST | `/api/roles` | `role:manage` | `{code,name,permissionIds}` |
| PUT | `/api/roles/{id}` | `role:manage` | `{name,permissionIds}`（code 不可改） |
| DELETE | `/api/roles/{id}` | `role:manage` | 被使用则 409 |
| GET | `/api/permissions` | `permission:manage` | 权限点列表 |
| POST | `/api/permissions` | `permission:manage` | `{code,name}` |
| PUT | `/api/permissions/{id}` | `permission:manage` | `{name}`（code 不可改） |
| DELETE | `/api/permissions/{id}` | `permission:manage` | 被引用则 409 |

## 系统集成

### 鉴权机制

- **access token**：JWT（HS256），有效期约 30 分钟，claim 仅放身份（`sub`=userId、`username`、`jti`），**不放权限**。
- **refresh token**：随机 256 位不透明串，DB 存 SHA-256 哈希，有效期约 7 天，支持轮换与撤销。
- **每次请求实时聚合权限**：JWT 过滤器校验签名与过期后，从 DB 读用户当前 `status` + 聚合的角色/权限点，写入 `SecurityContext` 的 authorities。这样同时满足业务口径「禁用立即踢下线」「改权限下次请求立即生效」，不依赖 token 黑名单。

依赖新增：`io.jsonwebtoken:jjwt-api/impl/jackson`（0.12.x）。密码用 Spring Security `BCryptPasswordEncoder`（强度 10）。JWT HS256 secret 用环境变量注入（dev/test 有默认值），不硬编码进代码。

### 前端对接

- 复用现有 HTTP 层（`Bearer` 注入、401 单飞刷新、统一解包 `{code,message,data}`），仅把 `auth.ts` 已定义的 `/auth/*` 接到真实后端，新增 `user/role/permission/region` 四个接口封装文件（遵循「接口封装按资源分文件」）。
- 路由权限：`routes.ts` 里每个受保护菜单的 `meta.permissions` 对齐后端权限点 code（`user:manage` / `role:manage` / `permission:manage`）；`permission` store 已按用户聚合权限过滤路由，无需改机制。
- 注册页、用户/角色/权限点管理页按原型新建；省市区用三级级联，逐级调 `/api/regions`。
- MSW mock：保留 `VITE_USE_MOCK` 开关；开发环境默认关闭 mock、走真实后端，需要时手动开启；`/auth/*` 的 mock 与后端契约对齐。

### 主色对齐（现有 #409eff vs VI #4E6EF2）

业务 VI 主色为百度蓝 `#4E6EF2`，现有 Element Plus 默认 `#409eff`。落地采用**全局覆盖 Element Plus 主色**（CSS 变量 `--el-color-primary` 及其衍生 9 级色改到 `#4E6EF2` 系），一次生效、前后一致；这会把现有页面也统一成新主色，属于可接受的整站改色（见「关键架构决策」）。

## 数据结构、数据库与领域模型

新增 Flyway 迁移（`V2__init_identity.sql`、`V3__seed_identity.sql`），表：

| 表 | 关键列 | 说明 |
|---|---|---|
| `user_account` | id, username(uniq), password_hash, nickname, avatar?, phone?, email?, province_code, city_code, district_code, status, created_at, updated_at | status ∈ ENABLED/DISABLED/SOFT_DELETED |
| `role` | id, code(uniq), name, system(bool), created_at, updated_at | system=true 为预置角色 |
| `permission` | id, code(uniq), name, created_at, updated_at | code 格式「资源:动作」 |
| `user_role` | user_id, role_id（联合主键） | 多对多 |
| `role_permission` | role_id, permission_id（联合主键） | 多对多 |
| `refresh_token` | id, user_id, token_hash(uniq), expires_at, revoked_at?, rotated_from_id?, created_at | 支持轮换/撤销 |
| `region` | id, parent_id?(自引用), code(uniq), name, level(1/2/3) | 内置固定字典 |

索引：`user_account(username)`、`role(code)`、`permission(code)`、`refresh_token(token_hash)`、`region(parent_id)`、`user_role(user_id)`、`role_permission(role_id)`。

软删除用 `status=SOFT_DELETED`（终态，不恢复）；用户名唯一约束保留，软删后仍占用。

种子数据（`V3__seed_identity.sql`）：

- `permission`：`user:manage`、`role:manage`、`permission:manage`（三个后台菜单），以及既有菜单权限点 `item:read`、`pet:read` 等基础菜单权限点。
- `role`：`admin`（管理员，system）、`user`（普通用户，system）。
- `role_permission`：admin → 全部权限点；user → 全部基础菜单权限点（对应「普通用户默认可见全部基础菜单」）。
- `user_account`：`admin`（BCrypt("123456")，昵称「管理员」，role=admin）。
- `region`：内置省/市/区（见「关键架构决策」里的数据范围）。

领域模型（六边形，`com.fu.pets.identity` 一个限界上下文）：`User`、`Role`、`Permission`、`Region`、`RefreshToken` 为聚合/实体；`UserStatus` 为枚举；`User` 为聚合根，持有 `roles`（关联 id 集合），`permissions` 为跨聚合的派生读模型（不落存储）。命令/查询分离：写走 `User` 聚合 + 应用层事务；列表与 profile 的权限聚合走查询模型。

## 核心业务流程

### 登录

1. 提交 username/password → 校验非空。
2. 查 `user_account`；不存在或密码不匹配 → 400「用户名或密码错误」。
3. 状态为 DISABLED/SOFT_DELETED → 400「账号已被禁用」。
4. 签发 access JWT（30min）+ 生成 refresh（存哈希，7 天）→ 返回双 token。

### 刷新（轮换）

1. 收 refresh → 按 SHA-256 查 `refresh_token`；不存在、已 `revoked_at` 或已过期 → 401。
2. 标记当前 refresh 已轮换（`revoked_at` 或 `rotated_from` 链），签发新 access + 新 refresh（替换旧 refresh）。
3. 返回新双 token。

### 禁用立即踢下线 + 权限实时

- 禁用/软删除后：该用户后续任一请求在过滤器里因 `status≠ENABLED` 被 401 拒绝；同时撤销其全部 refresh（避免再刷新）。
- 每次请求都重读用户 status 与权限点 → 改角色权限后**下一次请求**即生效。

### 注册

1. 收 username/password/nickname/省市区 → 校验：用户名唯一、密码 ≥8 含字母数字、省市区存在。
2. 建 `user_account`（ENABLED），绑定预置「普通用户」角色。
3. 返回成功（不自动登录）。

### 删除约束

- 删除角色：先查 `user_role` 是否引用，有则 409。
- 删除权限点：先查 `role_permission` 是否引用，有则 409。
- admin 保护：`username=admin`
- 
- 
- 
- 
- 




















1










































































































































- 
- 
- 
- 
- 
- 
- 
- 
- 
- 
- （或 system 角色/内置标记）不可禁用、删除、降权，服务端强制校验。

## 关键架构决策

1. **统一响应信封**（`{code,message,data}`，成功 `code=0`）：与前端 `request()` 契约对齐。错误也走同一信封 + 正确 HTTP 状态。Todo 示例模块会一并被全局信封包裹，其契约变更需同步更新对应测试（或明确 Todo 为示例、本次不迁移）。

2. **access 用 JWT + refresh 用不透明 DB 串**：refresh 需要「登出失效 / 禁用踢下线 / 轮换」三件事都可撤销，故不透明可撤销；access 短且无状态，用 JWT。权限与状态**不放 token**、每请求实时读，换取「禁用/改权即时生效」而不引入黑名单。

3. **每次请求读 DB 校验状态与权限**：代价是每请求多一次轻量查询（用户状态 + 角色权限聚合），规模小可接受；后续可加短 TTL 缓存（如 Caffeine）优化。本方案默认不加缓存，留作演进。

4. **一个限界上下文 `identity`**：用户/角色/权限点/会话/区域收敛为一个账号权限域，避免跨域引用；内部按功能分子包，端口适配器结构沿用现有 Todo 的六边形模板。架构测试（ArchUnit）锁「领域不依赖 Web/ORM/适配器」。

5. **省市区种子数据（全量国标）**：内置固定、无后台维护。采用全量国标省市区（34 个省级 + 地级市 + 区县），用 Flyway 迁移内置，维护一份国标 SQL 数据文件。

6. **主色统一到百度蓝 `#4E6EF2`**：覆盖 Element Plus 主色变量全局生效，替代「新旧两套主色」的复杂度；与 VI 的「不整站改现有实现」有一处冲突，选择全局统一并在原型说明里已记录，理由是一次性收敛比长期双主色维护成本低。

7. **登录失败返回 400 而非 401**：规避前端 401 拦截器对 `/auth/login` 误触发刷新。前端拦截器后续可补一条「排除 `/auth/login`」，但服务端直接返回 400 更简单且语义可接受。
