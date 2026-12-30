---
status: draft
---

# 质量用例 · 关注（S06）+ 关注状态查询（S12 AC2）

本文件落本迭代 `features/20261226/feature_pet-social/qa/`，与计划同目录，只维护一份。

- 计划：`qa/qa-plan.md`
- feature / Story：pet-social / S06 关注、S12 AC2 关注状态查询

测业务场景与可观察结果。不测实现细节。全量再验：不因开发自动化已绿而省略。

## 从 AC / 失败分支展开（每条命题勾选）

| 命题（Story + AC 或错误码） | 主成功 | 等价类/代表值 | 边界值 | 合法转移 | 非法转移 | 权限/归属 | 幂等 | API 用例号 | 功能用例号或 N/A |
|---|---|---|---|---|---|---|---|---|---|
| S06 AC1 关注（默认无需审核） | ☑ | N/A | N/A | ☑ 申请→已关注 | N/A | ☑ 无当前宠物 | ☑ 重复关注 | TC-A-06-01 | TC-F-06-01 |
| S06 AC2 关注需审核（同意/拒绝） | ☑ | ☑ 同意/拒绝 | N/A | ☑ 待审核→已关注/已拒绝 | N/A | ☑ 非本人 approve | N/A | TC-A-06-02 | TC-F-06-02 |
| S06 AC3 取消关注 | ☑ | N/A | N/A | ☑ 已关注→解除 | N/A | N/A | ☑ 重复取消 | TC-A-06-03 | TC-F-06-01 |
| S06 AC4 关注/粉丝列表 | ☑ | ☑ 关注/粉丝/无当前宠物 | N/A | N/A | N/A | ☑ 非本人宠物 | N/A | TC-A-06-04 | TC-F-06-03 |
| S06 AC5 被拉黑拦截 40001 | ☑ | N/A | N/A | N/A | N/A | N/A | N/A | TC-A-06-05 | TC-F-06-04 |
| S06 AC6 关注通知 | ☑ | ☑ 直接关注/关注请求 | N/A | N/A | N/A | N/A | N/A | TC-A-06-06 | N/A（通知可见性见 S04） |
| 错误码 10004 自关注/approve非PENDING | ☑ | ☑ 自关注/非PENDING | N/A | N/A | ☑ 非 PENDING approve | N/A | N/A | TC-A-06-07 | N/A |
| 错误码 10002/10003 他人宠物/不存在/取消不存在 | ☑ | ☑ 他人宠物/不存在 | N/A | N/A | N/A | ☑ 跨归属 | N/A | TC-A-06-08 | N/A |
| S12 AC2 关注状态查询 | ☑ | ☑ NONE/PENDING/FOLLOWING/REJECTED | N/A | N/A | N/A | ☑ 非归属/不存在 | N/A | TC-A-12-03 | N/A（前端状态刷新见 TC-F-06） |

## API 用例

### TC-A-06-01：默认关注立即生效（FOLLOWING）且幂等

- Story / AC 或错误码：S06 AC1
- 类型：API
- 展开来源：主成功 / 幂等
- Given 已登录用户与目标宠物（未设关注需审核），当前宠物 petId
- When `POST /api/pets/{id}/follow` 提交 `{petId}`；重复关注
- Then 返回 `{status:"FOLLOWING"}`；重复关注不报错、不重复通知

### TC-A-06-02：关注需审核 → PENDING，同意/拒绝

- Story / AC 或错误码：S06 AC2
- 类型：API
- 展开来源：主成功 / 等价类 / 合法转移
- Given 目标宠物设「关注需审核」
- When 当前宠物关注 → 返回 `{status:"PENDING"}`；目标方 `POST /api/follow-requests/{id}/approve` 或 `/reject`
- Then 同意后关系变 FOLLOWING；拒绝后变 REJECTED

### TC-A-06-03：取消关注（含撤回请求）

- Story / AC 或错误码：S06 AC3
- 类型：API
- 展开来源：合法转移 / 幂等
- Given 一条 FOLLOWING 或 PENDING 关系
- When `DELETE /api/pets/{id}/follow?petId=`
- Then 关系行删除，关注列表不再含目标

### TC-A-06-04：关注列表与粉丝列表按当前宠物

- Story / AC 或错误码：S06 AC4
- 类型：API
- 展开来源：等价类
- Given 当前宠物有若干关注与粉丝
- When `GET /api/pets/{id}/following` 与 `GET /api/pets/{id}/followers`
- Then 分别返回该宠物关注列表与粉丝列表（按当前宠物）；`{id}` 非本人宠物 → 10002

### TC-A-06-05：被拉黑后发起关注 → 40001

- Story / AC 或错误码：S06 AC5 + 错误码 40001
- 类型：API
- 展开来源：等价类
- Given 当前用户已被目标方拉黑
- When `POST /api/pets/{id}/follow`
- Then 返回 `{code:40001}`

### TC-A-06-06：关注生效/关注请求触发通知

- Story / AC 或错误码：S06 AC6
- 类型：API
- 展开来源：等价类（直接关注/关注请求）
- Given 关注行为发生
- When 直接关注（未设审核）或需审核发起关注请求
- Then 目标方主人收到 FOLLOWED 或 FOLLOW_REQUEST 通知

### TC-A-06-07：自关注 / approve 非 PENDING → 10004

- Story / AC 或错误码：错误码 10004
- 类型：API
- 展开来源：非法转移
- Given 当前宠物关注自身；或对非 PENDING 关系 approve/reject
- When 执行上述操作
- Then 返回 `{code:10004}`

### TC-A-06-08：用他人宠物关注 / 目标不存在 / 取消不存在关注

- Story / AC 或错误码：错误码 10002/10003
- 类型：API
- 展开来源：权限/归属
- Given 用他人宠物作 follower；或目标宠物不存在；或取消不存在的关注
- When 执行对应操作
- Then 分别返回 `{code:10002}`（无权限）、`{code:10003}`（不存在）

### TC-A-12-03：关注状态查询返回 NONE/PENDING/FOLLOWING/REJECTED

- Story / AC 或错误码：S12 AC2
- 类型：API
- 展开来源：主成功 / 等价类
- Given 一个当前宠物（归属当前用户）与目标宠物
- When `GET /api/pets/{id}/follow-status?petId={当前宠物}` 分别查询无关系/待审核/已关注/已拒绝
- Then 返回 `{status:"NONE"|"PENDING"|"FOLLOWING"|"REJECTED"}`；当前宠物非归属 → 10002、当前宠物不存在 → 10003

## 功能用例

### TC-F-06-01：关注按钮三态（未关注/已关注/已申请）与取消

- Story / AC：S06 AC1/AC3
- 类型：功能
- 展开来源：主成功 / 合法转移
- 自动化：可 Playwright
- Given 已设当前宠物，打开他人档案页
- When 点「关注」；点「已关注」取消
- Then 未关注→「已关注」（FOLLOWING）；再点取消→「关注」；需审核目标申请后显示「已申请」（禁用）

### TC-F-06-02：关注请求在通知里同意/拒绝

- Story / AC：S06 AC2 + S04 通知
- 类型：功能
- 展开来源：等价类
- 自动化：可 Playwright
- Given 用户有「关注请求」通知
- When 点「同意」或「拒绝」
- Then 关注生效或拒绝，该通知标记已读

### TC-F-06-03：我的关注/我的粉丝列表与取消关注

- Story / AC：S06 AC4
- 类型：功能
- 展开来源：主成功
- 自动化：可 Playwright
- Given 已设当前宠物，进入「我的」→「我的关注/我的粉丝」
- Then 关注列表每项带「已关注」、点取消后从列表移除；粉丝列表不带取消按钮

### TC-F-06-04：被拉黑后点关注被 40001 拦截

- Story / AC：S06 AC5 + 错误码 40001
- 类型：功能
- 展开来源：等价类
- 自动化：可 Playwright
- Given 当前用户已被目标方拉黑，已设当前宠物
- When 点「关注」
- Then 被拦截并提示「无法互动该宠物」（后端 40001 message）

### TC-F-06-05：无当前宠物点关注被拦

- Story / AC：S06 AC1（无当前宠物）
- 类型：功能
- 展开来源：等价类
- 自动化：可 Playwright
- Given 未设当前宠物，打开他人档案页
- When 点「关注」
- Then 提示「请先在「我的」里选择当前宠物」，不发关注请求

### TC-F-06-06：刷新后关注状态回显（关注状态查询）

- Story / AC：S12 AC2（前端状态刷新）
- 类型：功能
- 展开来源：主成功
- 自动化：待定（依赖前端是否接线 `follow-status` 端点；S12 为 backend-only，前端接线未在 spec 明确）
- Given 已关注某宠物（FOLLOWING），刷新档案页
- When 重新加载关注按钮状态
- Then 显示「已关注」（经 `GET /pets/{id}/follow-status` 回显），不再错误回落「关注」

## 自检

- 展开表每行：适用维度均有用例号，N/A 已写原因
- 每条用例可追溯到 S06/S12 AC 或错误码 40001/10002/10003/10004；一条一个可观察结果
- 不测实现（不测 follow 聚合内部，只测可观察的关系状态/列表/通知）
- 功能用例均标注自动化可行性；TC-F-06-06 标「待定」并写原因
