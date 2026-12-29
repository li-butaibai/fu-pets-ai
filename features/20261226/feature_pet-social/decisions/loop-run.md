# loop-run 进度（前端补全）

- feature：20261226/feature_pet-social
- 范围：全部已批准（11 条 Story）——前端补全（后端已实现并推送 feature/20261226/pet-social；本次做各 Story 的前端视图/路由/api 接线，依据 approved 原型 prototypes/pet-social.html）
- 状态：已完成
- 当前：
- 更新时间：2026-12-29

## 队列

| 顺序 | Story | 状态 | 分支 | 说明 |
|---|---|---|---|---|
| 1 | 01 前端基座（布局/路由/api/当前宠物/组件） | 已实现 | feature/20261226/pet-social | community，47 UT + 14 E2E 绿 |
| 2 | 02 宠物档案管理（前端） | 已实现 | feature/20261226/pet-social | community，58 UT + 20 E2E 绿 |
| 3 | 03 拉黑（前端按钮/提示） | 已实现 | feature/20261226/pet-social | community，62 UT + 24 E2E 绿 |
| 4 | 04 站内通知（前端通知中心） | 已实现 | feature/20261226/pet-social | community，69 UT + 28 E2E 绿 |
| 5 | 05 分享日常（前端发布/详情/点赞评论） | 已实现 | feature/20261226/pet-social | community，85 UT + 32 E2E 绿 |
| 6 | 06 关注（前端列表/按钮） | 已实现 | feature/20261226/pet-social | community，94 UT + 35 E2E 绿 |
| 7 | 07 频道与信息流（前端频道/大厅） | 已实现 | feature/20261226/pet-social | community，101 UT + 38 E2E 绿 |
| 8 | 08 推荐频道（前端推荐流） | 已实现 | feature/20261226/pet-social | community，103 UT 绿 |
| 9 | 09 约遛（前端列表/发起/详情/签到） | 已实现 | feature/20261226/pet-social | community，129 UT + 43 E2E 绿 |
| 10 | 10 举报（前端举报按钮） | 已实现 | feature/20261226/pet-social | community，137 UT 绿 |
| 11 | 11 后台管理（前端后台宠物/约遛） | 已实现 | feature/20261226/pet-social | community，147 UT + 50 E2E 绿 |

## 记录

- 后端已全部实现并推送（backend feature/20261226/pet-social，211 测试绿）；前端基座（community main 已合入 user-auth 前端，PR #1）。
- 前端 11 条全部实现并推送（community feature/20261226/pet-social），UT 47→147、E2E 14→50 递增全绿。
- 收尾补需求「品种主数据 + 种类扩展到 10 类」（Story 13，stories/13-breed-species.md）：后端 Species 扩 10 类 + GET /api/breeds 品种查询（backend feature/20261226/pet-social，226 测试绿）；前端种类 10 类 + 建档品种级联下拉（community feature/20261226/pet-social，UT 153、E2E 51 绿）。均已推送；自动决策见 Story 决策表（谁做的：AI）。
- 收尾补需求「年龄改成选择生日」：后端 pet 表 V8 迁移 drop age_value/age_unit 改存 birthday DATE（backend feature/20261226/pet-social，228 测试绿）；前端建档/编辑生日日期选择器 + 档案页年龄由生日推导（community feature/20261226/pet-social，UT 164、E2E 52 绿）。均已推送；自动决策见 Story 02 决策表与技术方案「领域模型 Pet」（谁做的：AI）。
- 收尾「架构重构：layer-first + presentation」（纯机械，不改业务行为/验收）：后端 social 从 feature-first 六边形四层（每子域自含 adapter.in/application/domain/adapter.out）改为 layer-first（presentation 平铺所有 Controller/DTO + walk 定时任务；application/domain/infrastructure 按 module 分包；common 不动），同步更新 ArchUnit 断言与技术方案「应用架构」「模块化设计」两节，228 测试绿；已推送 backend feature/20261226/pet-social。自动决策：WalkExpiryScheduler 归 presentation（入站触发端口，与 Controller 同类；infrastructure 只留给数据库访问 + 未来外部 HTTP/Feign 客户端 + MQ producer，后两类当前未用、留位）；谁做的：AI。
- 收尾「包结构重构：后端根包收敛到 com.fu.pets.social」（纯机械，不改业务/验收，不建 MR、不合并主分支）：后端 config/file/identity/todo 四个顶层包与主类 FuPetsBackendApplication 下沉一级到 com.fu.pets.social（social 内部 layer-first 结构不变，主类类名保留），同步更新全部 package 声明与跨包 import；测试包 identity/todo/architecture 同步下沉，ArchUnit HexagonalArchitectureTest 的 importPackages 改为 com.fu.pets.social；228 测试绿；已推送 backend feature/20261226/pet-social。自动决策：断点不问人，选不改验收也不做破坏性操作——主类类名保留、identity/todo 内部 feature-first 结构保持不动，只机械下沉包并更新引用；谁做的：AI。
- 收尾「整理性重构：presentation 细分 controller/dto(request,response)/mapper」（纯机械，不改业务/验收/API 契约，不建 MR、不合并主分支）：后端 presentation 从 38 文件平铺细分为 controller（12 个 Controller + WalkExpiryScheduler 入站触发）/ dto（request 13、response 11）/ mapper（10 个，domain→DTO 映射）；DTO 里 `from(View)` 静态工厂与 BreedController 内联转换抽成 mapper（PetMapper/PostMapper/CommentMapper/LikeMapper/FollowMapper/ChannelMapper/BlockMapper/NotificationMapper/ReportMapper/BreedMapper，FollowMapper 含 toStatusResponse）；同步更新技术方案「模块化设计」presentation 描述；228 测试绿；已推送 backend feature/20261226/pet-social。自动决策：mapper 用无状态工具风格（静态方法 + 私有构造）并全局一致；request 侧 toCommand()/toDraft() 属 DTO→command 方向、不在「domain→DTO」范围内故保留在 DTO 不动；WalkController 直接返回 application view（无 walk response DTO、无对应转换可抽），为守 API 契约不新增 WalkResponse；谁做的：AI。
- 收尾「清理：移除 todo 示例代码（脚手架遗留）」（后端 + 前端，断点不问人、不改验收、不做破坏性操作，不建 MR、不合并主分支；谁做的：AI）。后端：删除 `com.fu.pets.social.todo` 整个包（主代码 + `TodoApiTest`），删 ApiExceptionHandler 的 `TodoNotFoundException` handler、OpenApiConfig 的 Todo 描述、HexagonalArchitectureTest 注释里的 todo；新增 `V9__drop_todo.sql` drop `todo` 表（表名按 V1 实际建表），`V1` 文件保留以维持 Flyway 校验历史；清理孤儿权限点 `item:read`——`V3` 种子不动（已应用，改会校验失败），新增 `V10__drop_item_permission.sql` 先删 `role_permission` 关联（role id 1、2 各一行）再删 permission（id=4）。前端：删除 `ItemsView.vue`/`DashboardView.vue`、`api/item.ts`/`api/types/item.ts`、handlers.ts 里 items 数组与 4 个 `/api/items` handler + `ItemPayload/ItemVO/delay` 无用 import、i18n 的 `items.*`/`dashboard.*` 与 `menu.items`/`menu.dashboard` 孤儿条目。自动决策：① item:read 清理牵动既有断言，做最小改动——两处 `count("permission")` 10→9、三处 authorities/permissions 列表去掉 `item:read`、RoleManageApiTest 的权限 id 4 改用 5/6（admin 角色权限集合 10→9、预置角色改名 payload `[1,2,3,4,5]`→`[1,2,3,5]`）；PermissionManageApiTest 的「删除被引用权限」改用 `pet:read`（仍是两角色引用的权限点）；② IdentityFoundationTest 三处借用 `/api/todos` 的断言改用 identity 端点 `/api/permissions`（成功信封/缺 token 401）与 `/api/users/999999`（业务异常 40401），不再依赖被删的 todo 端点；③ 前端 `usePermission.spec.ts` 里 `item:*` 是权限指令的任意示例码、与已删 items 功能无关，保留不动；④ `dashboard.*`/`menu.dashboard` 随 DashboardView 一并清除（删除后成孤儿）。后端 `./mvnw test` 227 测试全绿；前端 `pnpm test:unit` 164、typecheck/lint/build 全绿；已推送 backend/community feature/20261226/pet-social。
- 收尾「大厅/列表卡片点赞/关注直连 + liked/followed 高亮」（断点不问人、不改验收、不做破坏性操作、不建 MR、不合并主分支；谁做的：AI）。后端：`PostResponse`/`PostView` 加 `liked`/`followed` 两个布尔；`GET /feed/recommend`、`GET /feed/channel/{species}`、`GET /posts/{id}` 增可选查询参数 `petId`（`GET /feed/follow` 原已必带并校验归属，保持一致）；无当前宠物（不传 petId）时两者返回 `false`。HallService 用新增的 `PostQuery.listLikedPostIds` + 既有 `FollowQuery.listFollowingPetIds` 批量回填（feed 列表不做逐条 N+1）；`PostService.getPost` 单条用 `postLikeRepository.exists` + `followQuery`，PostService 因此新增 post→follow 依赖（技术方案已允许该方向）。前端：`PostCard` 关注按钮按 `post.followed` 显示「已关注」/「关注」、点赞沿用 `post.liked` 高亮；`HallView` 的 `@like`/`@follow` 从跳转改为真实 handler（`postApi.like` / `followApi.follow|unfollow`），无当前宠物弹「请先在「我的」里选择当前宠物」，成功后本地即时更新卡片状态，刷新由后端 liked/followed 恢复；`PostDetailView` 补 `@follow` handler 并按后端 liked/followed 初始化；MSW mock 同步回填 liked/followed。自动决策：① liked/followed 无当前宠物时选 `false` 而非 null（前端布尔直接可用，少一层判空）；② speciesFeed/recommendFeed/getPost 的 `petId` 仅作回填提示、不做归属校验（只影响两个布尔、不改分发/可见性，避免引入新的 403 失败分支破坏既有推荐/频道浏览行为；`/feed/follow` 保持原有归属校验不变）；③ 关注「已关注」以返回 `status === 'FOLLOWING'` 为准（PENDING 不算已关注，与后端 followed 语义一致）。后端 `./mvnw test` 229 测试全绿；前端 `pnpm test:unit` 164→173、typecheck/lint/build 全绿、`pnpm test:e2e` 52→53 全绿；已推送 backend/community feature/20261226/pet-social。
