# 聆境 · Auralis (Auralis 360) v1.0

**聆境 · Auralis (Auralis 360)**（原 AuralMonitor 360）是一款面向 Windows 平台的专业多声道（**5.1 / 7.1.4 / 9.1.6**）BRIR 双耳空间音频监听软件，提供 **Standalone 独立桌面版** 与 **VST3 插件** 两种形态，让你用普通监听耳机精准还原实体多声道混音室的声场与声像定位。

> 📥 **v1.0 安装包下载**：请点击页面右侧 **[Releases](../../releases)** 下载最新 Windows 安装程序（`Auralis_360_Trial_Setup.exe`）或便携压缩包（`Auralis_360_Trial_Portable.zip`）。  
> ✨ **v1.0 重磅更新**：内置**全流媒体免驱直通 + 7.1.4 全景声解码运行时**，无需安装任何第三方虚拟声卡或解码器，装完即可直接听 QQ 音乐 7.1.4 杜比全景声与各大流媒体平台。  
> 📖 **离线文档**：[点击查看 / 下载 PDF 完整使用说明书](docs/AuralMonitor360_使用说明书.pdf)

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

### 🎧 模式 0（推荐）：QQ 音乐 7.1.4 全景声 / 全平台流媒体免驱直通

#### 1. 下载与安装
- 前往本仓库右侧 **[Releases (v1.0)](https://github.com/sanqian5201314/AuralMonitor-360-Release/releases/tag/v1.0)** 下载：
  - **`Auralis_360_Trial_Setup.exe`**（一键安装包，推荐，装完即用）
  - 或 **`Auralis_360_Trial_Portable.zip`**（绿色免安装版，解压运行 `Auralis 360.exe`）
- **外部前置需求**：仅需电脑上装有 **QQ 音乐 Windows 桌面客户端**（播放杜比全景声/臻品全景声曲目需 QQ 音乐会员）以及一副正常出声的耳机。

#### 2. 配置与播放步骤
1. **启动 Auralis 360**：
   - 在干净电脑上首次启动会自动设为 **`全流媒体免驱直通 (QQ全景声7.1.4 + 臻品/网易云/B站/全平台)`**，并将物理输出指向你的默认耳机/声卡。
   - 若电脑以前装过 VB-Matrix / VB-Cable，请在 Auralis 360 音频设置中手动确认：**输入源** = `全流媒体免驱直通`，**物理输出** = 你的实体耳机/声卡。
2. **打开 QQ 音乐播放**：
   - 保持 Auralis 360 运行，再打开（或重开一次）QQ 音乐（后台每 2 秒自动注入零驱动采集 Hook）。
   - QQ 音乐音频输出保持**系统默认**即可（建议关闭 QQ 音乐自带环绕/均衡器，避免与双耳渲染叠加）。
   - 任选一首 **杜比全景声 / 臻品全景声** 歌曲，将音质切到全景声并播放；1～2 秒内软件上的 12 路电平表会开始跳动，耳机即可听到 7.1.4 双耳空间音频。
   - 切回普通立体声 / 臻品母带 / SQ 或网易云、B 站客户端时会自动无缝切换，无需改设置。

### 模式 A：DAW 插件模式（无需虚拟声卡）
在 Cubase / Nuendo / Reaper / Pro Tools / Studio One 等宿主中，直接将 **Auralis 360 (`VST3/Auralis 360.vst3`)** 加载到 7.1.4 或 9.1.6 监听总线轨即可使用。

### 模式 B：独立版接管系统/游戏声音（可选，需自行安装虚拟声卡）
1. 前往官网自行下载安装虚拟声卡（二选一）：
   - **VB-Cable（免费轻量，适合日常）**：https://vb-audio.com/Cable/
   - **VB-Audio Matrix（推荐，支持 12 / 16 通道无损全景声）**：https://vb-audio.com/Matrix/
2. 打开 **Auralis 360** 独立版，在弹窗中选择：
   - **输入源**：刚装好的虚拟声卡（如 `CABLE Input` 或 `VBMatrix In 1`）
   - **物理输出**：你的实体耳机或专业声卡（支持实体 ASIO 或 Windows Audio）
3. 将 Windows 系统播放设备切到对应的虚拟声卡，即可直接从耳机出声。

---

## 🎧 Windows 版 Apple Music 跑通杜比全景声教程（搭配 Final Spatial Audio / NSp）

Windows 版 Apple Music 只有在检测到系统默认音频端点支持 **空间音频（Dolby Atmos）** 时，才会真正输出多声道全景声。通过搭配第三方软件 **Final Spatial Audio（简称 NSp / NativeSpatialPipe）**，即可在 Windows 上完整跑通 **7.1.4 / 9.1.6 无损杜比全景声 → AuralMonitor 360 双耳渲染**。

### 完整信号链路
```text
Apple Music (Dolby Atmos)
   ↓
Final Spatial Audio (NSp 实时解码 7.1.4 / 9.1.6)
   ↓
虚拟声卡 (VB-Audio Matrix 12ch / 16ch)
   ↓
AuralMonitor 360 (BRIR 听音室双耳卷积 + 耳机补偿)
   ↓
实体耳机 / 专业声卡 (ASIO / Windows Audio)
```

### 详细步骤

1. **开启 Apple Music 杜比全景声**
   - 在 Microsoft Store 安装 Windows 版 **Apple Music**；
   - 进入 `设置 → 播放`，将 **杜比全景声（Dolby Atmos）** 设为 **始终打开（Always On）**。
2. **安装多通道虚拟声卡**
   - 前往官网自行下载并安装 **VB-Audio Matrix**（https://vb-audio.com/Matrix/），用于承接 12 声道（7.1.4）或 16 声道（9.1.6）无损音频流。
3. **安装并配置 Final Spatial Audio (NSp)**
   - 前往官方仓库自行下载并安装 **Final Spatial Audio (NSp / NativeSpatialPipe)**：https://github.com/BestGreed/NativeSpatialPipe
   - 在 NSp 配置向导中选择输出布局为 **7.1.4（12 声道）** 或 **9.1.6（16 声道）**；
   - 将 NSp 的多声道输出目标指向 **VB-Audio Matrix** 虚拟输入通道；
   - 在 Windows 声音设置中，将默认播放设备设为 NSp 接管的系统空间音频端点，并确认系统「空间音效」已开启。
4. **打开 AuralMonitor 360 接入渲染**
   - 启动 **AuralMonitor 360** 独立版；
   - 在「音频输入与耳机直通设置」弹窗中：
     - **输入源**选 `VBMatrix In 1`（跨设备桥接模式）或 `VB-Matrix VASIO-64A / VASIO-128`（ASIO 矩阵模式）；
     - **物理输出**选你的实体耳机或专业声卡（请勿选成虚拟声卡，避免回环）；
   - 在主界面确认声道格式与 NSp 一致（**7.1.4** 或 **9.1.6**）。
5. **验证效果**
   - 在 Apple Music 播放任意带有 **杜比全景声** 标识的歌曲；
   - 观察 AuralMonitor 360 的听音室视图：当 **12 路或 16 路扬声器电平表同步独立跳动** 时，即表示已成功跑通真多声道杜比全景声监听！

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
