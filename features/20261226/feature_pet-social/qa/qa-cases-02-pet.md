---
status: draft
---

# 质量用例 · 宠物档案管理（S02）+ 品种主数据（S13）

本文件落本迭代 `features/20261226/feature_pet-social/qa/`，与计划同目录，只维护一份。

- 计划：`qa/qa-plan.md`
- feature / Story：pet-social / S02 宠物档案管理、S13 品种主数据 + 种类扩展

测业务场景与可观察结果。不测实现细节。全量再验：不因开发自动化已绿而省略。

## 从 AC / 失败分支展开（每条命题勾选）

| 命题（Story + AC 或错误码） | 主成功 | 等价类/代表值 | 边界值 | 合法转移 | 非法转移 | 权限/归属 | 幂等 | API 用例号 | 功能用例号或 N/A |
|---|---|---|---|---|---|---|---|---|---|
| S02 AC1 建档成功 | ☑ | ☑ 其他种类+品种 | ☑ 城市缺省 | N/A | N/A | ☑ 登录态 | N/A | TC-A-02-01 | TC-F-02-01 |
| S02 AC2 建档必填缺失 | ☑ | ☑ 缺种类/昵称/头像各代表 | N/A | N/A | N/A | N/A | N/A | TC-A-02-02 | TC-F-02-01 |
| S02 AC3 字段校验（20004/05/06/02/03） | ☑ | ☑ 昵称/简介/相册/图片 | ☑ 21字/201字/31张/2MB | N/A | N/A | N/A | N/A | TC-A-02-03 | TC-F-02-01 |
| S02 AC4 编辑与查看（主人/非主人） | ☑ | ☑ 主人/非主人 | N/A | N/A | N/A | ☑ 跨归属编辑 | N/A | TC-A-02-04/05 | TC-F-02-02 |
| S02 AC5 删除与切换（20007） | ☑ | ☑ 当前/非当前宠物 | N/A | ☑ 删除非当前 | ☑ 删除当前 | ☑ 切换归属 | N/A | TC-A-02-06/07/08 | TC-F-02-03 |
| 错误码 10002 无权限（非主人编辑） | ☑ | N/A | N/A | N/A | N/A | ☑ 跨归属 | N/A | TC-A-02-05 | TC-F-02-02 |
| 错误码 10003 不存在（删除后 GET） | ☑ | N/A | N/A | N/A | N/A | N/A | N/A | TC-A-02-07 | N/A（无界面） |
| 错误码 10004 参数（非法枚举） | ☑ | ☑ species/gender 非法值 | N/A | N/A | N/A | N/A | N/A | TC-A-02-09 | N/A（前端预校验，权威在后端） |
| S13 AC1 种类枚举 10 类（去 OTHER） | ☑ | ☑ 10 类合法值 + OTHER 非法 | N/A | N/A | N/A | N/A | N/A | TC-A-13-01 | TC-F-13-01 |
| S13 AC2 品种查询（按种类） | ☑ | ☑ 非法 species | N/A | N/A | N/A | ☑ 未登录 | N/A | TC-A-13-02 | TC-F-13-02 |
| S13 AC3 品种查询（全部） | ☑ | N/A | ☑ 全量 162 条 | N/A | N/A | N/A | N/A | TC-A-13-03 | N/A（无界面） |
| S13 AC4 建档表单 10 项 + 品种级联 | ☑ | ☑ 切换种类清空 | N/A | N/A | N/A | N/A | N/A | N/A | TC-F-13-02 |
| S13 AC5 种类文案/表情 10 类 | ☑ | N/A | N/A | N/A | N/A | N/A | N/A | N/A | TC-F-13-01 |

## API 用例

### TC-A-02-01：建档成功，城市缺省继承主人省市区

- Story / AC 或错误码：S02 AC1
- 类型：API
- 展开来源：主成功 / 等价类 / 边界
- Given 一个已登录用户（主人省市区已设）
- When `POST /api/pets` 提交 `{species:"DOG", nickname:"旺财", avatar:"/uploads/.../x.jpg"}` 及可选字段，不填 city
- Then 返回 `{code:0}`，档案 `status=NORMAL`、nickname 已 trim、city 继承主人省市区；填写 city 时以填写的为准

### TC-A-02-02：建档缺种类/昵称/头像 → 20001

- Story / AC 或错误码：S02 AC2 + 错误码 20001
- 类型：API
- 展开来源：等价类
- Given 已登录用户
- When 分别提交缺 species、缺 nickname、缺 avatar 的建档请求
- Then 均返回 `{code:20001}`（请补充种类/昵称/头像）

### TC-A-02-03：字段超限与图片格式 → 20004/20005/20006/20002

- Story / AC 或错误码：S02 AC3 + 错误码 20004/20005/20006/20002
- 类型：API
- 展开来源：等价类 / 边界
- Given 已登录用户
- When 分别提交：昵称 21 字、简介 201 字、相册 31 张、头像 URL 扩展名 `.gif`
- Then 分别返回 `{code:20004}` / `{code:20005}` / `{code:20006}` / `{code:20002}`（单张 >2MB 的 20003 由 S01 上传端点拦截，见 TC-A-01-04）

### TC-A-02-04：主人可见私有字段、非主人仅公开字段

- Story / AC 或错误码：S02 AC4
- 类型：API
- 展开来源：等价类（主人/非主人）
- Given 宠物 P 属于用户 A；用户 B 查看
- When 主人 A `GET /api/pets/{id}`；非主人 B `GET /api/pets/{id}`
- Then A 可见私有字段（weight/neuterVaccine/adoption）；B 的响应中这三项为 null，仅见公开字段

### TC-A-02-05：主人编辑生效、非主人编辑被拒

- Story / AC 或错误码：S02 AC4 + 错误码 10002
- 类型：API
- 展开来源：权限/归属
- Given 宠物 P 属于用户 A
- When 主人 A `PUT /api/pets/{id}` 修改昵称；非主人 B `PUT /api/pets/{id}`
- Then A 的修改保存生效；B 返回 `{code:10002}`（无权限）

### TC-A-02-06：删除非当前宠物成功、删除当前宠物 → 20007

- Story / AC 或错误码：S02 AC5 + 错误码 20007
- 类型：API
- 展开来源：合法/非法转移
- Given 用户 A 有两只宠物，P1 为当前宠物、P2 非当前
- When `DELETE /api/pets/{P2}?current=false`；`DELETE /api/pets/{P1}?current=true`
- Then 删 P2 成功；删当前宠物 P1 返回 `{code:20007}`（当前宠物不能删除，请先切换）

### TC-A-02-07：删除后再查看 → 10003

- Story / AC 或错误码：错误码 10003
- 类型：API
- 展开来源：主成功（资源生命周期）
- Given 已删除的宠物 P
- When `GET /api/pets/{id}`
- Then 返回 `{code:10003}`（资源不存在）

### TC-A-02-08：切换当前宠物校验归属

- Story / AC 或错误码：S02 AC5
- 类型：API
- 展开来源：权限/归属
- Given 宠物 P 属于用户 A
- When 主人 A `POST /api/pets/{id}/switch`；用户 B `POST /api/pets/{id}/switch`
- Then A 切换成功并返回档案；B 返回 `{code:10002}`（非归属不可切换）

### TC-A-02-09：非法枚举 → 10004

- Story / AC 或错误码：错误码 10004
- 类型：API
- 展开来源：等价类（非法代表值）
- Given 已登录用户
- When 建档提交 `species:"DINOSAUR"` 或 `gender:"UNKNOWN_GENDER"`
- Then 返回 `{code:10004}`（参数错误），不落 50000 兜底

### TC-A-13-01：种类枚举接受 10 类、拒绝 OTHER

- Story / AC 或错误码：S13 AC1
- 类型：API
- 展开来源：等价类
- Given 已登录用户
- When 建档/解析分别提交 `DOG/CAT/BIRD/FISH/RABBIT/RODENT/TURTLE/REPTILE/AMPHIBIAN/EXOTIC` 与 `OTHER`
- Then 10 类合法值接受；`OTHER` 返回 `{code:10004}`

### TC-A-13-02：按种类查询品种、非法 species → 10004

- Story / AC 或错误码：S13 AC2 + 错误码 10004
- 类型：API
- 展开来源：等价类
- Given 已登录用户
- When `GET /api/breeds?species=DOG`；`GET /api/breeds?species=OTHER`
- Then 前者返回 DOG 类品种（每条含 groupName/name/alias/popularity/species，约 48 条）；后者返回 `{code:10004}`

### TC-A-13-03：无参查询全部品种

- Story / AC 或错误码：S13 AC3
- 类型：API
- 展开来源：主成功 / 边界
- Given 已登录用户
- When `GET /api/breeds`（无 species 参数）
- Then 返回全部 162 条品种，按 id 升序

## 功能用例

### TC-F-02-01：添加宠物——空表单提示、填全进入档案页

- Story / AC：S02 AC1/AC2/AC3
- 类型：功能
- 展开来源：主成功 / 等价类
- 自动化：可 Playwright
- Given 已登录用户进入「我的 > 宠物列表」点「添加宠物」
- When 空表单提交；或填种类/昵称/头像（+可选字段）后提交
- Then 空表单提示「请补充种类/昵称/头像」；填全保存成功进入档案页，档案页展示所填字段

### TC-F-02-02：主人编辑生效、非主人只读（无编辑入口）

- Story / AC：S02 AC4
- 类型：功能
- 展开来源：等价类（主人/非主人）
- 自动化：可 Playwright
- Given 主人打开自己宠物档案页；他人打开该宠物档案页
- Then 主人视角有编辑/删除/「设为当前宠物」入口，编辑保存后生效；他人视角无这些入口（只读）

### TC-F-02-03：删除二次确认、删除当前宠物被拦

- Story / AC：S02 AC5
- 类型：功能
- 展开来源：合法/非法转移
- 自动化：可 Playwright
- Given 用户有当前宠物 P1 与非当前宠物 P2
- When 对 P2 点「删除」并二次确认；对 P1 点「删除」
- Then P2 从列表移除；P1 提示「当前宠物不能删除，请先切换」，未被删除

### TC-F-13-01：建档表单种类下拉 10 项（无 OTHER）

- Story / AC：S13 AC5 + AC4
- 类型：功能
- 展开来源：等价类
- 自动化：可 Playwright
- Given 打开添加/编辑宠物表单
- When 展开种类下拉
- Then 展示 10 项（犬🐶 猫🐱 鸟🦜 鱼🐠 兔🐰 鼠类🐹 龟🐢 爬宠🦎 两栖🐸 异宠🦔），无「其他/OTHER」

### TC-F-13-02：品种级联下拉，切换种类清空品种

- Story / AC：S13 AC4
- 类型：功能
- 展开来源：主成功 / 等价类
- 自动化：可 Playwright
- Given 建档/编辑表单
- When 选种类「犬」→ 品种下拉；再切换种类为「猫」
- Then 品种下拉由 `GET /api/breeds?species=` 填充、可留空；切换种类后已选品种被清空

## 自检

- 展开表每行：适用维度均有用例号，N/A 已写原因（无状态机→转移维度 N/A；无界面→功能 N/A）
- 每条用例可追溯到 S02/S13 AC 或错误码 10002/10003/10004/20001/20002/20004/20005/20006/20007
- 不测实现（不断言私有字段 JSON 结构/SQL）
- 功能用例均标注自动化可行性
