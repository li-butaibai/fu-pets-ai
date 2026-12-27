# Spec：登录鉴权

- Story：`02-login-auth.md`
- 技术方案：`../technical/technical-design.md`

## 实现范围

**后端**（在 `repo/fu-pets-backend` 的 worktree 续做，沿用 01 的六边形结构，不改表结构）：

- **领域**：`InvalidRefreshTokenException`、`UnauthorizedException`（业务错误用领域异常表达）。
- **应用端口 in**：`AuthUseCase`（login / refresh / logout）、`UserProfileQuery`（profile 读模型）。
- **应用服务**：`AuthService`（凭据校验 + 状态检查 + 双 token 签发/轮换/撤销）、`UserProfileQueryService`（聚合昵称/头像/角色 code/权限 code）。
- **应用 DTO**：`TokenPair`、`UserProfile`。
- **端口 out**：`UserRepository` 增加 `findByUsername` / `findRoleCodesByUserId`；新增 `RefreshTokenRepository`。
- **适配器 out/persistence**：`UserJpaRepository`/`UserPersistenceAdapter` 增补方法；新增 `RefreshTokenPersistenceAdapter`（SHA-256 哈希存取）。
- **适配器 in/web**：`AuthController`（`/api/auth/login|refresh|logout|profile`）、`LoginRequest`、`RefreshRequest`。
- **安全**：`SecurityConfig` 把 `/api/auth/**` 从整段放行收窄为仅 login/refresh 公共，profile/logout 走 `anyRequest().authenticated()`。
- **异常归位**：`ApiExceptionHandler` 增加 `InvalidRefreshTokenException→40102`、`UnauthorizedException→40101`。

**前端**（在 `repo/fu-pets-community` 新建 worktree）：

- `src/api/auth.ts`：`logout` 补传 `refreshToken` 请求体；`auth.ts` 的 login/profile 已走真实后端 `request()`。
- `src/stores/auth.ts`：logout 先同步清本地 token，再后台 best-effort 撤销后端 refresh（不阻塞、不弹错）。
- `src/views/auth/LoginView.vue`：失败时显示后端返回的「用户名或密码错误」（或后端 message）。
- 主色：`main.css` 用 `html:root` 覆盖 Element Plus 主色变量为 `#4E6EF2` 及其 9 级衍生色；`variables.scss` 的 `$app-primary` 同步改。
- MSW：`.env.development` / `.env.example` 默认 `VITE_USE_MOCK=false`；`handlers.ts` 的 `/auth/*` mock 与后端契约对齐（错误码 40002、profile 权限点、logout）。

## 架构约束

- 六边形：领域不依赖 Web/ORM/适配器；`adapter → application → domain` 依赖方向，ArchUnit 继续锁定。
- access=jjwt HS256（30min，claim 只放身份）；refresh=256 位不透明串，DB 存 SHA-256 哈希，7 天，轮换/撤销。
- 登录失败返回 400（40002/40003），不触发前端 401 刷新；refresh 失效返回 40102。
- 信封沿用 01：成功 `{code:0,message:"ok",data}`，异常 `@RestControllerAdvice` 归位。

## 自动化测试

| 编号 | 对应验收 | 层级 | 测什么 |
|---|---|---|---|
| T1 | AC1 | 集成 | admin/123456 登录 → 200 `{code:0, data.accessToken, data.refreshToken}`，且 refresh_token 表落库 |
| T2 | AC2 | 集成 | 密码错误 → 400 `code:40002`「用户名或密码错误」 |
| T3 | AC3 | 集成 | 禁用账号 → 400 `code:40003`「账号已被禁用」 |
| T4 | AC4 | 集成 | refresh 轮换：新双 token 可用，旧 refresh 再刷新 → 401 `code:40102` |
| T5 | AC5 | 集成 | logout 后该 refresh 再刷新 → 401 `code:40102` |
| T6 | AC6 | 集成 | profile → `{id,username,nickname,avatar,roles[],permissions[]}`，权限点为经角色聚合的 code |
| T7 | 安全约束 | 集成 | 无 token 访问 profile/logout → 401 `code:40101` |

前端功能测试本 Story 不涉及（`pnpm test:unit` 保证既有单测绿；登录页/主色走人工验收 AC7）。

## 断点

无。已定：40002/40003 复用 01 已映射的 Spring `BadCredentialsException`/`DisabledException`；`/api/auth/**` 收窄为 login/refresh 公共；logout 对未知/已撤销 refresh 幂等成功；前端 refresh 保留在 `src/utils/http/refresh.ts`（裸 axios 避免 401 递归），不在 `auth.ts` 重复封装。
