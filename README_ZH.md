🌐 **语言 / Language:** [English](https://github.com/omnivoxlab/OmniVoxLab/blob/main/README.md) | **中文 (简体)** | [Русский](https://github.com/omnivoxlab/OmniVoxLab/blob/main/README_RU.md)

# 🎙️ OmniVox Lab

**原生 C++ 游戏本地化与 AI 配音工作室 — 专为《上古卷轴5：天际》(LE / SE / AE) 及开放 Mod 生态的 RPG 打造**

![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0078D6?style=flat-square)
![Engine](https://img.shields.io/badge/Core-C%2B%2B%20Win32%20%2B%20Local%20AI-4A154B?style=flat-square)
![Languages](https://img.shields.io/badge/UI%20Languages-9%20Languages%20(EN%2FZH%2FJA%2FRU%2B)-2EA44F?style=flat-square)
![Status](https://img.shields.io/badge/Status-Public%20Beta%20Coming%20Soon-orange?style=flat-square)

---

### 什么是 OmniVox Lab？

**OmniVox Lab** 是一款基于原生 **C++ Win32** 与本地 AI 后端构建的一站式游戏汉化与 AI 配音桌面工作室。无需安装 Creation Kit，无需手动折腾复杂的 Python 依赖环境，也不必在五六个工具之间来回切换——从文本提取、上下文翻译、角色配音选角、多轨试听质检，到直接打包成可游玩的成品 Mod，全流程在一个软件内完成。

> 🚧 **首个公开测试版（Public Beta）即将发布！**
> 点击右上角 **⭐ Star** 关注仓库，测试版上传至 [Releases](https://github.com/omnivoxlab/OmniVoxLab/releases) 时即可第一时间获取通知。

---

### 📸 界面截图

*（点击任意截图即可查看大图）*

<table>
  <tr>
    <td width="50%" align="center">
      <a href="https://github.com/omnivoxlab/OmniVoxLab/blob/main/zh/2.PNG"><img src="https://github.com/omnivoxlab/OmniVoxLab/blob/main/zh/2.PNG?raw=true" alt="主界面" /></a><br/>
      <b>主工作台（9 国语言界面 + MO2 自动识别）</b>
    </td>
    <td width="50%" align="center">
      <a href="https://github.com/omnivoxlab/OmniVoxLab/blob/main/zh/1.PNG"><img src="https://github.com/omnivoxlab/OmniVoxLab/blob/main/zh/1.PNG?raw=true" alt="本地模型管理器" /></a><br/>
      <b>一键本地 AI 模型管理器（F5-TTS / XTTS v2 / Fish S2 Pro / LLM）</b>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <a href="https://github.com/omnivoxlab/OmniVoxLab/blob/main/zh/3.PNG"><img src="https://github.com/omnivoxlab/OmniVoxLab/blob/main/zh/3.PNG?raw=true" alt="MO2 整合包扫描器" /></a><br/>
      <b>MO2 整合包汉化与语音扫描器</b>
    </td>
    <td width="50%" align="center">
      <a href="https://github.com/omnivoxlab/OmniVoxLab/blob/main/zh/5.PNG"><img src="https://github.com/omnivoxlab/OmniVoxLab/blob/main/zh/5.PNG?raw=true" alt="角色配音导演控制台" /></a><br/>
      <b>角色配音导演控制台（10 轨备选堆栈、时长质检、快捷键）</b>
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <a href="https://github.com/omnivoxlab/OmniVoxLab/blob/main/zh/9.PNG"><img src="https://github.com/omnivoxlab/OmniVoxLab/blob/main/zh/9.PNG?raw=true" alt="天际 AE 全语音配音工作室" /></a><br/>
      <b>《上古卷轴5：天际 AE》原版全语音中文配音工作室（Direct-to-FUZ，主要 NPC 优先处理）</b>
    </td>
  </tr>
</table>

<details>
<summary><b>📸 更多截图 — 剧情任务编辑器与完整 DBVO 2.0 套件（点击展开）</b></summary>

<br/>

<table>
  <tr>
    <td width="50%" align="center">
      <a href="https://github.com/omnivoxlab/OmniVoxLab/blob/main/zh/4.PNG"><img src="https://github.com/omnivoxlab/OmniVoxLab/blob/main/zh/4.PNG?raw=true" alt="剧情与任务编辑器" /></a><br/>
      <b>剧情、任务与对话编辑器（AI 性别中立化润色 + 一键回写 .ESP）</b>
    </td>
    <td width="50%" align="center">
      <a href="https://github.com/omnivoxlab/OmniVoxLab/blob/main/zh/6.PNG"><img src="https://github.com/omnivoxlab/OmniVoxLab/blob/main/zh/6.PNG?raw=true" alt="DBVO 龙裔配音工作室" /></a><br/>
      <b>Dragonborn Voice Over 工作室（DBVO 2.0 原生 xxHash64）</b>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <a href="https://github.com/omnivoxlab/OmniVoxLab/blob/main/zh/7.PNG"><img src="https://github.com/omnivoxlab/OmniVoxLab/blob/main/zh/7.PNG?raw=true" alt="MO2 整合包语音编辑器" /></a><br/>
      <b>MO2 整合包语音编辑器（跨插件批量 DBVO 补丁）</b>
    </td>
    <td width="50%" align="center">
      <a href="https://github.com/omnivoxlab/OmniVoxLab/blob/main/zh/8.PNG"><img src="https://github.com/omnivoxlab/OmniVoxLab/blob/main/zh/8.PNG?raw=true" alt="DBVO 2.0 语音包工厂" /></a><br/>
      <b>Dragonborn Factory — 构建完整 DBVO 2.0 语音包（AE + DLC 共 7,708 句）</b>
    </td>
  </tr>
</table>

</details>

---

### ✨ 核心功能

#### 🔧 原生二进制解析与写入引擎（无需 Creation Kit）
- **归档与插件：** 原生读写并原子化写入（`.tmp` + `.bak` 自动备份保护）**BSA** (v104 Zlib / v105 LZ4)、**ESP / ESM / ESL** 以及 `.STRINGS` / `.ILSTRINGS` / `.DLSTRINGS`。
- **脚本与界面：** 内置大端序 **Papyrus `.pex`** 脚本字符串汉化器，支持 **SkyUI (UTF-16 LE)** 与 **MCM / SKSE JSON** 本地化。
- **音频管线：** 高品质 Catmull-Rom 重采样（44.1 kHz 单声道），直接生成游戏原生 **`.FUZ` + `.LIP`** 口型同步语音文件。

#### 🧠 具备上下文感知的 LLM 翻译
- **本地与云端大模型：** 支持内置 `llama-server`、**LM Studio**、**OpenAI**、**Gemini**、**Claude** 以及各类 **OpenAI 兼容接口**。
- **彻底告别串行错位：** 采用防错位批次标签（`[A4]`）与异常响应自动二分拆批机制，保障大批量翻译稳定对齐。
- **剧情与任务编辑器：** 树状任务/对话编辑器，支持 **AI 性别中立化润色** 与一键回写 `.ESP`。

#### 🎬 AI 配音与导演控制台
- **一键本地模型管理器：** 图形化管理独立 Python 虚拟环境（`venv`）与模型下载，支持 **F5-TTS**、**Coqui XTTS v2**、**Fish Audio S2 Pro**、**Fish Audio 云端 API** 以及 **faster-whisper**。
- **导演控制台（StudioWindow）：** 每句台词支持 10 轨备选堆栈、质检返工标记、音频时长偏差预警、语速调节及内置麦克风录音。
- **智能语音选角：** 自动匹配原版语音参考片段（F5-TTS 匹配 4–7 秒，Fish S2 Pro / XTTS v2 匹配 8–14 秒）、BSA 音频拼接，支持为**无声 Mod** 批量配音。

#### 📦 完整 Mod 生态支持
- **Mod Organizer 2 (MO2)：** 自动识别 MO2 目录，内置整包未汉化 Mod 扫描器。
- **完整 DBVO 1 / 2 龙裔配音套件：** 原生 `xxHash64` 哈希支持，覆盖 DBVO 语音包创建、翻译、编辑与整合包批处理。
- **天际周年纪念版（AE）全语音配音工作室：** Direct-to-FUZ 批量配音流水线，优先处理主要 NPC。
- **9 国语言原生界面：** 完整支持简体中文、English、日本語、Русский 等 9 种界面语言。

---

### 🗺️ 开发路线图（Roadmap）

OmniVox Lab 的长期目标是成为面向所有开放 Mod 生态游戏的通用本地化与 AI 配音工作室：

- [ ] **v1.0** — **《上古卷轴5：天际》**（LE / SE / AE）*(公开测试版即将上线)*
- [ ] **v1.01** — **《辐射4》（Fallout 4）**
- [ ] **v1.02** — **《辐射：新维加斯》（Fallout: New Vegas）**
- [ ] **后续规划** — **《巫师3：狂猎》**（REDkit）、**《赛博朋克2077》**（REDmod）以及更多支持官方 Mod 工具的 RPG

---

### 💻 系统要求

- **操作系统：** Windows 10 / 11（64 位）
- **本地 AI 模式（TTS / LLM）：** 推荐支持 CUDA 的 NVIDIA 显卡（F5-TTS / XTTS v2 建议 8GB+ 显存；本地运行 Fish S2 Pro 需 24GB 显存）
- **云端 API 模式：** 任意现代 Windows 电脑均可流畅运行（无高显存要求）

---

### 🐛 参与测试与反馈

欢迎参与即将到来的测试、提出功能建议或提交 Bug：
- **问题反馈与建议：** 请在 [GitHub Issues](https://github.com/omnivoxlab/OmniVoxLab/issues) 提交工单
- **联系邮箱：** `omnivoxlab@proton.me`

---

### ℹ️ 说明与合规声明

- **纯净 Mod 原则：** OmniVox Lab 仅读取并输出社区标准 Mod/插件格式，绝不破解、修补或修改游戏主程序（EXE）。
- **仓库用途：** OmniVox Lab 为正在积极开发中的闭源商业软件，本仓库用于发布官方版本、文档说明与问题追踪。
