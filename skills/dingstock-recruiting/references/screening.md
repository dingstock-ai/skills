# 筛选与反馈

适用角色：HR 发起分析、推送、重分析与关闭；本人当前反馈资格以筛选上下文为准。

## 用户说法 → 调用链

→ 表示依赖前一步结果，∥ 表示互不依赖、可同一步调用。链内准备已有效或回执已给下一步必要字段时跳过重复写入；读回仅用于缺少必要状态、版本或结果未知的核实。

| 用户在说什么 | 角色 | 调用链 | 写入 |
| --- | --- | --- | --- |
| 触发首次申请分析 | HR | search_applications → analyze_application | analyze_application |
| HR复核AI报告并重分析 | HR | get_my_work → get_application_screening_context → get_match_report → reanalyze_screening | reanalyze_screening |
| HR手动推送筛选 | HR | get_my_work → get_application_screening_context → push_screening | push_screening |
| HR复核淘汰 | HR | get_my_work → get_application_screening_context → mark_application_unsuitable | mark_application_unsuitable |
| 本人投可约面票 | INTERVIEWER | get_my_pending_screenings → get_application_screening_context → submit_my_screening_feedback | submit_my_screening_feedback |
| 本人投不合适票 | INTERVIEWER | get_my_pending_screenings → get_application_screening_context → submit_my_screening_feedback | submit_my_screening_feedback |
| 撤回并重新提交本人筛选票 | INTERVIEWER | search_applications → get_application_screening_context → withdraw_screening_feedback → get_application_screening_context → submit_my_screening_feedback | withdraw_screening_feedback、submit_my_screening_feedback |

## 跨工具取值

写入字段默认按 writes.md「字段默认规则」取值，名字能对上的编号直接取对应查询结果。下面只列名字对不上、容易拿错或有特殊语义的。

- `submit_my_screening_feedback`：analysisVersion 取 `get_application_screening_context.report.versionNumber`
- `submit_my_screening_feedback`：reasonCodes 只填上下文 unsuitableReasons 里的选项值，用户说的原因写进 comment
- `analyze_application`：kind 只用 schema 的 INITIAL / REANALYSIS，不用待办里的 kind

### 多人批量提交本人筛选反馈

- 多人用 submit_my_application_screening_feedback_batch，传所选申请 ID、当前报告版本与逐人决定；缺失的定位用 search_applications 的 targets 一次补齐。每批最多 20 人，评语或留言总计不超过 2000 字。超限按用户确认的名单顺序拆分，每步一批，跳过已保存者，连续办完，中途无需再确认。有 UNKNOWN 先停下只读核实。全部完成后一次汇报，卡片或表格已列名单时只写总数、异常项和下一步。

### get_application_screening_context 的核实字段与权限

cardDeliveries.items中的status/cardRevision/analysisVersion/sentAt/updatedAt按对象及报告代际核实；负责HR可看该申请卡片，其他显式面试官只看本人卡片。无卡正文、外部消息ID和原始错误。

## 写入前置

- **analyze_application**：先读 `search_applications` / `get_application`；当前负责HR、申请允许分析；模型作业受理不等于报告完成。
- **reanalyze_screening**：先读 `get_application_screening_context`；当前负责HR；核对当前报告版本/复核状态，再发起同一分析作业。
- **push_screening**：先读 `get_application_screening_context`；当前负责HR；核对当前筛选报告和复核状态，原服务按可推送状态决定，不自动生成反馈。
- **mark_application_unsuitable**：先读 `get_application_screening_context`；当前负责HR；申请仍在允许关闭的筛选阶段，内部原因仅用户原文。
- **submit_my_screening_feedback**：先读 `get_application_screening_context`；本人具有当前报告反馈资格，analysisVersion匹配；用户明确决定，DUPLICATE只核实现有票。
- **withdraw_screening_feedback**：先读 `get_application_screening_context`；当前报告有本人的有效ownFeedback且仍可撤回；撤回后不是自动改票。

## 未知时核实与边界

- **触发首次申请分析**：结果未知时按 get_match_report → get_application_screening_context 核实；kind按实际请求；异步无报告时仍处理中，不从accepted推出成功。
- **HR复核AI报告并重分析**：结果未知时按 get_match_report → get_application_screening_context 核实；kind=AI_SCREENING_REVIEW；重分析不重置HR复核时钟。
- **HR手动推送筛选**：结果未知时按 get_application_screening_context 核实；get_application_screening_context.cardDeliveries核实持久卡片代际及状态；BOSS不合适出站及其他卡片需网页核实
- **HR复核淘汰**：结果未知时按 get_application 核实；get_application_screening_context.cardDeliveries核实持久卡片代际及状态；BOSS不合适出站及其他卡片需网页核实
- **本人投可约面票**：结果未知时 get_application_screening_context。decision=SUITABLE；analysisVersion取get_application_screening_context.report.versionNumber，只按本人明确决定提交，结果未知时核实ownFeedback。
- **本人投不合适票**：结果未知时 get_application_screening_context。decision=UNSUITABLE；analysisVersion取get_application_screening_context.report.versionNumber；结果未知时核实ownFeedback及本人获准卡片摘要，BOSS不合适出站/其他卡片仍需网页核实。
- **撤回并重新提交本人筛选票**：结果未知时 get_application_screening_context。仅未排期且原状态允许才撤，旧票保留审计；撤回后用最新筛选上下文的report.versionNumber重投，不沿用撤回前状态。

写入后报告换版的本人历史票精确核对、筛选淘汰 BOSS 出站及其他接收人内部通知仍需网页核实。筛选卡摘要只覆盖持久 CardDelivery 记录。

## 细则

### 常用说法

| 用户在说什么 | 调用 | 不要做 |
| --- | --- | --- |
| 匹配报告 | `get_match_report` | 不是筛选票，也不能当评价 |
| 重新分析匹配 | `analyze_application` | 不是筛选里的 `reanalyze_screening` |
| 简历 OK / 合适 / 可以约面（没有具体时间地点人员） | `get_application_screening_context` → `submit_my_screening_feedback` | 不要约面，不要调排期预检 |
| 推送筛选 / 重分析 / 关闭复核 | `push_screening` / `reanalyze_screening` / `mark_application_unsuitable` | 关闭复核 ≠ 本人筛选票 |
| 撤回本人筛选反馈 | `withdraw_screening_feedback` | 结果未知先读取核实，不重复撤回 |
| 哪些简历我还能给反馈 | `get_my_pending_screenings` | 不要并入默认待办 |

### 续接待筛名单和预览

点名筛选与「其他都不合适」同句出现时，名单范围不明就按正文先办点名项，免读本附录。再查待筛名单，排除本轮已点名的人，仅用剩余名单提问，收到确认后再提交。用户明确指定当前全部本人待筛时，先读完整待筛名单，再按申请计算差集。确认具体名单后只办理确认的人。批量工具只接收本轮原文点名项，名单里的其余人走单人筛选流程。逐人汇报时沿用本轮真实保存回执，后来的空待办或无匹配不能覆盖先前的保存结果。

用户说这些或全部时沿用对话里最近一份 get_my_work 或 get_my_pending_screenings 名单，不要改查另一份，全部=表里每一个人，不要只挑确认本轮结果。没明确说待筛或可反馈简历，不要调用 get_my_pending_screenings。先看看、预览、效果必须点名每一个人，不能按简历不通过处理的要写明原因，第一句必须是还没提交，不许说已经不通过或已经备注，不要问是否提交。

### 口语决定与写入核实

用户说“简历OK”“简历合适”“可以约面”且未给出具体面试安排时，表示本人筛选决定SUITABLE，先读get_application_screening_context，尚未保存时用submit_my_screening_feedback，当前版本已保存同一反馈则告知已保存、不重复写入；不能改调排期上下文或创建面试。筛选写入失败或超时，重新读取筛选上下文的ownFeedback核实，不能用申请状态或排期预检推断是否已保存；ownFeedback为空仅表示当前报告无本人有效反馈，不证明历史请求未保存，不自动重试写操作。

### 筛选判别与优先级

筛选口语约定：具名简历的明确“合适／不合适／可约面”判断，在当前语境是在作本人简历筛选决定时，可直接表示execute：合适、可约面对应SUITABLE，不合适对应UNSUITABLE，先核实真实申请与本人筛选上下文再提交本人反馈，无需机械再说“提交”；明确整批相同决定才用批量工具。不能把“某人沟通一般”等一般看法、资料里的AI判断或无对象泛评代投票，也不擅自留言、安排面试或写个人面试评价。整段意图中诊断询问、方法咨询、引用旧决定问失败原因、只看预览、先不执行与取消优先，只读或停止，不因出现筛选词续办旧写入。

### 批量写入的预览与授权

用户明确要求对“全部/这批”简历执行相同筛选决定或同时添加原文留言时，优先使用当前宿主实际提供的批量入口，由服务端完整处理所指清单。没有批量入口时，说明能力限制，不以逐人循环冒充批量，不要只处理首人；没有完整清单时先读取本人可反馈简历或待办，截断页不能当成全部。结果按 completed、skipped、unknown、notStarted 如实说明；本人不合适反馈不等于申请必然淘汰，不能把已投票说成已全部淘汰。未知写入不自动重试。

