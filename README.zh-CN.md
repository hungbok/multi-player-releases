# MultiPlayer

<p align="center"><img src="https://raw.githubusercontent.com/hungbok/multi-player-releases/main/assets/icon.png" width="112" alt="MultiPlayer"></p>

[下载](https://github.com/hungbok/multi-player-releases/releases/latest) · [English](README.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [繁體中文](README.zh-TW.md)

同时显示 2 到 8 个视频，并以**完全相同的帧**进行比较的 Windows 程序。适合将编码后的视频与原片对照，或找出不同版本之间哪里发生了怎样的变化。开发者：**HungBok**。

<p align="center"><img src="https://raw.githubusercontent.com/hungbok/multi-player-releases/main/assets/main-zh-Hans.png" width="820" alt="MultiPlayer 窗口"></p>

## 功能

- **绝不错位**：所有视频一次性绘制。只要有一个尚未就绪，全部都会等待，因此可能变慢，但不会彼此错开。可按**时间**或**帧号**对齐，也支持帧率不同或可变帧率（VFR）的视频。
- **拖放**：拖到视频上会替换该视频；拖到窗口边缘或两个视频之间，则会在那里新增一个位置（最多 8 个）。放在左、右、上、下哪一侧决定了排列方式，松开前会显示将要放入的位置。拖动名称可移动视频，拖动视频之间的线可调整大小。
- **三种视图**：并排；两个视频重叠并用线分割；只放大一个并用数字键切换。缩放和移动对所有视频同时生效。
- **差异**：只显示与基准视频不同的部分，可放大 1 到 32 倍，以原色或热图显示。
- **整体分析**：扫描整个视频，在时间轴上标出变化的区间，按 `N` 键即可跳转。即使是字幕中一个词那样的小变化，也能与画质下降区分开来。
- **数值**：显示每一帧的 PSNR 和 SSIM（亮度，与 FFmpeg 相同的方法）、帧类型（I/P/B）和大小、码率。
- **单独与整体**：每个视频都有自己的播放条，可以单独移到其他画面。这样对好的间隔，在用下方的**全部**播放条移动所有视频时也会保持不变。按住 `Shift` 拖动或滚动滚轮可逐帧移动，**全部对齐**可恢复。
- 支持区间循环、0.1 至 4 倍速、选择要收听的视频和音轨、将画面或单帧保存为 PNG、全屏。
- 支持 MP4、MKV、MOV、AVI、WebM、TS 等 FFmpeg 可读取的格式，以及 H.264、HEVC、AV1、VP9、ProRes 等编码。由显卡解码，显卡不支持的格式由 CPU 处理。HDR 会调整为适合普通屏幕。
- **接着上次继续**：记住打开的视频和位置、窗口的大小和位置、各视频的大小以及所有设置，下次以相同状态打开。
- 支持 5 种语言（简体中文、繁体中文、英语、日语、韩语）。

<p align="center"><img src="https://raw.githubusercontent.com/hungbok/multi-player-releases/main/assets/split-en.png" width="820" alt=""></p>

## 安装

1. 需要 64 位 Windows 10（1809）或 11。
2. 从 [Releases](https://github.com/hungbok/multi-player-releases/releases/latest) 下载并运行 `MultiPlayer-Setup-x.y.z.exe`。仅为当前用户安装，无需管理员权限。
3. 由于没有代码签名，可能会出现 SmartScreen 提示，请选择**更多信息 → 仍要运行**。请只使用本页面提供的文件。

## 更新

程序在启动时和每 4 小时检查一次新版本，并提前从本页面下载（可在设置中关闭）。点击窗口上方的**重启以更新**可立即更新，否则会在关闭程序时静默安装。下载的文件会用 SHA-256 校验。

## 快捷键

| 按键 | 作用 |
| --- | --- |
| `Space` | 播放 / 暂停 |
| `← →` | 1 帧（Shift 10 帧，Ctrl 5 秒） |
| `1 … 8, Tab` | 选择视频 |
| `Q / W / E` | 并排 / 重叠 / 单个 |
| `D` | 与基准视频的差异 |
| `A, N, Shift+N` | 分析全部、下一处差异、上一处差异 |
| `R` | 将所选视频设为基准 |
| `, .` | 仅将所选视频逐帧移动 |
| `T` | 切换按时间 / 按帧对齐 |
| `B` | 显示 / 隐藏每个视频的播放条 |
| `滚轮, Z, 0` | 缩放、原始大小、适应 |
| `[ ] \` | 区间开始、结束、取消 |
| `I` | 视频信息 |
| `Ctrl+G` | 转到时间或帧 |
| `Ctrl+S` | 保存画面 |
| `F11` | 全屏 |

## 隐私

视频只在本机处理。唯一的网络连接是检查更新，会读取 GitHub 上的一个小文件。与其他下载一样，GitHub 可以看到你的 IP 地址。设置保存在 `%APPDATA%\MultiPlayer`。

## 须知

- 多个 4K 视频会占用大量显存。显卡忙于其他任务时，在设置中关闭硬件解码或选择其他显卡可能更快。
- 尺寸不同的视频会按基准视频的尺寸进行比较。
- 不使用 Dolby Vision 信息，因此 Profile 5 视频的颜色会显示不正确。
- 所含开源软件的许可见安装文件夹中的 `THIRD-PARTY-NOTICES.txt`。
