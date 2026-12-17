# 录用路径、征询与人事审批

适用角色：当前负责 HR 办理路径、征询、人事审批和交接；本人获准接收人填写本人征询意见。

## 用户说法 → 调用链

→ 表示依赖前一步结果，∥ 表示互不依赖、可同一步调用。链内准备已有效或回执已给下一步必要字段时跳过重复写入；读回仅用于缺少必要状态、版本或结果未知的核实。

| 用户在说什么 | 角色 | 调用链 | 写入 |
| --- | --- | --- | --- |
| 向原固定确认人征询拟条件 | HR | search_applications → list_application_interviews → get_interview → send_hiring_terms_consultation | send_hiring_terms_consultation |
| 核对所有征询意见 | HR | search_applications → get_hiring_terms_consultations | 只读 |
| 选择先背调路径 | HR | search_applications → list_application_interviews → get_interview → get_application → choose_hiring_path | choose_hiring_path |
| 选择先Offer路径 | HR | search_applications → list_application_interviews → get_interview → get_application → choose_hiring_path | choose_hiring_path |
| 保存录用资料草稿 | HR | search_applications → get_hiring_approval_context → save_hiring_approval_draft | save_hiring_approval_draft |
| 提交创建CoreHR待入职 | HR | search_applications → get_hiring_approval_context → save_hiring_approval_draft → submit_hiring_approval | save_hiring_approval_draft、submit_hiring_approval |
| 确认人事交接完成 | HR | search_applications → get_hiring_approval_context → complete_hiring_hr_handoff | complete_hiring_hr_handoff |
| 读取本人拟条件并提交通过意见 | INTERVIEWER | get_my_hiring_terms_consultations → submit_hiring_terms_opinion | submit_hiring_terms_opinion |
| 本人征询不通过 | INTERVIEWER | get_my_hiring_terms_consultations → submit_hiring_terms_opinion | submit_hiring_terms_opinion |
| 治理读取拟录用征询 | ADMIN | search_applications → get_hiring_terms_consultations | 只读 |

## 跨工具取值

写入字段默认按 writes.md「字段默认规则」取值，名字能对上的编号直接取对应查询结果。下面只列名字对不上、容易拿错或有特殊语义的。

- `send_hiring_terms_consultation`：主管、部门用 managerName、departmentName 传用户原话，由服务端核实，不向用户要编号
- `save_hiring_approval_draft`：form 里的部门、负责人只从 `get_hiring_approval_context.corehrOptions` 及 manager 中匹配用户指定的项
- `submit_hiring_approval`：revision 取刚保存草稿回执的 revision；已有可提交草稿时取 `get_hiring_approval_context.revision` 并核实 canSubmit
- 薪资：录用征询 `send_hiring_terms_consultation.salary` 是文字，照录原话；审批表 `form.salaryYuan`（月薪）、`form.monthlyBonusYuan`（月度奖金）、`form.probationSalaryYuan`（试用期月薪）是整数元。用户说月薪「1.5万」填 15000；用户说的是年薪、日薪或单位不清时先问，不自己折算，也不按岗位或简历推算

### get_interview 的核实字段与权限

internalHrNote仅当前负责HR；minutesUrl和minutesSource.autoPullEnabled沿原纪要权限，开关不等于导入来源已验证。

### get_hiring_approval_context 的核实字段与权限

当前负责HR读取corehrCreate.preHireId/status/updatedAt和handoffNotification.records；只对当次CoreHR业务键查询持久通知，缺记录不能证明未发送。

## 写入前置

- **send_hiring_terms_consultation**：先读 `get_interview`；当前负责HR；申请仍OFFER_PENDING_CONFIRMATION；固定接收人配置有效；职级薪资主管部门来自用户。
- **choose_hiring_path**：先读 `get_application`, `get_interview`；当前负责HR；末轮正式通过，候选结果OFFER_DISCUSSION已生效、申请HIRING_PATH_PENDING；未发布则先走发布链并等待生效，不能跳过。
- **save_hiring_approval_draft**：先读 `get_hiring_approval_context`；当前负责HR；canManage且revision匹配，表单来自用户已核实事实，状态允许准备录用资料。
- **submit_hiring_approval**：先读 `get_hiring_approval_context`；准备 `save_hiring_approval_draft.revision`；当前负责HR；先保存草稿后使用写回canSubmit/revision，表单齐全；已有CoreHR/审批请求或结果未知须核实，不能重复提交。
- **complete_hiring_hr_handoff**：先读 `get_hiring_approval_context`；当前负责HR；审批已通过且canCompleteHrHandoff，revision匹配，用户明确实际交接已完成。
- **submit_hiring_terms_opinion**：先读 `get_my_hiring_terms_consultations`；本人为当次征询接收人、PENDING且申请仍在征询阶段；expectedConsultationId与interviewId来自同条快照，重发后旧快照不可用。

- **提交创建CoreHR待入职的补充条件**：当前负责HR；先保存草稿后使用写回canSubmit/revision，表单齐全；已有CoreHR/审批请求或结果未知须核实，不能重复提交。

## 未知时核实与边界

- **向原固定确认人征询拟条件**：结果未知时 get_hiring_terms_consultations。用get_interview.canSendHiringTermsConsultation核实申请仍允许发征询；接收人由原服务固定。
- **核对所有征询意见**：逐接收人看条件/意见/备注；不以最后一人回复代替全员。
- **选择先背调路径**：结果未知时按 get_application → list_background_check_tasks 核实；get_application.hiringPath和selectedAt核实已保存路径
- **选择先Offer路径**：结果未知时按 get_application → list_background_check_tasks 核实；get_application.hiringPath和selectedAt核实已保存路径
- **保存录用资料草稿**：结果未知时按 get_hiring_approval_context 核实；revision取上下文；组织人员取corehrOptions及manager，敏感证件不入普通对话/日志。
- **提交创建CoreHR待入职**：结果未知时 get_hiring_approval_context。保存回写canSubmit/revision即可继续；canSubmit非true时停止并按需重读context找缺项，禁止重复创建CoreHR。
- **确认人事交接完成**：结果未知时按 get_hiring_approval_context 核实；hrHandoffStatus/CompletedAt是核实事实；不推定已实际到岗。
- **读取本人拟条件并提交通过意见**：结果未知时按 get_my_hiring_terms_consultations 核实；expectedConsultationId绑定本人那份条件快照；不是最终Offer条款读取权。
- **本人征询不通过**：结果未知时按 get_my_hiring_terms_consultations 核实；opinion=FAILED；归档与自动发布结束分别核实，面试官无communications:read不能核实对外发布F04。；对应长作品、历史本人票或其他内部通知效果需网页核实
- **治理读取拟录用征询**：ADMIN可治理读，不能冒充接收人提交意见。

私有录用附件上传、其他征询接收人内部通知仍需网页核实。CoreHR 通知记录缺失不证明从未发送，Outbox 完成不证明已读。

## 细则

### 常用说法

| 用户在说什么 | 调用 | 不要做 |
| --- | --- | --- |
| 查看录用征询 / 拟录用条件意见 | 核实申请 → `get_hiring_terms_consultations` | 逐人保留意见与备注，不用 Offer 状态推断征询结果 |
| 发拟录用征询 | `send_hiring_terms_consultation` | 这不是接收人意见 |
| 提交拟录用征询意见 | `submit_hiring_terms_opinion` | 这是接收人意见，不是发征询 |
| 先背调 / 先 Offer / 选录用路径 | `choose_hiring_path`，`BACKGROUND_FIRST` 或 `OFFER_FIRST` | 不要当发 Offer，不要跳过采集 |

### 录用路径

信息采集、背调报告、系统背调结果、Offer 条款是四件事，不要互相替代。

1. 先 `publish_candidate_result` 发「面试已通过」，再 `choose_hiring_path`。
2. 先背调和先 Offer 都会立刻建采集待办。`choose_hiring_path` 回执 `saved=true` 表示路径已保存，不能报尚未确认；选路径 ≠ 已在背调，≠ 可以发 Offer。
3. 采集没交：可以催 `remind_background_submission`；先 Offer 也不要 `create_offer`。
4. 采集交齐：先背调 → 出报告再记结论；先 Offer → 待确认 Offer，再录入 / 发函，发函后才开展背调。
5. 当前采集是否已交、当前版本资料是否齐全、是否待补交新版、是否已出报告、任务是否结束分别核实；当前未交新版不等于没有历史材料或报告。

### 录用征询的证据

用户查看录用征询或拟录用条件意见时，先核实申请，再调用get_hiring_terms_consultations，逐一保留工具返回的接收人姓名、拟职级、拟薪资、直属上级、部门和原始通过/不通过。接收人是发出当时的实际人员，不能改成当前岗位Offer确认人、直属主管或面试官，也不能给接收人编造角色。面试官个人结论不是征询意见。get_interview的sendDefaultRecipientName只表示未指定接收人时的默认发送对象，不是已发出征询名单。征询条件、接收人意见与最终Offer及候选人回复是独立事实，不能查Offer代替征询，也不能因Offer已接受推断征询全部通过。不自行改写或修正历史意见与当前申请状态。
