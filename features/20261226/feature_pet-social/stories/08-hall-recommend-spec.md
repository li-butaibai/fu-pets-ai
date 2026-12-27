# Spec：宠物大厅·推荐频道

- Story：`stories/08-hall-recommend.md`
- 技术方案：`technical/technical-design.md`「核心业务流程·推荐频道排序」

## 实现范围

只改服务仓 `repo/fu-pets-backend`（backend-only，community 前端基座未就绪，沿用 S02–S07 决策）。在 `com.fu.pets.social.hall` 子域实现推荐频道信息流 `GET /api/feed/recommend`，填充 S07 的「推荐」频道骨架，不改 S07 的频道结构。

- `domain`（新增）：`RecommendationCandidate`（候选动态：postId / authorPetId / authorSpecies / likeCount / commentCount / createdAt）、`InterestProfile`（兴趣信号：名下种类 / 订阅种类 / 互动历史种类）、`RecommendationItem`（打分结果：postId / authorPetId / authorSpecies / score）、`RecommendationScorer`（领域服务：兴趣分 + 新鲜度分 + 热度分 + 多样性重排）。
- `application`：`HallUseCase` 增加 `recommendFeed(userId)`；`HallService` 实现（取兴趣信号 → 取候选 → 打分 → 重排 → 组装 PostView）。
- `adapter.in.web`：`HallController` 增加 `GET /api/feed/recommend`。

### 上游端口扩展（只加读端口，不改上游业务逻辑）

hall 依赖 post / follow / pet / moderation，均通过 application 端口交互，不直连对方持久化：

- post 子域 `PostQuery` 新增两个只读方法：
  - `commentCounts(postIds)` → `Map<Long,Integer>`：每个动态的评论数（`post_comment.status=NORMAL` 计数，含一级回复）。
  - `listInteractedAuthorPetIds(petIds)` → `List<Long>`：这些宠物点赞过或评论过的动态的作者宠物 id（去重），供「互动历史」信号。
- post 出站端口 `CommentRepository` 增加 `countByPostIdIn` / `findPostIdsByAuthorPetIdIn`，`PostLikeRepository` 增加 `findPostIdsByPetIdIn`，`PostRepository` 增加 `findAuthorPetIdsByIdIn`，由既有 JPA adapter 实现。
- pet `PetQuery.findPetIdsBySpecies`、follow `FollowQuery.listFollowingPetIds`、moderation `BlockGuard.isBlocked` 原样复用，不加新方法。

### 端点

| 方法 | 路径 | 行为 |
|---|---|---|
| GET | `/api/feed/recommend` | 账号级推荐信息流：兴趣打分 + 新鲜度 + 热度 + 多样性重排后的动态列表（复用 `PostView`/`PostResponse`） |

## 架构约束

- 遵守 `architecture.md` / `layers.md`：`hall.domain` 只依赖自身（`java.*`）与 `social.common`，不依赖 Web、ORM、适配器与其他子域；`RecommendationScorer` 为纯领域服务，无 Spring 注解，`LocalDateTime.now()` 由调用方传入（便于 UT 控制时间）。既有 `HexagonalArchitectureTest` 继续生效。
- 子域间只通过 application 端口交互：hall → pet 走 `PetUseCase`/`PetQuery`（只读），hall → post 走 `PostQuery`（只读，本次扩展两个只读方法），hall → follow 走 `FollowQuery`（只读），hall → moderation 走 `BlockGuard.isBlocked`（只读判定）。
- 读操作 `@Transactional(readOnly=true)`；本 Story 无写操作。
- 统一响应信封 `{code,message,data}`（由全局 advice 包装）；`userId` 从 `SecurityContextHolder` 取，与既有控制器一致；登录态由 `SecurityConfig.anyRequest().authenticated()` 覆盖。
- 错误码走 `social.common.SocialErrorCode`；本 Story 不新增错误码。

## 打分口径（已批准，勿改）

Score = 兴趣分(0–50) + 新鲜度分(0–30) + 热度分(0–20)。

- 兴趣分：候选作者宠物 species 命中名下宠物种类 +30、订阅频道种类 +15、互动历史种类 +5，封顶 50。
- 新鲜度分：发布 24h 内满分 30，此后每过 24h 减半（离散档位：`30 / 2^floor(hours/24)`）。
- 热度分：H =（点赞×1 + 评论×4）× e^(-0.15×天数)（天数 = 小时/24，连续衰减），热度分 = min(20, 4×ln(1+H))。
- 多样性重排：按 Score 降序（同分按 postId 升序稳定）后，每 5 条强制插 ≥1 条「非主兴趣种类且未关注过」的动态；前 20 条探索 ≥20%。
- 冷启动（无任何兴趣信号）：去掉兴趣分（兴趣分天然为 0），按热度 + 新鲜度排序；探索配额 30%（此时无「主兴趣」，全部动态均为探索，重排退化为不重排，配额自然满足）。
- 候选集：`post.status=NORMAL` 且 `visibility=PUBLIC`、作者宠物 `status=NORMAL`、作者未被当前用户拉黑；不排除已关注宠物。

## 自动化测试

开发业务代码之前先生成这些用例，落到 `repo/fu-pets-backend`，开发完成后验证。

| 编号 | 对应验收 | 层级 | 测什么 | 落点 |
|---|---|---|---|---|
| T1 | AC1 | UT | 兴趣分：名下 +30 / 订阅 +15 / 互动 +5，封顶 50；新鲜度：24h=30、每 24h 减半；热度：H 与 `min(20,4ln(1+H))` | `src/test/java/com/fu/pets/social/hall/RecommendationScorerTest.java` |
| T2 | AC2 | UT | 多样性重排：每 5 条 ≥1 条探索、前 20 条探索 ≥20%、冷启动不重排且探索定义正确 | 同上 |
| T3 | AC1 | E2E | 名下狗用户：同等新鲜/热度下狗动态排在猫动态前；热度更高者排前；更旧（48h）排后 | `src/test/java/com/fu/pets/social/HallRecommendApiTest.java` |
| T4 | AC2 | E2E | 狗主兴趣用户 + 多条狗动态与猫动态：结果每 5 条含 ≥1 条猫/未关注动态，前 20 条探索 ≥20% | 同上 |
| T5 | AC3 | E2E | 无宠物/无订阅/无互动的冷启动用户：去掉兴趣分，热度更高者排前 | 同上 |
| T6 | AC4 | E2E | 已删除/已下架动态、PRIVATE 动态、被拉黑作者动态不出现；已关注宠物动态不排除 | 同上 |
| T7 | 失败分支 | E2E | 未登录访问 `/api/feed/recommend` → 401 | 同上 |

UT 覆盖打分不变量与重排不变量；E2E 用 MockMvc + H2（test profile）从 REST 入口走到可观察结果（响应信封 code/data 与排序），与 `HallApiTest` / `PostApiTest` 同风格。

## 断点

无。以下为实现前落定的设计决策（loop-run 来源，写入 Story 决策记录，不向人提问，均不改已批准验收、不做破坏性操作）：

1. **backend-only**：community 前端基座未就绪（沿用 S02–S07 决策），本 Story 验收均由后端满足。
2. **账号级推荐、不取 petId**：Story AC 只提「登录用户」，兴趣信号（名下/订阅/互动）与「未关注过」都是账号级语义；`GET /api/feed/recommend` 不带 petId，「未关注过」= 作者宠物未被该用户任一名下宠物关注（对名下宠物分别取 `listFollowingPetIds` 取并集）。技术方案的 `recommend(userId, 当前宠物)` 退化为账号级，不改已批准验收。
3. **主兴趣种类 = 名下宠物种类**（为空依次回退订阅种类、互动种类）：对应「主兴趣为狗」的 AC 措辞，探索 = 种类不在主兴趣集合且作者未被关注过。
4. **互动历史 = 关注 / 点赞 / 评论 的种类**（业务方案口径）：关注种类由名下宠物关注并集经 `findPetIdsBySpecies` 反查；点赞/评论种类经新增 `PostQuery.listInteractedAuthorPetIds` 反查；被删评论不计、被删/下架作者种类未知则不计。
5. **候选作者种类经 `findPetIdsBySpecies` 反查**（不新增 pet 读端口）：候选集限定为 `status=NORMAL` 的宠物所发 PUBLIC 动态；作者下架/删除的动态不进推荐（与「下架宠物不展示内容」一致）。未知种类按非兴趣处理。
6. **评论数 = `post_comment.status=NORMAL` 计数**（含一级回复）；`post` 表无冗余 comment_count，MVP 读时计数，符合技术方案「MVP 读取时计算」。
7. **新鲜度离散减半、热度连续衰减**：新鲜度按 `floor(hours/24)` 档位减半（24h 内 30、24–48h 15…）；热度按 `hours/24` 连续 `e^(-0.15t)`。均忠实对应口径措辞。
8. **探索配额 20% 天然由「每 5 条插 1 条」满足**（前 20 至少 4 条探索）；重排仍显式校验前 20 探索 ≥20%，冷启动 30% 在无主兴趣时天然满足（重排退化为不重排）。
