# Spec：站内通知（前端通知中心）

- Story：`stories/04-notification.md`
- 技术方案：`technical/technical-design.md`

## 实现范围

后端已实现并推送（backend `feature/20261226/pet-social`：`notification` 子域 + 共享枚举 `NotificationType` + `GET /api/notifications`、`POST /api/notifications/{id}/read`）。本轮只改前端 `repo/fu-pets-community`，在已推送的 `feature/20261226/pet-social` 分支上继续做通知中心前端。

| 层 | 落点 |
|---|---|
| 页面 | `views/notification/NotificationsView.vue`（通知列表：时间倒序、未读/已读视觉区分、点开标记已读并跳转关联对象、关注请求行内同意/拒绝） |
| 布局 | `layouts/DefaultLayout.vue`（顶栏铃铛接未读数，复用 S01 铃铛占位） |
| 状态 | `stores/notification.ts`（通知列表 + 未读数，铃铛与列表页共享，已读后即时同步） |
| 接口封装 | `api/social/notification.ts`（list / markRead，已存在）与 `api/social/follow.ts`（approveRequest / rejectRequest，已存在） |
| 类型 | `api/types/social.ts`（新增 `NotificationType` 联合类型，`NotificationVO` 对齐后端 `NotificationResponse`） |
| 常量 | `constants/social.ts`（通知类型文案与图标） |
| Mock | `mocks/handlers.ts`（`GET /api/notifications`、`POST /api/notifications/{id}/read`、`POST /api/follow-requests/{id}/approve|reject`，供 E2E 自包含跑通） |

后端 `NotificationResponse`：`{id, type, refType, refId, read, createdAt}`。`type` 为共享枚举 8 值（`FOLLOWED / LIKED / COMMENTED / FOLLOW_REQUEST / WALK_SIGNUP / WALK_CONFIRM / WALK_CANCEL / WALK_WITHDRAW`）；`refType` 为自由字符串，实际取值 `PET / POST / WALK / FOLLOW_REQUEST`。

## 架构约束

- Vue 不把服务端业务规则写成另一套权威：通知类型集合、未读→已读状态机以后端实现与已批准业务方案为准，前端只展示与调用（`layers.md`）。
- 页面/组件不拼接口地址、不绕接口封装：统一走 `api/social/*` + `utils/http`（`request`）。
- 铃铛未读数与列表页共享 `stores/notification.ts`，避免两处各拉一份列表导致已读后未读数不同步。
- 已读走幂等 `POST /notifications/{id}/read`，前端不自己维护「已读」以外的状态。
- 列表顺序信任后端（`created_at DESC, id DESC`，后端已保证），前端按返回顺序渲染，不重复实现排序规则。

## 自动化测试

开发业务代码之前先生成这些用例，并落到 `repo/fu-pets-community`。开发完成后再验证。每条对应本 Story 的一条验收，或一个失败分支。

| 编号 | 对应验收 | 层级 | 测什么 | 落点 |
|---|---|---|---|---|
| T1 | AC2 | UT | `notificationStore.load` 拉取列表；`unreadCount` = 未读条数 | `src/stores/__tests__/notification.spec.ts` |
| T2 | AC3 | UT | `notificationStore.markRead(id)` 调 `POST /notifications/{id}/read` 并把该条翻成已读；对已读通知幂等 | 同上 |
| T3 | AC2 | UT | 列表页渲染通知，未读条带未读标记、已读不带 | `src/views/notification/__tests__/NotificationsView.spec.ts` |
| T4 | 关注请求 | UT | `FOLLOW_REQUEST` 渲染「同意/拒绝」，点同意/拒绝调 `followApi.approveRequest/rejectRequest`（传 refId）并把该条标记已读 | 同上 |
| T5 | AC2+AC3 | UT | 点非关注请求通知：标记已读并跳关联对象（`PET → /pets/:refId`；无目标路由的 `POST/WALK` 只已读不跳转） | 同上 |
| T6 | AC2 | E2E | 登录后进通知中心：看到通知列表，未读有标记 | `e2e/notification.spec.ts` |
| T7 | AC3 | E2E | 点一条未读通知 → 变已读，顶栏铃铛未读数减一 | 同上 |
| T8 | 关注请求 | E2E | 关注请求通知点「同意」→ 该条变已读 | 同上 |
| T9 | 铃铛 | E2E | 顶栏铃铛未读数与列表未读数一致，未读为 0 时隐藏角标 | 同上 |

层级说明：UT 用 Vitest（jsdom + @vue/test-utils + Pinia，`vi.mock` 掉 api 与 router）；E2E 用 Playwright + MSW（`VITE_USE_MOCK=true`，自包含，不依赖本地后端）。

## 断点

无。以下为 loop-run 自动决策（写入 Story 决策记录，不向人提问）：

1. **跳转关联对象只在目标路由已存在时执行**：`refType=PET → /pets/:id`（宠物档案已就绪）；`POST`（动态详情属 S05）、`WALK`（约遛详情属 S09）前端路由未做，本条只标记已读不跳转，待对应 Story 合入后再补。
2. **通知卡片按类型文案展示**：后端 `NotificationResponse` 不含触发者昵称，本 Story 只接两条 API，不额外拉取触发者档案。
3. **关注请求「同意/拒绝」成功后把该通知标记已读**（请求已处理，不再作为未读提醒）。
4. **铃铛未读数用 `GET /notifications` 结果在 store 内计算**（后端无独立未读数端点），已读操作后本地即时减一。
