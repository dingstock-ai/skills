# 岗位与招聘进度

适用角色：HR、面试官、管理员按原对象权限只读；负责岗位、订阅和可读岗位范围分别核实。

## 用户说法 → 调用链

→ 表示依赖前一步结果，∥ 表示互不依赖、可同一步调用。链内准备已有效或回执已给下一步必要字段时跳过重复写入；读回仅用于缺少必要状态、版本或结果未知的核实。

| 用户在说什么 | 角色 | 调用链 | 写入 |
| --- | --- | --- | --- |
| 查本人负责岗位和岗位招聘进度 | HR | get_my_responsible_jobs → (get_job ∥ get_job_hiring_progress) | 只读 |
| 核对本人岗位需求目录 | HR | list_my_job_requirements | 只读 |
| 订阅岗位并保存个人接收条件 | INTERVIEWER | search_jobs → list_my_job_requirements → get_my_job_subscription → set_my_job_subscription | set_my_job_subscription |
| 退出岗位订阅 | INTERVIEWER | search_jobs → get_my_job_subscription → set_my_job_subscription | set_my_job_subscription |
| 修改个人接收条件 | INTERVIEWER | search_jobs → list_my_job_requirements → get_my_job_subscription → set_my_job_subscription | set_my_job_subscription |
| 摘掉个人接收条件 | INTERVIEWER | search_jobs → get_my_job_subscription → set_my_job_subscription | set_my_job_subscription |
| 治理读取岗位详情及进度 | ADMIN | search_jobs → get_job → get_job_hiring_progress | 只读 |

## 写入前置

- **set_my_job_subscription**：先读 `get_my_job_subscription`；显式面试官修改本人订阅；若条件被裁剪，必须用户补齐完整目标条件，不能拿截断文本覆盖。

## 未知时核实与边界

- **查本人负责岗位和岗位招聘进度**：负责人关系不等于订阅关系；空申请岗位也保留。
- **核对本人岗位需求目录**：只读本人；新增编辑需求和岗位配置仍在网页。
- **订阅岗位并保存个人接收条件**：结果未知时按 get_my_job_subscription 核实；只写本人；当前负责HR不可同时订阅为筛选面试官；条件正文作快照。
- **退出岗位订阅**：结果未知时按 get_my_job_subscription 核实；subscribed=false；退出撤销后续资格，不自动删除旧卡。
- **修改个人接收条件**：结果未知时按 get_my_job_subscription 核实；保存用户明确新条件快照；不改变旧报告接收判定，目录编辑也不自动覆盖该快照。
- **摘掉个人接收条件**：结果未知时按 get_my_job_subscription 核实；通过set_my_job_subscription保留subscribed=true并明确移除条件快照；具体清空字段按schema填写；不等于退订岗位，不追溯改旧报告。
- **治理读取岗位详情及进度**：ADMIN治理读不自动获得岗位或HR流程写权；岗位编辑留网页。

岗位、JD、轮次模板仍在原网页配置；无对应注册工具时停止，不绕过 HTTP/SQL。

## 细则

### 常用说法

| 用户在说什么 | 调用 | 不要做 |
| --- | --- | --- |
| 岗位详情 | `get_job({ jobName })`，或 `search_jobs` → `get_job` | 重名先选择，不猜岗位编号 |
| 查看招聘进度 / 岗位招到几个人 | `get_job_hiring_progress({})`，点名某岗再加 `jobId` | 不是漏斗统计；不要对每个负责岗位循环 |
| 我负责哪些岗位 / 我的负责岗位 | `get_my_responsible_jobs({})` | 不用待办、岗位订阅、岗位需求目录或可读岗位列表推断 |
| 岗位需求目录 | `list_my_job_requirements` |  |

报表周期和招聘指标见 [reports.md](reports.md)。

### 岗位名称与拒绝原因

按岗位名查看详情可用get_job的jobName由服务端定位，也可先查真实jobId；不要猜编号或把列表序号当编号。NOT_FOUND仅表示对象不存在或不在当前可读范围，不能直接解释为用户没有权限。多个匹配岗位时展示真实候选请用户选择，不自行挑选。

### 本人负责岗位

本人负责岗位指当前员工是负责HR的岗位，使用get_my_responsible_jobs查询完整名单，包括无申请或无待办的岗位。待办只反映当前需要处理的事项，可包含筛选或参面职责；岗位订阅只表示本人在筛选面试官名单，岗位需求目录只表示个人筛选条件，普通岗位搜索只表示当前可读。不得拿待办、订阅、需求目录或可读岗位推断本人负责的岗位，也不能用这些结果为空证明没有负责岗位。缺少负责岗位查询工具时如实说明能力不足。

### 岗位招聘进度

查看招聘进度或负责岗位招得怎么样时，用get_job_hiring_progress且不传jobId，一次返回全部负责岗位阶段计数与风险；点名某岗才传jobId。不要先列岗位再循环本工具。非负责HR必须提供jobId。

### 已知岗位名称

用户按岗位名称查看详情时，优先 get_job({jobName:用户指定的岗位名})，由服务端按当前可读范围定位；或者本轮先查询岗位取得真实 jobId 再读取。上一轮列表序号、历史助手文本和私人需求编号都不是本轮可直接使用的岗位编号。收到内部引用纠偏后继续按名称查询，不说成用户没权限；多个岗位候选时按真实候选澄清，不能随便选。

### 岗位清单第一页

“列出岗位第一批”无需提供岗位名。直接分页查询全部可读岗位并说明剩余结果。

负责岗位清单按总数、启停数量和当前负责 HR 范围概括，已有结果卡时使用其入口。

