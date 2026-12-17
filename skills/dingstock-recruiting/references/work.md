# 待办、岗位订阅与通知

适用角色：HR、面试官、管理员按本人职责读取待办与通知；岗位订阅按本人权限办理。

## 用户说法 → 调用链

→ 表示依赖前一步结果，∥ 表示互不依赖、可同一步调用。链内准备已有效或回执已给下一步必要字段时跳过重复写入；读回仅用于缺少必要状态、版本或结果未知的核实。

| 用户在说什么 | 角色 | 调用链 | 写入 |
| --- | --- | --- | --- |
| 查看默认需要本人处理 | HR | get_my_work → get_application_work_tasks | 只读 |
| 查等待他人与已完成 | HR | list_my_work_queue | 只读 |
| 查本人待办与单申请任务 | INTERVIEWER | get_my_work → get_application_work_tasks | 只读 |
| 确认身份环境及scope（我是谁、我有哪些权限） | ADMIN / HR / INTERVIEWER | get_current_identity | 只读 |
| 核对本人招聘通知 | ADMIN / HR / INTERVIEWER | get_my_notifications | 只读 |

## 写入前置

本场景不授权写入；只读结果不表示已办理。

## 未知时核实与边界

- **查看默认需要本人处理**：默认排除HR人工复核且按申请折叠；任务数量不称人数。
- **查等待他人与已完成**：分别用WAITING和COMPLETED；不能以等待为本人可写。
- **查本人待办与单申请任务**：duty=INTERVIEWER，确需按事项时传kind；不把HR轮次结论当本人评价。
- **确认身份环境及scope**：按需核对；环境不是不外发保证；实际对象仍逐次校验。
- **核对本人招聘通知**：仅本人通知；不能当成其他接收人的发送回执。

通知仅能核对本人；报表与通知路由配置使用原网页或本人入口。其他接收人的内部通知不能由本人通知反推。

## 细则

### 常用说法

| 用户在说什么 | 调用 | 不要做 |
| --- | --- | --- |
| 全部待办 / 今日工作 / 要处理什么 | `get_my_work`，不传 `duty` 和 `kind` | 不要查普通或非招聘待办 |
| 按事项类型查待办 | `get_my_work` 加对应 `kind`（约面 `INTERVIEW_SCHEDULING`、缺评等待 `INTERVIEW_FEEDBACK_WAITING`、背调 `BACKGROUND_CHECK`、选录用路径 `HIRING_PATH_CONFIRMATION`、Offer `OFFER_CONFIRMATION` 等） | 未点名事项时不要传 `kind` |
| 面试官职责待办 | `get_my_work({ duty: "INTERVIEWER" })` | 不要混入 HR 待办 |
| HR 职责待办 | `get_my_work({ duty: "HR" })` | 不要混入面试官欠评 |
| 看看哪些需要提交面试结果 / 哪些待确认本轮结果 | `get_my_work({ duty: "HR", kind: "INTERVIEW_ROUND_DECISION" })` | 只查 HR 正式轮次待确认，不写结论，不混本人评分或候选人发布 |
| 哪些需要提交本人评价 | `get_my_work({ duty: "INTERVIEWER", kind: "INTERVIEW_EVALUATION" })` | 只查询，不代交评分 |
| 哪些待通知 / 发布结果 | `get_my_work({ duty: "HR", kind: "CANDIDATE_RESULT_PUBLICATION" })` | 只查询，不实际发布 |
| 我的通知 | `get_my_notifications` | 发给候选人的通知用 `get_application_notification_timeline` |
| 岗位订阅 | 看 `get_my_job_subscription`；改 `set_my_job_subscription` |  |

### 查询口径

- 上表按事项和职责查询的名单都是只读，不授权任何写入。不要用全部待办冒充指定事项的名单，也不要把某个职责的清单说成全部待办。
- 本人待办与待筛简历按服务端返回的完整结果一次列全，不自行裁成前 20 条或让用户翻页。
- 「待办理入职资料／录用资料」属于录用资料办理，不是背调：用 `get_my_work({ duty: "HR", kind: "OFFER_CONFIRMATION" })`，按返回的状态定位。已接受 Offer、只待记录实际入职的申请不混入这份名单。问负责 HR 时用 `get_application` 核实，不把查询者当成负责 HR；已有 Offer 时不提示重新创建。

### 待办表格与链接

列候选人、岗位、事项、状态和截止时间。对支持站内链接的外部宿主，调整排序或分组时保留返回行中的真实姓名链接。重建表格时按导航的行列绑定链接，同名申请逐行核对。站内已渲染卡片时按宿主规则回应。
