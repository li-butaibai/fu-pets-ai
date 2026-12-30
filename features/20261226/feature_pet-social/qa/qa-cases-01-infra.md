---
status: draft
---

# 质量用例 · 社交基础设施与数据模型（S01）

本文件落本迭代 `features/20261226/feature_pet-social/qa/`，与计划同目录，只维护一份。

- 计划：`qa/qa-plan.md`
- feature / Story：pet-social / S01 社交基础设施与数据模型

测业务场景与可观察结果。不测实现细节。全量再验：不因开发自动化已绿而省略。

## 从 AC / 失败分支展开（每条命题勾选）

| 命题（Story + AC 或错误码） | 主成功 | 等价类/代表值 | 边界值 | 合法转移 | 非法转移 | 权限/归属 | 幂等 | API 用例号 | 功能用例号或 N/A |
|---|---|---|---|---|---|---|---|---|---|
| S01 AC1 数据库迁移 | ☑ | N/A（结构命题） | N/A | N/A | N/A | N/A | N/A | TC-A-01-01 | N/A（无界面） |
| S01 AC2 六边形骨架 | ☑ | N/A | N/A | N/A | N/A | N/A | N/A | TC-A-01-02 | N/A（无界面） |
| S01 AC3 图片上传 | ☑ | ☑ 格式/大小代表值 | ☑ 2MB 临界 | N/A | N/A | ☑ 未登录 | N/A | TC-A-01-03/04/05 | N/A（上传入口在 S02/S05 界面） |
| S01 AC4 错误码信封 | ☑ | ☑ 成功/失败代表 | N/A | N/A | N/A | N/A | N/A | TC-A-01-06 | N/A（无界面） |
| 错误码 40101 未登录（全局身份码，非社交） | ☑ | ☑ 多个端点代表 | N/A | N/A | N/A | ☑ 未登录 | N/A | TC-A-01-05 | N/A（无界面，见各业务功能用例） |
| S01 前端基座（布局/路由/权限/当前宠物） | ☑ | ☑ 管理员/普通用户 | N/A | N/A | N/A | ☑ 权限过滤 | N/A | N/A | TC-F-01-01/02/03 |

## API 用例

### TC-A-01-01：Flyway 建出 12 张社交表与关键索引/外键

- Story / AC 或错误码：S01 AC1
- 类型：API
- 展开来源：主成功
- Given 空测试环境数据库
- When 执行 Flyway `V4__init_social.sql`（及后续 V5~V8）
- Then 12 张表 `pet/post/post_comment/post_like/follow/channel_subscription/walk_invitation/walk_signup/walk_message/report/block/notification` 全部存在，关键唯一索引（如 `post_like(post_id,pet_id)`、`follow(follower,following)`、`walk_signup(invitation_id,pet_id)`）与外键可查询到

### TC-A-01-02：子域分包与共享内核就绪

- Story / AC 或错误码：S01 AC2
- 类型：API
- 展开来源：主成功
- Given social 限界上下文已编译启动
- When 检查 `pet/post/follow/hall/walk/moderation/notification/admin` 八个子域的四层结构，以及 `common.SocialErrorCode`
- Then 工程可启动，错误码常量齐全（10001~70001 与错误码表一致）

### TC-A-01-03：上传合法图片返回可访问 URL

- Story / AC 或错误码：S01 AC3
- 类型：API
- 展开来源：主成功
- Given 已登录用户，一个 ≤2MB 的 jpg（或 png/webp）文件
- When `POST /api/social/files` 上传
- Then 返回 `{code:0, data:{url}}`，url 形如 `/uploads/{yyyyMM}/{uuid}.{ext}`，随后 `GET` 该 url 可回读同一图片

### TC-A-01-04：上传非图片 / 超大图片被拦截

- Story / AC 或错误码：S01 AC3 + 错误码 20002/20003
- 类型：API
- 展开来源：等价类 / 边界
- Given 已登录用户
- When 上传非 jpg/png/webp 文件（如 .gif）；或上传 >2MB 的图片
- Then 分别返回 `{code:20002}`（图片格式）与 `{code:20003}`（图片过大）

### TC-A-01-05：未登录访问需登录接口被拒

- Story / AC 或错误码：错误码 40101（全局身份码，未登录）
- 类型：API
- 展开来源：权限/归属
- Given 未携带 `Authorization: Bearer` 的请求
- When 调用任一需登录接口（如 `POST /api/posts`、`GET /api/walks`、`GET /api/feed/recommend`）
- Then 返回 HTTP 401 与 `{code:40101}`（全局身份码，未登录），不返回业务数据

### TC-A-01-06：统一响应信封与稳定错误码

- Story / AC 或错误码：S01 AC4
- 类型：API
- 展开来源：主成功 / 等价类
- Given 一个成功请求与一个业务失败请求
- When 分别调用成功接口与失败接口（如缺必填建档）
- Then 成功返回 `{code:0, message, data}`；失败返回 `{code:<稳定错误码>, message, data:null}`，code 与错误码表一致、不落 50000 兜底

## 功能用例

### TC-F-01-01：登录后首页为宠物大厅，侧栏三入口与管理员分组可见

- Story / AC：S01 前端范围（布局/路由/权限）
- 类型：功能
- 展开来源：主成功 / 等价类（管理员）
- 自动化：可 Playwright
- Given 一个管理员账号登录
- When 进入应用首页
- Then 落在 `/hall` 宠物大厅；侧栏含「宠物大厅 / 约遛 / 我的」三入口，且「管理员专属」分组含「后台管理」与「系统配置」

### TC-F-01-02：普通用户看不到管理员分组、越权后台落 403

- Story / AC：S01 前端范围（路由/权限）+ 错误码 70001
- 类型：功能
- 展开来源：权限/归属
- 自动化：可 Playwright
- Given 一个普通用户账号登录
- When 查看侧栏；或直接访问 `/admin/pets`
- Then 侧栏无「管理员专属」分组；直接访问后台路由落到 403/无访问权限提示

### TC-F-01-03：当前宠物切换器持久化

- Story / AC：S01 前端范围（当前宠物上下文）
- 类型：功能
- 展开来源：主成功 / 边界（清除）
- 自动化：可 Playwright
- Given 登录用户已选择某只当前宠物
- When 刷新页面；或清除当前宠物
- Then 刷新后仍保持该当前宠物（localStorage 恢复）；清除后回到无当前宠物态

## 自检

- 展开表每行：适用维度均有用例号；N/A 项已写原因（结构/无状态机命题标 N/A）
- 每条用例可追溯到 S01 AC 或错误码 40101/20002/20003/70001；一条一个可观察结果
- 不测实现细节（不断言包内类名/SQL 文本，只断言表与索引可查询）
- 功能用例均标注自动化可行性（可 Playwright）
