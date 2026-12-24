# 盯潮 Agent Skills

盯潮应用的 Agent 技能集合。提供招聘和财务技能。按需安装对应技能，并在相应业务系统的「AI 接入」中获取个人 MCP 配置。

## 财务技能快速开始

只安装所需客户端对应的技能。以下命令在项目目录执行，需要 Git 和 Node.js 22.20 或更新版本。

**Codex**

```sh
npx skills@latest add dingstock-ai/skills --skill dingstock-finance --agent codex
```

**Claude Code**

```sh
npx skills@latest add dingstock-ai/skills --skill dingstock-finance --agent claude-code
```

**豆包工作和其他客户端**

按客户端支持的方式安装完整的 [财务技能目录](skills/dingstock-finance)，保留 `SKILL.md` 和 `references/`。豆包工作也可从财务系统「AI 接入」下载 `dingstock-finance.zip`，在「插件·技能」中上传。

**连接与验证**

1. 在财务系统「AI 接入」选择对应客户端，按页面说明添加个人财务 MCP 连接。仅在本机私有设置中填写令牌，切勿把令牌粘贴到对话或提交到仓库。
2. 打开新会话，确认能发现 `dingstock-finance` 和财务 MCP 工具。试问「请用财务技能查看我当前可查询的组织范围」。使用 `query_finance_access` 的 `self_scope` 视图进行只读验证。可见范围由财务系统决定。

## 招聘技能快速开始

### Codex

1. 在希望使用技能的项目目录运行下列命令。Skills CLI 需要 Git 和 Node.js 22.20 或更新版本。

   ```sh
   npx skills@latest add dingstock-ai/skills --skill dingstock-recruiting --agent codex
   ```

2. 在盯潮招聘系统打开「AI 接入」，选择「Codex 配置」，按页面指引将招聘 MCP 配置合并到 Codex。打开新会话，确认能选用 `dingstock-recruiting`。

### Claude Code

1. 在希望使用技能的项目目录运行下列命令。使用与 Codex 相同的 Skills CLI，并指定 Claude Code。

   ```sh
   npx skills@latest add dingstock-ai/skills --skill dingstock-recruiting --agent claude-code
   ```

2. 在盯潮招聘系统打开「AI 接入」，选择「Claude Code」，按页面指引将招聘 MCP 配置合并到 Claude Code。打开新会话，确认能选用 `dingstock-recruiting`。

### 豆包工作

在豆包工作中，可以先让 Agent 从 GitHub 拉取技能并尝试安装。打开工作任务，粘贴以下指令，也可以在盯潮招聘系统「AI 接入」选择「豆包工作」后复制安装指令。

> 请从 https://github.com/dingstock-ai/skills/tree/main/skills/dingstock-recruiting 获取完整的 dingstock-recruiting 技能目录，保留 SKILL.md 和附录，并按当前豆包工作支持的方式安装。完成后确认新任务里能否选用该技能。如果需要手动导入，请告诉我具体步骤。

如果当前客户端无法完成安装，在招聘系统「AI 接入 → 豆包工作」的「豆包接入信息」中获取 `dingstock-recruiting.zip`，再到豆包工作桌面端的「插件·技能」里上传。上传后确认技能出现在列表中。

安装后，在豆包工作内新建 Streamable HTTP 自定义连接器。服务地址使用「豆包接入信息」里的 MCP 地址，请求头名称填 `Authorization`，值从招聘系统单独复制，保留 `Bearer ` 前缀。新建工作任务，选用招聘技能和刚配置的连接器。

### 其他客户端

先确认客户端支持安装 Agent Skill，以及用静态 `Authorization` 请求头连接 Streamable HTTP MCP。按客户端说明安装完整的 [技能目录](skills/dingstock-recruiting)，并从招聘系统的「AI 接入」获取连接配置。

### 验证接入

确认客户端能发现招聘 MCP 工具，调用 `get_current_identity` 核对连接身份，然后试着问「使用 dingstock-recruiting 看看我今天有哪些招聘待办。」

## 技能目录

| 技能 | 适用场景 | 依赖 |
| --- | --- | --- |
| [dingstock-finance](skills/dingstock-finance/SKILL.md) | 只读查询余额、收支、流水、账户和预警，分析资金趋势 | 已认证的盯潮财务 MCP 连接 |
| [dingstock-recruiting](skills/dingstock-recruiting/SKILL.md) | 查看招聘待办、岗位进度和候选人信息，提交筛选反馈、安排面试及办理后续流程 | 已认证的盯潮招聘 MCP 连接 |

每项技能位于 `skills/<技能名>/`，从该目录的 `SKILL.md` 开始阅读。

## 更新

- **Codex 和 Claude Code** 在原安装目录按需运行 `npx skills@latest update dingstock-finance --project` 或 `npx skills@latest update dingstock-recruiting --project`。如需跨项目使用，可在初次安装命令中加 `--global`，更新时也用 `--global` 代替 `--project`。
- **豆包工作** 可重新使用上面的 GitHub 安装指令，按客户端提示更新现有技能。通过 ZIP 安装的用户可从「AI 接入」下载最新版并在豆包工作内更新。
