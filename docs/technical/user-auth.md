# 账号与权限体系 · 技术要点

> 同步自 `features/20261226/feature_user-auth/technical/technical-design.md`，2026-12-27。

## 服务仓

- 后端 `fu-pets-backend`：Spring Boot 4.2.1 / Java 21 / MySQL 8.4，六边形架构，限界上下文 `com.fu.pets.identity`
- 前端 `fu-pets-community`：Vue 3 + TS + Vite + Element Plus

## 数据模型

7 张表：`user_account` / `role` / `permission` / `user_role` / `role_permission` / `refresh_token` / `region`

## 鉴权

- access = JWT（HS256，约 30 分钟，claim 只放身份）；refresh = 不透明串（DB 存 SHA-256 哈希，约 7 天，支持轮换 / 撤销）
- 每请求实时读用户状态 + 聚合权限点写入 SecurityContext（禁用即时踢下线、改权限下次请求生效）
- JWT secret 用环境变量注入（dev/test 有默认值）

## 统一响应

- `{code, message, data}`，成功 `code=0`；`ResponseBodyAdvice` + `@RestControllerAdvice`
- 错误码表见 `features/20261226/feature_user-auth/technical/technical-design.md`

## 关键决策（ADR 候选）

1. 统一响应信封 `{code,message,data}`
2. access 用 JWT + refresh 用不透明 DB 串（可撤销）
3. 每请求读 DB 校验状态与权限（不加黑名单 / 不加缓存）
4. 主色全局统一为百度蓝 `#4E6EF2`（覆盖 Element Plus 主色）
5. `role.system` 列改名 `is_system`（规避 MySQL 保留字）

## 坑

- `system` 是 MySQL 保留字；反引号方案在 H2(MODE=MySQL) 上仍报 500，最终改为列名 `is_system`
- 测试用 H2（MODE=MySQL），真实 MySQL 用 `docker compose up -d mysql`
- Spring Boot 4.2 默认 Jackson 3，无 Jackson 2 `ObjectMapper` bean（信封 401/403 需手写 JSON）
