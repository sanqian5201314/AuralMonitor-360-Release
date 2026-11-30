# 聆境 · Auralis (Auralis 360) v1.1

**聆境 · Auralis (Auralis 360)**（原 AuralMonitor 360）是一款面向 Windows 平台的专业多声道（**5.1 / 7.1.4 / 9.1.6**）BRIR 双耳空间音频监听软件，提供 **Standalone 独立桌面版** 与 **VST3 插件** 两种形态，让你用普通监听耳机精准还原实体多声道混音室的声场与声像定位。

> 📥 **最新版安装包下载**：请点击页面右侧 **[Releases](../../releases)** 下载最新 Windows 安装程序或便携压缩包。  
> ✨ **v1.1 重磅更新**：
> - **Apple Music（Windows 版）免虚拟声卡直通**：新增 `AMPLibraryAgent.exe` 与 Windows Spatial Audio（`ISpatialAudioClient` 7.1.4 静态床 + 动态 3D 对象）实时截流，普通无损与杜比全景声均可零虚拟声卡直通 Auralis 360；
> - **静态内置 VC++ 运行库（`/MT`）**：`Auralis 360.exe`、`VST3` 与安装程序彻底去除 `vcruntime140.dll` / `msvcp140.dll` 外部依赖，任何干净 Windows 电脑双击开箱即用；
> - **内置全流媒体免驱直通 + 7.1.4 全景声解码运行时**：无需安装任何第三方虚拟声卡或解码器，装完即可直接听 QQ 音乐 7.1.4、Apple Music 杜比全景声与各大流媒体平台。  
> 📖 **离线文档**：[点击查看 / 下载完整使用说明书 (HTML)](docs/使用说明书.html) · [PDF 版](docs/AuralMonitor360_使用说明书.pdf)

---

## 界面预览

| 主监听界面（听音室视图） | 实时频谱与监听 EQ / 耳机补偿 |
| :---: | :---: |
| ![主界面](screenshots/ui_main_cn.png) | ![EQ界面](screenshots/ui_eq_final.png) |

---

## 核心特性

- **真多声道 BRIR 双耳卷积引擎**：支持 5.1 / 7.1.4（12 声道）/ 9.1.6（16 声道）声道顺序映射与逐路能量归一化。
- **开箱即用 + 拖拽换房间**：内置默认听音室 BRIR 脉冲；支持直接把自定义多声道 `.wav` BRIR 文件拖入界面实时切换。
- **录音棚级监听控制**：去混响（Dereverb）、多段监听 EQ 与实时频谱、常见监听耳机频响补偿预设、ITU-R BS.775 声压补偿 Bypass 下混、Dim 衰减、A/B 对比槽、单路 Mute/Solo、粉噪校准与迷你模式。
- **独立版智能音频桥接**：内置 WASAPI Loopback 跨设备直通桥接（无锁环形缓冲 + 自动重采样，解决输入输出采样率冲突）与专业实体 ASIO 直出。

---

## 快速上手

> ✨ **开箱即用说明**：`v1.0` 安装包已在 `decoder/` 目录中**内置**了第三方开源 7.1.4 解码运行时（[Omniphony](https://github.com/mgth/Omniphony) + [mpv-omniphony](https://github.com/mgth/mpv-omniphony)），以便大家装完就能直接听歌；**无需再自行安装 VB-Cable、VB-Matrix 或任何第三方解码器**。

### 🎧 模式 0（推荐）：QQ 音乐 / Apple Music / 全平台流媒体免驱直通（零虚拟声卡）

#### 1. 下载与安装
- 前往本仓库右侧 **[Releases](https://github.com/sanqian5201314/Auralis-360/releases)** 下载最新版本：
  - **一键安装包（Setup.exe，推荐）**：装完即用，已静态内置 VC++ 运行库，裸机零依赖；
  - 或 **绿色便携版（Portable.zip）**：解压直接运行 `Auralis 360.exe`。
- **适用范围**：QQ 音乐（7.1.4 杜比全景声 / 臻品 / SQ）、Apple Music（Windows 版无损 / 杜比全景声）、网易云音乐、酷狗、B 站、PotPlayer、MPC-BE 等桌面影音客户端。

#### 2. 配置与播放步骤
1. **启动 Auralis 360**：
   - 在干净电脑上首次启动会自动设为 **`全流媒体免驱直通 (QQ全景声7.1.4 + 臻品/网易云/B站/全平台)`**，并将物理输出指向你的默认耳机/声卡（如 `耳机 (Realtek(R) Audio)`）。
   - 若电脑以前装过 VB-Matrix / VB-Cable，请在 Auralis 360 音频设置中手动确认：**输入源** = `全流媒体免驱直通`，**物理输出** = 你的实体耳机/声卡。
   - **重要**：物理耳机输出口上的 Windows 空间音效（如 Windows Sonic）请保持**关闭**，避免二次双耳渲染。
2. **打开播放器直接听**：
   - 保持 Auralis 360 运行，再打开（或重开一次）**QQ 音乐**、**Apple Music**、**网易云**或**B 站**（后台每 2 秒自动注入零驱动采集 Hook）。
   - **QQ 音乐**：音频输出保持系统默认（建议关闭 QQ 音乐自带环绕/均衡器），选一首 **杜比全景声 / 臻品全景声** 播放，1～2 秒内 12 路电平表即会跳动。
   - **Apple Music（Windows 版）**：普通无损立体声开箱即过 Auralis 360；播放杜比全景声时（搭配 NSp / 空间音频开启），Auralis 360 会自动截获其 `ISpatialAudioClient` 7.1.4 静态床 + 动态 3D 对象并实时混入 12 声道直通渲染（注：Apple Music 播杜比全景声时客户端内置音量条会被其自身旁路，请直接用键盘/系统音量或 Auralis 360 音量旋钮调节；播普通无损时内置音量条正常）。
   - 不同平台和音质之间切换时会自动无缝接管，无需手动改设置。

### 模式 A：DAW 插件模式（无需虚拟声卡）
在 Cubase / Nuendo / Reaper / Pro Tools / Studio One 等宿主中，直接将 **Auralis 360 (`VST3/Auralis 360.vst3`)** 加载到 7.1.4 或 9.1.6 监听总线轨即可使用。

### 模式 B：打游戏（5.1 / 7.1）与全局接管系统声音（虚拟声卡桥接，零反作弊风险）
> 🛡️ **为什么游戏不走免驱直通？** 免驱直通使用用户态 DLL 截流，为保护账号安全，白名单**严格屏蔽所有游戏与反作弊进程**。打游戏请使用下方的虚拟声卡桥接，**零 DLL 注入，绝对不触发反作弊**。

1. 前往官网自行下载安装虚拟声卡（二选一）：
   - **VB-Cable（免费轻量，适合日常）**：https://vb-audio.com/Cable/
   - **VB-Audio Matrix（推荐，支持 5.1 / 7.1 / 7.1.4 / 9.1.6 无损多声道）**：https://vb-audio.com/Matrix/
2. 打开 **Auralis 360** 独立版，在音频设置中选择：
   - **输入源**：刚装好的虚拟声卡（如 `CABLE Input` 或 `VBMatrix In 1`）
   - **物理输出**：你的实体耳机或专业声卡（支持实体 ASIO 或 Windows Audio）
3. 将 Windows 系统默认播放设备切到对应的虚拟声卡（需要多声道游戏音效时，可在 Windows 声音设置里将虚拟声卡扬声器布局设为 5.1 / 7.1），即可安全接管所有游戏与系统声音。

---

## 🎧 Windows 版 Apple Music 杜比全景声进阶说明（搭配 Final Spatial Audio / NSp）

Windows 版 Apple Music 只有在检测到空间音频管线（Dolby Atmos / NSp）就绪时才会下发杜比全景声流。现在你有**两种接入方式**：

### 方式一（推荐 · 免虚拟声卡直通）
- 安装 Windows 版 **Apple Music**（设置 → 播放 → 杜比全景声设为 **始终打开**）与 **Final Spatial Audio (NSp)**（https://github.com/BestGreed/NativeSpatialPipe）；
- **无需安装 VB-Audio Matrix / VB-Cable**：Auralis 360 输入源选 **`全流媒体免驱直通`**、输出选你的 **`实体耳机`**，重启一次 Apple Music 播放全景声曲目即可直接看到 12 路电平表跳动。

### 方式二（传统虚拟声卡桥接，适合需要 9.1.6 或同时打游戏）
```text
Apple Music (Dolby Atmos) → Final Spatial Audio (NSp 7.1.4 / 9.1.6) → 虚拟声卡 (VB-Audio Matrix) → Auralis 360 → 实体耳机 / 专业声卡
```
1. 安装 **VB-Audio Matrix** 与 **Final Spatial Audio (NSp)**，在 NSp 中选择 **7.1.4（12ch）** 或 **9.1.6（16ch）** 并指向 `VB-Audio Matrix`；
2. 在 **Auralis 360** 中将**输入源**设为 `VBMatrix In 1`（或 `VB-Matrix VASIO`），**物理输出**设为你的实体耳机或专业声卡即可。

---

## 常见问题（FAQ）

- **打开独立版没有声音？**  
  确认 Windows 系统默认输出（或播放器输出）指向了虚拟声卡，且 AuralMonitor 360 的「物理输出」指向了你的实体耳机/声卡。
- **如何加载自己的 BRIR 听音室脉冲？**  
  直接把多声道 `.wav` BRIR 文件拖入 AuralMonitor 360 窗口松开即可实时切换。
- **问题反馈**  
  欢迎在本仓库的 **[Issues](../../issues)** 页面提交 Bug 反馈或功能建议。

---

## 许可与第三方声明
- **软件许可**：本仓库仅用于 **聆境 · Auralis (Auralis 360)** 的公开文档展示、版本发布与问题反馈，软件本体为闭源分发，详见 [LICENSE](LICENSE)。
- **内置第三方解码运行时（独立外部子进程，GPL / LGPL）**：为方便用户开箱即用，安装包内 `decoder/` 目录下随附了独立调用的第三方开源 7.1.4 解码运行时，版权与源码均归原作者及社区所有，不适用本软件闭源许可：
  - **Omniphony**：https://github.com/mgth/Omniphony （预编译发布页：https://github.com/mgth/Omniphony/releases）
  - **mpv-omniphony**：https://github.com/mgth/mpv-omniphony （源码分支：https://github.com/mgth/mpv ，GPLv2+/GPLv3）
  - **FFmpeg**：https://ffmpeg.org/ （随 `mpv-omniphony` 分发，LGPL/GPL）
- **其他第三方组件与公开数据**：本软件基于 JUCE 8 构建，并参考了 AutoEQ（MIT）耳机校准参数与 TU Berlin MO-BRIR 公开学术脉冲数据，完整声明详见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
- 教程中提及的其它第三方工具（VB-Cable、VB-Audio Matrix、Final Spatial Audio / NSp、Apple Music 等）均由其各自官方独立提供，请从各自官方渠道下载。
