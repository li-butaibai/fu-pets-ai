# Spec：头像必传 + 邮箱手机号校验

- Story：`stories/07-avatar-email-phone.md`
- 技术方案：`technical/technical-design.md`

## 实现范围

- `repo/fu-pets-backend`：
  - 新增图片上传：`com.fu.pets.file`（`FileController`（`POST /api/files`）、`FileStorageService`（本地磁盘，目录 `app.upload.dir`，默认 `uploads/`）、`StoredFile`、`InvalidFileException`）；`WebConfig` 把 `GET /uploads/**` 映射到本地目录。
  - 文件安全校验：按真实内容（magic bytes）判定 jpg/png/webp，拒绝改扩展名的伪装文件；≤2MB。
  - `com.fu.pets.identity`：
    - web 入站：`RegisterRequest`/`CreateUserRequest`/`UpdateUserRequest` 增加 `avatar`/`phone`（`@NotBlank` + 手机号 `@Pattern` 11 位）、`email`（可选，`@Pattern` 允许空或合法邮箱）；`AuthController.register` 传新增字段。
    - application：`RegisterCommand` 增加 `avatar`/`phone`/`email`；`RegisterService`/`UserManageService` 校验 avatar 非空 + 手机号/邮箱唯一（冲突 40909/40910，含软删用户）；邮箱空白归一化为 null、填了才查重。
    - domain：新增 `EmailConflictException`(40909)、`PhoneConflictException`(40910)。
    - persistence：`UserRepository`/`UserJpaRepository` 增加 `findByEmail`/`findByPhone`。
    - `ApiErrorCode`/`ApiExceptionHandler`：新增 40909/40910、`InvalidFileException`→40001、`MaxUploadSizeExceededException`→40001。
    - `SecurityConfig`：公开 `POST /api/files` 与 `GET /uploads/**`。
  - `application.yml`：`app.upload.dir`、`spring.servlet.multipart`（≤2MB）。
- `repo/fu-pets-community`：
  - `api/file.ts` + `types/file.ts`（`POST /api/files` 上传，返回 `{url}`）。
  - 默认头像：`public/default-avatar.svg` + `constants` 里 `DEFAULT_AVATAR_URL`，表单提供「使用默认头像」选项（选默认无需上传）。
  - `utils/validate.ts`：`registerSchema`/`userCreateSchema`/`userUpdateSchema` 增加 avatar/phone 必填与格式、email 可选格式。
  - `api/types/auth.ts`（`RegisterPayload`）、`api/types/user.ts`（`CreateUserPayload`/`UpdateUserPayload`）avatar/phone 必填、email 可选。
  - `views/auth/RegisterView.vue`、`views/users/UsersView.vue`：头像用 `el-upload`（先调 `/api/files` 拿 URL 再提交）+ 默认头像选项，邮箱/手机号输入。
  - `vite.config.ts`：`/uploads` 代理到后端；`mocks/handlers.ts` 增 `/api/files` mock。
  - `locales/zh-CN.ts`/`en-US.ts` 增头像上传文案。

## 架构约束

- 六边形：文件上传为纯入站适配器 + 无领域逻辑的应用服务，放独立 `com.fu.pets.file`，不碰 identity 领域；ArchUnit 只锁领域不依赖 Web/ORM/适配器，新增代码不违规。
- 统一信封：`POST /api/files` 返回 `StoredFile` 由 `ApiResponseAdvice` 包成 `{code:0,data:{url}}`；非法文件走 `InvalidFileException`→40001。
- 手机号必填唯一、邮箱可选唯一，用应用层查重（`findByEmail`/`findByPhone`），冲突归位 40909/40910；查重不按 status 过滤，软删用户仍占用；不改 V1~V3，不加 DB 唯一/非空约束（保留 `user_account.avatar/phone/email` 可空，避免破坏种子 admin 的 NULL 值）。
- 权限：`POST /api/files` 公开（注册前即可传头像）；`GET /uploads/**` 公开静态访问。

## 自动化测试

| 编号 | 对应验收 | 层级 | 测什么 |
|---|---|---|---|
| T1 | AC1 | 集成（后端 MockMvc） | `POST /api/files` 上传 png → code 0、data.url 以 `/uploads/` 开头、文件落盘 |
| T2 | AC2 | 集成 | `GET /uploads/{name}` 返回图片内容 200 |
| T3 | AC1 失败分支 | 集成 | 按 magic bytes 判定类型；伪装文件（文本改名 png）/ >2MB → 400 40001 |
| T4 | AC3 | 集成 | 注册缺头像/手机号、邮箱格式错、手机号非 11 位 → 400 40001；邮箱可空 |
| T5 | AC4 | 集成 | 注册/新建用户邮箱或手机号被占用 → 409 40909/40910 |
| T6 | AC6 | 集成 | 用户管理新建/编辑校验头像非空、手机号/邮箱格式与唯一一致 |
| T7 | AC5/AC6 | 前端 | `pnpm test:unit` + `pnpm typecheck` 绿；schema 校验 avatar/phone/email |

## 断点

无（决策已在 loop-run 记录）：头像本地磁盘 `uploads/`（`app.upload.dir` 可配置）；手机号 11 位必填唯一、邮箱可选（填了才校验格式+唯一）；唯一性含软删用户；头像必传但可上传或选系统默认小狗头像；文件按 magic bytes 判定类型；图片 jpg/png/webp ≤2MB。
