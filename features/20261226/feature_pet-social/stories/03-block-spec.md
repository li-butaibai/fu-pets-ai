# Spec：拉黑

- Story：`stories/03-block.md`
- 技术方案：`technical/technical-design.md`

## 实现范围

只改服务仓 `repo/fu-pets-backend`（本 Story 无前端改动），在 `com.fu.pets.social.moderation` 子域按六边形四层实现两级拉黑与 `isBlocked` 判定端口：

- `adapter.in.web`：`BlockController`（REST）+ `BlockRequest` / `BlockResponse`。端点统一前缀 `/api/blocks`，鉴权沿用 identity JWT，`blockerId`（= 当前登录账号 userId）从 `SecurityContextHolder` 取。
- `application`：`BlockUseCase`（port.in，拉黑/解除）+ `BlockGuard`（port.in，判定端口，供 S05/S06/S09 复用）+ `BlockService`（用例实现，同时实现两个端口）+ `BlockRepository`（port.out）+ `BlockCommand` / `BlockView`。
- `domain`：`Block` 聚合根（两级 + 状态不变量）、`BlockLevel`（PET/ACCOUNT）、`BlockStatus`（ACTIVE/REVOKED）。
- `adapter.out.persistence`：`BlockJpaEntity` / `BlockJpaRepository` / `BlockPersistenceAdapter`，落 `block` 表（V4 已建）。

依赖 pet 子域只读：新增 `PetQuery.findOwnerId` 只读端口（账号级拉黑连坐判定需读目标宠物的归属账号），不改 pet 持久化、不改已批准验收。

### 端点

| 方法 | 路径 | 行为 |
|---|---|---|
| POST | `/api/blocks` | 拉黑（宠物级 / 账号级），`level=PET` 需 `targetPetId`、`level=ACCOUNT` 需 `targetAccountId` |
| DELETE | `/api/blocks/{id}` | 解除拉黑（仅本人，幂等） |

### 判定端口

- `BlockGuard.isBlocked(blockerUserId, targetPetId)`：存在生效中的宠物级拉黑（blocker→pet），或生效中的账号级拉黑（blocker→pet 的归属账号）时为真。
- `BlockGuard.requireNotBlocked(blockerUserId, targetPetId)`：被拉黑时抛 `SocialException(40001 BLOCKED_INTERACTION)`，供 S05/S06/S09 在关注/点赞/评论/报名前调用。

## 架构约束

- 遵守 `architecture.md` / `layers.md`：领域层只依赖自身 + `social.common`（`SocialErrorCode` / `SocialException`），不依赖 Web、ORM、适配器；既有 `HexagonalArchitectureTest` 继续生效。
- 错误码全部走 `social.common.SocialErrorCode` + `SocialException`，映射进 identity 全局 `ApiExceptionHandler`（S01 已接），不新建 advice。本 Story 用到的错误码：`60002 BLOCK_CONFLICT`（拉黑对象不存在或已拉黑）、`40001 BLOCKED_INTERACTION`（被拉黑互动拦截）、`10002/10003/10004`（权限/不存在/参数）。
- 子域间只通过 application 端口交互：moderation → pet 走新增只读端口 `PetQuery.findOwnerId`，不跨子域直连 `pet` 表；moderation → identity 走既有 `UserRepository` 读端口（校验目标账号存在）。
- `block` 表已在 `V4__init_social.sql` 建好，本 Story 不新增/修改迁移。

## 自动化测试

开发业务代码之前先生成这些用例，落到 `repo/fu-pets-backend`，开发完成后验证。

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

UT 覆盖领域不变量与失败分支；E2E 从 `POST /api/blocks` / `DELETE /api/blocks/{id}` 入口（MockMvc + H2 test profile）走到可观察结果（响应信封 code/data、`BlockGuard` 判定端口答案）。AC4 的端到端拦截（关注/点赞/评论/报名返回 40001）依赖 S05/S06/S09 的入口，本 Story 在 `BlockGuard` 端口层验证 40001，与 Story「解耦约定」一致。

## 断点

无。来源为 loop-run，三处取舍（判定端口签名、AC4 验证层级、BlockGuard 落地为应用端口而非领域服务）均写入 Story 决策记录，不改已批准验收、不做破坏性操作。
