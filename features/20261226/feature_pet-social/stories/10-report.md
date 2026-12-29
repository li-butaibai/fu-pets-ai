---
status: approved
type: user-story
---

# 举报

- 类型：user-story
- 状态：approved
- 业务设计：`business/pet-social.md`
- 技术方案：`technical/technical-design.md`

## 业务上下文

举报是内容安全兜底：用户对宠物/动态/约遛举报，管理员 24h 内处理（下架/封禁/忽略）。本 Story 覆盖举报提交与审核处理。

## 故事

作为 养宠用户，我想要 举报违规的宠物/动态/约遛，以便 让管理员处理、维护社区安全。

## 验收标准

### AC1：提交举报

- Given 一个已登录用户与一个宠物/动态/约遛对象
- When 用户提交举报（选择对象与原因）
- Then 生成一条「待处理」举报

### AC2：举报对象类型非法

- Given 一个已登录用户
- When 提交的举报对象类型非宠物/动态/约遛
- Then 返回错误码 60001

### AC3：审核下架

- Given 一条「待处理」举报
- When 管理员判违规并下架
- Then 被举报对象 status=OFFLINE，公开侧不可见、管理员后台可见

### AC4：审核封禁

- Given 一条「待处理」举报
- When 管理员判违规并封禁
- Then 调用 identity 禁用被举报对象归属账号（该用户无法登录、会话失效）

### AC5：审核忽略

- Given 一条「待处理」举报
- When 管理员判不成立并忽略
- Then 举报标记已处理，被举报对象不变

## 依赖

- 依赖：S02/S05/S09（被举报对象存在）、identity（封禁）
- 解耦约定：举报处理中的「下架」产出 status=OFFLINE，供 S08 候选集过滤、S11 后台查看

## 技术约束

- 处理时效 24h（SLA，MVP 不强制自动超时）；封禁复用 identity 的禁用；见技术方案「核心业务流程·举报审核」。

## 决策记录

| 选择 | 谁做的 | 理由 |
|---|---|---|
| backend-only，不建 community worktree | AI | community 前端基座未就绪（沿用 S02–S09 决策），本 Story 验收均由后端满足 |
| resolve 端点 `POST /api/admin/reports/{id}/resolve` 落在 moderation 子域 | AI | S11 后台管理只读检索/筛选（解耦约定「下架/封禁走 S10」），审核处理归 S10 |
| 管理员判定用角色码 `admin`（`UserRepository.findRoleCodesByUserId` 含 admin），非管理员 70001 | AI | 技术方案权限清单无 admin:report；不新增权限点、不改 V5 种子；复用 identity RBAC |
| 约遛新增 OFFLINE 状态（7→8 态），下架约遛=status=OFFLINE | AI | 口径要求「下架=被举报对象 status=OFFLINE」；VARCHAR 列无需 DDL；OFFLINE 不在状态机白名单，后续操作自然 50005 |
| 跨子域经 application 端口：新增 PetModeration / PostModeration / WalkModeration（port.in），封禁复用 identity `UserManageUseCase.disableUser` | AI | 守「不跨子域直连对方持久化」；封禁复用已有禁用（含踢下线） |
| 提交举报只校验类型（60001），不校验对象存在 | AI | 口径只规定「对象类型非法 60001」；resolve 时对象不存在返回 10003 |
| 已处理举报再次 resolve → 10004（不静默覆盖） | AI | 口径未定义重复处理；选非破坏性拒绝 |
| 公开侧不可见落点：pet 沿用 S02；post 详情、walk 列表/详情对 OFFLINE 隐藏（10003） | AI | 口径「下架=公开侧不可见」；信息流本就用 NORMAL 过滤 |
| 前端补全轮：community 基座已就绪（S01–S09 已推），本 Story 前端实现通用举报组件 `ReportDialog` 并接入宠物档案/动态详情/约遛详情三个入口 | AI | 原「backend-only，不建 community worktree」的前提（前端基座未就绪）已不成立；后端已就绪，本轮按 loop-run 补前端，不改已批准验收 |
| 举报原因用预置单选（违法违规/色情低俗/垃圾广告/人身攻击/虚假信息/其他），提交透传中文文案 | AI | 业务口径「举报需选择原因」，后端 reason 为自由文本（非空≤500）；预置单选满足「选择原因」，不新增后端契约 |
| 约遛详情用通用组件替换 S09 临时 `ElMessageBox.prompt` 版举报，并删除已无消费者的 `walk.report*` i18n | AI | 三入口统一走通用组件，避免重复实现；无破坏性变更 |
| 宠物档案仅他人视角、动态详情仅非作者显示举报入口；约遛详情保持全员可举报 | AI | 举报自己内容无意义；约遛详情沿用原型与 S09 既有位置，不改已批准验收行为 |
| 举报对象类型非法提示：前端防御性校验（`REPORT_TARGET_TYPES`）+ 后端 60001 经 http 层自动 toast，二者并存 | AI | 后端 60001 为唯一权威；前端只做提示、不拦截后端判定 |

## 自检

INVEST / DoR 均通过。
