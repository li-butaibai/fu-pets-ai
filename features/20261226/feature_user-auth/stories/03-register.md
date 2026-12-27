---
status: approved
type: user-story
---

# 自助注册

- 业务设计：`../business/user-auth.md`
- 技术方案：`../technical/technical-design.md`

## 业务上下文

用户自助注册（用户名 + 密码 + 昵称 + 省市区），注册即生效，自动赋「普通用户」角色。前端注册页含省市区三级级联。

## 用户故事

作为访客，我想要自助注册账号，以便立即开始使用平台社区功能。

## 验收标准

### AC1：注册成功

- Given 用户名未占用、密码合规、省市区有效
- When POST `/api/auth/register`
- Then 创建 ENABLED 用户，并绑定预置「普通用户」角色

### AC2：用户名占用

- Given 用户名已存在
- When POST `/api/auth/register`
- Then 返回 409「用户名已被占用」

### AC3：密码 / 省市区校验

- Given 密码不满足「长度 ≥8 且含字母和数字」或省市区缺失
- When POST `/api/auth/register`
- Then 返回 400 校验错误

### AC4：前端注册页 + 省市区级联

- Given 打开注册页
- When 逐级选择省/市/区并提交
- Then 级联逐级加载 `/api/regions`，注册成功 / 失败提示正确

## 依赖

- 依赖：01-foundation
- 解耦约定：下游只用 01 产出的「用户表 + 预置普通用户角色 + 省市区字典」；不依赖登录 Story

## 技术约束

- 注册不自动登录
- 前端省市区用三级级联，逐级调 `/api/regions?parentCode=`

## 决策记录

| 选择 | 谁做的 | 理由 |
|---|---|---|
| 省市区校验「code 存在即可」，不校验三级层级归属 | AI | AC/技术方案已定；注册只要求 code 存在，前端级联负责层级 |
| 密码/非空走 bean validation（`@NotBlank`/`@Pattern`）→40001；省市区「存在性」走服务层 `RegistrationValidationException`→40001 | AI | 复用 01 已映射的 `MethodArgumentNotValidException` 归位；DB 存在性校验用领域异常 |
| `/api/regions` 返回 `{code,name}`；`parentCode` 未知时返回空数组 | AI | 级联只需 code+name；未知 parent 幂等空列表，非破坏 |
| 注册成功返回 `{code:0,data:null}`，不签发 token、不回用户详情 | AI | AC 只要求建用户+绑角色；注册不自动登录 |
| H2 测试用 `jdbc:h2:...;MODE=MySQL` 对齐生产 MySQL 的自增语义（显式 seed id 会推进序列） | AI | 不改已推送的 V2/V3 迁移（避免 checksum 破坏），只改 test 配置局部修复 |
