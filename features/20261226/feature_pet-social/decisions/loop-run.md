# loop-run 进度（前端补全）

- feature：20261226/feature_pet-social
- 范围：全部已批准（11 条 Story）——前端补全（后端已实现并推送 feature/20261226/pet-social；本次做各 Story 的前端视图/路由/api 接线，依据 approved 原型 prototypes/pet-social.html）
- 状态：已完成
- 当前：
- 更新时间：2026-12-29

## 队列

| 顺序 | Story | 状态 | 分支 | 说明 |
|---|---|---|---|---|
| 1 | 01 前端基座（布局/路由/api/当前宠物/组件） | 已实现 | feature/20261226/pet-social | community，47 UT + 14 E2E 绿 |
| 2 | 02 宠物档案管理（前端） | 已实现 | feature/20261226/pet-social | community，58 UT + 20 E2E 绿 |
| 3 | 03 拉黑（前端按钮/提示） | 已实现 | feature/20261226/pet-social | community，62 UT + 24 E2E 绿 |
| 4 | 04 站内通知（前端通知中心） | 已实现 | feature/20261226/pet-social | community，69 UT + 28 E2E 绿 |
| 5 | 05 分享日常（前端发布/详情/点赞评论） | 已实现 | feature/20261226/pet-social | community，85 UT + 32 E2E 绿 |
| 6 | 06 关注（前端列表/按钮） | 已实现 | feature/20261226/pet-social | community，94 UT + 35 E2E 绿 |
| 7 | 07 频道与信息流（前端频道/大厅） | 已实现 | feature/20261226/pet-social | community，101 UT + 38 E2E 绿 |
| 8 | 08 推荐频道（前端推荐流） | 已实现 | feature/20261226/pet-social | community，103 UT 绿 |
| 9 | 09 约遛（前端列表/发起/详情/签到） | 已实现 | feature/20261226/pet-social | community，129 UT + 43 E2E 绿 |
| 10 | 10 举报（前端举报按钮） | 已实现 | feature/20261226/pet-social | community，137 UT 绿 |
| 11 | 11 后台管理（前端后台宠物/约遛） | 已实现 | feature/20261226/pet-social | community，147 UT + 50 E2E 绿 |

## 记录

- 后端已全部实现并推送（backend feature/20261226/pet-social，211 测试绿）；前端基座（community main 已合入 user-auth 前端，PR #1）。
- 前端 11 条全部实现并推送（community feature/20261226/pet-social），UT 47→147、E2E 14→50 递增全绿。
- 收尾补需求「品种主数据 + 种类扩展到 10 类」（Story 13，stories/13-breed-species.md）：后端 Species 扩 10 类 + GET /api/breeds 品种查询（backend feature/20261226/pet-social，226 测试绿）；前端种类 10 类 + 建档品种级联下拉（community feature/20261226/pet-social，UT 153、E2E 51 绿）。均已推送；自动决策见 Story 决策表（谁做的：AI）。
- 收尾补需求「年龄改成选择生日」：后端 pet 表 V8 迁移 drop age_value/age_unit 改存 birthday DATE（backend feature/20261226/pet-social，228 测试绿）；前端建档/编辑生日日期选择器 + 档案页年龄由生日推导（community feature/20261226/pet-social，UT 164、E2E 52 绿）。均已推送；自动决策见 Story 02 决策表与技术方案「领域模型 Pet」（谁做的：AI）。
- 收尾「架构重构：layer-first + presentation」（纯机械，不改业务行为/验收）：后端 social 从 feature-first 六边形四层（每子域自含 adapter.in/application/domain/adapter.out）改为 layer-first（presentation 平铺所有 Controller/DTO + walk 定时任务；application/domain/infrastructure 按 module 分包；common 不动），同步更新 ArchUnit 断言与技术方案「应用架构」「模块化设计」两节，228 测试绿；已推送 backend feature/20261226/pet-social。自动决策：WalkExpiryScheduler 归 presentation（入站触发端口，与 Controller 同类；infrastructure 只留给数据库访问 + 未来外部 HTTP/Feign 客户端 + MQ producer，后两类当前未用、留位）；谁做的：AI。
- 收尾「包结构重构：后端根包收敛到 com.fu.pets.social」（纯机械，不改业务/验收，不建 MR、不合并主分支）：后端 config/file/identity/todo 四个顶层包与主类 FuPetsBackendApplication 下沉一级到 com.fu.pets.social（social 内部 layer-first 结构不变，主类类名保留），同步更新全部 package 声明与跨包 import；测试包 identity/todo/architecture 同步下沉，ArchUnit HexagonalArchitectureTest 的 importPackages 改为 com.fu.pets.social；228 测试绿；已推送 backend feature/20261226/pet-social。自动决策：断点不问人，选不改验收也不做破坏性操作——主类类名保留、identity/todo 内部 feature-first 结构保持不动，只机械下沉包并更新引用；谁做的：AI。
- 收尾「整理性重构：presentation 细分 controller/dto(request,response)/mapper」（纯机械，不改业务/验收/API 契约，不建 MR、不合并主分支）：后端 presentation 从 38 文件平铺细分为 controller（12 个 Controller + WalkExpiryScheduler 入站触发）/ dto（request 13、response 11）/ mapper（10 个，domain→DTO 映射）；DTO 里 `from(View)` 静态工厂与 BreedController 内联转换抽成 mapper（PetMapper/PostMapper/CommentMapper/LikeMapper/FollowMapper/ChannelMapper/BlockMapper/NotificationMapper/ReportMapper/BreedMapper，FollowMapper 含 toStatusResponse）；同步更新技术方案「模块化设计」presentation 描述；228 测试绿；已推送 backend feature/20261226/pet-social。自动决策：mapper 用无状态工具风格（静态方法 + 私有构造）并全局一致；request 侧 toCommand()/toDraft() 属 DTO→command 方向、不在「domain→DTO」范围内故保留在 DTO 不动；WalkController 直接返回 application view（无 walk response DTO、无对应转换可抽），为守 API 契约不新增 WalkResponse；谁做的：AI。
