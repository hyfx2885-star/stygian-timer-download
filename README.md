# 幽境危战开局计时工具

当前版本作者为 **肆年（lythyfx）**。稳定版 v1.1.0 提供两种安装方式，两份压缩包使用同一套程序。

[下载 Windows 64 位便携版](https://github.com/lythyfx/stygian-timer-download/releases/latest/download/stygian-timer-windows-x64.zip) · [下载 Python 源码包](https://github.com/lythyfx/stygian-timer-download/releases/latest/download/stygian-timer-2a1f151.zip) · [发行说明与校验值](https://github.com/lythyfx/stygian-timer-download/releases/latest)

便携版自带 Python 3.14.10 和依赖。完整解压到可写目录，保留 `runtime` 文件夹。Windows N 版本可能需要媒体功能包。源码包需要 64 位 Python，首次安装步骤见包内 README。

双击 `Start.cmd`，在进入幽境加载画面前按一次 **F10**。看到“智能托管模式: 开启”后即可开始。再次按 F10 会关闭托管。游戏在前台时可单独按 **Tab** 手动介入一轮。

## 工作方式

默认使用 **7 个负载进程，每块 32 MiB**。普通重开在加载画面出现时介入。识别超时后的 4 秒内再次遇到加载画面，会等赛前倒数确认后再介入。识别到 E 白框或开局计时器时释放负载。

本版分段检查停止信号，过滤转场残留的旧秒数，标记采样中断并记录 `02:00 → 01:59` 的首次显示间隔。窗口帧流恢复时间只反映收到画面的节奏。支持前台和被遮挡的游戏窗口，最小化可能停帧。Tab 仅在游戏前台接受单次触发。

## 使用前请读

这是玩家制作的非官方工具。它会主动产生内存复制负载，可能影响游戏运行节奏、降低帧率或增加设备发热。开局表现因设备和场地而异，无法保证消除跳秒或保障账号安全。请遵守所在服务器的用户协议和适用赛事规则。无法确认符合规则时，请勿使用。[国服用户协议](https://fastcdn.mihoyo.com/static-resource-v2/2026/11/06/af30530fba8d0e718fec7630aacccfc6_5312280646659390797.pdf#page=20)

启动会预热最多 2 秒。智能托管和 Tab 手动触发的每轮负载上限为 10 秒。F8 会持续施加负载，直到再次按 F8、按 F12 或退出。按 **F12** 停载并关闭托管，在工具窗口按 **Ctrl+C** 退出。

常规识别在内存中处理，计时记录写入本机 `timer-stable.log`。按 **F9** 会在本地保存计时器和 E 键识别区域的拼图。分享前请检查截图和日志中的个人信息。

## 来源与反馈

工具基于 alice9716 分享的脚本开发。数字模板 `timer-seconds.png` 裁自游戏画面。便携包随附的第三方组件保留各自的许可说明，使用或再分发前请核对适用条件。[上游脚本](https://gist.github.com/alice9716/6e169463c5276d3be6797a468b988238) · [作者视频](https://www.bilibili.com/video/BV1ZxUfBJEE7/) · [问题反馈](https://github.com/lythyfx/stygian-timer-download/issues)
