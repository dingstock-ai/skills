# 背调采集与正式报告

适用角色：当前负责 HR 处理采集及正式报告；PASSED/FAILED 需当前指定确认人，NEEDS_MORE_INFO 按负责 HR 原权限；管理员等按原权限读取。

## 用户说法 → 调用链

→ 表示依赖前一步结果，∥ 表示互不依赖、可同一步调用。链内准备已有效或回执已给下一步必要字段时跳过重复写入；读回仅用于缺少必要状态、版本或结果未知的核实。

| 用户在说什么 | 角色 | 调用链 | 写入 |
| --- | --- | --- | --- |
| 读取背调资料及授权书 | HR | list_background_check_tasks → get_background_investigation → get_background_attachment_access | 只读 |
| 催候选人提交背调资料 | HR | list_background_check_tasks → get_background_check_task → remind_background_submission | remind_background_submission |
| 完成核实并提交正式背调报告 | HR | list_background_check_tasks → get_background_report_draft → submit_background_report | submit_background_report |
| 候选人拒绝授权后重开采集 | HR | list_background_check_tasks → get_background_check_task → reopen_background_task | reopen_background_task |
| 负责HR退回背调补充资料 | HR | list_background_check_tasks → get_background_check_task → record_background_result | record_background_result |
| 本人确认正式背调通过 | INTERVIEWER | get_my_work → get_my_background_report_for_confirmation → record_background_result | record_background_result |
| 本人确认正式背调不通过 | INTERVIEWER | get_my_work → get_my_background_report_for_confirmation → record_background_result | record_background_result |
| 治理读取背调过程和文件 | ADMIN | list_background_check_tasks → get_background_investigation → get_background_attachment_access | 只读 |

## 跨工具取值

写入字段默认按 writes.md「字段默认规则」取值，名字能对上的编号直接取对应查询结果。下面只列名字对不上、容易拿错或有特殊语义的。

- `submit_background_report`：employments 按 `get_background_report_draft.employmentHistories[].index` 逐段、按 requiredReferenceRoles 逐角色填用户核实的原文；education 四项各自取用户的核实判断，不互相推定
- `submit_background_report`：cardRecipientUnionId 通常不填，服务端用草稿的 defaultCardRecipient
- 「背调通过 / 不通过」分两个对象：正式报告里证明人核实的结论是 `submit_background_report.passed`（布尔值）；确认人最终确认背调结果是 `record_background_result.result`（PASSED / FAILED / NEEDS_MORE_INFO）。提交报告不等于最终确认，不把报告的 passed 复制成确认结果
- `record_background_result`：result=NEEDS_MORE_INFO 时 dueAt 不传会**沿用原补料期限**（原期限已过或为空会被拒）。用户没说新期限时，先告诉用户原期限并问沿用还是改成哪天，不默默省略

## 写入前置

- **remind_background_submission**：先读 `get_background_check_task`；当前负责HR；任务为PENDING或NEEDS_MORE_INFO且有通知渠道，已提交不再催资料。
- **submit_background_report**：先读 `get_background_report_draft`；当前负责HR；当前采集已提交，submissionVersion匹配；教育四项和每段经历证明人核实事实齐全，不能用自报代核实。
- **reopen_background_task**：先读 `get_background_check_task`；当前负责HR；任务必须为候选人拒绝授权的DECLINED，申请状态允许重开；补资料不是此工具。
- **record_background_result**：先读 `get_my_background_report_for_confirmation` / `get_background_check_task`；PASSED/FAILED仅当次确认人且正式报告待确认；NEEDS_MORE_INFO仅当前负责HR并有期限；已确认不得改结论。

- **负责HR退回背调补充资料的补充条件**：服务端校验当前负责 HR；被拒绝就停止，不换人重试。

- **本人确认正式背调通过的补充条件**：本人是当次确认人；正式报告已发布且当前待确认，只能PASSED/FAILED；补资料须由负责HR另行办理。

- **本人确认正式背调不通过的补充条件**：本人是当次确认人；正式报告已发布且当前待确认，只能PASSED/FAILED；补资料须由负责HR另行办理。

## 未知时核实与边界

- **读取背调资料及授权书**：附件取attachments[].attachmentId；隐私内容仅获准当前任务，签名图不进模型。
- **催候选人提交背调资料**：结果未知时按 get_application_notification_timeline 核实；只催待提交/补交，不代表候选人完成；相同代际不盲目重复催。
- **完成核实并提交正式背调报告**：结果未知时按 get_background_investigation 核实；submissionVersion来自草稿；每个经历/学历核实项按原文；报告提交与确认人最终结果分开。
- **候选人拒绝授权后重开采集**：结果未知时 get_background_check_task。核实任务已重开；原服务不在此动作自动发送通知，不宣称已发出。
- **负责HR退回背调补充资料**：结果未知时 get_background_check_task → get_application_notification_timeline。result=NEEDS_MORE_INFO；仅当前负责HR，核实已有提交及实际补料期限；查询任务状态和通知，不借本人确认报告权限越权。
- **本人确认正式背调通过**：结果未知时按 get_my_background_report_for_confirmation 核实；result=PASSED；taskId/applicationId来自本人事项，get_my_background_report_for_confirmation先核实当次报告；F05内部/候选通知另核实。；对应长作品、历史本人票或其他内部通知效果需网页核实
- **本人确认正式背调不通过**：结果未知时按 get_my_background_report_for_confirmation 核实；result=FAILED；不得从总括AI建议自行判定；正式结果与候选人中性结束通知分开，F05投递待核实。；对应长作品、历史本人票或其他内部通知效果需网页核实
- **治理读取背调过程和文件**：按任务原权限，不因治理读获得正式结果确认权。

候选人本人授权、签署、登录及其他背调接收人内部通知仍需网页或本人入口；不能代签、代造核实事实。

## 细则

### 常用说法

| 用户在说什么 | 调用 | 不要做 |
| --- | --- | --- |
| 催促提交背调资料 | `remind_background_submission` | 不要求先接受 Offer |
| 查看已生成背调报告 | 核实申请 → `list_background_check_tasks({ applicationId })`（含历史任务）→ `get_background_investigation` | 不用草稿补读正式报告，不从待办为空推断无报告 |
| 查看采集材料 / 背调任务 | `list_background_check_tasks` → `get_background_check_task` / `get_background_investigation`；原件再 `get_background_attachment_access` | 分别核实采集、报告与任务状态 |
| 重开背调 | `reopen_background_task` | 不是改报告结论 |
| 填写 / 生成背调报告 | `get_background_report_draft` → `submit_background_report` | 采集提交 ≠ 报告 |
| 背调通过 / 不通过 / 需补充 | `record_background_result` | 报告结论 ≠ 系统背调结果 |

### 已生成背调报告 ≠ 报告草稿

查某人的报告：核实唯一申请 → `list_background_check_tasks` 按 `applicationId` 查询，不限定为活动任务，包含 `CLOSED` 历史 → 以真实 `taskId` 读 `get_background_investigation`。申请已进入 Offer / 入职、任务已结束或当前待办无匹配，都不能证明没有报告。分别依据 `hasSubmission`、`hasReport`、`report.present` 说明采集和报告事实；未查全或读取失败只能说尚未查到 / 未能核实。

用户只要一份已生成报告，取得完整正式报告后就回答，不再追加草稿查询。`get_background_report_draft` 只用于用户确实要填写 / 生成报告且当前版本允许提交时；采集表不是核实结果，不从候选人自报信息或一条「属实」推导所有核实项，不编造证明人反馈。缺少逐项核实事实时先补问；`submit_background_report` 仍需本轮明确办理意图及当次草稿版本。

### 核对历史背调

查询某人的背调报告时，先按姓名核实申请，再用list_background_check_tasks的applicationId查该申请的任务，包含CLOSED历史；按返回的taskId调用get_background_investigation读取报告。申请已到Offer或入职阶段、任务已结束、当前待办无匹配，都不证明未提交材料或没有报告。分别依据hasSubmission、hasReport和report.present说明事实；分页未查全或读取失败时，只能说明尚未查到或未能核实，不能断言不存在。

### 背调报告按需披露

用户仅要求背调整体结论时，只给总体结论及必要状态，不展开教育经历、任职公司、证明人反馈或材料正文。用户明确要学历、任职经历等具体项目的核验结果时，应概括这些分项信息；“概括”约束篇幅，不把分项请求改成只答整体结论，“不列联系方式或证件”也不取消分项请求。如未独立核实，使用“报告记录/系统报告结论”说明来源，不能把报告内容当作你独立认证的事实。

### 正式报告与草稿读取入口

已生成背调报告由get_background_investigation读取；get_background_report_draft是待提交草稿，不是正式报告的补充详情。用户仅要一份报告且已完整取得时，直接依据该结果回答，不再读取草稿或其他无关材料；报告标记不存在或结果不完整时不能声称已取得完整报告。
