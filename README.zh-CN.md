<h1 align="center">Tokki · Codex 自动续跑</h1>

<p align="center">额度恢复后，自动回到原会话，让 Codex 接着干。</p>

<p align="center"><a href="README.md">English</a> · <strong>简体中文</strong></p>

<p align="center"><a href="https://github.com/MossAndMaurice/Tokki/releases/tag/macos%2Fv1.14.0.2"><strong>下载 macOS 版</strong></a> · <a href="https://github.com/MossAndMaurice/Tokki/releases/tag/windows%2Fv1.14.0.12"><strong>下载 Windows 版</strong></a> · <a href="CHANGELOG.md">版本说明</a></p>

![字牌固定在实心底板上：妈耶，又停了？！Tokki 帮我看着，我睡觉去了！](assets/tokki-hero-3d-zh-CN-v4.png)

睡前给 Codex 布置了任务，想着跑一晚上，早上起来收成果。

早上一看，它早就没额度了。后半夜什么也没干。

**Tokki，让 Codex 自动续跑。** 它在 Mac 状态栏里运行，盯住选中的会话。额度恢复后，检查原任务的状态，再回到那个会话发一句「继续」。这句话可以在设置里改。

活都交出去了，总不能还得隔一会儿回来看它停没停。

## 具体能干什么

- Codex 自动续跑：额度恢复、会话检查通过后，回到受监控的原会话继续任务。
- 在状态栏查看剩余额度和重置时间。
- 记住哪些受监控的会话中断了，逐个检查、尝试恢复。
- 除了额度耗尽，也处理部分 Codex 已放弃重试的连接故障，以及模型满载错误。
- 发送前核对原任务。任务还在跑、有草稿或待处理输入，就不发。
- 检查原会话是否真的启动了新任务。发送结果不明，就不会自动再发一遍。

没额度的时候还是得等，Tokki 绕不过使用限制。

## 看看 Tokki 怎么用

以下为 macOS 界面，全部使用虚构演示数据，不包含真实账号或会话。

| 多会话运行 | 会话监控 | 唤醒成功 |
| :---: | :---: | :---: |
| ![Tokki 主界面：六个活动演示会话与唤醒记录](assets/tokki-overview-zh.png) | ![六条虚构 Codex 会话均开启监控](assets/tokki-sessions-zh.png) | ![示例唤醒记录：发送消息与任务启动分别确认](assets/tokki-activity-zh.png) |

## 安装

**Apple Silicon（M 系列）Mac · macOS 13 及以上**

需要 Codex 桌面应用，以及已安装、已登录的 Codex CLI。Windows 版有单独的安装包，见下文。目前没有 Linux 版。

1. 打开 [最新 macOS Release](https://github.com/MossAndMaurice/Tokki/releases/tag/macos%2Fv1.14.0.2)，从 **Assets** 下载 `Tokki-macOS-….dmg`。
2. 打开 DMG，运行 **`Install.command`** 安装或升级。
3. 从状态栏打开 Tokki，给需要自动恢复的会话开启监控。

使用时保持 Tokki、Codex 运行，Mac 也要保持唤醒。设置里可以开启登录时启动。

从 macOS 1.12.8.1 起，发现新版后可在设置中点击**开始更新**，按钮直接显示下载百分比。关闭界面后，只要 Tokki 后台仍在运行，下载就会继续；校验通过后自动安装并重启，保留设置和恢复记录。无法安全退出或安装失败时停止，可稍后重试。低于 macOS 1.12.8.1 的版本，请先运行一次 `Install.command` 升级。

macOS 1.13.0.0 在设置中增加**语言**选项：**跟随系统、简体中文、English**。成功检查后每 24 小时在后台检查更新，检查记录跨重启保存。状态栏、设置按钮和新版本入口通过红点提示；查看更新区域后清除外层未读红点，已保存的唤醒消息保持原文。

macOS 1.14.0.1 减少后台磁盘写入，尤其是 Codex 额度或会话状态持续读取失败时。原有自动恢复检查和发送规则保持不变。

macOS 1.14.0.0 新增 API Key 与经配置核验的自定义 Responses 接入识别。API 会话可对指定的终结性连接和加密校验错误尝试恢复，最多三次，依次等待 5、15、30 秒；发送结果未知不重发。真实网关恢复仍待目标环境实测。

**当前安装包使用 ad-hoc 签名，尚未经过 Apple 公证，macOS 可能阻止打开。** 安装前请看对应版本的说明。

### Windows

Windows 1.14.0.12 支持新版 Codex 的原会话自动唤醒。完全退出 Codex 后，每次从 Tokki 托盘选择「启动 Codex 并启用自动唤醒」。

Windows 1.14.0.5 支持识别 API Key 与经配置核验的自定义 Responses 接入。指定的终结性 API 连接和加密校验错误使用最多三次的有限恢复链；真实网关恢复仍待目标环境实测。

从 [Windows Release](https://github.com/MossAndMaurice/Tokki/releases/tag/windows%2Fv1.14.0.12) 下载 `Tokki-Windows-1.14.0.12.exe`，运行安装程序并选择安装目录，然后从系统托盘打开 Tokki。若旧版仍在运行，先从托盘退出 Tokki，再点击安装器中的“重试”。在设置中点击“开始更新”会下载并校验安装包，再尝试静默升级。本版可在核验完整旧版程序后，修复快捷方式和卸载登记同时缺失导致的升级失败；无法核验的目录仍拒绝覆盖。在主页面快速三击 Tokki Logo 后，设置中才显示“诊断与本地数据”，可查看近期本地日志并打开日志文件夹。若 Codex 桌面会话提供经核验的运行中快照但不接受外部输入，Tokki 会将其标为“只读活动”，不会据此自动唤醒。首轮验证目标为 Windows 11 x64。Windows 上自然中断后的自动恢复尚未完成端到端实测；用于无人值守任务前请阅读版本说明。

<details>
<summary>使用前还需要知道的事</summary>

Tokki 的设置和恢复记录保存在本机，不改写 Codex 的配置、数据库或会话日志。额度查询和消息提交仍通过 Codex 完成。

自动恢复需要明确的中断证据，并重新核对额度、原会话和原任务。暂时没有输出不会触发恢复。每条恢复计划只允许一次发送尝试，发送前先记到本机；结果不明时不自动重发。

退出 Tokki 后计时停止。它不会唤醒睡眠中的 Mac，也不会启动已关闭的 Codex。重新打开或系统醒来后会再检查。Codex 更新可能影响兼容性。

目前在两条原桌面会话中确认了自然额度恢复成功，尚未完成所有账户切换、睡眠、重启和自然网络故障的完整验证。重复定时问题仍未解决。各版本的验证情况和限制见 Release 说明。

</details>

## 有问题？

[提个 Issue](https://github.com/MossAndMaurice/Tokki/issues)，带上 Tokki、macOS、Codex 的版本，以及具体发生了什么。截图和日志记得删掉凭证、私人会话内容。

这个仓库放安装包和版本说明，不公开应用源码。

## 隐私

**我们不收集、也不上传用户数据。** 会话、代码、凭证、额度信息和本地操作记录不会发送给我们。Tokki 的设置和恢复记录保存在设备上，不做使用统计或遥测。

额度查询和唤醒消息仍通过 Codex 完成，Codex 自身的网络行为和隐私条款继续适用。配置更新仓库后，Tokki 会向 GitHub 查询公开版本，并在请求中携带 Tokki 版本号；请求不包含会话、代码、凭证或恢复记录。

## 版权与使用

**© 2026 Tokki。保留所有权利。**

Tokki 是专有软件，以编译后的安装包形式分发。允许下载、安装和使用官方发布的版本。除适用法律及第三方组件许可证另有规定外，其余权利保留。在这里提供下载，不代表授予 Tokki 源码的开源许可。

<sub>Tokki 是独立项目，与 OpenAI 无隶属关系，也未获其背书。</sub>
