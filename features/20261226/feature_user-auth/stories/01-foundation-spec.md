# Spec：账号与权限地基

- Story：`01-foundation.md`
- 技术方案：`../technical/technical-design.md`

## 实现范围

只改后端 `repo/fu-pets-backend`（在 worktree 里）：

- **数据层**：Flyway 迁移 `V2__init_identity.sql`（7 张表 + 索引）、`V3__seed_identity.sql`（权限点/角色/角色权限/admin 账号/全量国标省市区）。
- **领域**：`com.fu.pets.identity` 限界上下文 —— `User`（聚合根）、`Role`、`Permission`、`Region`、`RefreshToken`、`UserStatus` 枚举，及端口定义。
- **应用**：鉴权端口（签发/校验 token、聚合状态与权限）、身份查询端口。
- **适配器 in/web**：统一信封 `ApiResponse` + `ResponseBodyAdvice`（成功）+ `@RestControllerAdvice`（异常）。
- **适配器 out/persistence**：JPA 实体与仓库。
- **安全**：`JwtService`（jjwt HS256）、`JwtAuthenticationFilter`（每请求实时读用户状态与权限）、`SecurityConfig`（受保护端点鉴权、放行 `/api/auth/**`、`/api/regions/**`、actuator、swagger）。
- **测试**：ArchUnit 架构测试 + 集成测试（H2/MySQL 见下）。

前端本 Story 不改。

## 架构约束

- 六边形：领域不依赖 Web/ORM/适配器；`adapter → application → domain` 依赖方向。
- ArchUnit 锁「`identity.domain` 不依赖 `springframework`、`jakarta.persistence`、`adapter`」。
- 命令/查询分离：写走 `User` 聚合，读（profile/权限聚合）走查询端口。
- 密码 BCrypt（强度 10）；access=jjwt HS256、refresh=不透明串存 SHA-256 哈希。
- 信封成功 `code=0`，异常走 `@RestControllerAdvice` 映射（按技术方案错误码表）。

## 自动化测试

| 编号 | 对应验收 | 层级 | 测什么 |
|---|---|---|---|
| T1 | AC1 | 集成 | Flyway 迁移后 7 张表及唯一索引存在 |
| T2 | AC2 | 集成 | 种子：admin 账号、admin/user 预置角色、5 个权限点、省市区数据非空 |
| T3 | AC3 | 集成 | 成功端点返回 `{code:0,message,data}` |
| T4 | AC4 | 集成 | 业务异常返回 `{code≠0,message,data:null}` 且 HTTP 正确 |
| T5 | AC5 | 集成 | 无 Bearer token 访问受保护端点 → 401 + `code:40101` |
| T6 | AC6 | 集成 | 有效 token + 用户有权限 → SecurityContext authorities 含权限点 code |
| T7 | layers.md | 单元 | ArchUnit：领域不依赖 Web/ORM/适配器 |

功能测试（前端）本 Story 不涉及。

## 断点

无（已确认：省市区数据用 xlsx 全量国标、信封连同 Todo 一起改、MySQL 用 Docker 启动）。
