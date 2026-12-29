---
status: approved
type: user-story
---

# 约遛

- 类型：user-story
- 状态：approved
- 业务设计：`business/pet-social.md`
- 技术方案：`technical/technical-design.md`

## 业务上下文

约遛是仅限狗的线下组局：发起邀约、报名、发起人确认、窗口内签到，含完整生命周期状态机与定时推进（过期/爽约）。本 Story 覆盖约遛全生命周期。

## 故事

作为 养狗用户，我想要 发起和参与约遛并签到履约，以便 线下组局遛狗。

## 验收标准

### AC1：发起邀约

- Given 一个已登录用户，当前宠物为狗
- When 提交日期/时段、城市+区域、公园位置、参与宠物、说明、规模上限
- Then 邀约创建为「招募中」；非狗发起返回 50001；缺必填返回 50008；上限超 100 返回 50002

### AC2：报名

- Given 一条「招募中」邀约
- When 他人宠物提交报名
- Then 报名成功，邀约进入「待确认」；满额返回 50003

### AC3：确认组局

- Given 一条「待确认」邀约
- When 发起人确认报名
- Then 组局成功（进入「组局成功」）；非发起人确认返回 50006

### AC4：签到

- Given 一条「组局成功」邀约
- When 发起人与参与者在活动时间前后 1 小时内签到
- Then 双方签到后进入「已履约」；窗口外签到返回 50004；非参与者返回 50007

### AC5：撤回与取消

- Given 一条邀约
- When 参与者签到前撤回；或发起人随时取消
- Then 撤回后回到「招募中」（或报名全撤回）；取消后进入「已取消」并通知参与者

### AC6：留言

- Given 一条邀约
- When 登录用户在邀约下留言
- Then 留言追加，任何登录用户可见

### AC7：过期与爽约（定时）

- Given 一条「招募中/待确认」邀约到活动时间仍未组局；或「组局成功」邀约窗口关仍未签且未撤回
- When 定时任务扫描
- Then 前者进入「已过期」；后者进入「已爽约」（仅标记）

### AC8：被拉黑拦截与通知

- Given 当前用户已被发起人拉黑
- When 报名该邀约
- Then 返回 40001；报名/确认/取消/撤回触发对应站内通知

## 依赖

- 依赖：S02（宠物）、S03（isBlocked 端口）、S04（通知端口）
- 解耦约定：约遛作为对象供 S10 举报、S11 后台管理消费；签到窗口、状态机转移以本 Story 为准

## 技术约束

- 状态机 7 态；过期/爽约由定时任务推进；签到窗口 = date_time ± 1h；见技术方案「领域模型 WalkInvitation」「核心业务流程·约遛状态机」。

## 决策记录

| 选择 | 谁做的 | 理由 |
|---|---|---|
| backend-only，不建 community worktree | AI | community 前端基座未就绪（沿用 S02–S08 决策），本 Story 验收均由后端满足 |
| 签到新增 `walk_checkin` 表（V6 迁移），不改已应用 V4 | AI | 已批准 V4 无签到列；追加迁移非破坏；`unique(invitation_id, pet_id)` 幂等 |
| 发起人「参与宠物」= 当前宠物（`initiator_pet_id` 单列），规模上限按报名宠物数计 | AI | V4 无发起人多狗清单列；业务示例「上限 5 只报名 → 第 6 只失败」佐证发起人不占名额 |
| 报名允许在招募中与待确认（多只报名），满额 50003 | AI | 「已有 5 只报名」要求确认前多只报名；首只报名进入待确认，后续报名保持待确认 |
| 确认按单个 signup；参与者 = 已确认报名；发起人 + 全部已确认签到才履约 | AI | 与 API `POST /walks/{id}/signups/{signupId}/confirm` 一致 |
| 撤回：待确认全撤回 → 招募中；组局成功任一已确认撤回 → 招募中（组局被拆） | AI | 状态机原文；仅在待确认/组局成功可撤回（签到前），其余 50005 |
| 通知 refType=`WALK`、refId=邀约 id；取消通知全部报名者归属账号（去重） | AI | 复用 S04 端口语义 |
| 签到窗口闭区间 `[date_time-1h, date_time+1h]`；定时推进走领域方法 + `advanceTimedStates(now)` 每分钟调度 | AI | 技术方案「±1h」与业务示例「15:00 窗口 14:00–16:00」一致；`@EnableScheduling` 不干扰 test |
| 发起校验 dateTime 必须在未来（50009），原「不校验」作废 | AI | 用户口径「约遛只能选今日及以后」；后端兜底 `dateTime > 当前时间`，过期/爽约候选改用定时推进/改库构造 |
| 留言不限状态、空内容 10004 | AI | 业务方案「留言顶替私信」 |
| 前端契约对齐后端 WalkView | AI | S01 骨架 WalkVO（initiatorPet 对象、signedCount）与 walkApi（signup/checkin/message 缺 petId、list 用 PageResult）为推测型；按后端实际（initiatorPetId/signupCount、列表无分页、signups/messages/checkedInPetIds 仅详情填充）修正 api 与类型 |
| 列表「位置 + 时间」筛选在前端做 | AI | GET /api/walks 无筛选参数（listWalks() 返回全部并排除 OFFLINE），按 city·district 与今天/本周做客户端过滤 |
| 城市/区域两级下拉 | AI | region 字典为省/市/区三级而 walk 只存 city+district 两字段；前端「省份 fan-out → 城市」+「城市 → 区县」，下发选中 name 字符串（后端只存文本不校验 region） |
| 日期时段改为 datetime 选择器 | AI | 后端仅单个 dateTime；前端 `el-date-picker`（datetime，value-format `YYYY-MM-DDTHH:mm:ss`）单字段选日期+时刻，`disabledDate` 禁用今日之前；原型「15:00–16:00」取开始时刻 |
| 参与宠物 = 发起宠物（单只狗） | AI | 后端 initiatorPetId 单列（本表决策 3），前端不实现「可带多只狗」多选，发起宠物（仅狗）即参与宠物；非狗无发起入口 |
| 地图选点占位 | AI | 技术方案「本期只存文本」；前端只做文本输入 +「地图选点」按钮提示，不接地图 SDK |
| 签到窗口前端提示 | AI | 闭区间 [dateTime-1h, dateTime+1h]；点签到先客户端判窗口外 → 提示「不在签到窗口内」（50004 文案），窗口内再调 API（后端兜底 50007 非参与者） |
| 详情页扩为全生命周期 | AI | 任务列「报名/签到/举报 + 留言」，另加发起人确认报名（AC3）与参与者撤回/发起人取消（AC5）按钮与报名列表，使 AC 全链路可用，均不改验收 |
| 举报走 S01 moderationApi.report（targetType=WALK） | AI | 详情「举报」按钮弹输入框填 reason 提交；S10 再做通用举报组件，本 Story 只做 walk 详情入口 |
| 详情/列表宠物展示用 petApi.get 解析 petId | AI | 后端只回 petId（非对象），同 S05/S07 解析作者模式 |

## 自检

INVEST / DoR 均通过；本 Story 较大但为单一组局能力，不拆分状态机。
