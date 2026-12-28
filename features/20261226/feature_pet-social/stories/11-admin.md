---
status: approved
type: user-story
---

# 后台管理

- 类型：user-story
- 状态：approved
- 业务设计：`business/pet-social.md`
- 技术方案：`technical/technical-design.md`

## 业务上下文

管理员后台管理宠物与约遛：全量查看（含私密内容）、按用户名/手机号检索、按区域/种类/品种/状态筛选。用户管理沿用 user-auth，不在本 Story。

## 故事

作为 系统管理员，我想要 检索筛选宠物与约遛并查看私密内容，以便 全局管理平台内容。

## 验收标准

### AC1：宠物管理

- Given 一个管理员
- When 检索用户名/手机号，或按区域/种类/品种组合筛选宠物
- Then 返回命中该主人名下全部宠物或符合筛选条件的宠物（含私密字段）

### AC2：约遛管理

- Given 一个管理员
- When 检索用户名/手机号，或按区域/发起人/时间/状态筛选约遛
- Then 返回命中的邀约（含发起人或参与者对应的邀约）

### AC3：可见私密内容

- Given 一个管理员
- When 查看宠物/动态详情
- Then 可见「仅自己」可见动态与私有字段

### AC4：非管理员拦截

- Given 一个非管理员（普通用户）
- When 访问后台管理接口
- Then 返回错误码 70001

## 依赖

- 依赖：S02（宠物）、S09（约遛）
- 解耦约定：后台只读检索/筛选，不新增业务对象；下架/封禁走 S10

## 技术约束

- 仅「管理员」角色可访问（复用 identity RBAC）；筛选字典区域/品种来自数据脚本预置；见技术方案「后台管理 API」。

## 决策记录

| 选择 | 谁做的 | 理由 |
|---|---|---|
| 只改后端，不建 community worktree | AI | community 前端基座未就绪（沿用 S02–S10 决策） |
| 后台只读：只实现 GET /api/admin/pets 与 GET /api/admin/walks | AI | 口径「后台只读检索/筛选，下架/封禁走 S10」；不新增 /admin/*/offline 独立端点 |
| AC3「查看动态详情/仅自己可见动态」不新增接口 | AI | 技术方案后台管理 API 无 /admin/posts 端点；「私有字段」由 GET /api/admin/pets 返回 weight/neuterVaccine/adoption 满足 |
| 管理员判定复用 identity RBAC（role code `admin`），经 moderation 新增 `AdminGuard` 端口 | AI | 保持 admin→moderation 依赖方向，admin 不直连 identity；非管理员 → 70001 |
| 用户名/手机号检索为精确匹配 | AI | 复用 identity `findByUsername`/`findByPhone` 端口，MVP 不做模糊/前缀匹配 |
| 区域/品种为包含匹配（大小写不敏感），种类/状态为枚举精确匹配 | AI | 匹配下拉字典与自由文本；非法枚举 → 10004 |
| 宠物后台列表含 NORMAL 与 OFFLINE、不含 DELETED；约遛后台列表含全部状态（含 OFFLINE） | AI | 「已下架后台仍可见」「已删除不可恢复」 |
| 约遛检索命中发起人或参与者（SIGNED/CONFIRMED 报名），发起人筛选只命中发起人；时间筛选为 from/to 闭区间 | AI | 口径「命中发起人或参与者对应的邀约」；时间=活动时段范围 |
| 约遛后台响应带 initiatorOwnerId、不带主人 username/phone | AI | walk 不依赖 identity，经 petQuery 解析 owner id；主人信息可在前端故事补 |
| 前端补全轮：community 基座已就绪（S01–S10 已推），本 Story 前端实现后台宠物管理页与约遛管理页两个只读列表 | AI | 原「只改后端，不建 community worktree」前提（前端基座未就绪）已不成立；后端已就绪，本轮按 loop-run 补前端，不改已批准验收 |
| 后台列表只读、无下架按钮：列表操作列只提供「详情」，下架状态以徽标展示（正常/已下架） | AI | 后端无 `/admin/*/offline` 端点（下架/封禁走 S10 举报审核，本轮无举报审核后台 UI）；对应任务「下架走 S10 或展示状态」，选「展示状态」 |
| 约遛「发起人」列：后端 WalkAdminView 只回 initiatorOwnerId，前端经 userApi.get(initiatorOwnerId) 补 username/phone，解析失败降级 `宠物#id` | AI | 后端决策已留口「主人信息可在前端故事补」；管理员具备 user:manage 可读 /api/users/{id}；失败降级不中断列表 |
| 后台列表无分页：adminApi.listPets/listWalks 返回类型改为数组（非 PageResult），el-table 全量渲染、不接 useTable | AI | 后端 GET /api/admin/pets、/api/admin/walks 返回全量数组；修正 S01 占位的 PageResult 类型 |
| 筛选控件形态：区域/品种为后端 substring 匹配→文本输入；种类/状态为精确枚举→下拉；约遛时间为 from/to 闭区间→datetimerange | AI | 后端契约决定控件形态；原型下拉仅为示意，验收只要求「检索/筛选返回命中」，未规定控件形态 |
| 约遛筛选含「发起人」独立输入（映射 `initiator` 参数） | AI | AC2 明确「按区域/发起人/时间/状态筛选」；检索 keyword 命中发起人或参与者，发起人筛选只命中发起人，两者语义不同，都接 |
| 主人/发起人手机号展示完整号码 | AI | 管理员可见全部数据（含私密字段），后端已回完整 phone；原型脱敏为示意图 |

## 自检

INVEST / DoR 均通过。
