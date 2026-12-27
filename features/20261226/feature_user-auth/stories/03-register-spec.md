# Spec：自助注册

- Story：`03-register.md`
- 技术方案：`../technical/technical-design.md`

## 实现范围

**后端**（在 `repo/fu-pets-backend` 的 worktree 续做，沿用 01/02 六边形结构，不改表结构）：

- **领域**：`UsernameConflictException`（→40901）、`RegistrationValidationException`（→40001，省市区 code 不存在）。
- **应用端口 in**：`RegisterUseCase`（`register(RegisterCommand)`）、`RegionQuery`（`listByParentCode`，级联读模型）。
- **应用服务**：`RegisterService`（唯一性校验 + 省市区存在校验 + BCrypt + 建 ENABLED 用户 + 绑定预置 `user` 角色）、`RegionQueryService`。
- **应用 DTO**：`RegisterCommand`（username/password/nickname/provinceCode/cityCode/districtCode）。
- **端口 out**：`UserRepository` 增加 `save(User)`；新增 `RoleRepository`（`findByCode`）、`RegionRepository`（`existsByCode`、`findByParentCode`）。
- **适配器 out/persistence**：`UserJpaRepository`/`UserPersistenceAdapter` 增补 `save` + 原生 `INSERT user_role`；`RoleJpaRepository` 增补 `findByCode`、新增 `RolePersistenceAdapter`；`RegionJpaRepository` 增补 finder、新增 `RegionPersistenceAdapter`。
- **适配器 in/web**：`AuthController` 增 `POST /api/auth/register`；`RegisterRequest`（bean 校验非空/密码格式）；新增 `RegionController`（`GET /api/regions?parentCode=`）与 `RegionResponse`。
- **安全**：`SecurityConfig` 把 `/api/auth/register` 加回公共（`/api/regions/**` 01 已公开，保持不变）。
- **异常归位**：`ApiExceptionHandler` 增 `UsernameConflictException→40901`、`RegistrationValidationException→40001`。

**前端**（在 `repo/fu-pets-community` 的 worktree 续做）：

- `src/api/types/region.ts`：`RegionVO { code, name }`。
- `src/api/region.ts`：`regionApi.list(parentCode?)`（资源按文件封装）。
- `src/api/auth.ts`：`register(payload)`；`src/api/types/auth.ts` 增 `RegisterPayload`。
- `src/utils/validate.ts`：`registerSchema`（用户名非空、密码 ≥8 含字母数字、昵称非空、省/市/区必填）。
- `src/views/auth/RegisterView.vue`：用户名/密码/昵称 + 省市区三级级联（逐级调 `/api/regions?parentCode=`），成功提示可回登录，失败提示「用户名已被占用」/校验错误。
- `src/router/routes.ts`：`/register` 路由；`LoginView` 加「注册」入口。
- i18n（zh-CN / en-US）：注册相关文案。
- 复用现有 HTTP 层（`request()`、Bearer、401 刷新、统一解包）与主色 `#4E6EF2`（02 已统一，不改）。

## 架构约束

- 六边形：领域不依赖 Web/ORM/适配器；`adapter → application → domain`；ArchUnit 继续锁定。
- 注册不自动登录（不签发 token）。
- 省市区校验「code 存在即可」，不强制层级归属（AC/技术方案已定）。
- 用户名创建后不可改；唯一性靠 `uk_user_account_username` + 预查。
- 密码 BCrypt（`PasswordEncoder` 复用 SecurityConfig 的 bean）。
- 信封沿用：成功 `{code:0}`，异常 `@RestControllerAdvice` 归位（40001/40901）。

## 自动化测试

| 编号 | 对应验收 | 层级 | 测什么 |
|---|---|---|---|
| T1 | AC1 | 集成 | 合法注册（未占用用户名 + 合规密码 + 存在省市区）→ 200 `{code:0}`，库中 ENABLED 用户 + user_role 绑定 `user` 角色，密码为 BCrypt |
| T2 | AC2 | 集成 | 已占用用户名（`admin`）→ 409 `code:40901`「用户名已被占用」 |
| T3 | AC3 | 集成 | 密码不合规（<8 / 无字母 / 无数字）→ 400 `code:40001` |
| T4 | AC3 | 集成 | 省市区 code 不存在 → 400 `code:40001`；昵称/省市区为空 → 400 `code:40001` |
| T5 | AC4 | 集成 | `GET /api/regions`（无参）→ 34 省级；`?parentCode=440000` → 深圳等市级；`?parentCode=440300` → 南山区等区级；未知 parentCode → 空数组；公开无需 token |
| T6 | 安全约束 | 集成 | 无 token `GET /api/regions` 与 `POST /api/auth/register` 均可访问（公开） |
| T7 | AC3 | 单元 | 前端 `registerSchema`：密码 <8 / 纯字母 / 纯数字拒绝，缺省市区拒绝 |

前端注册页/级联走人工验收（AC4），`pnpm test:unit` 保证新增 schema 单测与既有单测绿。

## 断点

无。已定（写入 Story 决策记录）：
- 省市区「code 存在即可」→ 用 `region` 表 `existsByCode` 逐 code 校验，不校验三级层级归属。
- 密码格式/非空校验走 bean validation（`@NotBlank`/`@Pattern`）→ 40001；省市区「存在性」走服务层 `RegistrationValidationException` → 40001。
- `/api/regions` 返回 `{code,name}`（级联只需 code+name）；`parentCode` 未知时返回空数组（幂等、非破坏）。
- 注册成功返回 `{code:0,data:null}`（不返回用户详情、不签发 token）。
- 预置 `user` 角色缺失（种子缺失）按 50000 处理（数据完整性异常，非业务输入）。
