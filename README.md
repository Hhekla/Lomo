# Lomo

一款为 Mac 设计的本地影音播放器。可以给喜欢的片段起名，等下次打开同一集，直接跳回那一秒。

## [下载 Lomo 0.2.11 · macOS · 17.1 MB](https://github.com/Hhekla/Lomo/releases/download/v0.2.11/Lomo-0.2.11-macOS-arm64.zip)

**适用于 Apple 芯片 Mac，需 macOS 14 或更高版本。** 当前版本不支持 Intel Mac。

1. 点击上方下载链接，解压后把 **Lomo.app** 拖到“应用程序”文件夹。
2. 打开 Lomo，把影片拖进窗口，或按 **⌘O** 选择文件。

播放组件已内置，无需安装 FFmpeg、Python 或其他播放器。只需下载上面的一个 ZIP。GitHub 的 **Code → Download ZIP** 只包含说明文档。

> **首次打开**　本版采用本地签名，尚未通过 Apple 公证。如果 macOS 提示无法验证开发者，请先确认下载来源。确认信任后，可在“系统设置 → 隐私与安全性”中找到 Lomo，点按“仍要打开”。如果系统提示文件损坏或含恶意软件，请停止打开。[Apple 安全说明](https://support.apple.com/zh-cn/102445)

## 常用操作

| 想做什么 | 怎么操作 |
| --- | --- |
| 暂停、前进或后退 | 空格暂停或继续，左右方向键每次跳转 5 秒 |
| 给片段做记号 | 按 P 快速打点，按 ⇧P 命名，按 H 查看列表 |
| 找回之前的标记 | 打开原路径的同一文件，点击进度条上的金色细线 |
| 调整字幕 | 按 L 选择主副字幕、调整字号和位置。右键画面可调主字幕同步 |
| 让字幕提前或延后 | 按 `,` 提前 0.1 秒，按 `.` 延后 0.1 秒，按 `/` 复位 |
| 截图 | 按 K 保存到文件，按 ⇧K 复制到剪贴板。相机菜单可选带字幕截图 |
| 重复播放一段 | 用 `[` 和 `]` 标出起点和终点，按 B 开关循环 |

支持 MP4、MKV、MOV、MPG、WebM、MP3、FLAC 等常见格式，可加载 SRT、ASS 等外挂字幕。实际兼容性取决于文件中的编码和文件完整性。本版不含 AI 语音转写。

## 下载与许可

[发布记录](https://github.com/Hhekla/Lomo/releases/tag/v0.2.11) · [SHA-256 校验值](https://github.com/Hhekla/Lomo/releases/download/v0.2.11/SHA256SUMS.txt) · [第三方许可](THIRD-PARTY.md) · [第三方源码和构建资料](https://github.com/Hhekla/Lomo/releases/download/v0.2.11/Lomo-0.2.11-Third-Party-Sources.tar.gz)

本仓库用于分发应用和使用说明。Lomo 自有源码未公开。播放器使用 [FFmpeg](https://ffmpeg.org/) 和 libmpv 等第三方库，相关许可与源码随本版发布。
