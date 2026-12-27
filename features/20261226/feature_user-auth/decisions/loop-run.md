# loop-run 进度

- feature：20261226/feature_user-auth
- 范围：全部已批准（01–07）
- 状态：已完成
- 当前：
- 更新时间：2026-12-26

## 队列

按依赖顺序。状态用：待做、进行中、已实现、跳过、已停止。

| 顺序 | Story | 状态 | 分支 | 说明 |
|---|---|---|---|---|
| 1 | 01-foundation | 已实现 | feature/20261226/user-auth | 后端已推送，./mvnw test 8 绿 |
| 2 | 02-login-auth | 已实现 | feature/20261226/user-auth | 依赖 01 |
| 3 | 03-register | 已实现 | feature/20261226/user-auth | 依赖 01 |
| 4 | 04-user-mgmt | 已实现 | feature/20261226/user-auth | 后端 31 绿、前端 14 绿 + typecheck 绿 |
| 5 | 05-permission-mgmt | 已实现 | feature/20261226/user-auth | 后端 37 绿、前端 14 绿 + typecheck 绿 |
| 6 | 06-role-mgmt | 已实现 | feature/20261226/user-auth | 后端 45 绿、前端 21 绿 + typecheck/lint 绿，两仓已推送 |
| 7 | 07-avatar-email-phone | 已实现 | feature/20261226/user-auth | 后端 52 绿、前端 24 绿 + typecheck/lint 绿 |

## 记录

- 01-foundation：实现并推送（后端）；测试用 H2（非 Docker MySQL）；region 种子 3350 行、3 个直筒子市跳过自引用区县；信封 401/403 手写 JSON（Spring Boot 4.2 默认 Jackson 3）。决定者：AI。
- 02-login-auth：实现（后端+前端）；后端 15 测试绿、前端 8 单测绿 + typecheck/lint/stylelint 绿；主色全局 #4E6EF2、MSW dev 默认关；测试用 json-path（Jackson 3 无 ObjectMapper bean）。决定者：AI。
- 03-register：实现（后端+前端）；后端 21 测试绿（新增 RegisterApiTest 6）、前端 14 单测绿 + typecheck/lint/stylelint 绿；H2 test URL 加 `MODE=MySQL` 对齐生产自增语义（显式 seed id 会推进序列）；注册不自动登录、省市区 code 存在即可、`/api/auth/register` 加回公开。决定者：AI。
- 04-user-mgmt：实现（后端+前端）；后端 31 测试绿（新增 UserManageApiTest 10）、前端 14 单测绿 + typecheck 绿；只读 GET /api/roles 提前实现（属 05 的完整版）；admin 保护仅针对内置 username=admin（不做「至少保留一个管理员」）；PUT 允许携带可选 username、仅当与现值不同才 40908。决定者：AI。
- 05-permission-mgmt：实现（后端+前端）；后端 37 测试绿（新增 PermissionManageApiTest 6）、前端 14 单测绿 + typecheck 绿；code 格式 `^[a-z0-9]+:[a-z0-9]+$`；PUT 仅收 name（code 结构不可改）；删除引用用原生 SQL 数 role_permission；测试自清理避免破坏共享 H2 行数断言。决定者：AI。
- 06-role-mgmt：实现（后端+前端）；后端 45 测试绿（新增 RoleManageApiTest 8，含 AC6 改权限下次请求立即生效）、前端 21 单测绿 + typecheck/lint 绿；`/api/roles/**` 全量收紧到 `role:manage`、GET 返回 `permissionIds`、删除前清 `role_permission` 再删角色；前端按原型落地「系统配置 > 权限管理 > 角色管理/权限点管理」三级导航（内容区横向标签），复用 05 权限点字典作勾选源。决定者：AI。
- 07-avatar-email-phone：实现（后端+前端）；后端 52 测试绿（新增 FileUploadApiTest 2 + Register/UserManage 各扩 2）、前端 24 单测绿 + typecheck/lint 绿。需求口径修正按协调方执行：手机号必填唯一、邮箱可选（填了才校验格式+唯一，空白归一化为 null）、头像必传但可上传或选前端默认小狗头像（`/default-avatar.svg`）、图片按 magic bytes 判定 jpg/png/webp 拒绝改扩展名伪装、唯一性含软删用户（findByEmail/findByPhone 不过滤 status）。唯一性走应用层查重，不加 DB 唯一/非空约束（保留 avatar/phone/email 可空，避免动种子 admin 的 NULL）。决定者：AI。
