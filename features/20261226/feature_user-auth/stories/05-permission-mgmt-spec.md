# Spec：权限点管理

- Story：`stories/05-permission-mgmt.md`
- 技术方案：`technical/technical-design.md`

## 实现范围

- `repo/fu-pets-backend`（`com.fu.pets.identity`，六边形分层续做，不重写 01~04）：
  - web 入站：`PermissionController`（`/api/permissions/**`）、请求/响应 DTO（`CreatePermissionRequest`/`UpdatePermissionRequest`/`PermissionResponse`）。
  - application：`PermissionManageUseCase`（入站端口）、`PermissionManageService`、命令（`CreatePermissionCommand`/`UpdatePermissionCommand`）。
  - domain：新增 `PermissionCodeConflictException`(40903)、`PermissionInUseException`(40905)、`PermissionNotFoundException`(40401)。
  - persistence：新增 `PermissionRepository`/`PermissionPersistenceAdapter`；扩展 `PermissionJpaRepository`（findByCode、按 id 排序列表、`role_permission` 引用计数）。
  - `SecurityConfig`：`/api/permissions/**` → `hasAuthority("permission:manage")`。
  - `ApiExceptionHandler`：归位 40903/40905/40401。
- `repo/fu-pets-community`：
  - `api/permission.ts` 及类型；`views/permissions/PermissionsView.vue`（复用 `BaseTable`，列表/新增/编辑/删除）。
  - `router/routes.ts` 增「权限点管理」路由，`meta.permissions: ['permission:manage']`。
  - `utils/validate.ts` 增 code/name 校验；`locales/zh-CN.ts`、`en-US.ts` 增菜单与文案。

## 架构约束

- 六边形：领域不依赖 Web/ORM/适配器（ArchUnit 已锁）；命令走 `Permission` 实体 + 应用层事务。
- 权限用 `hasAuthority("permission:manage")`，由 JWT 过滤器每次请求实时聚合的 authorities 校验，不改登录/过滤器。
- 统一信封 `{code,message,data}`：成功走 `ApiResponseAdvice`，业务异常在 `ApiExceptionHandler` 归位到 40903/40905/40401。
- 前端：路由权限过滤沿用 permission store（`meta.permissions`），不改机制；主色 `#4E6EF2` 已全局统一。

## 自动化测试

| 编号 | 对应验收 | 层级 | 测什么 |
|---|---|---|---|
| T1 | AC1 | 集成（后端 MockMvc） | `GET /api/permissions` 返回权限点列表（id/code/name），含种子权限点 |
| T2 | AC2 | 集成 | `POST /api/permissions` 创建成功；code 重复 → 40903；code 格式非法（无冒号/含大写）→ 40001 |
| T3 | AC3 | 集成 | `PUT /api/permissions/{id}` 改名称生效；请求体夹带 code 不改变 code（code 不可改） |
| T4 | AC4 | 集成 | `DELETE /api/permissions/{id}` 被 `role_permission` 引用 → 40905 |
| T5 | AC4 | 集成 | 未被引用的权限点可删除；删除后列表不再包含 |
| T6 | AC5 | 集成 | 无 token → 40101；普通用户（无 `permission:manage`）→ 40301 |
| T7 | AC5 | 前端 | `pnpm test:unit` + `pnpm typecheck` 绿；路由 meta 含 `permission:manage` |

## 断点

无阻断性断点。一个契约解释已写入 Story 决策记录：技术设计未给「权限点 code 不可改」分配独立错误码（仅 40903 冲突、40905 引用），故 PUT 仅收 `{name}`、code 结构上不可改；请求体若夹带 code 会被 Jackson 默认忽略，AC3 用「PUT 后 code 不变」验证。
