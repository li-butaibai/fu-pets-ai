---
status: approved
type: tech-story
---

# 品种主数据 + 种类扩展到 10 类

- 类型：tech-story
- 状态：approved
- 业务设计：`business/pet-social.md`（品种字典见「技术方案」参考数据一节）
- 技术方案：`technical/technical-design.md`
- 来源：loop-run 收尾补需求（国内宠物类型与品种清单.xlsx 已解析为后端 `V7__seed_breed.sql`）

## 业务上下文

原 `Species` 只有 DOG/CAT/OTHER 三类，`OTHER` 兜底所有非猫狗宠物，品种只能自由输入。loop-run 收尾时把「品种主数据 + 种类扩展到 10 类」作为补需求：品种清单（162 条、10 类）已生成 Flyway 迁移 `V7__seed_breed.sql`，本 Story 把种类枚举扩成 10 类、提供品种查询 API、并把前端建档表单的品种从自由输入改为级联下拉。

## 故事

作为 养宠用户，我想要 按 10 个种类给宠物建档并从品种主数据里选品种，以便 覆盖犬/猫/鸟/鱼/兔/鼠/龟/爬/两栖/异宠等常见宠物且品种口径统一。

## 验收标准

### AC1：种类枚举扩展到 10 类

- Given 后端 `Species` 枚举
- When 解析建档/频道/推荐等输入的种类
- Then 接受 DOG/CAT/BIRD/FISH/RABBIT/RODENT/TURTLE/REPTILE/AMPHIBIAN/EXOTIC；不再接受 OTHER

### AC2：品种查询（按种类）

- Given 已登录用户
- When 调用 `GET /api/breeds?species=DOG`
- Then 返回 DOG 类品种列表（每条含 group_name/name/alias/popularity），非法 species 返回 10004

### AC3：品种查询（全部）

- Given 已登录用户
- When 调用 `GET /api/breeds`（无 species）
- Then 返回全部 162 条品种

### AC4：前端建档表单种类 10 项 + 品种级联下拉

- Given 建档/编辑表单
- When 选择种类后
- Then 品种下拉由 `GET /api/breeds?species=` 填充；允许不填品种；切换种类时清空已选品种

### AC5：前端种类文案/表情 10 类

- Given `SPECIES_LABEL` / `SPECIES_EMOJI`
- When 展示种类
- Then 犬🐶 猫🐱 鸟🦜 鱼🐠 兔🐰 鼠类🐹 龟🐢 爬宠🦎 两栖🐸 异宠🦔

## 依赖

- 依赖：S01（infra/数据模型）、S02（pet 子域 Species/Pet）、S07（hall 频道按 Species.values() 派生）
- 解耦约定：`V7__seed_breed.sql` 已就位，勿重复生成；品种查询复用只读查询模型，不引入新命令路径

## 技术约束

- 品种字典做通用参考数据（镜像 identity 的 region 只读模式），不硬编码在 pet 子域；见技术方案「参考数据」一节
- 遵守 `.workspace/standards/architecture.md`（领域不依赖 Web/ORM/适配器）与 `layers.md`（查询在应用层组装）

## 决策记录

| 选择 | 谁做的 | 理由 |
|---|---|---|
| `Species` 去掉 OTHER（10 类），不保留兼容 | AI | 需求列明 10 类；种子/测试无 OTHER 数据（仅 RecommendationScorerTest 用 "OTHER" 作为任意字符串，不依赖枚举）；保留 OTHER 会冒出第 11 个遗留值并污染前端 10 项下拉与频道列表 |
| 品种查询放独立 `social.breed` 子域，端点为顶层 `GET /api/breeds` | AI | breed 是跨种类通用参考数据，镜像 identity 的 region 只读模式（domain + 查询端口 + JPA 适配器）；不并入 pet 子域以免把参考数据塞进宠物聚合 |
| `GET /api/breeds` 需登录态（走 `anyRequest().authenticated()` 默认），不改 SecurityConfig | AI | breed 只在登录后的建档/编辑表单使用；region 公开是因为注册前要用，breed 无此场景 |
| species 参数非法返回 10004（复用 SocialErrorCode.BAD_REQUEST），与 HallService.parseSpecies 一致 | AI | 锁定 10 类契约，防御性校验，不改已批准验收 |
| 响应字段 camelCase `{id, species, groupName, name, alias, popularity}`；库里的 compliance 不返回 | AI | 与既有 API camelCase 约定一致；compliance（合规提示）建档表单用不到，保持响应精简 |
| 品种按 id 升序返回 | AI | V7 种子按 group 顺序插入，id 升序即保留 group 分组顺序，下拉呈现稳定 |
| 频道列表随 `Species.values()` 自动扩为 10 个种类频道，`speciesName` 补 10 个中文频道名 | AI | 种类扩展的自然结果（原验收只有 3 类，频道按枚举派生）；HallApiTest 频道断言同步更新为 12 项（2 固定 + 10 种类），是契约随需求演进、非削弱 |
| 前端品种下拉平铺列表（label=name，别名附后），value 存 canonical name | AI | 保持组件简单；group_name/popularity 仍随接口返回供后续分组/排序，不破坏现有验收 |

## 自检

INVEST / DoR 均通过。
