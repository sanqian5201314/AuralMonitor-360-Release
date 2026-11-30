# 第三方开源框架与公开数据声明 (Third-Party Notices)

本文件明确界定 **AuralMonitor 360** 项目中“自研业务代码”与“第三方框架/公开数据”的边界。

## 一、自研核心业务源码

以下文件位于 `Source/` 目录，为本项目独立设计与编写的业务逻辑代码（总计约 4,700 行 C++17）：
- `Source/BinauralEngine.h`, `Source/BinauralEngine.cpp`
- `Source/PluginProcessor.h`, `Source/PluginProcessor.cpp`
- `Source/PluginEditor.h`, `Source/PluginEditor.cpp`
- `Source/StandaloneAutoAudio.cpp`（Windows 独立版自动声卡桥接）
- `Source/BuiltinBRIR.h`, `Source/BuiltinBRIR.cpp`（BinaryData 资源加载封装）
- `platform/mac/StandaloneAutoAudio_Mac.cpp`（macOS 独立版预留代码）
- `test/feature_check.cpp`, `test/processor_probe.cpp`

## 二、使用的第三方框架与 SDK（未纳入本仓库源码）

1. **JUCE 8 Framework**（含内置 VST3 SDK）
   - 来源：https://github.com/juce-framework/JUCE
   - 协议：AGPLv3 / JUCE 8 Commercial & Starter Licence（https://juce.com/legal/juce-8-licence/）
   - 说明：作为跨平台音频插件与 GUI 底层框架，编译时从外部目录引入，不提交进本业务仓库。
2. **Steinberg ASIO SDK**（可选，仅 Windows Standalone 使用）
   - 来源：Steinberg Media Technologies GmbH
   - 协议：Steinberg 专有 SDK 许可
   - 说明：仅用于 Windows 独立版低延迟 ASIO 驱动对接，不提交进本仓库。

## 三、引用的公开声学/校准数据

1. **AutoEQ / Oratory1990 / Harman 通用耳机 EQ 参数**
   - 来源：https://github.com/jaakkopasanen/AutoEq （MIT License）
   - 说明：用于 `PluginEditor.cpp` 及 `test/autoeq_presets.json` 中的通用耳机频响 EQ 预设（Harman 2018 目标，非个体化 HpTF 校准）。
2. **TU Berlin MO-BRIR 公开学术脉冲数据（FABIAN 假人头）**
   - 说明：当前作为内置演示与默认监听的公开学术 BRIR 脉冲数据嵌入 `Source/BuiltinBRIR.cpp`。如需对外商业分发或实现个体化声学还原，请替换为自录或明确商业授权的 BRIR 脉冲文件。

## 四、内置 7.1.4 全景声解码运行时（独立外部子进程）

为方便普通用户**安装后即可直接播放 QQ 音乐 7.1.4 杜比全景声、免去手动下载和配置解码器的繁琐步骤**，当前安装包在 `decoder/` 目录下随附了以下第三方开源解码运行时。`Auralis 360.exe` 仅通过系统命名管道以**独立外部子进程**方式调用该运行时，不将其静态或动态链接进闭源主程序本体；其版权与开源协议仍归原作者及对应开源社区所有，均不适用本软件的闭源 `LICENSE`：

1. **Omniphony（`orender.dll` / `harletty_dolby_bridge.dll` 等空间音频解码渲染核心）**
   - 官方 GitHub 仓库：https://github.com/mgth/Omniphony
   - 官方预编译下载：https://github.com/mgth/Omniphony/releases
   - 说明：负责将 E-AC-3 JOC 杜比全景声码流实时解码为 7.1.4（12 声道）PCM 音频。
2. **mpv-omniphony（`mpv.exe` 播放器前端，基于 `mgth/mpv` 分支构建）**
   - 打包构建仓库：https://github.com/mgth/mpv-omniphony
   - 源码分支仓库：https://github.com/mgth/mpv
   - 协议：GPLv2+ / GPLv3（完整源码与构建脚本均可从上述 GitHub 仓库获取）
3. **FFmpeg（`avcodec-63.dll`、`avformat-63.dll`、`avutil-61.dll` 等随 `mpv-omniphony` 附带库）**
   - 官方网站与源码：https://ffmpeg.org/
   - 协议：LGPL / GPL（随 `mpv-omniphony` 构建包一并分发）
