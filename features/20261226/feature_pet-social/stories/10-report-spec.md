# Spec：举报

- Story：`stories/10-report.md`
- 技术方案：`technical/technical-design.md`

## 实现范围

只改后端 `repo/fu-pets-backend`（worktree 分支 `feature/20261226/pet-social`），不建 community worktree（沿用 S02–S09 决策：community 前端基座未就绪）。

在 `com.fu.pets.social.moderation` 子域新增举报聚合与两条入口：

- `POST /api/reports`：登录用户提交举报（对象类型 + 对象 id + 原因）→ 生成「待处理」。
- `POST /api/admin/reports/{id}/resolve`：管理员处理举报，resolution ∈ OFFLINE / BAN / IGNORE。

跨子域能力按技术方案「模块化设计」：moderation 只经 application 端口消费 pet/post/walk（被举报对象）与 identity（封禁），不跨子域直连对方持久化。

| 层 | 落点 |
|---|---|
| moderation.domain | `Report` 聚合 + `ReportTargetType` / `ReportResolution` / `ReportStatus` 枚举 |
| moderation.application | `ReportUseCase`（port.in）、`ReportRepository` / `ReportedTargetPort`（port.out）、`ReportService` |
| moderation.adapter.in.web | `ReportController`（提交）、`AdminReportController`（resolve） |
| moderation.adapter.out | `ReportPersistenceAdapter`（持久化）、`ReportedTargetAdapter`（委托 pet/post/walk 端口） |
| pet / post / walk 增量 | 新增 `PetModeration` / `PostModeration` / `WalkModeration` 端口与 `markOffline()` 领域方法；`WalkStatus` 增 OFFLINE；post 详情与 walk 列表/详情对 OFFLINE 公开侧隐藏 |

## 架构约束

- 领域不依赖 Web / ORM / 适配器（ArchUnit `HexagonalArchitectureTest` 已锁）；`Report` 与枚举在 `moderation.domain`，解析与状态转移（PENDING→RESOLVED）留在领域，错误码走 `SocialException(SocialErrorCode)`。
- 跨子域只经 application 端口：下架/归属解析走新增的 pet/post/walk port.in；封禁复用 identity `UserManageUseCase.disableUser`（status=DISABLED + 踢下线）。
- 管理员判定复用 identity RBAC：`UserRepository.findRoleCodesByUserId(adminId)` 含 `admin`，非管理员抛 `70001`。
- 公开侧不可见落点：pet 已由 S02 `requireVisible` 处理；post 详情对 OFFLINE 返回 10003；walk 列表排除、详情对 OFFLINE 返回 10003。信息流本就用 NORMAL 过滤。

## 自动化测试

开发业务代码之前先生成这些用例，并落到要改的 `repo/fu-pets-backend`。开发完成后再验证。每条对应本 Story 的一条验收，或一个失败分支。给人执行的计划和报告不写在这里。

| 编号 | 对应验收 | 层级 | 测什么 | 落点 |
|---|---|---|---|---|
| T1 | AC1 | E2E | 提交举报生成 status=PENDING | `ReportApiTest.submitReportCreatesPendingReport` |
| T2 | AC2 | E2E | 非法对象类型返回 60001 | `ReportApiTest.invalidTargetTypeReturns60001` |
| T3 | AC2 | UT | `Report.create` 非法/空类型 → 60001 | `ReportDomainTest` |
| T4 | AC3 | E2E | 下架宠物 status=OFFLINE 且公开详情 404 | `ReportApiTest.offlinePetHidesFromPublic` |
| T5 | AC3 | E2E | 下架动态 status=OFFLINE 且公开详情 404 | `ReportApiTest.offlinePostHidesFromPublic` |
| T6 | AC3 | E2E | 下架约遛 status=OFFLINE 且列表/详情隐藏 | `ReportApiTest.offlineWalkHidesFromPublic` |
| T7 | AC4 | E2E | 封禁把归属账号 status 置 DISABLED | `ReportApiTest.banDisablesOwnerAccount` |
| T8 | AC5 | E2E | 忽略不改对象、举报置已处理 | `ReportApiTest.ignoreLeavesTargetUntouched` |
| T9 | 失败分支 | UT | 已处理举报再 resolve / 非法 resolution → 10004 | `ReportDomainTest` |
| T10 | 失败分支 | E2E | 非管理员 resolve → 70001 | `ReportApiTest.nonAdminResolveReturns70001` |
| T11 | 失败分支 | E2E | resolve 不存在的举报 → 10003 | `ReportApiTest.resolveMissingReportReturns10003` |
| T12 | 领域不变量 | UT | `markOffline()` 置 OFFLINE | `PetDomainTest` / `PostDomainTest` / `WalkDomainTest` |

层级只写「UT」或「E2E」。UT 覆盖领域不变量和失败分支。E2E 从调用方可见的入口走到可观察结果；本 Story 无界面改动，用 MockMvc 从 HTTP 入口走到 DB 可观察状态。

## 断点

无（来源 loop-run）。本 Story 的自动决策见 `stories/10-report.md` 决策记录。
