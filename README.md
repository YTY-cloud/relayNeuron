<div align="center">
  <img src="docs/images/lead.png" width="52" alt="队长">
  <img src="docs/images/design.png" width="52" alt="方案">
  <img src="docs/images/delivery.png" width="52" alt="交付">
  <img src="docs/images/build.png" width="52" alt="开发">
  <img src="docs/images/primary.png" width="52" alt="主审">
  <img src="docs/images/shadow.png" width="52" alt="旁审">
  <h1>relayNeuron Local</h1>
  <p><strong>本地优先的多 Agent 协作框架，提供 Windows 和 macOS 桌面应用。</strong></p>
  <p>把你已有的 AI 组成研发小队。它们分工做方案、写代码、交叉评审，relayNeuron 负责任务交接、组织复核、保留每轮证据。</p>
  <p><a href="https://github.com/YTY-cloud/relayNeuron/releases/tag/v1.13.0"><strong>下载 Windows / macOS 正式版</strong></a>　·　<a href="docs/GUIDE.md">图文使用指南</a>　·　<a href="resources/relayneuron/README.md">执行与数据说明</a></p>
  <p><a href="docs/GUIDE.md#agent-start">Agent 自主执行</a>　·　<a href="docs/GUIDE.md#verification">验收与证据</a>　·　<a href="#architecture">设计理念与架构</a>　·　<a href="#handoff">岗位与执行流程</a>　·　<a href="#first-steps">第一次试跑</a></p>
</div>

用 Codex 写代码、用 Claude Code 做评审时，你可能得在两个窗口之间反复复制需求、代码差异和测试日志。**在 relayNeuron 里，你定目标、确认范围，小队按分工接手。** 主审要求修改时，框架会把具体意见交回开发，改完重新测试、送审。

<a id="architecture"></a>

## 设计理念

**模型可以换，Bot 可以复用，岗位由小队决定。** Bot 是你给 AI 助手设置的身份。比如在快修小队里，让小麦（Codex）改代码，小蓝（Claude Code）把关。组建功能小队时，邀请这两位，再加上小紫（Antigravity）设计方案和测试用例。每个岗位用哪个 AI，由你选择。

- **每队一套工作流。** 同一个 Bot 可以加入多个小队。私聊能跨队查进度，只有本队成员能执行本队需求。
- **每条需求独立处理。** 主群留给日常讨论，未结束的话题自动置顶。并行开发时，各条需求有独立的话题、任务目录和评审记录。
- **经验按范围复用。** 需求自动记录目标、确认结论和进度。日常对话提炼出的长期记忆建议由你确认。Bot 换绑模型后仍保留自己的私有记忆。

用桌面 App 就能完成配置。也可以让 AI 通过[配套 Skill](#downloads) 帮你接入模型、组建小队、配置项目和提交需求。你可以指定小队，或让需求 Skill 按复杂度选队。

![整体架构图。模型绑定到全局 Bot，同一 Bot 可加入快修和功能小队。各队按自己的工作流处理独立需求，按范围读取记忆。](docs/images/architecture.png)

<a id="handoff"></a>

## 一支小队如何交接

> 给订单接口加个来源字段，旧客户端不传这个字段也要能下单。

你确认项目、修改范围和测试方式后启动开发。下面用六个岗位展示完整分工。简单需求只需安排开发和主审，也可以让同一个 Bot 兼任，评审会单独发起请求。

| 岗位 | 这条需求里具体做什么 |
| --- | --- |
| 队长 | 把“兼容旧客户端”写成可测试的验收条件，最后汇总结果和待确认项。 |
| 方案 | 设计可选字段，给出传值和不传值的请求示例及预期结果。 |
| 交付 | 拆分接口契约、写入逻辑和回归测试，列清依赖和执行顺序。 |
| 开发 | 修改代码、补测试，根据失败日志和主审反馈整改。 |
| 主审 | 先审方案，再核对代码差异和测试结果，决定通过或退回。 |
| 旁审 | 独立找反例，例如来源字段为空字符串时会怎样。独有发现交给你核实。 |

**原生 Agent 自主执行。** 无需绑定仓库。开发成员用自己的工具、Skill 和 MCP 定位项目、阅读规范、隔离改动并执行测试。relayNeuron 调度成员并标明每份回执的来源。普通 API 或需要 App 实测时使用下图的托管流程。

![本地开发流程图。方案有缺口退回设计，测试失败或主审退回交给开发整改，主审和旁审独立看同一提交，最后由你验收。](docs/images/development-flow.png)

测试失败或主审退回时，开发会在轮次上限内继续修复。**托管的本地开发模式只生成本地分支和提交**，你可以检查每一轮记录，再决定是否合并或发布。[查看断点恢复和重试规则](docs/GUIDE.md#recovery)

<a id="downloads"></a>

## 下载与升级

**1.13.0 正式版**　[工作流与启动方式](docs/GUIDE.md#workflow) ·　[聊天与需求附件](docs/GUIDE.md#attachments) ·　[对话工具和客户端回执](docs/GUIDE.md#chat-tools) ·　[交付规则与使用方式](docs/GUIDE.md#verification)

[本版更新](docs/GUIDE.md#release-1130) · [组队与导入步骤](docs/GUIDE.md#team-skill) · [附加资源校验值](https://github.com/YTY-cloud/relayNeuron/releases/download/v1.13.0/SHA256-Extras.txt)

首次使用可以直接选择双人或三人模板。进入「模型」配置本机服务，在「小队」中邀请助手并分配岗位。主群用于聊天，未结束的需求话题自动置顶。日常对话中的记忆建议由你集中确认。使用 App 无需安装 Skill。想让 AI 协助配置，可以单独下载下方的四个 Skill。

**[四个 Skill](https://github.com/YTY-cloud/relayNeuron/releases/download/v1.13.0/relayNeuron-Skills-1.13.0.zip)** · [App 操作手册与 Skill 使用指南（含四个 Skill）](https://github.com/YTY-cloud/relayNeuron/releases/download/v1.13.0/relayNeuron-Guides-1.13.0.zip) · [全部平台离线安装包及手册](https://github.com/YTY-cloud/relayNeuron/releases/download/v1.13.0/relayNeuron-Full-1.13.0.zip)

在「小队 → 设置 → 工作流」查看步骤和负责人。默认手动确认后自动执行。原生 Agent 可自行识别项目。选择托管或分仓开发时，请先核对仓库、文件和测试范围。

![新版工作区与像素小队](docs/images/home.png)

**1.5.2 及更早版本需要手动更新一次。** 发布仓库已迁移，旧版的「检查更新」无法识别新仓库。请先退出旧版本，保留原数据目录，用新应用替换原应用。安装新版后可继续在应用内检查后续版本。

| 系统与芯片                 | 安装包                                                                                                                               | 校验文件                                                                                                           |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ |
| Windows 10 / 11 x64        | [下载安装程序 .exe](https://github.com/YTY-cloud/relayNeuron/releases/download/v1.13.0/relayNeuron-Local-1.13.0-Windows-x64-Setup.exe) | [SHA256-Windows-x64.txt](https://github.com/YTY-cloud/relayNeuron/releases/download/v1.13.0/SHA256-Windows-x64.txt) |
| Mac · Apple 芯片（M 系列） | [下载 arm64 版](https://github.com/YTY-cloud/relayNeuron/releases/download/v1.13.0/relayNeuron-Local-1.13.0-macOS-arm64.zip)           | [SHA256.txt](https://github.com/YTY-cloud/relayNeuron/releases/download/v1.13.0/SHA256.txt)                         |
| Mac · Intel 芯片           | [下载 x64 版](https://github.com/YTY-cloud/relayNeuron/releases/download/v1.13.0/relayNeuron-Local-1.13.0-macOS-x64.zip)               | [SHA256-x64.txt](https://github.com/YTY-cloud/relayNeuron/releases/download/v1.13.0/SHA256-x64.txt)                 |

**Windows 用户**　请下载文件名含 Windows-x64-Setup 的 EXE，在自己的 Windows 账户下按向导安装。此版本尚未在 Windows 真机完成安装、启动和更新验证，未提供 Authenticode 代码签名，系统可能提示未知发布者。先按[安装指南](docs/GUIDE.md#windows)核对 SHA-256。安装 CLI 后重新打开应用，再去「模型」选择「一键添加全部」。

这里提供安装包、使用指南和[问题反馈](https://github.com/YTY-cloud/relayNeuron/issues)。GitHub 自动生成的 Source code 压缩包只包含公开文档和配图。反馈时请勿提交密钥、私有仓库地址、聊天记录或未经脱敏的截图。

## 不知道该选哪些代码？

在「仓库与测试」选择一个项目父目录，就能检索其中的多个 Git 仓库。可以先问「这个目录里有哪些项目」，也可以直接描述需求。应用在本机按关键词推荐代码，聊天时可以查看、取消勾选或仅发消息。单仓开发时其他项目只作参考，跨仓需求可以分别确认各仓库的文件和测试方式。[查看使用方法](docs/GUIDE.md#library)

<a id="first-steps"></a>

## 先试一件小事

**一个模型就能开始。** 选「个人开发」，给搭档绑定已登录的 Codex CLI、Claude Code 或 Antigravity CLI（agy），也可以用兼容 Chat Completions 或 Anthropic Messages 的 API。已有自己的 Agent 时，点「模型 → 接入 Agent」，选择[通用 CLI 或本机 ACP](docs/GUIDE.md#external-agent)。开发与主审可以由同一个成员分两次独立请求完成。需要对照不同模型的判断时，再加一位旁审。

| 你想做什么                   | 从哪里开始                                                                |
| ---------------------------- | ------------------------------------------------------------------------- |
| 先看看界面，不消耗模型额度   | 保存一个暂不绑定模型的团队，进入「需求工作台」点「查看示例」              |
| 让两个成员分别给出方案和反例 | 在主群里点成员头像，或输入 `@成员名` 加空格提问                           |
| 跑完第一次自动开发           | [跟着示例修一个加法函数](docs/GUIDE.md#first-run)，检查测试结果和本地提交 |
| 了解模型出错后会发生什么     | [配置备用模型、检查断点并继续](docs/GUIDE.md#recovery)                    |

**Mac 用户**　请下载文件名含 **macOS** 的 ZIP，解压后只有 **relayNeuron Local.app**。启动后在菜单栏选择「帮助 → 使用指南」可离线阅读。系统要求为 **macOS 13.5 及以上**。在「 → 关于本机」中查看芯片，Apple M 系列用 `arm64`，Intel 处理器用 `x64`。Intel 版通过 Rosetta 验证，尚未在 Intel 真机验证。应用仅做了本地签名，尚未通过 Apple 公证。若系统拦截，请等待公证版本。可直接从本页上方的下载链接获取安装包，无需登录 GitHub。

**应用内更新**　在「帮助 → 检查更新」或「数据与接入 → 应用更新」点击检查，系统会选择对应平台和芯片的安装包。Mac 确认后重启，Windows 校验后打开安装向导。仅替换应用，保留已保存的配置、聊天、记忆和任务。[升级说明](docs/GUIDE.md#updates)

**一次配置，团队共用**　在「模型 → 沿用本机配置」点「一键添加全部」，分别添加检测到的 Claude Code、Claude Desktop 第三方网关、Codex 和 Antigravity 的可用入口。终端和桌面来源分开命名。保留已有配置与成员绑定。使用 CC Switch 时，先在对应的 Claude Code 或 Codex 中启用方案。需要固定型号或自定义 API 时选择「手动添加模型」。[查看设置与排错](docs/GUIDE.md#local-cli)

## 在办公室查看交接

点击办公室里的 Bot 就能私聊。右侧的交接记录可以回放，回放不调用模型。

![开发成员分别把同一份提交交给主审和旁审](docs/images/handoff.gif)

![日景办公室里的六位成员与任务交接](docs/images/day.png)

## 从对话到本地分支

在群里聊清楚需求后，把最终范围和验收标准写进需求卡。**只有你确认启动 AutoDev 后，应用才会开始改代码。** 工作台记录每一轮测试、提交和审查。主审要求整改时，开发成员接着修改。旁审的独有发现先列为候选，是否有效由你核实。

| 团队会话                                                                          | 需求工作台                                                                      |
| --------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| [![群聊中同时邀请两位成员](docs/images/team-chat.png)](docs/images/team-chat.png) | [![任务进度与审查结果](docs/images/task.png)](docs/images/task.png)             |
| **双审记录**                                                                      | **四层记忆**                                                                    |
| [![按同一仓库、提交和轮次对比](docs/images/reviews.png)](docs/images/reviews.png) | [![个人、项目、需求与成员笔记](docs/images/memory.png)](docs/images/memory.png) |
| **协作记录** | **工作流编辑器** |
| [![按成员与步骤汇总进度](docs/images/activity.png)](docs/images/activity.png) | [![编辑交付工作流](docs/images/workflow.png)](docs/images/workflow.png) |

上图使用演示数据。点击小图可查看原图。更多截图见[完整指南](docs/GUIDE.md)，包括组队预览、排队和打断、夜景办公室和恢复确认。

### 一次真实项目试跑

在 [go-humanize 的固定版本](https://github.com/dustin/go-humanize/tree/40bf541cde2525d6f62c860877790fbe918b67e1) 的独立副本里，小队增加了 `Ordinal64(int64)`，保留旧接口，并补充正负数和整数边界测试。Claude Opus 4.8 主审和 GPT-6 Astra 旁审分别通过了同一份提交。随后独立复跑 Go 测试和 `go vet`，并完成 Linux 386 交叉编译。改动只留在本地，没有提交给上游。这次结果不代表其他模型、仓库或网络环境的成功率。

## 运行前需要知道

- 本地保存配置和历史。调用模型时会把相关消息、适用记忆、你选择的源码及测试反馈发给相应服务。模型账户和费用由你管理。
- 托管任务从已提交的 Git HEAD 创建独立工作树。测试会运行项目代码和模型生成的代码，工作树不提供系统沙箱。只在可信项目上运行，先检查发送范围与测试命令。
- 本地开发和隔离演练止于本地分支。选择文件对接时，外部程序可以根据交接请求执行真实操作。使用前请核对程序权限和发送范围。当前版本不内置企业部署服务或跨设备同步。

[MIT 许可证](LICENSE) · [第三方声明](resources/relayneuron/THIRD-PARTY-NOTICE.txt)
