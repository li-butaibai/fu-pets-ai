# Spec：后台管理

- Story：`stories/11-admin.md`
- 技术方案：`technical/technical-design.md`

## 实现范围

只改后端 `repo/fu-pets-backend`（worktree 分支 `feature/20261226/pet-social`），不建 community worktree（沿用 S02–S10 决策：community 前端基座未就绪）。后台只读检索/筛选，下架/封禁走 S10，不新增 `/admin/*/offline` 独立端点。

新增/扩展两个只读入口：

- `GET /api/admin/pets?ownerKeyword=&region=&species=&breed=`：管理员检索筛选宠物，含私有字段与主人信息。
- `GET /api/admin/walks?keyword=&region=&initiator=&status=&from=&to=`：管理员检索筛选约遛，含发起人信息。

跨子域按技术方案「模块化设计」：`admin` 只经 application 端口消费 `pet` / `walk` / `moderation`，不跨子域直连对方持久化；管理员判定经 moderation 新增 `AdminGuard` 端口复用 identity RBAC。

| 层 | 落点 |
|---|---|
| admin.application | `AdminUseCase`（port.in）、`AdminService` |
| admin.adapter.in.web | `AdminController`（两个 GET） |
| moderation 增量 | `AdminGuard`（port.in）+ `AdminGuardService`（role code `admin` 判定，非管理员 70001） |
| pet 增量 | `PetAdminView` 读模型、`PetQuery.listAdminPets` / `findPetIdsByOwnerKeyword`、`PetRepository.findAll` |
| walk 增量 | `WalkAdminView` 读模型、`WalkQuery.listAdminWalks`（port.in）、`WalkRepository.findByInitiatorPetIdIn` / `findBySignupPetIdIn` |

## 架构约束

- 领域不依赖 Web / ORM / 适配器（ArchUnit `HexagonalArchitectureTest` 已锁）；admin 无新聚合，读操作走查询模型直接组装返回，不还原聚合。
- 跨子域只经 application 端口：admin → pet/walk 的 port.in，admin → moderation 的 `AdminGuard`；不跨子域直连对方持久化。
- 管理员判定复用 identity RBAC：`UserRepository.findRoleCodesByUserId` 含 `admin`，非管理员抛 `70001`。
- 宠物后台列表含 NORMAL 与 OFFLINE（已下架后台仍可见）、不含 DELETED（已删除不可恢复）；约遛后台列表含全部状态（含 OFFLINE）。
- 私有字段（weight / neuterVaccine / adoption）在 admin 宠物视图始终返回；普通用户视图仍由 S02 仅主人可见。

## 自动化测试

开发业务代码之前先生成这些用例，并落到要改的 `repo/fu-pets-backend`。开发完成后再验证。每条对应本 Story 的一条验收，或一个失败分支。

| 编号 | 对应验收 | 层级 | 测什么 | 落点 |
|---|---|---|---|---|
| T1 | AC4 | UT | `AdminGuardService.requireAdmin`：无 admin 角色 / null → 70001 | `AdminGuardServiceTest` |
| T2 | AC1 | E2E | 管理员列宠物含私有字段与主人信息 | `AdminApiTest.adminPetsIncludePrivateFields` |
| T3 | AC1 | E2E | 按用户名 / 手机号检索宠物 | `AdminApiTest.adminPetsFilterByOwnerKeyword` |
| T4 | AC1 | E2E | 按种类 / 品种 / 区域组合筛选宠物 | `AdminApiTest.adminPetsFilterBySpeciesBreedRegion` |
| T5 | AC1 | E2E | 非法种类 → 10004 | `AdminApiTest.adminPetsInvalidSpecies` |
| T6 | 失败分支 | E2E | 已下架宠物后台仍可见（含 OFFLINE） | `AdminApiTest.adminPetsIncludeOffline` |
| T7 | AC2 | E2E | 管理员列约遛全量（含取消 / 下架） | `AdminApiTest.adminWalksListAll` |
| T8 | AC2 | E2E | 按用户名 / 手机号检索命中发起人或参与者 | `AdminApiTest.adminWalksKeywordMatchesInitiatorOrParticipant` |
| T9 | AC2 | E2E | 按发起人 / 区域 / 时间 / 状态筛选约遛 | `AdminApiTest.adminWalksFilterByInitiatorRegionTimeStatus` |
| T10 | AC2 | E2E | 非法状态 → 10004 | `AdminApiTest.adminWalksInvalidStatus` |
| T11 | AC4 | E2E | 非管理员访问两个后台接口 → 70001 | `AdminApiTest.nonAdminReturns70001` |

层级只写「UT」或「E2E」。UT 覆盖失败分支；E2E 从调用方可见的 HTTP 入口走到 DB 可观察状态（MockMvc + H2，无界面改动）。

## 断点

无（来源 loop-run）。本 Story 的自动决策见 `stories/11-admin.md` 决策记录。
