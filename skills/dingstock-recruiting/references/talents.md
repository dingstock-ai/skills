# 人才档案与申请

适用角色：HR 按当前职责维护人才与新申请；其他角色只按原权限读取。

## 用户说法 → 调用链

→ 表示依赖前一步结果，∥ 表示互不依赖、可同一步调用。链内准备已有效或回执已给下一步必要字段时跳过重复写入；读回仅用于缺少必要状态、版本或结果未知的核实。

| 用户在说什么 | 角色 | 调用链 | 写入 |
| --- | --- | --- | --- |
| 更正人才主档身份 | HR | search_talents → get_talent → update_talent_identity | update_talent_identity |
| 调整内推事实 | HR | search_resume_library → update_resume_referral | update_resume_referral |
| 人工维护画像标签 | HR | search_talents → get_talent → update_talent_profile_tags | update_talent_profile_tags |
| 重新生成画像标签 | HR | search_talents → get_talent → regenerate_talent_profile_tags | regenerate_talent_profile_tags |
| 人才申请另一岗位 | HR | (search_talents → get_talent) ∥ search_jobs → create_application_from_talent | create_application_from_talent |
| 结束申请后重新申请 | HR | (search_talents → get_talent) ∥ search_jobs → create_application_from_talent | create_application_from_talent |

## 跨工具取值

写入字段默认按 writes.md「字段默认规则」取值，名字能对上的编号直接取对应查询结果。下面只列名字对不上、容易拿错或有特殊语义的。

- `update_talent_profile_tags`、`regenerate_talent_profile_tags`：expectedRevisionNumber 取 `get_talent.tagRevision`
- `create_application_from_talent`：resumeDocumentId 取 `get_talent.resumes.items[].documentId`

## 写入前置

- **update_talent_identity**：先读 `get_talent`；当前职责HR；人才真实存在且范围可写，姓名/联系方式来自用户；冲突不得合并猜测。
- **update_resume_referral**：先读 `search_resume_library` / `get_resume_intake`；当前HR且接入可管理；标内推须用户明确在职推荐人姓名，唯一解析后保存。
- **update_talent_profile_tags**：先读 `get_talent`；当前职责HR；expectedRevisionNumber来自tagRevision，用户提供标签，版本冲突先重读。
- **regenerate_talent_profile_tags**：先读 `get_talent`；当前职责HR；tagRevision匹配且已有可用简历正文，模型可用性看原作业回执，不编造生成完成。
- **create_application_from_talent**：先读 `get_talent`, `search_jobs`；目标岗位当前负责HR且岗位启用；简历已确认属于所选人才，resumeDocumentId由用户选定；不切回已用历史版本。

## 未知时核实与边界

- **更正人才主档身份**：结果未知时按 get_talent 核实；姓名、联系方式仅用户原文；不是候选人登录手机号治理。
- **调整内推事实**：结果未知时按 get_resume_intake 核实；只改内推及内推人事实，不改变权威岗位。
- **人工维护画像标签**：结果未知时按 get_talent 核实；expectedRevisionNumber=tagRevision；人工增删应保留。
- **重新生成画像标签**：结果未知时按 get_talent 核实；同请求键；读tagRevision和标签核实，不重复触发生成。
- **人才申请另一岗位**：结果未知时按 get_application 核实；resumeDocumentId取人才已确认resumes.items[].documentId；不默认用任意最新文件。
- **结束申请后重新申请**：结果未知时按 get_application 核实；allowReapply仅用户明确重申时；新episode与旧记录分开。

共享人才池治理仍用原网页；没有对应注册工具就停止。

## 细则

### 常用说法

| 用户在说什么 | 调用 | 不要做 |
| --- | --- | --- |
| 申请另一岗位 / 重新申请 | `get_talent` → `create_application_from_talent` | 不要打开人才库 |
| 查人才 / 按画像标签、城市、年限筛选 | `search_talents` → 按需 `get_talent` | 保留全部硬条件，不用申请查询代替人才库 |
| 更正人才姓名 | `update_talent_identity` | 不回显手机号邮箱 |
| 保存 / 重生成画像标签 | `update_talent_profile_tags` / `regenerate_talent_profile_tags` | tagRevision 用 get_talent |

### 人才筛选

- 全部硬条件按 AND 同时传入。画像标签用 `profileTag`，当前城市用 `city`，年限上下界用 `minYearsOfExperience` / `maxYearsOfExperience`；不塞进 `query`，也不把同一画像标签重复叠加到关键词。`query` 只放用户另行指定的姓名或通用关键词。
- `city` 是画像当前城市，不是期望城市、籍贯或岗位城市；含义不明先问。年限可为 0 或非负小数，边界含端点；反向区间先请用户更正，不交换或删掉一端。保留用户明确指定的布尔 `false`，按工具说明解释其含义。
- `tagId` 只用用户明确给出或本轮真实返回的描述标签编号，不从画像标签文字猜编号。运营人才池名称、入池原因等已下线字段或未支持的硬条件，应说明限制并询问是否同意放宽，不先删条件查询替代人数；零结果也不自动放宽。

### 保留结构化硬条件

人才查询必须保留用户指定的全部结构化硬条件，按AND同时筛选，不因结果为0而放宽。明确的画像标签只传search_talents的profileTag，不放入query，也不重复叠加到query；query只接受用户另行指定的姓名或通用关键词，没有就省略。描述标签tagId只能用用户明确给出的编号或本轮真实来源，不能按文字猜编号或与画像标签互换。当前城市用city，匹配人才画像当前城市的包含文本且不区分大小写，不表示期望城市、籍贯或岗位城市；明确期望城市不能偷换为当前城市，城市含义不明先澄清。工作年限至少/不低于用minYearsOfExperience、至多/不超过用maxYearsOfExperience，区间同时传两者，含上下边界，允许非负有限小数和0；反向范围先请用户更正，不擅自交换或丢掉一端。城市、年限和画像标签不塞进query。共享false是不限定共享，进行中false是无进行中申请，保留这些false。运营人才池的池名、池编号和入池原因已下线，或原问题还要求其他未提供的硬筛选字段时，说明具体限制、无法给原条件完整人数并澄清是否同意放宽；不先删条件查部分、不用关键词猜测、不返回宽化后的替代人数。只有用户明确同意放宽后才按新条件查询。
