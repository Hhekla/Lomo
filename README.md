# Lomo

一款适用于 Mac 和 Windows 的本地影音播放器。给喜欢的片段起个名字，下次打开同一集，直接跳回那一秒。也可以选两个记忆点，把中间的视频导出成 MP4。

## 下载 Lomo 0.2.14

| 系统 | 下载应用 | 文件校验 |
| --- | --- | --- |
| Apple 芯片 Mac，macOS 14 或更高版本 | [下载 Mac 版 · 21.0 MB](https://github.com/Hhekla/Lomo/releases/download/v0.2.14/Lomo-0.2.14-macOS-arm64.zip) | [Mac SHA-256](https://github.com/Hhekla/Lomo/releases/download/v0.2.14/SHA256SUMS.txt) |
| Windows 10 / 11，Intel 或 AMD 64 位处理器 | [下载 Windows x64 预览版 2 · 23.4 MB](https://github.com/Hhekla/Lomo/releases/download/v0.2.14/Lomo-0.2.14-Windows-x64-preview.2.zip) | [Windows SHA-256](https://github.com/Hhekla/Lomo/releases/download/v0.2.14/Lomo-0.2.14-Windows-x64-preview.2-SHA256SUMS.txt) |

只需下载对应系统的一个 ZIP。播放和导出组件都已内置，无需另装 FFmpeg、Python 或其他播放器。GitHub 的 **Code → Download ZIP** 只包含仓库文档。Mac 版不支持 Intel Mac。Windows 版已在 Windows 11 x64 真机测试。

下载前可查看 [Lomo 软件用户协议](LICENSE.txt) 和 [第三方许可](THIRD-PARTY.md)。除协议、适用法律或第三方许可证另有规定外，未经权利人书面授权，不得自行或借助 AI 通过逆向工程等方式提取、复制、复用 Lomo 专有代码，也不得擅自分发修改版。你仍可为自己使用而修改本程序，并为调试这些修改进行逆向工程。

## 第一次使用

### Windows

1. 右键点下载的 ZIP，选择“全部解压”，再打开解压后的文件夹。
2. 双击 **Lomo.exe**，保留同目录的 **Engine** 和 **Resources** 文件夹。
3. 阅读并确认协议后，拖入影片或按 **Ctrl+O** 选择文件。右键画面，选择“关于 Lomo 与用户协议”可重读协议。按 **F5** 可查看和自定义快捷键。

**从旧版升级**　先退出 Lomo，把新版完整解压到一个新文件夹。若使用桌面快捷方式，请确认它指向新版的 `Lomo.exe`。同一账户下的快捷键、记忆点和进度可以继续使用。

> **预览版说明**　Windows 版尚未做发行商数字签名。请从本仓库下载，并用上表中的 SHA-256 校验 ZIP。若文件校验不一致，请停止运行。完整使用说明在压缩包的 `使用说明.txt` 中。

### macOS

1. 解压 ZIP，将 **Lomo.app** 拖到“应用程序”文件夹。
2. 阅读并确认协议后，拖入影片或按 **⌘O** 选择文件。可以随时在 **Lomo → 关于 Lomo** 或 **Lomo → 软件用户协议** 中重读协议。

> **首次打开**　本版采用本地签名，尚未通过 Apple 公证。如果 macOS 提示无法验证开发者，请先确认下载来源。确认信任后，可在“系统设置 → 隐私与安全性”中找到 Lomo，点按“仍要打开”。如果系统提示文件损坏或含恶意软件，请停止打开。[Apple 安全说明](https://support.apple.com/zh-cn/102445)

两端首次启动都需要先阅读协议。勾选后点“同意并继续”，也可选择“不同意并退出”。同意记录只保存在本机当前账户，协议未变时无需重复确认。升级前请先退出旧版。原路径的影片可继续使用同一系统、同一账户下的记忆点。两端的记忆点和进度不会自动同步。

## 把两个记忆点之间的视频存成 MP4

播放到片段的起点和终点时各按一次 **P**，然后按 **Shift+E** 导出。已有记忆点也能直接用。默认导出时间轴上最后两个记忆点之间的内容。

- **更换区间**　按 **H**，在列表下方选择起点、终点，点“导出片段”。可以跨过中间的记忆点。右键画面也可以从“记忆点”菜单导出。
- **找到文件**　导出在后台进行，可在记忆点列表查看进度或取消。完成后可在文件资源管理器或访达中定位成片。Windows 保存在“视频 → Lomo”，Mac 保存在“影片 → Lomo”（`~/Movies/Lomo/`）。文件名含记忆点名称和时间，同名时自动编号。
- **画面和声音**　原视频保持不变。片段重新编码为 H.264 视频和 AAC 音频，保留当前选中的内置音轨。关闭音轨或原片无音轨时导出无声视频。界面、调色和独立字幕不会写入片段，原片已压入的字幕会保留。切点受帧率和编码影响，部分可播放的编码可能暂不支持导出。

## 常用操作

| 想做什么 | 怎么操作 |
| --- | --- |
| 暂停、前进或后退 | 空格暂停或继续，左右方向键每次跳转 5 秒 |
| 给片段做记号 | 按 P 快速打点，按 Shift+P 命名，按 H 查看列表 |
| 找回之前的标记 | 打开原路径的同一文件，点击进度条上的金色细线 |
| 调整字幕 | 按 L 选择主副字幕、调整字号和位置。右键画面可调主字幕同步 |
| 让字幕提前或延后 | 按 `,` 提前 0.1 秒，按 `.` 延后 0.1 秒，按 `/` 复位 |
| 截图 | 按 K 保存到文件，按 Shift+K 复制到剪贴板。相机菜单可选带字幕截图 |
| 重复播放一段 | 用 `[` 和 `]` 标出起点和终点，按 B 开关循环 |

支持 MP4、MKV、MOV、MPG、WebM、MP3、FLAC 等常见格式，可加载 SRT、ASS 等外挂字幕。实际兼容性取决于文件中的编码和文件完整性。本版不含 AI 语音转写。

## 下载与许可

[发布记录](https://github.com/Hhekla/Lomo/releases/tag/v0.2.14) · [用户协议](LICENSE.txt) · [第三方许可](THIRD-PARTY.md) · [Mac 第三方源码和构建资料](https://github.com/Hhekla/Lomo/releases/download/v0.2.14/Lomo-0.2.14-Third-Party-Sources.tar.gz) · [Windows 第三方源码和构建资料](https://github.com/Hhekla/Lomo/releases/download/v0.2.14/Lomo-0.2.14-Windows-x64-Third-Party-Sources.tar.gz)

本仓库用于分发应用、使用说明和许可文件。Lomo 自有源码未公开。播放器使用 [FFmpeg](https://ffmpeg.org/) 和 libmpv 等第三方库，相关许可与源码随本版发布。
