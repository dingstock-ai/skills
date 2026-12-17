# 本人评价与正式轮次结论

适用角色：实际参面者填写本人评价；当前负责 HR 保存正式轮次结论、催评；其他角色按原权限读取。写入字段默认按 writes.md「字段默认规则」取值，下文只写名字对不上或容易拿错的。

## 说法 → 调用链

→ 表示依赖前一步结果。回执已给下一步要的字段时不再重复读取。

| 用户在说什么 | 角色 | 调用链 | 不要做 |
| --- | --- | --- | --- |
| 提交本人面试评价（一场或多场） | INTERVIEWER | get_my_interview_evaluation_contexts → submit_my_interview_evaluations_batch | 不代他人评，不用纪要编分，不逐场查、逐场写 |
| 补交或修改历史本人评价 | INTERVIEWER | get_my_interview_evaluation_contexts → submit_my_interview_evaluations_batch | 补评窗口已关不提交 |
| 我怎么没收到评价卡 | INTERVIEWER | get_my_interview_evaluation_card_status | 不用 HR 全场查询 |
| 本轮通过、不通过、提交面试结果 | HR | get_my_work（HR / INTERVIEW_ROUND_DECISION） → confirm_interview_round_decision | 这不是本人评价 |
| 现场开下一轮 | HR | search_applications → list_application_interviews → get_interview → get_interview_scheduling_context → start_immediate_next_round | 不代替约面预检 |
| HR 查全场评价卡 | HR | get_interview_evaluation_card_status | 查询不补发 |
| 催交缺失评价 | HR | search_applications → list_application_interviews → get_interview → remind_missing_interview_evaluators | 只催仍欠评的人 |
| 历史面试评价、评价原文与模板 | ADMIN / HR / INTERVIEWER | search_applications → list_application_interviews → get_interview_evaluations | 个人结论 ≠ 正式轮次结论 |

## 本人评价

### 说法与参数

| 用户说 | 参数 | 说明 |
| --- | --- | --- |
| 总分、综合分、本场打几分 | `submit_my_interview_evaluations_batch.items[].overallScore` | 1–5 整数；只有它有默认值（通过 3、不通过 1）。上下文 `evaluationScorePolicy` 里的「评分」「默认分」都只指总分 |
| 单项分、某能力几分 | `dynamicValues.<key>`，key 取模板 `dynamicFields` 里 type 为 RATING_1_5 的项 | 没有默认值；required 的没给就问 |
| 评语、依据、表现 | `dynamicValues.<key>`，模板里的文本项 | 照录用户原话；required 的没给就问 |
| 我的评价通过、不通过、待定 | `items[].conclusion`（PASSED / FAILED / HOLD） | 本人评价，不是轮次结论 |
| 本轮通过、不通过、面试结果 | `confirm_interview_round_decision.decision`（PASSED / FAILED） | HR 正式轮次结论，不是本人评价 |

### 查询与提交

- 查询：所有点名的人或场次一次放进 `get_my_interview_evaluation_contexts` 的 `targets`，每批最多 20 项。已知场次传 `interviewId`，否则传 `candidateName`，可附 `jobName`、`roundNumber`。FOUND 直接取该项 interviewId 和模板；AMBIGUOUS 请用户确认岗位、轮次或时间，再用选定的 interviewId 查；NOT_FOUND 请用户核对姓名。
- dynamicValues 的 key 只用该项 `templateKey` 对应的 `templates[templateKey].dynamicFields[].key`，不用中文标签（如「优势总结」），不猜 `strengths`／`advantages`。模板单项分只填进 dynamicValues。
- 结论不明先问；不从简历、报告、纪要编评价或猜分。
- overallScore 是本场总分，只用用户明确说的总分，不用单项分代替。没说总分就不传，通过／不通过由服务端按结论给默认分；待定时总分必问。
- 「通过 3 分、不通过 1 分」只是总分默认值，**不能套到模板单项**。required 的打分项和文本项用户没给，就不提交该场，先问；不按结论推单项分。
- 缺项时一次问齐本场所有缺的内容，写明每个分数填到哪里（如「异常恢复与权限设计几分？本场总分几分？」）。用户只答一个数字而缺不止一项时，按刚才问的那一项填，其余继续问，不把同一个数字复制到别的分数。
- 多场时先一次查齐，按相同规则逐场核对必填项。齐的放进同一批一次提交，缺项的按场一次列全要补什么。
- 每批最多 20 场，评语合计不超过 2000 字。超出时按用户确认的名单顺序每步一批，跳过已保存者，中途不再确认。
- 一步只提交一个批量写入。回执 PARTIAL 时只补 NOT_SAVED，不重交整批；有 UNKNOWN 先停下，按「结果未知时」核实，不重新提交试探。
- expectedEvaluationUpdatedAt 原样取上下文的 expectedEvaluationUpdatedAt 或 ownEvaluation.updatedAt，首次为 null 也原样传，不改成分钟或猜时区。
- `EVALUATION_FIELD_INVALID`：再读一次上下文，用真实 key 重提；禁止终端、grep、本地电脑或打开仓库。
- 「评价某人：通过／不通过＋内容」是保存指令，不因用户没说「提交」或没给总分就改成查询或再确认；模板必填项缺失仍要问。明确只整理、只预览不保存、撤回或换话题时不写入。上文已开启且未完成的评价办理里，「把上面评价自动归属到字段」承接原用户评价与结论。
- 续办只承接仍有效的真实用户结论和原评语；已保存或只有助手给出的结论时停止，不补写用户没提供的分数和字段。
- 保存后按回执说明实际总分及是否采用默认总分，默认分不能说成用户给的分。不把本轮未开放写工具说成系统无能力或用户无权限，不改写成 HR 轮次结论或候选人发布。

### 按名单批量评价（如「袁仲宁合适，其他都不合适」）

适用：对话里最近列出的是本人待评价场次（`get_my_work` 的 INTERVIEW_EVALUATION 条目，或本附录查到的场次），用户只给结论。没有这样的名单时，先用 `get_my_work({ duty: "INTERVIEWER", kind: "INTERVIEW_EVALUATION" })` 列出本人待评价场次，请用户确认范围后再办。

1. 定范围：点名的人按原话取结论，「其他」「剩下的」「其余」指该名单里点名者以外的全部场次；名单外的人按姓名放进同一次查询。
2. 定结论：合适、通过、可以、OK、没问题记 PASSED；不合适、不通过、不行、挂了、淘汰记 FAILED；待定、再看看记 HOLD，待定必须问总分。
3. 一次查齐：名单条目已带 `interviewId` 时，全部放进一次 `get_my_interview_evaluation_contexts` 的 `targets`；不逐人调用，不调用 `get_application_screening_context` 等筛选工具。
4. 逐场分三类，一次说清：
   - 可提交：`canSubmitEvaluation=true` 且该场模板必填项都已有用户给的内容；
   - 跳过：`canSubmitEvaluation=false`（如补评窗口已关、非本人参面）或 `ownEvaluationSubmitted=true`（已评过）。已评过的不覆盖，列出来问用户是否要改；
   - 缺内容：模板有必填单项分或文本项，用户只给了结论。
5. 缺内容时一次问齐：按模板列出缺哪几项（同一模板只列一次），说明是哪几个人缺。可以问「同一结论的人用同一句评语吗」，用户确认后才这样填；不替用户写评语、不按结论推单项分。
6. 能提交的先放进一批提交（不等缺内容的人），回执后一次汇报：已保存几人、跳过谁及原因、还缺谁的什么内容。
7. 本人评价不是正式轮次结论，也不是简历筛选；不要顺带确认轮次结论或提交筛选反馈。

## 评价 ≠ 轮次结论 ≠ 发给候选人

- 「哪些需要提交面试结果」是在查 HR 正式轮次待确认名单，按上表传 `kind`，不返回全部待办冒充该名单；查询里的「提交 / 发布」不授权写入。
- 同一句既说「面试通过／不通过」又附评价正文（经历、优劣势、到岗情况等）：这是本人评价和正式轮次结论两项，不能只做一项。先读 `get_my_interview_evaluation_contexts`；窗口仍开则先 `submit_my_interview_evaluations_batch`，该场回执确认已保存后再 `confirm_interview_round_decision`。
- 补评窗口是预定结束后 72 小时，且仅在本轮已有正式结论或流程已离开本轮时关闭；仍停本轮且无正式结论时，过了三天也能评。72 小时内即使已有正式结论也能补评；先写轮次结论会让超 72 小时的场次立刻不能补评。上下文显示窗口已关，就不提交评价，如实说未写入；不改成申请内部留言，除非用户确认改留团队可见备注。
- 同一句既明确「通过」又说「人不行／能力一般／不太行」：轮次结论与本人评价结论分开问清再写，不能把保留意见默认成正式通过，或把通过默认成个人好评。用户已选定其中一项时只做该项，另一项缺结论就停在该步。
- 只有明确要求通知候选人、发布对外结论或「预览并发布」才 `publish_candidate_result`。`ROUND_PASSED` 必须带末轮真实 `interviewId`，并满足正式结论；不要求先完成拟录用条件征询（征询在创建 Offer 前用 `send_hiring_terms_consultation`）。确认轮次不等于已通知候选人。
- 用户说未通过、没过、挂了：轮次写 `FAILED`，对外发布用 `RECRUITMENT_ENDED`，禁止 `PASSED` 和 `ROUND_PASSED`。不能因为待办写着「发布面试结果」就发成已通过。

## HR 正式轮次结论

- 先取 `get_my_work(duty=HR, kind=INTERVIEW_ROUND_DECISION)`，首步把需要的附录一起读取。同一请求还涉及本人评价时，仍先按本人评价规则办理。
- 待办 `partial=false` 且返回条数与 `count` 一致时，用用户给的完整姓名、岗位或轮次核对条目。每人唯一对应且条目带 `interviewId` 时直接调用 `confirm_interview_round_decision`，不再重复查申请、场次列表和详情。清单不完整、未匹配或缺编号时，只对相关人员用 `search_applications`、`list_application_interviews` 补查，必要时读 `get_interview`；多场仍有歧义时请用户选定。
- 「其他的都不通过」须有用户明确指定或引用的名单范围。范围不明时，列出查到的拟纳入名单请用户确认，确认后再提交本批；续办只用确认过的场次，不并入确认后新出现的待办。用户已明确指当前 HR 待提交结果的剩余人员时，才在完整待办内按场次取差集。两位点名的人分属不同岗位，或待办中只剩一位，都不足以确定「其他的」指谁。
- 预定结束后零评价或等待评估也可确认，不要求评价到齐，也无需为正式结论补造个人评价。不通过原因可空，有则照录用户原话。
- 尚无正式轮次结论正是这次要保存的事实，不是拒绝条件；不能改成 `publish_candidate_result` 再说缺正式结论。
- 已生效的正式结论不能改为相反结论；相同结论核实后告知已保存，不重复提交，不承诺改票。
- 事实查询明确给了场次号时，先用该编号调 `get_interview` 核实场次和姓名，不一致就停止，不展开别人的详情。没有有效编号时按姓名用 `search_applications` 和 `list_application_interviews` 定位。

## 现场开下一轮与催评

- `start_immediate_next_round`：不是普通的下一轮约时间（那走 schedule-interview.md）；仅当前负责 HR；本轮已正式通过且已配置下一轮时才办；不能把本轮通过当成下一轮已排好。下一轮 roundNumber = `get_interview.roundNumber` + 1，仍以排期上下文核实。
- `remind_missing_interview_evaluators`：只在本场仍有缺失评价时发送，按服务端当前欠评名单催；回执 accepted 只代表已受理。

## 查询历史评价

先核实申请，再从 `list_application_interviews` 取得真实场次，按用户要求的轮次逐场读取 `get_interview_evaluations`；要全部评价时遍历全部场次，并按各场返回的 nextOffset / contentOffset 续读，不因最后一轮为空就停止或只返回该轮。按真实 `interviewId`、轮次及评价人分组，不按调用顺序或姓名猜所属场次。已从可信结果拿到同一场次和对象的证据时直接读评价，不再重读单场详情；结果查全或确定无法核实目标时停止。evaluationId 取 `items[].evaluationId`。无权时不通过摘要绕过。

个人评价结论与 HR 正式轮次结论是独立事实，分别陈述；意见不同不能自动改票、合并为全员通过或把正式结论当评价人。只有完整结果 `total=0` 才说「尚未提交个人评价」；空页、总数未知或尚未查全时说「本次未返回个人评价」并说明限制。没有个人评价不代表通过或不通过。

只查本人评价时说「本人评价已提交 / 未提交」，不称为正式轮次结论；没查可操作性时不附加「不能再编辑」之类的判断。待提交评价既不是已决策，也不是已发布。

## 结果未知时

不重新提交试探，按下面只读核实：

- 本人评价：`get_my_interview_evaluation_contexts` 读原场次的 ownEvaluation（updatedAt 与原文）→ `get_my_interview_evaluation_card_status`。卡片成功不证明评价已保存；原 interviewId 丢失时先只读定位同一场次。
- 正式轮次结论：`get_interview` 核实；已生效结论不能覆盖。
- 现场开下一轮：`get_interview` → `get_interview_operation_status`；保留新场次写回的 interviewId。
- 催评：按 accepted 回执说明；催评通知是否送达需网页核实，评价卡状态不能证明催评通知已发出；不重放。

在场事实（Pad 签到等）仍需本人原入口确认；不代评，不从纪要推导用户的分数或正式结论。

## 易错例

来自真实对话。例 1–3 的模板均为：异常恢复与权限设计（RATING_1_5，必填）、项目表现与依据（文本，必填）。

1. 不通过但没给单项分（2026-12-08）
   - 用户：「陆清和不通过，技术不过关」
   - ✗ `dynamicValues.ability=1`：把「不通过默认 1 分」套到单项
   - ✓ 先问「异常恢复与权限设计给几分？」；「技术不过关」填项目表现与依据；总分不问，服务端按不通过记 1 分
2. 待定时一个数字填了两处（2026-12-08）
   - 助手只问了单项分，用户答「3分」
   - ✗ `dynamicValues.ability=3` 且 `overallScore=3`
   - ✓ 3 只填单项分；待定的总分没给，再问「本场总分几分？」。更好的做法是第一次就一起问：「异常恢复与权限设计几分？本场总分几分？」
3. 一次评两场（2026-12-08）
   - 用户：「1. 待定。还有待商榷 2. 不通过。技术不过关」
   - ✗ 两场按不同规则处理：一场编分提交，一场追问
   - ✓ 两场一次查齐后逐场判断：缺什么都列出来一次问齐；齐的那场先提交，并说明另一场还缺什么
4. 评价里带了「通过」
   - 用户：「张三面试通过，沟通清晰」
   - ✗ 只调 `confirm_interview_round_decision`，或只写本人评价就说办完
   - ✓ 按「评价 ≠ 轮次结论」一节：两件事都要办；先写本人评价（缺必填项先问），回执已保存后再确认轮次结论
5. 按待办名单只给结论（2026-12-11）
   - 上文列出 10 场本人待评价，用户：「袁仲宁合适。其他都不合适」
   - ✗ 逐人调用 10 次筛选上下文或 10 次单场评价查询；或把「合适」当成简历筛选
   - ✓ 按「按名单批量评价」：袁仲宁记 PASSED，其余 9 场记 FAILED；10 场一次查齐，模板必填项缺失时一次问齐，能提交的放进同一批提交
