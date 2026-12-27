# Spec：用户管理

- Story：`stories/04-user-mgmt.md`
- 技术方案：`technical/technical-design.md`

## 实现范围

- `repo/fu-pets-backend`（`com.fu.pets.identity`，六边形分层续做，不重写 01/02/03）：
  - web 入站：`UserController`（`/api/users/**`）、`RoleController`（只读 `GET /api/roles`）、请求/响应 DTO。
  - application：`UserManageUseCase`（入站端口）、`UserManageService`、`RoleQuery`（只读）、命令与读模型（`CreateUserCommand`/`UpdateUserCommand`/`UserView`/`RoleView`/`UserPage`）。
  - domain：新增 `UserNotFoundException`(40401)、`ProtectedAdminException`(40906)、`UsernameImmutableException`(40908)；复用 `UsernameConflictException`(40901)、`RegistrationValidationException`(40001)。
  - persistence：扩展 `UserRepository`/`UserJpaRepository`（分页关键字搜索、角色绑定替换、按用户批量取角色、撤销全部 refresh）、`RoleRepository`/`RoleJpaRepository`（findById/findAll）、`RefreshTokenRepository`（revokeAllByUserId）、`RegionRepository`（findNamesByCodes）。
  - `SecurityConfig`：`/api/users/**` → `hasAuthority("user:manage")`，`GET /api/roles` → `hasAuthority("role:manage")`。
- `repo/fu-pets-community`：
  - `api/user.ts`、`api/role.ts` 及类型；`views/users/UsersView.vue`（复用 `BaseTable` + `useTable` + 省市区三级级联 + 角色多选）。
  - `router/routes.ts` 增「用户管理」路由，`meta.permissions: ['user:manage']`。
  - `locales/zh-CN.ts`、`en-US.ts` 增菜单与文案。

## 架构约束

- 六边形：领域不依赖 Web/ORM/适配器（ArchUnit 已锁）；命令走 `User` 聚合 + 应用层事务，列表/详情走查询模型（跨聚合 role/region 只读聚合）。
- 权限用 `hasAuthority("user:manage")` / `hasAuthority("role:manage")`，由 JWT 过滤器每次请求实时聚合的 authorities 校验，不改登录/过滤器。
- 统一信封 `{code,message,data}`：成功走 `ApiResponseAdvice`，业务异常在 `ApiExceptionHandler` 归位到 40904/40906/40908 等。
- 前端：路由权限过滤沿用 permission store（`meta.permissions`），不改机制；主色 `#4E6EF2` 已全局统一。

## 自动化测试

| 编号 | 对应验收 | 层级 | 测什么 |
|---|---|---|---|
| T1 | AC1 | 集成（后端 MockMvc） | `GET /api/users` 分页 + 关键字命中用户名/昵称/地区/角色，字段含用户名/昵称/省市区/角色/状态 |
| T2 | AC2 | 集成 | `POST /api/users` 建用户并绑定角色；用户名占用 40901、角色不存在 40001 |
| T3 | AC3 | 集成 | `PUT /api/users/{id}` 改昵称/省市区/角色/头像/手机/邮箱；用户名不同 → 40908 |
| T4 | AC4 | 集成 | 禁用撤销其全部 refresh；该用户带旧 access 请求 → 40101；refresh → 40102 |
| T5 | AC5 | 集成 | 禁用后可重新登录 / 启用后 profile 200 |
| T6 | AC6 | 集成 | 重置密码后新密码可登录、旧密码 40002 |
| T7 | AC7 | 集成 | 软删除后 status=SOFT_DELETED、不可登录、数据保留、不可启用、用户名仍占用 |
| T8 | AC8 | 集成 | 禁用/删除/降权 admin → 40906 |
| T9 | AC9 | 前端 | `pnpm test:unit` + `pnpm typecheck` 绿；路由 meta 含 `user:manage` |

## 断点

1. 用户管理新建/编辑需要角色目录，而 `GET /api/roles` 属 Story 05 范围且尚未实现。已按「不改已批准验收、非破坏性」处理：本 Story 只新增只读 `GET /api/roles`（id/code/name/system，`role:manage` 校验），供用户表单的角色选择器使用；Story 05 再补增删改与权限点，不冲突。
2. 内置 admin 的「降权」判定：编辑（PUT）时若新角色集合移除 `admin` 角色（code=admin）→ 40906；禁用/删除 admin → 40906。仅保护 `username=admin` 的内置账号（种子数据），不做「至少保留一个管理员」。
