# 简历接入与路由

适用角色：HR 办理接入、身份与路由；管理员等只按原权限读取，不能代办 HR。

## 用户说法 → 调用链

→ 表示依赖前一步结果，∥ 表示互不依赖、可同一步调用。链内准备已有效或回执已给下一步必要字段时跳过重复写入；读回仅用于缺少必要状态、版本或结果未知的核实。

| 用户在说什么 | 角色 | 调用链 | 写入 |
| --- | --- | --- | --- |
| 上传普通简历入库 | HR | upload_resume | upload_resume |
| 确认新人才身份 | HR | search_resume_library → get_resume_intake → resolve_resume_identity | resolve_resume_identity |
| 关联已有同名人才 | HR | search_resume_library → get_resume_intake → search_talents → get_talent → resolve_resume_identity | resolve_resume_identity |
| 重新解析失败简历 | HR | search_resume_library → get_resume_intake → reparse_resume_intake | reparse_resume_intake |
| 重新推荐岗位 | HR | search_resume_library → get_resume_intake → request_resume_job_recommendations | request_resume_job_recommendations |
| 确认内部岗位路由 | HR | search_resume_library → get_resume_intake → search_jobs → confirm_resume_routing | confirm_resume_routing |
| 人才定向上传新版 | HR | search_talents → upload_talent_resume | upload_talent_resume |
| 核实待确认人才新版 | HR | search_talents → get_talent → confirm_talent_resume | confirm_talent_resume |
| 重试人才新版失败 | HR | search_talents → get_talent → retry_talent_resume | retry_talent_resume |
| 更正接入显示姓名 | HR | search_resume_library → get_resume_intake → update_resume_display_name | update_resume_display_name |
| 删除未挂申请接入 | HR | search_resume_library → get_resume_intake → delete_resume_intakes | delete_resume_intakes |
| 治理读取人才和接入状态 | ADMIN | search_talents → get_talent → get_resume_intake | 只读 |

## 跨工具取值

写入字段默认按 writes.md「字段默认规则」取值，名字能对上的编号直接取对应查询结果。下面只列名字对不上、容易拿错或有特殊语义的。

- `upload_resume`：jobId 只在用户指定目标岗位时填
- `resolve_resume_identity`：expectedRevision 取 `get_resume_intake.candidateResolutionRevision`
- `confirm_resume_routing`：expectedRevision 取 `get_resume_intake.routingRevision`
- `confirm_talent_resume`、`retry_talent_resume`：intakeId 取 `get_talent.resumes.items[].intakeId`

### get_resume_intake 的核实字段与权限

jobRecommendationStatus及recommendation的id、推荐versionNumber/errorCode、提取版本和候选jobId/jobName、JD修订、必要依据；不返回模型和提示词版本。

## 写入前置

- **upload_resume**：先读 无业务对象前置（用户上传事实）；显式HR；上传内容/公网https或base64由用户提供并明确上传；不把未上传的本地路径当文件。
- **resolve_resume_identity**：先读 `get_resume_intake`；当前HR且原接入权限允许确认身份；expectedRevision来自candidateResolutionRevision，phone/email至少一项由用户核实；定向人才更新走专用确认。
- **reparse_resume_intake**：先读 `get_resume_intake`；当前HR；仍待身份处理、有可解析文本，allowedActions含REPARSE。
- **request_resume_job_recommendations**：先读 `get_resume_intake`；当前HR；仍待挂岗且allowedActions含CONFIRM_ROUTE；建议不替代用户选岗。
- **confirm_resume_routing**：先读 `get_resume_intake`, `search_jobs`；当前HR；allowedActions含CONFIRM_ROUTE；目标内部岗位由用户选定，expectedRevision来自routingRevision。
- **upload_talent_resume**：先读 `search_talents` / `get_talent`；当前职责HR；已核实人才；目标文件由用户提供，不把定向上传自动视为身份已确认。
- **confirm_talent_resume**：先读 `get_talent`；当前职责HR；有该人才的定向待确认接入，intakeId只取原upload_talent_resume持久结果；旧输出缺失则需网页核实后继续。
- **retry_talent_resume**：先读 `get_talent`；当前职责HR；定向简历更新已失败且可重试，intakeId为原保存文件，不重新上传；详情不足需网页核实。
- **update_resume_display_name**：先读 `get_resume_intake`；当前HR；接入已归属人才且归属未变，显示姓名为用户原文。
- **delete_resume_intakes**：先读 `get_resume_intake`；当前HR；仅删除尚未关联申请的接入；已关联的逐项跳过并如实回执。

- **核实待确认人才新版的补充条件**：get_talent缺少足够失败原因/可重试证据时需网页核实。

- **重试人才新版失败的补充条件**：get_talent缺少足够失败原因/可重试证据时需网页核实。

## 未知时核实与边界

- **上传普通简历入库**：结果未知时 get_resume_intake。UNKNOWN、超时或空回执时，已有 intakeId 用 get_resume_intake；没有 intakeId 用 search_resume_library 核实原接入，不能重复上传。
- **确认新人才身份**：结果未知时按 get_resume_intake 核实；action按用户明确决定；expectedRevision用candidateResolutionRevision。
- **关联已有同名人才**：结果未知时按 get_resume_intake 核实；重名先澄清；不得只凭姓名认定同一人。
- **重新解析失败简历**：结果未知时按 get_resume_intake 核实；沿原intakeId和稳定请求键；失败进入人工异常链。
- **重新推荐岗位**：结果未知时按 get_resume_intake 核实；读取jobRecommendationStatus及recommendation.versionNumber/errorCode、extractionVersion/options[].jobId、jobName、依据；无记录保留null
- **确认内部岗位路由**：结果未知时 get_resume_intake。get_resume_intake的routingStatus/routedJob/screeningApplicationId核实路由；无需再搜申请。
- **人才定向上传新版**：结果未知时按 get_talent 核实；不走普通路由；读取resumes.items[]核实当前状态。
- **核实待确认人才新版**：结果未知时按 get_talent 核实；intakeId从resumes.items[].intakeId；身份冲突不得强确认。
- **重试人才新版失败**：结果未知时按 get_talent 核实；同一人才和接入；迟到旧结果不能覆盖较新版本。
- **更正接入显示姓名**：结果未知时按 get_resume_intake 核实；主档更正与接入显示更正分开核实。
- **删除未挂申请接入**：结果未知时按 search_resume_library 核实；intakeIds由逐项所选intakeId组成；已挂申请会跳过；按删除回执逐项核实，不能凭搜索缺失证明删除。
- **治理读取人才和接入状态**：仅使用用户选中简历的非空intakeId；缺失则需网页核实，不凭同名简历猜匹配。

共享人才池治理仍用原网页；解析、身份及路由状态缺证据时停止，不能代造外部事实。

## 细则

### 常用说法

| 用户在说什么 | 调用 | 不要做 |
| --- | --- | --- |
| 最新接入的简历 / 简历库 | `search_resume_library` | 不要搜人才库；问最新接入不要带姓名 |
| 上传简历 / 人才新版 | `upload_resume` / `upload_talent_resume` → `confirm_talent_resume` | https 或小文件 Base64 |
| 确认简历是谁 / 挂到哪个岗位 | `get_resume_intake` → `resolve_resume_identity` / `confirm_resume_routing` | 不要上传文件 |
| 标注内推 / 更正简历姓名 | `update_resume_referral` / `update_resume_display_name` | 内推人用姓名 |
| 重推岗位建议 / 删除接入 | `request_resume_job_recommendations` / `delete_resume_intakes` | 已挂申请的接入会被跳过 |
| 重新解析入库 / 重试人才解析 | `reparse_resume_intake` / `retry_talent_resume` |  |

### 站内上传和 BOSS 能力

网页会话里有 HR 时，预览待办、只读查询、缺参数先问、上传简历和向BOSS索取简历都不要说当前身份无法处理。上传说网页不能传文件；BOSS求简历说网页没有个人令牌、不要会话编号。

### 最新接入简历

查最新接入简历立刻 search_resume_library，不要先要编号。

### 简历精确状态及挂岗

简历库状态分类使用工具pageSummary的逐页准确计数，不说约多少份；待人工复核不等于解析失败且不能猜原因，不凭同名记录推断重复或建议合并。已有申请/简历版本关联不等于当前已确认挂岗，使用真实挂岗状态。简历fileName中的岗位、城市和薪资只是文件标识，不代表实际挂岗岗位或当前录用条款；列表没有返回权威岗位名称时只说明真实挂岗状态，需要岗位名称时读取get_resume_intake或有权查看的申请，不从文件名补充业务事实。

### 多种状态逐项查询

用户并列要求多种状态时分别查询全部指定状态，其中一种为空不代表另一种也为空。“解析失败、需要人工处理”包含解析失败及人工复核两个类别；“挂岗冲突”使用精确的挂岗冲突筛选，不能用全异常工作区替代，也不能从同名文件猜冲突。
