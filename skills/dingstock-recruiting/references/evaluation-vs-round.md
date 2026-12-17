# 本人评价与正式轮次结论

适用角色：实际参面者填写本人评价；当前负责 HR 保存正式轮次结论、催评；其他角色按原权限读取。

## 用户说法 → 调用链

→ 表示依赖前一步结果，∥ 表示互不依赖、可同一步调用。链内准备已有效或回执已给下一步必要字段时跳过重复写入；读回仅用于缺少必要状态、版本或结果未知的核实。

| 用户在说什么 | 角色 | 调用链 | 写入 |
| --- | --- | --- | --- |
| 现场立即下一轮 | HR | search_applications → list_application_interviews → get_interview → get_interview_scheduling_context → start_immediate_next_round | start_immediate_next_round |
| 保存正式轮次通过 | HR | get_my_work（HR / INTERVIEW_ROUND_DECISION） → confirm_interview_round_decision | confirm_interview_round_decision |
| 保存正式轮次不通过 | HR | get_my_work（HR / INTERVIEW_ROUND_DECISION） → confirm_interview_round_decision | confirm_interview_round_decision |
| 催交缺失评价 | HR | search_applications → list_application_interviews → get_interview → remind_missing_interview_evaluators | remind_missing_interview_evaluators |
| 核对已结束场次并提交本人评价 | INTERVIEWER | get_my_interview_evaluation_context → submit_my_interview_evaluation | submit_my_interview_evaluation |
| 补交或修改历史本人评价 | INTERVIEWER | get_my_interview_evaluation_context → submit_my_interview_evaluation | submit_my_interview_evaluation |
| 评价写请求未知后核实 | INTERVIEWER | get_my_interview_evaluation_context → get_my_interview_evaluation_card_status | 只读 |
| 读取场次评价原文与模板 | ADMIN / HR / INTERVIEWER | search_applications → list_application_interviews → get_interview_evaluations | 只读 |

## 跨工具取值

写入字段默认按 writes.md「字段默认规则」取值，名字能对上的编号直接取对应查询结果。下面只列名字对不上、容易拿错或有特殊语义的。

本附录的说法与参数（只在本场景成立）：

| 用户说 | 参数 | 说明 |
| --- | --- | --- |
| 总分、综合分、本场打几分 | `submit_my_interview_evaluation.overallScore` | 1–5 整数；只有它有默认值（通过 3、不通过 1）。上下文 `evaluationScorePolicy` 里的「评分」「默认分」都只指总分 |
| 单项分、某能力几分 | `dynamicValues.<key>`，key 取模板 `dynamicFields` 里 type 为 RATING_1_5 的项 | 没有默认值；required 的没给就问 |
| 评语、依据、表现 | `dynamicValues.<key>`，模板里的文本项 | 照录用户原话；required 的没给就问 |
| 我的评价通过、不通过、待定 | `submit_my_interview_evaluation.conclusion`（PASSED / FAILED / HOLD） | 本人评价，不是轮次结论 |
| 本轮通过、不通过、面试结果 | `confirm_interview_round_decision.decision`（PASSED / FAILED） | HR 正式轮次结论，不是本人评价 |


- `get_my_interview_evaluation_context`：点名时传 `candidateName`，已知岗位、轮次时附上 `jobName`、`roundNumber`。多人并行查。唯一匹配直接取得 `interviewId` 和冻结模板；多场时让用户确认岗位、轮次或时间，再用选定的 `interviewId` 查询。已知场次时直接传 `interviewId`。
- `submit_my_interview_evaluation`：dynamicValues 的 key 只用 `get_my_interview_evaluation_context.evaluationTemplateSnapshot.dynamicFields[].key`，不用中文标签；模板单项分只填进 dynamicValues
- `submit_my_interview_evaluation`：overallScore 是本场总分，只用用户明确说的总分，不用单项分代替；用户没说总分就不传，通过／不通过由服务端按结论给默认分，结论待定时先问。
- `submit_my_interview_evaluation`：「通过 3 分、不通过 1 分」只是总分默认值，**不能套到模板单项**。dynamicFields 里 required 的打分项和文本项，用户没给就不提交该场，先问；不要按结论推一个单项分。
- `submit_my_interview_evaluation`：缺项时一次问齐本场所有缺的内容，并写明每个分数填到哪里（如「异常恢复与权限设计几分？本场总分几分？」）；待定时总分必问。用户只答一个数字而缺不止一项时，按刚才问的那一项填，其余继续问，不把同一个数字复制到别的分数。
- 一次评价多场时逐场判断：哪场齐了就提交哪场，缺项的场次单独列出要补什么，各场的处理规则必须一致。
- `submit_my_interview_evaluation`：expectedEvaluationUpdatedAt 取上下文的 expectedEvaluationUpdatedAt 或 ownEvaluation.updatedAt，首次为 null 也原样传
- 下一轮 roundNumber = `get_interview.roundNumber` + 1，仍以排期上下文核实

## 易错例

来自真实对话。模板均为：异常恢复与权限设计（RATING_1_5，必填）、项目表现与依据（文本，必填）。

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
   - ✓ 两场都读上下文后逐场判断：缺什么都列出来一次问齐；齐的那场先提交，并说明另一场还缺什么
4. 评价里带了「通过」
   - 用户：「张三面试通过，沟通清晰」
   - ✗ 只调 `confirm_interview_round_decision`，或只写本人评价就说办完
   - ✓ 按「评价 ≠ 轮次结论」一节：本人评价和轮次结论是两件事；先写本人评价（缺必填项先问），回执已保存后再确认轮次结论

## 写入前置

- **start_immediate_next_round**：先读 `get_interview`, `get_interview_scheduling_context`；当前负责HR；本轮正式通过且原守卫允许下一轮，存在已配置下一轮；不能把本轮通过自动当排期已完成。
- **confirm_interview_round_decision**：取已核实的 `interviewId`，详见下方待办定位规则。写入服务复核当前负责 HR、预定结束时间、场次状态和已有结论；必要时按业务规则确认 HELD。已生效的 PASSED/FAILED 不能覆盖。不通过原因可空，有则照录用户原话。不要求评价到齐。
- **remind_missing_interview_evaluators**：先读 `get_interview`；当前负责HR；本场仍有缺失评价；按原服务当前欠评名单发送，通知服务可用性需实际回执核实。
- **submit_my_interview_evaluation**：先读 `get_my_interview_evaluation_context`；本人实际参面、上下文允许填写；冻结模板必填齐全；更新版本匹配，首次版本null；HELD可按原服务隐式确认。

## 未知时核实与边界

- **现场立即下一轮**：结果未知时按 get_interview → get_interview_operation_status 核实；仅负责HR；保留新场次写回interviewId；不可把它当普通下一轮约时间。
- **保存正式轮次通过**：结果未知时按 get_interview 核实；decision=PASSED；无需为正式结论补造个人评价；已生效结论不能覆盖。
- **保存正式轮次不通过**：结果未知时按 get_interview 核实；decision=FAILED，原因可空，有原因时照录用户原话，不代写；对外发布另行选择。
- **催交缺失评价**：仅核实仍欠评并按accepted回执说明；催评通知持久投递需网页核实，评价卡状态不能证明催评通知发送成功，未知不重放。
- **核对已结束场次并提交本人评价**：结果未知时按 get_my_interview_evaluation_context → get_my_interview_evaluation_card_status 核实；conclusion/dynamicValues为本人明确内容；expectedEvaluationUpdatedAt原样含null；本人评价不改正式轮次结论。
- **补交或修改历史本人评价**：结果未知时按 get_my_interview_evaluation_context → get_my_interview_evaluation_card_status 核实；超补评窗口停止；有正式结论仍可在窗口内补本人评价；不编辑他人。
- **评价写请求未知后核实**：直接核实原interviewId及本人评价updatedAt/原文，卡片成功不证明评价已保存；原ID丢失时先只读定位同场次，不重新提交试探。
- **读取场次评价原文与模板**：按nextOffset/contentOffset续读；evaluationId可来自items[].evaluationId；无权不通过摘要绕过。

Pad 在场事实仍需原本人入口；不代评、不从纪要推导用户分数或正式结论。

## 细则

### 常用说法

| 用户在说什么 | 调用 | 不要做 |
| --- | --- | --- |
| 现场开下一轮 | `start_immediate_next_round` | 不代替约面预检 |
| 提交本人面试评价 | `get_my_interview_evaluation_context` → `submit_my_interview_evaluation` | 不要代他人评，不要用纪要编分 |
| 提交本轮面试结果（通过/不通过） | `confirm_interview_round_decision` | 这不是个人评价 |
| 我怎么没收到评价卡 | `get_my_interview_evaluation_card_status` | 不要用 HR 全场查询 |
| HR 查全场评价卡 / 催评 | `get_interview_evaluation_card_status` / `remind_missing_interview_evaluators` | 查询不补发 |
| 历史面试评价 | `list_application_interviews` → `get_interview_evaluations` | 个人结论 ≠ 正式轮次结论 |

### 查询历史评价

先核实申请，再从 `list_application_interviews` 取得真实场次，按用户要求的轮次逐场读取 `get_interview_evaluations`；要全部评价时遍历场次及各场返回的分页 / 正文续读游标，不因最后一轮为空就停止或只返回该轮。按真实 `interviewId`、轮次及评价人分组，不按调用顺序或姓名猜所属场次。已从可信结果拿到同一场次和对象的证据时直接读评价，不再重读单场详情；结果查全或确定无法核实目标时停止。

个人评价结论与 HR 正式轮次结论是独立事实，分别陈述；意见不同不能自动改票、合并为全员通过或把正式结论当评价人。只有完整结果 `total=0` 才说「尚未提交个人评价」；空页、总数未知或尚未查全时说「本次未返回个人评价」并说明限制。没有个人评价不代表通过或不通过。

### 评价 ≠ 轮次结论 ≠ 发给候选人

- 「哪些需要提交面试结果」是在查询 HR 正式轮次待确认名单，按上表传 `kind`，不返回全部待办冒充该名单；查询中的「提交 / 发布」不授权写入。
- 本人评价：“评价某人：通过／不通过＋评价内容”可表示提交本人评价，先 `get_my_interview_evaluation_context` 核实场次与冻结模板，再将用户原话归入对应动态字段并调用 `submit_my_interview_evaluation`。`dynamicValues` 只用返回的 `evaluationTemplateSnapshot.dynamicFields[].key`，不要用中文标签（如「优势总结」）或猜测 `strengths`／`advantages`。`EVALUATION_FIELD_INVALID` 时再读一次上下文后用真实 key 重提，禁止终端、grep、本地电脑或打开仓库。用户明确给出的总分优先；没给总分时省略 `overallScore`，服务端按通过 3 分、不通过 1 分记总分。待定缺总分、结论不明、模板必填项（单项分或文本）缺失时先问，不从资料编评价或猜分。上文已开启且未完成评价办理时，“把上面评价自动归属到字段”承接原用户评价与结论；明确只整理／只预览不保存、撤回或换话题仍不写入。保存后据回执说明实际总分及是否采用默认总分，不把本轮未开放写工具说成系统无能力或用户无权限，不改写成 HR 轮次结论或候选人发布。
- 「提交面试结果」「确认本轮通过 / 不通过」先取 `get_my_work(duty=HR, kind=INTERVIEW_ROUND_DECISION)`。首步把需要的附录一起读取。同一请求还涉及本人评价时，仍先按本人评价规则办理。
- 待办 `partial=false` 且返回条数与 `count` 一致时，以用户给出的完整姓名、岗位或轮次核对条目。每人有唯一对应且条目带 `interviewId` 时，可直接调用 `confirm_interview_round_decision`，跳过重复的申请、场次列表和详情查询。清单不完整、未匹配或缺编号时，只对相关人员用 `search_applications`、`list_application_interviews` 补查，必要时读 `get_interview`。多场仍有歧义时请用户选定。
- 「其他的都不通过」须有用户明确指定或引用的名单范围。范围不明时，列出查到的拟纳入名单请用户确认，等范围明确后再提交本批。续办只用用户确认的场次编号，不把确认后新出现的待办并入。若用户已明确指当前 HR 待提交结果的剩余人员，才在完整待办内按场次取差集。两位点名的人分属不同岗位，或待办中只剩一位，都不足以确定「其他的」指谁。
- 同一句既说「面试通过／不通过」又附评价正文（经历、优劣势、到岗情况等）：这是两项，分别是本人评价和正式轮次结论，不能只做一项。先读 `get_my_interview_evaluation_context`；窗口仍开则先 `submit_my_interview_evaluation`，回执 `saved=true` 后再 `confirm_interview_round_decision`。补评窗口是预定结束后 72 小时，且仅在本轮已有正式结论或流程已离开本轮时关闭；仍停本轮且无正式结论时，过了三天也能评。先写轮次结论会让超 72 小时的场次立刻不能补评。上下文显示窗口已关，就不要再提交评价，如实说未写入；不要改成申请内部留言，除非用户确认改留团队可见备注。
- 同一句既明确「通过」又说「人不行／能力一般／不太行」：轮次结论与本人评价结论分开问清再写，不能把保留意见默认成正式通过或把通过默认成个人好评。用户已选定其中一项时只做该项，另一项缺结论就停在该步。
- 已生效的正式结论不能改为相反结论；相同结论核实后告知已保存，不重复提交，不承诺改票。
- 只有明确要求通知候选人、发布对外结论或「预览并发布」才 `publish_candidate_result`。`ROUND_PASSED` 必须带末轮真实 `interviewId`，并满足正式结论；不要求先完成拟录用条件征询。拟录用条件征询在创建 Offer 前用 `send_hiring_terms_consultation`。用户说没过时禁止发面试已通过，对外结束使用 `RECRUITMENT_ENDED`。确认轮次不等于已通知候选人。

### 补充规则

- 本人评价是办理指令时，不因用户没说「提交」或（通过、不通过时）没给总分就改成查询或澄清；模板必填项缺失仍要问。续办只承接仍有效的真实用户结论和原评语；已保存或只有助手给出的结论时停止，不补写用户没提供的分数和字段。
- 用户说未通过、没过、挂了：轮次写 `FAILED`，对外发布用 `RECRUITMENT_ENDED`，禁止 `PASSED` 和 `ROUND_PASSED`。不能因为待办写着「发布面试结果」就发成已通过。
- 尚无正式轮次结论正是 `confirm_interview_round_decision` 要保存的事实，不是拒绝条件；不能改成 `publish_candidate_result` 再说缺正式结论。
- 事实查询明确给了场次号时，先用该编号调 `get_interview` 核实场次和姓名限制，不一致就停止，不展开别人的详情。没有有效编号时按姓名用 `search_applications` 和 `list_application_interviews` 定位。
- 只查本人评价时说「本人评价已提交 / 未提交」，不称为正式轮次结论；没查可操作性时不附加「不能再编辑」之类的判断。待提交评价既不是已决策，也不是已发布。
