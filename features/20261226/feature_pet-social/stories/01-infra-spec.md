# Spec：社交基础设施与数据模型

- Story：`stories/01-infra.md`
- 技术方案：`technical/technical-design.md`

## 实现范围

只改服务仓 `repo/fu-pets-backend`（本 Story 无前端改动），在 `com.fu.pets.social` 限界上下文搭骨架：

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
