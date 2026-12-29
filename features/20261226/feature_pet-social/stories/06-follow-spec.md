# Spec：关注

- Story：`stories/06-follow.md`（approved）
- 技术方案：`technical/technical-design.md`（approved）

## 实现范围

只改 `repo/fu-pets-backend` 的 `follow` 子域（当前只有四层 `package-info.java` 占位），在 `feature/20261226/pet-social` 分支上补齐六边形四层：

| 层 | 落点 |
|---|---|
| domain | `follow/domain/Follow.java`（聚合）、`follow/domain/FollowStatus.java`（枚举 PENDING/FOLLOWING/REJECTED） |
| application | `port/in/FollowUseCase.java`、`port/out/FollowRepository.java`、`service/FollowService.java`、`FollowView.java` |
| adapter.in | `adapter/in/web/FollowController.java`、`FollowRequest.java`、`FollowResponse.java` |
| adapter.out | `adapter/out/persistence/FollowJpaEntity.java`、`FollowJpaRepository.java`、`FollowPersistenceAdapter.java` |

API（沿用技术方案，落在既有 `/api` 前缀与统一信封下）：

| 方法 | 路径 | 说明 |
|---|---|---|
| POST | `/api/pets/{id}/follow` | 关注目标宠物 `{id}`；当前宠物（follower）由请求体 `petId` 传入 |
| DELETE | `/api/pets/{id}/follow?petId=` | 取消关注（已关注）或撤回请求（待审核），删关系行 |
| GET | `/api/pets/{id}/followers` | 当前宠物的粉丝列表（`{id}` 须为本人宠物） |
| GET | `/api/pets/{id}/following` | 当前宠物的关注列表（`{id}` 须为本人宠物） |
| POST | `/api/follow-requests/{id}/approve` | 同意关注请求 |
| POST | `/api/follow-requests/{id}/reject` | 拒绝关注请求 |

不实现信息流（S07 关注频道的消费），只提供关注关系。

## 架构约束

- 领域层 `Follow` 不依赖 Web/ORM/适配器（由 `HexagonalArchitectureTest` 锁住，`follow` 已在 `com.fu.pets` 包树内自动被覆盖）。
- 只调用上游已就绪端口，不读其内部实现：
  - `PetQuery.findOwnerId(petId)`：解析宠物归属账号、校验当前宠物归属（`requireOwnedPet`）。
  - `PetUseCase.getPet(petId, viewerId)`：校验目标宠物存在/可见（已下架对非主人不可见=不可再被关注），并读取 `followRequiresApproval`（`PetView` 已有该字段，无需扩展端口）。
  - `BlockGuard.requireNotBlocked(targetOwnerId, followerPetId)`：目标方主人拉黑当前宠物时抛 `40001`。
  - `NotificationWriter.write(recipientId, type, refType, refId)`：关注生效写「被关注」，需审核写「关注请求」。
- 跨子域交互只经 application 端口；`follow` 依赖 `pet`（查询/读模型）与 `moderation`/`notification` 端口，不直连对方持久化。
- 列表读操作走查询模型：`FollowRepository` 取关系后，经 `PetUseCase.getPet` 组装 `PetView` 返回，不为查询还原聚合。
- 写操作在应用层明确事务边界（`follow`/`unfollow`/`approve`/`reject` 为 `@Transactional`，列表为 `readOnly`）。
- 通知同事务同步写（MVP，沿用 S04 端口）。

## 自动化测试

| 编号 | 对应验收 | 层级 | 测什么 | 落点 |
|---|---|---|---|---|
| F1 | AC1 | UT | `Follow.create(..., approval=false)` 得 FOLLOWING | `src/test/java/com/fu/pets/social/follow/FollowDomainTest.java` |
| F2 | AC2 | UT | `Follow.create(..., approval=true)` 得 PENDING；`approve()`→FOLLOWING；`reject()`→REJECTED | 同上 |
| F3 | 失败分支 | UT | 自关注（follower==following）、空 id → BAD_REQUEST | 同上 |
| F4 | 失败分支 | UT | 对非 PENDING 执行 approve/reject、对非 REJECTED 执行 reapply → BAD_REQUEST | 同上 |
| F5 | AC1+AC6 | E2E | 默认关注立即 FOLLOWING，目标主人收到 FOLLOWED 通知 | `src/test/java/com/fu/pets/social/FollowApiTest.java` |
| F6 | AC2+AC6 | E2E | 需审核 → PENDING + FOLLOW_REQUEST 通知；同意后 FOLLOWING | 同上 |
| F7 | AC2 | E2E | 拒绝后 REJECTED | 同上 |
| F8 | AC3 | E2E | 取消关注后关系解除，关注列表不再含目标 | 同上 |
| F9 | AC4 | E2E | 关注列表与粉丝列表按当前宠物返回对应宠物 | 同上 |
| F10 | AC5 | E2E | 被目标方拉黑后发起关注 → 40001 | 同上 |
| F11 | 失败分支 | E2E | 用他人宠物关注（10002）、目标不存在（10003）、非主人 approve/reject（10002）、approve 非 PENDING（10004）、取消不存在的关注（10003） | 同上 |

层级只写「UT」或「E2E」。给人执行的测试计划和报告由 `quality` 另写，不在此。

## 断点

无阻塞断点。三个 loop-run 决策（不影响已批准验收、非破坏性）已记入 Story 决策表：

1. 「当前宠物」非服务端持久化状态（`switchPet` 只校验归属），关注请求以请求体 `petId`、取消以查询参数 `petId` 显式携带 follower，与 post 的「petId 入请求体」一致。
2. `followRequiresApproval` 复用 `PetUseCase.getPet` 返回的 `PetView.followRequiresApproval`，不新增 pet 端口。
3. DELETE `/follow` 同时覆盖「取消关注（FOLLOWING）」与「撤回请求（PENDING）」两种情况，均删关系行；REJECTED 也可删除。

---

# 前端范围（前端补全轮 · loop-run）

- Story：`stories/06-follow.md`
- UI 依据：approved 原型 `prototypes/pet-social.html`「我的 / 我的关注」+ 业务方案「关注 · 界面操作」
- 服务仓：`repo/fu-pets-community`（feature 分支 `feature/20261226/pet-social`，S01–S05 已推，本轮接着做）

## 实现范围

只改服务仓 `repo/fu-pets-community`，实现关注按钮、我的关注/我的粉丝列表并接线后端已推送的 follow API：

| 层 | 落点 |
|---|---|
| 页面·档案 | `views/pet/PetProfileView.vue`（补全关注按钮三态：未关注=关注 / 已关注=取消 / 需审核=已申请；无当前宠物拦截） |
| 页面·列表 | `views/follow/FollowListView.vue`（新建，`mode=following|followers` 复用一组件）+ 路由 `/me/following`、`/me/followers`（hidden，`me:read`） |
| 页面·我的 | `views/me/MeView.vue`（当前宠物卡内新增「我的关注 / 我的粉丝」入口，带计数） |
| 接口封装 | `api/social/follow.ts`（按后端契约修正：`follow(targetId, followerPetId)` 请求体 `petId`；`unfollow(targetId, followerPetId)` 查询参数 `petId`；删除后端不存在的 `requests()`） |
| 类型 | `api/types/social.ts`（新增后端对齐的 `FollowResult`） |
| 路由/文案 | `router/routes.ts`（`me/following`、`me/followers`）、`locales/zh-CN.ts` + `en-US.ts`（`menu.myFollowing/myFollowers`、`follow.*`、`pet.applied/unfollowSuccess/noCurrentPet`） |
| Mock | `mocks/handlers.ts`（follow 状态 + POST/DELETE `/api/pets/:id/follow`、GET `/api/pets/:id/following|followers`；`user` 账号补一只宠物「球球」作 follower 身份） |

后端实际契约（本轮对齐依据，后端为唯一权威）：`POST /api/pets/{id}/follow` 请求体 `{petId}` 返回 `FollowResponse {id, followerPetId, followingPetId, status, createdAt, updatedAt}`；`DELETE /api/pets/{id}/follow?petId=` 返回空；`GET /api/pets/{id}/following|followers` 返回 `PetResponse[]`（仅含 FOLLOWING 关系）；`POST /api/follow-requests/{id}/approve|reject`（S04 已接）。

## 架构约束

- Vue 不把服务端业务规则写成另一套权威（`architecture.md`/`layers.md`）：关注状态以后端返回为准（`FollowResponse.status`、`following` 列表），前端只做展示态与「无当前宠物」的交互拦截。
- 页面/组件不拼接口地址、不绕接口封装：统一走 `api/social/follow` + `utils/http`。
- 复用 `stores/currentPet`（当前宠物 = follower）；关注/取消关注均显式携带 follower `petId`，与后端「当前宠物不落库」决策一致。
- 关注列表/粉丝列表为只读查询，按当前宠物组装 `PetSummary` 展示；列表页取消关注后本地移除，不复制后端关系判定。

## 自动化测试

开发业务代码之前先生成这些用例，落到 `repo/fu-pets-community`，开发完成后验证。

| 编号 | 对应验收 | 层级 | 测什么 | 落点 |
|---|---|---|---|---|
| G1 | 契约 | UT | `followApi.follow(target, follower)` 映射 POST body `{petId}`；`unfollow` 映射 DELETE `?petId=` | `src/api/social/__tests__/social-api.spec.ts` |
| G2 | AC1/AC3 | UT | 档案页：未关注点「关注」调 `follow(petId, currentPetId)`，返回 FOLLOWING → 显示「已关注」 | `src/views/pet/__tests__/PetProfileView.spec.ts` |
| G3 | AC3 | UT | 已关注点「已关注」调 `unfollow`，回到「关注」 | 同上 |
| G4 | AC2 | UT | 需审核目标点「关注」返回 PENDING → 显示「已申请」（禁用） | 同上 |
| G5 | 失败分支 | UT | 无当前宠物点「关注」→ 提示「请先选择当前宠物」，不调 follow | 同上 |
| G6 | AC4 | UT | 关注列表渲染当前宠物关注列表，每项「已关注」点取消调 `unfollow` 并从列表移除 | `src/views/follow/__tests__/FollowListView.spec.ts` |
| G7 | AC4 | UT | 粉丝列表渲染粉丝且不带取消按钮；无当前宠物提示 | 同上 |
| G8 | 入口 | UT | MeView：有当前宠物显示「我的关注/我的粉丝」并带计数 | `src/views/me/__tests__/MeView.spec.ts` |
| G9 | AC1/AC3 | E2E | 设当前宠物→进他人档案点关注→「已关注」→再点取消→「关注」 | `e2e/follow.spec.ts` |
| G10 | AC2 | E2E | 需审核目标点关注→「已申请」 | 同上 |
| G11 | AC4 | E2E | 「我的」进「我的关注」列表，点「已关注」取消后列表移除 | 同上 |
| G12 | AC5 | E2E | 被拉黑后点关注被 40001 拦截（沿用 S03，见断点决策 4） | `e2e/block.spec.ts`（更新 setup） |

层级说明：UT 用 Vitest（jsdom + @vue/test-utils + Pinia，`vi.mock` 掉 api/router/feedback）；E2E 用 Playwright + MSW（`VITE_USE_MOCK=true`，自包含，不依赖本地后端）。

## 断点

无阻塞断点。以下为 loop-run 自动决策（写入 Story 决策记录，不向人提问，均不改已批准验收、不做破坏性操作）：

1. **关注状态无专用查询端点**：后端无「当前宠物对目标宠物的关注状态」读接口。已关注 = 目标 ∈ `GET /pets/{currentPetId}/following`；已申请（PENDING）= 关注 POST 返回 `status=PENDING` 会话内持有。刷新后 PENDING 无法再导出，按钮回落「关注」，再点关注幂等（后端返回既有 PENDING、不重复通知），安全重入「已申请」。
2. **「关注未通过」不可触发（后端缺口）**：后端拒绝不另发通知、无出站关注请求查询端点、POST /follow 永不返回 REJECTED，请求方无法得知被拒。「关注未通过」提示本轮不接线，记为后端缺口。
3. **「无法关注该宠物」与 S03 40001 文案冲突**：技术方案 40001 message 为「无法互动该宠物」（S03 已实现且 e2e 断言）。关注被拉黑沿用后端 40001 文案「无法互动该宠物」，不做关注专属覆盖，避免改 S03 已批准验收。
4. **无当前宠物不可关注**：关注为宠物级，无当前宠物时点「关注」提示「请先在「我的」里选择当前宠物」。为保住 block.spec.ts「拉黑后关注被 40001 拦截」用例，给 mock 的 `user` 账号补宠物「球球」并在该用例先设当前宠物（S03 验收不变，仅补足 setup）。
5. **「已申请」为状态展示**：需审核目标申请后显示「已申请」（禁用态）。撤回未处理请求本轮不做（界面操作未规定「已申请」点击行为，主范围仅「已关注=取消」；后端 DELETE 已覆盖撤回，留待需要时接）。
6. **我的关注/粉丝计数**：后端无计数端点，Me 页按当前宠物拉 `following`/`followers` 列表长度展示计数；无当前宠物时不显示计数。
