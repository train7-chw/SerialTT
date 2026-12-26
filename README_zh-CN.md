# SerialTT — 免费绿色免安装 Windows 串口调试助手 & 全能硬件调试工具

[🌐 English / 繁體中文](README.md) | **简体中文（串口调试助手）**

[![Latest Release](https://img.shields.io/github/v/release/train7-chw/SerialTT?style=flat-square&color=007BFF)](https://github.com/train7-chw/SerialTT/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/train7-chw/SerialTT/total?style=flat-square&color=28A745)](https://github.com/train7-chw/SerialTT/releases)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(64--bit)-0078D6?style=flat-square)](https://github.com/train7-chw/SerialTT/releases/latest)
[![License](https://img.shields.io/badge/License-Freeware%20(Closed%20Source)-6C757D?style=flat-square)](LICENSE.txt)
[![VirusTotal](https://img.shields.io/badge/VirusTotal-Verified-28A745?style=flat-square)](https://www.virustotal.com/gui/file/da88ffc1d3cab13825ff2c56f8a33c15cb90d81f0c0d67417417cab8659779e4?nocache=1)
[![Sponsor PayPal](https://img.shields.io/badge/Donate-PayPal-00457C?style=flat-square&logo=paypal&logoColor=white)](https://www.paypal.com/paypalme/train7chw)
[![Sponsor OPay](https://img.shields.io/badge/%E8%B4%8A%E5%8A%A9-%E6%AD%90%E4%BB%98%E5%AF%B6%20OPay-FF6B00?style=flat-square)](https://p.opay.tw/STnvX)

**SerialTT** 是一款**免费、绿色免安装、便携版、无广告**的 Windows **串口调试助手 / 串口调试工具 / 串口监视器**，全面支持 **UART / RS232 / RS485 / COM 口**通信调试，是 **Tera Term 替代、SSCOM 替代、XCOM 替代、SecureCRT 替代** 的新一代全能嵌入式硬件调试工具。

内置 **ANSI / VT100 24位真彩色终端**、**Modbus RTU 调试工具（主站测试/轮询）**、**串口压力测试（丢包率/RTT）**、**串口脚本自动化**、**串口录制回放**、**4 通道串口波形显示与实时曲线绘图（PID 调参工具）**、**CRC16 校验和逆向计算器**以及**多串口逻辑时序分析监听**，一站搞定单片机、嵌入式固件与工业设备调试需求。

🌐 **官方网站**：https://sites.google.com/view/train7-chw/serialtt  
📧 **反馈联系**：train7@gmail.com  
💻 **系统要求**：Windows 10 / 11 (64-bit)（内置**简体中文 / 繁体中文 / 英文**一键实时切换）

---

## 📥 立即下载（绿色免安装）

前往 [**Releases**](https://github.com/train7-chw/SerialTT/releases/latest) 页面下载最新便携版压缩包：**`SerialTT_V1.0.3_Win64.zip`**

- **绿色免安装**：解压到任意目录即可直接运行 `SerialTT.exe`，不写系统注册表，无广告弹窗。
- **开箱即用示例文件 (`Demo_Files/`)**：内置 4 通道 CSV 波形、ANSI 真彩色像素动画、仪表盘动画、自动化脚本与预设宏指令，无需外接硬件也能立刻回环体验。
- **项目级独立配置收纳**：支持隔离的 **Project Profiles**（`UserData\<Project>\settings.json` 及按需创建的 `Logs\`、`Macros\`、`Scripts\`、`Replays\`、`Exports\` 子目录；若放于只读目录自动回退至 `%APPDATA%\SerialTT\`），升级版本不覆盖配置。

### 🔐 安全校验信息 (V1.0.3)
- **VirusTotal 查毒报告**：[查看 VirusTotal 扫描结果](https://www.virustotal.com/gui/file/da88ffc1d3cab13825ff2c56f8a33c15cb90d81f0c0d67417417cab8659779e4?nocache=1)
- **`SerialTT_V1.0.3_Win64.zip` SHA-256**：
  ```
  DA88FFC1D3CAB13825FF2C56F8A33C15CB90D81F0C0D67417417CAB8659779E4
  ```
- **`SerialTT.exe` SHA-256**：
  ```
  B466F887CAC84ED8CB59371C08F45519ADEAAC96F5F524FC445F35764A0AC529
  ```

---

## 🖼️ 核心功能与界面预览

### 1. 主窗口（串口监视器 / HEX+ASCII 双栏 / ANSI 真彩终端）
支持 COM1–COM8 单键快速切换、热插拔自动扫描、HEX / ASCII / HEX+ASCII 双栏对照显示、**ANSI-UTF8** 彩色终端渲染、深色/浅色双主题，以及**简体中文 / 繁体中文 / 英文**即时切换。

![SerialTT 免费绿色免安装 Windows 串口调试助手主界面](screenshots/main2.png)

#### HEX / ASCII 双栏对照与右键快捷功能
支持左右同步高亮对照、快速复制十六进制/ASCII 数据与一键清除显示：

![SerialTT 串口调试助手 HEX ASCII 双栏对照右键菜单](screenshots/main_HEX_ASCII_Demo.png)

#### ANSI / VT100 24位真彩色动态渲染展示
完整支持亮色、256 色、24-bit TrueColor RGB 与光标定位，针对 `ESC[2J` / `ESC[H` 做了防闪烁防残影原地刷新优化（解压后可直接在 `Demo_Files/` 播放体验）：

<table>
  <tr>
    <th width="50%">ANSI / VT100 色彩与属性展示</th>
    <th width="50%">96×60 高清 24位真彩像素动画</th>
  </tr>
  <tr>
    <td align="center"><img src="screenshots/ANSI_Demo.png" alt="SerialTT ANSI VT100 彩色串口终端展示" height="380" /></td>
    <td align="center"><img src="screenshots/ANSI_Mario_TrueColorBlocks_96x60.gif" alt="SerialTT ANSI 96x60 24位真彩像素动画串口调试" height="380" /></td>
  </tr>
  <tr>
    <th width="50%">实时 ANSI 动态仪表盘演示</th>
    <th width="50%">24位真彩凤凰粒子动画演示</th>
  </tr>
  <tr>
    <td align="center"><img src="screenshots/ANSI_Dashboard_Anim.gif" alt="SerialTT 串口实时 ANSI 仪表盘动态演示" height="380" /></td>
    <td align="center"><img src="screenshots/ANSI_Phoenix_Anim.gif" alt="SerialTT 24位真彩 ANSI 串口终端动画" height="380" /></td>
  </tr>
</table>

---

### 2. 24 组快捷宏指令与串口定时发送 (Macro Set M1–M24)
预设最多 24 组常用指令，支持一键发送、循环依次排程、多频率并行定时发送、独立 HEX 模式，并可自动附加 `!CRC`、`!CRC16_MODBUS`、`!CRC32`、`!LRC`、`!XOR8` 等校验码。

![SerialTT 串口定时发送 24组快捷宏指令 自动CRC校验](screenshots/Macro_Set.png)

---

### 3. 原始二进制大文件发送 (Send File)
纯粹的 Raw Data 二进制文件发送器，支持任意大小的固件文件高速流式分块发送，并提供前 4KB HexDump + ASCII 预览。

![SerialTT 串口二进制大文件发送器](screenshots/Send_File.png)

---

### 4. Modbus RTU 调试工具（主站测试 / 轮询工具）
专为工业通信与 Modbus RTU 协议调试打造：内置 01H–10H 常用功能码模板、自动计算并附加 CRC-16 (Modbus) 校验码、报文字段语法高亮、历史命令回溯与定时连续轮询。

![SerialTT Modbus RTU 调试工具 主站测试 轮询 自动CRC16](screenshots/Modbus_RTU_Test.png)

---

### 5. 串口压力测试 / 丢包测试 (TX/RX Stress Test)
评估串口硬件收发稳定性、丢包率、误码率与往返延迟 (RTT)，支持 Master（主动发包）与 Slave（被动回环）双模式，支持单机双开对测或单口 TX/RX 短接基准延迟测试。

![SerialTT 串口压力测试 丢包测试 单口自测 RTT往返延迟](screenshots/TX_RX_Stress_Test_V1.0.2.png)
![SerialTT 串口压力测试 双口 Master Slave 对测](screenshots/TX_RX_Stress_Test2_V1.0.2.png)

---

### 6. 串口脚本自动化引擎 (Script Console)
轻量级自动化测试脚本引擎，支持 `SEND`、`SEND HEX + !CRC`、`WAIT`、`WAIT_REGEX`、`LOOP`/`ENDLOOP`/`BREAK`、`SET`/`INC` 变量、`IF_TIMEOUT`、`IF_RECEIVE`、`SET_DTR`/`SET_RTS`、`SET_BAUD`、`FLUSH`、`BEEP` 与 `ALERT`，适用于产线自动化测试与协议握手验证。

![SerialTT 串口脚本自动化测试引擎](screenshots/Script_Console.png)

---

### 7. 串口录制与回放 (Record & Replay)
完整录制串口接收的原始数据与毫秒级时间戳，并可按原始时间间隔精准回放发送（支持无限循环回放），适合模拟外设传感器、复现现场通信故障及播放 ANSI 演示文件。

![SerialTT 串口录制回放 毫秒级时间戳重播](screenshots/Record_Replay.png)

---

### 8. 4 通道串口波形显示 / 串口绘图 / PID 调参工具 (Data Plotting)
实时解析单片机或传感器通过串口上传的数值，绘制最多 4 通道实时动态曲线，支持正则表达式 (Regex)、CSV/空白分割与 HEX 模式，非常适合电机 PID 调参、传感器监控与数据趋势分析。

![SerialTT 串口波形显示 实时曲线绘图 4通道 PID调参工具](screenshots/Data_Plotting.png)

---

### 9. CRC 计算器 / 校验和逆向分析工具 (CRC / Checksum Analyzer)
面对未知通信协议数据包时，自动逆向推导所使用的 CRC / 校验和算法；也可按指定算法批量计算并验证 11 种常见校验（含 CRC16 Modbus），下方提供逐字节寄存器运算过程追踪。

![SerialTT CRC16 Modbus 计算器 校验和逆向分析工具](screenshots/CRC_Checksum_Analyzer.png)

---

### 10. 多串口逻辑时序分析 / 抓包监听工具 (Logic & Timing Analyzer)
真实比例连续时间轴，支持同时监听最多 4 个串口（主口 TX/RX1 + 3 路辅助口 RX2–RX4），支持正负预触发延迟 (Pre-Trigger)、T/A/B/C 相对时间差测量与全景缩略图，可与其他工具联动抓包分析 TX/RX 时序。

![SerialTT 多串口逻辑时序分析 抓包监听工具](screenshots/Analyzer1.png)
![SerialTT 多串口同时监听时序分析 2](screenshots/Analyzer2.png)
![SerialTT 串口逻辑分析 Pre-Trigger 时序测量 3](screenshots/Analyzer3.png)

---

## ☕ 赞助支持

**SerialTT** 完全免费、绿色免安装且无任何广告。如果这款串口调试助手帮您节省了开发与调试时间，欢迎请作者喝杯咖啡，支持持续更新与开发更多免费工程工具！

- 🌍 **PayPal（海外/国际）**：[![Donate via PayPal](https://img.shields.io/badge/PayPal-paypal.me%2Ftrain7chw-00457C?style=for-the-badge&logo=paypal&logoColor=white)](https://www.paypal.com/paypalme/train7chw)
- 🇹🇼 **欧付宝 OPay（台湾）**：[![透过欧付宝赞助](https://img.shields.io/badge/%E6%AD%90%E4%BB%98%E5%AF%B6%20OPay-%E8%B4%8A%E5%8A%A9%E6%94%AF%E6%8C%81-FF6B00?style=for-the-badge)](https://p.opay.tw/STnvX)

---

## 📜 授权与免责声明

Copyright © 2026 **Train7-CHW**. All Rights Reserved.

- **免费闭源软件 (Freeware, Closed Source)**：SerialTT 免费提供个人及商业使用，不提供源代码，严禁反编译、反汇编、逆向工程、修改或二次打包分发修改版本。
- **免责声明**：本软件按「现状」提供，作者不对使用本软件所产生的任何硬件损坏或数据丢失承担责任。完整条款请参阅 [LICENSE.txt](LICENSE.txt)。
