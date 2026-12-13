🌐 **Language:** **English** | [中文 (简体)](https://github.com/omnivoxlab/OmniVoxLab/blob/main/README_ZH.md) | [Русский](https://github.com/omnivoxlab/OmniVoxLab/blob/main/README_RU.md)

# 🎙️ OmniVox Lab

**Native C++ AI Localization & Voiceover Studio for Skyrim LE / SE / AE** *(and upcoming mod-friendly RPGs)*

![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0078D6?style=flat-square)
![Engine](https://img.shields.io/badge/Core-C%2B%2B%20Win32%20%2B%20Local%20AI-4A154B?style=flat-square)
![Languages](https://img.shields.io/badge/UI%20Languages-9%20Languages%20(EN%2FZH%2FJA%2FRU%2B)-2EA44F?style=flat-square)
![Status](https://img.shields.io/badge/Status-Public%20Beta%20Coming%20Soon-orange?style=flat-square)

---

### What is OmniVox Lab?

**OmniVox Lab** is an all-in-one desktop localization and AI dubbing studio built from the ground up in native **C++ Win32** paired with a local AI backend. No Creation Kit, no messy Python dependency hell, and no juggling five separate tools — extract, translate, cast voices, review takes, and pack ready-to-play game mods in a single workflow.

> 🚧 **First Public Beta Build Coming Soon!**
> Click **⭐ Star** in the top-right corner to follow updates and get notified when the first beta build drops in [Releases](https://github.com/omnivoxlab/OmniVoxLab/releases).

---

### 📸 Screenshots

*(Click any screenshot to view full resolution)*

<table>
  <tr>
    <td width="50%" align="center">
      <img src="https://github.com/user-attachments/assets/cb7b7799-4000-4445-9ef1-9db61af6ce89" alt="Main Studio Window" /><br/>
      <b>Main Studio Window (9 UI Languages + MO2 Auto-Detect)</b>
    </td>
    <td width="50%" align="center">
      <img src="https://github.com/user-attachments/assets/40a84659-19d4-4ea9-b329-bcf23d3f4481" alt="Local AI Model Manager" /><br/>
      <b>One-Click Local AI Model Manager (F5-TTS / XTTS v2 / Fish S2 Pro / LLM)</b>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="https://github.com/user-attachments/assets/e0571e20-a575-4c5b-9b84-32a5d4b5122e" alt="MO2 Modlist Scanner" /><br/>
      <b>MO2 Modlist Localization &amp; Voice Scanner</b>
    </td>
    <td width="50%" align="center">
      <img src="https://github.com/user-attachments/assets/7f1e7211-b41c-4ed5-ae4c-d69b392831d3" alt="Character Voice Director Studio" /><br/>
      <b>Character Voice Director Studio (10-Take Stack, Timing QA, Hotkeys)</b>
    </td>
  </tr>
</table>

<details>
<summary><b>📸 More Screenshots — Story &amp; Quest Editor + Full DBVO 2.0 Suite (Click to expand)</b></summary>

<br/>

<table>
  <tr>
    <td width="50%" align="center">
      <img src="https://github.com/user-attachments/assets/5dfdd886-1687-483f-8c39-5cf5384ed486" alt="Story, Quest & Dialogue Editor" /><br/>
      <b>Story, Quest &amp; Dialogue Editor (AI Gender Neutralization + Direct .ESP Patch)</b>
    </td>
    <td width="50%" align="center">
      <img src="https://github.com/user-attachments/assets/b28c4fc4-2e78-414f-ae20-7db0b585d4df" alt="Dragonborn Voice Over Studio" /><br/>
      <b>Dragonborn Voice Over Studio (DBVO 2.0 Native xxHash64)</b>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="https://github.com/user-attachments/assets/8f83aa16-0d2a-487e-b569-339c883c158f" alt="MO2 Modlist Voice Editor" /><br/>
      <b>MO2 Modlist Voice Editor (Batch DBVO Patching Across All Plugins)</b>
    </td>
    <td width="50%" align="center">
      <img src="https://github.com/user-attachments/assets/817d026b-0efc-41d3-9889-1bca95c3edac" alt="Dragonborn Factory DBVO 2.0" /><br/>
      <b>Dragonborn Factory — Build Full DBVO 2.0 Voice Pack (7,708 AE + DLC Lines)</b>
    </td>
  </tr>
</table>

</details>

---

### ✨ Key Features

#### 🔧 Native Binary Engine (No Creation Kit Required)
- **Archives & Plugins:** Native reading and atomic patching (`.tmp` + `.bak` safety) for **BSA** (v104 Zlib / v105 LZ4), **ESP / ESM / ESL**, and `.STRINGS` / `.ILSTRINGS` / `.DLSTRINGS`.
- **Scripts & UI:** Built-in Big-Endian **Papyrus `.pex`** string localizer + **SkyUI (UTF-16 LE)** and **MCM / SKSE JSON** localization.
- **Audio Pipeline:** High-quality Catmull-Rom resampling (44.1 kHz mono) and direct **`.FUZ` + `.LIP`** generation.

#### 🧠 Context-Aware LLM Translation
- **Local & Cloud LLMs:** Supports built-in `llama-server`, **LM Studio**, **OpenAI**, **Gemini**, **Claude**, and OpenAI-compatible endpoints.
- **Zero Line Shifts:** Anti-shift batch tags (`[A4]`) with automatic binary batch splitting on malformed responses.
- **Quest & Story Editor:** Tree-based dialogue/quest editor with **AI Gender Neutralization** and instant `.ESP` patching.

#### 🎬 AI Voiceover & Director's Desk
- **One-Click Local Model Manager:** Isolated Python virtual environments (`venv`) and GUI model downloads for **F5-TTS**, **Coqui XTTS v2**, **Fish Audio S2 Pro**, **Fish Audio Cloud API**, and **faster-whisper**.
- **Director's Desk (`StudioWindow`):** 10-take stack per line, QA flags, timing delta warnings, speech speed control, and built-in microphone recording.
- **Smart Voice Casting:** Automatic vanilla voice reference picker (4–7s for F5-TTS, 8–14s for Fish S2 Pro / XTTS v2), BSA clip stitching, and voice casting for **silent mods**.

#### 📦 Full Modding Ecosystem
- **Mod Organizer 2 (MO2):** Automatic MO2 detection and full modlist localization scanner.
- **Complete DBVO 1 / 2 Suite:** Native `xxHash64` Dragonborn Voice Over creator, translator, editor, and modlist batcher.
- **Full Skyrim AE Dubbing:** Direct-to-FUZ batch dubbing studio with priority ordering for major NPCs.
- **9 UI Languages:** Clean native interface in English, Chinese (中文), Japanese (日本語), Russian (Русский), and more.

---

### 🗺️ Roadmap

OmniVox Lab is designed to grow into a universal localization & AI dubbing studio for games with open modding ecosystems:

- [ ] **v1.0** — **The Elder Scrolls V: Skyrim** (LE / SE / AE) *(Public Beta coming soon)*
- [ ] **v1.01** — **Fallout 4**
- [ ] **v1.02** — **Fallout: New Vegas**
- [ ] **Future Updates** — **The Witcher 3** (REDkit), **Cyberpunk 2077** (REDmod), and other mod-friendly RPGs

---

### 💻 System Requirements

- **OS:** Windows 10 / 11 (64-bit)
- **For Local AI (TTS / LLM):** NVIDIA GPU with CUDA support recommended (8+ GB VRAM for F5-TTS / XTTS v2; 24 GB VRAM for local Fish S2 Pro)
- **For Cloud API Mode:** Any modern Windows PC (no heavy GPU required)

---

### 🐛 Beta Testing & Feedback

Want to test upcoming builds, suggest features, or report bugs?
- **Bug Reports & Suggestions:** Open a ticket in [GitHub Issues](https://github.com/omnivoxlab/OmniVoxLab/issues)
- **Contact:** `omnivoxlab@proton.me`

---

### ℹ️ About & Legal

- **Clean Modding Approach:** OmniVox Lab strictly reads and outputs standard community mod/plugin formats. It never cracks, patches, or modifies game executables.
- **Repository Purpose:** OmniVox Lab is closed-source commercial software in active development. This repository serves as the official hub for documentation, beta/release downloads, and issue tracking.
