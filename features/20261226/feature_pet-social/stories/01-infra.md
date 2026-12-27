---
status: approved
type: tech-story
---

# 社交基础设施与数据模型

- 类型：tech-story
- 状态：approved
- 业务设计：`business/pet-social.md`
- 技术方案：`technical/technical-design.md`

## 业务上下文

宠物社交的 8 个功能都要落在一个新的 `social` 限界上下文上。本 Story 搭好骨架：数据库迁移、六边形分包、图片上传通用组件、错误码接入，供后续业务 Story 使用。

## 故事

作为 开发，我想要 建立 social 限界上下文骨架、数据库迁移与图片上传通用组件，以便 后续业务 Story 能在统一基础上开发、不重复搭地基。

## 验收标准

### AC1：数据库迁移

- Given 空数据库
- When 执行 Flyway `V4__init_social.sql`
- Then 创建 12 张表（pet/post/post_comment/post_like/follow/channel_subscription/walk_invitation/walk_signup/walk_message/report/block/notification）及必要索引与外键

### AC2：六边形骨架与子域分包

- Given social 限界上下文
- When 按 `pet/post/follow/hall/walk/moderation/notification/admin` 子域建包，每个子域含 `adapter.in / application / domain / adapter.out` 四层空结构
- Then 工程可编译启动，`common` 包含枚举与错误码常量

### AC3：图片上传通用组件

- Given 一个上传请求
- When 上传 jpg/png/webp 且 ≤2MB 的图片
- Then 返回可访问的 URL（形如 `/uploads/{yyyyMM}/{uuid}.{ext}`）；非图片格式返回 20002，>2MB 返回 20003

### AC4：错误码与统一响应接入

- Given 一个业务失败
- When 抛出对应错误
- Then 响应体为 `{code, message, data}`，code 为稳定错误码（见技术方案错误码表）

## 依赖

- 依赖：无
- 解耦约定：无

## 技术约束

- 复用 identity 的统一响应信封与鉴权；错误码常量集中在 `common`；表结构见技术方案「持久化模型」。
- 预置权限点种子：`hall:read` / `walk:read` / `me:read` 给「普通用户」，`admin:pet:read` / `admin:walk:read` 给「管理员」。

## 决策记录

| 选择 | 谁做的 | 理由 |
|---|---|---|
| 不改 identity 已合入的 `com.fu.pets.file` 头像上传与 `ApiErrorCode`，社交独立建 `com.fu.pets.social.common.SocialErrorCode`（10001~70001）与上传组件 | AI | user-auth 已批准的 URL `/uploads/{uuid}.{ext}` 与错误码 40001 是既有验收，社交要求的 `/uploads/{yyyyMM}/{uuid}.{ext}` 与 20002/20003 与之不同；改动会破坏既有行为与用例 |
| 上传端点定为 `POST /api/social/files`，走默认 JWT 鉴权 | AI | 与 identity 公开的 `/api/files` 区分，且社交上传发生在登录态（宠物/动态），复用 identity 鉴权 |
| `SocialException` 映射并入 identity 全局 `ApiExceptionHandler`，不新建独立 `@RestControllerAdvice` | AI | 独立 advice 会被 `ApiExceptionHandler` 的 `RuntimeException` 兜底按 advice 顺序先匹配、遮蔽更具体的 social 异常（实测返回 50000） |
| 全局 multipart 容器上限 2MB→10MB（请求 20MB） | AI | 使服务层各自的 2MB 校验与错误码（identity 40001 / social 20003）真正生效；identity 可观察行为不变（仍 >2MB → 40001） |
| `notification.read` 列命名为 `is_read` | AI | 规避 MySQL 保留字，与 user-auth 的 `system → is_system` 同一做法 |
| 更新既有 `IdentityFoundationTest`（permission 5→10）与 `RoleManageApiTest`（admin permissionIds 5→10）断言 | AI | V5 给 admin 新增 5 个社交权限点是已批准技术约束，既有「总数」断言随事实演进，非削弱用例 |
| 上传组件内图片魔数检测与 identity `FileStorageService` 少量重复 | AI | 抽共享工具会改动 identity；本 Story 不处理，后续可合并 |
| E2E 通过 MockMvc + H2 test profile 执行 | AI | 本仓 README 的 `./mvnw test` 即此方式（H2、无需 Docker），与既有全部用例一致；未额外起 MySQL 做 live 冒烟 |

## 自检

INVEST / DoR 均通过：独立（无依赖）、可测（Given/When/Then）、可估、足够小、指向技术方案。
