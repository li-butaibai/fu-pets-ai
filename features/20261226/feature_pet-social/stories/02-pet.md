---
status: approved
type: user-story
---

# 宠物档案管理

- 类型：user-story
- 状态：approved
- 业务设计：`business/pet-social.md`
- 技术方案：`technical/technical-design.md`

## 业务上下文

宠物是整个社交的主体，后续动态/关注/约遛都以某只宠物身份进行。本 Story 提供宠物档案的增删改查与当前宠物切换。

## 故事

作为 养宠用户，我想要 新增/查看/编辑/删除/切换我的宠物档案，以便 以某只宠物为身份进行分享、关注和约遛。

## 验收标准

### AC1：建档成功

- Given 一个已登录用户
- When 提交「种类=狗、昵称=旺财、头像=URL」及可选字段（品种/年龄/性别/相册/简介/城市坐标）
- Then 创建成功并进入档案页；城市坐标未填时继承主人省市区

### AC2：建档必填缺失

- Given 一个已登录用户
- When 提交缺少种类/昵称/头像任一项
- Then 返回错误码 20001，提示「请补充种类/昵称/头像」

### AC3：字段校验

- Given 一个已登录用户
- When 昵称超过 20 字、或简介超过 200 字、或相册超过 30 张、或图片非 jpg/png/webp、或单张超 2MB
- Then 分别返回 20004 / 20005 / 20006 / 20002 / 20003

### AC4：编辑与查看

- Given 一只属于当前用户的宠物
- When 主人编辑任意字段后保存；或查看档案
- Then 保存生效；主人可见全部字段（含私有字段），非主人仅见公开字段

### AC5：删除与切换

- Given 用户有多只宠物，其中一只为当前宠物
- When 删除非当前宠物（二次确认）；或删除当前宠物；或切换当前宠物
- Then 非当前宠物删除成功；删除当前宠物返回 20007；切换后后续操作以新当前宠物身份进行

## 依赖

- 依赖：S01 基础设施与数据模型
- 解耦约定：依赖 S01 的图片上传组件（返回 URL）与 `pet` 表；本 Story 产出「当前宠物」上下文供下游使用

## 技术约束

- 宠物归属当前用户（`pet.owner_id` 校验）；软删 status=DELETED；见技术方案「领域模型 Pet」与「错误码 200xx」。

## 决策记录

| 选择 | 谁做的 | 理由 |
|---|---|---|
| 只改后端 fu-pets-backend，不建 community worktree | AI | 本 Story 5 条 AC 均为 API 级行为，可经 MockMvc+H2 验证（同 S01）；前端 `views/pet`/`api/pet`/当前宠物切换器属前端基座（community main 尚未合入 user-auth 前端），留待后续 Story 补齐 |
| 「当前宠物」为客户端上下文，后端不落库 | AI | 技术方案明确「由前端宠物切换器传入的当前宠物上下文，后端校验归属」；`POST /pets/{id}/switch` 校验归属并返回档案，`DELETE /pets/{id}?current=true` 由调用方标记当前宠物，后端返回 20007 |
| 宠物接口不重复校验图片大小（20003） | AI | 宠物请求只带 URL，URL 无字节大小；≤2MB 已由 S01 上传组件 `/api/social/files` 入库前拦截返回 20003；宠物接口只校验头像/相册 URL 扩展名 jpg/png/webp → 20002 |
| 私有字段 = weight / neuterVaccine / adoption | AI | 业务设计未逐字段标注公开/私有；体重、绝育/疫苗、领养属敏感信息，主人可见、非主人不可见 |
| 枚举（species/gender/ageUnit）以 String 传参 + 领域解析 | AI | 避免 Jackson 枚举反序列化失败落入 50000；非法值返回 10004 参数错误 |
| 相册/爱好 JSON 列用 Hibernate `@JdbcTypeCode(SqlTypes.JSON)` 原生映射 | AI | H2 对 JSON 列的 getString 返回双编码字符串，手写 ObjectMapper 反序列化失败；原生映射同时兼容 H2/MySQL |
| 前端档案页仅主人视角（从「我的」进入），编辑/删除/「设为当前宠物」/「关注需审核」均按主人展示 | AI | 本 Story 前端范围只覆盖「我的 → 档案」入口；非主人查看档案的入口（大厅/动态）留待后续 Story，后端 GET /pets/{id} 已区分主人/非主人，前端后续再加非主人入口即可，不改已批准验收 |
| 编辑与「关注需审核」提交带全量字段（含 album/hobbies/neuterVaccine/weight/adoption/city） | AI | 后端 `Pet.edit` 是全量替换，缺字段会被清空（破坏性）；前端编辑/开关提交时合并已加载档案的非表单字段，避免清空 |
| 新增宠物不自动设为当前宠物，切换走档案页「设为当前宠物」（POST /pets/{id}/switch） | AI | 业务方案「选中即切」在本 Story 以显式切换动作为准；自动设当前会与下游「发动态需当前宠物」Story 耦合，留待后续 Story 决定 |
| 头像走社交上传 `/api/social/files`（S01 uploadImage），并提供「使用默认头像」`/default-pet.png`（png 为合法格式） | AI | 复用 S01 上传组件；默认头像保证无上传场景与 E2E 可确定性，不新引入上传逻辑 |
| 删除当前宠物由前端把 `current=true` 传给 DELETE，后端 20007 文案原样展示；非当前宠物正常二次确认删除 | AI | 业务方案要求删除当前宠物提示「当前宠物不能删除，请先切换」；前端传 current 标记、由后端做权威校验，不做前端破坏性拦截 |
| 年龄改为选择生日（loop-run 收尾补需求）：pet 表 V8 迁移 drop `age_value`/`age_unit`，改存 `birthday DATE NULL`（可空=未知） | AI | 任务明确「优先 drop 保持干净」；已有 age 数据（数字+单位）无法无损换算为生日（月/日未知），drop 后 birthday 置 NULL 由用户重新填写；drop 对已有行可正常运行 |
| 年龄展示：后端 `PetResponse` 只返回 `birthday`，不返回 `ageText`；年龄文本由前端根据生日推导并本地化（岁/月） | AI | 「X岁Y个月」是展示层文案且需 i18n（zh/en），放前端避免后端返回中文、英文界面显示中文；后端契约只承担 birthday 事实，前端 `src/utils/age.ts` 纯函数推导 |
| 领域 Age 值对象（数字+单位）删除：删 `AgeUnit` 枚举，Pet 领域字段改为 `LocalDate birthday` | AI | 技术方案「领域模型 Pet」已由 Age 改为 Birthday；请求/响应用 LocalDate，序列化为 YYYY-MM-DD（与 Walk 的 LocalDateTime dateTime 一致） |
| 生日可选、不做未来日期校验 | AI | 已批准 AC 未要求校验未来生日；不新增错误码、不改已批准验收 |

## 自检

INVEST / DoR 均通过。
