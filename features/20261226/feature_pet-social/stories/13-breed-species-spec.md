# Spec：品种主数据 + 种类扩展到 10 类

- Story：`stories/13-breed-species.md`
- 技术方案：`technical/technical-design.md`

## 实现范围

改两个服务仓（都接着现有 `feature/20261226/pet-social` 分支做，不新建 worktree）：

### 后端 `repo/fu-pets-backend`

1. `pet/domain/Species.java`：枚举扩为 DOG/CAT/BIRD/FISH/RABBIT/RODENT/TURTLE/REPTILE/AMPHIBIAN/EXOTIC，去掉 OTHER。
2. `hall/application/service/HallService.java`：`speciesName(Species)` switch 补 10 个中文频道名（`Species.values()` 派生频道列表，无需改逻辑）。
3. 新增 `breed` 子域（镜像 identity 的 region 只读参考数据模式）：
   - `breed/domain/Breed.java`：只读数据对象（id/species/groupName/name/alias/popularity）。
   - `breed/application/port/in/BreedQuery.java`：`List<Breed> listBySpecies(String species)`（null/blank = 全部）。
   - `breed/application/port/out/BreedRepository.java`：`List<Breed> findBySpecies(String species)`（null/blank = 全部）。
   - `breed/application/service/BreedQueryService.java`：species 非空时用 `Species.valueOf` 校验，非法抛 10004；再委托仓储。
   - `breed/adapter/out/persistence/BreedJpaEntity.java` / `BreedJpaRepository.java` / `BreedPersistenceAdapter.java`：映射 `breed` 表，按 id 升序。
   - `breed/adapter/in/web/BreedController.java`：`GET /api/breeds?species=` 返回 `List<BreedResponse>`（全局 `ApiResponseAdvice` 包装）。
   - `breed/adapter/in/web/BreedResponse.java`：`record(Long id, String species, String groupName, String name, String alias, String popularity)`。
4. 迁移 `V7__seed_breed.sql` 已就位，勿重复生成。

### 前端 `repo/fu-pets-community`

1. `src/api/types/social.ts`：`Species` 联合类型扩为 10 类；新增 `BreedVO`。
2. `src/constants/social.ts`：`SPECIES_LABEL` / `SPECIES_EMOJI` 扩为 10 类；新增 `SPECIES_ORDER`（10 类顺序，供下拉与 mock 复用）。
3. `src/api/social/breed.ts`：新增 `breedApi.list(species?)`；`src/api/social/index.ts` 导出。
4. `src/views/pet/PetFormView.vue`：种类下拉 10 项；品种字段从自由输入改为级联下拉（选种类调 `breedApi.list`，`clearable` 允许未填；切换种类清空品种）。
5. `src/views/admin/AdminPetsView.vue`：种类筛选下拉改用 `SPECIES_ORDER`（10 项）。
6. `src/mocks/handlers.ts`：`SPECIES_ORDER`/`channelName`/`isSpecies`/`MockChannelSubscription` 扩为 10 类；新增 `GET /api/breeds` mock。
7. i18n：`pet.breedPlaceholder` 改为下拉提示文案（zh-CN/en-US）。

## 架构约束

- 遵守 `.workspace/standards/architecture.md`：`breed` 领域层不依赖 Web/ORM/适配器（`HexagonalArchitectureTest` 已锁，Breed 为纯数据对象）。
- 遵守 `.workspace/standards/layers.md`：控制器只做协议转换；查询在应用层组装；持久化在出站适配器实现端口。
- 不改既有端点契约（`/api/pets`、`/api/channels` 等）；频道列表由 `Species.values()` 派生，枚举扩展即频道扩展，属需求演进。
- Vue 不把服务端品种主数据写成第二份权威：前端只消费 `GET /api/breeds`，不内联品种清单。

## 自动化测试

先写用例再实现；本 Story 无新增领域不变量，后端用例为 E2E（MockMvc + H2），前端为 UT（vitest）+ E2E（Playwright + MSW）。

| 编号 | 对应验收 | 层级 | 测什么 | 落点 |
|---|---|---|---|---|
| B1 | AC2 | E2E | `GET /api/breeds?species=DOG` 返回 48 条，每条含 groupName/name/alias/popularity/species | `src/test/java/com/fu/pets/social/BreedApiTest.java` |
| B2 | AC3 | E2E | `GET /api/breeds` 无参返回全部 162 条 | 同上 |
| B3 | AC2 失败分支 | E2E | 非法 species（如 OTHER）返回 10004；未登录返回 10001 | 同上 |
| B4 | AC1/AC2 | E2E | 10 个种类各有品种且计数与种子一致 | 同上 |
| B5 | AC1 | E2E | 频道列表为 2 固定 + 10 种类（DOG→…→EXOTIC，无 OTHER） | `src/test/java/com/fu/pets/social/HallApiTest.java`（更新既有断言） |
| B6 | AC3 迁移 | E2E | `breed` 表存在 + `uk_breed` 唯一索引 + 162 行种子 | `src/test/java/com/fu/pets/social/SocialFoundationTest.java`（更新） |
| F1 | AC5 | UT | `SPECIES_LABEL`/`SPECIES_EMOJI` 覆盖 10 类且无 OTHER | `src/constants/__tests__/social.spec.ts`（新增） |
| F2 | AC4 | UT | `breedApi.list(species)` 映射 `/breeds?species=`；无参映射 `/breeds` | `src/api/social/__tests__/social-api.spec.ts`（扩展） |
| F3 | AC4 | UT | 建档表单种类下拉 10 项；选种类后加载品种、切换种类清空品种、品种可留空 | `src/views/pet/__tests__/PetFormView.spec.ts`（新增） |
| F4 | AC4 | E2E | 建档选「犬」后从品种级联下拉选品种保存，档案页展示该品种 | `e2e/pet.spec.ts`（更新 + 新增用例） |
| F5 | AC5 | UT | 后台种类筛选显示 10 类、DOG 文案为「犬」 | `src/views/admin/__tests__/AdminPetsView.spec.ts`（更新既有断言） |

## 断点

来源为 `loop-run`，断点不向人提问，已按「不改已批准验收、不做破坏性操作」自动决策并写入 Story 决策记录（谁做的：AI）：

- OTHER 去留、breed 子域落点、鉴权级别、非法 species 返回、响应字段命名（见 Story 决策表）。
