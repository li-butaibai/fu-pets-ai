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
9. **发起校验 dateTime 必须在未来（50009）**：用户口径「约遛只能选今日及以后」；后端兜底校验 `dateTime > 当前时间`，不在未来返回 50009（原「发起不校验」作废）。过期/爽约候选改用定时推进 `advanceTimedStates(now)` 构造，不靠发起非法时间。
10. **留言不限状态、内容非空**：登录用户即可发/看（业务方案「顶替私信」）；空内容 10004，终态邀约也允许留言（不改验收）。
11. **报名允许在「招募中 + 待确认」两态**：状态机「招募中 →(报名) 待确认」只画首只报名；业务「已有 5 只报名 → 第 6 只失败」要求确认前多只报名，后续报名保持在待确认，满额（报名宠物数 = 上限）返回 50003。

---

# 前端范围（前端补全轮 · loop-run）

- Story：`stories/09-walk.md`
- UI 依据：approved 原型 `prototypes/pet-social.html`「发起邀约 / 约遛 / 约遛详情」+ 业务方案「约遛 · 界面操作」
- 服务仓：`repo/fu-pets-community`（feature 分支 `feature/20261226/pet-social`，S01–S08 已推，本轮接着做）

## 实现范围

只改服务仓 `repo/fu-pets-community`，实现约遛列表 / 发起邀约 / 约遛详情三页并接线后端已推送的 walk API：

| 层 | 落点 |
|---|---|
| 页面·列表 | `views/walk/WalkView.vue`（填充 S01 占位，沿用路由 `/walk`）：位置 + 时间筛选（前端过滤）、约遛卡片列表、发起邀约入口（仅狗）、报名/签到/详情动作 |
| 页面·发起 | `views/walk/WalkCreateView.vue`（新建）+ 路由 `/walk/create`（hidden）：发起宠物（仅狗）、日期 + 开始时刻、城市/区域（region 两级下拉）、公园/具体位置（输入 + 地图选点占位）、一句说明、规模上限（≤100），缺日期时段与地点提示 |
| 页面·详情 | `views/walk/WalkDetailView.vue`（新建）+ 路由 `/walk/:id`（hidden）：邀约信息 + 报名/签到/撤回/取消/确认/举报 + 留言区（登录可发） |
| 接口封装 | `api/social/walk.ts`（按后端实际契约修正：`list` 返回纯数组无分页、`signup`/`checkin` 携带 `petId`、`message` 携带 `petId`） |
| 类型 | `api/types/social.ts`（`WalkVO` 对齐后端 `WalkView`：`initiatorPetId`/`signupCount`/`signups`/`messages`/`checkedInPetIds`；新增 `WalkSignupVO`；`WalkMessageVO`/`WalkMessagePayload` 改 `petId`） |
| 卡片 | `components/business/WalkCard.vue`（S01 骨架改为 `walk + initiatorPet` 两 prop，展示模型对齐后端） |
| 校验/工具 | `utils/walkForm.ts`（发起校验、toWalkPayload、签到窗口判定，纯函数）、`utils/walkRegion.ts`（城市 fan-out、区域级联加载） |
| 常量 | `constants/social.ts`（新增 `WALK_SIGNUP_STATUS_LABEL`） |
| 路由/文案 | `router/routes.ts`（`walk/create`、`walk/:id`）、`locales/zh-CN.ts` + `en-US.ts`（`menu.walkCreate`/`menu.walkDetail`、`walk.*`） |
| Mock | `mocks/handlers.ts`（walks 种子 + 全部 walk 端点 + 最小 `POST /api/reports`，供 E2E 自包含） |

后端实际契约（本轮对齐依据，后端为唯一权威）：

- `WalkView {id, initiatorPetId, dateTime, city, district, location, note, maxPets, status, signupCount, createdAt, updatedAt, signups, messages, checkedInPetIds}`；列表视图 `signups/messages/checkedInPetIds` 为 `null`，仅详情视图填充；`status` 为字符串（`RECRUITING/PENDING_CONFIRM/SUCCESS/FULFILLED/NO_SHOW/CANCELLED/EXPIRED/OFFLINE`）。
- `GET /api/walks` 返回 `List<WalkView>`（无分页、无筛选参数）；`POST /api/walks` 入参 `{petId, dateTime, city, district, location, note, maxPets}`（`dateTime` 为 LocalDateTime；`maxPets` 缺省 2；仅狗 50001；缺必填 50008；>100 50002）。
- `WalkSignupView {id, petId, status(SIGNED/CONFIRMED/WITHDRAWN), createdAt}`；`WalkMessageView {id, petId, content, createdAt}`。
- `signup/checkin/message` 均以请求体 `petId` 表示当前宠物；`confirm/withdraw/cancel` 无请求体；`checkin` 窗口闭区间 `[dateTime-1h, dateTime+1h]`、仅参与者（发起人 + 已确认报名）50007。

## 架构约束

- Vue 不把服务端业务规则写成另一套权威（`architecture.md`/`layers.md`）：发起校验、规模上限、签到窗口、状态判定以后端实现与已批准业务方案为准，前端只做用户侧预校验与按钮门控，文案与后端 message 一致（50008/50002/50004）。
- 页面/组件不拼接口地址、不绕接口封装：统一走 `api/social/*` + `utils/http`。
- 复用 S01 `WalkCard`（改为 `walk + initiatorPet` 两 prop 展示模型）与 `stores/currentPet`（当前宠物）；列表/详情用 `petApi.get(petId)` 解析发起/报名/留言宠物（后端只回 `petId`，同 S05/S07 解析作者模式）。
- 报名/确认/取消/撤回触发的通知由后端 + S04 通知中心承接，本轮前端不新增通知机制。

## 自动化测试

开发业务代码之前先生成这些用例，落到 `repo/fu-pets-community`，开发完成后验证。

| 编号 | 对应验收 | 层级 | 测什么 | 落点 |
|---|---|---|---|---|
| F1 | AC1 | UT | 发起校验：缺日期/时刻/城市/区域/位置 → `请填写日期时段与地点`；上限 >100 → `上限最多 100`；合法通过 | `src/utils/__tests__/walkForm.spec.ts` |
| F2 | AC1 | UT | `toWalkPayload` 组装 petId/dateTime(YYYY-MM-DDTHH:mm:00)/trim/maxPets 缺省剔除 | 同上 |
| F3 | AC4 | UT | `checkinWindow` ±1h；`isWithinCheckinWindow` 边界（起点/终点闭区间、窗口外 false） | 同上 |
| F4 | 区域 | UT | `loadCityOptions` 省份 fan-out → 城市；`loadDistrictOptions` 按城市 code 取区县 | `src/utils/__tests__/walkRegion.spec.ts` |
| F5 | 列表 | UT | WalkCard：渲染发起宠物昵称 + 状态徽标；RECRUITING 显示想参加、SUCCESS 显示签到；signup/checkin/detail 事件 | `src/components/business/__tests__/WalkCard.spec.ts` |
| F6 | 列表/AC2 | UT | WalkView：加载渲染卡片并解析发起宠物；位置/时间筛选；非狗无发起入口、狗显示；报名调 `signup(id,petId)`；签到窗口外 warning | `src/views/walk/__tests__/WalkView.spec.ts` |
| F7 | AC1 | UT | WalkCreateView：仅狗可选发起宠物；空提交 warning 不调 create；合法提交调 `create` 后跳 `/walk` | `src/views/walk/__tests__/WalkCreateView.spec.ts` |
| F8 | AC2/AC3/AC5 | UT | WalkDetailView：加载详情渲染邀约信息；报名/确认/撤回/取消按状态与归属门控并调对应 API | `src/views/walk/__tests__/WalkDetailView.spec.ts` |
| F9 | AC6 | UT | WalkDetailView：留言调 `message(id,{petId,content})` 并追加 | 同上 |
| F10 | 契约 | UT | walkApi 各端点 url/method/payload（signup/checkin/message 带 petId、list 返回 WalkVO[]） | `src/api/social/__tests__/social-api.spec.ts` |
| F11 | AC1 | E2E | 登录（狗）→ 列表显示发起邀约入口 → 发起页填表提交 → 回列表出现新卡片 | `e2e/walk.spec.ts` |
| F12 | AC2 | E2E | 普通用户宠物报名招募中邀约 → 卡片状态变待确认 | 同上 |
| F13 | AC6 | E2E | 详情页发留言 → 留言追加可见 | 同上 |
| F14 | AC4 | E2E | 组局成功但窗口外点签到 → 提示「不在签到窗口内」 | 同上 |

层级说明：UT 用 Vitest（jsdom + @vue/test-utils + Pinia，`vi.mock` 掉 api/router/feedback）；E2E 用 Playwright + MSW（`VITE_USE_MOCK=true`，自包含，不依赖本地后端）。

## 断点

无。以下为 loop-run 自动决策（写入 Story 决策记录，不向人提问，均不改已批准验收、不做破坏性操作）：

1. **契约对齐后端**：S01 骨架 `WalkVO`（`initiatorPet` 对象、`signedCount`）与 `walkApi`（`signup/checkin/message` 缺 `petId`、`list` 用 `PageResult`）为推测型，与后端实际 `WalkView`（`initiatorPetId`/`signupCount`、列表无分页、`signups/messages/checkedInPetIds` 仅详情填充）不一致。本轮按后端实际修正 api 与类型。
2. **列表筛选前端做**：`GET /api/walks` 无筛选参数（`listWalks()` 返回全部，排除 OFFLINE），位置（city·district）与时间（今天/本周）筛选在客户端做。
3. **城市/区域两级下拉**：region 字典为省/市/区三级，walk 表单只存 `city`+`district` 两字段；前端「省份 fan-out → 城市」取城市列表 +「城市 → 区县」取区域列表，下发选中项 `name` 字符串（后端只存文本，不校验 region）。
4. **日期时段改为 datetime 选择器**：后端仅单个 `dateTime`；前端用 `el-date-picker`（type=datetime，value-format 对齐后端 `YYYY-MM-DDTHH:mm:ss`）单一字段选择日期 + 时刻，`disabledDate` 禁用今日之前（只允许今日及以后）；原型「15:00–16:00」区间取开始时刻。
5. **参与宠物 = 发起宠物（单只狗）**：后端 `initiatorPetId` 单列（Story 决策 3），前端不实现「可带多只狗」多选，「发起宠物（仅狗）」即参与宠物；非狗无发起入口。
6. **地图选点占位**：技术方案「本期只存文本」，前端只做文本输入 + 「地图选点」按钮提示，不接地图 SDK。
7. **签到窗口前端提示**：闭区间 `[dateTime-1h, dateTime+1h]`（Story 决策 7），点签到先客户端判窗口外 → 提示「不在签到窗口内」（50004 文案），窗口内再调 API（后端兜底 50007 非参与者）。
8. **详情页扩为全生命周期**：任务列「报名/签到/举报 + 留言」，另加发起人确认报名（AC3）与参与者撤回/发起人取消（AC5）按钮与报名列表，使 AC 全链路可用（均不改验收）。
9. **举报走 S01 已建 `moderationApi.report`（targetType=WALK）**：详情页「举报」按钮弹输入框填 reason 后提交；S10 再做通用举报组件，本 Story 只做 walk 详情入口。
10. **详情/列表宠物展示用 `petApi.get` 解析 petId**：后端只回 `petId`（非对象），同 S05/S07 解析作者模式。
