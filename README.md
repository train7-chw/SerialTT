# SerialTT

**SerialTT** is a professional, lightweight, portable Windows Serial Port Terminal & Hardware Debugging Tool designed for embedded engineers, firmware developers, and hardware testers.

**SerialTT** 是一款專為嵌入式工程師、韌體開發者與硬體測試人員打造的專業、輕量、免安裝 Windows 序列埠終端機與除錯工具。

🌐 **Official Website / 官方網站**: https://sites.google.com/view/train7-chw/serialtt  
📧 **Contact / Feedback**: train7@gmail.com  
💻 **System Requirements / 系統需求**: Windows 10 / 11 (64-bit)

---

## 📥 Download / 立即下載

Go to the [**Releases**](https://github.com/train7-chw/SerialTT/releases/latest) page to download the latest portable package: **`SerialTT_V1.0.0_Win64.zip`**

- **Portable (No Installation Required)**: Unzip the archive to any folder and run `SerialTT.exe`.
- **Clean User Data Storage**: User settings are automatically stored in `UserData\settings.json` (portable-friendly; falls back to `%APPDATA%\SerialTT\` if placed in a read-only folder).

### 🔐 Security & Verification (V1.0.0)
- **VirusTotal Scan Report**: [View VirusTotal Report](https://www.virustotal.com/gui/file/0429894a314580e29f699add657d507c445da7f4a83eb40d34b5905e43da0394?nocache=1)
- **`SerialTT_V1.0.0_Win64.zip` SHA-256**:
  ```
  0429894A314580E29F699ADD657D507C445DA7F4A83EB40D34B5905E43DA0394
  ```
- **`SerialTT.exe` SHA-256**:
  ```
  F56CE505737041E054ACF5510981A1D5342965CBC3344CE4D9B3DE291D59E0B6
  ```

---

## ✨ Key Features / 核心功能

- **Smart COM Port & Baud Rate Control**: Instant COM1–COM8 radio switching, auto-rescan, hot-plug detection, and custom baud rates.
- **Rich Display Modes**: HEX, ASCII, HEX/ASCII Split View, Auto Wrap (+Tx), Timestamp (+Tx), and full **ANSI / VT100** escape sequence rendering (including Bright Colors, 256-Color, 24-bit TrueColor, cursor positioning, and built-in ANSI Reference Table).
- **24 Programmable Macros (M1–M24)**: Supports direct HEX mode, custom button hover names, sequential/parallel loop transmission, and automatic CRC/Checksum tags (`!CRC`, `!CRC16_MODBUS`, `!CRC32`, `!LRC`, `!XOR8`, etc.).
- **Built-in Advanced Debugging Suite**:
  - 🔌 **Modbus RTU Tester** — Quick function code builder, auto CRC-16, and continuous polling.
  - ⚡ **TX/RX Stress Test** — Stability, packet loss, and error rate benchmarking.
  - 📜 **Micro Automation Script Console** — Supports `SEND`, `WAIT`, `WAIT_REGEX`, `LOOP`/`ENDLOOP`/`BREAK`, `SET`/`INC` variables, `IF_TIMEOUT`, `IF_RECEIVE`, `IF_NOT_RECEIVE`, `SET_DTR`/`SET_RTS`, `SET_BAUD`, `FLUSH`, `BEEP`, `ALERT`.
  - 📼 **Record & Replay** — Capture and replay serial sessions with accurate timing.
  - 📈 **Data Plotting** — Real-time multi-channel waveform visualizer (Regex & CSV parsing).
  - 🔍 **CRC / Checksum Analyzer** — Reverse-engineer or compute 11+ CRC/Checksum algorithms.
  - 🔬 **Logic & Timing Analyzer** — Multi-port (up to 4 COM ports) continuous timeline, pre-trigger buffering, overview minimap, and T/A/B/C timing markers.
  - 📁 **Large File Transfer** — High-speed streaming transfer with HexDump preview.
- **Multi-Language & Themes**: Instant switching between **English**, **繁體中文**, and **简体中文**, with **Dark Mode** and **Light Mode**.

---

## 📜 License & Disclaimer / 授權與免責聲明

Copyright © 2026 **Train7-CHW**. All Rights Reserved.

- **Freeware (Closed Source)**: SerialTT is provided as **FREEWARE** for both personal and commercial use.
- **Restrictions**: Source code is **NOT** provided. Decompiling, disassembling, reverse engineering, modifying, or redistributing modified versions of this software is strictly prohibited.
- **Disclaimer**: This software is provided "AS IS", without warranty of any kind. The author shall not be liable for any hardware damage, data loss, or other damages arising from the use of this software.

See [LICENSE.txt](LICENSE.txt) for full terms.
