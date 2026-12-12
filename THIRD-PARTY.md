# Lomo 0.2.13 使用的第三方组件

Lomo 在播放时动态加载 libmpv、FFmpeg 等共享库，导出视频时单独启动随应用提供的 FFmpeg 命令行程序。Lomo 自有程序保留版权，第三方组件各自适用原许可。用户可以下载并使用本页发布的播放器。

[下载第三方源码、构建配置和许可](https://github.com/Hhekla/Lomo/releases/download/v0.2.13/Lomo-0.2.13-Third-Party-Sources.tar.gz) · [查看本版发布记录](https://github.com/Hhekla/Lomo/releases/tag/v0.2.13)

## 播放用共享库

Lomo uses libraries from the [FFmpeg project](https://ffmpeg.org/) under the [GNU LGPL v2.1 or later](https://www.gnu.org/licenses/old-licenses/lgpl-2.1.html). FFmpeg is copyright the FFmpeg developers. The corresponding source, build settings and license text are available in the source archive linked above. This build disables GPL and nonfree components.

- libmpv 来自 [178meorg/mpv](https://github.com/178meorg/mpv/tree/5004f7948b8c74792f823e24bd992d32b2fdf996)，内核版本为 v0.42.0-dev-g5004f7948，构建选项为 `-Dgpl=false`。v0.42.3 是[上游 macOS 构建包](https://github.com/178meorg/libmpv-macos-build/releases/tag/v0.42.3)的标签。
- 使用 LGPL 版本的 libmpv、FFmpeg 8.1.2、libplacebo 7.387.0、libbluray 1.5.0、libudfread 1.2.0、FriBidi 1.0.16 和 uchardet 0.0.8。uchardet 按多重许可中的 LGPL 选项分发。
- 其他组件包括 libass 0.17.5、FreeType 2.13.3、HarfBuzz 14.2.1、Little CMS 2.19、dav1d 1.5.1、zimg 3.0.6、Lua 5.2.4、libarchive 3.8.2、libxml2 2.15.3 和 zlib 1.3.1。Lua 编入 libmpv。libplacebo 使用 glad 和 fast_float。
- Portions of this software are copyright © 2024 The FreeType Project (www.freetype.org). All rights reserved.
- This software is based in part on the work of the Independent JPEG Group.

在访达中右键点按 Lomo，选择“显示包内容”。`Contents/Resources/Notices` 中包含许可文本和版权声明，`Contents/Frameworks` 中包含共享库。

## 视频导出程序

Lomo 将 `Contents/Helpers/ffmpeg` 作为独立进程运行。导出程序使用未经源码修改的 [FFmpeg 8.1.2](https://ffmpeg.org/)，依照 [GNU LGPL 2.1 或更新版本](https://www.gnu.org/licenses/old-licenses/lgpl-2.1.html) 分发，版权归 FFmpeg 开发者所有。该程序将 FFmpeg 自身的库静态链接到独立可执行文件中。它使用 Apple 系统提供的 VideoToolbox 编码 H.264，使用 FFmpeg 原生编码器处理 AAC 音频。构建时禁用了网络、设备、GPL、非自由组件及需要第 3 版许可证的组件，仅保留本地文件和管道协议。

播放库和导出程序共用本页所列源码包中的 `archives/ffmpeg-8.1.2.tar.xz`。构建参数分别见 `ffmpeg-configure.txt` 和 `ffmpeg-export-configure.txt`。应用内的 `Contents/Resources/Notices` 同时提供导出程序构建参数、`ffmpeg-COPYING.LGPLv2.1`、`ffmpeg-LICENSE.md` 和相关版权声明。

The standalone FFmpeg 8.1.2 executable used for video export is distributed under the GNU LGPL version 2.1 or later. Its corresponding source and build instructions are included in the linked source package. The export executable runs separately from the Lomo player.

## 替换单独的程序和动态库

用户可以为自己使用而修改本程序，并为调试这些修改进行逆向工程。用户可以自行构建和替换兼容的 LGPL 动态库或独立的 FFmpeg 导出程序。请在应用副本中保留原架构、ABI、安装名和库文件之间的软链接。macOS 在替换后可能要求对替换的程序或动态库以及应用副本重新签名。第三方库按其许可提供，不附带担保。

You may modify the application for your own use and reverse engineer it for debugging such modifications. You may replace the LGPL libraries and the separate FFmpeg executable with compatible modified versions. No term governing Lomo limits the rights granted under the applicable third-party licenses.
