---
{"dg-publish":true,"dg-path":"Others/iuhi","dg-permalink":"iuhi","permalink":"/iuhi/","title":"Claude Code CLi 使用教程","created":"2026-12-07T13:00:44.139+08:00","updated":"2026-12-09T19:12:55.202+08:00","dg-note-properties":{"title":"Claude Code CLi 使用教程","aliases":[null],"created":"2026-12-07","updated":"2026-12-09 19:07","type":"skill","description":null,"status":"active"}}
---


# Claude Code CLi 使用教程

> 本教程基于 Window11 操作系统。不适用于其她操作系统。

## 目录

- [[技能/Claude Code CLi 使用教程#Claude Code CLi 使用教程\|#Claude Code CLi 使用教程]]
- [[技能/Claude Code CLi 使用教程#前置准备\|#前置准备]]
	- [[技能/Claude Code CLi 使用教程#环境检查\|#环境检查]]
	- [[技能/Claude Code CLi 使用教程#Node.js 安装\|#Node.js 安装]]
	- [[技能/Claude Code CLi 使用教程#Git 安装与配置\|#Git 安装与配置]]
		- [[技能/Claude Code CLi 使用教程#Git 安装\|#Git 安装]]
		- [[技能/Claude Code CLi 使用教程#Git 配置\|#Git 配置]]
- [[技能/Claude Code CLi 使用教程#Claude Code 安装\|#Claude Code 安装]]
	- [[技能/Claude Code CLi 使用教程#获取 DeepSeek API\|#获取 DeepSeek API]]
	- [[技能/Claude Code CLi 使用教程#Claude Code Cli 安装\|#Claude Code Cli 安装]]
	- [[技能/Claude Code CLi 使用教程#Claude Code Cli 配置\|#Claude Code Cli 配置]]
	- [[技能/Claude Code CLi 使用教程#Claude Code 图形化界面\|#Claude Code 图形化界面]]
- [[技能/Claude Code CLi 使用教程#使用\|#使用]]
	- [[技能/Claude Code CLi 使用教程#更新与卸载\|#更新与卸载]]
	- [[技能/Claude Code CLi 使用教程#Claude Code 工作目录\|#Claude Code 工作目录]]
	- [[技能/Claude Code CLi 使用教程#命令与操作\|#命令与操作]]

## 前置准备

> 安装可以采用官方推荐的原生安装方式，或者使用 `npm` 安装方式。
> - 原生安装不需要预先安装依赖，但需要翻墙
> - `npm` 安装方式无需翻墙，但需要安装依赖。本教程采用 `npm` 方式

### 环境检查

打开终端：

- 键盘按下 `Win+R`，输入 `powershell`
- 输入以下命令，检测是否有 `Node.js`：

如果正确显示版本号，则说明本机已安装 Node.js。Node.js 的版本必须是 22+。若不符合版本要求或者本机未安装 node.js，则进入 [[技能/Claude Code CLi 使用教程#Node.js 安装\|Node.js 安装]]

```bash
node -v
npm -v
```

接着检查是否有 `Git`。如果显示版本号，则说明已安装。若未安装，则进入 [[技能/Claude Code CLi 使用教程#Git 安装与配置\|Git 安装与配置]]

```bash
git -v
```

### Node.js 安装

访问官网：https://nodejs.org/zh-cn/download

![Pasted image 20261207102412.png](/img/user/%E9%99%84%E4%BB%B6/%E5%9B%BE%E7%89%87/Pasted%20image%2020261207102412.png)

- 找到下载后的安装软件（以 `.msi` 为后缀），双击运行。
- 除了自定义软件安装位置，其她选项保持默认，**一直选择 Next 即可**。
- 重新打开终端（需要重启终端），依次输入 `node -v` 和 `npm -v`，显示版本号即为安装成功

如果报错：

![Pasted image 20261207103253.png](/img/user/%E9%99%84%E4%BB%B6/%E5%9B%BE%E7%89%87/Pasted%20image%2020261207103253.png)

是因为 Windows 默认将 PowerShell 的执行策略设置为受限模式，禁止运行任何 `.ps1` 脚本文件。

在终端中输入以下命令，把执行策略改为 `RemoteSigned` 即可：

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

> [!NOTE]
>
> | 执行策略                    | 核心规则                                    |
> | ----------------------- | --------------------------------------- |
> | **`Restricted`**        | 禁止所有 `.ps1` 脚本。                         |
> | **`RemoteSigned`** (推荐) | 本地编写的脚本无需签名即可运行；从互联网下载的脚本必须有可信发布者的数字签名。 |
> | **`Unrestricted`**      | 允许运行所有脚本。                               |

### Git 安装与配置

安装 Git 是可选的：

- 不安装 Git，Claude Code 只能使用 Windows 的特有命令语法，并缺少了很多常用的文本处理工具。
- 安装 Git 后，Claude Code 能够调用更多的工具。**建议无脑选择安装 Git**。

#### Git 安装

在 https://git-scm.com/install/windows 中下载安装程序

![Pasted image 20261207104631.png](/img/user/%E9%99%84%E4%BB%B6/%E5%9B%BE%E7%89%87/Pasted%20image%2020261207104631.png)

双击运行下载好的安装程序（`exe` 文件）。接下来，**对于没有提供截图的页面，则直接点击 next 即可。**

【Select destination location】

- 自定义安装路径。建议安装在非 C 盘。

![Pasted image 20261207104911.png](/img/user/%E9%99%84%E4%BB%B6/%E5%9B%BE%E7%89%87/Pasted%20image%2020261207104911.png)

【Select components】

- 可以勾选 `Additional icons - On the Desktop`，即在桌面上添加快捷方式
- 推荐勾选 `Add a Git Bash Profile to Windows Terminal`，即在终端中可以打开 Git Bash。

![Pasted image 20261207105247.png](/img/user/%E9%99%84%E4%BB%B6/%E5%9B%BE%E7%89%87/Pasted%20image%2020261207105247.png)

【Choosing the default editor used by git：选择 Git 默认编辑器】

- 如果电脑中有 VSCode（Visual Studio Code），则建议将默认编辑器改为 VSCode
- 若电脑中没有 VSCode，则建议将默认编辑器改为 notepad，即 Windows 的记事本

![Pasted image 20261207105647.png](/img/user/%E9%99%84%E4%BB%B6/%E5%9B%BE%E7%89%87/Pasted%20image%2020261207105647.png)

【Adjusting the name of the initial branch in new repositories】

- 选择 `override the default branch name for new repositories`，在输入框中输入 `main`。（也就是当创建一个新的代码仓库时，主分支名字为 main）

![Pasted image 20261207105927.png](/img/user/%E9%99%84%E4%BB%B6/%E5%9B%BE%E7%89%87/Pasted%20image%2020261207105927.png)

等待安装结束之后，勾选 Launch Git Bash 进行环境配置。

![Pasted image 20261207112422.png](/img/user/%E9%99%84%E4%BB%B6/%E5%9B%BE%E7%89%87/Pasted%20image%2020261207112422.png)

#### Git 配置

如果忘记勾选了 Launch Git Bash，也可以打开一个终端窗口，在标签页中选择 Git Bash

![Pasted image 20261207112521.png](/img/user/%E9%99%84%E4%BB%B6/%E5%9B%BE%E7%89%87/Pasted%20image%2020261207112521.png)

在终端输入命令：

```bash
# 配置用户名
git config --global user.name "你的英文名"
 
# 配置邮箱
git config --global user.email "你的邮箱@example.com"
```

例如：

![Pasted image 20261207113041.png](/img/user/%E9%99%84%E4%BB%B6/%E5%9B%BE%E7%89%87/Pasted%20image%2020261207113041.png)

在终端输入以下命令，查看是否有效。如果你看到了刚才输入的 user.name 和 user.email，说明配置成功。

```bash
git config --global --list
```

重新打开 PowerShell，输入命令 `git -v`。显示版本号即为安装成功。

## Claude Code 安装

### 获取 DeepSeek API

打开 [DeepSeek 开放平台](https://platform.deepseek.com/api_keys) 

- 在 API keys页面，点击 `创建API key`。随便取个名字就行。
- 复制 API key，**注意保存**（后续无法在 DeepSeek 平台上复制这串 key，你需要把它记在其她地方）

接着在重置界面充 1 块钱意思一下。

### Claude Code Cli 安装

打开 powershell，输入下面指令

```powershell
npm install -g @anthropic-ai/claude-code@latest
```

安装完成后，直接输入 `claude -v`，如果正确输出版本号，则安装成功。

接着，输入 `claude`。**这一步不能跳过**，用于初始化后面的文件。出现下面的报错是正常的，直接略过即可。

![Pasted image 20261209190559.png](/img/user/%E9%99%84%E4%BB%B6/%E5%9B%BE%E7%89%87/Pasted%20image%2020261209190559.png)

### Claude Code Cli 配置

打开 `C:\Users\你的用户名\.claude`，`.claude` 是 Claude Code 的配置文件目录，分为全局和项目级。此处为全局配置文件目录。

先设置一下文件扩展名：

![Pasted image 20261209191021.png](/img/user/%E9%99%84%E4%BB%B6/%E5%9B%BE%E7%89%87/Pasted%20image%2020261209191021.png)

在该文件夹下新建一个文本文档，把 `.txt` 后缀也给选上，然后改名为 `settings.json`

![Pasted image 20261209191133.png](/img/user/%E9%99%84%E4%BB%B6/%E5%9B%BE%E7%89%87/Pasted%20image%2020261209191133.png)

![Pasted image 20261207121459.png](/img/user/%E9%99%84%E4%BB%B6/%E5%9B%BE%E7%89%87/Pasted%20image%2020261207121459.png)

打开 `settings.json`，复制以下内容，**修改一下 API key** 即可。注意保存文件。

```txt
{
  "env": {
    "ANTHROPIC_AUTH_TOKEN": "填写你的DeepSeek API Key，注意是以sk-为开头的",
    "ANTHROPIC_BASE_URL": "https://api.deepseek.com/anthropic",
    "CLAUDE_CODE_SUBAGENT_MODEL": "deepseek-flash[1m]",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "deepseek-flash[1m]",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "deepseek-flash[1m]",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "deepseek-flash[1m]",
    "ANTHROPIC_MODEL": "deepseek-flash[1m]",
    "DISABLE_AUTOUPDATER": "1",
    "CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC": "1",
    "CLAUDE_CODE_AUTO_COMPACT_WINDOW": "786432",
    "PYTHONUTF8": "1",
    "CLAUDE_CODE_AUTO_MODE_SERVER": "0"
  }
}
```

> 此文写于 2026 年 12 月 07 日，若 claude 无法成功运行，可能是因为 deepseek 更改了配置。详细见 [接入 Claude Code | DeepSeek API Docs](https://api-docs.deepseek.com/zh-cn/quick_start/agent_integrations/claude_code/)，找到 Windows 对应的位置，对照这个来改：
> ![Pasted image 20261207120808.png](/img/user/%E9%99%84%E4%BB%B6/%E5%9B%BE%E7%89%87/Pasted%20image%2020261207120808.png)

打开 powershell，输入 `claude` 命令：

![Pasted image 20261207121730.png](/img/user/%E9%99%84%E4%BB%B6/%E5%9B%BE%E7%89%87/Pasted%20image%2020261207121730.png)

即可成功打开。选择你喜欢的模式。

![Pasted image 20261207121801.png](/img/user/%E9%99%84%E4%BB%B6/%E5%9B%BE%E7%89%87/Pasted%20image%2020261207121801.png)

选择 “Yes, I trust this folder”：

![Pasted image 20261207121857.png](/img/user/%E9%99%84%E4%BB%B6/%E5%9B%BE%E7%89%87/Pasted%20image%2020261207121857.png)

于是就完成啦~

![Pasted image 20261207121948.png](/img/user/%E9%99%84%E4%BB%B6/%E5%9B%BE%E7%89%87/Pasted%20image%2020261207121948.png)

### Claude Code 图形化界面

至此，我们安装了终端界面的 Claude Code，它已经是完整版。但如果你并不喜欢终端版本，想要图形化界面。可以考虑：

- 官方提供的 Claude Desktop 或者 web 界面，但需要翻墙和登录（被封号的话就用不了了）
- github 上各种各样支持 Claude Code 的桌面客户端。比如 [T3 Code](https://t3.codes/zh)

## 使用

### 更新与卸载

npm 方式安装的版本不会自动更新，需要手动执行更新命令。

```bash
npm install -g @anthropic-ai/claude-code@latest   # 更新
npm uninstall -g @anthropic-ai/claude-code        # 卸载
```

或者直接用 claude 自带的命令进行更新：

```bash
claude update
```

### Claude Code 工作目录

```bash
your-project/                # 项目根目录
├── 乱七八糟的文件和文件夹
├── CLAUDE.md                # 规则文件
└── .claude/                 # Claude Code 项目级配置目录
    ├── settings.json        # 项目核心配置
    ├── commands/            # 自定义快捷斜杠命令
    ├── agents/              # 自定义子代理
    ├── rules/               # 按路径加载的规则
    ├── hooks/               # 事件钩子配置
    └── skills/              # 自定义技能

```

`CLAUDE.md` 和 `rules/` 存放 Claude Code 的规则文件。

- Claude Code 每次回答前都会读取规则文件作为项目的背景信息。
- 单个 CLAUDE.md，控制在 200 行以内时，规则遵守率为 92%。超过 300 行后，常常记不住规则。
- 在子目录中启动 claude，agent 会自动加载上级的 claude.md

`.claude` 下的文件夹分别代表了一种 Agent 能力。其中 commands、skills 值得额外了解一下。（具体如何使用请自行研究）

Claude Code 的规则文件、配置文件、能力都分为全局级别和项目级别。项目级优先级高于全局级。

### 命令与操作

`shift+tab`：修改模式。

- auto mode on: 自动模式，Claude 无需人工批准即可执行绝大多数操作。
- manual mode on: 手动模式，每一步操作都需要人工批准
- accept edits on: 接受编辑模式，文件编辑无需人工批准；运行命令需要人工批准
- plan mode on: 当需要完成一个复杂任务时，采取这种方式。Claude Code 先根据你的需求来撰写计划（Plan），计划批准后，它才会根据计划执行。

`/rewind`：执行后 claude 会列出最近的每一次操作，可以回滚它修改的内容以及对话上下文。注意，只能回滚 claude 直接创建或编辑的文件

`/context` 看上下文。上下文太长，该对话会失焦（也就是回复质量变差）；超过 70% 用 `/compact` 压缩上下文。

`claude --resume`：终端关掉后或者退出 claude 后，可以用该命令来恢复对话历史

`/agents` 创建子代理。或者直接告诉 Claude Code 创建子代理也行，不需要命令。过程杂乱，结论清晰的任务用子代理，防止污染主 agent 上下文。而需要上下文信息才能做好的任务不要给子代理

`/init`：来创建规则文件 CLAUDE.md，不过建议自己手动写

`/memory`：查看当前会话涉及的 CLAUDE.md
