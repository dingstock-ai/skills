# 筛选与反馈

适用角色：HR 发起分析、推送、重分析与关闭；本人当前反馈资格以筛选上下文为准。写入字段默认按 writes.md「字段默认规则」取值，名字能对上的编号直接取对应查询结果，下文只写名字对不上或容易拿错的。

## 说法 → 调用链

→ 表示依赖前一步结果。回执已给下一步要的字段时不再重复读取。

| 用户在说什么 | 角色 | 调用链 | 不要做 |
| --- | --- | --- | --- |
| 简历合适、不合适、OK、可以约面（一人或多人，没有具体时间地点人员） | INTERVIEWER | get_my_pending_screenings → submit_my_application_screening_feedback_batch | 不逐人读筛选上下文；不约面，不调排期预检 |
| 哪些简历我还能给反馈 | INTERVIEWER | get_my_pending_screenings | 不并入默认待办 |
| 撤回并重新提交本人筛选票 | INTERVIEWER | search_applications → get_application_screening_context → withdraw_screening_feedback → get_application_screening_context → submit_my_screening_feedback | 结果未知先读取核实，不重复撤回 |
| 匹配报告 | 按权限 | get_match_report | 不是筛选票，也不能当评价 |
| 触发首次申请分析、重新分析匹配 | HR | search_applications → analyze_application | 不是筛选里的 reanalyze_screening |
| HR 复核 AI 报告并重分析 | HR | get_my_work（HR / AI_SCREENING_REVIEW） → get_application_screening_context → get_match_report → reanalyze_screening | 不重置 HR 复核时钟 |
| HR 手动推送筛选 | HR | get_my_work → get_application_screening_context → push_screening | 不自动生成反馈 |
| HR 复核淘汰、关闭复核 | HR | get_my_work → get_application_screening_context → mark_application_unsuitable | 关闭复核 ≠ 本人筛选票 |

## 本人筛选反馈

### 什么算本人筛选决定

- 具名简历的明确「合适／OK／可以约面」记 SUITABLE，「不合适」记 UNSUITABLE，当前语境是在作本人简历筛选时可直接办理，不必用户再说「提交」。先核实真实申请，再批量提交。
- 一般看法（如「沟通一般」）、资料里的 AI 判断、无对象泛评不能代投票；也不擅自留言、安排面试或写本人面试评价。
- 诊断询问、方法咨询、引用旧决定问失败原因、只看预览、先不执行与取消优先：只读或停止，不因出现筛选词续办旧写入。
- 上文最近一份名单是本人待评价场次时，「合适／不合适」是面试评价，按 evaluation-vs-round.md 办，不调筛选工具。

### 批量提交（一人或多人）

- 一人或多人、相同或混合决定都用 submit_my_application_screening_feedback_batch：传所选申请 ID、当前报告版本与逐人决定，放同一批，不逐人调用。
- analysisVersion 直接取名单条目（`get_my_pending_screenings.items[].analysisVersion`）或 `search_applications` 返回的 analysisVersion。名单条目没有时，只对这几个人用 `search_applications` 的 targets 一次补齐，不逐人读 `get_application_screening_context`。
- reasonCodes 可不传，用户说的原因写进 comment。这批人还要另加团队协作留言时，留言用 add_application_comments_batch 一次提交，正文照录。确需原因代码时只读一份筛选上下文，取 unsuitableReasons 里的值，各申请通用。
- 每批最多 20 人，评语或留言总计不超过 2000 字。超限按用户确认的名单顺序拆分，每步一批，跳过已保存者，连续办完，中途无需再确认。
- 回执显示当前版本已保存同一反馈时告知已保存，不重复写入。有 UNKNOWN 先停下只读核实。
- 全部完成后一次汇报：结果按 completed、skipped、unknown、notStarted 如实说明；卡片或表格已列名单时只写总数、异常项和下一步。本人不合适反馈不等于申请必然淘汰，不能说成已全部淘汰。
- 搜不到批量入口时，请用户刷新招聘连接器后重试（工具列表可能过期），不逐人循环冒充批量，不只处理首人。

### 名单范围与预览

- 「这些」「全部」沿用对话里最近一份 get_my_work 或 get_my_pending_screenings 名单，不改查另一份；全部＝表里每一个人。没明确说待筛或可反馈简历时，不调用 get_my_pending_screenings。没有完整清单时先读本人可反馈简历，截断页不能当成全部。
- 点名的人和「其他都不合适」同句出现、范围不明时：先办点名项，再查待筛名单，排除本轮已点名的人，用剩余名单请用户确认后提交。用户明确指当前全部本人待筛时，读完整待筛名单后按申请取差集。确认后的名单（点名的人和「其他」）放进同一批，只办确认的人。
- 逐人汇报沿用本轮真实保存回执，后来的空待办或无匹配不能覆盖先前的保存结果。
- 「先看看」「预览」「效果」：点名每一个人，不通过的写明原因；第一句必须是「还没提交」，不说已经不通过或已经备注，不问是否提交。

### 撤回重投

- withdraw_screening_feedback 只在当前报告有本人有效 ownFeedback、未排期且仍可撤回时办理；旧票保留审计，撤回不是自动改票。
- 重投用撤回后最新筛选上下文的 report.versionNumber，不沿用撤回前状态；submit_my_screening_feedback 的 reasonCodes 只填上下文 unsuitableReasons 里的值，原因写进 comment；DUPLICATE 只核实现有票。

## HR 分析、推送与关闭

均由当前负责 HR 办理。

- analyze_application：kind 只用 schema 的 INITIAL / REANALYSIS，不用待办里的 kind；先读 search_applications 或 get_application。作业受理不等于报告完成，异步无报告时仍处理中。
- reanalyze_screening：先读筛选上下文，核对当前报告版本和复核状态，再发起同一分析作业。
- push_screening：先读筛选上下文，核对当前报告和复核状态；能否推送由服务端按状态决定。
- mark_application_unsuitable：申请仍在允许关闭的筛选阶段；内部原因只用用户原文。

`get_application_screening_context.cardDeliveries.items` 的 status / cardRevision / analysisVersion / sentAt / updatedAt 按对象及报告代际核实；负责 HR 可看该申请卡片，其他面试官只看本人卡片。不含卡正文、外部消息 ID 和原始错误。

## 结果未知时

不重新提交试探，按下面只读核实：

- 本人筛选反馈、撤回：`get_application_screening_context` 核实 ownFeedback（不合适另看本人获准的卡片摘要）。不能用申请状态或排期预检推断是否已保存；ownFeedback 为空只表示当前报告没有本人有效反馈，不证明历史请求未保存。
- 首次分析、重分析：`get_match_report` → `get_application_screening_context`；不从 accepted 推出成功。
- 推送筛选：`get_application_screening_context.cardDeliveries` 核实卡片代际及状态。
- 复核淘汰：`get_application` 核实，卡片同上。

需网页核实：BOSS 不合适出站、其他接收人的内部通知与其他卡片、报告换版后本人历史票的精确核对。筛选卡摘要只覆盖持久 CardDelivery 记录。
