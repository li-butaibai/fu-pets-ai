---
status: draft
---

# 质量用例 · 举报（S10）+ 后台管理（S11）

本文件落本迭代 `features/20261226/feature_pet-social/qa/`，与计划同目录，只维护一份。

- 计划：`qa/qa-plan.md`
- feature / Story：pet-social / S10 举报、S11 后台管理

测业务场景与可观察结果。不测实现细节。全量再验：不因开发自动化已绿而省略。

## 从 AC / 失败分支展开（每条命题勾选）

| 命题（Story + AC 或错误码） | 主成功 | 等价类/代表值 | 边界值 | 合法转移 | 非法转移 | 权限/归属 | 幂等 | API 用例号 | 功能用例号或 N/A |
|---|---|---|---|---|---|---|---|---|---|
| S10 AC1 提交举报 | ☑ | ☑ PET/POST/WALK 三对象 | N/A | ☑ 提交→待处理 | N/A | ☑ 需登录 | N/A | TC-A-10-01 | TC-F-10-01 |
| S10 AC2 举报对象类型非法 60001 | ☑ | ☑ 非法类型 | N/A | N/A | N/A | N/A | N/A | TC-A-10-02 | TC-F-10-01 |
| S10 AC3 审核下架 | ☑ | ☑ 宠物/动态/约遛下架 | N/A | ☑ 待处理→已处理(下架) | N/A | ☑ 需管理员 | N/A | TC-A-10-03 | N/A（无后台 UI，S11 只读展示状态） |
| S10 AC4 审核封禁 | ☑ | N/A | N/A | ☑ 待处理→已处理(封禁) | N/A | ☑ 需管理员 | N/A | TC-A-10-04 | N/A（无后台 UI） |
| S10 AC5 审核忽略 | ☑ | N/A | N/A | ☑ 待处理→已处理(忽略) | N/A | ☑ 需管理员 | N/A | TC-A-10-05 | N/A（无后台 UI） |
| 错误码 10004 已处理举报再 resolve | ☑ | N/A | N/A | N/A | ☑ 重复处理 | N/A | N/A | TC-A-10-06 | N/A |
| 错误码 70001 非管理员 resolve | ☑ | N/A | N/A | N/A | N/A | ☑ 非管理员 | N/A | TC-A-10-07 | N/A |
| S11 AC1 宠物管理检索/筛选 | ☑ | ☑ 用户名/手机号/区域/种类/品种 | N/A | N/A | N/A | ☑ 需管理员 | N/A | TC-A-11-01 | TC-F-11-01 |
| S11 AC2 约遛管理检索/筛选 | ☑ | ☑ 用户名/手机号/区域/发起人/时间/状态 | N/A | N/A | N/A | ☑ 需管理员 | N/A | TC-A-11-02 | TC-F-11-02 |
| S11 AC3 可见私密内容 | ☑ | ☑ 私有字段/已下架可见 | N/A | N/A | N/A | ☑ 管理员 | N/A | TC-A-11-03 | N/A（列表展示） |
| S11 AC4 非管理员拦截 70001 | ☑ | ☑ 普通用户 | N/A | N/A | N/A | ☑ 非管理员 | N/A | TC-A-11-04 | TC-F-11-03 |

## API 用例

### TC-A-10-01：提交举报生成待处理

- Story / AC 或错误码：S10 AC1
- 类型：API
- 展开来源：主成功 / 等价类
- Given 已登录用户与一个宠物/动态/约遛对象
- When `POST /api/reports` 分别提交 targetType=PET/POST/WALK 及 reason
- Then 均返回 `{code:0}`，生成一条「待处理」举报

### TC-A-10-02：举报对象类型非法 → 60001

- Story / AC 或错误码：S10 AC2 + 错误码 60001
- 类型：API
- 展开来源：等价类（非法代表值）
- Given 已登录用户
- When `POST /api/reports` 提交 targetType 非 PET/POST/WALK（如 "USER"）
- Then 返回 `{code:60001}`（举报对象非法）

### TC-A-10-03：审核下架 → 对象 OFFLINE

- Story / AC 或错误码：S10 AC3
- 类型：API
- 展开来源：合法转移
- Given 一条待处理举报（targetType=PET/POST/WALK）
- When 管理员 `POST /api/admin/reports/{id}/resolve` 判下架（OFFLINE）
- Then 被举报对象 status=OFFLINE：公开侧不可见（如 GET 详情 → 10003、信息流不含），管理员后台仍可见

### TC-A-10-04：审核封禁 → 归属账号禁用

- Story / AC 或错误码：S10 AC4
- 类型：API
- 展开来源：合法转移
- Given 一条待处理举报
- When 管理员判封禁（BAN）
- Then 调用 identity 禁用被举报对象归属账号（该用户无法登录、已登录会话失效）

### TC-A-10-05：审核忽略 → 对象不变

- Story / AC 或错误码：S10 AC5
- 类型：API
- 展开来源：合法转移
- Given 一条待处理举报
- When 管理员判忽略（IGNORE）
- Then 举报标记已处理，被举报对象状态不变

### TC-A-10-06：已处理举报再次 resolve → 10004

- Story / AC 或错误码：错误码 10004
- 类型：API
- 展开来源：非法转移
- Given 一条已处理举报
- When 再次 `POST /api/admin/reports/{id}/resolve`
- Then 返回 `{code:10004}`

### TC-A-10-07：非管理员 resolve → 70001

- Story / AC 或错误码：错误码 70001
- 类型：API
- 展开来源：权限/归属
- Given 普通用户
- When `POST /api/admin/reports/{id}/resolve`
- Then 返回 `{code:70001}`（无访问权限）

### TC-A-11-01：宠物后台检索/筛选（含私密字段）

- Story / AC 或错误码：S11 AC1 + S11 AC3
- 类型：API
- 展开来源：主成功 / 等价类
- Given 管理员
- When `GET /api/admin/pets` 按用户名/手机号检索，或按区域/种类/品种组合筛选
- Then 返回命中该主人名下全部宠物或符合筛选条件的宠物（含 weight/neuterVaccine/adoption 私有字段，含 NORMAL 与 OFFLINE、不含 DELETED）

### TC-A-11-02：约遛后台检索/筛选

- Story / AC 或错误码：S11 AC2
- 类型：API
- 展开来源：主成功 / 等价类
- Given 管理员
- When `GET /api/admin/walks` 按用户名/手机号检索（命中发起人或参与者），或按区域/发起人/时间/状态筛选
- Then 返回命中的邀约（含全部状态，含 OFFLINE）

### TC-A-11-03：非管理员访问后台 → 70001

- Story / AC 或错误码：S11 AC4 + 错误码 70001
- 类型：API
- 展开来源：权限/归属
- Given 普通用户
- When `GET /api/admin/pets` 或 `GET /api/admin/walks`
- Then 返回 `{code:70001}`

## 功能用例

### TC-F-10-01：举报流程（选原因→提交→已受理；非法类型提示）

- Story / AC：S10 AC1/AC2
- 类型：功能
- 展开来源：主成功 / 等价类
- 自动化：可 Playwright
- Given 用户在宠物档案（他人视角）/动态详情（非作者）/约遛详情打开举报入口
- When 未选原因（按钮禁用）；选原因提交；提交非法对象类型（前端防御性校验）
- Then 未选原因提交按钮禁用；选原因提交成功提示「已受理」并关闭弹窗；非法类型提示「举报对象类型非法」（后端 60001 为权威）

### TC-F-10-02：举报入口只在他人内容/非作者出现

- Story / AC：S10 AC1
- 类型：功能
- 展开来源：等价类（自己内容不举报）
- 自动化：可 Playwright
- Given 宠物档案他人视角、动态详情非作者、约遛详情
- Then 上述位置显示举报入口；自己宠物档案（主人视角）与自己的动态详情不显示举报入口

### TC-F-11-01：管理员后台宠物列表与检索筛选

- Story / AC：S11 AC1
- 类型：功能
- 展开来源：主成功
- 自动化：可 Playwright
- Given 管理员进入后台宠物管理页
- When 渲染列表；按用户名/手机号检索；按种类/品种/区域筛选
- Then 列表显示主人/种类品种/区域/状态徽标（正常/已下架）；检索/筛选返回命中；空结果提示「未找到相关记录」；详情跳 `/pets/:id`

### TC-F-11-02：管理员后台约遛列表与筛选

- Story / AC：S11 AC2
- 类型：功能
- 展开来源：主成功
- 自动化：可 Playwright
- Given 管理员进入后台约遛管理页
- When 渲染列表（解析发起人）；按状态/区域/发起人/时间筛选
- Then 列表显示发起人/区域/时间/状态徽标；发起人解析失败降级 `宠物#id` 不中断；详情跳 `/walk/:id`

### TC-F-11-03：非管理员后台菜单不可见

- Story / AC：S11 AC4 + 错误码 70001
- 类型：功能
- 展开来源：权限/归属
- 自动化：可 Playwright
- Given 普通用户登录
- Then 侧栏无「后台管理」菜单；直接访问后台路由落 403/「无访问权限」

## 自检

- 展开表每行：适用维度均有用例号，N/A 已写原因（审核处理无后台 UI，S11 只读展示状态→功能 N/A；封禁/忽略同理）
- 每条用例可追溯到 S10/S11 AC 或错误码 60001/70001/10004；一条一个可观察结果
- 不测实现（不测 resolve 内部跨子域调用，只测可观察的对象 OFFLINE/账号禁用结果）
- 功能用例均标注自动化可行性
