# Spec：社交基础设施与数据模型

- Story：`stories/01-infra.md`
- 技术方案：`technical/technical-design.md`

## 实现范围

后端（已在 feature/20261226/pet-social 实现并推送，见下）在 `com.fu.pets.social` 限界上下文搭骨架；前端补全轮只改 `repo/fu-pets-community`，见「前端范围」一节：

（后端）只改服务仓 `repo/fu-pets-backend`，在 `com.fu.pets.social` 限界上下文搭骨架：

- 数据库迁移 `V4__init_social.sql`：12 张表及必要索引与外键；`V5__seed_social.sql`：预置 5 个社交权限点并挂到既有角色。
- 子域分包：`pet / post / follow / hall / walk / moderation / notification / admin` 八个子域，各含 `adapter.in / application / domain / adapter.out` 四层空结构（用 `package-info.java` 占位，保证 git 可追踪）。
- 共享内核 `common`：`SocialErrorCode`（技术方案错误码表全部常量）、`SocialException`、图片上传通用组件（`StorageClient` 端口 + 本地磁盘实现 + `ImageUploadService` + REST 入口）；`SocialException` 的映射并入 identity 全局 `ApiExceptionHandler`（避免与它的 `RuntimeException` 兜底在多个 advice 间的匹配顺序冲突）。
- 复用 identity 的统一响应信封（`ApiResponse` + 全局 `ApiResponseAdvice`）与 JWT 鉴权，不新增鉴权机制。

## 架构约束

- 遵守 `architecture.md` / `layers.md`：领域层不依赖 Web、ORM 与适配器；本 Story 子域 domain 层为空，`common` 的枚举 / 错误码 / 上传组件不落在 `..domain..`，既有 `HexagonalArchitectureTest` 继续生效。
- 子域间只通过 application 端口交互；`common` 只放枚举 / 错误码 / 通用校验与通用组件，不放业务逻辑。
- 不修改 identity 已合入的 `com.fu.pets.file`（用户头像上传）与 `ApiErrorCode`（其错误码 40001 等为 user-auth 已批准行为）；社交错误码（10001~70001）独立集中在 `com.fu.pets.social.common.SocialErrorCode`。

## 自动化测试

开发业务代码之前先生成这些用例，落到 `repo/fu-pets-backend`，开发完成后验证。

| 编号 | 对应验收 | 层级 | 测什么 | 落点 |
|---|---|---|---|---|
| T1 | AC1 | UT | Flyway 建出 12 张表 + 关键唯一索引 / 外键 | `src/test/java/com/fu/pets/social/SocialFoundationTest.java` |
| T2 | AC2 | UT | 8 子域 × 4 层包结构齐全、`common` 含 `SocialErrorCode` | `src/test/java/com/fu/pets/social/SocialStructureTest.java` |
| T3 | 技术约束（权限种子） | UT | 5 个新权限点存在，普通用户挂 3 个、管理员挂全部 | `src/test/java/com/fu/pets/social/SocialFoundationTest.java` |
| T4 | AC3 | UT | 上传服务：jpg/png/webp → `/uploads/{yyyyMM}/{uuid}.{ext}`；非图片 → 20002；>2MB → 20003 | `src/test/java/com/fu/pets/social/ImageUploadServiceTest.java` |
| T5 | AC3 | E2E | `POST /api/social/files` 上传 jpg/png/webp 返回可访问 URL，GET 回读一致；伪装文件 → 20002；超大 → 20003 | `src/test/java/com/fu/pets/social/SocialFileUploadApiTest.java` |
| T6 | AC4 | UT | `SocialErrorCode` 与全局 `ApiExceptionHandler` 产出 `{code,message,data}` 信封、code 稳定 | `src/test/java/com/fu/pets/social/SocialErrorCodeTest.java` |

UT 覆盖领域不变量与失败分支；E2E 从 `POST /api/social/files` 入口走到可观察结果（上传 + 回读 + 错误码）。

## 断点

无。来源为 loop-run，涉及的两处取舍（不动 identity 的 file 模块 / 错误码、上传端点路径与鉴权、multipart 容器上限、`notification.read` 规避 MySQL 保留字）均写入 Story 的决策记录，不改已批准验收、不做破坏性操作。

---

# 前端范围（前端补全轮 · loop-run）

- Story：`stories/01-infra.md`
- UI 依据：approved 原型 `prototypes/pet-social.html` + 业务方案「界面操作」
- 服务仓：`repo/fu-pets-community`（从 origin/main = b222e57，已合入 user-auth 前端，新建 feature 分支）

## 实现范围

只改服务仓 `repo/fu-pets-community`，搭宠物社交前端基座：

- 布局 `DefaultLayout`：侧栏从后台侧栏改为宠物社交导航——「宠物大厅 / 约遛 / 我的」三入口 + 「管理员专属」分组下的「后台管理」（新增）与「系统配置」（沿用 user-auth）；顶栏加搜索框 + 通知铃铛 + 发布按钮（参照原型）。
- 路由：新增 pet-social 菜单/路由，映射权限点 `hall:read` / `walk:read` / `me:read` / `admin:pet:read` / `admin:walk:read`，复用现有路由守卫与权限 store；`/hall` 为新首页（移除 dashboard/items，技术方案关键架构决策 #8）。
- api 层：social 各子域 api 模块骨架 `pet / post / follow / hall / walk / moderation / notification / admin`（+ `common` 上传），复用现有 axios http 层（token 刷新 / 统一解包）。
- 当前宠物切换器：Pinia store `currentPet`，localStorage 持久化当前宠物，供后续视图使用。
- 共用卡片组件：动态卡 / 宠物卡 / 约遛卡（参照原型样式，VI 百度蓝 `#4E6EF2`）。

## 架构约束

- 遵守 `architecture.md` / `layers.md` 的 Vue 分层：页面只做布局与路由级组合；组件收属性、发事件，不直接拼接口地址；接口封装按资源调用 API，不承载领域不变量。Vue 不持有服务端业务不变量的最终解释权（以服务端与已批准业务方案为准）。
- 复用现有路由守卫（`guards.ts`）与权限 store（`permission.ts` 的递归过滤 + `checkMeta`），不新造鉴权/权限机制。
- 卡片组件只做展示骨架与交互占位，业务数据契约由后续 Story 对齐后端 VO；不把后端规则复制成前端权威。

## 自动化测试

开发业务代码之前先生成这些用例，落到 `repo/fu-pets-community`，开发完成后验证。

| 编号 | 对应验收 | 层级 | 测什么 | 落点 |
|---|---|---|---|---|
| FT1 | 路由/权限映射 | UT | 权限 store 递归过滤：admin 见 hall/walk/me + 管理员分组（后台管理、系统配置）；普通用户见 hall/walk/me、不见管理员分组；hidden 路由（发布/通知）不进菜单 | `src/stores/__tests__/permission.spec.ts` |
| FT2 | 当前宠物切换器 | UT | currentPet store 持久化：set/clear 写 localStorage，重载恢复，clear 删除 | `src/stores/__tests__/currentPet.spec.ts` |
| FT3 | api 模块骨架 | UT | 各子域 api 函数以正确 url/method 走 http 层（mock `@/utils/http`） | `src/api/social/__tests__/social-api.spec.ts` |
| FT4 | 共用卡片组件 | UT | PostCard/PetCard/WalkCard 渲染 props 并 emit 事件（点赞/评论/关注/打开/报名/详情） | `src/components/business/__tests__/*.spec.ts` |
| FT5 | 布局/路由 | E2E | 登录后首页为宠物大厅；侧栏三入口 + 管理员分组可见；顶栏搜索/铃铛/发布按钮可见 | `e2e/social-base.spec.ts` |
| FT6 | 路由守卫 | E2E | 普通用户（无 admin:*）登录：侧栏无「管理员专属」；直接访问 /admin/pets 落到 403 | `e2e/social-base.spec.ts` |

## 断点

无。来源为 loop-run，断点写成本 Story 决策记录（谁做的写 AI），不改已批准验收、不做破坏性操作。
