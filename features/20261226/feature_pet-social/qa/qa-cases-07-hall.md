---
status: draft
---

# 质量用例 · 宠物大厅：频道与信息流（S07）+ 推荐频道（S08）

本文件落本迭代 `features/20261226/feature_pet-social/qa/`，与计划同目录，只维护一份。

- 计划：`qa/qa-plan.md`
- feature / Story：pet-social / S07 频道与信息流、S08 推荐频道

测业务场景与可观察结果。不测实现细节。全量再验：不因开发自动化已绿而省略。

## 从 AC / 失败分支展开（每条命题勾选）

| 命题（Story + AC 或错误码） | 主成功 | 等价类/代表值 | 边界值 | 合法转移 | 非法转移 | 权限/归属 | 幂等 | API 用例号 | 功能用例号或 N/A |
|---|---|---|---|---|---|---|---|---|---|
| S07 AC1 频道列表 | ☑ | ☑ 名下/非名下种类 | N/A | N/A | N/A | ☑ 需登录 | N/A | TC-A-07-01 | TC-F-07-01 |
| S07 AC2 关注频道信息流 | ☑ | ☑ PUBLIC+FOLLOWERS | ☑ 时间倒序 | N/A | N/A | ☑ 非本人宠物 | N/A | TC-A-07-02 | TC-F-07-02 |
| S07 AC3 类型频道信息流 | ☑ | ☑ 该种类 PUBLIC | ☑ 时间倒序 | N/A | N/A | N/A | N/A | TC-A-07-03 | TC-F-07-03 |
| S07 AC4 频道订阅与取消 | ☑ | ☑ 订阅/取消 | N/A | ☑ 订阅→取消 | N/A | N/A | ☑ 幂等 | TC-A-07-04 | TC-F-07-04 |
| 错误码 10004 非法 species（订阅/频道） | ☑ | ☑ 非法 species | N/A | N/A | N/A | N/A | N/A | TC-A-07-05 | N/A |
| S08 AC1 兴趣打分排序 | ☑ | ☑ 名下/订阅/互动种类 | ☑ 24h/48h | N/A | N/A | N/A | N/A | TC-A-08-01 | TC-F-08-01 |
| S08 AC2 多样性重排 | ☑ | ☑ 探索混排 | ☑ 前 20 条 ≥20% | N/A | N/A | N/A | N/A | TC-A-08-02 | TC-F-08-01 |
| S08 AC3 冷启动 | ☑ | ☑ 无兴趣信号 | N/A | N/A | N/A | N/A | N/A | TC-A-08-03 | TC-F-08-02 |
| S08 AC4 候选集过滤 | ☑ | ☑ 删除/下架/PRIVATE/被拉黑 | N/A | N/A | N/A | N/A | N/A | TC-A-08-04 | N/A（过滤结果体现在信息流） |
| 错误码 40101 未登录（全局身份码，非社交） | ☑ | N/A | N/A | N/A | N/A | ☑ 未登录 | N/A | TC-A-08-05 | N/A |

## API 用例

### TC-A-07-01：频道列表（固定 + 类型频道 + 标注）

- Story / AC 或错误码：S07 AC1
- 类型：API
- 展开来源：主成功 / 等价类
- Given 一个登录用户（名下有一只狗）
- When `GET /api/channels`
- Then 返回「推荐」「关注」固定频道 + 按种类派生的类型频道；用户名下宠物对应类型（DOG）`defaultVisible=true`，其他类型（CAT/OTHER）`defaultVisible=false` 且 `subscribed=false`

### TC-A-07-02：关注频道信息流（PUBLIC+FOLLOWERS，时间倒序）

- Story / AC 或错误码：S07 AC2
- 类型：API
- 展开来源：主成功 / 边界
- Given 当前宠物已关注若干宠物，其中有 PUBLIC、FOLLOWERS、PRIVATE 动态与未关注宠物动态
- When `GET /api/feed/follow?petId={当前宠物}`
- Then 返回已关注宠物的 PUBLIC+FOLLOWERS 动态，按时间倒序，排除 PRIVATE 与未关注宠物动态；非本人宠物 petId → 10002

### TC-A-07-03：类型频道信息流（该种类 PUBLIC，时间倒序）

- Story / AC 或错误码：S07 AC3
- 类型：API
- 展开来源：主成功 / 边界
- Given 某种类（如 DOG）的 PUBLIC、FOLLOWERS、PRIVATE 动态与其它种类动态
- When `GET /api/feed/channel/DOG`
- Then 返回 DOG 种类 PUBLIC 动态，按时间倒序，排除 FOLLOWERS/PRIVATE 与其它种类

### TC-A-07-04：订阅/取消类型频道幂等

- Story / AC 或错误码：S07 AC4
- 类型：API
- 展开来源：主成功 / 幂等 / 合法转移
- Given 一个登录用户
- When `POST /api/channel-subscriptions/CAT`；重复订阅；`DELETE /api/channel-subscriptions/CAT`；重复取消
- Then 订阅后 `/api/channels` 中 CAT `subscribed=true`；重复订阅保持；取消后 `subscribed=false`；重复取消保持

### TC-A-07-05：非法 species → 10004

- Story / AC 或错误码：错误码 10004
- 类型：API
- 展开来源：等价类（非法代表值）
- Given 登录用户
- When `GET /api/feed/channel/DINOSAUR` 或 `POST /api/channel-subscriptions/DINOSAUR`
- Then 返回 `{code:10004}`

### TC-A-08-01：推荐按兴趣+新鲜度+热度排序

- Story / AC 或错误码：S08 AC1
- 类型：API
- 展开来源：主成功 / 边界
- Given 名下狗用户，有狗动态（兴趣 +30）、猫动态（0 兴趣）、热度不同、发布 24h 内与 48h 的动态
- When `GET /api/feed/recommend`
- Then 同等新鲜/热度下狗动态排在猫动态前；热度更高者排前；更旧（48h，新鲜度减半）排后

### TC-A-08-02：多样性重排（每 5 条插探索、前 20 条 ≥20%）

- Story / AC 或错误码：S08 AC2
- 类型：API
- 展开来源：主成功 / 边界
- Given 主兴趣为狗的用户，有大量狗动态与少量猫/未关注动态
- When `GET /api/feed/recommend`
- Then 结果每 5 条至少 1 条非主兴趣种类且未关注过的动态，前 20 条探索内容 ≥20%

### TC-A-08-03：冷启动按热度+新鲜度排序

- Story / AC 或错误码：S08 AC3
- 类型：API
- 展开来源：等价类（无兴趣信号）
- Given 无宠物、无订阅、无互动历史的新用户
- When `GET /api/feed/recommend`
- Then 去掉兴趣分，按热度 + 新鲜度排序返回（热度更高者排前）

### TC-A-08-04：候选集过滤（删除/下架/PRIVATE/被拉黑）

- Story / AC 或错误码：S08 AC4
- 类型：API
- 展开来源：等价类
- Given 候选中有已删除/已下架动态、PRIVATE 动态、被拉黑作者动态、已关注宠物动态
- When `GET /api/feed/recommend`
- Then 已删除/已下架/PRIVATE/被拉黑作者动态不出现；已关注宠物动态不排除

### TC-A-08-05：未登录访问 recommend → 40101

- Story / AC 或错误码：错误码 40101（全局身份码，未登录）
- 类型：API
- 展开来源：权限/归属
- Given 未登录请求
- When `GET /api/feed/recommend`
- Then 返回 HTTP 401 与 `{code:40101}`（全局身份码，未登录）

## 功能用例

### TC-F-07-01：宠物大厅频道标签与默认推荐

- Story / AC：S07 AC1
- 类型：功能
- 展开来源：主成功
- 自动化：可 Playwright
- Given 登录用户进入宠物大厅 `/hall`
- Then 顶部频道标签含「推荐」「关注」与用户名下宠物对应类型频道；默认落在推荐 tab

### TC-F-07-02：关注频道显示已关注宠物动态

- Story / AC：S07 AC2
- 类型：功能
- 展开来源：主成功
- 自动化：可 Playwright
- Given 已设当前宠物并关注一宠物
- When 切到「关注」频道
- Then 显示已关注宠物动态卡片；无当前宠物时提示「请先在「我的」里选择当前宠物」

### TC-F-07-03：类型频道显示该类型动态

- Story / AC：S07 AC3
- 类型：功能
- 展开来源：主成功
- 自动化：可 Playwright
- Given 一个可见的类型频道（如下狗狗频道）
- When 切到该频道
- Then 显示该类型宠物动态流

### TC-F-07-04：未订阅类型频道订阅/取消

- Story / AC：S07 AC4
- 类型：功能
- 展开来源：主成功 / 合法转移
- 自动化：可 Playwright
- Given 一个未订阅且非默认可见的类型频道（如猫猫频道）
- When 选中该 tab → 显示「你还没有订阅」+「关注频道」→ 点订阅；点「取消订阅」
- Then 订阅后加载该频道动态；取消后回退订阅提示（移出其频道列表）

### TC-F-08-01：推荐频道展示推荐动态与「推荐·探索」徽标

- Story / AC：S08 AC1/AC2
- 类型：功能
- 展开来源：主成功
- 自动化：可 Playwright
- Given 登录用户，推荐频道有动态
- When 落在推荐 tab
- Then 展示推荐动态卡片（按后端返回顺序），每条带「推荐·探索」徽标（频道级统一徽标，不逐条区分探索）

### TC-F-08-02：推荐频道空列表显示空态（冷启动）

- Story / AC：S08 AC3
- 类型：功能
- 展开来源：等价类（冷启动）
- 自动化：可 Playwright
- Given 无兴趣信号用户且推荐返回空（或无当前宠物）
- When 进入推荐频道
- Then 显示空态；无当前宠物也正常渲染（账号级推荐）

## 自检

- 展开表每行：适用维度均有用例号，N/A 已写原因
- 每条用例可追溯到 S07/S08 AC 或错误码 40101/10002/10004；一条一个可观察结果
- 不测实现（不测打分公式中间值，只测可观察的排序/过滤结果；不断言逐条探索标记，因后端无探索字段）
- 功能用例均标注自动化可行性
