# 后端架构规范

本文件定义 fu-pets 后端服务的分层与包结构约定。与 `.workspace/standards/architecture.md`（默认）冲突时，以本文件为准。

## 根包

- 后端服务根包为 `com.fu.pets.social`（本服务即「宠物社交」）。
- 主类放根包（`FuPetsBackendApplication`），组件扫描覆盖根包及以下全部子包。
- 内部各限界上下文（`identity` 账号鉴权、`file` 文件）都收在根包下，不与根包平级。

## 分层（layer-first）

按「层」切分，层内再按 module 分包：

```
com.fu.pets.social
├── presentation/   表现层（接口入口）
├── application/    应用层
├── domain/         领域层
├── infrastructure/ 基础设施层
└── common/         共享内核
```

依赖方向自上而下：`presentation → application → domain`，`infrastructure → domain`（出站适配器实现 domain/application 端口）；`common` 只被依赖。

业务 module：`pet / post / follow / hall / walk / moderation / notification / breed / admin`。

## presentation 层

对外输入接口，内部三分：

```
presentation
├── controller/   # XxxController（按资源）+ 定时任务等入站触发（如 WalkExpiryScheduler）
├── dto/
│   ├── request/  # XxxRequest
│   └── response/ # XxxResponse
└── mapper/       # domain model → DTO 的无状态映射器（XxxMapper）
```

- DTO 只承载出入参，不写业务逻辑。
- domain → DTO 的转换集中在 mapper，不在 controller / DTO 内联。
- DTO → command/draft 方向的 `toCommand()` / `toDraft()` 可留在 DTO 内。

## application 层

按 module 分包，每模块含：

- `service/`：应用服务（用例编排）。
- `port/in`：用例接口，供 presentation 调用。
- `port/out`：出站端口（仓储接口、跨模块端口），供 infrastructure 实现、供其他模块调用。

## domain 层

按 module 分包，含聚合根、实体、值对象、领域服务。不依赖 Web / ORM / 适配器，不跨模块直连持久化。

## infrastructure 层

按 module 分包，实现出站适配器，装三类与外部打交道的能力：

- 数据库访问（JPA 实体 + Repository 实现）。
- 外部服务客户端（HTTP / Feign）。
- 消息队列 producer。

## common 层

共享内核：枚举、错误码、通用校验、图片上传等跨模块共享但无业务语义的代码。

## 依赖与约束

- domain 不依赖 presentation / infrastructure / Spring / JPA。
- 跨模块只走 application 的 port（接口），不跨模块直连对方的持久化。
- common 只被依赖，不依赖业务模块。
- 以上约束由后端 ArchUnit 测试（`HexagonalArchitectureTest` / `SocialStructureTest`）落成断言；改动包结构时同步更新。
