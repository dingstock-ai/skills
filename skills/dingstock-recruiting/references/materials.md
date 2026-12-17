# 材料、分享与回系统入口

适用角色：HR 办理补充材料；HR、面试官按分享权限分享或撤销；管理员等只按原材料权限读取。

## 用户说法 → 调用链

→ 表示依赖前一步结果，∥ 表示互不依赖、可同一步调用。链内准备已有效或回执已给下一步必要字段时跳过重复写入；读回仅用于缺少必要状态、版本或结果未知的核实。

| 用户在说什么 | 角色 | 调用链 | 写入 |
| --- | --- | --- | --- |
| 为接入添加补充链接 | HR | search_resume_library → add_resume_supplement_link | add_resume_supplement_link |
| 为接入上传补充附件 | HR | search_resume_library → upload_resume_supplement | upload_resume_supplement |
| 删除补充附件 | HR | search_resume_library → list_resume_intake_attachments → delete_resume_supplement | delete_resume_supplement |
| 分享申请简历 | HR / INTERVIEWER | search_applications → get_application_screening_context → share_application_resume | share_application_resume |
| 撤销本人简历分享 | HR / INTERVIEWER | search_applications → list_application_resume_shares → revoke_application_resume_share | revoke_application_resume_share |
| 读取申请简历与补充材料 | ADMIN / HR / INTERVIEWER | search_applications → list_application_attachments → get_application_attachment_access | 只读 |
| 读取简历库主PDF或补充材料 | ADMIN / HR / INTERVIEWER | search_resume_library → list_resume_intake_attachments → get_resume_intake_attachment_access | 只读 |

## 跨工具取值

写入字段默认按 writes.md「字段默认规则」取值，名字能对上的编号直接取对应查询结果。下面只列名字对不上、容易拿错或有特殊语义的。

- `get_application_attachment_access`：id 按 kind 取 `list_application_attachments` 的 resumes 或 supplements 里的 id

### list_application_resume_shares 的核实字段与权限

沿原分享读取权限补status/revokedAt/cardDelivery.tasks，包含撤销记录；任务状态来自精确shareId关联的持久发送/刷新/撤回任务，无记录为UNVERIFIED。

## 写入前置

- **add_resume_supplement_link**：先读 `search_resume_library` / `get_resume_intake`；当前HR且接入可管理；用户明确链接和名称，仅保存不抓取。
- **upload_resume_supplement**：先读 `search_resume_library` / `get_resume_intake`；当前HR且接入可管理；用户明确文件来源，仅补充附件不进入评分。
- **delete_resume_supplement**：先读 `list_resume_intake_attachments`；当前HR且附件可管理；只能删除返回的补充附件ID，不把主简历ID当补充附件。
- **share_application_resume**：先读 `get_application_screening_context`；本人有申请分享权；已有可评议简历及匹配报告且analysisVersion匹配；接收人为用户选定的在职其他同事。
- **revoke_application_resume_share**：先读 `list_application_resume_shares`；本人为分享人或当前负责HR；核对目标shareId/status/revokedAt，不撤销他人无权分享。

## 未知时核实与边界

- **为接入添加补充链接**：结果未知时按 list_resume_intake_attachments 核实；只保存私有链接，不自动抓取链接，不送AI。
- **为接入上传补充附件**：结果未知时 list_resume_intake_attachments。附件列表核实已上传；用户明确预览或下载时再用get_resume_intake_attachment_access。
- **删除补充附件**：结果未知时按 list_resume_intake_attachments 核实；attachmentId取items[].attachmentId；仅本人原权限，不删除主PDF。
- **分享申请简历**：结果未知时 list_application_resume_shares。正常新增无需先列旧分享；结果未知先list_application_resume_shares核实，不自动重发。
- **撤销本人简历分享**：结果未知时 list_application_resume_shares。仅显式HR/面试官可执行本链写步骤，纯ADMIN不可写；结果未知时按 list_application_resume_shares 核实；list_application_resume_shares核实status/revokedAt/cardDelivery.tasks，记录缺失为未核实
- **读取申请简历与补充材料**：id取resumes.items[].id或supplements.items[].id，与kind绑定；短链到期重新鉴权。
- **读取简历库主PDF或补充材料**：主PDF不要求attachmentId；补充附件用items[].attachmentId；读取权限不授予修改权。

历史 DOCX 下载生成 PDF 仍有既有持久副作用。分享的记录缺失不证明从未发送，Outbox 完成不证明候选人已读；全部接收人逐次刷新仍需网页核实。

## 细则

### 常用说法

| 用户在说什么 | 调用 | 不要做 |
| --- | --- | --- |
| 分享 / 撤销简历 | `share_application_resume` / `revoke_application_resume_share` | 记录用 `list_application_resume_shares`；接收人用姓名 |
| 看简历 / 站内预览 | `list_application_attachments`，或复用本轮材料查询已返回的可靠站内导航 | 给用户点击预览；不默认取短链、下载到本地或生成文件卡 |
| 下载简历 / 取得材料原件 | `list_application_attachments` → `get_application_attachment_access` | 只在明确索要文件时取短链，不替用户打开网页下载 |
| 补充材料 | `add_resume_supplement_link` / `upload_resume_supplement` / `delete_resume_supplement` |  |

### 回系统入口

- 全部查询、详情和办理回执统一按服务端 `structuredContent.navigation` 展示：列表主名称可点，详情给主入口，写回执给受影响对象的回看入口；同一目标与用途只给一次。已在表格姓名上给链接，不再重复裸 URL。批量结果逐项对应，不只给第一条或按同名合并不同申请。
- 待办和申请优先回对应申请，人才查询回人才档案；岗位、单场面试、Offer／入职、背调、通知、BOSS、简历接入、邮件和报表分别使用返回的对应入口。没有精准入口就标注「打开列表」，只有接入详情就写「简历详情」，不声称定位了某条记录或自动打开 PDF；没有链接就如实省略，不根据编号、姓名、标题或历史正文拼 URL。
- 受限历史申请、人才里的申请摘要、受限面试冲突和人员／会议室编号不能扩展成可读详情入口。测评任务与背调任务、内部岗位与 BOSS 岗位、接入与简历版本都不是同一种编号；不把资料中的任意 `url/path` 当可信站内导航。
- 链接不证明已保存、已送达或业务已完成。保留 `saved`、`PARTIAL`、`UNKNOWN`、待生效及 BOSS 排队／执行中状态；结果未知只核实原操作，不借入口重办。已删除项只回列表，跳过项按真实结果说明；失败或无权时不拿输入编号补造成功详情。
- 用户点击是人工接手，不等于授权 Agent 打开页面读写。分页、裁剪和权限限制不能因附链接而隐去，不向用户朗读链接中的内部编号，也不生成公开分享链接。

### 附件与 Offer 函

普通看简历优先站内预览：复用本轮材料查询已返回的可靠导航，或从 `list_application_attachments` 获取当前申请的真实版本列表。逐份给对应版本的站内入口，不默认下载到本地或生成文件卡；只有简历接入详情时如实提供详情，不猜版本。多份材料有歧义时展示实际版本供选择。用户要分析内容时读现有授权结构化内容，不把给出链接说成已经读了原件。

只有明确下载或取得原件，才从 `list_application_attachments` 选择材料，再用 `get_application_attachment_access` 传原样的 `kind`、`id`：`RESUME` 的 id 是简历版本编号，`SUPPLEMENT` 是补充附件编号，不是人才编号或文档编号。

短链使用 `structuredContent.url` 的完整原串，标注「下载简历」或「下载附件」；不要只输出签名尾巴，不解码、截断、重拼或改写地址及参数（含 OSS v4 `x-oss-signature`）。宿主已展示文件入口时不重复生成文件卡。若结果没有完整 URL，就说明本次未取得可用文件链接，不编造地址。

站内入口不是私有文件签名地址，点击后仍需网站登录、对象与材料归属校验。私有文件链接最长 5 分钟，每次取链重新授权并审计，过期或再次索要时重新取链，不复用历史地址、不持久化或公开分享。补充文件按下载处理，不冒充安全内联 PDF；外部补充链接不自动访问、抓取或执行。返回链接不代表已下载、已读完或已打开 PDF；Offer 发函草稿也不等于已发出，确认发出才用 `confirm_offer_dispatch_sent`。
