---
status: approved
type: user-story
---

# 宠物大厅·频道与信息流

- 类型：user-story
- 状态：approved
- 业务设计：`business/pet-social.md`
- 技术方案：`technical/technical-design.md`

## 业务上下文

宠物大厅是内容浏览首页，含推荐/关注/宠物类型三类频道。本 Story 提供频道结构、关注频道与类型频道信息流、频道订阅；推荐频道的打分排序另由 S08 实现。

## 故事

作为 养宠用户，我想要 在宠物大厅按频道浏览动态并订阅频道，以便 发现感兴趣的内容。

## 验收标准

### AC1：频道列表

- Given 一个登录用户
- When 获取频道列表
- Then 返回固定「推荐」「关注」频道 + 按种类派生的宠物类型频道，并标注用户名下宠物对应类型频道默认可见、其他类型需订阅

### AC2：关注频道信息流

- Given 一个登录用户与当前宠物
- When 打开关注频道
- Then 返回当前宠物已关注宠物的动态（公开与「仅关注者」可见），按时间倒序

### AC3：类型频道信息流

- Given 一个可见的宠物类型频道（如狗狗频道）
- When 打开该频道
- Then 返回该类型宠物的动态，按时间倒序

### AC4：频道订阅与取消

- Given 一个登录用户
- When 订阅一个非默认类型频道；或取消订阅
- Then 该频道进入/移出其频道列表

## 依赖

- 依赖：S05（动态）、S06（关注关系）、S02（宠物种类）
- 解耦约定：S07 消费 S05 的动态与 S06 的关注关系；推荐频道内容由 S08 填充（本 Story 只提供频道骨架）

## 技术约束

- 频道：推荐/关注为固定，类型频道按种类派生；订阅为账号级；见技术方案「领域模型 ChannelSubscription」。

## 决策记录

| 选择 | 谁做的 | 理由 |
|---|---|---|
| backend-only，不改 community 前端 | AI | 前端基座未就绪（沿用 S02–S06），本 Story 验收均由后端满足 |
| 频道列表返回「推荐/关注 + 全部类型频道」并带 `defaultVisible`/`subscribed` 标注 | AI | AC1 要「标注」；「订阅后进入频道列表」由 `subscribed=true` 表达，前端据此决定 Tab |
| 类型频道名 DOG=狗狗频道 / CAT=猫猫频道 / OTHER=其他宠物频道；固定频道名「推荐」「关注」 | AI | 与业务设计示例一致 |
| 分发可见性：关注频道 PUBLIC+FOLLOWERS，类型频道 PUBLIC；PRIVATE 与 status!=NORMAL 不进信息流 | AI | S05 决定「分发过滤由 S07 实现」；公开频道不外泄仅关注者/私密动态 |
| 信息流条目复用 post 的 `PostView`（不含作者昵称/头像） | AI | 保持 S05 读模型一致；作者宠物信息由前端另查；推荐频道内容 S08 实现，本 Story 不提供 `/feed/recommend` |
| 订阅/取消幂等，非法物种 → 10004 | AI | 业务「订阅→已订阅 / 取消→已取消」无重复报错；错误码表无专属码，用 10004 |
| hall 端点均要求登录 | AI | 与 AC「登录用户」一致，由既有 `anyRequest().authenticated()` 覆盖；访客公开浏览不在本 Story 范围 |
| 上游只加只读端口（post `PostQuery`、follow `FollowQuery`、pet `PetQuery.findPetIdsBySpecies`）供 hall 消费 | AI | 子域间只走 application 端口、不跨子域直连持久化；不改上游业务逻辑 |
| 前端·推荐 tab 占位，不接 `/feed/recommend` | AI | 推荐打分排序属 S08；本 Story 只渲染「推荐」tab 与占位空态 |
| 前端·频道标签全量渲染（推荐/关注 + 全部类型频道），未订阅类型频道也渲染为 tab 并带「＋关注频道」角标 | AI | 与 approved 原型一致（原型把未订阅猫猫频道渲染为 tab）；可见性不隐藏 tab，用「未订阅 → 订阅提示面板」表达 |
| 前端·未订阅类型频道选中后显示「你还没有订阅{name}」+「关注{name}」按钮，订阅后本地置 `subscribed=true` 并加载信息流 | AI | 业务「点关注频道订阅后展示」；订阅入口=tab 角标 + 面板按钮 |
| 前端·已订阅类型频道提供「取消订阅」：DELETE 后 `subscribed=false`，非默认可见则回退订阅提示；默认可见频道取消后仍显示信息流 | AI | 订阅独立于关注，`defaultVisible` 频道无需订阅即可见；满足 AC4「移出其频道列表」 |
| 前端·关注频道需当前宠物：无当前宠物不发 `/feed/follow`、提示「请先在「我的」里选择当前宠物」 | AI | 后端 `petId` 必填且校验归属；与 S06 无当前宠物拦截一致 |
| 前端·信息流条目为 `PostResponse`（仅 `authorPetId`），经 `petApi.get(authorPetId)` 组装 `PostVO` 交 `PostCard` | AI | 后端读模型不含作者昵称/头像；复用 S05 详情页解析模式，时间倒序由后端保证 |

## 自检

INVEST / DoR 均通过。
