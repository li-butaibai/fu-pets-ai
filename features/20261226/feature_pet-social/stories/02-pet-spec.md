# Spec：宠物档案管理

- Story：`stories/02-pet.md`
- 技术方案：`technical/technical-design.md`

## 实现范围

本 Story 分两轮。后端已实现并推送（backend `feature/20261226/pet-social`），本文件同时记录两轮范围；**本轮只做前端**（`repo/fu-pets-community`，接着 S01 前端基座的 `feature/20261226/pet-social` 分支继续）。

### 后端（已完成，本轮不改）

只改服务仓 `repo/fu-pets-backend`，在 `com.fu.pets.social.pet` 子域按六边形四层实现宠物档案的增删改查与切换：

- `adapter.in.web`：`PetController`（REST）+ `PetRequest` / `PetResponse`（DTO）。端点统一前缀 `/api/pets`，鉴权沿用 identity JWT（默认 `anyRequest().authenticated()`），`ownerId` 从 `SecurityContextHolder` 取。
- `application`：`PetUseCase`（port.in）+ `PetService`（用例实现）+ `PetRepository`（port.out）+ `PetView`（读模型）。
- `domain`：`Pet` 聚合根（含建档/编辑不变量校验）、`PetDraft`、`Species` / `Gender` / `AgeUnit` / `PetStatus` 枚举。
- `adapter.out.persistence`：`PetJpaEntity` / `PetJpaRepository` / `PetPersistenceAdapter`，落 `pet` 表，软删 `status=DELETED`。

### 前端（本轮）

改服务仓 `repo/fu-pets-community`，在 S01 已建的 `api/social`、`stores/currentPet`、`components/business` 之上补齐：

- `api/social/pet.ts`：补齐 `create/update/remove(id, current)` 参数与 `switchCurrent` 返回类型（`PetVO`）；`remove` 带 `current` 查询参数。
- `api/types/social.ts`：`PetVO` / `PetPayload` 对齐后端 `PetResponse` / `PetRequest`（补 `album/hobbies/neuterVaccine/weight/adoption/followRequiresApproval` 等）。
- `constants/social.ts`：补 `GENDER_LABEL` / `AGE_UNIT_LABEL` 展示文案。
- `utils/petForm.ts`（新）：纯函数表单校验 `validatePetForm` 与 `toPetPayload`（必填提示「请补充种类/昵称/头像」、长度「字数超出限制」）。
- `components/business/PetCard.vue`：加 `current` 属性，当前宠物加「当前」徽标与高亮边框。
- `views/me/MeView.vue`：我的宠物卡片列表（当前宠物高亮、点卡片进档案、添加宠物入口）。
- `views/pet/PetProfileView.vue`（新）：档案详情（头像/昵称/种类/品种/简介/相册/城市/年龄/性别/私有字段），主人视角的编辑/删除/「设为当前宠物」/「关注需审核」。
- `views/pet/PetFormView.vue`（新）：添加/编辑表单（种类/昵称/头像必填红星 + 品种/年龄/性别/简介）。
- `router/routes.ts`：新增 `/pets/new`、`/pets/:id/edit`、`/pets/:id`（hidden）。
- `locales/*`：补 `pet` 文案与菜单键。
- `mocks/handlers.ts`：补 `/api/pets*` 与 `/api/social/files` MSW 处理器供 E2E。

接线后端 API：POST/GET/PUT/DELETE `/api/pets`、GET `/api/pets/mine`、POST `/api/pets/{id}/switch`；复用 S01 `useCurrentPetStore`（当前宠物切换器）。

## 架构约束

### 后端

- 遵守 `architecture.md` / `layers.md`：领域层只依赖自身 + `social.common`，不依赖 Web、ORM、适配器；既有 `HexagonalArchitectureTest` 继续生效。
- 错误码全部走 `social.common.SocialErrorCode` + `SocialException`，映射进 identity 全局 `ApiExceptionHandler`。
- 复用 identity 统一响应信封 `{code,message,data}` 与 JWT 鉴权；不新增鉴权机制。

### 前端

- Vue 分层（`layers.md`）：views 做布局与路由级组合；`api/social/pet.ts` 按资源调用；组件收 props、发事件；不把服务端业务规则写成第二套权威。前端 `validatePetForm` 只做必填与长度的用户提示，最终权威是后端错误码（20001/20004/20005）。
- 后端 `PUT /pets/{id}` 是全量替换（`Pet.apply` 覆盖所有字段，未传的 album/hobbies/neuterVaccine/weight/adoption/city 会被清空）。因此编辑与「关注需审核」开关提交时**必须带全量字段**（表单可编辑字段 + 从已加载档案保留的其余字段），避免破坏性清空。
- 当前宠物上下文沿用 S01 `useCurrentPetStore`（localStorage 持久化），切换走 `POST /pets/{id}/switch` 后 `setCurrentPet`。
- 头像走社交上传 `uploadImage`（`POST /api/social/files`，S01 已抽）；同时提供「使用默认头像」（`/default-pet.png`，png 为合法格式），保证无上传场景与 E2E 可确定性。

## 自动化测试

开发业务代码之前先生成这些用例，落到要改的 `repo/<repo>/`，开发完成后验证。

### 后端（已完成）

| 编号 | 对应验收 | 层级 | 测什么 | 落点 |
|---|---|---|---|---|
| T1 | AC2 | UT | 缺种类/昵称/头像 → 20001 | `src/test/java/com/fu/pets/social/pet/PetDomainTest.java` |
| T2 | AC3 | UT | 昵称>20 → 20004、简介>200 → 20005、相册>30 → 20006、图片非 jpg/png/webp → 20002 | 同上 |
| T3 | AC1 | UT | 合法建档 → `status=NORMAL`、昵称 trim、可选字段默认值 | 同上 |
| T4 | AC5 | UT | `markDeleted()` → `status=DELETED`；非法枚举 → 10004 | 同上 |
| T5 | AC1 | E2E | 建档成功、城市未填继承主人省市区、城市可覆盖 | `src/test/java/com/fu/pets/social/PetApiTest.java` |
| T6 | AC2 | E2E | POST 缺种类/昵称/头像 → `code=20001` | 同上 |
| T7 | AC3 | E2E | 昵称 21 字 → 20004、简介 201 字 → 20005、相册 31 张 → 20006、头像 `.gif` → 20002 | 同上 |
| T8 | AC4 | E2E | 主人 GET 见私有字段，非主人三字段为 null；主人 PUT 生效、非主人 PUT → 10002 | 同上 |
| T9 | AC5 | E2E | 删除非当前成功且再 GET → 10003；`current=true` 删除 → 20007；switch 归属校验；`/mine` 只列本人 | 同上 |

### 前端（本轮）

| 编号 | 对应验收 | 层级 | 测什么 | 落点 |
|---|---|---|---|---|
| F1 | AC2 | UT | `validatePetForm` 缺种类/昵称/头像任一 → 返回「请补充种类/昵称/头像」；合法 → null | `src/utils/__tests__/petForm.spec.ts` |
| F2 | AC3 | UT | `validatePetForm` 昵称>20、简介>200 → 「字数超出限制」；`toPetPayload` 空白可选字段剔除 | 同上 |
| F3 | AC5 | UT | `PetCard` 传 `current` 时渲染「当前」徽标与高亮样式 | `src/components/business/__tests__/PetCard.spec.ts` |
| F4 | AC1 | UT | `petApi` 映射 POST/PUT/DELETE(`current` 参数)/GET/switch 各端点 | `src/api/social/__tests__/social-api.spec.ts` |
| F5 | AC2/AC1 | E2E | 添加宠物：空表单提交提示「请补充种类/昵称/头像」；填全保存进入档案页 | `e2e/pet.spec.ts` |
| F6 | AC4 | E2E | 档案页展示头像/昵称/种类/品种/简介/相册/城市；编辑保存后生效 | 同上 |
| F7 | AC5 | E2E | 「设为当前宠物」后「我的」页当前宠物更新并高亮；删除二次确认后从列表移除；删除当前宠物提示不可删 | 同上 |

UT 覆盖校验不变量与失败分支；E2E 从浏览器入口（MSW mock，`VITE_USE_MOCK=true`）走到可观察结果（页面文案/路由/列表变化）。给人执行的测试计划和报告由 `quality` 写。

## 断点

无。来源为 loop-run，取舍（档案页主人视角、编辑全量提交、新增不自动设当前、默认头像）均写入 Story 决策记录，不改已批准验收、不做破坏性操作。
