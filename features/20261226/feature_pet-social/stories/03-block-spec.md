# Spec：拉黑

- Story：`stories/03-block.md`
- 技术方案：`technical/technical-design.md`

## 实现范围

本 Story 分两轮。后端已实现并推送（backend `feature/20261226/pet-social`），本文件同时记录两轮范围；**本轮只做前端**（`repo/fu-pets-community`，接着 S02 前端档案页的 `feature/20261226/pet-social` 分支继续）。

### 后端（已完成，本轮不改）

只改服务仓 `repo/fu-pets-backend`，在 `com.fu.pets.social.moderation` 子域按六边形四层实现两级拉黑与 `isBlocked` 判定端口：

- `adapter.in.web`：`BlockController`（REST）+ `BlockRequest` / `BlockResponse`。端点统一前缀 `/api/blocks`，鉴权沿用 identity JWT，`blockerId`（= 当前登录账号 userId）从 `SecurityContextHolder` 取。
- `application`：`BlockUseCase`（port.in，拉黑/解除）+ `BlockGuard`（port.in，判定端口，供 S05/S06/S09 复用）+ `BlockService`（用例实现，同时实现两个端口）+ `BlockRepository`（port.out）+ `BlockCommand` / `BlockView`。
- `domain`：`Block` 聚合根（两级 + 状态不变量）、`BlockLevel`（PET/ACCOUNT）、`BlockStatus`（ACTIVE/REVOKED）。
- `adapter.out.persistence`：`BlockJpaEntity` / `BlockJpaRepository` / `BlockPersistenceAdapter`，落 `block` 表（V4 已建）。

依赖 pet 子域只读：新增 `PetQuery.findOwnerId` 只读端口（账号级拉黑连坐判定需读目标宠物的归属账号），不改 pet 持久化、不改已批准验收。

### 端点（后端，已完成）

| 方法 | 路径 | 行为 |
|---|---|---|
| POST | `/api/blocks` | 拉黑（宠物级 / 账号级），`level=PET` 需 `targetPetId`、`level=ACCOUNT` 需 `targetAccountId`；返回 `BlockResponse{id,level,targetPetId,targetAccountId,status}` |
| DELETE | `/api/blocks/{id}` | 解除拉黑（仅本人，幂等） |

### 判定端口（后端，已完成）

- `BlockGuard.isBlocked(blockerUserId, targetPetId)`：存在生效中的宠物级拉黑（blocker→pet），或生效中的账号级拉黑（blocker→pet 的归属账号）时为真。
- `BlockGuard.requireNotBlocked(blockerUserId, targetPetId)`：被拉黑时抛 `SocialException(40001 BLOCKED_INTERACTION)`，供 S05/S06/S09 在关注/点赞/评论/报名前调用。

### 前端（本轮）

改服务仓 `repo/fu-pets-community`，复用 S02 档案页补「他人视角」的拉黑入口（S02 档案页目前只有主人视角的编辑/删除/设为当前/关注需审核，尚无他人视角入口）：

- `api/types/social.ts`：补 `BlockVO`（`id/level/targetPetId/targetAccountId/status`）；`BlockLevel` / `BlockStatus` 类型。
- `api/social/moderation.ts`：`block` 返回 `BlockVO`（原为 `void`，解除拉黑需要 POST 返回的 `id`）；`unblock(id)` 已有。
- `utils/block.ts`（新）：纯函数 `petLevelBlockPayload(targetPetId)` 与 `accountLevelBlockPayload(targetAccountId?)`（账号级缺 `targetAccountId` 时返回 `null`，把「账号级拉黑必须带目标账号」不变量落到可测函数）。
- `views/pet/PetProfileView.vue`：加他人视角。加载时并行取 `petApi.get` 与 `petApi.listMine`，`isMine = mine 列表含该 pet.id`。主人视角保持 S02 现状（编辑/删除/设为当前/关注需审核）；他人视角改为只读 + 「关注」按钮 + 「拉黑」下拉（宠物级可用、账号级置灰，见决策）。拉黑成功后内存持有 `BlockVO.id` 显示「解除拉黑」，解除后回落「拉黑」。
- `mocks/handlers.ts`：补 `/api/blocks`、`/api/blocks/:id`、`/api/pets/:id/follow` 处理器，并把 `/api/pets/mine` 改为按 token 归属过滤（宠物增加内部归属映射），供 E2E 模拟真实后端。
- `locales/*`：补 `block` 与 `pet.follow/followed/followSuccess` 文案。

接线后端 API：POST `/api/blocks`、DELETE `/api/blocks/{id}`（复用 S02 档案页他人视角入口）；「关注」按钮调 S06 的 `followApi.follow`（`POST /pets/{id}/follow`）以触发 40001 拦截提示「无法互动该宠物」。

## 架构约束

### 后端（已完成）

- 遵守 `architecture.md` / `layers.md`：领域层只依赖自身 + `social.common`（`SocialErrorCode` / `SocialException`），不依赖 Web、ORM、适配器；既有 `HexagonalArchitectureTest` 继续生效。
- 错误码全部走 `social.common.SocialErrorCode` + `SocialException`，映射进 identity 全局 `ApiExceptionHandler`（S01 已接），不新建 advice。本 Story 用到的错误码：`60002 BLOCK_CONFLICT`（拉黑对象不存在或已拉黑）、`40001 BLOCKED_INTERACTION`（被拉黑互动拦截）、`10002/10003/10004`（权限/不存在/参数）。
- 子域间只通过 application 端口交互：moderation → pet 走新增只读端口 `PetQuery.findOwnerId`，不跨子域直连 `pet` 表；moderation → identity 走既有 `UserRepository` 读端口（校验目标账号存在）。
- `block` 表已在 `V4__init_social.sql` 建好，本 Story 不新增/修改迁移。

### 前端（本轮）

- Vue 分层（`layers.md`）：views 做布局与路由级组合；`api/social/moderation.ts` 按资源调用；组件收 props、发事件；不把服务端业务规则写成第二套权威。前端只负责两级拉黑入口与调用，`isBlocked` 判定、40001 拦截的权威在后端 `BlockGuard`。
- 解除拉黑依赖后端 `POST /api/blocks` 返回的 `BlockVO.id`（`DELETE /api/blocks/{id}` 需要 id）；前端无 `GET /blocks` 查询端口，拉黑态只在本次拉黑成功后内存持有，刷新后回落到「拉黑」默认态（不做后端改动，见决策）。
- 账号级拉黑需要 `targetAccountId`，但档案响应不含归属账号 id，前端无法构造合法账号级请求：账号级选项保留但置灰（见决策），宠物级拉黑/解除全量可用。
- 被拉黑互动的 40001 提示「无法互动该宠物」由既有 http 层透出后端 `message`，前端不另写一套文案。

## 自动化测试

开发业务代码之前先生成这些用例，落到要改的 `repo/<repo>/`，开发完成后验证。

### 后端（已完成）

| 编号 | 对应验收 | 层级 | 测什么 | 落点 |
|---|---|---|---|---|
| T1 | AC1 | UT | 宠物级拉黑：`Block.create(blocker,"PET",pet,null)` → ACTIVE、level=PET、targetPetId 置位、targetAccountId 置空 | `src/test/java/com/fu/pets/social/moderation/BlockDomainTest.java` |
| T2 | AC2 | UT | 账号级拉黑：`level=ACCOUNT` → targetAccountId 置位、targetPetId 置空 | 同上 |
| T3 | AC3 | UT | `revoke()` → REVOKED、isActive=false | 同上 |
| T4 | 失败分支 | UT | 非法 level / level 缺对应 target / blocker 为空 → 10004 | 同上 |
| T5 | AC1 | E2E | POST 宠物级拉黑成功 → code=0；`BlockGuard.isBlocked(blocker, pet)` 为真 | `src/test/java/com/fu/pets/social/BlockApiTest.java` |
| T6 | AC2 | E2E | 账号级拉黑 → 目标账号名下两只宠物的 `isBlocked` 均为真 | 同上 |
| T7 | AC3 | E2E | DELETE 解除后 `isBlocked` 为假、`requireNotBlocked` 不再抛 | 同上 |
| T8 | AC4 | E2E | 被拉黑后 `requireNotBlocked(blocker, pet)` 抛 `SocialException(40001)` | 同上 |
| T9 | 失败分支 | E2E | 重复拉黑 → 60002；目标宠物/账号不存在 → 60002 | 同上 |
| T10 | 失败分支 | E2E | 非法 level / level 缺对应 target → 10004 | 同上 |
| T11 | 失败分支 | E2E | 解除不存在的拉黑 → 10003；解除他人拉黑 → 10002 | 同上 |

### 前端（本轮）

| 编号 | 对应验收 | 层级 | 测什么 | 落点 |
|---|---|---|---|---|
| F1 | AC1/AC2 | UT | `petLevelBlockPayload(3)` → `{level:'PET',targetPetId:3}`；`accountLevelBlockPayload(9)` → `{level:'ACCOUNT',targetAccountId:9}`；`accountLevelBlockPayload(undefined)` → `null`（账号级缺目标账号不可构造） | `src/utils/__tests__/block.spec.ts` |
| F2 | AC1/AC3 | UT | `moderationApi.block(payload)` POST `/blocks` 并透传 payload、返回 `BlockVO`；`moderationApi.unblock(id)` DELETE `/blocks/{id}` | `src/api/social/__tests__/social-api.spec.ts` |
| F3 | AC1 | E2E | 他人视角：非主人打开档案页只见「关注/拉黑」，无编辑/删除/设为当前 | `e2e/block.spec.ts` |
| F4 | AC1/AC3 | E2E | 宠物级拉黑成功 → 出现「解除拉黑」；解除成功 → 回落「拉黑」 | 同上 |
| F5 | AC4 | E2E | 拉黑后点「关注」被拦截并提示「无法互动该宠物」 | 同上 |

UT 覆盖拉黑 payload 不变量与 api 映射；E2E 从浏览器入口（MSW mock，`VITE_USE_MOCK=true`）走到可观察结果（他人/主人视角按钮差异、拉黑/解除态切换、40001 拦截文案）。给人执行的测试计划和报告由 `quality` 写。

## 断点

无。来源为 loop-run，三处后端取舍（判定端口签名、AC4 验证层级、BlockGuard 落地为应用端口）与四处前端取舍（他人视角用 `listMine` 成员判定、解除依赖 POST 返回 id、账号级因缺归属账号 id 置灰、关注按钮最小可用）均写入 Story 决策记录，不改已批准验收、不做破坏性操作、不做后端改动。
