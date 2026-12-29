# Spec：补后端缺口（评论列表读取 + 关注状态查询）

- Story：`stories/12-backend-gaps.md`
- 技术方案：`technical/technical-design.md`

## 实现范围

只改后端服务仓 `repo/fu-pets-backend`（分支 `feature/20261226/pet-social`，本 Story 在 `worktrees/fu-pets-backend/` 中开发）。community 不涉及。

两个只读端点，复用既有子域端口，不改既有业务逻辑与既有端点契约：

1. `GET /api/posts/{id}/comments`（post 子域）
   - `application/port/in/PostUseCase` 新增 `listComments(Long postId)`（与既有 `getPost` 同属控制器读路径）。
   - `application/service/PostService` 实现：先复用私有 `requireVisiblePost`（动态不存在/已删除/已下架返回 10003，与 `GET /posts/{id}` 一致），再读评论。
   - `application/port/out/CommentRepository` 新增 `findByPostIdOrderByCreatedAtAsc(Long postId)`，`adapter/out/persistence`（JPA）实现为「status=NORMAL，按 created_at 升序」。
   - `adapter/in/web/PostController` 新增 `@GetMapping("/{id}/comments")`，返回 `List<CommentResponse>`（复用既有 `CommentResponse`，顶层评论与一级回复同列，`parentId` 关联）。

2. `GET /api/pets/{id}/follow-status?petId={当前宠物}`（follow 子域）
   - `application/port/in/FollowUseCase` 新增 `getFollowStatus(Long userId, Long currentPetId, Long targetPetId)`。
   - `application/service/FollowService` 实现：`requireOwnedPet(userId, currentPetId)`（当前宠物须归属当前用户，与 following/followers 一致），再 `FollowRepository.findByFollowerAndFollowing(currentPetId, targetPetId)`，无行返回 null（表示 NONE）。
   - `adapter/in/web/FollowController` 新增 `@GetMapping("/pets/{id}/follow-status")`，返回 `FollowStatusResponse`（`{status: "NONE"|"PENDING"|"FOLLOWING"|"REJECTED"}`；null → "NONE"）。

## 架构约束

- 遵守 `.workspace/standards/architecture.md`：读操作走查询模型，直接组装返回对象，不改领域状态；领域层不依赖 Web/ORM/适配器（`HexagonalArchitectureTest` 已锁）。
- 遵守 `.workspace/standards/layers.md`：控制器只做协议转换；查询在应用层取数组装；持久化在出站适配器实现端口。
- 不引入新的领域不变量：`NONE` 不是 follow 关系状态，不进入 `FollowStatus` 领域枚举，仅在入站适配器映射。
- 不改既有端点契约、不改已批准验收。

## 自动化测试

本 Story 为纯只读查询，无新增领域不变量与命令路径；失败分支（资源不存在 10003、非归属 10002）与可观察结果均在 E2E 层（本仓 `*ApiTest`：`@SpringBootTest + MockMvc + H2`，同时覆盖入站适配器与持久化端口）覆盖。因此本 Story 无独立 UT，全部用例为 E2E。

| 编号 | 对应验收 | 层级 | 测什么 | 落点 |
|---|---|---|---|---|
| C1 | AC1 | E2E | 评论列表含顶层评论与一级回复（parentId 关联），按 created_at 升序，已删除评论不含 | `src/test/java/com/fu/pets/social/PostCommentsApiTest.java` |
| C2 | AC1 失败分支 | E2E | 动态不存在返回 10003 | `src/test/java/com/fu/pets/social/PostCommentsApiTest.java` |
| C3 | AC1 失败分支 | E2E | 动态已删除返回 10003 | `src/test/java/com/fu/pets/social/PostCommentsApiTest.java` |
| F1 | AC2 | E2E | 无关系返回 NONE；直接关注 FOLLOWING；待审核 PENDING；被拒 REJECTED | `src/test/java/com/fu/pets/social/FollowStatusApiTest.java` |
| F2 | AC2 失败分支 | E2E | 当前宠物非归属返回 10002；当前宠物不存在返回 10003 | `src/test/java/com/fu/pets/social/FollowStatusApiTest.java` |

## 断点

来源为 `loop-run`，断点不向人提问，已按「不改已批准验收、不做破坏性操作」自动决策并写入 Story 决策记录（谁做的：AI）：

- 两个端点的鉴权/归属与返回形状（见 Story 决策表）。
