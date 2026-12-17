# 举行结果与面试纪要

适用角色：当前负责 HR 记录举行结果与内部备注；纪要正文按管理员、当前负责 HR、实际参面权限读取，订阅不代替参面。

## 用户说法 → 调用链

→ 表示依赖前一步结果，∥ 表示互不依赖、可同一步调用。链内准备已有效或回执已给下一步必要字段时跳过重复写入；读回仅用于缺少必要状态、版本或结果未知的核实。

| 用户在说什么 | 角色 | 调用链 | 写入 |
| --- | --- | --- | --- |
| 记录正常举行 | HR | search_applications → list_application_interviews → get_interview → report_interview_outcome | report_interview_outcome |
| 记录候选人未到场 | HR | search_applications → list_application_interviews → get_interview → report_interview_outcome | report_interview_outcome |
| 保存HR内部备注 | HR | search_applications → list_application_interviews → update_internal_hr_note | update_internal_hr_note |
| 保存或更换纪要链接 | HR | search_applications → list_application_interviews → get_interview → update_interview_minutes_link | update_interview_minutes_link |
| 确认归属并导入妙记 | HR | search_applications → list_application_interviews → get_interview → import_interview_minutes | import_interview_minutes |
| 记录面试官未到场 | HR | search_applications → list_application_interviews → get_interview → report_interview_outcome | report_interview_outcome |
| 清空HR内部备注 | HR | search_applications → list_application_interviews → update_internal_hr_note | update_internal_hr_note |
| 清空纪要链接及关联正文 | HR | search_applications → list_application_interviews → get_interview → update_interview_minutes_link | update_interview_minutes_link |
| 读取纪要摘要与完整逐字稿 | ADMIN / HR / INTERVIEWER | search_applications → list_application_interviews → (get_interview_minutes ∥ get_interview_transcript) | 只读 |

## 跨工具取值

写入字段默认按 writes.md「字段默认规则」取值，名字能对上的编号直接取对应查询结果。下面只列名字对不上、容易拿错或有特殊语义的。

- `update_interview_minutes_link`：minutesUrl 用用户给的链接；用户明确要清空才传 null

### get_interview 的核实字段与权限

internalHrNote仅当前负责HR；minutesUrl和minutesSource.autoPullEnabled沿原纪要权限，开关不等于导入来源已验证。

## 写入前置

- **report_interview_outcome**：先读 `get_interview`；当前负责HR；本场时间和状态允许报告，已有举行结果不能改为其他结果；未到/取消来自用户事实。
- **update_internal_hr_note**：先读 `list_application_interviews` / `get_interview`；当前负责HR；场次未取消；内部原文或明确清空来自用户。
- **update_interview_minutes_link**：先读 `get_interview`；当前负责HR；场次未取消且版本匹配，URL或null来自用户；清空可能清除关联内容须确认。
- **import_interview_minutes**：先读 `get_interview`；当前负责HR；场次未取消且已到预定结束，有有效minutesUrl，导入未运行；外部妙记可用性无法由URL证明，未知需网页核实。

## 未知时核实与边界

- **记录正常举行**：结果未知时按 get_interview → get_interview_evaluation_card_status 核实；HELD不等于轮次通过，评价卡投递状态另查。
- **记录候选人未到场**：结果未知时按 get_interview 核实；outcome=CANDIDATE_NO_SHOW；不是未到岗；不自动等于轮次不通过或对外发布。
- **保存HR内部备注**：结果未知时按 get_interview 核实；当前负责HR以get_interview.internalHrNote核对原文/空值及updatedAt
- **保存或更换纪要链接**：结果未知时 get_interview。用get_interview.minutesUrl核实保存的链接；导入正文另走「确认归属并导入妙记」，不默认读旧纪要。
- **确认归属并导入妙记**：结果未知时 get_interview_minutes。用纪要status/syncedAt核实导入；用户明确要完整逐字稿时走「读取纪要摘要与完整逐字稿」。
- **记录面试官未到场**：结果未知时按 get_interview 核实；outcome=INTERVIEWER_NO_SHOW；与候选人未到场分别记录，由负责HR核实真实情况；补排期另走排期链。
- **清空HR内部备注**：结果未知时按 get_interview 核实；当前负责HR以get_interview.internalHrNote核对原文/空值及updatedAt
- **清空纪要链接及关联正文**：结果未知时按 get_interview → get_interview_minutes 核实；在原纪要权限内核对get_interview.minutesUrl；minutesSource.autoPullEnabled只表明自动查找开关，不能证明导入成功
- **读取纪要摘要与完整逐字稿**：ADMIN/负责HR/实际参面才可正文；订阅不能替代参面权限。

纪要权限、实际参面与 Pad 在场是独立事实；来源开关不等于导入来源已验证。

## 细则

### 常用说法

| 用户在说什么 | 调用 | 不要做 |
| --- | --- | --- |
| 本场 HR 内部反馈 | `update_internal_hr_note` | 候选人看不见 |
| 报告本场举行 / 保存纪要链接 | `report_interview_outcome` / `update_interview_minutes_link` | 不是轮次结论，也不是个人评价 |
| 查看面试纪要 | `get_interview_minutes` | 不是评价，也不是转写 |
| 导入智能纪要 | `import_interview_minutes` | 正常以回执为准；结果未知再读 `get_interview_minutes` |
| 面试转写 | `get_interview_transcript` | 不是评价，也不是纪要 |
