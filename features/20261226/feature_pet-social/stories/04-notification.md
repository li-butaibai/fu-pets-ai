---
status: approved
type: user-story
---

# 站内通知

- 类型：user-story
- 状态：approved
- 业务设计：`business/pet-social.md`
- 技术方案：`technical/technical-design.md`

## 业务上下文

站内通知是通用能力：社交与约遛事件触发后写通知、用户查看、标记已读。本 Story 提供通知的写入与读取能力，触发逻辑留在各自业务 Story。

## 故事

作为 养宠用户，我想要 收到社交与约遛事件的站内通知，以便 及时处理关注请求和约遛动态。

## 验收标准

### AC1：写入通知

- Given 一个事件（类型 + 接收人 + 关联对象）
- When 调用通知写入
- Then 生成一条未读通知，含类型、接收人、关联对象与时间

### AC2：通知列表

- Given 一个登录用户
- When 查看通知列表
- Then 按时间倒序返回其未读与已读通知

### AC3：标记已读

- Given 一条未读通知
- When 用户查看该通知
- Then 标记为已读

## 依赖

- 依赖：S01（表）
- 解耦约定：本 Story 产出「写通知（类型 + 接收人 + 关联对象）」端口；S05/S06/S09 在事件发生时调用该端口，不实现通知的存储逻辑

## 技术约束

- 通知类型为共享枚举（被关注/被点赞/被评论/关注请求/约遛报名/确认/取消/撤回）；MVP 同事务同步写；见技术方案「领域模型 Notification」。

## 决策记录

| 选择 | 谁做的 | 理由 |
|---|---|---|
| 只改后端，不建 community worktree | AI | community 前端基座未就绪（沿用 S02/S03 决策）；本 Story 三条验收均由后端满足，前端通知中心视图留待基座合入后处理 |
| 通知类型枚举 `NotificationType` 放 `common` | AI | 技术方案「通知类型为共享枚举」+「common 只放枚举/错误码/校验」；供 follow/post/walk 类型安全传参 |
| `ref_type` 用自由字符串，不建 RefType 枚举 | AI | 技术方案「通用通知中心」可扩展，不绑死社交语义；DB 列 `ref_type` 已为 VARCHAR |
| 写通知端口 `NotificationWriter.write(recipientId, type, refType, refId)` | AI | Story 解耦约定「类型 + 接收人 + 关联对象」；生产方只依赖端口与共享枚举，不碰通知持久化 |
| 标记已读幂等 | AI | 重复标记不报错仍为已读，查看已读通知不产生异常 |
| 列表按 `created_at DESC, id DESC` | AI | 同时间戳（H2 微秒精度）下仍确定有序，测试可稳定断言倒序 |
| 表列名用 `is_read` | AI | 沿用 V4 迁移实际列名 `is_read`（技术方案领域模型写 `read`，属命名差异），不改迁移 |
| 前端通知中心本轮补齐（community，继续 feature/20261226/pet-social） | AI | 后端已就绪，前端补全轮实现 `views/notification/` 列表 + 顶栏铃铛未读数 + `GET /api/notifications`、`POST /api/notifications/{id}/read` 接线 |
| 跳转关联对象只在目标路由已存在时执行 | AI | `refType=PET → /pets/:id`（宠物档案已就绪）；`POST`（动态详情属 S05）、`WALK`（约遛详情属 S09）前端路由未做，本条只标记已读不跳转，待对应 Story 合入再补 |
| 通知卡片按类型文案展示 | AI | 后端 `NotificationResponse` 不含触发者昵称，本 Story 只接两条 API，不额外拉取触发者档案 |
| 关注请求「同意/拒绝」成功后把该通知标记已读 | AI | 请求已处理，不再作为未读提醒 |
| 铃铛未读数用 `GET /notifications` 结果在 store 内计算 | AI | 后端无独立未读数端点；已读操作后本地即时减一，铃铛与列表共享同一 store |


## 自检

INVEST / DoR 均通过。
