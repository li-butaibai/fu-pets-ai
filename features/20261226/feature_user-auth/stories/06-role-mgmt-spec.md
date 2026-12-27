# Spec：角色管理（Story 06）

- Story：`stories/06-role-mgmt.md`（AC1~AC7）
- 技术方案：`technical/technical-design.md`（错误码 40902/40904/40907）

## 实现范围

**后端 `worktrees/fu-pets-backend`**（`com.fu.pets.identity`，六边形，续做 04 的只读 `GET /api/roles`）：

- 领域：新增 `RoleCodeConflictException`(40902)、`RoleInUseException`(40904)、`PresetRoleProtectedException`(40907)、`RoleNotFoundException`(40401)。
- 应用端口/服务：新增 `RoleManageUseCase` + `RoleManageService`（create/update/delete）；复用已有 `RoleQuery` 做列表（`RoleRepository.findAll()` 补载 `permissionIds`）。
- 出站：`RoleRepository` 增 `save/deleteById/existsUserRoleReference`；`RolePersistenceAdapter` 补 `role_permission` 读写与 `user_role` 引用计数；`RoleJpaRepository` 增原生查询。
- 入站：`RoleController` 补 POST/PUT/DELETE；`RoleResponse` 增 `permissionIds`；新增 `CreateRoleRequest`/`UpdateRoleRequest`；`ApiExceptionHandler` 归位 4 个新异常；`SecurityConfig` 把 `/api/roles/**` 全量收紧到 `role:manage`。

**前端 `worktrees/fu-pets-community`**：

- `src/api/types/role.ts` / `src/api/role.ts`：补 `permissionIds` 与 create/update/remove。
- `src/utils/validate.ts`：补 `roleCreateSchema`/`roleUpdateSchema`。
- `src/views/roles/RolesView.vue`：新建角色管理页（列表/新建/编辑勾选权限点/删除，复用 BaseTable；预置角色不可删/改名）。
- `src/router/routes.ts` + `types/router.d.ts` + `src/stores/permission.ts` + `src/layouts/DefaultLayout.vue`：落地「系统配置 > 用户管理 / 权限管理 > 角色管理 / 权限点管理」三级导航；三级以内容区横向标签呈现，角色页路由 `meta.permissions: ['role:manage']`。
- `src/locales/*`：补 `menu.system/permissionMgmt/roles` 与 `roles.*`。

主色 `#4E6EF2` 已在 02 全局落地，本 Story 无需改动。

## 架构约束

- 六边形：领域不依赖 Web/ORM；写走应用层事务，`role_permission`/`user_role` 是纯关联表，用原生轻量查询（对齐 05 的 `PermissionPersistenceAdapter` 做法）。
- 权限点字典复用 05 的 `/api/permissions` 作为勾选数据源，不重复实现权限点增删。
- 改权限即时生效：01 的 `JwtAuthenticationFilter` 每请求实时聚合，无需额外实现，仅以测试验证（AC6）。

## 自动化测试

| 编号 | 对应验收 | 层级 | 测什么 |
|---|---|---|---|
| T1 | AC1 | 集成 | GET `/api/roles` 返回 code/名称/system/permissionIds |
| T2 | AC2 | 集成 | POST 新建角色；code 重复 → 40902；code 格式非法 → 40001 |
| T3 | AC3 | 集成 | PUT 改名称/权限点生效；请求体夹带 code 被忽略（code 不变） |
| T4 | AC4 | 集成 | 预置角色改名 → 40907；删除预置角色 → 40907 |
| T5 | AC5 | 集成 | 删除被用户使用（user_role 引用）的角色 → 40904 |
| T6 | AC2/AC5 | 集成 | 删除无引用角色成功；角色列表不含已删角色 |
| T7 | 权限约束 | 集成 | `/api/roles` 无 token → 401；`role:manage` 之外的登录用户 → 403 |
| T8 | AC6 | 集成 | 改角色权限后，该角色用户下一次请求按新权限聚合（无权限 → 403） |
| F1 | AC7 | 单元 | `roleCreateSchema`/`roleUpdateSchema` 校验（code 小写、名称非空、permissionIds） |

## 断点

无。两处取舍已按「不改已批准验收、不做破坏性操作」自行决定并写入 Story 决策记录：
1. 角色页勾选数据源复用 05 的 `/api/permissions`（`permission:manage`）；种子 admin 同时持有 `role:manage`+`permission:manage`，实际可闭环。给 `/api/permissions` 的 GET 额外放行 `role:manage` 属改 05 已批准安全契约，不做。
2. 前端按已批准原型落地「系统配置」一级 + 内容区三级横向标签，现有 用户/权限点 页仅重组路由层级，不删除、不改其页面逻辑。
