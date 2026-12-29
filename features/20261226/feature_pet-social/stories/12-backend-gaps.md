---
status: approved
type: tech-story
---

# 补后端缺口（评论列表读取 + 关注状态查询）

- 类型：tech-story
- 状态：approved
- 业务设计：`business/pet-social.md`
- 技术方案：`technical/technical-design.md`

## 业务上下文

前端补全时暴露两个后端缺口：动态详情没有评论列表读取接口（历史评论无法回显）；关注状态无法可靠查询（已关注/已申请刷新后回落）。本 Story 补齐这两个只读端点，不改已批准验收与既有业务逻辑。

## 故事

作为 开发，我想要 补上评论列表读取与关注状态查询两个后端端点，以便 前端能正确回显历史评论与关注状态。

## 验收标准

### AC1：评论列表读取

- Given 一条有评论的动态
- When 调用 `GET /api/posts/{id}/comments`
- Then 返回该动态的评论列表（含一级回复，按 created_at 升序、parent 关联），已删除评论不含

### AC2：关注状态查询

- Given 一个当前宠物与一个目标宠物
- When 调用 `GET /api/pets/{id}/follow-status?petId={当前宠物}`
- Then 返回关注状态 NONE / PENDING / FOLLOWING / REJECTED

## 依赖

- 依赖：S05（post 子域）、S06（follow 子域）
- 解耦约定：新增只读端点，复用既有 PostQuery/PostRepository、FollowQuery/FollowRepository，不改已有业务逻辑

## 技术约束

- 复用 post / follow 子域端口；见技术方案「API」「领域模型 Post/Comment、Follow」。

## 决策记录

| 选择 | 谁做的 | 理由 |
|---|---|---|
| `GET /posts/{id}/comments` 复用 `requireVisiblePost`（与 `GET /posts/{id}` 一致）：动态不存在/已删除/已下架返回 10003；评论过滤 `DELETED`，按 created_at 升序返回顶层评论与一级回复（parentId 关联） | AI | 与既有详情读取语义一致，不改已批准验收；已删除评论按 AC 排除 |
| comments 端点只读、无 petId 参数、不校验当前宠物归属，仅需登录态（`anyRequest().authenticated()` 已覆盖） | AI | 评论列表是动态级公开读，无宠物级写操作 |
| `GET /pets/{id}/follow-status` 中 `petId`=当前宠物需归属当前用户（与 following/followers 一致：非归属 10002、宠物不存在 10003）；目标宠物 `{id}` 不校验存在，无 follow 行返回 NONE | AI | 当前宠物是操作身份，沿用既有归属校验；NONE 是「无关系」而非 follow 状态 |
| `NONE` 不进入 `FollowStatus` 领域枚举，由入站适配器把 null 映射为 `"NONE"`；返回形状 `{status: "NONE"\|"PENDING"\|"FOLLOWING"\|"REJECTED"}` | AI | 不污染领域状态机；NONE 表示 Follow 聚合不存在 |

## 自检

INVEST / DoR 均通过。
