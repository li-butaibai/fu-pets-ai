---
status: approved
type: user-story
---

# 拉黑

- 类型：user-story
- 状态：approved
- 业务设计：`business/pet-social.md`
- 技术方案：`technical/technical-design.md`

## 业务上下文

拉黑是安全兜底，被拉黑方挡全部互动（关注/点赞/评论/报名约遛）。本 Story 提供两级拉黑与「是否被拉黑」的判定端口，供关注/动态/约遛复用。

## 故事

作为 养宠用户，我想要 拉黑某只宠物或某个账号，以便 屏蔽不想要的互动。

## 验收标准

### AC1：宠物级拉黑

- Given 一个已登录用户 A 与目标宠物 P
- When A 对 P 发起宠物级拉黑
- Then 拉黑即时生效，`isBlocked(A, P)` 返回真

### AC2：账号级拉黑连坐

- Given 一个已登录用户 A 与目标账号 B（名下有多只宠物）
- When A 对 B 发起账号级拉黑
- Then B 名下所有宠物对 A 的 `isBlocked` 均为真

### AC3：解除拉黑

- Given 一条已生效的拉黑
- When 用户解除该拉黑
- Then `isBlocked` 返回假，互动恢复

### AC4：拉黑判定端口

- Given 一个被拉黑方
- When 其发起关注/点赞/评论/报名约遛
- Then 返回错误码 40001，被拦截

## 依赖

- 依赖：S01（表）、S02（目标宠物存在）
- 解耦约定：本 Story 产出 `isBlocked(blocker, target)` 判定端口；S05/S06/S09 只调该端口做拦截，不读本 Story 的拉黑内部实现

## 技术约束

- 拉黑两级：宠物级 target_pet_id、账号级 target_account_id（连坐）；见技术方案「领域模型 Block」。

## 决策记录

| 选择 | 谁做的 | 理由 |
|---|---|---|
| blocker 语义 = 账号（user），非宠物 | AI | 与业务设计「用户 A 拉黑」一致，`block` 表 `blocker_id` 外键指向 `user_account` |
| 判定端口签名 `isBlocked(blockerUserId, targetPetId)` | AI | blocker 是账号、target 是宠物；S05/S06/S09 只调该端口与 `requireNotBlocked`（抛 40001）拦截，不读 block 内部实现 |
| AC4 在 BlockGuard 端口层验证 40001 | AI | 关注/点赞/评论/报名入口在 S05/S06/S09，全链路拦截留给下游接线，与 Story「解耦约定」一致 |
| 连坐判定走 pet 子域新增只读端口 `PetQuery.findOwnerId` | AI | 账号级连坐需读目标宠物归属账号；不跨子域直连 pet 持久化、不改已批准验收 |
| BlockGuard 落地为 moderation 应用端口而非领域服务 | AI | 判定需跨子域读 pet 归属，属应用编排；领域层保留 Block 聚合不变量 |
| 未阻止自我拉黑 | AI | 不在验收范围，保持最小实现 |
| 他人视角判定 = `GET /pets/mine` 成员 | AI | 后端 `GET /pets/{id}` 响应不含 `ownerId`（私密字段仅主人可见、非主人为 null，不能可靠反推），前端档案页并行取 `listMine`，pet.id 在其中则主人视角、否则他人视角 |
| 解除拉黑依赖 POST 返回的 block id | AI | 前端无 `GET /blocks` 查询端口，POST `/blocks` 成功后内存持有 `BlockVO.id` 显示「解除拉黑」；刷新后无查询端口回落到「拉黑」默认态，不做后端改动 |
| 账号级拉黑选项置灰 | AI | 账号级拉黑需 `targetAccountId`，档案响应不含归属账号 id，前端无法构造合法账号级请求；下拉保留两级、账号级置灰，宠物级拉黑/解除全量可用 |
| 他人视角「关注」按钮最小可用 | AI | 他人视角只读 + 关注/拉黑按钮；关注完整流程（审核/列表）归 S06，本 Story 仅以关注按钮触发 `POST /pets/{id}/follow` 展示 40001 拦截提示「无法互动该宠物」 |

## 自检

INVEST / DoR 均通过；AC4 的端口即下游解耦约定。
