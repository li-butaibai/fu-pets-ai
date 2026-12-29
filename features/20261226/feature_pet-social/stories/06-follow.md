---
status: approved
type: user-story
---

# 关注

- 类型：user-story
- 状态：approved
- 业务设计：`business/pet-social.md`
- 技术方案：`technical/technical-design.md`

## 业务上下文

关注是宠物间的单向关系，可设「关注需审核」；关注列表/粉丝列表按当前宠物。本 Story 提供关注、审核、取消与列表，并触发对应通知。

## 故事

作为 养宠用户，我想要 关注其他宠物并处理关注请求，以便 建立关系并看到对方动态。

## 验收标准

### AC1：关注（默认无需审核）

- Given 一个已登录用户与目标宠物（未设关注需审核）
- When 当前宠物关注该目标
- Then 立即关注成功，目标动态进入关注频道

### AC2：关注需审核

- Given 目标宠物设了「关注需审核」
- When 当前宠物发起关注；目标方同意或拒绝
- Then 关注进入「待审核」；同意后生效；拒绝后提示「关注未通过」

### AC3：取消关注

- Given 一条已生效的关注
- When 用户取消关注
- Then 关系解除

### AC4：关注与粉丝列表

- Given 一个当前宠物
- When 查看其关注列表或粉丝列表
- Then 分别返回该宠物关注的宠物列表与关注它的宠物列表

### AC5：被拉黑拦截

- Given 当前用户已被目标方拉黑
- When 发起关注
- Then 返回错误码 40001

### AC6：关注通知

- Given 一次关注行为
- When 关注生效（或需审核时产生关注请求）
- Then 目标方主人收到「被关注」或「关注请求」通知

## 依赖

- 依赖：S02（宠物）、S03（isBlocked 端口）、S04（通知端口）
- 解耦约定：关注关系供 S07 关注频道使用；本 Story 只提供关系，不实现信息流

## 技术约束

- 关注为单向；状态 待审核/已关注/已拒绝；见技术方案「领域模型 Follow」。

## 决策记录

| 选择 | 谁做的 | 理由 |
|---|---|---|
| 当前宠物（follower）不持久化在服务端：关注用请求体 `petId`、取消用查询参数 `petId` 显式携带 | AI | `switchPet` 只校验归属、不存「当前宠物」；与 post 的「petId 入请求体」一致，不改已批准验收 |
| `followRequiresApproval` 复用 `PetUseCase.getPet` 返回的 `PetView.followRequiresApproval` | AI | 现有端口已含该字段，无需扩展 pet 端口 |
| `DELETE /follow` 同时覆盖「取消关注（FOLLOWING）」与「撤回请求（PENDING）」，均删关系行 | AI | 技术方案未拆撤回端点，单端点覆盖两类，非破坏性 |
| 重复关注幂等：PENDING/FOLLOWING 原样返回且不重复通知；REJECTED 后再次关注重新生效 | AI | 唯一约束 `(follower,following)` 只允许一行；符合「已拒绝的申请可再次发起」 |
| 自关注（follower==following）拒绝 10004 | AI | 无意义关系，作领域不变量 |
| 通知 ref：FOLLOWED→`PET`/followerPetId，FOLLOW_REQUEST→`FOLLOW_REQUEST`/followId；同意/拒绝不另发通知 | AI | NotificationType 无「已同意/已拒绝」类型，按 AC6 只在产生时通知 |
| 前端关注状态无专用查询端点：已关注 = 目标 ∈ `GET /pets/{currentPetId}/following`；已申请（PENDING）= 关注 POST 返回 `status=PENDING` 会话内持有 | AI | 后端无「当前宠物对目标宠物的关注状态」读接口；刷新后 PENDING 回落「关注」，再点关注幂等（后端返回既有 PENDING、不重复通知），安全重入「已申请」 |
| 「关注未通过」前端不接线（后端缺口） | AI | 后端拒绝不另发通知、无出站关注请求查询端点、POST /follow 永不返回 REJECTED，请求方无法得知被拒；不伪造前端状态 |
| 关注被拉黑沿用后端 40001 文案「无法互动该宠物」，不做「无法关注该宠物」专属覆盖 | AI | 技术方案 40001 message 即「无法互动该宠物」，S03 已实现且 e2e 断言；覆盖会改 S03 已批准验收，属破坏性 |
| 无当前宠物点「关注」提示「请先在「我的」里选择当前宠物」；mock 给 user 补宠物「球球」并让 block.spec「拉黑后关注被 40001 拦截」用例先设当前宠物 | AI | 关注为宠物级、后端要求 follower `petId`；S03 该用例验收（40001 拦关注）不变，仅补足 setup |
| 需审核目标申请后「已申请」为禁用态展示；撤回未处理请求本轮不做 | AI | 界面操作未规定「已申请」点击行为，主范围仅「已关注=取消」；后端 DELETE 已覆盖撤回，留待需要时接 |
| 我的关注/粉丝计数按当前宠物拉 `following`/`followers` 列表长度展示；无当前宠物不显示计数 | AI | 后端无计数端点，列表长度即计数；计数为展示增强，不引入新端点 |

## 自检

INVEST / DoR 均通过。
