# 幽境危战开局计时工具

当前版本作者为 **肆年（lythyfx）**。

[下载 Windows 64 位便携版](https://github.com/lythyfx/stygian-timer-download/releases/latest/download/stygian-timer-windows-x64.zip) · [下载 Python 源码包](https://github.com/lythyfx/stygian-timer-download/releases/latest/download/stygian-timer-2a1f151.zip)

工具读取游戏窗口，在加载和开局时主动产生内存复制负载，并测量画面上 `02:00 → 01:59` 的显示间隔。便携版自带 Python。请先阅读下列说明，再完整解压并双击 `Start.cmd`。在进入幽境加载画面前按一次 **F10** 开启托管。源码包的安装步骤见包内 README。

## 使用前请读

**游戏规则与账号。** 这是玩家制作的非官方工具。外部负载可能影响游戏运行节奏。国服用户协议对第三方程序、改变操作环境及以不正当方式取得优势作了规定。无法确认用途符合所在服务器或赛事规则时，请勿使用。目前没有针对本工具的官方许可或账号安全保证，实际效果也因设备和画面设置而异。[《米哈游原神游戏使用许可及服务协议》](https://fastcdn.mihoyo.com/static-resource-v2/2026/11/06/af30530fba8d0e718fec7630aacccfc6_5312280646659390797.pdf#page=20)

**负载与退出。** 启动程序后会立即预热。预热和 **F8** 强制常开都可能持续占用 CPU 和内存带宽，引起降帧或发热。10 秒超时保护只适用于智能托管或 **Tab** 手动触发的一轮负载。要停止负载并关闭托管，按 **F12**。要完全退出，在工具控制台按 **Ctrl+C**。

**截图与隐私。** 常规窗口识别在内存中处理，计时事件写入本地 `timer-events.log`。只有按下 **F9** 才会把整个显示器保存为本地 `debug_*.png`，其中可能包含游戏 UID、通知或其他窗口。分享截图或日志前，请先检查并遮挡个人信息。

## 来源与反馈

内存负载逻辑基于 alice9716 分享的脚本。便携包随附的第三方组件保留各自许可说明。[上游脚本](https://gist.github.com/alice9716/6e169463c5276d3be6797a468b988238) · [问题反馈](https://github.com/lythyfx/stygian-timer-download/issues)
