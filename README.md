# AITrans.Video skill and Claude Code plugin

[AITrans.Video](https://aitrans.video) translates and dubs videos. This repository gives AI agents what they need to
use it well:

- `skills/aitrans-video-workflow/SKILL.md`: an [Agent Skill](https://agentskills.io) (open SKILL.md format) with the
  whole workflow: upload, quote, credit allowance and spend reporting, progress, editing finished translations,
  Jianying/CapCut drafts, downloads, safe recovery.
- `.mcp.json`: the AITrans.Video remote MCP server, `https://aitrans.video/api/ai` (OAuth sign-in with your AITrans.Video account).
- `.claude-plugin/`: both packaged as a Claude Code plugin and marketplace.

The skill needs the MCP server connected. Per-app connection steps: https://aitrans.video/connect

## Install the skill

| App | How |
| --- | --- |
| Claude Code | `claude plugin marketplace add sun9bear/aitrans-video-skills` then `claude plugin install aitrans-video@aitrans-video` (adds the server too), then `/mcp` → `aitrans` → Authenticate |
| Claude (web, desktop) | Connect the server as a custom connector; Claude loads the skill from the server (MCP Skills extension). Or upload the `aitrans-video-workflow` folder as a ZIP under Skills |
| Codex, Cursor, GitHub Copilot (VS Code, CLI), Gemini CLI, OpenCode, goose, Amp | Copy the `aitrans-video-workflow` folder into `~/.agents/skills/` (all your projects) or `.agents/skills/` (one project) |
| WorkBuddy | Add the folder as a skill, or use the AITrans.Video connector, which includes it |

Copy commands for the shared folder:

```
git clone https://github.com/sun9bear/aitrans-video-skills
mkdir -p ~/.agents/skills && cp -r aitrans-video-skills/skills/aitrans-video-workflow ~/.agents/skills/
```

Windows PowerShell:

```
git clone https://github.com/sun9bear/aitrans-video-skills
New-Item -ItemType Directory -Force $HOME\.agents\skills | Out-Null
Copy-Item -Recurse aitrans-video-skills\skills\aitrans-video-workflow $HOME\.agents\skills\
```

Apps without skill support (ChatGPT, for example) still work through the server's own instructions and the agent
guide at https://aitrans.video/mcp.txt.

## Money and permissions

Nothing is charged by connecting or by a quote. Within the credit allowance you choose when connecting (off by
default), new translations and Express unlocks start without another confirmation, and each result reports what was
charged and what is left. Above it, only the app's own confirmation form or the website counts.

---

# AITrans.Video 技能与 Claude Code 插件

[爱译 AITrans.Video](https://aitrans.video) 把视频翻译并配音成其他语言。本仓库提供：

- `skills/aitrans-video-workflow/SKILL.md`：开放 SKILL.md 格式的工作流技能（上传、报价、点数额度与扣费说明、进度、修改已完成的翻译、
  剪映 / CapCut 草稿、下载、安全恢复）。
- `.mcp.json`：爱译远程 MCP 服务 `https://aitrans.video/api/ai`（用爱译账号 OAuth 登录）。
- `.claude-plugin/`：打包成 Claude Code 插件与插件市场。

技能需要先连接 MCP 服务，各应用的连接步骤见 https://aitrans.video/connect 。

安装技能：

- **Claude Code**：运行上面的两条 `claude plugin` 命令（会一起加好服务），再在会话里 `/mcp` → `aitrans` → Authenticate。
- **Claude 网页版 / 桌面版**：把服务添加为自定义连接器后，Claude 会从服务器加载技能（MCP 技能扩展）；也可以把
  `aitrans-video-workflow` 文件夹打包成 ZIP 在“技能”里上传。
- **Codex、Cursor、GitHub Copilot（VS Code、命令行）、Gemini CLI、OpenCode、goose、Amp**：把 `aitrans-video-workflow`
  文件夹复制到 `~/.agents/skills/`（所有项目）或项目里的 `.agents/skills/`（命令见上）。
- **WorkBuddy**：把文件夹添加为技能，或使用自带本技能的爱译连接器。

不支持技能的应用（例如 ChatGPT）仍可通过服务器自带的说明和 https://aitrans.video/mcp.txt 正常使用。

连接和报价本身不扣费。授权时可选的点数额度（默认不开）内，新翻译与快捷版解锁无需再次确认，每次结果都会告诉你扣了多少、还剩多少；
超出额度只认应用自己的确认表单或网站页面。

Contact / 联系：support@aitrans.Video · License: [MIT](LICENSE)
