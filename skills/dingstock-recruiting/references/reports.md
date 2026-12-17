# 招聘报表与统计

适用角色：HR、面试官、管理员各自职责范围只读。

## 用户说法 → 调用链

→ 表示依赖前一步结果，∥ 表示互不依赖、可同一步调用。链内准备已有效或回执已给下一步必要字段时跳过重复写入；读回仅用于缺少必要状态、版本或结果未知的核实。

| 用户在说什么 | 角色 | 调用链 | 写入 |
| --- | --- | --- | --- |
| 招聘漏斗与报表核对 | HR | get_recruiting_metrics ∥ (list_scheduled_reports → get_scheduled_report) ∥ get_report_schedule | 只读 |
| 治理查看指标、报表与排程 | ADMIN | get_recruiting_metrics → list_scheduled_reports → get_scheduled_report → get_report_schedule | 只读 |
| 核对本人职责招聘漏斗 | ADMIN / HR / INTERVIEWER | get_recruiting_metrics | 只读 |

## 写入前置

本场景不授权写入；只读结果不表示已办理。

## 未知时核实与边界

- **招聘漏斗与报表核对**：同批申请漏斗与活动量分开；内容续读绑定contentVersion；报表无内容不能编造总结。
- **治理查看指标、报表与排程**：经营总览配置/报表生成参数留网页；不把普通漏斗误称全公司经营看板。
- **核对本人职责招聘漏斗**：ADMIN/HR/面试官各自范围；不自动合并个人行当公司总量。

报表与通知路由配置仍用原网页；个人行不能自动合并为公司总量。

## 细则

### 常用说法

| 用户在说什么 | 调用 | 不要做 |
| --- | --- | --- |
| 招聘数据 / 漏斗 | `get_recruiting_metrics` | 阶段人数差不是淘汰 |
| 定时报表 | `list_scheduled_reports` / `get_report_schedule` |  |

### 按本轮日期读取对应报表

查询报表请每次按用户本轮所问的日期调用list_scheduled_reports。今天／本周／本月用CURRENT；昨天／上周／上月用PREVIOUS，由服务按北京时间换算，不传periodDate；明确日期用SPECIFIED并传periodDate；只有明确要最近已生成的一期才用LATEST。按回执requestedPeriod核对报表周期，今天查询为空不能回答昨天。指定历史期为空时只说明这一期当前没有可读报表，不推断全部历史为空，也不自动改查本期排程或用漏斗数据代替。默认只回答所问报表与有用的回看入口。

### 指标的分母和计数单位

招聘指标严格沿用工具的countingNote及分母。按本期创建申请形成的同批漏斗，不能解释成“更早批次在本期到岗”等发生量口径；超过100%的具体成因未核实就明确未核实，不编造跨期原因。面试举行/通过计数是场次，不能直接称人数或拿场次与Offer份数推断同一批人的推进。没有基准数据时不把接受率评价为健康或不健康。
