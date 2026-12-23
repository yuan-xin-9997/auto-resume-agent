<div align="center">

<img src="assets/icon-256.png" alt="Auto Resume Agent 图标" width="96" height="96" />

# Auto Resume Agent

### Agent 撞到额度上限，让它自己继续。

**跨平台桌面监控工具：观察 Codex、OpenCode 与 Google Antigravity 的额度，额度恢复后继续被中断的同一个会话。**

[![Release](https://img.shields.io/badge/release-latest-blue)](https://github.com/yuan-xin-9997/auto-resume-agent/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20macOS-lightgrey)](#下载安装)
[![Languages](https://img.shields.io/badge/languages-5-green)](#界面语言)
[![Buy](https://img.shields.io/badge/buy-%E8%B4%AD%E4%B9%B0%E6%8E%88%E6%9D%83-16a34a)](https://autoresume.yuan-xin.top/)

[English](README.md) | 简体中文 | [更新日志](CHANGELOG.md)

**[下载](#下载安装) · [功能特性](#功能特性) · [价格与授权](#价格与授权) · [激活](#激活) · [常见问题](#常见问题)**

</div>

> **关于本仓库**
>
> 本仓库用于发布 Auto Resume Agent 官方安装包和用户文档；源代码维护在私有仓库中。请从 [Releases](https://github.com/yuan-xin-9997/auto-resume-agent/releases/latest) 下载安装包，或在 [销售网站](https://autoresume.yuan-xin.top/) 购买授权。

## 项目介绍

长时间运行的 Agent 任务撞到额度上限时，当前轮次会中断，工作停在那里。Auto Resume Agent 会观察失败的轮次，读取 Agent 报告的额度窗口，并在额度恢复后向**同一个会话**提交继续指令。

它从不使用 `--last`，不会向 Agent 窗口模拟键盘输入，也不会在后台另开一个不受限制的替代 Agent。

已支持的集成：

- **Codex CLI / Codex Desktop**：实测 Codex CLI `0.163.0`（实验性 app-server 接口）。
- **OpenCode 1.19.x**：HTTP 会话 API。
- **OpenCode 2.x 桌面版**：实验性 `/api`，包含 OpenCode Go / Go Plus 额度窗口。
- **Google Antigravity 桌面应用**：本机 language server；Windows 11 x64 基线为 `2.43.0`。macOS arm64 的 `2.38.0` 仅做过只读检查。它是 Google 的桌面应用，不是独立的 Antigravity Prism 插件。

Claude Code、Gemini CLI、独立的 Antigravity Prism 插件和仅云端的 Codex 会话暂未实现。

### Google Antigravity 桌面应用

Auto Resume Agent 也支持同一台电脑上的 Google **Antigravity 桌面应用**。请先启动并登录 Antigravity。程序会从 `~/.gemini/antigravity/daemon/hub_*.json`（或 `ANTIGRAVITY_HOME` 指定的配置根目录）自动发现本机 language server；无需配置 URL、Token 或 CSRF 字段。CSRF 请求头值只在每次请求时从当前 hub 文件读取，不保存、不记录日志、也不显示。

额度卡片显示 **Gemini Models** 和 **Claude and GPT models** 两个模型组，每组各有 5 小时和每周窗口。只有一组内所有窗口都有剩余额度，该组才可用；缺失或不完整的数据显示为未知，不会视为可用。恢复按失败轮次自己的结构化 `429` / `QUOTA_EXHAUSTED` 重置时间调度，而不是按整个账号的额度快照。Antigravity 默认自动监控运行中和因额度失败中断的会话，但**自动恢复发送默认关闭，需明确开启**。在仪表盘选择 Antigravity，或在 CLI 中使用 `--agent antigravity`；CLI 默认仍为 Codex。

自动恢复和待发送消息都通过一次纯文本 `SendUserCascadeMessage` 请求发往原会话 ID。HTTP 2xx 且返回 JSON 对象为**已接受**，只表示本机 language server 已收到请求，不证明新一轮已运行或完成；超时、异常、非 2xx 或非对象响应为**投递不确定**，不会自动重试或重发。Antigravity 的待发送消息仅支持文字，带图片会在请求前以 `images_unsupported` 失败。Antigravity 没有 `start_turn`，无法重试排队的恢复；可选的 5 小时窗口启动仅支持 Codex。其会话列表不提供工作目录，因此“项目”列可能为空，选择器按名称或 ID 搜索。

**Antigravity 实测范围：**基线为 Windows 11 x64 + Antigravity **2.43.0**。macOS arm64 + **2.38.0** 仅做过只读检查（未登录，未发送，也未验证恢复）；Linux 未进行 Antigravity 实机测试。真实额度耗尽会话上的自动恢复和实际投递仍未端到端验证；其他版本、多个并发 hub 和陈旧 hub 文件也未验证。详情见[兼容性矩阵](docs/COMPATIBILITY.md)与[实际测试记录](docs/TESTING.md)。

## 界面预览

<div align="center">
<img src="screenshots/app-zh.png" alt="Auto Resume Agent 仪表盘：额度窗口和监控会话" width="880" />
</div>

<details>
<summary>其他界面</summary>

| English | OpenCode |
| :---: | :---: |
| ![英文界面](screenshots/app-en.png) | ![OpenCode 界面](screenshots/app-opencode-zh.png) |

</details>

## 功能特性

| 功能 | 说明 |
| --- | --- |
| 额度监控 | 按 Agent 显示实际报告的额度窗口（5 小时、每周，以及提供时的每月窗口）、剩余百分比、重置时间和上次检查时间。Antigravity 显示 **Gemini Models** 与 **Claude and GPT models** 两个模型组。 |
| 精确会话恢复 | 继续指令发往保存的会话／对话 ID，不会发给“最新会话”。 |
| 只恢复明确故障 | 结构化额度上限、限流和临时连接/服务故障；用户取消和未知错误不会触发。 |
| 诚实的状态 | `已排队`、`已接受`、`投递不确定`、`会话已继续` 分开报告；`已排队`仅表示 Codex CLI 接受，Antigravity 的`已接受`仅表示本机 language server 收到请求，都不证明一轮已运行或完成。 |
| 睡眠唤醒 | 唤醒后重新计算截止时间；错过多个窗口也只尝试一次。 |
| 持久化声明 | 提交前先落库，崩溃或超时不会盲目重发。 |
| 自动纳管 | 运行中和因额度中断的会话自动加入监控；完成的会话在宽限期后自动移出。Antigravity 默认开启自动监控，但恢复发送仍需主动开启。 |
| Codex 窗口启动 | 仅 Codex 提供可选功能：没有待恢复任务时，在下一个五小时窗口发送一次正常请求。默认关闭。 |
| 五种语言 | English · 简体中文 · 繁體中文 · 日本語 · 한국어。 |
| 签名更新 | 每日检查签名清单，校验 SHA-256 后原地更新并支持回滚；可选 Stable / Beta 通道。 |
| 本地隐私 | 状态保存在本地 SQLite，无遥测。应用每天最多检查一次签名更新清单，可在设置中关闭。 |
| 待发送消息 | 可为任意已知会话在本地预先编写消息；支持搜索会话列表或手动输入会话 ID，额度恢复后投递到该确切会话。Antigravity 仅支持文字；Codex 和 OpenCode 还支持图片。 |
| CLI | `usage`、`sessions`、`status`、`doctor`、`watch`、`check`、`add`、`enable`、`interval` 和授权命令，以及 Codex／Antigravity 的 `auto-watch`，支持 JSON 和退出码；用 `--agent` 选择 OpenCode 或 Antigravity。 |

## 下载安装

从 [Releases](https://github.com/yuan-xin-9997/auto-resume-agent/releases/latest) 下载对应系统和处理器的压缩包。原生包自带 Python；**你使用的 Agent 需要单独安装并登录**。

实测基线：Codex CLI `0.163.0`；OpenCode `1.19.3`（v1 HTTP API）与 `2.2.5`（2.x 桌面 `/api`，实验性）；Google Antigravity 桌面应用 `2.43.0`（Windows 11 x64）。macOS arm64 的 Antigravity `2.38.0` 仅做过只读检查。其他版本请先运行 `doctor`；Codex app-server 接口属实验性，旧版本可能缺少所需方法。接口方法或响应字段缺失时，`doctor` 会报告 `compatible`、失败检查项及 `automatic_sending: blocked`，不会提交继续指令。

| 系统 | 包名 | 安装方式 |
| --- | --- | --- |
| Windows 10 1809+ / 11 x64 | [`AutoResumeAgent-windows-x64.zip`](https://github.com/yuan-xin-9997/auto-resume-agent/releases/latest/download/AutoResumeAgent-windows-x64.zip) | 完整解压，运行 `Install.cmd`，之后使用桌面／开始菜单快捷方式。 |
| Ubuntu 24.04 / 26.04 x64 | [`AutoResumeAgent-linux-x64.tar.gz`](https://github.com/yuan-xin-9997/auto-resume-agent/releases/latest/download/AutoResumeAgent-linux-x64.tar.gz) | 解压，运行 `sh install.sh`，从应用菜单打开。 |
| macOS 27 Apple Silicon | [`AutoResumeAgent-macos-arm64.tar.gz`](https://github.com/yuan-xin-9997/auto-resume-agent/releases/latest/download/AutoResumeAgent-macos-arm64.tar.gz) | 解压，运行 `sh install.sh`，打开 `~/Applications/AutoResumeAgent.app`。 |
| macOS 27 Intel | [`AutoResumeAgent-macos-x64.tar.gz`](https://github.com/yuan-xin-9997/auto-resume-agent/releases/download/v1.0.0/AutoResumeAgent-macos-x64.tar.gz) | 同上，Intel 版本。最新版本暂无 Intel 构建，此链接指向 1.0.0。 |

> **已有 macOS 安装升级到 1.3.0：** 包内 1.3.0 的 `install.sh` 会用 `ditto` 合并到已有的 `~/Applications/AutoResumeAgent.app`，可能残留 1.2.2 旧文件并导致严格 `codesign` 校验失败；安装到不存在的目标不受影响。请先退出旧应用、保留停止状态的备份，**安装前把已有应用包移到别处**，再从已校验的压缩包运行 `sh install.sh`，打开前验证 `codesign --verify --deep --strict ~/Applications/AutoResumeAgent.app`。如果已经合并到旧应用包，不要启动或继续把该合并包当作已安装的新版本：将它移走作为混合回滚包，再从已校验的解压目录安装干净副本。详见[实际测试记录](docs/TESTING.md)和 [v1.3.0 发布说明](https://github.com/yuan-xin-9997/auto-resume-agent/releases/tag/v1.3.0)。这是 1.3.0 安装脚本的已知限制；已发布压缩包未改动。

1.3.0 新增 Google Antigravity 桌面应用支持，并提供 Windows x64、Linux x64 和 macOS arm64 安装包。Intel macOS 仍停留在 1.0.0，不属于 1.3.0。

校验值：[`SHA256SUMS.txt`](https://github.com/yuan-xin-9997/auto-resume-agent/releases/latest/download/SHA256SUMS.txt)。

安装包未使用商业证书签名，也未公证；macOS 包仅带 PyInstaller 的 ad-hoc 签名。如系统提示，请按系统正常流程确认；安装脚本不会修改系统安全设置。macOS 命令行安装在 `~/.local/bin`，必要时加入 `PATH`。

解压前校验 SHA-256：

```powershell
Get-FileHash .\AutoResumeAgent-v1.3.0-windows-x64.zip -Algorithm SHA256
```

```sh
sha256sum AutoResumeAgent-v1.3.0-linux-x64.tar.gz
shasum -a 256 AutoResumeAgent-v1.3.0-macos-arm64.tar.gz
```

压缩包旁的 `.sha256` 文件包含期望值。实测版本和证据级别见[兼容性矩阵](docs/COMPATIBILITY.md)，验证详情见[实际测试记录](docs/TESTING.md)。

## 价格与授权

| | 免费 | Pro 授权 |
| --- | --- | --- |
| 额度与会话监控 | ✓ | ✓ |
| 活动记录和 `doctor` | ✓ | ✓ |
| 自动恢复 | 14 天试用 | ✓ |
| Codex 窗口启动 | 14 天试用 | ✓ |
| 排队任务重试 | 14 天试用 | ✓ |
| 离线激活 | — | ✓ |
| 更新 | — | 1 年 |
| 每份授权可绑定电脑 | — | 2 台 |
| 支持 | 社区 | 优先邮件 |

**$9.99 USD 一次买断**，不是订阅。14 天试用结束后，监控仍然免费；自动恢复需要激活授权。

授权绑定机器码，使用内置公钥离线验证，不需要账号、在线激活或遥测。

**[购买授权](https://autoresume.yuan-xin.top/)**

## 激活

1. 打开 Auto Resume Agent。
2. 进入 **设置 → 授权**。
3. 复制其中的机器码（例如 `ABCD-EFGH-IJKL-MNOP`）。
4. 购买后，把机器码粘贴到确认页或安全领取链接，获得 `ARA-...` 激活码。
5. 把激活码粘贴回 **设置 → 授权**，点击 **激活**。

命令行：

```sh
auto-resume-agent license
auto-resume-agent activate "ARA-..."
auto-resume-agent deactivate
```

激活码在本机离线验证，只有在领取激活码时才需要网络。已经签发的离线码无法远程失效；退款和吊销只会阻止后续领取和换机。

## 常见问题

**支持哪些 Agent？**
Codex CLI / Codex Desktop（实测 `0.163.0`）、OpenCode 1.19.x / 2.x，以及 Google Antigravity 桌面应用（不是 Prism；恢复发送默认关闭，需明确开启；待发送消息仅支持文字）。Claude Code、Gemini CLI、仅云端 Codex 会话暂未实现。

**“已排队”是什么意思？**
表示 Codex CLI 已接受继续消息，但不能证明原会话已经执行。请保持原会话打开。排队超过 10 分钟会变成 **需要处理**，可以在应用中确认后重试。

**程序会把我的对话上传吗？**
不会。会话元数据在本机读取。对 Antigravity，程序的集成请求只发往本机回环地址上的 language server，并在每次请求时读取 CSRF 值，不保存、不记录日志、不显示。领取授权时只把机器码（8 字节哈希 + 校验码）和订单信息发送到商店。每日更新检查只发送当前版本和平台，可在设置中关闭。软件没有遥测。

**激活需要联网吗？**
不需要。激活码由内置公钥离线验证；网络只用于领取激活码。

**一份授权可以用几台电脑？**
默认一个订单覆盖 2 台电脑。每台电脑用自己的机器码领取一个码。激活码不能转移到另一台电脑；更换电脑请联系支持。

**试用结束后还能用吗？**
额度卡片、会话列表、活动记录和 `doctor` 仍然可用；自动恢复、Codex 窗口启动和排队任务重试需要授权。

**支持哪些支付方式？**
Creem 作为 Merchant of Record 负责银行卡、本地支付、税费、发票和退款。具体方式取决于国家，在结账页显示。

**退款政策是什么？**
购买后 14 天内联系支持，附上订单号和问题描述。见[退款政策](https://autoresume.yuan-xin.top/refund)。

**安装包签名了吗？**
应用安装包未使用商业证书签名，也未公证；macOS 包仅带 PyInstaller 的 ad-hoc 签名。更新清单使用独立的 ECDSA P-256 签名，安装前会校验压缩包的 SHA-256。完整性和来源仍以 Releases 页面和校验值为准。

**自动更新是如何工作的？**
已安装的用户级副本每天最多检查一次签名清单。点击**下载并安装**后会校验清单签名与压缩包 SHA-256，原地替换安装目录并保留上一版本用于回滚。便携版和源码运行不会修改自身，只显示下载链接。可在**设置 → 更新**中选择 **Stable** / **Beta** 或关闭检查。

## 支持

- 商店与授权：<https://autoresume.yuan-xin.top/>
- 邮箱：<support@yuan-xin.top>
- 问题和建议：[GitHub Issues](https://github.com/yuan-xin-9997/auto-resume-agent/issues)

报告问题时请提供版本、系统/架构、Agent 及版本、执行的命令或界面，以及完整错误。不要附带私人对话内容。

## 许可证

Auto Resume Agent 为专有商业软件，见[许可条款](LICENSE)。打包的第三方组件保留各自许可证，见[第三方声明](THIRD_PARTY_NOTICES.md)。
