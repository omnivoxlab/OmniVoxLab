🌐 **Язык / Language:** [English](https://github.com/omnivoxlab/OmniVoxLab/blob/main/README.md) | [中文 (简体)](https://github.com/omnivoxlab/OmniVoxLab/blob/main/README_ZH.md) | **Русский**

# 🎙️ OmniVox Lab

**Нативная C++ студия локализации и AI-озвучки для Skyrim LE / SE / AE** *(и других RPG с открытым моддингом)*

![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0078D6?style=flat-square)
![Engine](https://img.shields.io/badge/Core-C%2B%2B%20Win32%20%2B%20Local%20AI-4A154B?style=flat-square)
![Languages](https://img.shields.io/badge/UI%20Languages-9%20Languages%20(EN%2FZH%2FJA%2FRU%2B)-2EA44F?style=flat-square)
![Status](https://img.shields.io/badge/Status-Public%20Beta%20Coming%20Soon-orange?style=flat-square)

---

### Что такое OmniVox Lab?

**OmniVox Lab** — это комплексная настольная студия перевода и AI-озвучки модов, написанная на нативном **C++ Win32** в связке с локальным AI-сервером. Без Creation Kit, без ручной борьбы с зависимостями Python и без жонглирования пятью разными программами — извлечение текста, контекстный перевод, кастинг голосов, режиссёрский отбор дублей и сборка готового мода работают в едином окне.

> 🚧 **Первая публичная бета-версия выйдет совсем скоро!**
> Нажмите **⭐ Star** в правом верхнем углу, чтобы следить за обновлениями и не пропустить релиз во вкладке [Releases](https://github.com/omnivoxlab/OmniVoxLab/releases).

---

### 📸 Скриншоты

*(Нажмите на любой скриншот, чтобы открыть в полном размере)*

<table>
  <tr>
    <td width="50%" align="center">
      <a href="https://github.com/omnivoxlab/OmniVoxLab/blob/main/ru/2.PNG"><img src="https://github.com/omnivoxlab/OmniVoxLab/blob/main/ru/2.PNG?raw=true" alt="Главное окно" /></a><br/>
      <b>Главное окно студии (9 языков интерфейса + автопоиск MO2)</b>
    </td>
    <td width="50%" align="center">
      <a href="https://github.com/omnivoxlab/OmniVoxLab/blob/main/ru/1.PNG"><img src="https://github.com/omnivoxlab/OmniVoxLab/blob/main/ru/1.PNG?raw=true" alt="Менеджер моделей" /></a><br/>
      <b>Менеджер локальных AI-моделей в один клик (F5-TTS / XTTS v2 / Fish S2 Pro / LLM)</b>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <a href="https://github.com/omnivoxlab/OmniVoxLab/blob/main/ru/3.PNG"><img src="https://github.com/omnivoxlab/OmniVoxLab/blob/main/ru/3.PNG?raw=true" alt="Сканер MO2" /></a><br/>
      <b>Сканер локализации и голосов сборки MO2</b>
    </td>
    <td width="50%" align="center">
      <a href="https://github.com/omnivoxlab/OmniVoxLab/blob/main/ru/5.PNG"><img src="https://github.com/omnivoxlab/OmniVoxLab/blob/main/ru/5.PNG?raw=true" alt="Режиссёрский пульт" /></a><br/>
      <b>Режиссёрский пульт NPC (стек 10 дублей, контроль таймингов, горячие клавиши)</b>
    </td>
  </tr>
</table>

<details>
<summary><b>📸 Ещё скриншоты — Редактор сюжета и полная студия DBVO 2.0 (Нажмите, чтобы раскрыть)</b></summary>

<br/>

<table>
  <tr>
    <td width="50%" align="center">
      <a href="https://github.com/omnivoxlab/OmniVoxLab/blob/main/ru/4.PNG"><img src="https://github.com/omnivoxlab/OmniVoxLab/blob/main/ru/4.PNG?raw=true" alt="Редактор квестов" /></a><br/>
      <b>Редактор сюжета, квестов и диалогов (ИИ-нейтрализация пола + прошивка .ESP)</b>
    </td>
    <td width="50%" align="center">
      <a href="https://github.com/omnivoxlab/OmniVoxLab/blob/main/ru/6.PNG"><img src="https://github.com/omnivoxlab/OmniVoxLab/blob/main/ru/6.PNG?raw=true" alt="Студия DBVO" /></a><br/>
      <b>Студия озвучки Довакина DBVO (нативный формат DBVO 2.0 xxHash64)</b>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <a href="https://github.com/omnivoxlab/OmniVoxLab/blob/main/ru/7.PNG"><img src="https://github.com/omnivoxlab/OmniVoxLab/blob/main/ru/7.PNG?raw=true" alt="Редактор голоса сборки MO2" /></a><br/>
      <b>Пакетный редактор DBVO для всей сборки MO2</b>
    </td>
    <td width="50%" align="center">
      <a href="https://github.com/omnivoxlab/OmniVoxLab/blob/main/ru/8.PNG"><img src="https://github.com/omnivoxlab/OmniVoxLab/blob/main/ru/8.PNG?raw=true" alt="Фабрика DBVO 2.0" /></a><br/>
      <b>Dragonborn Factory — сборка полного пака DBVO 2.0 (7 708 фраз AE + DLC)</b>
    </td>
  </tr>
</table>

</details>

---

### ✨ Ключевые возможности

#### 🔧 Нативный бинарный движок (без Creation Kit)
- **Архивы и плагины:** нативное чтение и атомарная прошивка (`.tmp` + `.bak` бэкапы) для **BSA** (v104 Zlib / v105 LZ4), **ESP / ESM / ESL**, а также `.STRINGS` / `.ILSTRINGS` / `.DLSTRINGS`.
- **Скрипты и интерфейс:** встроенный Big-Endian локализатор скриптов **Papyrus `.pex`**, поддержка **SkyUI (UTF-16 LE)** и **MCM / SKSE JSON**.
- **Аудио-пайплайн:** качественный ресемплинг Catmull-Rom (44.1 kHz mono) и прямая сборка **`.FUZ` + `.LIP`** с липсинком.

#### 🧠 Умный LLM-перевод с контекстом
- **Локальные и облачные модели:** встроенный `llama-server`, **LM Studio**, **OpenAI**, **Gemini**, **Claude** и любые OpenAI-совместимые API.
- **Защита от сдвига строк:** анти-сдвиговые теги пакетов (`[A4]`) и автоматическое бинарное деление батча при сбойных ответах модели.
- **Сюжетный редактор квестов:** древовидный редактор квестов и диалогов с **ИИ-нейтрализацией пола** и мгновенной прошивкой обратно в `.ESP`.

#### 🎬 AI-озвучка и Режиссёрский пульт
- **GUI-менеджер локальных моделей:** изолированные виртуальные окружения Python (`venv`) и скачивание моделей в пару кликов для **F5-TTS**, **Coqui XTTS v2**, **Fish Audio S2 Pro**, **Fish Audio Cloud API** и **faster-whisper**.
- **Режиссёрский пульт (`StudioWindow`):** стек до 10 дублей на каждую реплику, QA-флаги брака, контроль отклонения таймингов, темп речи и встроенная запись с микрофона.
- **Умный кастинг голосов:** автоподбор ванильных референсов (4–7 сек для F5-TTS, 8–14 сек для Fish S2 Pro / XTTS v2), склейка клипов из BSA и озвучка **немых модов**.

#### 📦 Полная поддержка экосистемы модов
- **Mod Organizer 2 (MO2):** автоопределение MO2 и сканер непереведённых модов во всей сборке.
- **Полный набор DBVO 1 / 2:** нативные хеши `xxHash64`, создание, перевод, редактирование и пакетная обработка DBVO-паков.
- **Студия полного дубляжа Skyrim AE:** пакетный режим Direct-to-FUZ с приоритетом главных NPC.
- **Интерфейс на 9 языках:** Русский, English, 中文, 日本語 и другие.

---

### 🗺️ Дорожная карта (Roadmap)

Стратегическая цель OmniVox Lab — стать универсальной студией локализации и AI-озвучки для всех игр с открытым моддингом:

- [ ] **v1.0** — **The Elder Scrolls V: Skyrim** (LE / SE / AE) *(скоро публичная бета)*
- [ ] **v1.01** — **Fallout 4**
- [ ] **v1.02** — **Fallout: New Vegas**
- [ ] **Дальнейшие обновления** — **The Witcher 3** (REDkit), **Cyberpunk 2077** (REDmod) и другие RPG с поддержкой пользовательских плагинов

---

### 💻 Системные требования

- **ОС:** Windows 10 / 11 (64-bit)
- **Для локального AI (TTS / LLM):** видеокарта NVIDIA с поддержкой CUDA (от 8 ГБ VRAM для F5-TTS / XTTS v2; 24 ГБ VRAM для локального Fish S2 Pro)
- **Для облачных API:** любой современный ПК на Windows (мощная видеокарта не требуется)

---

### 🐛 Бета-тестирование и обратная связь

Хотите поучаствовать в тестировании, предложить идею или сообщить о баге?
- **Баг-репорты и предложения:** открывайте тикет в [GitHub Issues](https://github.com/omnivoxlab/OmniVoxLab/issues)
- **Почта для связи:** `omnivoxlab@proton.me`

---

### ℹ️ О проекте

- **Чистый моддинг:** OmniVox Lab работает строго со стандартными форматами плагинов и модов — программа не взламывает игру и не изменяет исполняемые файлы (EXE).
- **Назначение репозитория:** OmniVox Lab — закрытое коммерческое ПО в активной разработке. Данный репозиторий является официальной площадкой для документации, релизов/бета-сборок и трекера ошибок.
