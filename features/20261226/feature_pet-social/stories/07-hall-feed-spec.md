# Spec：宠物大厅·频道与信息流

- Story：`stories/07-hall-feed.md`
- 技术方案：`technical/technical-design.md`

## 实现范围

只改服务仓 `repo/fu-pets-backend`（backend-only，community 前端基座未就绪，沿用 S02–S06 决策）。在 `com.fu.pets.social.hall` 子域按六边形四层实现频道列表、关注/类型频道信息流、频道订阅。推荐频道的打分排序由 S08 实现，本 Story 只提供「推荐」频道骨架（列表项），不实现 `/feed/recommend`。

- `domain`：`ChannelSubscription` 聚合根（账号级；species + 状态 `SUBSCRIBED/UNSUBSCRIBED`；订阅/取消幂等）、`SubscriptionStatus`。
- `application`：`HallUseCase`（port.in：`listChannels` / `followFeed` / `speciesFeed` / `subscribe` / `unsubscribe`）+ `HallService`（用例实现）+ `ChannelSubscriptionRepository`（port.out）+ `ChannelView`（读模型）。
- `adapter.in.web`：`HallController`（`/api/channels`、`/api/feed/follow`、`/api/feed/channel/{species}`、`/api/channel-subscriptions/{species}`）+ `ChannelResponse`。
- `adapter.out.persistence`：`ChannelSubscriptionJpaEntity` + JpaRepository + PersistenceAdapter，落 `channel_subscription` 表（V4 已建，本 Story 不新增迁移）。

### 上游端口扩展（只加读端口，不改上游业务逻辑）

hall 依赖 post / follow / pet，均通过 application 端口交互，不直连对方持久化：

- post 子域新增 `PostQuery`（port.in）`listFeedPosts(authorPetIds, visibilities)`：按作者宠物 + 可见性集合取 `status=NORMAL` 动态，时间倒序；`PostRepository` 增加对应查询方法。
- follow 子域新增 `FollowQuery`（port.in）`listFollowingPetIds(petId)`：返回该宠物已关注（FOLLOWING）宠物 id，不解析宠物档案。
- pet 子域 `PetQuery` 增加 `findPetIdsBySpecies(species)`：返回该种类且 `status=NORMAL` 的宠物 id 列表。

### 端点

| 方法 | 路径 | 行为 |
|---|---|---|
| GET | `/api/channels` | 频道列表（推荐/关注固定 + 按种类派生类型频道 + `defaultVisible`/`subscribed` 标注） |
| GET | `/api/feed/follow?petId=` | 关注频道信息流（当前宠物已关注宠物动态，PUBLIC+FOLLOWERS，时间倒序） |
| GET | `/api/feed/channel/{species}` | 类型频道信息流（该种类 NORMAL 宠物动态，PUBLIC，时间倒序） |
| POST | `/api/channel-subscriptions/{species}` | 订阅类型频道（幂等） |
| DELETE | `/api/channel-subscriptions/{species}` | 取消订阅（幂等） |

## 架构约束

- 遵守 `architecture.md` / `layers.md`：`hall.domain` 只依赖自身 + `social.common`（`SocialErrorCode` / `SocialException`），不依赖 Web、ORM、适配器与其他子域；既有 `HexagonalArchitectureTest` 继续生效。
- 子域间只通过 application 端口交互：hall → pet 走 `PetQuery`/`PetUseCase`（只读），hall → post 走 `PostQuery`（只读），hall → follow 走 `FollowQuery`（只读）。不读这些子域内部实现。
- 错误码全部走 `social.common.SocialErrorCode` + `SocialException`；本 Story 用到 `10002`（无权限）、`10003`（资源不存在）、`10004`（参数错误）。
- 写操作（订阅/取消）走领域聚合 + 应用层事务（`@Transactional`）；读取走 `@Transactional(readOnly=true)`。
- 统一响应信封 `{code, message, data}`；`userId` 从 `SecurityContextHolder` 取，与既有控制器一致；登录态由 `SecurityConfig.anyRequest().authenticated()` 覆盖，本 Story 不新增权限点。
- 分发过滤落在 hall：关注频道 = `PUBLIC + FOLLOWERS`；类型频道 = `PUBLIC`；`PRIVATE` 与 `status != NORMAL` 的动态不进任何信息流。

## 自动化测试

开发业务代码之前先生成这些用例，落到 `repo/fu-pets-backend`，开发完成后验证。

| 编号 | 对应验收 | 层级 | 测什么 | 落点 |
|---|---|---|---|---|
| T1 | AC4 | UT | `ChannelSubscription.create` 校验（userId 空 / species 空 → 10004）；订阅/取消幂等；取消后重订阅 → SUBSCRIBED | `src/test/java/com/fu/pets/social/hall/ChannelSubscriptionDomainTest.java` |
| T2 | AC1 | E2E | GET `/api/channels` 返回推荐/关注 + 3 个类型频道；名下狗宠物 → DOG `defaultVisible=true`、CAT/OTHER `false`、`subscribed=false` | `src/test/java/com/fu/pets/social/HallApiTest.java` |
| T3 | AC2 | E2E | 关注频道只含已关注宠物动态（PUBLIC+FOLLOWERS），排除未关注与 PRIVATE，时间倒序 | 同上 |
| T4 | AC3 | E2E | 类型频道只含该种类 PUBLIC 动态，按时间倒序，排除其他种类与 FOLLOWERS/PRIVATE | 同上 |
| T5 | AC4 | E2E | 订阅 CAT → `/api/channels` CAT `subscribed=true`；取消 → `false`；非法 species → 10004 | 同上 |
| T6 | 失败分支 | E2E | 用非本人宠物打开关注频道 → 10002；订阅非法物种 → 10004 | 同上 |

UT 覆盖领域不变量与失败分支；E2E 用 MockMvc + H2（test profile）从 REST 入口走到可观察结果（响应信封 code/data、频道列表与信息流），与 `PostApiTest` / `FollowApiTest` 同风格。

## 断点

无。以下为实现前落定的设计决策（loop-run 来源，写入 Story 决策记录，不向人提问，均不改已批准验收、不做破坏性操作）：

1. **backend-only**：community 前端基座未就绪（沿用 S02–S06 决策），本 Story 验收均由后端满足。
2. **频道列表返回全部频道 + 标注**：返回「推荐/关注 + 全部类型频道」，每项带 `type` / `species` / `name` / `defaultVisible` / `subscribed`；「订阅后进入频道列表」由 `subscribed=true` 表达，前端据此决定 Tab 展示。
3. **类型频道名称**：DOG=狗狗频道、CAT=猫猫频道、OTHER=其他宠物频道；固定频道名「推荐」「关注」。
4. **分发可见性**：关注频道 `PUBLIC+FOLLOWERS`，类型频道 `PUBLIC`；`PRIVATE` 与 `status!=NORMAL` 不进信息流。
5. **信息流条目复用 `PostView`**：不含作者昵称/头像（作者宠物信息由前端另查）；推荐频道内容 S08 实现，本 Story 不提供 `/feed/recommend`。
6. **订阅/取消幂等**：重复订阅保持 SUBSCRIBED，重复取消保持 UNSUBSCRIBED；非法物种 → 10004。
7. **全部 hall 端点要求登录**：与 Story AC「登录用户」一致，由既有 `anyRequest().authenticated()` 覆盖；访客公开浏览类型频道不在本 Story 范围。

---

# 前端范围（前端补全轮 · loop-run）

- Story：`stories/07-hall-feed.md`
- UI 依据：approved 原型 `prototypes/pet-social.html`「宠物大厅」+ 业务方案「宠物大厅 · 界面操作」
- 服务仓：`repo/fu-pets-community`（feature 分支 `feature/20261226/pet-social`，S01–S06 已推，本轮接着做）

## 实现范围

只改服务仓 `repo/fu-pets-community`，实现宠物大厅页（频道标签 + 关注/类型频道信息流 + 频道订阅）并接线后端已推送的 hall API：

| 层 | 落点 |
|---|---|
| 页面 | `views/hall/HallView.vue`（替换 S01 占位）：频道标签（推荐/关注/类型频道 + 订阅入口）、各频道信息流、订阅/取消订阅 |
| 接口封装 | `api/social/hall.ts`（按后端实际契约修正：`feedFollow(petId)` 携带 `params: { petId }`） |
| 类型 | `api/types/social.ts`（`ChannelVO` 对齐后端 `ChannelResponse`，新增 `ChannelType`） |
| 文案 | `locales/zh-CN.ts` + `en-US.ts`（`hall.*`） |
| Mock | `mocks/handlers.ts`（`GET /api/channels`、`GET /api/feed/follow`、`GET /api/feed/channel/:species`、`POST/DELETE /api/channel-subscriptions/:species`；补 dog/cat 动态种子与订阅态，供 E2E 自包含） |
| 路由 | 沿用 S01 已建 `/hall`（`hall:read`），不新增路由 |

后端实际契约（本轮对齐依据，后端为唯一权威）：

- `GET /api/channels` → `ChannelResponse[]`：`{type: 'RECOMMEND'|'FOLLOW'|'SPECIES', species: string|null, name, defaultVisible, subscribed}`；固定「推荐」「关注」+ 按 `Species` 派生的类型频道（DOG=狗狗频道 / CAT=猫猫频道 / OTHER=其他宠物频道）。
- `GET /api/feed/follow?petId=` → `PostResponse[]`（`{id, authorPetId, text, photos, visibility, status, likeCount, createdAt, updatedAt}`），需当前宠物归属校验（无 petId→10004、非本人→10002）。
- `GET /api/feed/channel/{species}` → `PostResponse[]`（species 大小写不敏感，非法→10004）。
- `POST/DELETE /api/channel-subscriptions/{species}` → 空（幂等）。
- `GET /api/feed/recommend` 属 S08，本 Story 不接，只留推荐 tab 占位。

## 架构约束

- Vue 不把服务端业务规则写成另一套权威（`architecture.md`/`layers.md`）：频道列表/可见性/订阅态以后端 `channels` 返回为准，信息流条目与时间倒序以后端返回为准，前端不重排、不复刻分发过滤规则。
- 页面/组件不拼接口地址、不绕接口封装：统一走 `api/social/hall` + `utils/http`。
- 复用 S01 `PostCard`（展示模型 `PostVO`）与 `stores/currentPet`；信息流条目是 `PostResponse`（仅 `authorPetId`），复用 S05 详情页模式经 `petApi.get(authorPetId)` 组装 `PetSummary` 成 `PostVO` 交 `PostCard`。
- 关注频道依赖当前宠物（后端 `petId` 必填）；无当前宠物时不发请求、提示「请先在「我的」里选择当前宠物」。

## 自动化测试

开发业务代码之前先生成这些用例，落到 `repo/fu-pets-community`，开发完成后验证。

| 编号 | 对应验收 | 层级 | 测什么 | 落点 |
|---|---|---|---|---|
| H1 | 契约 | UT | `hallApi` 端点映射：`feedFollow(1)`→`/feed/follow` + `params:{petId:1}`；`feedByChannel('DOG')`；`subscribe`/`unsubscribe` | `src/api/social/__tests__/social-api.spec.ts`（更新） |
| H2 | AC1 | UT | HallView 按 `channels` 渲染标签（推荐/关注/狗狗频道/猫猫频道），默认落在推荐 tab | `src/views/hall/__tests__/HallView.spec.ts` |
| H3 | AC2 | UT | 关注频道：有当前宠物 → `feedFollow(当前宠物)` 并渲染 PostCard（作者经 `petApi.get` 解析）；无当前宠物 → 提示且不发请求 | 同上 |
| H4 | AC3 | UT | 类型频道 `defaultVisible` → 加载 `feedByChannel(species)` 渲染信息流 | 同上 |
| H5 | AC4 | UT | 未订阅类型频道 → 显示「关注频道」订阅提示，不发信息流请求；点订阅 → `subscribe(species)` 后加载信息流 | 同上 |
| H6 | AC4 | UT | 已订阅类型频道 → 点「取消订阅」→ `unsubscribe(species)`，非默认可见时回退订阅提示 | 同上 |
| H7 | 占位 | UT | 推荐 tab 显示占位，不调用 `/feed/recommend` | 同上 |
| H8 | AC1 | E2E | 登录后首页 `/hall` 显示频道标签，默认推荐占位 | `e2e/hall.spec.ts` |
| H9 | AC2 | E2E | 设当前宠物并关注一宠物后，关注频道显示该宠物动态 | 同上 |
| H10 | AC4 | E2E | 未订阅类型频道显示「关注频道」→ 点订阅 → 显示该频道动态；取消订阅 → 回退订阅提示 | 同上 |

层级说明：UT 用 Vitest（jsdom + @vue/test-utils + Pinia，`vi.mock` 掉 api/router/feedback）；E2E 用 Playwright + MSW（`VITE_USE_MOCK=true`，自包含，不依赖本地后端）。

## 断点

无阻塞断点。以下为 loop-run 自动决策（写入 Story 决策记录，不向人提问，均不改已批准验收、不做破坏性操作）：

1. **推荐 tab 占位**：S08 实现 `/feed/recommend`，本 Story 只渲染「推荐」tab 与占位空态，不调用 `/feed/recommend`（后端 `recommendFeed` 已实现但前端不接）。
2. **频道标签全量渲染**：`GET /api/channels` 返回的「推荐」「关注」+ 全部类型频道（DOG/CAT/OTHER）都渲染为 tab，与 approved 原型一致（原型把未订阅的猫猫频道也渲染为 tab 并带「＋关注频道」角标）。可见性不在前端隐藏 tab，而用「未订阅 → 订阅提示面板」表达。
3. **未订阅类型频道**（`subscribed=false && defaultVisible=false`）：选中后面板显示「你还没有订阅{name}」+「关注{name}」按钮（原型样式）；tab 显示「＋关注频道」角标作为订阅入口；点按钮 → POST 订阅 → 本地置 `subscribed=true` → 加载该频道信息流。
4. **取消订阅**：`subscribed=true` 的类型频道面板顶部提供「取消订阅」→ DELETE → 本地置 `subscribed=false`；若 `defaultVisible=false` 面板回退订阅提示（内容移出，等价 AC4「移出其频道列表」）；`defaultVisible=true` 的频道取消订阅后仍默认可见、继续显示信息流。
5. **关注频道需当前宠物**：后端 `GET /feed/follow?petId=` 必填且校验归属；无当前宠物时前端不发请求、提示「请先在「我的」里选择当前宠物」（与 S06 一致）。
6. **作者解析**：信息流条目为 `PostResponse`（仅 `authorPetId`，不含昵称/头像），复用 S05 详情页模式经 `petApi.get(authorPetId)` 组装 `PetSummary` 成 `PostVO` 交 `PostCard`；时间倒序由后端保证，前端不重排。
7. **`ChannelVO` 对齐后端**：替换 S01 骨架 `{species, name?, subscribed?}` 为后端 `{type, species|null, name, defaultVisible, subscribed}` + `ChannelType`，S01 骨架为推测型。
