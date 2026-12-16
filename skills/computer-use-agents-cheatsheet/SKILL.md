---
name: computer-use-agents-cheatsheet
description: 'Use when choosing, installing or safely trialing a desktop computer-use / voice-and-screen agent: OpenAI Skydive (closed, inside the ChatGPT macOS app, ChatGPT Pro or Business Premium seats only, Screen Recording + Accessibility + microphone permissions), Freefall (open-source Skydive alternative, DMG or one-line installer, unsigned app, four permissions including Input Monitoring, any model or local), OpenSky (signed, three platforms), DeskDive (16 MB Rust), UI-TARS Desktop and Cua (open-source computer-use stacks), and the Anthropic claude-quickstarts computer-use-demo; covers each tool''s first-run steps, the permission each one asks for, the data-flow questions to settle before installing (where screen frames and voice go, local-model options), safe-trial practices (spare machine, private mode, exclude your password manager), and a one-line pick per use case.'
---

# 桌面 computer-use 智能体速查表 — 上手命令、权限对照与安全清单

一页。七个工具怎么装、怎么第一次跑起来；它们各自要什么权限；装之前要问清的数据问题；最后按用途给一句选型。对比表在 [README.md](README.md)，这里只放能直接照着做的东西。

先说清一件事：这类工具没有「随便试试」。它要的权限是看整块屏幕加替你操作键鼠。下面每个工具的上手都按它官方文档转述，命令照抄能跑，但请先读完后面的安全清单再动手。

## 一、OpenAI Skydive（闭源，Mac）

没有安装包之外的东西，它是 ChatGPT Mac 应用里的一个模式：

1. 把 ChatGPT 桌面应用更新到最新版，点左下角（头像旁边）的 Skydive 图标进入。
2. 按提示给权限：屏幕录制（看屏）、辅助功能（动手），要用语音再给麦克风。
3. 订阅门槛：ChatGPT Pro（$100/$200/$500 每月）或 Business Premium 席位，Free 和 Plus 没有。

```
Control + Space   # Skydive 默认快捷键；连按两次 Esc 立即停
```

## 二、Freefall（开源平替，Mac 为主）

下载页在它官网（freefall.run）和 GitHub Releases：拿到的是一个 DMG，拖进应用程序即可。应用未签名，第一次打开会被拦，去「系统设置 → 隐私与安全性」里点「仍要打开」。它也提供一行脚本安装：

```
curl -fsSL https://walidboulanouar.github.io/freefall/install.sh | sh
```

提醒一句：任何一行脚本安装，先把脚本下下来看一眼再执行，是老规矩。首次启动会依次要屏幕录制、辅助功能、输入监控、麦克风四样权限，再让你选模型、填 key。Windows 的 MSI 和 Linux 的 AppImage 在 Releases 里有，官方标的是预览版。

## 三、OpenSky（三系统，已签名）

到 GitHub Releases 下对应系统的安装包：Mac 是 dmg（已签名并通过苹果公证），Windows 是 exe 安装程序，Linux 是 AppImage。装完先别急着填 key——选「Skip for now」，在输入框里打这两条本地命令试手感，都是在本机执行、不联网：

```
label Hello
open downloads
```

确认它确实在替你动手之后，再去 Settings → Connection 里接模型：ChatGPT、Gemini Live 走云端；想全离线就选 Ollama＋Whisper，画面和声音都不出这台机器。

## 四、DeskDive（Rust 单二进制，三系统）

Linux 和 macOS 用它的一行脚本装二进制，Windows 有对应的 PowerShell 脚本（在它仓库里）：

```
curl -fsSL https://raw.githubusercontent.com/lymvista/DeskDive/main/scripts/install.sh | sh
cargo install --locked --git https://github.com/lymvista/DeskDive
```

第二条是从源码装，需要 Rust 工具链。装完先跑自检，它会告诉你权限缺哪样、模型 key 读没读到：

```
deskdive doctor --json
deskdive run
deskdive run --text-only --prompt "Describe the active window."
deskdive mcp --print-config
```

`deskdive run` 是语音加看屏的会话（设了 GEMINI_API_KEY 时走 Gemini Live）；加 `--text-only` 是纯文字会话（设了 DEEPSEEK_API_KEY 时优先 DeepSeek）。最后一条打印 stdio MCP 的配置，把它贴进你的 agent 工具，就能让别的 agent 把 DeskDive 当手用。注意：Wayland 原生模式目前只能看屏和标注，不能点按——要动手得走 XWayland，doctor 会如实告诉你当前走的是哪条。

## 五、UI-TARS Desktop / Agent TARS（开发者向）

桌面应用到它仓库的 Releases 下；同一套东西也有命令行版，Node.js 22 以上用 npm 全局装：

```
npm install @agent-tars/cli@latest -g
agent-tars --provider <provider> --model <model-id> --apiKey <your-key>
```

把 provider、模型名和 key 换成你用的那家（它自家的例子是火山引擎的豆包视觉模型）。在 macOS 上第一次动手操作前，系统会要辅助功能权限，按提示给。

## 六、Cua（给开发者的地基）

Cua 不是点开就用的应用，是搭 computer-use 的框架：驱动、沙盒、评测一套。Python SDK 一行装：

```
pip install cua
```

它家的典型用法是让 agent 在沙盒或虚拟机里干活——比如用 Lume 起一台 macOS 虚拟机，agent 在虚拟机里看屏动手，宿主机不沾权限。Cua Driver 则是独立的驱动件，能挂到 Claude Code、Codex、Cursor 这类 agent 上。细节按 cua.ai 的文档走，这里只记住定位：要隔离环境批量跑任务的，才轮到它。

## 七、Anthropic Computer Use 参考实现（关在 Docker 里看）

想先弄明白这类 agent 内部怎么转，又不想动真机：Anthropic 的官方示例跑在一个 Docker 容器里，里面是一台虚拟桌面，agent 只能动容器里的东西。

```
git clone https://github.com/anthropics/claude-quickstarts
cd claude-quickstarts/computer-use-demo
```

之后按该目录 README 的说明填 ANTHROPIC_API_KEY、用 Docker 起服务，再用浏览器打开它给的本地页面看 agent 操作虚拟桌面。按 API 用量付费，代码本身免费。

## 八、本地模型准备（Freefall / OpenSky / DeskDive 共用）

这三家都支持把模型放在本机跑，画面不出机器。最常见的本地运行时是 Ollama：

```
ollama serve
ollama pull <vision-model>
```

第一条起本地服务，第二条把尖括号里换成一个能看图的视觉模型名拉下来。然后在各工具的设置里把模型选成本地 Ollama 即可。语音转文字同理：OpenSky 的离线模式用 Whisper 在本机转写。机器带不动大模型时，慢是正常的——先小模型试通流程，再谈效果。

## 九、权限对照：它要的每一样都是什么

| 权限 | 给了之后它能做什么 | 哪几家要 |
|---|---|---|
| 屏幕录制 | 持续看到你屏幕上的全部内容 | 全部（这是这类工具的前提） |
| 辅助功能 | 替你移动鼠标、点击、打字、切应用 | 全部（动手的工具都要） |
| 输入监控 | 在后台监听你的键鼠动作（多用于「你一动它就停」这类安全刹车） | Freefall |
| 麦克风 | 听你说话，语音下指令 | 用语音时才需要，纯文字可不给 |

判断原则：权限给得越多，刹车越要灵。装完第一件事不是下任务，是试刹车——让它干一件小事，中途按停止键（Skydive 和 Freefall 都是连按两次 Esc），确认它真停得下来，再放它干正事。

## 十、安全清单（装之前逐条过）

- [ ] 试机优先：第一次装在闲置电脑或新建的系统账户里，不装主力机。
- [ ] 验签名：能选已签名、已公证的就选它；未签名的，安装包和官网公布的 SHA-256 校验和对上再打开。
- [ ] 一行脚本先看后跑：curl 回来的脚本先存下来读一遍，确认它只做安装这一件事。
- [ ] 本地优先：能接本地模型（Ollama 等）就先本地跑通；云端模型是第二选择。
- [ ] 排除敏感应用：密码管理器、银行、聊天软件，干活时关掉，或在工具设置里排除出截屏范围。
- [ ] 刹车实测：先让它做一件无害小事，中途叫停，确认停得住、停得净。
- [ ] 日志当私密文件：这类工具常在本地存运行日志，里面可能有提示词、你打过的字、模型输出，别随手发人。
- [ ] 配置文件别乱信：有的工具会读当前目录下的配置文件——在来路不明的仓库目录里启动它之前，先想一想。
- [ ] key 只进官方设置项：API key 只填在工具自己的设置里，日志和报错里不该出现 key 的原文，出现了就换 key。
- [ ] 用完收权限：试完不打算留，就去系统设置里把屏幕录制和辅助功能授权撤掉，再删应用。

## 十一、数据流要问清的四个问题

装任何一家之前，这四个问题都要有答案，答不上来就先别装：

1. 我的屏幕画面发去哪家公司的服务器？（本地模型：不发。云端模型：发去模型商。）
2. 画面和录音存不存？存多久？（Skydive 官方称不保存屏幕图像和录音；开源各家看你选的模型商政策。）
3. 会不会拿我的画面去训练模型？
4. 工具自己有没有遥测？日志存在哪、含什么？

## 十二、选型一句话

- 付着 Pro 的钱、只用 Mac、图省事：Skydive。
- Mac 上要免费平替、模型自己挑、能接受未签名：Freefall，先在试机上装。
- 三个系统都用，或在意签名与全离线：OpenSky。
- Linux 为主、命令行顺手、想给自己的 agent 配一只手：DeskDive。
- 做自动化、批量跑桌面任务：UI-TARS Desktop。
- 给 agent 搭隔离沙盒和评测环境：Cua。
- 只想看懂原理、不动真机：Anthropic 参考实现，Docker 里慢慢看。
