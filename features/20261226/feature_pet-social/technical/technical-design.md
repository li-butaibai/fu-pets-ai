---
status: approved
---

人审通过后把上面的 `status` 改为 `approved`。在此之前不能拆 Story。AI 不要自己改成 `approved`。

# 宠物社交 · 高阶技术方案

- 对应业务方案：`features/20261226/feature_pet-social/business/pet-social.md`（approved）
- 服务仓：后端 `fu-pets-backend`（Spring Boot 4.2 / Java 21 / MySQL 8.4，六边形）；前端 `fu-pets-community`（Vue 3 + TS + Vite + Element Plus）
- 沿用 user-auth 已定的：统一响应信封 `{code, message, data}`（成功 `code=0`）、JWT access + 不透明 refresh、每请求读 DB 校验状态与权限。

## 应用架构

```mermaid
flowchart TB
    subgraph FE["前端 fu-pets-community"]
        F[views / api / stores / components]
    end

    subgraph Social["后端 fu-pets-backend · social 限界上下文"]
        PRES[presentation · controller + dto(request/response) + mapper + WalkExpiryScheduler 定时任务]
        APP[application · 按 module 分包 · UseCase + port.in/out]
        DOM[domain · 按 module 分包 · 聚合 + 领域服务]
        INFRA[infrastructure · 按 module 分包 · JPA + 未来 Feign/MQ]
        PRES --> APP
        APP --> DOM
        APP --> INFRA
    end

    MySQL[(MySQL)]
    ID[(identity 上下文)]
    OSS[(对象存储)]

    FE -->|HTTP JSON| PRES
    INFRA --> MySQL
    INFRA --> ID
    INFRA --> OSS
```

- 前端与后端通过统一响应信封通信；后端 social 上下文内部走 layer-first 分层（presentation → application → domain，出站经 infrastructure 访问 MySQL / identity / 对象存储），领域层只依赖自身。定时任务（约遛过期/爽约扫描）作为入站触发归入 presentation。
- 子域划分与依赖见「模块化设计」；领域对象见「领域模型」；鉴权沿用 identity。
- 根包为 `com.fu.pets.social`（主类 `FuPetsBackendApplication` 位于该包，Spring Boot 组件扫描覆盖其下全部子包）；`config`（Security/OpenAPI/Web 配置）、`identity`（账号鉴权上下文，内部 feature-first 六边形 adapter.in/out 结构不动）、`file`（文件上传）均收在 `com.fu.pets.social` 之下；social 自身的 layer-first 层（presentation/application/domain/infrastructure/common）不变。

## API

统一前缀 `/{resource}`，登录态由既有 `Authorization: Bearer <access>` 承载；宠物级操作以「当前宠物」为身份（由前端宠物切换器传入的当前宠物上下文，后端校验该宠物归属当前用户）。

### 宠物档案

| 方法 | 路径 | 说明 |
|---|---|---|
| POST | `/pets` | 建档（种类/昵称/头像必填，其余可选） |
| GET | `/pets/{id}` | 查看档案（公开字段；主人另见私有字段） |
| PUT | `/pets/{id}` | 编辑档案（仅主人） |
| DELETE | `/pets/{id}` | 删除档案（仅主人，二次确认，软删） |
| GET | `/pets/mine` | 我的宠物列表 |
| POST | `/pets/{id}/switch` | 切换当前宠物（仅主人，校验归属） |

### 分享日常（动态 / 评论 / 点赞）

| 方法 | 路径 | 说明 |
|---|---|---|
| POST | `/posts` | 发布图文动态（可见性三档） |
| GET | `/posts/{id}` | 动态详情（可选 `?petId=` 回填 liked/followed） |
| DELETE | `/posts/{id}` | 删除动态（仅作者） |
| POST | `/posts/{id}/like` | 点赞（幂等，再点取消） |
| POST | `/posts/{id}/comments` | 评论 |
| POST | `/comments/{id}/reply` | 一级回复 |
| DELETE | `/comments/{id}` | 删除评论（仅作者） |

### 关注

| 方法 | 路径 | 说明 |
|---|---|---|
| POST | `/pets/{id}/follow` | 关注（对方需审核则进入待审核） |
| DELETE | `/pets/{id}/follow` | 取消关注 |
| GET | `/pets/{id}/followers` | 粉丝列表（按当前宠物） |
| GET | `/pets/{id}/following` | 关注列表（按当前宠物） |
| POST | `/follow-requests/{id}/approve` | 同意关注请求 |
| POST | `/follow-requests/{id}/reject` | 拒绝关注请求 |

### 宠物大厅（频道 / 信息流 / 订阅）

| 方法 | 路径 | 说明 |
|---|---|---|
| GET | `/channels` | 频道列表（推荐/关注固定 + 宠物类型频道 + 订阅态） |
| GET | `/feed/recommend` | 推荐频道信息流（兴趣打分 + 多样性重排；可选 `?petId=` 回填 liked/followed） |
| GET | `/feed/follow` | 关注频道信息流（当前宠物关注的宠物动态，`?petId=` 必填并校验归属） |
| GET | `/feed/channel/{species}` | 宠物类型频道信息流（可选 `?petId=` 回填 liked/followed） |
| POST | `/channel-subscriptions/{species}` | 订阅宠物类型频道 |
| DELETE | `/channel-subscriptions/{species}` | 取消订阅 |

信息流与动态详情的返回项（PostResponse）含两个布尔字段：`liked`（当前宠物是否已赞该动态）、`followed`（当前宠物是否已关注作者宠物）。「当前宠物」由前端以查询参数 `petId` 传入；未传 `petId` 时两者返回 `false`。

### 约遛

| 方法 | 路径 | 说明 |
|---|---|---|
| POST | `/walks` | 发起邀约（仅狗） |
| GET | `/walks` | 约遛列表（位置 + 时间筛选） |
| GET | `/walks/{id}` | 约遛详情 |
| POST | `/walks/{id}/signups` | 报名（想参加） |
| POST | `/walks/{id}/signups/{signupId}/confirm` | 发起人确认报名 |
| DELETE | `/walks/{id}/signups/{signupId}` | 参与者撤回 |
| POST | `/walks/{id}/checkin` | 签到（窗口内，发起人与参与者） |
| POST | `/walks/{id}/cancel` | 发起人取消 |
| POST | `/walks/{id}/messages` | 邀约下留言（登录可发） |

### 举报 / 拉黑

| 方法 | 路径 | 说明 |
|---|---|---|
| POST | `/reports` | 举报（宠物 / 动态 / 约遛） |
| POST | `/blocks` | 拉黑（宠物级 / 账号级） |
| DELETE | `/blocks/{id}` | 解除拉黑 |

### 站内通知

| 方法 | 路径 | 说明 |
|---|---|---|
| GET | `/notifications` | 通知列表 |
| POST | `/notifications/{id}/read` | 标记已读 |

### 后台管理（管理员）

| 方法 | 路径 | 说明 |
|---|---|---|
| GET | `/admin/pets` | 宠物全量（用户名/手机号检索 + 区域/种类/品种筛选，含私密字段） |
| GET | `/admin/walks` | 约遛全量（检索 + 区域/发起人/时间/状态筛选） |
| POST | `/admin/pets/{id}/offline` | 下架宠物（举报处理） |
| POST | `/admin/walks/{id}/offline` | 下架约遛 |
| POST | `/admin/reports/{id}/resolve` | 处理举报（下架 / 封禁 / 忽略） |

## 错误码

统一响应 `{code, message, data}`；成功 `code=0`（HTTP 200）。失败时 HTTP 状态与 `code` 见下表，`message` 为业务提示。每个跨 API 的失败分支一行，成功路径不编。

| 错误码 | HTTP | 何时出现 | 调用方看到什么 | 能否重试 |
|---|---|---|---|---|
| 10001 | 401 | 未登录调用需登录接口（点赞/评论/关注/报名/后台等） | `{code:10001, message:未登录}` | 可以（登录后） |
| 10002 | 403 | 已登录但无权限（非作者删内容、非发起人/参与者操作、非管理员进后台） | `{code:10002, message:无权限}` | 不可以 |
| 10003 | 404 | 目标资源不存在（宠物/动态/评论/约遛/举报/通知等） | `{code:10003, message:资源不存在}` | 不可以 |
| 10004 | 400 | 请求参数格式错误（缺字段/类型错） | `{code:10004, message:参数错误}` | 可以（补参数） |
| 20001 | 400 | 建档缺必填（种类/昵称/头像） | `{code:20001, message:请补充种类/昵称/头像}` | 可以（补齐） |
| 20002 | 400 | 图片格式非 jpg/png/webp | `{code:20002, message:请上传图片格式文件}` | 可以（换图） |
| 20003 | 400 | 图片单张 >2MB | `{code:20003, message:图片过大}` | 可以（压缩/换图） |
| 20004 | 400 | 昵称 >20 字 | `{code:20004, message:字数超出限制}` | 可以（删减） |
| 20005 | 400 | 简介 >200 字 | `{code:20005, message:字数超出限制}` | 可以 |
| 20006 | 400 | 相册 >30 张 | `{code:20006, message:相册最多 30 张}` | 可以 |
| 20007 | 409 | 删除当前正在使用的宠物 | `{code:20007, message:当前宠物不能删除，请先切换}` | 可以（先切换） |
| 30001 | 400 | 动态无文字且无照片 | `{code:30001, message:请填写内容或添加照片}` | 可以（补内容） |
| 30002 | 400 | 动态照片 >9 张 | `{code:30002, message:最多上传 9 张照片}` | 可以 |
| 30003 | 400 | 评论 >500 字 | `{code:30003, message:字数超出限制}` | 可以 |
| 40001 | 403 | 被拉黑方发起关注/点赞/评论/报名 | `{code:40001, message:无法互动该宠物}` | 不可以（需对方解除拉黑） |
| 50001 | 400 | 非狗宠物发起约遛 | `{code:50001, message:约遛仅限狗}` | 不可以（换狗） |
| 50002 | 400 | 规模上限 >100 | `{code:50002, message:上限最多 100}` | 可以（改上限） |
| 50003 | 409 | 报名满额 | `{code:50003, message:该邀约已满员}` | 可以（等有人撤回） |
| 50004 | 409 | 签到窗口外签到 | `{code:50004, message:不在签到窗口内}` | 不可以 |
| 50005 | 409 | 约遛状态不允许该操作（如已过期仍报名、已取消仍确认） | `{code:50005, message:当前状态不可操作}` | 不可以 |
| 50006 | 403 | 非发起人执行确认/取消 | `{code:50006, message:仅发起人可操作}` | 不可以 |
| 50007 | 403 | 非参与者执行撤回/签到 | `{code:50007, message:仅参与者可操作}` | 不可以 |
| 50008 | 400 | 邀约缺必填（日期/时段/城市/区域/位置） | `{code:50008, message:请填写日期时段与地点}` | 可以（补齐） |
| 50009 | 400 | 邀约时间不在未来（dateTime ≤ 当前时间） | `{code:50009, message:约遛时间必须在未来}` | 可以（改时间） |
| 60001 | 400 | 举报对象类型非法（非宠物/动态/约遛） | `{code:60001, message:举报对象非法}` | 不可以 |
| 60002 | 409 | 拉黑对象不存在或已拉黑 | `{code:60002, message:已拉黑或对象不存在}` | 不可以 |
| 70001 | 403 | 非管理员访问后台 | `{code:70001, message:无访问权限}` | 不可以 |

## 系统集成

- **鉴权**：复用 identity 的 JWT access；从 token 取 `userId`，宠物级操作再校验宠物归属该用户（`pet.owner_id = userId`）。
- **权限点**：pet-social 新增菜单/路由按 RBAC 权限点控制可见性，code 沿用 `资源:动作`：`hall:read`（宠物大厅）、`walk:read`（约遛）、`me:read`（我的）、`admin:pet:read`（后台宠物管理）、`admin:walk:read`（后台约遛管理）；由 S01 种子脚本预置给「普通用户」（前三个）与「管理员」（全部）。
- **图片存储**：上传前置校验（jpg/png/webp、≤2MB），MVP 存本地磁盘 `uploads/`，URL 形如 `/uploads/{yyyyMM}/{uuid}.{ext}` 并做静态映射，DB 只存 URL；抽象 `StorageClient` 端口，后续可换对象存储。头像 1 张、相册 ≤30、动态 ≤9。
- **行政区划字典**：复用 identity 的 `region` 表（省/市/区）；宠物城市坐标默认继承主人省市区、可覆盖；约遛城市/区域下拉取 `region`，公园/具体位置为自由文本（或地图选点回填经纬度，本期只存文本）。
- **封禁账号**：举报「封禁」动作复用 identity 的 `user_account.status = DISABLED`（禁用即时踢下线，由 identity 的每请求读状态实现）。
- **站内通知**：社交/约遛事件触发后写 `notification` 表（MVP 同事务同步写，保证不丢）；前端轮询或收到后拉列表。

## 领域模型

领域对象先于数据库表：领域模型是业务事实的建模（聚合 / 实体 / 值对象 / 领域服务），表只是聚合的持久化载体，二者不是一一对应关系。删除、状态、数据归属、必填以已批准业务方案为准。

### 聚合与实体

| 聚合根 | 子实体 | 关键不变量 |
|---|---|---|
| Pet（宠物） | — | 种类/昵称/头像必填；昵称≤20、简介≤200、相册≤30 |
| Post（动态） | Comment（评论）、Like（点赞） | 文字+照片至少一项；照片≤9；评论≤500；评论可见性随动态 |
| Follow（关注） | — | 单向；被拉黑不可关注；状态 待审核/已关注/已拒绝 |
| WalkInvitation（约遛） | WalkSignup（报名）、WalkMessage（留言） | 仅狗发起；规模≤100；签到窗口；状态 7 态 |
| Report（举报） | — | 对象类型 宠物/动态/约遛；待处理→已处理 24h |
| Block（拉黑） | — | 宠物级/账号级；挡全部互动 |
| Notification（通知） | — | 未读→已读 |
| ChannelSubscription（频道订阅） | — | 账号级；订阅/取消 |

### 值对象

| 值对象 | 组成 | 所属聚合 |
|---|---|---|
| Species | 种类（狗/猫/其他） | Pet |
| Birthday | 生日（DATE，可空=未知）；档案页年龄由前端推导展示 | Pet |
| Gender | 公/母/未知 | Pet |
| Visibility | 公开/仅关注者/仅自己 | Post |
| Location | 城市 + 区域 + 公园/具体位置 | WalkInvitation |
| CheckInWindow | 活动时间 ± 1h | WalkInvitation |

### 领域服务

| 领域服务 | 职责 |
|---|---|
| RecommendationScorer | 兴趣分/新鲜度/热度打分 + 多样性重排 |
| WalkStateMachine | 约遛状态转移判定（含过期/爽约自动推进） |
| BlockGuard | 被拉黑方互动拦截 |

### 领域关系图（聚合 / 实体 / 值对象）

```mermaid
classDiagram
    direction LR
    class Pet {
        <<AggregateRoot>>
    }
    class Post {
        <<AggregateRoot>>
    }
    class Follow {
        <<AggregateRoot>>
    }
    class WalkInvitation {
        <<AggregateRoot>>
    }
    class Report {
        <<AggregateRoot>>
    }
    class Block {
        <<AggregateRoot>>
    }
    class Notification {
        <<AggregateRoot>>
    }
    class ChannelSubscription {
        <<AggregateRoot>>
    }
    class Comment
    class WalkSignup
    class WalkMessage
    class Species
    class Birthday
    class Gender
    class Visibility
    class Location
    class CheckInWindow

    Pet *-- Species
    Pet *-- Birthday
    Pet *-- Gender
    Post *-- Visibility
    Post *-- Comment : 评论
    Comment o-- Comment : 一级回复
    WalkInvitation *-- Location
    WalkInvitation *-- CheckInWindow
    WalkInvitation *-- WalkSignup : 报名
    WalkInvitation *-- WalkMessage : 留言
    Post --> Pet : author
    Follow --> Pet : follower/following
    WalkInvitation --> Pet : initiator
    WalkSignup --> Pet : pet
    Report ..> Pet : target(泛化)
    Report ..> Post : target(泛化)
    Report ..> WalkInvitation : target(泛化)
    Block --> Pet : targetPet
    Notification ..> Pet : ref
```

## 持久化模型（数据库）

领域聚合的持久化载体：聚合根一张表，子实体表外键回聚合根。Flyway `V4__init_social.sql` 接在 identity `V1~V3` 之后；主键 bigint 自增，通用 `created_at / updated_at`，删除用 `status` 软删（终态）。限界上下文 `com.fu.pets.social`。

| 表 | 关键列 | 说明 |
|---|---|---|
| `pet` | id, owner_id, species, nickname, avatar_url, breed, birthday, gender, album(json ≤30), hobbies(json), intro(200), neuter_vaccine, weight, adoption, city, follow_requires_approval, status(NORMAL/DELETED/OFFLINE) | 种类 DOG/CAT/OTHER；城市可空=继承主人；生日可空=未知，年龄由前端推导 |
| `post` | id, author_pet_id, text, photos(json ≤9), visibility(PUBLIC/FOLLOWERS/PRIVATE), status(NORMAL/DELETED/OFFLINE), like_count(冗余) | 可见性三档决定分发范围 |
| `post_comment` | id, post_id, author_pet_id, parent_id(可空，一级回复), content(500), status | parent 非空即回复 |
| `post_like` | id, post_id, pet_id, unique(post_id, pet_id) | 点赞幂等（存在即已赞） |
| `follow` | id, follower_pet_id, following_pet_id, status(PENDING/FOLLOWING/REJECTED), unique(follower,following) | 单向；需审核=待审核态 |
| `channel_subscription` | id, user_id, species, status(SUBSCRIBED/UNSUBSCRIBED), unique(user_id, species) | 频道订阅，账号级 |
| `walk_invitation` | id, initiator_pet_id, date_time, city, district, location, note, max_pets(≤100), status(RECRUITING/PENDING_CONFIRM/SUCCESS/FULFILLED/NO_SHOW/CANCELLED/EXPIRED) | 状态机见下 |
| `walk_signup` | id, invitation_id, pet_id, status(SIGNED/CONFIRMED/WITHDRAWN), unique(invitation_id, pet_id) | 报名/确认/撤回 |
| `walk_message` | id, invitation_id, pet_id, content | 邀约留言 |
| `report` | id, target_type(PET/POST/WALK), target_id, reporter_id, reason, status(PENDING/RESOLVED), resolution(OFFLINE/BAN/IGNORE) | 举报，24h 处理 |
| `block` | id, blocker_id, level(PET/ACCOUNT), target_pet_id, target_account_id, status(ACTIVE/REVOKED) | 两级拉黑 |
| `notification` | id, recipient_id, type, ref_type, ref_id, read | 通知 |

聚合→表映射：`pet` / `post` / `follow` / `walk_invitation` / `report` / `block` / `notification` / `channel_subscription` 各对应一个聚合根；`post_comment` / `post_like` 是 Post 聚合的子实体表；`walk_signup` / `walk_message` 是 WalkInvitation 聚合的子实体表。

## 模块化设计

后端在 `com.fu.pets.social` 单一限界上下文内采用 layer-first + presentation 结构：`presentation` 内部再细分 `controller` / `dto`（`dto.request` / `dto.response`）/ `mapper` 三层，`application` / `domain` / `infrastructure` 按 module（子域）分包；子域间只通过 application 端口（接口）交互，不跨子域直连对方的持久化。共享内核 `common` 只放枚举 / 错误码 / 图片上传，不放业务逻辑。

### 子域与包结构

| 子域 | 职责 | 依赖 |
|---|---|---|
| `pet` | 宠物档案增删改查、切换当前宠物 | 外部 identity（读 user_account / region） |
| `post` | 动态发布、点赞、评论/一级回复 | pet（作者）、follow（仅关注者可见）、moderation（拉黑拦截） |
| `follow` | 关注/粉丝列表、关注审核 | pet |
| `hall` | 频道、信息流、推荐打分、频道订阅 | post、follow、pet |
| `walk` | 约遛邀约/报名/确认/签到/留言 | pet、notification（写通知） |
| `moderation` | 举报、拉黑、下架/封禁 | pet/post/walk（被举报对象）、identity（封禁） |
| `notification` | 站内通知读写 | 无（依赖终点，被 follow/post/walk 写） |
| `admin` | 后台宠物/约遛/举报管理 | pet/walk/moderation（只读端口聚合） |
| `common` | 共享内核：枚举、错误码、校验 | 无 |

### 包结构（layer-first + presentation）

```text
com.fu.pets.social
├── FuPetsBackendApplication   # 主类（组件扫描根）
├── config/           # SecurityConfig / OpenApiConfig / WebConfig
├── identity/         # 账号鉴权上下文（feature-first 六边形：adapter.in / adapter.out / application / domain）
├── file/             # 文件上传（feature-first 六边形）
├── presentation/     # 入站适配器：controller / dto / mapper 三层
│   ├── controller/   #   全部 Controller + WalkExpiryScheduler（入站触发）
│   ├── dto/
│   │   ├── request/  #   全部 *Request
│   │   └── response/ #   全部 *Response
│   └── mapper/       #   domain 模型 → DTO 映射器（按资源一至多个）
├── application/      # 按 module 分包：pet/post/follow/hall/walk/moderation/notification/breed/admin
│   └── <module>/     #   service（用例实现）+ port/in（用例接口）+ port/out（仓储/跨子域端口）
├── domain/           # 按 module 分包（同上）：聚合/实体/值对象/领域服务
├── infrastructure/   # 按 module 分包（同上）：JPA 实体 + Repository 实现（数据库访问）
│   └── <module>/     #   未来外部 HTTP/Feign 客户端、MQ producer 也归此层（当前未用到，留位）
└── common/           # 共享内核：枚举 / 错误码 / 图片上传
```

依赖方向：`presentation → application → domain`，`application → infrastructure`（经 port.out），领域层不依赖任何框架 / 出站 / 入站适配器。`common` 被各层共享，本身不放业务逻辑。

### 模块依赖

```mermaid
graph TD
    pet[pet]
    follow[follow]
    post[post]
    hall[hall]
    walk[walk]
    moderation[moderation]
    notification[notification]
    admin[admin]
    identity[(identity 外部)]

    pet --> follow
    pet --> post
    pet --> walk
    follow --> post
    post --> hall
    follow --> hall
    pet --> hall
    post --> moderation
    walk --> moderation
    pet --> moderation
    follow --> notification
    post --> notification
    walk --> notification
    admin --> pet
    admin --> walk
    admin --> moderation
    pet -.-> identity
    moderation -.-> identity
```

依赖方向自上而下，`notification` 与 `admin` 只被依赖、不反向依赖业务子域，避免环。`post → follow` 仅用于「仅关注者」可见性判断，实现为 `follow` 提供的只读端口。

### 前端模块

前端按功能分包：`views/{hall, publish, pet, walk, notice, admin}`、`api/{pet, post, follow, hall, walk, moderation, notification, admin}`、`stores/`（当前宠物上下文、频道订阅态）；复用 `components/common`（后台场景 `BaseTable`/`AppIcon`）并新增卡片类组件（动态卡、宠物卡、约遛卡）。

## 核心业务流程

### 推荐频道排序（规则打分，MVP）

1. 候选集：`post` 中 `status=NORMAL` 且 `visibility=PUBLIC`、作者未被当前用户拉黑（不排除已关注宠物）。
2. Score = 兴趣分(0–50) + 新鲜度分(0–30) + 热度分(0–20)：
   - 兴趣分：作者宠物 `species` 命中名下宠物种类 +30、订阅频道种类 +15、互动历史种类 +5，封顶 50；
   - 新鲜度分：发布 24h 内 30，此后每 24h 减半；
   - 热度分：有效热度 H =（点赞×1 + 评论×4）× e^(-0.15×天数)，归一化 `热度分 = min(20, 4×ln(1+H))`（log 缩放）。
3. 多样性重排：按 Score 排序后每 5 条强制插 1 条「非主兴趣种类且未关注过」的动态，前 20 条探索 ≥20%。
4. 冷启动（无兴趣信号）：去掉兴趣分，按热度 + 新鲜度排序，探索配额 30%。
5. 实现：MVP 在读取时 SQL/内存计算（数据量小）；留接口给后续离线批算。权重走配置。

```mermaid
sequenceDiagram
    participant C as 前端
    participant F as FeedController
    participant S as RecommendService
    participant DB as 数据库
    C->>F: GET /feed/recommend
    F->>S: recommend(userId, 当前宠物)
    S->>DB: 取兴趣信号(名下种类/订阅/互动历史)
    S->>DB: 取候选(status=NORMAL, PUBLIC, 未拉黑)
    S->>S: 算 Score = 兴趣分 + 新鲜度分 + 热度分
    S->>S: 多样性重排(每5条插1条探索)
    S-->>F: 排序后动态列表
    F-->>C: {code:0, data:[...]}
```

### 约遛状态机

- 招募中 →(报名) 待确认 →(发起人确认) 组局成功 →(窗口内双方签到) 已履约。
- 招募中/待确认/组局成功 →(发起人取消，不限时) 已取消。
- 招募中 →(时间到未组局，定时任务) 已过期。
- 待确认 →(报名全撤回) 招募中；组局成功 →(签到前撤回) 招募中。
- 组局成功 →(窗口关未签且未撤回，定时任务) 已爽约。
- 签到窗口 = `date_time ± 1h`；「过期」「爽约」由定时任务（每分钟扫描）自动推进；非法转换返回 `50005`。

```mermaid
stateDiagram-v2
    [*] --> 招募中
    招募中 --> 待确认: 报名
    招募中 --> 已取消: 发起人取消
    招募中 --> 已过期: 定时·时间到未组局
    待确认 --> 招募中: 报名全撤回
    待确认 --> 组局成功: 发起人确认
    待确认 --> 已取消: 发起人取消
    组局成功 --> 招募中: 签到前撤回
    组局成功 --> 已履约: 双方窗口内签到
    组局成功 --> 已爽约: 定时·窗口关未签
    组局成功 --> 已取消: 发起人取消
    已履约 --> [*]
    已爽约 --> [*]
    已取消 --> [*]
    已过期 --> [*]
```

```mermaid
sequenceDiagram
    participant P as 参与者
    participant I as 发起人
    participant W as WalkService
    participant T as 定时任务
    P->>W: 报名 signups
    W->>W: 招募中 → 待确认
    I->>W: 确认报名
    W->>W: 待确认 → 组局成功
    T->>W: 扫描·窗口关未签 → 已爽约
    P->>W: 签到 checkin
    I->>W: 签到 checkin
    W->>W: 双方签到 → 已履约
```

### 关注审核流

- 默认直接 FOLLOWING；对方 `follow_requires_approval=true` 时 PENDING → 同意 FOLLOWING / 拒绝 REJECTED / 申请人撤回（删行）。
- 关注列表/粉丝列表按当前宠物（`follower_pet_id` / `following_pet_id`）。

### 举报审核 → 下架 / 封禁

- 举报 PENDING；管理员 `resolve`：下架=对象 `status=OFFLINE`（公开侧不可见，后台可见）；封禁=调 identity 把对象归属账号 `status=DISABLED`；忽略=不改变。
- 处理时效 24h 为目标值（SLA），MVP 不做超时自动标记，举报保持「待处理 / 已处理」两态。

```mermaid
sequenceDiagram
    participant U as 用户
    participant A as 管理员
    participant M as ModerationService
    participant I as identity(账号)
    U->>M: POST /reports
    M->>M: 生成 report(PENDING)
    A->>M: POST /admin/reports/{id}/resolve
    alt 下架
        M->>M: target.status = OFFLINE
    else 封禁
        M->>I: 禁用归属账号(status=DISABLED)
    else 忽略
        M->>M: resolution = IGNORE
    end
    M-->>A: 处理结果
```

## 关键架构决策

1. **单一 `social` 限界上下文**，内部子域分包，不复用 identity 的表；跨域只通过 identity 的 `user_account`/`region` 读 + 封禁写。
2. **图片本地/对象存储 + DB 存 URL**，上传前置校验（格式/大小），不引入独立媒体服务。
3. **推荐用规则打分**（可配置权重），不做 ML 模型；多样性用应用层重排，不用向量检索。
4. **约遛过期/爽约用定时任务推进**，签到窗口由请求时间判定，不引入分布式延迟队列。
5. **通知同事务同步写**（MVP），保证事件不丢；后续量大再异步。
6. **软删除统一为 `status` 列**（DELETED/OFFLINE 终态），不做物理删除；关系类用状态机。
7. **图片格式/大小、字段长度等校验在 presentation 层统一拦截**，错误码见上表。
8. **现有 item/todo 代码去留**：后端 `todo` 模块（六边形示例）已删除（增量迁移 `V9` drop todo 表，`V1` 保留以维持 Flyway 校验历史），孤儿权限点 `item:read` 及其 `role_permission` 关联已由增量迁移清理；前端旧 `ItemsView` / `DashboardView` 及对应 API / MSW mock / i18n 已删除，由宠物大厅作为新首页。

## 通用能力复用

### 复用已有能力（不重复建设）

| 已有能力（来自 user-auth / 基础设施） | 本期复用点 |
|---|---|
| 鉴权（JWT access + 不透明 refresh + 每请求读 DB） | 全部接口登录态 |
| 统一响应信封 `{code,message,data}` + 全局异常 | 全部接口 |
| 用户账号 / 角色 / 权限（RBAC） | 后台管理权限、举报「封禁」= 禁用账号 |
| `region` 行政区划字典 + 前端三级级联 | 宠物城市坐标、约遛城市/区域下拉、后台区域筛选 |
| 用户 / 角色 / 权限管理 | 后台「用户管理」二级菜单（沿用，不改） |
| 图片校验（jpg/png/webp ≤2MB）+ 头像上传 | 宠物头像 / 相册、动态照片（规则一致） |
| 前端 HTTP 层（token 刷新 + 统一解包） | 全部前端接口调用 |
| 前端 `BaseTable` / `AppIcon` | 后台管理列表 |

### 本期抽为通用能力（供后续 feature 复用）

| 能力 | 抽取方式 | 未来复用方 |
|---|---|---|
| 文件 / 图片上传 | 抽 `common` 上传组件（格式/大小校验 + 对象存储 + 返回 URL），头像/相册/动态共用一套 | 圈子封面、帖子图片 |
| 站内通知 | `notification` 已独立子域，做成通用「通知中心」（事件→通知模板），不绑死社交语义 | 圈子通知、系统通知 |
| 内容审核（举报 / 下架 / 封禁） | `moderation` 用 `target_type + target_id` 泛化，审核动作与对象解耦 | 圈子帖子 / 评论举报 |
| 品种字典 | 品种做通用参考数据（数据脚本预置，同 `region`），不硬编码在 pet 子域 | 圈子按品种分类、后台筛选 |

### 暂不抽、留观察

- **点赞 / 评论 / 关注**：当前绑定宠物语义（pet→post / pet→pet），MVP 不强行泛化；若后续「圈子帖子」也要点赞评论，再把 target 泛化成通用「互动」能力。
- **推荐打分 / 多样性重排**：MVP 规则打分先落在 `hall`，把「召回→打分→重排」拆成接口边界；若后续圈子也推荐，再抽成通用「推荐框架」。
