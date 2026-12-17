# 人工异常与邮件认领

适用角色：HR 按本人领取状态及允许动作处理人工异常与待关联邮件。

## 用户说法 → 调用链

→ 表示依赖前一步结果，∥ 表示互不依赖、可同一步调用。链内准备已有效或回执已给下一步必要字段时跳过重复写入；读回仅用于缺少必要状态、版本或结果未知的核实。

| 用户在说什么 | 角色 | 调用链 | 写入 |
| --- | --- | --- | --- |
| 认领待关联邮件到岗位 | HR | get_my_work → claim_resume_mail | claim_resume_mail |
| 忽略待关联邮件 | HR | get_my_work → ignore_resume_mail | ignore_resume_mail |
| 查看并认领人工异常 | HR | list_my_work_queue → list_my_work_queue(reviewId) → claim_manual_review | claim_manual_review |
| 重试可恢复人工异常 | HR | list_my_work_queue → list_my_work_queue(reviewId) → claim_manual_review → list_my_work_queue(reviewId) → retry_manual_review | claim_manual_review、retry_manual_review |
| 标记已解决或关闭人工异常 | HR | list_my_work_queue → list_my_work_queue(reviewId) → claim_manual_review → resolve_manual_review | claim_manual_review、resolve_manual_review |
| 明确关闭无需恢复的异常 | HR | list_my_work_queue → list_my_work_queue(reviewId) → claim_manual_review → close_manual_review | claim_manual_review、close_manual_review |

## 跨工具取值

写入字段默认按 writes.md「字段默认规则」取值，名字能对上的编号直接取对应查询结果。下面只列名字对不上、容易拿错或有特殊语义的。

- `claim_resume_mail`：jobId、candidateId 只取 `get_my_work.items[].claimOptions` 里用户选中的那项，不自行搜岗位替换

### list_my_work_queue 的核实字段与权限

HR可带reviewId精确读取原人工异常（含已归档）；queue保留必填但不改变所选记录真实状态。返回安全reasonCode、status、allowedActions、retryCount、latestAttempt.occurredAt/result；不返回原始summary/details或错误载荷。

## 写入前置

- **claim_resume_mail**：先读 `get_my_work`；当前HR；仅mailSource=RESUME_CLAIM且有claimId，jobId取同条claimOptions，仍待认领；不得处理BOSS收件箱。
- **ignore_resume_mail**：先读 `get_my_work`；当前HR；有本人的可处理claimId且仍待关联，忽略决定来自用户。
- **claim_manual_review**：先读 `list_my_work_queue`；当前HR；记录PENDING且未领取，allowedActions含CLAIM_MANUAL_REVIEW；已本人领取则跳过claim，别人领取则停止。
- **retry_manual_review**：先读 `list_my_work_queue`；准备 `claim_manual_review`；当前HR；已本人领取且IN_PROGRESS，allowedActions含RETRY_MANUAL_REVIEW；重试目标仍支持且原键未变。
- **resolve_manual_review**：先读 `list_my_work_queue`；准备 `claim_manual_review.status`；当前HR；已本人领取且IN_PROGRESS，allowedActions含RESOLVE_MANUAL_REVIEW；恢复事实已由用户核实。
- **close_manual_review**：先读 `list_my_work_queue`；准备 `claim_manual_review.status`；当前HR；已本人领取且IN_PROGRESS，allowedActions含CLOSE_MANUAL_REVIEW；关闭原因/无需恢复由用户确认。

- **查看并认领人工异常的补充条件**：首次列表定位reviewId，再以reviewId精确读取单项。

- **重试可恢复人工异常的补充条件**：首次列表定位reviewId，再以reviewId精确读取单项。

- **标记已解决或关闭人工异常的补充条件**：首次列表定位reviewId，再以reviewId精确读取单项。

- **明确关闭无需恢复的异常的补充条件**：首次列表定位reviewId，再以reviewId精确读取单项。

## 未知时核实与边界

- **认领待关联邮件到岗位**：结果未知时按 search_resume_library 核实；get_my_work指定待认领邮件事项；重读mailSource/claimOptions，不猜收件人或岗位。
- **忽略待关联邮件**：结果未知时按 list_my_work_queue 核实；COMPLETED核实；当前队列消失仅是辅助证据，结合写回claimId/status。
- **查看并认领人工异常**：结果未知时按 list_my_work_queue(reviewId) 核实；带reviewId重读list_my_work_queue，包含终态、allowedActions、latestAttempt；缺回执不推定成功
- **重试可恢复人工异常**：结果未知时按 list_my_work_queue(reviewId) 核实；带reviewId重读list_my_work_queue，包含终态、allowedActions、latestAttempt；缺回执不推定成功
- **标记已解决或关闭人工异常**：结果未知时按 list_my_work_queue(reviewId) 核实；已领取后按真实处理事实解决；close_manual_review为独立关闭分支，不把两者混为成功恢复。
- **明确关闭无需恢复的异常**：结果未知时按 list_my_work_queue(reviewId) 核实；带reviewId重读list_my_work_queue，包含终态、allowedActions、latestAttempt；缺回执不推定成功

账号邮箱配置仍用原网页；异常详情不足或无持久回执时不得以队列消失认定成功。

## 细则

### 常用说法

| 用户在说什么 | 调用 | 不要做 |
| --- | --- | --- |
| 认领 / 忽略简历邮件 | `claim_resume_mail` / `ignore_resume_mail` | jobId 必须来自待办 claimOptions |
| 领取 / 重试 / 解决 / 关闭人工异常 | `claim_manual_review` / `retry_manual_review` / `resolve_manual_review` / `close_manual_review` | 按待办 `nextWrite`，不要打开网页 |
