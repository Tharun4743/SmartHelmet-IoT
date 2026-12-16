# SmartHelmet-IoT — Dual-Unit Motorcycle Safety & Ignition Interlock System

[![Arduino C++](https://img.shields.io/badge/Firmware-Arduino_C%2B%2B-00979D?style=flat-square&logo=arduino&logoColor=white)](https://www.arduino.cc/)
[![RF 433MHz](https://img.shields.io/badge/RF_Telemetry-433MHz_RH__ASK_(2000bps)-10B981?style=flat-square)](https://www.airspayce.com/mikem/arduino/RadioHead/)
[![I2C LCD](https://img.shields.io/badge/Display-16x2_I2C_LCD_(0x27)-3B82F6?style=flat-square)](https://www.arduino.cc/)
[![SIH Top 50](https://img.shields.io/badge/Recognition-SIH_Top_50-F59E0B?style=flat-square)](https://sih.gov.in/)
[![License](https://img.shields.io/badge/License-Proprietary-DC2626?style=flat-square)](./LICENSE.md)

**SmartHelmet-IoT** is an SIH Top 50 dual-unit embedded safety architecture (`Transmitter` headgear node and `Receiver` vehicle node) that enforces helmet compliance, monitors alcohol and rider drowsiness in real time, and controls motorcycle ignition over a fail-safe 433MHz RF link.

---

## Visual Preview

### Dual-Unit Hardware & RF Telemetry Architecture

```mermaid
flowchart LR
    subgraph Helmet["Unit 1: Helmet Transmitter Node (Transmitter)"]
        direction TB
        Wear["Helmet Wear Sensor (Pin A1)"]
        Alc["Alcohol Sensor (Pin A0)"]
        Sleep["Drowsiness / Sleep Sensor (Pin A2)"]
        TxLogic["Arduino Firmware\n5-Event / 10s Rolling Drowsiness Window\n100ms Telemetry Loop"]
        TxBuz["Helmet Buzzer (Pin 7)"]
        RFTx["433MHz RF Transmitter\nRH_ASK 2000bps (TX Pin 12)"]

        Wear --> TxLogic
        Alc --> TxLogic
        Sleep --> TxLogic
        TxLogic --> TxBuz
        TxLogic --> RFTx
    end

    RFTx -.->|"CSV Frame: helmet,alcohol,sleep (100ms)"| RFRx

    subgraph Bike["Unit 2: Vehicle Receiver & Interlock Node (Receiver)"]
        direction TB
        RFRx["433MHz RF Receiver\nRH_ASK 2000bps (RX Pin 11)"]
        RxLogic["Receiver Controller\nInterlock & 5000ms Timeout Failsafe"]
        Relay["Ignition Relay (Pin 4)\nON iff Helmet=1 & Alcohol=0"]
        RxBuz["Alert Buzzer (Pin 5)\nSleep / Alcohol / Offline"]
        LCD["16x2 I2C LCD (0x27)\n3-Page Rotating Status"]

        RFRx --> RxLogic
        RxLogic --> Relay
        RxLogic --> RxBuz
        RxLogic --> LCD
    end
```

> **Additional Project Documentation:** Full technical documentation and hardware project report are available in [REPORT.pdf](./REPORT.pdf) and [docs/rfc/RFC_06_RF_PROTOCOL.md](./docs/rfc/RFC_06_RF_PROTOCOL.md).

---

## Key Features

- **Dual-Unit 433MHz Wireless RF Architecture**: Decouples headgear sensing (`Transmitter`) from vehicle chassis actuation (`Receiver`) using the RadioHead `RH_ASK` driver at `2000 bps` with `100 ms` packet transmission intervals.
- **Strict Ignition Interlock Control**: Parses real-time `helmetStatus,alcoholLevel,sleepStatus` payloads on the receiver unit and energizes the ignition relay (`Pin 4`) only when `helmetStatus == 1` and `alcoholLevel == 0`.
- **Sliding-Window Drowsiness Detection**: Tracks active-LOW sleep trigger timestamps in a 5-slot circular buffer (`drowsinessThreshold = 5`) over a `10,000 ms` window with a `5,000 ms` inactivity reset, sounding both helmet (`Pin 7`) and bike (`Pin 5`) buzzers on fatigue alerts.
- **Fail-Safe RF Link Timeout Protection**: Automatically cuts off the ignition relay (`LOW`), triggers the warning buzzer, and displays `"No Data Received / System Offline"` if no valid RF packet arrives within `5,000 ms`.
- **Multi-Page I2C LCD Diagnostics**: Cycles every `3,000 ms` across live telemetry screens on a `16x2` I2C LCD (`0x27`) showing Helmet Wear, Alcohol Detection, Drowsiness State, and Motor Status (`Running` / `Stopped`), alongside Serial diagnostics (`9600` / `115200` baud).
- **Protocol Specification & Report Included**: Includes the frame specification in [docs/rfc/RFC_06_RF_PROTOCOL.md](./docs/rfc/RFC_06_RF_PROTOCOL.md) (`SYNC_0xAA`, `SYNC_0x55`, `CRC-16-CCITT`) and the full project report in [REPORT.pdf](./REPORT.pdf).

---

## Tech Stack

| Layer | Technology / Component | Purpose in Repository |
| :--- | :--- | :--- |
| **Firmware Language** | Arduino C / C++ | Embedded sketches in [Transmitter](./Transmitter) and [Receiver](./Receiver) |
| **RF Wireless Link** | RadioHead `RH_ASK` + `SPI` (`433 MHz`, `2000 bps`) | Helmet-to-bike telemetry over RX `Pin 11` / TX `Pin 12` |
| **Helmet Sensors & Actuators** | Analog/Digital Pins `A0` (Alcohol), `A1` (Wear), `A2` (Sleep), `Pin 7` (Buzzer) | Real-time rider compliance, sobriety, and drowsiness sensing |
| **Vehicle Control & Display** | `Wire` + `LiquidCrystal_I2C` (`0x27`, `16x2`), Relay `Pin 4`, Buzzer `Pin 5` | Ignition relay interlock, audible hazard alerts, and rotating LCD telemetry |
| **Protocol & Documentation** | Markdown RFC & PDF Report | [RFC-06 Frame Spec](./docs/rfc/RFC_06_RF_PROTOCOL.md) and [Project Report](./REPORT.pdf) |

---

## License

This project is governed by a **Proprietary and Strictly Restricted Software License** — **All Rights Reserved**. See [LICENSE.md](./LICENSE.md) for complete terms and authorization requirements.

---

## Author & Links

<table border="0" itemscope itemtype="https://schema.org/Person">
  <tr>
    <td width="130" align="center" valign="middle">
      <img src="https://github.com/Tharun4743.png" width="105" style="border-radius: 6px;" alt="Tharunkumar K — Full Stack Developer & AI Systems Engineer at V.S.B. Engineering College" title="Tharunkumar K — V.S.B. Engineering College (VSBEC)" itemprop="image" />
    </td>
    <td>
      <h3 itemprop="name">Tharunkumar K</h3>
      <p>
        <b itemprop="jobTitle">Full-Stack Systems Engineer &amp; AI/ML Developer</b> | <b>V.S.B. Engineering College (VSBEC)</b><br/>
        🎓 <b>B.Tech in Information Technology</b> — <b>V.S.B. Engineering College, Karur</b> (Batch 2024–2028)<br/>
        💼 <b>Full-Stack Engineering Intern</b> — <b>Neura Global</b> (Certificate ID: <code>NG/SIP/2026/015</code>) · <b>Software Intern</b> — <b>Infosys Springboard</b><br/>
        🏆 <b>1st Place Winner</b> — <b>Code Thugs 2K26</b> | 🥉 <b>3rd Prize</b> — <b>Neural Minds AI/ML Hackathon</b><br/>
        🇮🇳 <b>National Finalist</b> — <b>Odoo × NMIT 2026 &amp; India Innovates 2026</b> | 🚀 <b>SIH 2025 &amp; 2026 Top 50 Nominee</b>
      </p>
      <p>
        🚀 <b>Flagship Engineering Systems:</b><br/>
        • ⚡ <b>GOAT Code Editor (GOAT-CE)</b> — Real-Time Collaborative Web IDE, WebRTC Voice Mesh &amp; AI &nbsp;<a href="https://github.com/Tharun4743/GOAT-CE"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a>&nbsp;<a href="https://goatcode-editor.onrender.com"><img src="https://img.shields.io/badge/Live_Demo-10B981?style=flat-square&logo=vercel&logoColor=white" alt="Live Demo" /></a><br/>
        • 🏛️ <b>VSBEC IT Vault (TaskManager)</b> — Institutional Task Governance, Coding Sandbox &amp; LeetCode/GitHub Sync &nbsp;<a href="https://github.com/Tharun4743/taskmanager"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a>&nbsp;<a href="https://taskmanagervsbec.vercel.app/"><img src="https://img.shields.io/badge/Live_Demo-10B981?style=flat-square&logo=vercel&logoColor=white" alt="Live Demo" /></a><br/>
        <a href="https://tharunkumark4743.netlify.app/"><img src="https://img.shields.io/badge/Portfolio-0284c7?style=flat-square&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>&nbsp;
        <a href="https://github.com/Tharun4743"><img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub" /></a>&nbsp;
        <a href="https://www.linkedin.com/in/tharunkumark4743"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>&nbsp;
        <a href="https://leetcode.com/u/Tharunkumar__K/"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=flat-square&logo=leetcode&logoColor=white" alt="LeetCode" /></a>&nbsp;
        <a href="mailto:tharunkumark42007@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
      </p>
    </td>
  </tr>
</table>

<!--
  SEO & Recruiter Metadata:
  Project: SmartHelmet-IoT — Dual-Unit Motorcycle Safety & Ignition Interlock System
  Category: Embedded Systems, IoT, Automotive Safety, Smart India Hackathon (SIH Top 50)
  Technologies: Arduino C++, RadioHead RH_ASK 433MHz RF, LiquidCrystal_I2C, Ignition Relay Interlock, Drowsiness Detection, Alcohol Sensing
  Author: Tharunkumar K | B.Tech IT, V.S.B. Engineering College (VSBEC), Karur | Full-Stack Systems Engineer & AI/ML Developer
  Keywords: Smart Helmet IoT, SIH Top 50, Embedded C++, 433MHz RF Telemetry, Ignition Interlock, Drowsiness Detection, Motorcycle Safety System
-->