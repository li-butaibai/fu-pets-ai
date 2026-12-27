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
