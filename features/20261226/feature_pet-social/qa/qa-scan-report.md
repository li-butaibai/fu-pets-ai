---
status: draft
---

# 用例驱动代码静态扫描报告

本文件落本迭代 `features/20261226/feature_pet-social/qa/qa-scan-report.md`（过程产物，不代替测试环境动态验收报告）。

- 迭代 / milestone：20261226
- feature：pet-social
- 扫描时间：2026-12-29
- 依据用例：`qa/qa-plan.md`、`qa/qa-cases-*.md`（124 条）
- 代码基线：
  - Workspace commit：`cccfca547254e330a06a14ca7093013351a13c92`
  - `repo/fu-pets-backend`：分支 `feature/20261226/pet-social` @ `775c0c3628b4b0d05ade630a901bd048f0b08a5c`（来源：只读分支对照，`git archive` 解到 `/tmp/fu-scan/backend`，未切换 `main` 检出）
  - `repo/fu-pets-community`：分支 `feature/20261226/pet-social` @ `af1b7bb443dbaff38b67f94bcb644dedb0efe438`（来源：同上，解到 `/tmp/fu-scan/community`）

## 扫描汇总

| 指标 | 数量 |
|---|---|
| 覆盖用例总数 | 124（78 API + 46 功能） |
| 静态通过 | 115 |
| 疑似缺陷（涉及用例数） | 5（另有 2 项附带发现，未单列用例） |
| 尚未实现 | 2（TC-F-05-04 历史评论、TC-F-06-06 关注状态回显） |
| 需动态验证（静态不可判定） | 2（TC-A-09-07 定时触发、TC-A-10-04 会话失效） |
| 识别潜在 Bug（P0 / P1 / P2） | `0 / 2 / 8`（BUG-01 已按人决策定口径为非缺陷） |

## 潜在 Bug 清单

按严重级 `P1 → P2` 排列。每条均有源码路径与行号依据，已逐条复核证据，非臆测。

### BUG-01：[已定口径·非缺陷] 未登录统一走全局 40101，社交 10001 为冗余死码

- 关联用例：`TC-A-01-05`、`TC-A-04-04`、`TC-A-08-05`
- 所属 Story / AC 或错误码：错误码 10001（原技术方案口径，现已定：未登录走全局 40101）
- 代码位置：`repo/fu-pets-backend/src/main/java/com/fu/pets/social/config/SecurityConfig.java:56-60`；`.../identity/adapter/in/web/ApiErrorCode.java:13`；`.../common/SocialErrorCode.java:12`
- 定口径结论（人已确认）：未登录应返回全局身份码，各模块不单独定义未登录码。代码返回 40101 是正确行为，非缺陷。
- 遗留清理项：`SocialErrorCode.UNAUTHORIZED(10001)` 为全库无抛出点的冗余死码，应删除（走 `fu-dev-run`）；技术方案错误码表应删除 10001 行；QA 用例已改为断言 40101。

### BUG-02：[P1] 历史评论不回显：S12 已交付 `GET /posts/{id}/comments`，前端未接线

- 关联用例：`TC-F-05-04`、`TC-A-12-01`
- 所属 Story / AC 或错误码：S12 AC1 / S05 AC4
- 代码位置：`repo/fu-pets-community/src/views/post/PostDetailView.vue:92-117`；`src/api/social/post.ts:10-36`
- 触发路径：进入已有历史评论的动态详情页 → `load()` 只调 `postApi.get` + `petApi.listMine` + `petApi.get(authorPetId)`，从不拉评论；`comments` 初始 `[]`、`commentCount = comments.length`（:49），历史评论无法回显，进入后恒为「还没有评论」。
- 静态依据：`post.ts` 无 `listComments` 封装（仅有 POST 评论/回复 + DELETE）；评论仅靠 `handleComment/handleReply` 成功后 `push` 进本地数组。后端 `PostController` 已提供 `GET /posts/{id}/comments`。
- 修复建议：`api/social/post.ts` 增 `listComments(id)`，`PostDetailView.load()` 进入时调用并按 `parentId` 组装，替换「会话内累积」。

### BUG-03：[P1] 关注状态查询未接线：PENDING 刷新后错误回落「关注」

- 关联用例：`TC-F-06-06`、`TC-A-12-03`
- 所属 Story / AC 或错误码：S12 AC2 / S06 AC2
- 代码位置：`repo/fu-pets-community/src/views/pet/PetProfileView.vue:93-104`；`src/api/social/follow.ts:4-33`
- 触发路径：已申请（PENDING）刷新档案页 → `refreshFollowStatus()` 用 `followApi.following(currentPet.id)` 成员推导，只能判 FOLLOWING/NONE，PENDING 无法导出 → 回落「关注」，与「刷新后不再错误回落」不符。
- 静态依据：`follow.ts` 无 `followStatus` 封装；`following` 列表仅含 FOLLOWING 关系。后端 `FollowController` 已提供 `GET /pets/{id}/follow-status`。
- 修复建议：`follow.ts` 增 `followStatus(targetId, petId)`，`refreshFollowStatus()` 改调该端点并按 `NONE/PENDING/FOLLOWING/REJECTED` 回填。

### BUG-04：[P2] 图片 >10MB 返回 40001 而非 20003（边界漂移）

- 关联用例：`TC-A-01-04`（错误码 20003）
- 所属 Story / AC 或错误码：S01 AC3 / 错误码 20003
- 代码位置：`repo/fu-pets-backend/src/main/resources/application.yml:14-15`；`.../identity/adapter/in/web/ApiExceptionHandler.java:95-98`；`.../file/ImageUploadService` 的 2MB 校验
- 触发路径：上传 >2MB 图片：2MB–10MB 段 → 服务层字节校验 → 20003（正确）；>10MB 段 → multipart 解析阶段先抛 `MaxUploadSizeExceededException`（容器 `max-file-size=10MB`）→ handler 映射为 identity `40001`。契约要求「任一 >2MB 均 20003」。
- 静态依据：容器上限 10MB 大于业务上限 2MB，业务校验只在 controller 拿到文件后才执行，>10MB 越界在进服务前被容器拦截。
- 修复建议：统一 multipart 上限与业务口径，或让 `handleMaxUploadSize` 对社交上传路径返回 20003。

### BUG-05：[P2] 已下架（OFFLINE）动态仍可点赞/评论

- 关联用例：`TC-A-10-03`（下架后公开侧不可见）
- 所属 Story / AC 或错误码：S10 AC3 / S05
- 代码位置：`repo/fu-pets-backend/src/main/java/com/fu/pets/social/application/post/service/PostService.java:163/173/210` vs `:240-250`
- 触发路径：管理员下架某动态（`status=OFFLINE`）→ `GET /posts/{id}` 与 `GET /posts/{id}/comments` 均 10003（`requireVisiblePost` 过滤 DELETED+OFFLINE），但直接以已知 id 调 `POST /posts/{id}/like` / `comments` 仍成功（`toggleLike/comment/reply` 用 `requirePost`，仅过滤 `isDeleted`）。
- 静态依据：`requirePost`（:240）只 `filter(!post.isDeleted())`；`requireVisiblePost`（:246）额外排除 `OFFLINE`。互动入口与详情读取的下架口径不一致。
- 修复建议：点赞/评论/回复改用 `requireVisiblePost`（下架即视为不可互动），并补充对应测试。

### BUG-06：[P2] 缺必填 `@RequestParam` / 畸形 JSON 未映射 10004

- 关联用例：错误码 10004（未单列用例，属附带发现）
- 所属 Story / AC 或错误码：错误码 10004
- 代码位置：`repo/fu-pets-backend/src/main/java/com/fu/pets/social/identity/adapter/in/web/ApiExceptionHandler.java:162-166`；`.../presentation/controller/FollowController.java:45、61`
- 触发路径：`DELETE /pets/{id}/follow` 或 `GET /pets/{id}/follow-status` 缺必填 `petId` → `MissingServletRequestParameterException`（受检 `ServletException`）走 Spring 默认 400（无 `{code,message,data}` 信封）；畸形 JSON 请求体 → `HttpMessageNotReadableException`（RuntimeException）落入 `handleSystem` → `{code:50000}`(500)。两者都非契约的 `{code:10004}`。
- 静态依据：`ApiExceptionHandler` 仅处理 `MethodArgumentNotValidException` 与业务异常，未声明这两类异常处理器。
- 修复建议：补 `MissingServletRequestParameterException` / `HttpMessageNotReadableException` 处理器映射到 10004。

### BUG-07：[P2] WALK 通知不跳转约遛详情（详情路由已存在）

- 关联用例：`TC-F-04-04`
- 所属 Story / AC 或错误码：S04 AC2/AC3
- 代码位置：`repo/fu-pets-community/src/views/notification/NotificationsView.vue:34-39`
- 触发路径：点击 `refType=WALK` 的通知 → `targetRoute()` 仅处理 `PET`/`POST`，WALK 返回 null → 只标记已读、不跳转；而 `/walk/:id` 路由已存在。
- 静态依据：`targetRoute` 缺少 WALK 分支（S04 决策「待 S09 合入后补」未兑现）。
- 修复建议：补 `WALK → /walk/:refId` 分支。

### BUG-08：[P2] 约遛列表签到/报名按钮未按参与者门控

- 关联用例：`TC-F-09-04`
- 所属 Story / AC 或错误码：S09 AC4
- 代码位置：`repo/fu-pets-community/src/components/business/WalkCard.vue:37-54`；`src/views/walk/WalkView.vue:122-152`
- 触发路径：非参与者浏览列表，对他人「组局成功」邀约可见「签到」按钮、对「招募中」可见「想参加」：窗口内点签到 → 后端 50007；窗口外点签到 → 前端误报「不在签到窗口内」（掩盖真实 50007 场景）。后端兜底、无越权，但按钮门控与状态展示偏差。
- 静态依据：`WalkCard` 对 `status==='SUCCESS'` 无条件渲染「签到」，不看 viewer 是否发起人/已确认参与者；列表视图无 `signups`，`handleCheckin` 只判当前宠物 + 窗口。
- 修复建议：按 `viewer ∈ {发起人}∪{已确认参与者}` 门控签到按钮。

### BUG-09：[P2] 已处理举报再 resolve 时副作用先于 10004 守卫（BAN 会误禁账号）

- 关联用例：`TC-A-10-06`
- 所属 Story / AC 或错误码：S10（决策「已处理再 resolve → 10004 不静默覆盖」）
- 代码位置：`repo/fu-pets-backend/src/main/java/com/fu/pets/social/application/moderation/service/ReportService.java:51-58`
- 触发路径：已 RESOLVED(IGNORE) 的举报被再次 resolve 为 BAN → `applyResolution`（:56，BAN 调 `disableUser`）先落地禁用归属账号，随后 `report.resolve`（:57）才对非 PENDING 抛 10004。被拒绝的请求仍真实改了状态。
- 静态依据：`resolveReport` 中 `applyResolution` 在 `report.resolve` 之前执行，守卫（10004）晚于副作用。
- 修复建议：先判 `status==PENDING` 再执行 `applyResolution`，或把守卫前移到副作用之前。

### BUG-10：[P2] 签到后仍可撤回，残留签到记录污染状态机

- 关联用例：S09 AC5「签到前撤回」/ 非法转移（未单列用例，属附带发现）
- 所属 Story / AC 或错误码：S09 AC5
- 代码位置：`repo/fu-pets-backend/src/main/java/com/fu/pets/social/domain/walk/WalkInvitation.java:130-138`；`.../application/walk/service/WalkService.java:137-148`
- 触发路径：组局成功且某参与者已签到 → 该参与者 `DELETE /walks/{id}/signups/{signupId}` → `withdrawSignup` 仅校验状态与 signup 是否 ACTIVE，不校验是否已签到 → signup 置 WITHDRAWN、walk SUCCESS→RECRUITING，但 `walk_checkin` 残留该宠物签到记录；重新组局时「全部已确认签到才履约」判定被旧记录污染。
- 静态依据：`withdrawSignup` 无对 `checkins` 的校验；`checkin` 落 `walk_checkin`，二者口径未闭环。
- 修复建议：撤回前校验该宠物未签到（已签到 → 50005），或撤回时清理其签到记录。

### BUG-11：[P2] 关注流出露出已下架/已删除宠物的动态

- 关联用例：`TC-A-10-03`（下架后公开侧不可见、信息流不含）
- 所属 Story / AC 或错误码：S10 AC3
- 代码位置：`repo/fu-pets-backend/src/main/java/com/fu/pets/social/application/post/service/PostService.java:97-107`；`.../follow/service/FollowService.java:133-137`；`.../hall/service/HallService.java:98-102`
- 触发路径：某宠物被 resolve 下架（`status=OFFLINE`）或已删除 → 其名下 `status=NORMAL` 动态仍被关注频道返回（`listFeedPosts` 只按 `post.status=NORMAL + visibility` 过滤，不过滤作者宠物状态；`listFollowingPetIds` 也不过滤被关注宠物状态）。对比：物种频道/推荐频道经 `findPetIdsBySpecies(仅 NORMAL)` 已排除下架作者。
- 静态依据：`findByAuthorPetIdInAndStatusAndVisibilityInOrderByCreatedAtDesc` 无作者宠物状态约束。
- 修复建议：关注流组装时按作者宠物 `status=NORMAL` 过滤（或 `listFeedPosts` 内联过滤作者状态）。

## 逐用例静态核对表

结论五选一：`静态通过` / `疑似缺陷（见 BUG-xx）` / `尚未实现` / `需动态验证` / `N/A`。

| 用例编号 | 类型 | Story / AC | 代码入口定位 | 静态结论 | 备注 / 关联 Bug |
|---|---|---|---|---|---|
| TC-A-01-01 | API | S01 AC1 | V4__init_social.sql | 静态通过 | 12 表 + 唯一索引/外键齐全 |
| TC-A-01-02 | API | S01 AC2 | social 包结构 / SocialErrorCode | 静态通过 | 27 常量 10001~70001 齐全 |
| TC-A-01-03 | API | S01 AC3 | file/ImageUploadService | 静态通过 | 魔数校验 + URL 形如 /uploads/yyyyMM/uuid.ext |
| TC-A-01-04 | API | S01 AC3/20002/20003 | ImageUploadService + ApiExceptionHandler | 疑似缺陷 | 见 BUG-04（>10MB→40001） |
| TC-A-01-05 | API | 40101（全局） | SecurityConfig.authenticationEntryPoint | 静态通过 | 未登录走全局 40101（人已定口径） |
| TC-A-01-06 | API | S01 AC4 | ApiResponseAdvice / ApiExceptionHandler | 静态通过 | 成功 code=0、失败 code 稳定、data:null |
| TC-A-02-01 | API | S02 AC1 | PetController/PetService | 静态通过 | nickname trim、city 继承主人省市区 |
| TC-A-02-02 | API | S02 AC2/20001 | Pet.create | 静态通过 | 缺 species/nickname/avatar → 20001 |
| TC-A-02-03 | API | S02 AC3 | Pet.create | 静态通过 | 20004/20005/20006/20002 均触发 |
| TC-A-02-04 | API | S02 AC4 | PetMapper.toView | 静态通过 | 私有字段按 owner 置 null |
| TC-A-02-05 | API | S02 AC4/10002 | PetService.requireOwned | 静态通过 | 非主人 PUT → 10002 |
| TC-A-02-06 | API | S02 AC5/20007 | PetService.delete | 静态通过 | current=true→20007，软删 |
| TC-A-02-07 | API | 10003 | PetService.requireVisible | 静态通过 | DELETED→10003 |
| TC-A-02-08 | API | S02 AC5 | PetService.switch | 静态通过 | 归属校验，非主人 10002 |
| TC-A-02-09 | API | 10004 | Pet 领域 parseEnum | 静态通过 | 非法枚举→10004 不落 50000 |
| TC-A-13-01 | API | S13 AC1 | Species 枚举 | 静态通过 | 10 类，OTHER→10004 |
| TC-A-13-02 | API | S13 AC2 | BreedController | 静态通过 | DOG 48 条；OTHER→10004 |
| TC-A-13-03 | API | S13 AC3 | BreedController | 静态通过 | 无参 162 条，id 升序 |
| TC-A-03-01 | API | S03 AC1 | BlockService | 静态通过 | 宠物级 ACTIVE，isBlocked 真 |
| TC-A-03-02 | API | S03 AC2 | BlockService.isBlocked | 静态通过 | 账号级连坐多宠物 |
| TC-A-03-03 | API | S03 AC3 | BlockService.unblock | 静态通过 | 解除后 isBlocked 假 |
| TC-A-03-04 | API | S03 AC4/40001 | BlockGuard.requireNotBlocked | 静态通过 | 关注/点赞/评论/报名均接 |
| TC-A-03-05 | API | 60002 | BlockService.create | 静态通过 | 重复/不存在→60002 |
| TC-A-03-06 | API | 10004 | Block 领域 | 静态通过 | 非法 level/缺 target→10004 |
| TC-A-03-07 | API | 10002/10003 | BlockService.unblock | 静态通过 | 不存在/他人→10003/10002 |
| TC-A-04-01 | API | S04 AC1 | NotificationService.write | 静态通过 | 落未读通知 |
| TC-A-04-02 | API | S04 AC2 | NotificationJpaRepository | 静态通过 | recipient 过滤 + created_at DESC,id DESC |
| TC-A-04-03 | API | S04 AC3 | NotificationService.markRead | 静态通过 | 幂等 |
| TC-A-04-04 | API | 40101（全局） | SecurityConfig | 静态通过 | 未登录走全局 40101 |
| TC-A-05-01 | API | S05 AC1 | PostService.publish | 静态通过 | petId 归属 + 回显 |
| TC-A-05-02 | API | S05 AC2 | Post.create | 静态通过 | 30001/30002/20002 |
| TC-A-05-03 | API | S05 AC3 | PostService.toggleLike | 静态通过 | toggle 幂等 |
| TC-A-05-04 | API | S05 AC4 | PostService.comment/reply | 静态通过 | 一级回复/30003/二级 10004 |
| TC-A-05-05 | API | S05 AC5 | PostService.notifyAuthor | 静态通过 | 他人通知、自己不通 |
| TC-A-05-06 | API | S05 AC6/40001 | BlockGuard | 静态通过 | 被拉黑拦 40001 |
| TC-A-05-07 | API | S05 删除/10002 | PostService.deletePost/deleteComment | 静态通过 | 作者归属，非作者 10002 |
| TC-A-05-08 | API | 10003 | PostService.requirePost | 静态通过 | 不存在动态→10003 |
| TC-A-06-01 | API | S06 AC1 | FollowService.follow | 静态通过 | FOLLOWING 幂等不重复通知 |
| TC-A-06-02 | API | S06 AC2 | FollowService.approve/reject | 静态通过 | PENDING→FOLLOWING/REJECTED |
| TC-A-06-03 | API | S06 AC3 | FollowService.unfollow | 静态通过 | 删关系行 |
| TC-A-06-04 | API | S06 AC4 | FollowService.following/followers | 静态通过 | requireOwnedPet，非本人 10002 |
| TC-A-06-05 | API | S06 AC5/40001 | BlockGuard | 静态通过 | 被拉黑 40001 |
| TC-A-06-06 | API | S06 AC6 | FollowService 通知 | 静态通过 | FOLLOWED/FOLLOW_REQUEST ref 正确 |
| TC-A-06-07 | API | 10004 | Follow 领域 | 静态通过 | 自关注/非 PENDING→10004 |
| TC-A-06-08 | API | 10002/10003 | FollowService | 静态通过 | 他人宠物/不存在/取消不存在 |
| TC-A-12-01 | API | S12 AC1 | PostService.listComments | 静态通过 | 升序、parentId、不含 DELETED |
| TC-A-12-02 | API | S12 AC1/10003 | requireVisiblePost | 静态通过 | 不存在/已删除→10003 |
| TC-A-12-03 | API | S12 AC2 | FollowService.getFollowStatus | 静态通过 | NONE/PENDING/FOLLOWING/REJECTED |
| TC-A-07-01 | API | S07 AC1 | HallService.listChannels | 静态通过 | 固定+类型频道+defaultVisible（注：Species 已 10 类，用例「OTHER」字面已过期，属用例需同步） |
| TC-A-07-02 | API | S07 AC2 | HallService.followFeed | 静态通过 | PUBLIC+FOLLOWERS 倒序、非本人 10002 |
| TC-A-07-03 | API | S07 AC3 | HallService.speciesFeed | 静态通过 | 该种类 PUBLIC 倒序 |
| TC-A-07-04 | API | S07 AC4 | HallService.subscribe/unsubscribe | 静态通过 | 幂等 |
| TC-A-07-05 | API | 10004 | HallService.parseSpecies | 静态通过 | 非法 species→10004 |
| TC-A-08-01 | API | S08 AC1 | RecommendationScorer | 静态通过 | 兴趣/新鲜度/热度真实实现 |
| TC-A-08-02 | API | S08 AC2 | RecommendationScorer 重排 | 静态通过 | 每5插1 + 前20≥20% 非空实现 |
| TC-A-08-03 | API | S08 AC3 | HallService.recommendFeed | 静态通过 | 冷启动按热度+新鲜度 |
| TC-A-08-04 | API | S08 AC4 | recommendFeed 候选 | 静态通过 | 删除/下架/PRIVATE/被拉黑过滤 |
| TC-A-08-05 | API | 40101（全局） | SecurityConfig | 静态通过 | 未登录走全局 40101 |
| TC-A-09-01 | API | S09 AC1 | WalkService.create | 静态通过 | 50001/50008/50002/50009 |
| TC-A-09-02 | API | S09 AC2/50003 | WalkInvitation.signup | 静态通过 | 满额 50003，发起人不占名额 |
| TC-A-09-03 | API | S09 AC3/50006 | WalkService.confirm | 静态通过 | 非发起人 50006 |
| TC-A-09-04 | API | S09 AC4/50004/50007 | WalkInvitation.checkin | 静态通过 | 闭区间边界正确、50004/50007 |
| TC-A-09-05 | API | S09 AC5 | WalkService.withdraw/cancel | 静态通过 | 签到前撤回/取消正常（另有 BUG-10 签到后撤回） |
| TC-A-09-06 | API | S09 AC6/10004 | WalkService.message | 静态通过 | 空内容 10004 |
| TC-A-09-07 | API | S09 AC7 | WalkExpiryScheduler + advanceTimedStates | 需动态验证 | 逻辑正确，每分钟调度需运行时确认 |
| TC-A-09-08 | API | S09 AC8/40001 | WalkService.signup + BlockGuard | 静态通过 | 被拉黑 40001、通知 refType=WALK |
| TC-A-09-09 | API | 50005 | WalkInvitation 状态守卫 | 静态通过 | 非法转移 50005 |
| TC-A-09-10 | API | 50009 | WalkService.create | 静态通过 | dateTime 不在未来 50009 |
| TC-A-10-01 | API | S10 AC1 | ReportService.submit | 静态通过 | 三对象待处理 |
| TC-A-10-02 | API | S10 AC2/60001 | Report 领域 | 静态通过 | 非法类型 60001 |
| TC-A-10-03 | API | S10 AC3 | ReportService.applyResolution | 疑似缺陷 | 见 BUG-05（点赞评论仍可）、BUG-11（关注流仍含） |
| TC-A-10-04 | API | S10 AC4 | ReportService + identity disableUser | 需动态验证 | 禁用接线正确，会话失效需运行时确认 |
| TC-A-10-05 | API | S10 AC5 | ReportService.resolve(IGNORE) | 静态通过 | 对象不变 |
| TC-A-10-06 | API | 10004 | ReportService.resolveReport | 疑似缺陷 | 见 BUG-09（副作用先于守卫） |
| TC-A-10-07 | API | 70001 | AdminGuard | 静态通过 | 非管理员 70001 |
| TC-A-11-01 | API | S11 AC1/AC3 | AdminService.listPets | 静态通过 | 检索/筛选含私密，含 OFFLINE 不含 DELETED |
| TC-A-11-02 | API | S11 AC2 | AdminService.listWalks | 静态通过 | 检索命中发起人/参与者 |
| TC-A-11-03 | API | S11 AC4/70001 | AdminGuard | 静态通过 | 非管理员 70001 |
| TC-F-01-01 | 功能 | S01 前端基座 | routes.ts / DefaultLayout | 静态通过 | 三入口 + 管理员分组 |
| TC-F-01-02 | 功能 | S01 前端基座/70001 | guards.ts / permission.ts | 静态通过 | 普通用户无后台、403 |
| TC-F-01-03 | 功能 | S01 前端基座 | currentPet.ts | 静态通过 | localStorage 持久化 |
| TC-F-02-01 | 功能 | S02 AC1/2/3 | PetFormView.vue | 静态通过 | 空表单提示 + 填全进档案页 |
| TC-F-02-02 | 功能 | S02 AC4 | PetProfileView.vue isMine | 静态通过 | 主人/他人视角 |
| TC-F-02-03 | 功能 | S02 AC5 | PetProfileView.vue | 静态通过 | 二次确认、删当前 20007 |
| TC-F-13-01 | 功能 | S13 AC5/AC4 | constants/social.ts | 静态通过 | 10 类无 OTHER |
| TC-F-13-02 | 功能 | S13 AC4 | PetFormView.vue | 静态通过 | 品种级联 + 切换清空 |
| TC-F-03-01 | 功能 | S03 AC1/AC3 | PetProfileView.vue blocked ref | 静态通过 | 拉黑/解除态切换 |
| TC-F-03-02 | 功能 | S03 AC1 | PetProfileView.vue v-if | 静态通过 | 他人视角只读 |
| TC-F-03-03 | 功能 | S03 AC4/40001 | http 层透出 message | 静态通过 | 40001 提示 |
| TC-F-03-04 | 功能 | S03 AC2 | PetProfileView.vue accountBlockPayload | 静态通过 | 账号级置灰 |
| TC-F-04-01 | 功能 | S04 AC2 | NotificationsView.vue | 静态通过 | 未读/已读标记 |
| TC-F-04-02 | 功能 | S04 AC3 | notification.ts store | 静态通过 | 点已读 + 铃铛减一 |
| TC-F-04-03 | 功能 | S04 AC2/AC3 | NotificationsView.vue | 静态通过 | 关注请求同意/拒绝 |
| TC-F-04-04 | 功能 | S04 AC2/AC3 | NotificationsView.vue targetRoute | 疑似缺陷 | 见 BUG-07（WALK 不跳转） |
| TC-F-04-05 | 功能 | S04 AC2 | DefaultLayout.vue | 静态通过 | 未读 0 隐藏角标 |
| TC-F-05-01 | 功能 | S05 AC1/AC2 | PublishView.vue | 静态通过 | 空内容提示 + 发布跳 hall |
| TC-F-05-02 | 功能 | S05 AC2 | PublishView.vue | 静态通过 | >9 张拦截 |
| TC-F-05-03 | 功能 | S05 AC3 | PostDetailView.vue handleLike | 静态通过 | 点赞 +1 / 取消 -1 |
| TC-F-05-04 | 功能 | S05 AC4/S12 AC1 | PostDetailView.vue load | 尚未实现 | 见 BUG-02（历史评论不回显） |
| TC-F-05-05 | 功能 | S05 AC6/40001 | PostDetailView.vue | 静态通过 | 被拉黑拦截 |
| TC-F-05-06 | 功能 | S05 删除 | PostDetailView.vue isMine | 静态通过 | 作者删入口 |
| TC-F-06-01 | 功能 | S06 AC1/AC3 | PetProfileView.vue followStatus | 静态通过 | 三态会话内 |
| TC-F-06-02 | 功能 | S06 AC2 | NotificationsView.vue | 静态通过 | 同意/拒绝 |
| TC-F-06-03 | 功能 | S06 AC4 | FollowListView.vue | 静态通过 | 关注带取消/粉丝不带 |
| TC-F-06-04 | 功能 | S06 AC5/40001 | PetProfileView.vue | 静态通过 | 被拉黑 40001 |
| TC-F-06-05 | 功能 | S06 AC1 | PetProfileView.vue | 静态通过 | 无当前宠物拦 |
| TC-F-06-06 | 功能 | S12 AC2 | PetProfileView.vue refreshFollowStatus | 尚未实现 | 见 BUG-03（follow-status 未接线） |
| TC-F-07-01 | 功能 | S07 AC1 | HallView.vue | 静态通过 | 频道标签默认推荐 |
| TC-F-07-02 | 功能 | S07 AC2 | HallView.vue feedFollow | 静态通过 | 关注流 + 无当前宠物拦 |
| TC-F-07-03 | 功能 | S07 AC3 | HallView.vue feedByChannel | 静态通过 | 类型流 |
| TC-F-07-04 | 功能 | S07 AC4 | HallView.vue subscribe | 静态通过 | 订阅/取消 |
| TC-F-08-01 | 功能 | S08 AC1/AC2 | HallView.vue feedRecommend | 静态通过 | 推荐徽标 |
| TC-F-08-02 | 功能 | S08 AC3 | HallView.vue | 静态通过 | 冷启动空态 |
| TC-F-09-01 | 功能 | S09 AC1/50009 | WalkView.vue / WalkCreateView.vue | 静态通过 | 仅狗入口 + 过去日期禁用 |
| TC-F-09-02 | 功能 | S09 AC2 | WalkDetailView.vue | 静态通过 | 报名待确认 |
| TC-F-09-03 | 功能 | S09 AC3 | WalkDetailView.vue | 静态通过 | 确认组局 |
| TC-F-09-04 | 功能 | S09 AC4/50004 | WalkCard.vue / WalkView.vue | 疑似缺陷 | 见 BUG-08（按钮门控） |
| TC-F-09-05 | 功能 | S09 AC5 | WalkDetailView.vue | 静态通过 | 撤回/取消 |
| TC-F-09-06 | 功能 | S09 AC6 | WalkDetailView.vue | 静态通过 | 留言 |
| TC-F-10-01 | 功能 | S10 AC1/AC2 | ReportDialog.vue | 静态通过 | 选原因提交/已受理/非法类型 |
| TC-F-10-02 | 功能 | S10 AC1 | 三入口 | 静态通过 | 他人内容才显举报 |
| TC-F-11-01 | 功能 | S11 AC1 | AdminPetsView.vue | 静态通过 | 列表/检索/筛选/空态 |
| TC-F-11-02 | 功能 | S11 AC2 | AdminWalksView.vue | 静态通过 | 列表/筛选/降级 |
| TC-F-11-03 | 功能 | S11 AC4/70001 | permission.ts / guards.ts | 静态通过 | 非管理员无后台 |

## 需动态验证清单

静态代码无法判定、需在测试环境重点复核：

1. **TC-A-09-07 约遛定时推进**：`@Scheduled(fixedDelay=60000, initialDelay=60000)` 与 `advanceTimedStates` 逻辑静态正确（招募中/待确认到点→EXPIRED、组局成功窗口关→NO_SHOW、闭区间边界一致），但每分钟实际调度需运行时确认。
2. **TC-A-10-04 举报封禁会话失效**：`disableUser` 调用已接线，但「禁用即时踢下线、已登录会话失效」依赖 identity 每请求读状态，需运行时验证。
3. **并发唯一约束冲突**：`post_like` / `follow` / `walk_signup` / `channel_subscription` 的 uk 约束下并发重复写是否会抛 50000 而非幂等/60002，需并发场景动态验证。
4. **BUG-06 的缺参路径**：`MissingServletRequestParameterException`（受检异常）实际由 Spring `DefaultHandlerExceptionResolver` 返回裸 400 还是被其它 resolver 拦截，需运行时确认最终响应体形状。

## 结论与建议

- 未发现 P0（无越权/数据泄露/主流程必现崩溃/完全未按 AC 实现）。
- 2 个 P1 均为「接线」问题（BUG-02/BUG-03）：S12 已交付端点但前端未接线，属明确可修缺口。BUG-01 已按人决策定口径为非缺陷（未登录走全局 40101），仅遗留死码 10001 清理与错误码表 10001 行删除。
- 8 个 P2 多为下架语义、状态机边界、错误码边界与前端门控，建议按 BUG-04~11 顺序在测试环境复核后走 `fu-dev-run` 修复。
- 用例口径需同步：`TC-A-07-01` 中「OTHER」字面因 Species 已扩 10 类而过期（见核对表备注），建议随本报告一并校正 QA 用例文字。
