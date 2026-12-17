# BOSS 会话与简历

适用角色：按账号与会话权限读取；写动作按表核验，纯管理员仅可在 boss:execute 授权范围同步，不代办 HR 流程。

## 用户说法 → 调用链

→ 表示依赖前一步结果，∥ 表示互不依赖、可同一步调用。链内准备已有效或回执已给下一步必要字段时跳过重复写入；读回仅用于缺少必要状态、版本或结果未知的核实。

| 用户在说什么 | 角色 | 调用链 | 写入 |
| --- | --- | --- | --- |
| 定位账号和候选人会话 | HR | search_boss_accounts → search_boss_conversations | 只读 |
| 同步会话并核实扩展回执 | HR | search_boss_conversations → sync_boss_conversation | sync_boss_conversation |
| 求简历并核实 | HR | search_boss_conversations → request_boss_resume | request_boss_resume |
| 同步指定附件简历并追踪接入 | HR | search_boss_conversations → list_boss_resume_attachments → sync_boss_resume | sync_boss_resume |
| 处理BOSS原绑定申请不合适 | HR | search_boss_conversations → get_boss_unsuitable_context → resolve_boss_unsuitable | resolve_boss_unsuitable |
| 核实授权账号及会话 | ADMIN | search_boss_accounts → search_boss_conversations | 只读 |
| 执行获准BOSS同步并核实 | ADMIN | search_boss_conversations → sync_boss_conversation | sync_boss_conversation |
| 读取申请或人才关联BOSS聊天 | ADMIN / HR / INTERVIEWER | search_applications → list_associated_boss_chats → get_associated_boss_messages | 只读 |

## 跨工具取值

写入字段默认按 writes.md「字段默认规则」取值，名字能对上的编号直接取对应查询结果。下面只列名字对不上、容易拿错或有特殊语义的。

- `resolve_boss_unsuitable`：pendingId 取 `search_boss_conversations.items[].unsuitablePendingId`；applicationIds 只取 `get_boss_unsuitable_context` 返回的、用户明确选中的原绑定申请，不自行全选
- `list_associated_boss_chats`：参数 id 传申请的 applicationId

## 写入前置

- **sync_boss_conversation**：先读 `search_boss_conversations`；可访问该会话；本人扩展在线且只开一个BOSS标签；在线状态需网页/扩展核实，不能由快照推定。
- **request_boss_resume**：先读 `search_boss_conversations`；可访问该会话且原来源允许求简历；本人扩展在线、单BOSS标签，资格和限速由扩展及原守卫核验；网页核实来源/在线状态。
- **sync_boss_resume**：先读 `list_boss_resume_attachments`；只同步当前会话已收到且用户选中的platformMessageId；本人扩展在线、单BOSS标签，网页核实在线状态。
- **resolve_boss_unsuitable**：先读 `get_boss_unsuitable_context`；当前负责HR；原绑定未变且目标申请在allowedActions/可处理范围；reject逐项明确，ignore不得遗留其他岗位待处理。

## 未知时核实与边界

- **定位账号和候选人会话**：指定账号时用选中的externalAccountId筛会话；未指定账号可直接检索会话；附件同步走「同步指定附件简历并追踪接入」。
- **同步会话并核实扩展回执**：结果未知时按 get_boss_operation 核实；operation结果UNKNOWN先查，不重复同步。
- **求简历并核实**：结果未知时按 get_boss_operation 核实；已受理不等于候选人已发送简历。
- **同步指定附件简历并追踪接入**：结果未知时按 get_boss_operation → search_resume_library → get_resume_intake 核实；platformMessageId来自附件列表；同步成功与解析成功分别核实。
- **处理BOSS原绑定申请不合适**：结果未知时按 get_boss_unsuitable_context 核实；pendingId=unsuitablePendingId；明确选原绑定applicationIds；含隐藏申请不扩大处理集；action 只用 reject（需选定申请）或 ignore（不传申请列表，先核对 canIgnore）。
- **核实授权账号及会话**：指定账号时用选中的externalAccountId筛会话；未指定账号可直接检索会话；附件有明确读取需求时另查。
- **执行获准BOSS同步并核实**：结果未知时按 get_boss_operation 核实；ADMIN具有boss:execute仍受逐账号权限；不因此获得screening:analyze。
- **读取申请或人才关联BOSS聊天**：kind=APPLICATION时id=applicationId；TALENT时先search_talents/get_talent，id=talentId；按nextCursor翻页，长消息用id+textVersion续读。

账号邮箱配置、扩展在线、单 BOSS 标签及筛选淘汰 BOSS 出站仍需网页或扩展核实；get_boss_operation 的到期状态收口仍有既有持久副作用。

## 细则

### 常用说法

| 用户在说什么 | 调用 | 不要做 |
| --- | --- | --- |
| 向 BOSS 求简历 | `search_boss_accounts` / `search_boss_conversations` → `request_boss_resume` | 同步 `sync_boss_conversation` / `sync_boss_resume`；进度 `get_boss_operation`；附件 `list_boss_resume_attachments` |

### BOSS 异步回执

BOSS动作返回异步operationId；结果unknown时不得自动重发。
