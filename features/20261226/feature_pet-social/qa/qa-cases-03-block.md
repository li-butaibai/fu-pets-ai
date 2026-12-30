---
status: draft
---

# 质量用例 · 拉黑（S03）

本文件落本迭代 `features/20261226/feature_pet-social/qa/`，与计划同目录，只维护一份。

- 计划：`qa/qa-plan.md`
- feature / Story：pet-social / S03 拉黑

测业务场景与可观察结果。不测实现细节。全量再验：不因开发自动化已绿而省略。

## 从 AC / 失败分支展开（每条命题勾选）

| 命题（Story + AC 或错误码） | 主成功 | 等价类/代表值 | 边界值 | 合法转移 | 非法转移 | 权限/归属 | 幂等 | API 用例号 | 功能用例号或 N/A |
|---|---|---|---|---|---|---|---|---|---|
| S03 AC1 宠物级拉黑 | ☑ | ☑ 宠物级/账号级 | N/A | ☑ 发起→生效 | N/A | ☑ 需登录 | N/A | TC-A-03-01 | TC-F-03-01 |
| S03 AC2 账号级连坐 | ☑ | ☑ 多只宠物连坐 | N/A | ☑ 发起→生效 | N/A | ☑ 需登录 | N/A | TC-A-03-02 | N/A（前端账号级置灰，无界面） |
| S03 AC3 解除拉黑 | ☑ | N/A | N/A | ☑ 生效→解除 | N/A | ☑ 仅本人 | N/A | TC-A-03-03 | TC-F-03-02 |
| S03 AC4 拉黑判定端口 40001 | ☑ | ☑ 关注/点赞/评论/报名代表 | N/A | N/A | N/A | N/A | N/A | TC-A-03-04 | TC-F-03-03 |
| 错误码 60002 拉黑对象不存在/已拉黑 | ☑ | ☑ 不存在/重复拉黑 | N/A | N/A | N/A | N/A | N/A | TC-A-03-05 | N/A（无界面） |
| 错误码 10004 非法 level / 缺 target | ☑ | ☑ 非法 level / 缺 target | N/A | N/A | N/A | N/A | N/A | TC-A-03-06 | N/A（无界面） |
| 错误码 10002/10003 解除不存在/他人拉黑 | ☑ | ☑ 解除不存在/他人 | N/A | N/A | N/A | ☑ 跨归属 | N/A | TC-A-03-07 | N/A（无界面） |

## API 用例

### TC-A-03-01：宠物级拉黑即时生效

- Story / AC 或错误码：S03 AC1
- 类型：API
- 展开来源：主成功
- Given 已登录用户 A 与目标宠物 P
- When `POST /api/blocks` 提交 `{level:"PET", targetPetId:P}`
- Then 返回 `{code:0, data:{id, level:"PET", targetPetId, status:"ACTIVE"}}`；`isBlocked(A, P)` 为真

### TC-A-03-02：账号级拉黑连坐名下所有宠物

- Story / AC 或错误码：S03 AC2
- 类型：API
- 展开来源：等价类（多宠物连坐）
- Given 用户 A 与目标账号 B（名下两只宠物 P1、P2）
- When `POST /api/blocks` 提交 `{level:"ACCOUNT", targetAccountId:B}`
- Then 返回 `{code:0}`；`isBlocked(A, P1)` 与 `isBlocked(A, P2)` 均为真

### TC-A-03-03：解除拉黑后互动恢复

- Story / AC 或错误码：S03 AC3
- 类型：API
- 展开来源：合法转移
- Given 一条生效中的拉黑（有 block id）
- When `DELETE /api/blocks/{id}`
- Then 返回 `{code:0}`；`isBlocked` 为假，`requireNotBlocked` 不再抛 40001

### TC-A-03-04：被拉黑方互动被 40001 拦截

- Story / AC 或错误码：S03 AC4 + 错误码 40001
- 类型：API
- 展开来源：等价类（关注/点赞/评论/报名代表）
- Given 用户 A 已拉黑宠物 P（归属用户 B）
- When 被拉黑方（P 侧/被拉黑账号）发起关注/点赞/评论/报名等互动（分别经 S06/S05/S09 入口）
- Then 均返回 `{code:40001}`（无法互动该宠物），互动被拦截

### TC-A-03-05：重复拉黑 / 目标不存在 → 60002

- Story / AC 或错误码：错误码 60002
- 类型：API
- 展开来源：等价类 / 幂等（重复）
- Given 用户 A 已拉黑宠物 P；或目标宠物不存在
- When 再次 `POST /api/blocks` 拉黑 P；或拉黑不存在的宠物/账号
- Then 均返回 `{code:60002}`（已拉黑或对象不存在）

### TC-A-03-06：非法 level 或缺对应 target → 10004

- Story / AC 或错误码：错误码 10004
- 类型：API
- 展开来源：等价类（非法代表值）
- Given 已登录用户
- When 提交非法 level；或 `level:"PET"` 缺 targetPetId、`level:"ACCOUNT"` 缺 targetAccountId
- Then 返回 `{code:10004}`

### TC-A-03-07：解除不存在的拉黑 / 解除他人拉黑

- Story / AC 或错误码：错误码 10003/10002
- 类型：API
- 展开来源：权限/归属
- Given 一个不存在的 block id；或他人创建的拉黑
- When `DELETE /api/blocks/{不存在}`；`DELETE /api/blocks/{他人 block id}`
- Then 分别返回 `{code:10003}`（不存在）与 `{code:10002}`（无权限）

## 功能用例

### TC-F-03-01：他人视角拉黑（宠物级）与「解除拉黑」态切换

- Story / AC：S03 AC1/AC3
- 类型：功能
- 展开来源：主成功 / 合法转移
- 自动化：可 Playwright
- Given 用户 A 打开他人宠物 P 的档案页（他人视角，只读 + 关注/拉黑）
- When 点「拉黑」选择宠物级；随后点「解除拉黑」
- Then 拉黑成功后按钮变「解除拉黑」；解除后回落「拉黑」

### TC-F-03-02：他人视角无编辑/删除入口

- Story / AC：S03 AC1（他人视角）
- 类型：功能
- 展开来源：等价类（他人视角）
- 自动化：可 Playwright
- Given 用户打开非本人宠物档案页
- Then 只见「关注/拉黑」，无编辑/删除/设为当前入口

### TC-F-03-03：拉黑后点「关注」被 40001 拦截提示

- Story / AC：S03 AC4 + 错误码 40001
- 类型：功能
- 展开来源：等价类（关注代表互动）
- 自动化：可 Playwright
- Given 用户 A 已拉黑宠物 P
- When 在 P 档案页点「关注」
- Then 被拦截并提示「无法互动该宠物」（后端 40001 message 透出）

### TC-F-03-04：账号级拉黑选项置灰

- Story / AC：S03 AC2（前端账号级不可构造）
- 类型：功能
- 展开来源：等价类（账号级不可用）
- 自动化：可 Playwright
- Given 用户打开他人宠物档案页展开「拉黑」下拉
- Then 宠物级可选；账号级选项置灰不可点（档案响应不含归属账号 id，无法构造账号级请求）

## 自检

- 展开表每行：适用维度均有用例号，N/A 已写原因（账号级无界面→功能 N/A）
- 每条用例可追溯到 S03 AC 或错误码 40001/60002/10002/10003/10004；一条一个可观察结果
- 不测实现（不测 isBlocked 内部判定逻辑，只测可观察的拦截/连坐结果）
- 功能用例均标注自动化可行性
