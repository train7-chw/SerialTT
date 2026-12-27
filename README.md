# SerialTT

**English / 繁體中文** | [🇨🇳 简体中文（免费绿色免安装串口调试助手）](README_zh-CN.md)

[![Latest Release](https://img.shields.io/github/v/release/train7-chw/SerialTT?style=flat-square&color=007BFF)](https://github.com/train7-chw/SerialTT/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/train7-chw/SerialTT/total?style=flat-square&color=28A745)](https://github.com/train7-chw/SerialTT/releases)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(64--bit)-0078D6?style=flat-square)](https://github.com/train7-chw/SerialTT/releases/latest)
[![License](https://img.shields.io/badge/License-Freeware%20(Closed%20Source)-6C757D?style=flat-square)](LICENSE.txt)
[![VirusTotal](https://img.shields.io/badge/VirusTotal-Verified-28A745?style=flat-square)](https://www.virustotal.com/gui/file/da88ffc1d3cab13825ff2c56f8a33c15cb90d81f0c0d67417417cab8659779e4?nocache=1)
[![Sponsor PayPal](https://img.shields.io/badge/Donate-PayPal-00457C?style=flat-square&logo=paypal&logoColor=white)](https://www.paypal.com/paypalme/train7chw)
[![Sponsor OPay](https://img.shields.io/badge/%E8%B4%8A%E5%8A%A9-%E6%AD%90%E4%BB%98%E5%AF%B6%20OPay-FF6B00?style=flat-square)](https://p.opay.tw/STnvX)

**SerialTT** is a free, portable, multi-function Windows **Serial Tool & Serial Port Terminal (UART / RS232 / RS485 / COM Port Monitor)** & **Hardware Debugging Tool**—a modern alternative to Tera Term, PuTTY, RealTerm, CoolTerm, and SSCOM for embedded engineers, firmware developers, and hardware testers.

**SerialTT** 是一款免費、免安裝、專業多功能的 Windows **序列埠終端機 / 串口调试助手 / 串口调试工具**（支援 UART / RS232 / RS485 / COM Port，可作為 Tera Term / SSCOM / XCOM / SecureCRT 替代工具），專為嵌入式工程師、韌體開發者與硬體測試人員打造，整合 ANSI/VT100 彩色終端、Modbus RTU 调试、串口波形显示与实时曲线绘图、CRC16 校验和逆向分析、串口脚本自动化與 4 埠多串口逻辑时序监听分析。

🌐 **Official Website / 官方網站**: https://sites.google.com/view/train7-chw/serialtt  
📧 **Contact / Feedback**: train7@gmail.com  
💻 **System Requirements / 系統需求**: Windows 10 / 11 (64-bit)

---

## 📥 Download / 立即下載

Go to the [**Releases**](https://github.com/train7-chw/SerialTT/releases/latest) page to download the latest portable package: **`SerialTT_V1.0.3_Win64.zip`**

- **Portable (No Installation Required)**: Unzip the archive to any folder and run `SerialTT.exe`.
- **Built-in Demo Files**: Includes a `Demo_Files/` folder with ready-to-run loopback samples (4-channel CSV waveforms, ANSI color & TrueColor pixel animations, full-command automation script, and preset macros) plus a bilingual `README.txt`.
- **Project-Based User Data Storage**: Supports isolated **Project Profiles** (`UserData\<Project>\settings.json` + on-demand `Logs\`, `Macros\`, `Scripts\`, `Replays\`, `Exports\` subfolders; portable-friendly and falls back to `%APPDATA%\SerialTT\` if placed in a read-only folder).

### 🔐 Security & Verification (V1.0.3)
- **VirusTotal Scan Report**: [View VirusTotal Report](https://www.virustotal.com/gui/file/da88ffc1d3cab13825ff2c56f8a33c15cb90d81f0c0d67417417cab8659779e4?nocache=1)
- **`SerialTT_V1.0.3_Win64.zip` SHA-256**:
  ```
  DA88FFC1D3CAB13825FF2C56F8A33C15CB90D81F0C0D67417417CAB8659779E4
  ```
- **`SerialTT.exe` SHA-256**:
  ```
  B466F887CAC84ED8CB59371C08F45519ADEAAC96F5F524FC445F35764A0AC529
  ```

---

## 🖼️ Screenshots & Feature Tour / 軟體功能介紹與畫面預覽

### 1. Main Terminal Window / 主畫面
Instant COM1–COM8 radio switching, auto-rescan, hot-plug detection, HEX / ASCII / HEX+ASCII Split View / **ANSI-UTF8** rendering, instant Dark/Light themes, and **English / 繁體中文 / 简体中文** live language switching.

提供 COM1–COM8 單鍵快速切換、自動重掃與熱插拔偵測、HEX / ASCII / 並列顯示 / **ANSI-UTF8** 彩色終端機渲染、明暗雙主題以及繁中/簡中/英文即時切換。

![SerialTT Windows Serial Port Terminal Main Window 序列埠終端機主畫面 免费绿色免安装串口调试助手](screenshots/main2.png)

#### HEX/ASCII Split View & Right-Click Menu / HEX/ASCII 並列顯示右鍵功能
Both panes in HEX/ASCII Split View support right-click **Copy Merged (HEX + ASCII)** (aligned `Address: HEX | ASCII` format ready for Notepad) and **Dual-View Bytes per Line** (fixed `8 / 16 / 32 Bytes`, custom `N Bytes`, or **Auto-Wrap by Divider** with synchronized selection).

在 HEX/ASCII 並列顯示模式下，左右兩側顯示區皆支援右鍵「**合併複製 (HEX + ASCII)**」（輸出對齊之 `位址: HEX | ASCII` 格式可直接貼至記事本）以及「**並列每行 Byte 數**」（支援固定 `8 / 16 / 32 Bytes`、自訂 `N Bytes` 或「**依中線自動換行**」並同步反白選取）。

![HEX/ASCII Split View Right-Click Menu](screenshots/main_HEX_ASCII_Demo.png)

#### ANSI / VT100 24-bit TrueColor Pixel Rendering Demo / ANSI 全彩像素渲染展示
Supports Bright Colors, 256-Color, 24-bit TrueColor RGB, cursor positioning, and flicker-free in-place screen refresh (`ESC[2J` / `ESC[H`). Try the included demos in `Demo_Files/`!

支援亮色、256 色、24-bit TrueColor 真彩色、游標定位與零閃爍零殘影原地清屏刷新（內建 `Demo_Files/` 範例檔開箱即可體驗）。

<table>
  <tr>
    <th width="50%">ANSI / VT100 Color &amp; Attributes Demo</th>
    <th width="50%">96×60 HD TrueColor Pixel Animation</th>
  </tr>
  <tr>
    <td align="center"><img src="screenshots/ANSI_Demo.png" alt="ANSI VT100 Color and Attributes Demo" height="380" /></td>
    <td align="center"><img src="screenshots/ANSI_Mario_TrueColorBlocks_96x60.gif" alt="SerialTT ANSI 96x60 HD TrueColor Pixel Animation" height="380" /></td>
  </tr>
  <tr>
    <th width="50%">Real-Time ANSI Dashboard Animation</th>
    <th width="50%">24-bit TrueColor Phoenix Animation</th>
  </tr>
  <tr>
    <td align="center"><img src="screenshots/ANSI_Dashboard_Anim.gif" alt="SerialTT Real-Time ANSI Dashboard Animation" height="380" /></td>
    <td align="center"><img src="screenshots/ANSI_Phoenix_Anim.gif" alt="SerialTT 24-bit TrueColor Phoenix Animation" height="380" /></td>
  </tr>
</table>

---

### 2. Macro Set (M1–M24) / 設定巨集
Stores up to 24 preset commands (M1–M24) with single-click sending, sequential cycling, multi-frequency parallel transmission, per-row HEX mode, automatic CRC/Checksum tags (`!CRC`, `!CRC16_MODBUS`, `!CRC32`, `!LRC`, `!XOR8`, etc.), and **customizable M1–M24 button names** with independent toggles to show custom names directly on buttons and/or as floating name cards on hover.

預先儲存最多 24 組常用指令 (M1–M24)，支援單鍵快速發送、循環依序排程與多頻率並行發送、獨立 HEX 模式與自動附加校驗碼；**M1–M24 皆可自行設定按鈕名稱，並提供「名稱顯示於按鈕上」與「滑鼠懸停顯示完整名稱卡片」獨立開關**，適合重複性指令測試與設備輪詢。

![Macro Set](screenshots/Macro_Set.png)

---

### 3. Send File (Raw Binary Sender) / 傳送檔案
A pure Raw Data binary file sender supporting files of any size (including multi-MB firmware images) with fast streaming transfer and a 4KB HexDump + ASCII preview.

純粹的 Raw Data 二進位檔案傳送器，支援任意大小的檔案（包含數十 MB 韌體檔），提供前 4KB HexDump/ASCII 預覽並從硬碟底層分塊高速送出。

![Send File](screenshots/Send_File.png)

---

### 4. Modbus RTU Tester / Modbus RTU 測試
Designed for Modbus RTU industrial protocol debugging: automatically computes and appends CRC-16 (Modbus) checksums, provides 01H–10H function code templates, color-coded packet highlighting, command history (`↑`/`↓`), and periodic polling.

專為 Modbus RTU 工業通訊協定除錯設計，內建 01H–10H 常用功能碼範本、自動計算並附加 CRC-16 校驗碼、欄位語法著色與定時連續輪詢測試。

![Modbus RTU Test](screenshots/Modbus_RTU_Test.png)

---

### 5. TX/RX Stress Test / TX/RX 壓力測試
Evaluates serial hardware Tx/Rx stability, packet loss, mismatch rate, and Round-Trip Time (RTT) with Master, Slave, and single-window **Dual-Port (Master ↔ Slave)** modes—supporting independent Tx/Rx payloads, 11 CRC algorithms, and HEX `X`/`x` random generation & wildcard mask verification.

評估串列通訊硬體收發穩定度、掉包率與往返延遲 (RTT)，支援 Master、Slave 與單視窗「**雙埠對傳測試 (Master ↔ Slave)**」三模式，並具備獨立發送/接收設定、11 種 CRC 校驗及 HEX `X`/`x` 隨機發送與萬用遮罩比對功能。

![TX/RX Stress Test (Single-Port)](screenshots/TX_RX_Stress_Test_V1.0.2.png)
![TX/RX Stress Test (Dual-Port Master & Slave)](screenshots/TX_RX_Stress_Test2_V1.0.2.png)

---

### 6. Micro Automation Script Console / 腳本傳送
A built-in serial automation script engine supporting `SEND`, `SEND HEX + !CRC`, `WAIT`, `WAIT_REGEX`, `LOOP`/`ENDLOOP`/`BREAK`, `SET`/`INC` variables, `IF_TIMEOUT`, `IF_RECEIVE`, `IF_NOT_RECEIVE`, `SET_DTR`/`SET_RTS`, `SET_BAUD`, `FLUSH`, `BEEP`, and `ALERT`—ideal for production testing and protocol handshaking.

內建串列自動化腳本引擎，支援依序發送指令、等待回應與正規式比對、迴圈與條件跳轉、變數運算、硬體 DTR/RTS 腳位與鮑率動態切換，適合產線自動化測試與通訊交握驗證。

![Script Console](screenshots/Script_Console.png)

---

### 7. Record & Replay / 錄製/重播
Records all incoming raw COM Port data with millisecond timestamps and replays them with accurate original timing (including infinite loop replay)—ideal for simulating external sensors, reproducing field issues, and playing ANSI demos.

即時錄製 COM Port 收到的所有原始資料與毫秒級時間戳，並可依原始時間間隔精準重播發送（支援無限循環重播），適合模擬感測器、重現現場封包與播放測試範例檔。

![Record & Replay](screenshots/Record_Replay.png)

---

### 8. Data Plotting / 波形分析
Parses real-time numeric data from sensors or MCUs over the COM Port and plots up to 4 live channels using Regex, CSV/whitespace splitting, or HEX mode—ideal for motor PID tuning, sensor monitoring, and trend analysis.

將 COM Port 即時收到的感測器或 MCU 數值解析並繪製成最多 4 通道即時曲線圖，支援正規表示式、CSV/空白分割與 16 進位模式，適合馬達 PID 調參與數值趨勢觀察。

![SerialTT Real-Time Serial Data Plotting 4-Channel Waveform 波形分析 串口波形显示 实时曲线绘图 PID调参](screenshots/Data_Plotting.png)

---

### 9. CRC / Checksum Analyzer / CRC 分析
Reverse-engineers unknown protocol packet checksums automatically, or batch-calculates and verifies 11 common CRC / Checksum algorithms with byte-by-byte register calculation traces.

自動逆向推導未知通訊封包所使用的 CRC / Checksum 演算法，或直接依指定演算法批次計算並驗證 11 種常見校驗碼，並於下方提供逐 Byte 暫存器運算過程追蹤。

![SerialTT CRC16 Modbus 校验和逆向分析工具 CRC Checksum Analyzer](screenshots/CRC_Checksum_Analyzer.png)

---

### 10. Logic & Timing Analyzer / 邏輯時序分析
True-scale continuous timeline supporting up to 4 simultaneous COM Ports (main TX/RX1 + 3 auxiliary RX2–RX4), positive/negative Pre-Trigger delay, T/A/B/C timing markers, overview minimap, and side-by-side operation with all other advanced tools.

採用真實比例連續時間軸，支援同時監聽最多 4 個 COM Port（主埠 TX/RX1 + 3 組輔助埠 RX2–RX4）、正負觸發延遲 (Pre-Trigger)、T/A/B/C 相對時間量測與全景縮覽小地圖，並可與其他進階功能聯動監看 TX/RX 互動時序。

![SerialTT Multi-Port Logic and Timing Analyzer 邏輯時序分析 多串口逻辑时序分析 抓包工具](screenshots/Analyzer1.png)
![Logic Analyzer 2](screenshots/Analyzer2.png)
![Logic Analyzer 3](screenshots/Analyzer3.png)

---

## ☕ Support & Sponsorship / 贊助支持

**SerialTT** will continue to be optimized and updated. Software development and maintenance take significant time and effort—your support and sponsorship are greatly appreciated to help us keep delivering more practical, high-quality features in the future.

本軟體將持續進行優化與更新，軟體開發與維護不易，懇請大家多多支持與贊助，以利未來持續推出更多優質實用的功能。

- 🌍 **PayPal（International / 海外贊助）**：[![Donate via PayPal](https://img.shields.io/badge/PayPal-paypal.me%2Ftrain7chw-00457C?style=for-the-badge&logo=paypal&logoColor=white)](https://www.paypal.com/paypalme/train7chw)
- 🇹🇼 **歐付寶 OPay（台灣贊助）**：[![透過歐付寶贊助](https://img.shields.io/badge/%E6%AD%90%E4%BB%98%E5%AF%B6%20OPay-%E8%B4%8A%E5%8A%A9%E6%94%AF%E6%8C%81-FF6B00?style=for-the-badge)](https://p.opay.tw/STnvX)

---

## 📜 License & Disclaimer / 授權與免責聲明

Copyright © 2026 **Train7-CHW**. All Rights Reserved.

- **Freeware (Closed Source)**: SerialTT is provided as **FREEWARE** for both personal and commercial use.
- **Restrictions**: Source code is **NOT** provided. Decompiling, disassembling, reverse engineering, modifying, or redistributing modified versions of this software is strictly prohibited.
- **Disclaimer**: This software is provided "AS IS", without warranty of any kind. The author shall not be liable for any hardware damage, data loss, or other damages arising from the use of this software.

See [LICENSE.txt](LICENSE.txt) for full terms.
