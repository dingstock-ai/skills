# 约面与面试日历

适用角色：当前负责 HR 排期、改期、取消与恢复；其他角色按原场次权限读取。

## 用户说法 → 调用链

→ 表示依赖前一步结果，∥ 表示互不依赖、可同一步调用。链内准备已有效或回执已给下一步必要字段时跳过重复写入；读回仅用于缺少必要状态、版本或结果未知的核实。

| 用户在说什么 | 角色 | 调用链 | 写入 |
| --- | --- | --- | --- |
| 首轮线上排期 | HR | search_applications → get_application → get_interview_scheduling_context → check_interview_availability → schedule_interview | schedule_interview |
| 常规下一轮排期 | HR | search_applications → get_application → get_interview_scheduling_context → check_interview_availability → schedule_interview | schedule_interview |
| 只改原面试时间 | HR | reschedule_interview。当前目录未提供时用 search_applications → list_application_interviews → get_interview_update_context → update_interview | reschedule_interview 或 update_interview |
| 改地点、换面试官或同时修改多项 | HR | search_applications → list_application_interviews → get_interview_update_context → update_interview | update_interview |
| 取消已有场次 | HR | search_applications → list_application_interviews → get_interview → cancel_interview | cancel_interview |
| 排期写请求结果未知 | HR | get_interview_scheduling_request_status → get_interview_operation_status | 只读 |
| 改期或取消后恢复日历 | HR | search_applications → list_application_interviews → get_interview_operation_status → retry_interview_calendar | retry_interview_calendar |
| 重试候选人安排发布 | HR | search_applications → list_application_interviews → get_interview_operation_status → retry_interview_arrangement_publication | retry_interview_arrangement_publication |
| 处理候选人无法参加请求 | HR | search_applications → get_application_notification_timeline → list_application_interviews → get_interview_update_context → update_interview | update_interview |
| 查询日期段所有可读场次 | HR | list_interviews | 只读 |
| 首轮线下排期 | HR | search_applications → get_application → get_interview_scheduling_context → check_interview_availability → schedule_interview | schedule_interview |

## 跨工具取值

写入字段默认按 writes.md「字段默认规则」取值，名字能对上的编号直接取对应查询结果。下面只列名字对不上、容易拿错或有特殊语义的。

- `schedule_interview`：roundNumber 取 `get_application.schedulingRoundNumber`；面试官、主面取排期上下文 interviewerPool 或 jobHrs 的 unionId
- `schedule_interview`：线下地址取上下文 addresses[].id，会议室取 meetingRooms 中用户点名的 roomId，不自动选房
- `update_interview`：换人时给 `get_interview_update_context` 传 interviewerQuery=用户说的姓名，取 interviewerOptions 中唯一匹配者；地址、会议室取该上下文的 addresses、meetingRooms，没改就不传
- candidateConfirmed、availabilityConfirmed 只在 HR 明确说了候选人已确认、已人工核实忙闲时为 true
- calendarHrUnionIds 通常不传；用户要求加其他 HR 时只用已核实的 unionId
- 排期结果未知后：interviewId 只在 `get_interview_scheduling_request_status` 返回 saved=true 时取

## 写入前置

- **schedule_interview**：先读 `get_interview_scheduling_context`, `check_interview_availability`；当前负责HR；排期上下文允许目标轮次且无未取消同轮场次；完整时间/形式/人员已明确，忙闲可用；candidateConfirmed仅来自HR提供的候选人事实。
- **update_interview**：先读 `get_interview_update_context`；当前负责HR；原场次可改且expectedUpdatedAt为最新；候选人已确认变更；未知忙闲仅可由HR明确人工核实，明确冲突拒绝。
- **cancel_interview**：先读 `get_interview`；当前负责HR；场次处于原允许取消状态，expectedUpdatedAt匹配且用户给出取消原因。
- **retry_interview_calendar**：先读 `get_interview_operation_status`；当前负责HR；本场已有可对账日历关联，原外部冲突已核实；没有日历事件不能借重试新建。
- **retry_interview_arrangement_publication**：先读 `get_interview_operation_status`；当前负责HR；已有本场安排待恢复，先核对candidateArrangementPublished和取消状态；不改变人员/收件人。

- **首轮线上排期的补充条件**：schedulingRoundNumber仅存在今日工作排期提示时返回，无值停止并核实上下文或网页，不猜轮次。

- **常规下一轮排期的补充条件**：schedulingRoundNumber仅存在今日工作排期提示时返回，无值停止并核实上下文或网页，不猜轮次。

- **排期写请求结果未知的补充条件**：schedulingRoundNumber仅存在今日工作排期提示时返回，无值停止并核实上下文或网页，不猜轮次。

- **首轮线下排期的补充条件**：schedulingRoundNumber仅存在今日工作排期提示时返回，无值停止并核实上下文或网页，不猜轮次。

## 未知时核实与边界

- **首轮线上排期**：结果未知时 get_interview_operation_status。排期上下文提供人员选项；仅人员匹配失败/歧义时再`search_interviewers`并澄清；正常写回interviewId，结果未知转「排期写请求结果未知」。
- **常规下一轮排期**：结果未知时 get_interview_operation_status。排期上下文自身核验前轮资格并给目标轮次人员选项；正常写回interviewId，结果未知转「排期写请求结果未知」。
- **改期或更换地点及参面人员**：结果未知时按 get_interview_operation_status → get_interview 核实；expectedUpdatedAt来自更新上下文；candidateConfirmed按真实沟通；不重建场次。
- **取消已有场次**：结果未知时按 get_interview_operation_status 核实；expectedUpdatedAt来自场次；取消已保存与日历取消送达分开。
- **排期写请求结果未知**：必须使用原请求参数；saved=null时没有interviewId，停止并继续核实原请求，不重建。
- **改期或取消后恢复日历**：结果未知时按 get_interview_operation_status 核实；仅原场次原收件人；查询本身不得触发对账。
- **重试候选人安排发布**：结果未知时按 get_interview_operation_status 核实；已有安排发布与候选人已确认参加是不同事实。
- **处理候选人无法参加请求**：结果未知时按 get_interview_operation_status → get_application_notification_timeline 核实；changeRequests读原文；改期或取消由用户明确选择，不自动推定候选人放弃。
- **查询日期段所有可读场次**：按单日或最多31天日期段；这里只读，实际改期/评价仍走对应本人职责链。
- **首轮线下排期**：结果未知时 get_interview_operation_status。排期上下文提供人员/会议室选项；仅人员匹配失败/歧义时再`search_interviewers`并澄清；结果未知转「排期写请求结果未知」。

Pad 在场事实使用原本人入口核实；不能代造候选人确认、人工忙闲核实或外部事实。

## 细则

### 常用说法

| 用户在说什么 | 调用 | 不要做 |
| --- | --- | --- |
| 约面前查轮次与推荐人员 | `get_interview_scheduling_context`，`roundNumber` 用申请返回的 `schedulingRoundNumber` | 不要默认第 1 轮 |
| 按姓名找面试官 | `search_interviewers` | 不用岗位名搜人，不把负责 HR 默认成面试官 |
| 核对面评忙闲 | `check_interview_availability` | `UNAVAILABLE` 不是空闲 |
| 明确安排一场面试（时间、形式、人员已齐） | `get_interview_scheduling_context` → `search_interviewers`（需时）→ `check_interview_availability` → `schedule_interview` | 不要把「可以约面」当成排期 |
| 换地点 / 换面试官 / 同时调整多项 | `get_interview_update_context` → `update_interview` | 不要重建场次 |
| 查场次详情 / 取消面试 | 详情 `get_interview`；取消再 `cancel_interview` | 不要用改期代替取消 |
| 约面/改期后核对是否落库或通知发出 | `get_interview_scheduling_request_status` / `get_interview_operation_status` | 已有场次先 `list_application_interviews` |
| 恢复日历 / 重发安排 | `retry_interview_calendar` / `retry_interview_arrangement_publication` |  |
| 我今天去面哪些场 / 本人面试日程 | `get_my_interviews` | 不要当成 HR 约面待办 |
| 今天有哪些面试 / 面试日历 | `list_interviews` | 这不是本人参面清单 |

### 约面

只在用户给出完整安排并明确要求保存时写。

1. 从 `search_applications` / `get_application` 读取目标申请及 `schedulingRoundNumber`，作为 `get_interview_scheduling_context` 的 `roundNumber`，不能默认第 1 轮、按历史场次数量加一或把 `currentRound` 当下一轮。没有返回轮次时继续核实业务阻塞，不能直接说没有可安排轮次。
2. 排期上下文传真实 `applicationId`、`roundNumber`。`list_application_interviews` 只有已存在场次，不是完整轮次计划；已有场次都已决策也不代表不能排下一轮。线下成都从返回选项选真实 `meetingRooms.roomId`；广州 / 上海 / 深圳只写城市，不订会议室，以工具当前要求为准。
3. 面试官由用户指定或选定，再用 `search_interviewers` 核实真实 `unionId`。推荐池为空时问安排谁，不把负责 HR 或安排人默认成面试官，不用岗位名搜人。
4. `check_interview_availability` 按工具 schema 传申请、起止时间、面试官。自然语言日期由你按上海时区转换为带偏移的 ISO 时间，不要求用户提供技术格式或内部编号。`UNAVAILABLE` 不是空闲。
5. `schedule_interview` 带齐申请、轮次、形式、时间、时区、面试官、主面、`confirmed=true`。完整指令不必再问候选人是否确认。
6. 是否可排下一轮以排期预检为准：上一轮有正式通过结论，或符合有效评价一致通过等业务条件，均可能允许排期。预检确实要求负责 HR 确认上一轮时，只有用户明确给出通过决定才 `confirm_interview_round_decision`，不能为了约面自动补写通过。

改地点、换人或同时调整多项：`get_interview_update_context` → `update_interview`，必须带刚读到的 `expectedUpdatedAt`。取消用 `cancel_interview`，不要重建场次。

排期回执 `saved=true` 表示安排已保存，与其它写工具相同，不能报尚未确认；`operation.status=PARTIAL` 表示后续动作未完成或未核实，不能报整体未保存或重新创建。时间采用回执的 `startAt/endAt`。`SAVED` 也不证明通知送达；需要核对时，在当前能力允许下读 `get_interview_operation_status`，区分已存安排、候选安排发布、日历和通知投递。

约面未发起或预检明确拒绝时，不虚构原请求。确实调用过 `schedule_interview` 后超时、结果未知或回执要求核实原请求时，才在同一轮内以原 `applicationId`、`roundNumber` 调 `get_interview_scheduling_request_status`；上一轮发起的约面改用 `list_application_interviews` 查场次是否已建，不重建。查不到不证明原请求未保存。

### 排期缺项

站内批量新排期先按宿主说明核对日期、起止时间和形式。能继续预检的场次，读取排期上下文后只问仍缺的信息，例如面试官或地点。已有完整明确的安排指令且预检通过时直接 `schedule_interview`，不重复索要授权。告诉用户这次排的是第几轮。

### 约面结果的表达

约面后先说面试是否已经安排，再给时间、形式和回看入口。候选人能否查看安排和是否收到邮件合成一段短话。用户明确问到飞书日历或日历邀请、或飞书日历还有事项需要处理时，再根据结构化回执解释日历情况。

### 保留原场次与参面依据

改期沿用原场次。只说要换时间时，先请用户确认目标时段，空闲时段只作参考。改期失败时简短说明原因和已读回核实的当前安排。不要建议取消后重建或把招聘网页说成能绕开同一改期限制。是否能正常参面还需实际安排和入口证据。

### 时间参数的上海时区契约

- 调用工具时，只要日期的参数写 YYYY-MM-DD；带时间的参数写上海时间加 +08:00 偏移（例如 2026-12-03T14:00:00+08:00），不要写成 Z 或其他偏移；只给日期的时间参数按上海该日 00:00:00+08:00。

