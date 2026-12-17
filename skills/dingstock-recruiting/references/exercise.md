# 筛选测评

适用角色：HR 发题、编辑、代录与提交；被指定评审人或 HR 按当前任务权限评审与退回。

## 用户说法 → 调用链

→ 表示依赖前一步结果，∥ 表示互不依赖、可同一步调用。链内准备已有效或回执已给下一步必要字段时跳过重复写入；读回仅用于缺少必要状态、版本或结果未知的核实。

| 用户在说什么 | 角色 | 调用链 | 写入 |
| --- | --- | --- | --- |
| 发起做题任务 | HR | search_applications → get_screening_exercise → issue_screening_exercise | issue_screening_exercise |
| 调整题目截止和评审人 | HR | search_applications → get_screening_exercise → update_screening_exercise | update_screening_exercise |
| HR代录作品草稿 | HR | search_applications → get_screening_exercise → save_screening_exercise_draft | save_screening_exercise_draft |
| 正式提交已代录作品 | HR | search_applications → get_screening_exercise → save_screening_exercise_draft → submit_screening_exercise | save_screening_exercise_draft、submit_screening_exercise |
| 退回补交并重开测评 | HR | search_applications → get_screening_exercise → reopen_screening_exercise | reopen_screening_exercise |
| 读取作品文件并评审 | INTERVIEWER | search_applications → get_screening_exercise → get_screening_exercise_file → review_screening_exercise | review_screening_exercise |

## 跨工具取值

写入字段默认按 writes.md「字段默认规则」取值，名字能对上的编号直接取对应查询结果。下面只列名字对不上、容易拿错或有特殊语义的。

- `issue_screening_exercise`：评审人用 reviewerName 传用户说的姓名，由服务端核实，不向用户要编号
- `submit_screening_exercise`：revision 取刚保存草稿回执的 revision；已有有效草稿时取 `get_screening_exercise.revision`
- `save_screening_exercise_draft`：fileIds 只用 `get_screening_exercise.files[].fileId` 中已有的文件

## 写入前置

- **issue_screening_exercise**：先读 `get_screening_exercise`；当前负责HR；该申请尚未创建做题任务；题目、期限和唯一评审人是用户事实。
- **update_screening_exercise**：先读 `get_screening_exercise`；当前负责HR；任务未结束、revision匹配；不能改已完成/失效任务。
- **save_screening_exercise_draft**：先读 `get_screening_exercise`；当前负责HR；任务未正式提交/评审、允许草稿编辑，revision匹配；正文和已有fileId已核实。
- **submit_screening_exercise**：先读 `get_screening_exercise`；准备 `save_screening_exercise_draft.revision`；当前负责HR；先保存完整草稿，再使用写回的新revision；仍允许交卷，不用旧revision提交。
- **reopen_screening_exercise**：先读 `get_screening_exercise`；当前负责HR；任务已提交且尚未评审，补交期限来自用户。
- **review_screening_exercise**：先读 `get_screening_exercise`；当前指定评审人或原服务允许的负责HR；作品为当前正式SUBMITTED版本且尚未评审，不能评审草稿。

- **正式提交已代录作品的补充条件**：当前负责HR；先保存完整草稿，再使用写回的新revision；仍允许交卷，不用旧revision提交。

## 未知时核实与边界

- **发起做题任务**：结果未知时按 get_screening_exercise → get_application_notification_timeline 核实；includeReviewerOptions=true可取评审人；岗位开关关或已有待做任务时按canIssue停止。
- **调整题目截止和评审人**：结果未知时按 get_screening_exercise 核实；revision取当前任务；改评审人不能猜员工ID。
- **HR代录作品草稿**：结果未知时按 get_screening_exercise 核实；文字为候选人实际作品；新文件上传入口尚未提供，不凭空造fileId。
- **正式提交已代录作品**：结果未知时按 get_screening_exercise 核实；revision来自刚读结果；同请求键；不自动代表评审通过。
- **退回补交并重开测评**：结果未知时按 get_screening_exercise → get_application_notification_timeline 核实；只能按允许状态；保留旧submission事实，不伪造新版本。
- **读取作品文件并评审**：结果未知时按 get_screening_exercise 核实；仅当次评审人；taskId/revision/submissionId从同份状态；文件明确读取才签链。

长测评作品超过当前 8000 字符的正文续读、其他接收人的内部通知仍需网页核实；候选人本人登录上传不能代办。

## 细则

### 常用说法

| 用户在说什么 | 调用 | 不要做 |
| --- | --- | --- |
| 代录 / 代交做题 | `get_screening_exercise` → `save_screening_exercise_draft` → `submit_screening_exercise` | 不能替候选人登录门户上传 |
| 发筛选测评 / 改题 / 评审 / 退回 / 下载测评附件 | `get_screening_exercise` → `issue_screening_exercise` / `update_screening_exercise` / `review_screening_exercise` / `reopen_screening_exercise` / `get_screening_exercise_file` | 不要打开网页发题 |
