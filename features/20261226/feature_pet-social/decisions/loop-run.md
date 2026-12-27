# loop-run 进度

- feature：20261226/feature_pet-social
- 范围：全部已批准（11 条 Story）
- 状态：进行中
- 当前：11 后台管理
- 更新时间：2026-12-28

## 队列

| 顺序 | Story | 状态 | 分支 | 说明 |
|---|---|---|---|---|
| 1 | 01 社交基础设施与数据模型 | 已实现 | feature/20261226/pet-social | 已实现并推送（backend，66 测试绿） |
| 2 | 02 宠物档案管理 | 已实现 | feature/20261226/pet-social | 已实现并推送（backend，80 测试绿）；只改后端 |
| 3 | 03 拉黑 | 已实现 | feature/20261226/pet-social | 已实现并推送（backend，92 测试绿）；只改后端 |
| 4 | 04 站内通知 | 已实现 | feature/20261226/pet-social | 已实现并推送（backend，101 测试绿）；只改后端 |
| 5 | 05 分享日常 | 已实现 | feature/20261226/pet-social | 已实现并推送（backend，118 测试绿） |
| 6 | 06 关注 | 已实现 | feature/20261226/pet-social | 已实现并推送（backend，133 测试绿） |
| 7 | 07 宠物大厅·频道与信息流 | 已实现 | feature/20261226/pet-social | 已实现并推送（backend，141 测试绿） |
| 8 | 08 宠物大厅·推荐频道 | 已实现 | feature/20261226/pet-social | 已实现并推送（backend，161 测试绿）；只改后端 |
| 9 | 09 约遛 | 已实现 | feature/20261226/pet-social | 已实现并推送（backend，179 测试绿）；只改后端 |
| 10 | 10 举报 | 已实现 | feature/20261226/pet-social | 已实现并推送（backend，197 测试绿） |
| 11 | 11 后台管理 | 已实现 | feature/20261226/pet-social | 已实现并推送（backend，211 测试绿）；只改后端 |

## 记录

- S01 基础设施：已实现并推送 feature/20261226/pet-social（后端 fu-pets-backend，66 测试绿）；8 条自动决策写入 Story 决策记录；Workspace 的 spec/决策本地提交（2a85d9a）未推。
- S02 宠物档案：已实现并推送 backend（ac5486e，80 测试绿）；只改后端、未建 community worktree（community main 尚未合入 user-auth 前端，前端基座未就绪）；6 条自动决策。
- S03 拉黑：已实现并推送 backend（feature/20261226/pet-social，92 测试绿）；只改后端；moderation 子域两级拉黑 + BlockGuard 判定端口（isBlocked/requireNotBlocked 40001）+ pet 子域只读端口 PetQuery.findOwnerId；6 条自动决策。
- S04 站内通知：已实现并推送 backend（b696dbe，101 测试绿）；只改后端；notification 子域 Notification 聚合 + common 共享枚举 NotificationType（8 类触发）+ NotificationWriter 写通知端口（供 S05/S06/S09 调用）+ GET /api/notifications、POST /api/notifications/{id}/read；7 条自动决策。
- S08 推荐频道：已实现并推送 backend（feature/20261226/pet-social，161 测试绿）；只改后端；hall 子域 RecommendationScorer（兴趣分+新鲜度分+热度分打分、多样性重排）+ GET /api/feed/recommend；post 子域扩展只读端口 PostQuery.commentCounts / listInteractedAuthorPetIds；8 条自动决策。
- S09 约遛：已实现并推送 backend（feature/20261226/pet-social，179 测试绿）；只改后端；walk 子域 WalkInvitation 聚合（7 态状态机 + signup/confirm/withdraw/checkin/cancel/message）+ V6 新增 walk_checkin 表 + 每分钟定时推进（过期/爽约）+ 9 条自动决策（backend-only、签到新表、发起人单宠物、多报名、签到窗口闭区间等）。
- S11 后台管理：已实现并推送 backend（feature/20261226/pet-social，211 测试绿）；只改后端；admin 子域 AdminUseCase/AdminController + moderation 新增 AdminGuard（role code admin 判定 70001）+ pet 子域 PetAdminView/PetQuery.listAdminPets/findPetIdsByOwnerKeyword + walk 子域 WalkAdminView/WalkQuery.listAdminWalks + 后台只读 GET /api/admin/pets、GET /api/admin/walks（下架/封禁走 S10）+ 9 条自动决策（backend-only、只读两 GET、AC3 不新增 /admin/posts、精确匹配检索、含 OFFLINE 不含 DELETED、发起人或参与者命中等）。
