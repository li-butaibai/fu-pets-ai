# Spec：分享日常

- Story：`stories/05-post.md`
- 技术方案：`technical/technical-design.md`

## 实现范围

只改服务仓 `repo/fu-pets-backend`（本 Story 无前端改动，沿用 S02–S04 的 backend-only 约定），在 `com.fu.pets.social.post` 子域按六边形四层实现动态发布、点赞、评论与一级回复，以及技术方案「分享日常」API 表里的动态详情、删除动态、删除评论：

- `domain`：`Post` 聚合根（发布不变量、点赞计数、软删）、`Comment` 子实体（≤500 字、软删、一级回复的 parent 引用）、`PostLike` 子实体（post_id+pet_id 幂等）、`Visibility`（PUBLIC/FOLLOWERS/PRIVATE）、`PostStatus`（NORMAL/DELETED/OFFLINE）。
- `application`：`PostUseCase`（port.in，发布/详情/删除/点赞/评论/回复/删评论）+ `PostService`（用例实现）+ `PostRepository` / `CommentRepository` / `PostLikeRepository`（port.out）+ `PostView` / `CommentView` / `LikeView`（读模型）。
- `adapter.in.web`：`PostController`（`/api/posts`）+ `CommentController`（`/api/comments`）+ 请求/响应 DTO。
- `adapter.out.persistence`：`Post/Comment/PostLike` 三个 JpaEntity + JpaRepository + PersistenceAdapter，落 `post` / `post_comment` / `post_like` 表（V4 已建，本 Story 不新增迁移）。

### 端点

| 方法 | 路径 | 行为 |
|---|---|---|
| POST | `/api/posts` | 发布（`petId`=当前宠物/作者、`text` 与/或 `photos` ≤9、`visibility` 三档） |
| GET | `/api/posts/{id}` | 动态详情（排除已删除） |
| DELETE | `/api/posts/{id}` | 删除动态（仅作者：当前用户拥有作者宠物） |
| POST | `/api/posts/{id}/like` | 点赞（幂等，再点取消） |
| POST | `/api/posts/{id}/comments` | 评论（≤500 字） |
| POST | `/api/comments/{id}/reply` | 一级回复（回复某条评论；回复回复 → 10004） |
| DELETE | `/api/comments/{id}` | 删除评论（仅作者） |

## 架构约束

- 遵守 `architecture.md` / `layers.md`：领域层只依赖自身 + `social.common`（`SocialErrorCode` / `SocialException`），不依赖 Web、ORM、适配器；既有 `HexagonalArchitectureTest` 继续生效。
- 错误码全部走 `social.common.SocialErrorCode` + `SocialException`，映射进 identity 全局 `ApiExceptionHandler`，不新建 advice。本 Story 用到的错误码：`30001 POST_EMPTY`、`30002 POST_PHOTOS_TOO_MANY`、`30003 COMMENT_TOO_LONG`、`20002 UNSUPPORTED_IMAGE_TYPE`、`40001 BLOCKED_INTERACTION`、`10002/10003/10004`。
- 子域间只通过 application 端口交互：post → pet 走只读端口 `PetQuery.findOwnerId`（校验当前宠物归属、解析作者宠物归属账号、通知接收人）；post → moderation 走 `BlockGuard.requireNotBlocked`（点赞/评论前拦截）；post → notification 走 `NotificationWriter.write`（点赞/评论触发通知）。不读这些子域内部实现。
- 写操作走领域模型 + 应用层事务（`@Transactional`）；详情读取直接按查询模型组装 `PostView`。
- `photos` JSON 列沿用 S02 结论：Hibernate `@JdbcTypeCode(SqlTypes.JSON)` 原生映射，兼容 H2/MySQL。
- 统一响应信封 `{code, message, data}`；`ownerId`/登录态从 `SecurityContextHolder` 取，与 pet / moderation / notification 控制器一致。

## 自动化测试

开发业务代码之前先生成这些用例，落到 `repo/fu-pets-backend`，开发完成后验证。

| 编号 | 对应验收 | 层级 | 测什么 | 落点 |
|---|---|---|---|---|
| T1 | AC1 | UT | `Post.create` 仅文字 → NORMAL、text trim、photos 空、visibility 默认 PUBLIC | `src/test/java/com/fu/pets/social/post/PostDomainTest.java` |
| T2 | AC1 | UT | photos ≤9 接受；visibility FOLLOWERS/PRIVATE 解析；authorPetId 为空 → 10004；visibility 非法 → 10004 | 同上 |
| T3 | AC2 | UT | 文字+照片皆空 → 30001；照片 10 张 → 30002；URL 扩展名非 jpg/png/webp → 20002 | 同上 |
| T4 | AC3 | UT | `incrementLikeCount`/`decrementLikeCount` 计数增减；下溢抛 IllegalStateException | 同上 |
| T5 | AC4 | UT | `Comment.create` 500 字内成功、501 字 → 30003、空白 → 10004；`markDeleted` → DELETED；`PostLike.create` 缺参 → 10004 | 同上 |
| T6 | AC1 | E2E | POST `/api/posts` 成功 → code=0、visibility/authorPetId/likeCount 回显 | `src/test/java/com/fu/pets/social/PostApiTest.java` |
| T7 | AC2 | E2E | 发布皆空 → 30001；10 张照片 → 30002；照片 `.gif` → 20002 | 同上 |
| T8 | AC3 | E2E | 点赞 → `liked=true, likeCount=1`；再点 → `liked=false, likeCount=0` | 同上 |
| T9 | AC4 | E2E | 评论 → code=0；回复挂在父评论下（parentId 回显）；501 字评论 → 30003 | 同上 |
| T10 | AC5 | E2E | 他人点赞/评论 → 作者 `GET /api/notifications` 收到 `LIKED` / `COMMENTED`；作者自己点赞不通知 | 同上 |
| T11 | AC6 | E2E | 作者拉黑当前用户后点赞/评论 → 40001 | 同上 |
| T12 | 失败分支 | E2E | 用非本人宠物发布 → 10002；点赞/评论不存在的动态 → 10003；删除他人动态/评论 → 10002；回复某条回复 → 10004 | 同上 |

UT 覆盖领域不变量与失败分支；E2E 用 MockMvc + H2（test profile）从 REST 入口走到可观察结果（响应信封 code/data、通知列表），与 `BlockApiTest` / `NotificationApiTest` 同风格。AC2 的 `20003`（单张 >2MB）在 S01 上传组件 `/api/social/files` 入库前按字节拦截，发布接口只收 URL，故本 Story 只验证 URL 扩展名 → 20002（见断点决策）。

## 断点

无。以下为实现前落定的设计决策（loop-run 来源，写入 Story 决策记录，不向人提问，均不改已批准验收、不做破坏性操作）：

1. **backend-only**：community 前端基座未就绪（沿用 S02–S04 决策），本 Story 验收均可由后端满足。
2. **当前宠物由请求携带 `petId`**：后端不落库当前宠物上下文（S02 决策）；发布/点赞/评论/回复的 `petId` 为当前宠物，后端校验归属；删除动态/评论按「当前用户拥有作者宠物」判定，无需 `petId`。
3. **发布接口不重复校验 20003**：只收照片 URL，字节大小由 S01 上传组件拦截（同 S02 决策）。
4. **可见性只落库，不分发过滤**：分发范围过滤由 S07/S08 信息流实现；GET 详情仅排除已删除，不做可见性过滤。
5. **通知 ref_type="POST"**：点赞/评论/回复通知的 `ref_type` 均为 `POST`、`ref_id` 为动态 id。
6. **一级回复**：回复某条回复（二级）→ 10004。
7. **自己互动不通知**：点赞/评论者为动态作者的主人时，不产生通知。
8. **可见性缺省 PUBLIC**：非法值 → 10004；评论空白 → 10004、>500 字 → 30003。
