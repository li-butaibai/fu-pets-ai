---
status: approved
type: user-story
---

# 分享日常

- 类型：user-story
- 状态：approved
- 业务设计：`business/pet-social.md`
- 技术方案：`technical/technical-design.md`

## 业务上下文

动态是信息流的条目。本 Story 提供以宠物身份发布图文动态、点赞、评论与一级回复；可见性三档决定分发范围。

## 故事

作为 养宠用户，我想要 以宠物身份发布图文动态并点赞评论，以便 分享日常并与他人互动。

## 验收标准

### AC1：发布动态

- Given 一个已登录用户与当前宠物
- When 提交文字和/或照片（≤9 张）并选择可见性（公开/仅关注者/仅自己）
- Then 发布成功，动态进入对应分发范围

### AC2：发布校验

- Given 一个已登录用户
- When 文字与照片皆空；或照片超 9 张；或图片非 jpg/png/webp 或单张超 2MB
- Then 分别返回 30001 / 30002 / 20002 / 20003

### AC3：点赞与取消

- Given 一条正常动态
- When 当前宠物点赞该动态；再次点赞
- Then 点赞数 +1 且记为已赞；再点取消、点赞数 -1

### AC4：评论与一级回复

- Given 一条正常动态
- When 以当前宠物身份评论（≤500 字）；或回复某条评论
- Then 评论追加到动态；回复挂在被回复评论下（一级）；超 500 字返回 30003

### AC5：互动通知

- Given 一条动态
- When 他人点赞或评论该动态
- Then 动态作者的主人收到对应「被点赞」或「被评论」通知

### AC6：被拉黑拦截

- Given 当前用户已被动态作者拉黑
- When 当前用户点赞或评论
- Then 返回错误码 40001

## 依赖

- 依赖：S02（作者宠物）、S03（isBlocked 端口）、S04（通知端口）、S01（图片上传）
- 解耦约定：动态作为信息流条目供 S07/S08 消费；被拉黑拦截调 S03 端口；通知调 S04 端口

## 技术约束

- 可见性三档决定分发范围；评论可见性随动态；见技术方案「领域模型 Post/Comment」与「错误码 3xxxx」。

## 决策记录

| 选择 | 谁做的 | 理由 |
|---|---|---|
| 只改后端 fu-pets-backend，不建 community worktree | AI | 6 条 AC 均为 API 级行为，可经 MockMvc+H2 验证（同 S02–S04）；community 前端基座未就绪，发布/点赞/评论界面留待后续 |
| 当前宠物由请求携带 `petId`，删除按作者归属判定 | AI | 后端不落库「当前宠物」上下文（S02 决策）；发布/点赞/评论/回复的 `petId` 为当前宠物，后端校验归属；删除动态/评论按「当前用户拥有作者宠物」判定，无需 `petId` |
| 发布接口不重复校验图片字节大小（20003） | AI | 发布只收照片 URL，字节大小由 S01 上传组件 `/api/social/files` 入库前拦截（同 S02 决策）；发布接口只校验 URL 扩展名 jpg/png/webp → 20002 |
| 可见性只落库，不分发过滤 | AI | AC1「进入对应分发范围」= 正确落 `post.visibility`；实际分发过滤由 S07/S08 信息流实现；GET 详情仅排除已删除，不做可见性过滤 |
| 点赞/评论/回复通知 `ref_type="POST"`、`ref_id`=动态 id | AI | 通知中心 ref 泛化（S04 决策），指向动态便于接收人定位；LIKED/COMMENTED 共用 POST 引用 |
| 只支持一级回复 | AI | AC4 明确「回复挂在被回复评论下（一级）」；回复某条回复（二级）→ 10004 |
| 自己互动不通知 | AI | AC5 指「他人」点赞/评论；点赞/评论者为动态作者的主人时（含同名下其他宠物）不写通知 |
| 可见性缺省 PUBLIC、非法 → 10004；评论空白 → 10004、>500 字 → 30003 | AI | 表列 `visibility` 默认 PUBLIC；评论内容必填且 ≤500（技术方案「领域模型 Post/Comment」） |
| 前端契约对齐后端 DTO | AI | S01 骨架 PostVO/postApi 为推测型，与后端实际（PostResponse 只有 authorPetId 无 authorPet 对象/commentCount/liked；like 带 petId 返回 {liked,likeCount}；comment/reply 带 petId）不一致；按后端实际修正 api 与类型，PostVO 保留为 PostCard 展示模型 |
| 评论列表/评论数无后端读取接口，详情页按「会话内累积」渲染 | AI | GET /api/posts/{id} 只返回动态本身、后端无 GET 评论列表端点（仅 POST 写入/回复 + DELETE）；评论列表进入为空，评论/回复成功后按 CommentResponse 追加并依 parentId 嵌套，删除从本地移除；历史评论回显需后端补列表接口，不在本 Story 改后端（后端已推送） |
| 点赞初始态未知 | AI | GET 详情不返回当前宠物是否已赞，liked 初始 false，以 toggle 的 LikeResponse 为准 |
| 发布页沿用 S01 已建 views/publish + /publish 路由 | AI | 任务「发布动态页 views/post/」视为笔误；详情新建 views/post/PostDetailView.vue + /posts/:id（hidden），避免破坏 S01 已推结构 |
| 照片格式/大小不重复校验 | AI | 前端只做 ≤9 与非空预校验（文案与后端 message 一致）；jpg/png/webp ≤2MB 由 S01 上传端点拦截（同后端决策） |
| 通知中心补 POST 跳转 | AI | 兑现 S04 决策「POST 详情路由未做、只已读不跳」，本轮新增 /posts/:id 后补 refType=POST → /posts/:refId；WALK 仍不跳（S09） |
| 删除入口按「当前用户拥有作者宠物」 | AI | 详情/评论删除按钮仅在作者宠物 ∈ 我的宠物时展示（同后端删除授权判定），后端仍兜底校验 |

## 自检

INVEST / DoR 均通过。
