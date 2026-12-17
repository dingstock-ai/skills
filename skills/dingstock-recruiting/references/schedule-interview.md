# 约面与面试日历

适用角色：当前负责 HR 排期、改期、取消与恢复；其他角色按原场次权限读取。写入字段默认按 writes.md「字段默认规则」取值，名字能对上的编号直接取对应查询结果，下文只写名字对不上或容易拿错的。

## 说法 → 调用链

→ 表示依赖前一步结果。回执已给下一步要的字段时不再重复读取。

| 用户在说什么 | 角色 | 调用链 | 不要做 |
| --- | --- | --- | --- |
| 安排一场面试（首轮或下一轮，线上或线下；时间、形式、人员已齐） | HR | search_applications → get_application → get_interview_scheduling_context →（人员需核实时 search_interviewers）→ check_interview_availability → schedule_interview | 不把「可以约面」当排期；不默认第 1 轮 |
| 约面前查轮次与推荐人员 | HR | get_interview_scheduling_context | roundNumber 用申请的 schedulingRoundNumber |
| 按姓名找面试官 | HR | search_interviewers | 不用岗位名搜人，不把负责 HR 默认成面试官 |
| 核对面试官忙闲 | HR | check_interview_availability | `UNAVAILABLE` 不是空闲 |
| 只改原面试时间 | HR | reschedule_interview；当前目录没有时 search_applications → list_application_interviews → get_interview_update_context → update_interview | 不重建场次 |
| 改地点、换面试官或同时改多项 | HR | search_applications → list_application_interviews → get_interview_update_context → update_interview | 不重建场次 |
| 处理候选人无法参加请求 | HR | search_applications → get_application_notification_timeline → list_application_interviews → get_interview_update_context → update_interview | 改期或取消由用户明确选择，不推定候选人放弃 |
| 查场次详情、取消面试 | HR | search_applications → list_application_interviews → get_interview（→ cancel_interview） | 不用改期代替取消 |
| 约面或改期后核对是否落库、通知是否发出 | HR | get_interview_scheduling_request_status → get_interview_operation_status | 已有场次先 list_application_interviews |
| 改期或取消后恢复日历 | HR | search_applications → list_application_interviews → get_interview_operation_status → retry_interview_calendar | 没有日历事件不能借重试新建 |
| 重试候选人安排发布 | HR | search_applications → list_application_interviews → get_interview_operation_status → retry_interview_arrangement_publication | 不改变人员、收件人 |
| 今天有哪些面试、面试日历 | HR | list_interviews（单日或最多 31 天） | 不是本人参面清单；只读 |
| 我今天去面哪些场、本人面试日程 | 本人 | get_my_interviews | 不当成 HR 约面待办 |

## 约面

只在用户给出完整安排并明确要求保存时写。完整指令且预检通过时直接 `schedule_interview`，不再问候选人是否确认，不重复索要授权。

1. 轮次：`roundNumber` 取 `get_application.schedulingRoundNumber`，不默认第 1 轮、不按历史场次数加一、不把 `currentRound` 当下一轮。它只在今日工作有排期提示时返回；没有时继续核实上下文或业务阻塞，不猜轮次，也不直接说没有可安排轮次。告诉用户这次排的是第几轮。
2. 排期上下文传真实 `applicationId`、`roundNumber`。`list_application_interviews` 只有已存在场次，不是完整轮次计划；已有场次都已决策也不代表不能排下一轮。排期上下文自身核验前轮资格，有未取消的同轮场次时不排。
3. 人员：面试官由用户指定或选定，不从推荐池自选；unionId 取上下文 interviewerPool 或 jobHrs；用户点名的人匹配失败或有歧义时再 `search_interviewers` 澄清。推荐池为空时问安排谁，不把负责 HR 或安排人默认成面试官。calendarHrUnionIds 通常不传，用户要求加其他 HR 时只用已核实的 unionId。
4. 地点：线下地址取上下文 addresses[].id；成都会议室取 meetingRooms 中用户点名的 roomId，不自动选房；广州 / 上海 / 深圳只写城市不订会议室，以工具当前要求为准。
5. `check_interview_availability` 按 schema 传申请、起止时间、面试官；自然语言日期由你换算，不要求用户提供技术格式或内部编号。
6. `schedule_interview` 带齐申请、轮次、形式、时间、时区、面试官、主面、`confirmed=true`。candidateConfirmed、availabilityConfirmed 只在 HR 明确说候选人已确认、已人工核实忙闲时为 true。
7. 能否排下一轮以排期预检为准：上一轮正式通过，或有效评价一致通过等条件都可能允许。预检要求负责 HR 确认上一轮时，只有用户明确给出通过决定才 `confirm_interview_round_decision`，不为约面自动补写通过。

批量新排期先按宿主说明核对日期、起止时间和形式；能继续预检的场次读排期上下文后只问仍缺的信息（如面试官或地点）。

## 改期与取消

- 改期沿用原场次。只说换时间时先请用户确认目标时段，空闲时段只作参考。
- `update_interview` 必须带刚从 `get_interview_update_context` 读到的 `expectedUpdatedAt`；候选人已确认变更才改。换人时给更新上下文传 interviewerQuery=用户说的姓名，取 interviewerOptions 中唯一匹配者；地址、会议室取该上下文的 addresses、meetingRooms，没改就不传。忙闲未知只在 HR 明确人工核实后才改，明确冲突拒绝。
- `cancel_interview`：先读 `get_interview`，`expectedUpdatedAt` 取自场次，用户须给出取消原因。取消已保存与日历取消送达分开说。
- 改期失败时简短说明原因和读回核实的当前安排；不建议取消后重建，不说招聘网页能绕开同一改期限制。
- `retry_interview_calendar` 只对原场次原收件人，需本场已有可对账日历关联且原外部冲突已核实；查询本身不触发对账。`retry_interview_arrangement_publication` 先核对 candidateArrangementPublished 和取消状态。

## 回执与表达

- `saved=true` 表示安排已保存，不能报尚未确认；`operation.status=PARTIAL` 表示后续动作未完成或未核实，不能报整体未保存或重新创建。时间采用回执的 `startAt/endAt`。
- `SAVED` 不证明通知送达；需要时读 `get_interview_operation_status`，区分已存安排、候选人安排发布、日历和通知投递。已发布安排与候选人已确认参加是不同事实。
- 约面后先说面试是否已安排，再给时间、形式和回看入口；候选人能否查看安排和是否收到邮件合成一段短话。用户问到飞书日历或日历还有事项要处理时，再按结构化回执解释日历情况。
- 是否能正常参面还需实际安排和入口证据。Pad 在场事实用本人原入口核实；不能代造候选人确认、人工忙闲核实或外部事实。

## 结果未知时

不重新提交试探，按下面只读核实：

- 约面：只有确实调用过 `schedule_interview` 后超时、结果未知或回执要求核实时，才在同一轮内用原 `applicationId`、`roundNumber` 调 `get_interview_scheduling_request_status`；interviewId 只在它返回 saved=true 时取，saved=null 时没有 interviewId，继续核实原请求，不重建。上一轮发起的约面改用 `list_application_interviews` 查场次是否已建；查不到不证明未保存。约面未发起或预检明确拒绝时，不虚构原请求。
- 改期、换人、取消、恢复日历、重发安排：`get_interview_operation_status`（改期再 `get_interview`）。
- 候选人无法参加：`get_interview_operation_status` → `get_application_notification_timeline`，changeRequests 读原文。

## 时间参数（上海时区）

只要日期的参数写 YYYY-MM-DD；带时间的参数写上海时间加 +08:00（例如 2026-12-03T14:00:00+08:00），不写 Z 或其他偏移；只给日期的时间参数按上海该日 00:00:00+08:00。
