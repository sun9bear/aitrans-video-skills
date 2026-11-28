# AITrans.Video skill and Claude Code plugin

[AITrans.Video](https://aitrans.video) translates and dubs videos. This repository gives AI agents what they need to
use it well:

- `skills/aitrans-video-workflow/SKILL.md`: an [Agent Skill](https://agentskills.io) with the whole workflow (upload,
  quote, credit allowance and spend reporting, progress, editing finished translations, Jianying/CapCut drafts,
  downloads, safe recovery).
- `.mcp.json`: the AITrans.Video remote MCP server, `https://aitrans.video/api/ai` (OAuth sign-in with your AITrans.Video account).
- `.claude-plugin/`: both packaged as a Claude Code plugin and marketplace.

## Claude Code

```
claude plugin marketplace add sun9bear/aitrans-video-skills
claude plugin install aitrans-video@aitrans-video
```

Then start a session and run `/mcp` → `aitrans` → Authenticate, and sign in in the browser. The skill loads as
`aitrans-video:aitrans-video-workflow`.

## Other AI apps

1. Add the remote MCP server `https://aitrans.video/api/ai` (no trailing slash) in your app and sign in. Step-by-step for Claude,
   ChatGPT, Codex, Cursor, WorkBuddy and others: https://aitrans.video/connect
2. Clients that support the MCP Skills extension (`io.modelcontextprotocol/skills`) load this skill from the server
   automatically. Otherwise copy `skills/aitrans-video-workflow/` into your app's skills folder.

The full guide for agents is at https://aitrans.video/mcp.txt.

## Money and permissions

Nothing is charged by connecting or by a quote. Within the credit allowance you choose when connecting (off by
default), new translations and Express unlocks start without another confirmation, and each result reports what was
charged and what is left. Above it, only the app's own confirmation form or the website counts.

---

# AITrans.Video 技能与 Claude Code 插件

[爱译 AITrans.Video](https://aitrans.video) 把视频翻译并配音成其他语言。本仓库提供：

- `skills/aitrans-video-workflow/SKILL.md`：完整工作流技能（上传、报价、点数额度与扣费说明、进度、修改已完成的翻译、剪映 /
  CapCut 草稿、下载、安全恢复）。
- `.mcp.json`：爱译远程 MCP 服务 `https://aitrans.video/api/ai`（用爱译账号 OAuth 登录）。
- `.claude-plugin/`：打包成 Claude Code 插件与插件市场。

Claude Code 安装：运行上面两条命令，然后在会话里 `/mcp` → `aitrans` → Authenticate，在浏览器登录。

其他 AI 应用：在应用里添加远程 MCP 地址 `https://aitrans.video/api/ai`（末尾不要加斜杠）并登录，各客户端步骤见
https://aitrans.video/connect 。支持 MCP Skills 扩展的客户端会自动从服务器加载本技能；否则把
`skills/aitrans-video-workflow/` 复制到应用的技能目录。

连接和报价本身不扣费。授权时可选的点数额度（默认不开）内，新翻译与快捷版解锁无需再次确认，每次结果都会告诉你扣了多少、还剩多少；
超出额度只认应用自己的确认表单或网站页面。

Support: support@aitrans.video · License: [MIT](LICENSE)
