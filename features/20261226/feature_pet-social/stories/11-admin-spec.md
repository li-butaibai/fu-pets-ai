# Spec：后台管理（前端部分）

- Story：`stories/11-admin.md`
- 技术方案：`technical/technical-design.md`

## 实现范围

后端已在前一轮实现并推送（backend `feature/20261226/pet-social`，`GET /api/admin/pets`、`GET /api/admin/walks`）。本轮只做前端 `repo/fu-pets-community`（worktree 分支 `feature/20261226/pet-social`，S01–S10 已推，接着该分支做）。

前端范围（后台管理两个列表页）：

- 后台·宠物管理页 `AdminPetsView`：检索（用户名/手机号）+ 筛选（区域/种类/品种）+ 列表（主人/种类品种/区域/状态徽标/详情）。
- 后台·约遛管理页 `AdminWalksView`：检索（用户名/手机号）+ 筛选（发起人/区域/状态/时间）+ 列表（发起人/区域/时间/状态徽标/详情）。
- 接线后端 API：`GET /api/admin/pets`、`GET /api/admin/walks`（后台只读；下架走 S10 举报审核，本轮只「展示状态」，不加下架按钮）。
- 复用 S01 后台路由（admin:pets/walks）+ 权限点 `admin:pet:read` / `admin:walk:read`；非管理员进后台由既有路由守卫跳 403，后端 70001「无访问权限」经 http 层自动 toast。

| 层 | 落点 |
|---|---|
| 类型 | `src/api/types/social.ts`：`AdminPetVO` 加 `ownerId`；`AdminWalkVO` 改为带 `initiatorOwnerId`；新增 `AdminPetListParams` / `AdminWalkListParams` |
| API | `src/api/social/admin.ts`：`listPets`/`listWalks` 返回类型改为 `AdminPetVO[]` / `AdminWalkVO[]`（后端返回全量数组，非 PageResult） |
| 常量 | `src/constants/social.ts`：新增 `PET_STATUS_LABEL` / `PET_STATUS_TAG` |
| 视图 | `src/views/admin/AdminPetsView.vue` / `AdminWalksView.vue`（替换占位） |
| i18n | `src/locales/zh-CN.ts`、`en-US.ts`：新增 `admin` 命名空间 |
| Mock | `src/mocks/handlers.ts`：新增 `GET /api/admin/pets`、`GET /api/admin/walks`、`GET /api/users/:id`（约遛发起人解析） |

## 架构约束

- Vue 不把服务端业务规则写成另一套权威：筛选语义以后端为准（区域/品种 substring、种类/状态精确枚举、时间 from/to 闭区间），前端只把控件值透传为查询参数，不在前端做权威过滤。
- 后台列表只读：只调两个 GET，不接 `useTable` 分页（后端返回全量数组），列表用 `el-table` 全量渲染。
- 约遛「发起人」后端只回 `initiatorOwnerId`，前端经 `userApi.get` 补 username/phone 展示（管理员具备 `user:manage`）；解析失败降级 `宠物#<initiatorPetId>`，不中断列表。
- 宠物「主人」后端已回 `ownerUsername`/`ownerPhone`，直接展示，不再发请求。
- 错误提示统一走 http 层（70001 / 10004 等自动 toast），组件 catch 不重复提示；空结果用「未找到相关记录」。

## 自动化测试

开发业务代码之前先生成这些用例，并落到要改的 `repo/fu-pets-community`。开发完成后再验证。每条对应本 Story 的一条验收，或一个失败分支。给人执行的计划和报告不写在这里。

| 编号 | 对应验收 | 层级 | 测什么 | 落点 |
|---|---|---|---|---|
| T1 | AC1 | UT | 宠物列表加载：调 `listPets` 并渲染主人/种类品种/区域/状态徽标 | `src/views/admin/__tests__/AdminPetsView.spec.ts` |
| T2 | AC1 | UT | 检索+种类/品种/区域筛选：点检索把参数传给 `listPets` | `src/views/admin/__tests__/AdminPetsView.spec.ts` |
| T3 | AC1 | UT | 种类下拉提供狗/猫/其他，状态徽标「已下架」走 danger | `src/views/admin/__tests__/AdminPetsView.spec.ts` |
| T4 | AC1 | UT | 空结果提示「未找到相关记录」 | `src/views/admin/__tests__/AdminPetsView.spec.ts` |
| T5 | AC1 | UT | 详情跳转 `/pets/:id` | `src/views/admin/__tests__/AdminPetsView.spec.ts` |
| T6 | AC2 | UT | 约遛列表加载：调 `listWalks` 并经 `userApi.get` 解析发起人 | `src/views/admin/__tests__/AdminWalksView.spec.ts` |
| T7 | AC2 | UT | 检索+发起人/区域/状态/时间筛选：点检索把参数传给 `listWalks` | `src/views/admin/__tests__/AdminWalksView.spec.ts` |
| T8 | AC2 | UT | 发起人解析失败降级 `宠物#id`，不中断列表 | `src/views/admin/__tests__/AdminWalksView.spec.ts` |
| T9 | AC2 | UT | 约遛详情跳转 `/walk/:id` | `src/views/admin/__tests__/AdminWalksView.spec.ts` |
| T10 | AC1/AC2 | UT | `adminApi.listPets/listWalks` 透传筛选参数到 `/admin/pets`、`/admin/walks` | `src/api/social/__tests__/social-api.spec.ts` |
| T11 | AC1 | E2E | 管理员进后台宠物管理：渲染列表（主人/状态徽标），按用户名检索过滤 | `e2e/admin.spec.ts` |
| T12 | AC1 | E2E | 管理员按种类筛选宠物 | `e2e/admin.spec.ts` |
| T13 | AC2 | E2E | 管理员进后台约遛管理：渲染列表并解析发起人，按状态筛选 | `e2e/admin.spec.ts` |
| T14 | AC4 | E2E | 非管理员（普通用户）后台菜单不可见（admin:pets/walks 被权限过滤） | `e2e/admin.spec.ts` |

层级只写「UT」或「E2E」。

## 断点

无（来源 loop-run）。本 Story 的自动决策见 `stories/11-admin.md` 决策记录。
