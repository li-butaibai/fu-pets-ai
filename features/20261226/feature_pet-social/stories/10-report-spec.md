# Spec：举报（前端部分）

- Story：`stories/10-report.md`
- 技术方案：`technical/technical-design.md`

## 实现范围

后端已在前一轮实现（backend `feature/20261226/pet-social`），本轮只做前端 `repo/fu-pets-community`（worktree 分支 `feature/20261226/pet-social`，S01–S09 已推，接着该分支做）。

前端范围（举报提交；审核处理在后端 + S11 后台）：
- 通用举报组件 `ReportDialog`：弹窗选择举报原因 + 提交；提交成功后「已受理」提示。
- 接入三个入口：宠物档案（他人视角）、动态详情（非作者）、约遛详情（替换 S09 临时 prompt 版）。
- 接线后端 API `POST /api/reports`（`moderationApi.report`，S09 已留占位，targetType = PET / POST / WALK）。
- 举报对象类型非法提示（前端防御性校验 + 后端 60001 经 http 层自动提示）；提交后已受理提示。

| 层 | 落点 |
|---|---|
| 类型 | `src/api/types/social.ts`：导出 `ReportTargetType`，`ReportPayload.targetType` 复用它 |
| 常量 | `src/constants/social.ts`：`REPORT_TARGET_TYPES`、`REPORT_REASON_CODES` |
| 组件 | `src/components/business/ReportDialog.vue`：通用举报组件（触发按钮 + 弹窗） |
| 接入 | `src/views/pet/PetProfileView.vue` / `src/views/post/PostDetailView.vue` / `src/views/walk/WalkDetailView.vue` |
| i18n | `src/locales/zh-CN.ts`、`en-US.ts`：新增 `report` 命名空间；删除已无消费者的 `walk.report*` |

## 架构约束

- Vue 不把服务端业务规则写成另一套权威：`reason` 是自由文本（后端校验非空、≤500），前端只提供预置原因单选并透传中文文案；类型合法性仍以后端 60001 为唯一权威，前端防御性校验只做提示、不拦截后端的判定。
- `ReportDialog` 无业务状态：只做「选原因 + 调 `moderationApi.report` + 成功/失败提示」，不持有列表/审批等状态。
- 错误提示统一走 http 层（60001 等自动 toast），组件 catch 不重复提示；成功提示用 `feedback.success`。

## 自动化测试

开发业务代码之前先生成这些用例，并落到要改的 `repo/fu-pets-community`。开发完成后再验证。每条对应本 Story 的一条验收，或一个失败分支。给人执行的计划和报告不写在这里。

| 编号 | 对应验收 | 层级 | 测什么 | 落点 |
|---|---|---|---|---|
| T1 | AC1 | UT | 选原因提交调用 report(targetType, targetId, reason) | `src/components/business/__tests__/ReportDialog.spec.ts` |
| T2 | AC1 | UT | 提交成功提示「已受理」并关闭弹窗 | `src/components/business/__tests__/ReportDialog.spec.ts` |
| T3 | AC2 | UT | 非法 targetType → 提示「举报对象类型非法」且不调 API | `src/components/business/__tests__/ReportDialog.spec.ts` |
| T4 | 失败分支 | UT | 未选原因提交按钮禁用 | `src/components/business/__tests__/ReportDialog.spec.ts` |
| T5 | AC1 | UT | 宠物档案他人视角渲染举报入口（PET） | `src/views/pet/__tests__/PetProfileView.spec.ts` |
| T6 | AC1 | UT | 动态详情非作者渲染举报入口（POST） | `src/views/post/__tests__/PostDetailView.spec.ts` |
| T7 | AC1 | UT | 约遛详情举报入口（WALK）提交调 report | `src/views/walk/__tests__/WalkDetailView.spec.ts` |
| T8 | AC1 | E2E | 约遛详情：举报 → 选原因 → 提交 → 已受理 | `e2e/report.spec.ts` |
| T9 | AC1 | E2E | 宠物档案（他人视角）举报流程 | `e2e/report.spec.ts` |
| T10 | AC1 | E2E | 动态详情（非作者）举报流程 | `e2e/report.spec.ts` |
| T11 | 失败分支 | E2E | 未选原因提交禁用 | `e2e/report.spec.ts` |

层级只写「UT」或「E2E」。

## 断点

无（来源 loop-run）。本 Story 的自动决策见 `stories/10-report.md` 决策记录。
