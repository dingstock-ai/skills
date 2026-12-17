# 候选人结论发布

适用角色：当前负责 HR 发布或更正；取消、调整待生效预约还须为原发布人；其他角色只按原权限读取。

## 用户说法 → 调用链

→ 表示依赖前一步结果，∥ 表示互不依赖、可同一步调用。链内准备已有效或回执已给下一步必要字段时跳过重复写入；读回仅用于缺少必要状态、版本或结果未知的核实。

| 用户在说什么 | 角色 | 调用链 | 写入 |
| --- | --- | --- | --- |
| 末轮通过后发布面试已通过 | HR | get_my_work（HR / CANDIDATE_RESULT_PUBLICATION） → publish_candidate_result | publish_candidate_result |
| 有场次的内部结案对外发布结束 | HR | get_my_work（HR / CANDIDATE_RESULT_PUBLICATION） → publish_candidate_result | publish_candidate_result |
| 无场次申请发布结束 | HR | search_applications → publish_candidate_result | publish_candidate_result |
| 取消未生效结果预约 | HR | search_applications → get_application → cancel_candidate_result | cancel_candidate_result |
| 修改结果预约生效时间 | HR | search_applications → get_application → reschedule_candidate_result | reschedule_candidate_result |
| 更正已生效候选人结论 | HR | search_applications → get_application → correct_candidate_result | correct_candidate_result |
| 治理核对现有申请及场次 | ADMIN | search_applications → list_application_interviews → get_interview | 只读 |

## 跨工具取值

写入字段默认按 writes.md「字段默认规则」取值，名字能对上的编号直接取对应查询结果。下面只列名字对不上、容易拿错或有特殊语义的。

- `cancel_candidate_result`、`reschedule_candidate_result`：publicationId 取 `get_application.candidateResultPublications[].publicationId`
- `publish_candidate_result`、`correct_candidate_result`：effectiveAt 不传时服务端按上海 09:00–20:00 发布窗口处理（窗口内立即生效，窗口外次日 09:00）。用户说了时间就按用户的时间传；没说就不传，回复按回执说明实际生效时间，不自己编一个时间
- 「通过」在本场景是对外发布的 `conclusion=ROUND_PASSED`（须末轮真实 interviewId 和正式通过结论），不是本人评价或 HR 轮次结论；「没过、结束」用 `RECRUITMENT_ENDED`

### get_application 的核实字段与权限

expectedSalary（人工值）、currentResume.documentId/versionId/applicationResumeVersionId/versionNumber、hiringPath/selectedAt沿原申请字段权限；candidateResultPublications仅当前负责HR，包括无面试场次的申请，返回publicationId/type/conclusion/interviewId/effectiveAt/publishedAt/cancelledAt/version/publishedByUnionId/canManage。version是持久发布记录编号，生效时间改期不伪造内容修订号；canManage仅是读取时原发布人及待生效状态的提示，写时重验。

## 写入前置

- **publish_candidate_result**：明确要求通知面试结果时，首步用 `get_my_work(duty=HR, kind=CANDIDATE_RESULT_PUBLICATION)`，与读本附录同一步。完整待办中，按原名和用户指定的岗位或场次唯一匹配到 `nextWrite=publish_candidate_result` 且有 `publicationConclusion` 时，直接取该条的 `applicationId`、适用的 `interviewId` 和发布类型，省去申请及场次详情查询。多人独立发布在同一步发出。
- 待办缺失、不完整、匹配不唯一、缺字段，或用户指定的结论与待办不同，只补查相关申请或请用户确认。补查通过结论时核实正式 PASSED、末轮且无已发布下一轮。发布服务仍按原规则校验负责 HR、正式结论和申请状态。
- **cancel_candidate_result**：先读 `get_application`；当前负责HR且本人为原发布人；选定publication未取消且尚未生效，核对canManage和effectiveAt。
- **reschedule_candidate_result**：先读 `get_application`；当前负责HR且本人为原发布人；选定publication未取消且尚未生效，effectiveAt为用户明确时间。
- **correct_candidate_result**：先读 `get_application`；另一位当前负责HR，与原发布人不同；已有生效终局结论，未生效应取消或改期。

## 未知时核实与边界

- **末轮通过后发布面试已通过**：结果未知时按 get_application → get_application_notification_timeline 核实；使用get_application.candidateResultPublications核实原发布人、生效时间、取消状态；无场次也可读编号
- **有场次的内部结案对外发布结束**：结果未知时按 get_application → get_application_notification_timeline 核实；conclusion=RECRUITMENT_ENDED；内部原因不向候选人披露。
- **无场次申请发布结束**：结果未知时按 get_application → get_application_notification_timeline 核实；使用get_application.candidateResultPublications核实原发布人、生效时间、取消状态；无场次也可读编号
- **取消未生效结果预约**：结果未知时按 get_application 核实；使用get_application.candidateResultPublications核实原发布人、生效时间、取消状态；无场次也可读编号
- **修改结果预约生效时间**：结果未知时按 get_application 核实；使用get_application.candidateResultPublications核实原发布人、生效时间、取消状态；无场次也可读编号
- **更正已生效候选人结论**：结果未知时按 get_application → get_application_notification_timeline 核实；使用get_application.candidateResultPublications核实原发布人、生效时间、取消状态；无场次也可读编号
- **治理核对现有申请及场次**：ADMIN只按原场次权限治理读取，不返回仅当前负责HR可见的candidateResultPublications，也不能代发布、取消或改时。

候选人本人登录、签署和接受仍用本人入口；生效预约、正式结论、通知和已读分别核实。

## 细则

### 常用说法

| 用户在说什么 | 调用 | 不要做 |
| --- | --- | --- |
| 预览并发布 / 发给候选人最终结果 | `publish_candidate_result`，`ROUND_PASSED` 或 `RECRUITMENT_ENDED` | 不要用轮次结论或留言代替 |
| 取消 / 调整候选人结论生效时间 | `get_interview` → `cancel_candidate_result` / `reschedule_candidate_result` | 用对应原发布编号，不是面试改期 |
| 更正已生效候选人结论 | 核实申请 → `correct_candidate_result` | 用申请编号；不是取消未生效发布，不覆盖原记录 |

### 取消、调整生效时间与更正候选人结论

- 先核实唯一申请及对应场次，从 `get_interview.structuredContent` 读取目标结论对应的 `candidateFinalResultPublicationId` 或 `candidateRoundPassPublicationId`，作为取消 / 调整生效时间的 `publicationId`。两个字段仅向显式 HR 返回；缺失、为空或无法区分目标时继续核实，不拿 `applicationId`、`interviewId`、新建记录编号或列表序号代替。
- 尚未生效的发布，由原发布人按原权限取消或调整生效时间：`cancel_candidate_result` / `reschedule_candidate_result`。后者的 `effectiveAt` 来自用户明确时间，不是修改面试安排。取得编号只证明可定位，不能从编号推断发布人、生效状态或已获管理资格；原服务仍校验当前职责与状态。
- 已生效结论不能撤回消失，由不同于原发布人的另一位当前负责 HR 调 `correct_candidate_result` 追加更正。该工具收真实 `applicationId`，不收 `publicationId`；结论、补充原文和显式生效时间均按用户指令，原请求重试保留原键和业务参数。未生效不走更正，也不覆盖原发布。
- 读取不足或权限 / 状态拒绝时如实说明，不虚构未返回的发布人或生效信息，不换账号或绕到网页办理。
