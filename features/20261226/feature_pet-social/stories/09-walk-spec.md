# Spec：约遛

- Story：`stories/09-walk.md`
- 技术方案：`technical/technical-design.md`「领域模型 WalkInvitation」「核心业务流程·约遛状态机」

## 实现范围

只改服务仓 `repo/fu-pets-backend`（backend-only，community 前端基座未就绪，沿用 S02–S08 决策）。在 `com.fu.pets.social.walk` 子域实现约遛全生命周期：发起邀约、列表/详情、报名、发起人确认组局、签到、撤回/取消、留言、定时推进（过期/爽约），并在既有的 S01 空包骨架上落地。

- `domain`（新增）：`WalkInvitation`（聚合根，持有 `WalkSignup`/`WalkMessage`/`WalkCheckin` 子实体与 7 态状态机）、`WalkSignup`、`WalkMessage`、`WalkCheckin`、`WalkStatus`、`WalkSignupStatus`。状态转移与不变量（仅狗由应用层判定、规模上限、签到窗口、满额、非法转移）都锁在领域层。
- `application`：`WalkUseCase`（发起/列表/详情/报名/确认/撤回/签到/取消/留言 + `advanceTimedStates(now)` 定时推进入口）；`WalkService` 实现；出站端口 `WalkRepository`。
- `adapter.in.web`：`WalkController`（REST）；`adapter.in.scheduler`：`WalkExpiryScheduler`（每分钟扫描，调 `advanceTimedStates`）。
- `adapter.out.persistence`：`walk_invitation` / `walk_signup` / `walk_message` / `walk_checkin` 四张表的 JPA 实体与 `WalkPersistenceAdapter`。
- `db/migration`：新增 `V6__add_walk_checkin.sql`（`walk_checkin` 表，签到按宠物记录；不修改已应用的 V4）。

### 上游端口（只消费，不改上游）

- S03 `moderation.BlockGuard.requireNotBlocked(blockerUserId, targetPetId)`：报名前用发起人（发起宠物归属账号）对报名宠物做拉黑拦截，命中抛 40001。
- S04 `notification.NotificationWriter.write(recipientId, type, refType, refId)`：报名/确认/取消/撤回四个事件写通知，`refType="WALK"`、`refId=邀约 id`。
- S02 宠物：`PetQuery.findOwnerId`（归属校验、通知接收人）、`PetUseCase.getPet`（发起宠物 `species=="DOG"` 判定）。

### 端点

| 方法 | 路径 | 行为 |
|---|---|---|
| POST | `/api/walks` | 发起邀约（当前宠物须为狗，RECRUITING） |
| GET | `/api/walks` | 约遛列表（按 date_time 升序） |
| GET | `/api/walks/{id}` | 约遛详情（含报名/留言/已签到宠物） |
| POST | `/api/walks/{id}/signups` | 报名（RECRUITING→PENDING_CONFIRM） |
| POST | `/api/walks/{id}/signups/{signupId}/confirm` | 发起人确认（PENDING_CONFIRM→SUCCESS） |
| DELETE | `/api/walks/{id}/signups/{signupId}` | 参与者撤回 |
| POST | `/api/walks/{id}/checkin` | 签到（窗口内，发起人与参与者） |
| POST | `/api/walks/{id}/cancel` | 发起人取消（→CANCELLED） |
| POST | `/api/walks/{id}/messages` | 邀约下留言 |

## 架构约束

- 遵守 `architecture.md` / `layers.md`：`walk.domain` 只依赖自身（`java.*`）与 `social.common`，不依赖 Web、ORM、适配器与其他子域；`WalkInvitation` 无 Spring 注解，时间敏感判定（签到窗口、过期/爽约）由调用方传入 `now`（UT 可控），非时间敏感转移沿用 `LocalDateTime.now()`（同 Follow/Post 风格）。既有 `HexagonalArchitectureTest` 继续生效。
- 子域间只通过 application 端口交互：walk → pet 走 `PetUseCase`/`PetQuery`（只读），walk → moderation 走 `BlockGuard`，walk → notification 走 `NotificationWriter`。
- 写操作 `@Transactional`，读操作 `@Transactional(readOnly=true)`；定时扫描在独立事务里逐条 `update`。
- 统一响应信封 `{code,message,data}`；`userId` 从 `SecurityContextHolder` 取；登录态由 `SecurityConfig.anyRequest().authenticated()` 覆盖。
- 错误码全部复用 `social.common.SocialErrorCode`（50001–50008 已预置），不新增。

## 状态机（已批准，勿改）

- 招募中 →(报名) 待确认 →(发起人确认) 组局成功 →(窗口内双方签到) 已履约。
- 招募中/待确认/组局成功 →(发起人取消) 已取消。
- 招募中/待确认 →(定时·时间到未组局) 已过期；组局成功 →(定时·窗口关未签) 已爽约。
- 待确认 →(报名全撤回) 招募中；组局成功 →(签到前撤回) 招募中。
- 签到窗口 = `date_time ± 1h`（闭区间）；规模上限 ≤100 按报名宠物数计；非法转移 50005。

## 自动化测试

开发业务代码之前先生成这些用例，落到 `repo/fu-pets-backend`，开发完成后验证。

| 编号 | 对应验收 | 层级 | 测什么 | 落点 |
|---|---|---|---|---|
| T1 | AC1 | UT | 发起校验：缺必填(日期/城市/区域/位置)→50008；上限>100→50002；创建为 RECRUITING；上限缺省 2、<1 拒绝 | `src/test/java/com/fu/pets/social/walk/WalkDomainTest.java` |
| T2 | AC2/AC3/AC4 | UT | 状态机：报名 RECRUITING→PENDING_CONFIRM；满额 50003；确认→SUCCESS；签到窗口判定 50004；非参与者 50007；非法转移 50005 | 同上 |
| T3 | AC5 | UT | 撤回/取消：待确认全撤回→RECRUITING；组局成功撤回→RECRUITING；取消→CANCELLED（不限时） | 同上 |
| T4 | AC7 | UT | 定时推进：招募中/待确认到点→EXPIRED；组局成功窗口关→NO_SHOW；已履约/终态不再变 | 同上 |
| T5 | AC1–AC8 | E2E | 全链路：发起（非狗 50001、缺必填 50008、>100 50002）→报名→确认→双方签到→已履约；通知（报名/确认） | `src/test/java/com/fu/pets/social/WalkApiTest.java` |
| T6 | AC5/AC8 | E2E | 撤回/取消+通知；被拉黑报名→40001；非发起人确认/取消 50006；非参与者签到/撤回 50007 | 同上 |
| T7 | AC7 | E2E | 定时推进：`advanceTimedStates(now)` 把过期/爽约候选推进，详情可见 EXPIRED/NO_SHOW | 同上 |
| T8 | AC6 | E2E | 留言追加，任何登录用户可见；空内容拒绝 | 同上 |

UT 覆盖状态机与失败分支；E2E 用 MockMvc + H2（test profile）从 REST 入口走到可观察结果，与 `FollowApiTest` / `PostApiTest` 同风格。

## 断点

无。以下为实现前落定的设计决策（loop-run 来源，写入 Story 决策记录，不向人提问，均不改已批准验收、不做破坏性操作）：

1. **backend-only**：community 前端基座未就绪（沿用 S02–S08 决策），本 Story 验收均由后端满足。
2. **签到用新表 `walk_checkin`，不改 V4**：已批准 V4 无签到列；新增 V6 迁移（追加、非破坏）记录每只宠物（发起宠物 + 已确认报名）的签到，`unique(invitation_id, pet_id)` 幂等。
3. **发起人「参与宠物」= 当前宠物（`initiatorPetId`），不存多只狗**：V4 表只有单列 `initiator_pet_id`，无发起人多狗清单列；MVP 发起人带一只狗，规模上限按「报名宠物数」计（业务示例「上限 5 只，已有 5 只报名 → 第 6 只失败」佐证发起人不占名额）。不改已应用迁移。
4. **确认组局按单个 signup 确认**：`confirm(signupId)` 把该报名 SIGNED→CONFIRMED，邀约 PENDING_CONFIRM→SUCCESS（已在 SUCCESS 时再确认其他报名保持 SUCCESS）；「参与者」= 已确认报名的宠物，签到需发起人 + 全部已确认报名宠物都签到才 FULFILLED。
5. **撤回口径**：待确认态下所有报名撤回→RECRUITING；组局成功态下任一已确认参与者撤回→RECRUITING（组局被拆）；仅在待确认/组局成功可撤回（签到前），其余态 50005。
6. **通知 refType 统一 `"WALK"`、refId=邀约 id**：报名/确认/撤回通知发起人（确认/撤回的对方），取消通知全部报名者归属账号（去重），复用 S04 端口语义。
7. **签到窗口闭区间 `[date_time-1h, date_time+1h]`**：与技术方案「±1h」与业务示例「15:00 窗口 14:00–16:00」一致。
8. **定时推进放领域方法 + 应用入口**：`WalkInvitation.expireIfTimedOut(now)` / `markNoShowIfWindowClosed(now)` 由 `WalkUseCase.advanceTimedStates(now)` 驱动，`WalkExpiryScheduler` 每分钟调度；`@EnableScheduling` 全局开启，调度器 initialDelay 60s 不干扰 test profile。
9. **发起不校验 dateTime 必须在未来**：便于 UT/E2E 用过去时间构造过期/爽约候选；非狗、缺必填、超上限仍按 AC 拒绝。
10. **留言不限状态、内容非空**：登录用户即可发/看（业务方案「顶替私信」）；空内容 10004，终态邀约也允许留言（不改验收）。
11. **报名允许在「招募中 + 待确认」两态**：状态机「招募中 →(报名) 待确认」只画首只报名；业务「已有 5 只报名 → 第 6 只失败」要求确认前多只报名，后续报名保持在待确认，满额（报名宠物数 = 上限）返回 50003。
