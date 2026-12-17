# Offer、发函与实际入职

适用角色：当前负责 HR 办理 Offer、发函、到岗；其他角色按原权限读取，不能代候选人确认。

## 用户说法 → 调用链

→ 表示依赖前一步结果，∥ 表示互不依赖、可同一步调用。链内准备已有效或回执已给下一步必要字段时跳过重复写入；读回仅用于缺少必要状态、版本或结果未知的核实。

| 用户在说什么 | 角色 | 调用链 | 写入 |
| --- | --- | --- | --- |
| 创建普通Offer条款 | HR | search_applications → create_offer | create_offer |
| 修改Offer条款或预计入职日期 | HR | search_offers → get_offer → update_offer | update_offer |
| 生成模板发函草稿 | HR | search_offers → get_offer_dispatch_context → create_offer_dispatch | create_offer_dispatch |
| 修改发函正文及字段 | HR | search_offers → list_offer_dispatches → get_offer_dispatch → update_offer_dispatch | update_offer_dispatch |
| 确认正式邮件发送 | HR | search_offers → list_offer_dispatches → get_offer_dispatch → confirm_offer_dispatch_sent | confirm_offer_dispatch_sent |
| 发函结果未知后核实 | HR | get_offer_dispatch → get_offer_dispatch_events | 只读 |
| 取消待发函草稿 | HR | search_offers → list_offer_dispatches → get_offer_dispatch → cancel_offer_dispatch | cancel_offer_dispatch |
| 催候选人回复Offer | HR | search_offers → get_offer → remind_offer_response | remind_offer_response |
| 记录公司撤回Offer | HR | search_offers → get_offer → record_offer_outcome | record_offer_outcome |
| 跟进候选人本人接受或拒绝 | HR | search_offers → get_offer → get_application_notification_timeline | 只读 |
| 人工记录Offer已过期 | HR | search_offers → get_offer → record_offer_outcome | record_offer_outcome |
| 补录实际到岗 | HR | search_offers → get_offer → update_offer | update_offer |
| 确认疑似未到岗为真实未到岗 | HR | search_offers → get_offer → confirm_offer_no_show | confirm_offer_no_show |
| 治理核对Offer及发函事件 | ADMIN | search_offers → get_offer → list_offer_dispatches → get_offer_dispatch_events | 只读 |

## 跨工具取值

写入字段默认按 writes.md「字段默认规则」取值，名字能对上的编号直接取对应查询结果。下面只列名字对不上、容易拿错或有特殊语义的。

- `update_offer`：actualStart 按上海时区把用户说的实际入职日期转成当日 +08:00 零点，不用预期入职日代替
- `create_offer_dispatch`：templateId 取 `get_offer_dispatch_context.templates` 中适用模板，不猜
- `update_offer_dispatch`：提交完整草稿；用户没改的收件人、主题、正文和 fields 各项，原样取 `get_offer_dispatch` 的当前值回传，不清空
- `update_offer_dispatch`、`confirm_offer_dispatch_sent`、`cancel_offer_dispatch`：expectedRevision 取 `get_offer_dispatch.revision`（发函草稿的修订号，不是简历接入的 expectedRevision）
- `confirm_offer_dispatch_sent` 调用即**真实发出正式邮件**，不是登记「已经发过」。只有用户明确要求现在发出才调用
- 入职日期分两个字段：预计入职 `expectedStart`（`create_offer` / `update_offer`）、实际到岗 `actualStart`（只在用户说人已到岗时写，会同步申请进入已入职）。用户只说「入职日期」时按语境判断，判断不了就问是预计还是已到岗
- 薪资在不同工具里形式不同：Offer 条款 `salary`、`probationSalary` 是文字，照录用户原话（含月薪/年薪、税前等说法）；发函 `fields.monthlySalaryYuan`、`fields.dailySalaryYuan`、`fields.probationSalaryYuan`、`fields.monthlyBonusYuan` 是**整数元**，月薪和日薪是两个字段。用户说「1.5万」只能换算成 15000 填月薪；没说按月还是按日、或单位不清时先问，不猜
- `create_offer_dispatch`：emailSubject、emailBody 必填，照录用户原话。模板返回的默认主题和正文只是候选：可以展示给用户，用户明确说沿用后才能填入；用户没给也没选定就先问，不自拟、不直接照抄模板

### get_offer 的核实字段与权限

当前负责HR按原FULL可见性读取level/location/salary/bonusAndOtherCompensation/probation/probationSalary/expectedStart/validUntil/hrNotes及version=updatedAt；ADMIN不新增条款字段。

## 写入前置

- **create_offer**：先读 `search_applications` / `get_application`；当前负责HR；申请OFFER_PENDING_CONFIRMATION、完成最终面试且没有Offer；条款来自用户；不能用创建绕过已存在版本。
- **update_offer**：先读 `get_offer`；当前负责HR；非终态可改条款；已接受仅可改预计入职；actualStart只在已接受/已过期且未记录时按用户实际日期保存。
- **create_offer_dispatch**：先读 `get_offer_dispatch_context`；当前负责HR；Offer仍待候选人确认，原context允许发函且模板适用，草稿材料完整。
- **update_offer_dispatch**：先读 `get_offer_dispatch`；当前负责HR；草稿仍可编辑且Offer非终态，expectedRevision匹配；完整未变字段沿用刚读取原值。
- **confirm_offer_dispatch_sent**：先读 `get_offer_dispatch`；当前负责HR；发函草稿READY且expectedRevision匹配，附件/正文齐全、Offer和申请仍可发、无当前待处理发函请求；未知绝不重发。
- **cancel_offer_dispatch**：先读 `get_offer_dispatch`；当前负责HR；未发送且原状态允许取消，expectedRevision匹配，用户取消理由完整。
- **remind_offer_response**：先读 `get_offer`；当前负责HR；Offer已确认且尚未答复、未结束且有渠道；每次可能新通知，未知不自动重放。
- **record_offer_outcome**：先读 `get_offer`；当前负责HR；原状态允许公司撤回/过期，不能代候选人接受拒绝；撤回需用户原因，过期必须符合原到期条件。
- **confirm_offer_no_show**：先读 `get_offer`；当前负责HR；候选人已接受且actualStart为空；未到岗事实和内部原因由用户明确提供，不依据预计日期自动判定。

## 未知时核实与边界

- **创建普通Offer条款**：结果未知时按 get_offer 核实；当前负责HR用get_offer的可编辑条款和version=updatedAt核实；ADMIN保持摘要
- **修改Offer条款或预计入职日期**：结果未知时 get_offer。读get_offer核实条款；若修改前dispatchStatus已有有效草稿且本次条款使其失效，按需list_offer_dispatches核实；不默认查询模板或候选通知。
- **生成模板发函草稿**：结果未知时 get_offer_dispatch。get_offer_dispatch核实草稿状态/版本；用户明确预览PDF时另用`get_offer_dispatch_document`，不把生成当发函。
- **修改发函正文及字段**：结果未知时 get_offer_dispatch。get_offer_dispatch核实新版本及正文；用户明确预览PDF时另用`get_offer_dispatch_document`。
- **确认正式邮件发送**：结果未知时按 get_offer_dispatch → get_offer_dispatch_events 核实；READY且相同revision；操作名沿历史命名，实际触发正式邮件；事件不是收件人已读。
- **发函结果未知后核实**：直接核实原dispatchId及邮件事件；原ID丢失时先只读定位并确认同一发函，不另建草稿。
- **取消待发函草稿**：结果未知时按 get_offer_dispatch 核实；expectedRevision来自原草稿；已成功发出不可当草稿取消。
- **催候选人回复Offer**：结果未知时按 get_application_notification_timeline 核实；催办不替代候选人本人接受/拒绝；时钟/未回复不是拒绝。
- **记录公司撤回Offer**：结果未知时按 get_offer → get_application_notification_timeline 核实；status=COMPANY_WITHDRAWN；内部原因必填；候选人接受后仅允许按未到岗规则撤回，不代候选人拒绝。
- **跟进候选人本人接受或拒绝**：员工只读候选人决定，不代替本人写接受；后续资料提交链按真实结果继续。
- **人工记录Offer已过期**：结果未知时按 get_offer → get_application_notification_timeline 核实；status=EXPIRED；只在原状态允许且用户明确时记录；候选人不能再接受过期版本，延期应在到期前发布新版本，不改成公司撤回。
- **补录实际到岗**：结果未知时按 get_offer → get_application 核实；actualStart用用户确认日期，上海零点转换；无记录不等于未到岗。
- **确认疑似未到岗为真实未到岗**：结果未知时按 get_offer → get_application_history 核实；只限ACCEPTED且无actualStart；公司撤回原因必填；对外结束须另发发布链。
- **治理核对Offer及发函事件**：草稿/事件核实无需下载PDF；用户明确预览原文时再`get_offer_dispatch_document`。

候选人本人签署、接受或拒绝使用本人入口；不开放通用重发或任意收件人替换。发送受理不能推导候选人已读、接受或已确认。

## 细则

### 常用说法

| 用户在说什么 | 调用 | 不要做 |
| --- | --- | --- |
| Offer 列表 / 详情 | `search_offers` / `get_offer` |  |
| 录入 / 修改 Offer | `create_offer` / `update_offer` | 职级地点薪酬必须用户原文；先 Offer 也须采集已交 |
| 记录入职 / 已到岗 | `search_offers` → `get_offer` → `update_offer` 的 `actualStart` | 不用申请状态纠正代替到岗事实；日期来自用户 |
| 催 Offer 回复 / 撤回 / 过期 | `remind_offer_response` / `record_offer_outcome` / `confirm_offer_no_show` | 不能替候选人接受或拒绝 |
| 准备发函 / 确认代发 / 取消草稿 | `create_offer_dispatch` → `confirm_offer_dispatch_sent`；取消 `cancel_offer_dispatch` | 生成草稿不等于已发出 |
| 查看 Offer 函件 / 发函记录 | `search_offers` → `list_offer_dispatches` → `get_offer_dispatch_document` | 链接最长 5 分钟 |

### 实际入职

定位真实 `offerId` 并读 `get_offer`，用 `update_offer.actualStart` 记录到岗，由原服务同步申请流程。完全没给实际日期时先问；「今天」「昨天」或具体日期已是有效事实，由你按上海时区当天零点转换为带偏移的 ISO 时间，不默认预计入职日或今天。不用 `preview_application_status_change` / `confirm_application_status_change` 代替正常入职登记。版本冲突先读最新事实，不原样盲重试；未保存就明确未保存。

### 登记实际上岗日期

用户要求记录实际入职时，先核实申请和对应 Offer，用 update_offer 的 actualStart 记录到岗事实，由业务服务同步申请阶段；人工状态纠正不能代替实际入职登记。缺少真实入职日期时先问日期，不能默认今天或使用预计入职日期；用户已明确“今天/昨天”等日期时，按上海时区换算。只给日期无需追问时分，按上海时区该日零点传入带时区的 ISO 时间。日期转换属于内部调用细节，回复只询问或确认用户的实际入职日期，不介绍 ISO 格式、时区偏移或零点编码。
