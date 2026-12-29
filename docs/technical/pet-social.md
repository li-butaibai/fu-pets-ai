# 宠物社交 · 技术要点

> 同步自 `features/20261226/feature_pet-social/technical/technical-design.md`，2026-12-29。

## 服务仓

- 后端 `fu-pets-backend`：Spring Boot 4.2 / Java 21 / MySQL 8.4，限界上下文根包 `com.fu.pets.social`。
- 前端 `fu-pets-community`：Vue 3 + TS + Vite + Element Plus。

## 架构（layer-first + presentation）

根包 `com.fu.pets.social` 下按层切分，层内按 module 分包：

```
social
├── presentation/   # controller + dto(request,response) + mapper（domain→DTO）
├── application/    # 按 module：service + port.in/out
├── domain/         # 按 module：聚合/实体/领域服务
├── infrastructure/ # 按 module：JPA + 未来外部 HTTP/Feign 客户端、MQ producer
├── common/         # 枚举/错误码/上传
├── identity/       # 账号鉴权（user-auth，独立上下文）
└── config/ file/
```

约束：domain 不依赖 presentation/infrastructure/Spring/JPA；跨模块只走 application port；由 ArchUnit 断言。详见 `docs/project-standards/architecture.md`。

## 数据模型

Flyway V1~V10。社交 12 表：`pet / post / post_comment / post_like / follow / channel_subscription / walk_invitation / walk_signup / walk_message / walk_checkin / report / block / notification` + 品种主数据 `breed`（162 条）。`pet` 存 `birthday DATE`（替代 age）。

## 关键决策

1. layer-first + presentation 分层（feature-first → layer-first）。
2. 根包收敛为 `com.fu.pets.social`。
3. 推荐规则打分（兴趣分+新鲜度+热度分），读取时计算，不做 ML；多样性应用层重排。
4. 约遛过期/爽约定时任务推进（每分钟）；签到窗口 ±1h。
5. 站内通知同事务同步写；举报封禁复用 identity 禁用。
6. 图片本地磁盘 + DB 存 URL（`/uploads/{yyyyMM}/{uuid}.{ext}`），抽象 StorageClient。
7. 统一响应 `{code, message, data}`；错误码 1xxxx~7xxxx（约遛段 50001~50009）。

## 错误码（节选）

| 码 | 含义 |
|---|---|
| 10001/10002/10003/10004 | 未登录/无权限/不存在/参数错误 |
| 20001~20007 | 宠物（必填/图片/超长/删除当前） |
| 30001~30003 | 动态/评论（无内容/照片超限/评论超长） |
| 40001 | 被拉黑不可互动 |
| 50001~50009 | 约遛（非狗/上限/满额/窗口外/状态非法/权限/缺必填/时间必须在未来） |
| 60001/60002 | 举报/拉黑 |
| 70001 | 非管理员进后台 |
