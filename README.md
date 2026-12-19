# 🚘 CAN Bus Engine Monitoring & Vehicle Control System

<p align="center">

![MCU](https://img.shields.io/badge/MCU-LPC2129-blue)
![Protocol](https://img.shields.io/badge/Protocol-CAN%20125%20kbps-green)
![IDE](https://img.shields.io/badge/IDE-Keil%20uVision-orange)
![Language](https://img.shields.io/badge/Language-Embedded%20C-lightgrey)

</p>

---

# 📖 Table of Contents

- 📌 About the Project
- 🎯 Goals
- 🖼 Block Diagram
- 🔁 CAN Message Flow
- 🏗 Node Overview
- ⚙ Hardware Components
- 💻 Software Tools
- 📂 Folder Layout
- 📨 CAN Message Table
- 🎛 Switch Controls
- 🚀 Key Features
- 🌡 Temperature Levels
- 🚧 Reverse Distance Zones
- 🖥 LCD Output Gallery
- 🚨 Node Fault Handling
- ▶ How to Build and Run
- 📈 Possible Improvements
- 👩‍💻 Author

<br>

---

# 📌 About the Project

This project is a **multi-node automotive embedded system** built with **three LPC2129 ARM7 boards** that talk to each other over a **CAN bus running at 125 kbps**.

One board acts as the **dashboard (Main Node)**. It reads the engine temperature, shows live status on a 20x4 LCD, and sends commands to the other two boards. The second board simulates a **power window**, and the third works as a **reverse parking alert** using a GP2D12 IR distance sensor.

If either helper node stops replying, the dashboard shows an error screen and then goes back to normal operation instead of freezing.

<br>

---

# 🎯 Goals

- Read and classify engine temperature
- Exchange data between boards over CAN
- Control a power window with push buttons
- Warn the driver about obstacles while reversing
- Show everything live on an LCD dashboard
- Handle missing nodes without hanging

<br>

---

# 🖼 Block Diagram

```mermaid
flowchart TB
    subgraph MAIN["MAIN NODE (LPC2129)"]
        direction TB
        TEMP["DS18B20<br/>Temp Sensor"] --> MCU1["LPC2129"]
        SW["SW1 / SW2 / SW3<br/>(EINT0 / EINT1 / EINT2)"] --> MCU1
        MCU1 --> LCD["20x4 LCD<br/>Dashboard"]
        MCU1 --> BUZ["Buzzer"]
        MCU1 --- CAN1["CAN Transceiver"]
    end

    subgraph WIN["WINDOW GLASS NODE (LPC2129)"]
        direction TB
        CAN2["CAN Transceiver"] --- MCU2["LPC2129"]
        MCU2 --> LEDS["8 LEDs<br/>Window Position"]
    end

    subgraph REV["REVERSE ALERT NODE (LPC2129)"]
        direction TB
        IR["GP2D12<br/>IR Distance Sensor"] --> MCU3["LPC2129 (ADC)"]
        CAN3["CAN Transceiver"] --- MCU3
    end

    CAN1 <--> BUS{{"CAN BUS<br/>CANH / CANL<br/>125 kbps"}}
    CAN2 <--> BUS
    CAN3 <--> BUS
```

<br>

---

# 🔁 CAN Message Flow

```mermaid
flowchart LR
    M["Main Node"] -- "0x101 Window command" --> W["Window Node"]
    W -- "0x201 Window status" --> M
    M -- "0x102 Reverse ON / OFF" --> R["Reverse Alert Node"]
    R -- "0x103 Distance (cm)" --> M
```

<br>

---

# 🏗 Node Overview

| Node | Role |
|------|------|
| 🚘 Main Node | Reads temperature, runs the LCD dashboard, handles switches, sends commands, receives replies |
| 🪟 Window Glass Control Node | Moves the window up or down in 8 steps and shows the position on 8 LEDs |
| 🚧 Reverse Alert Node | Measures distance with the GP2D12 sensor (5-sample ADC average) and reports it in cm |

<br>

---

# ⚙ Hardware Components

| Component | Qty | Used For |
|-----------|----:|----------|
| LPC2129 board with CAN transceiver | 3 | One per node |
| DS18B20 | 1 | Engine temperature |
| GP2D12 IR sensor | 1 | Obstacle distance |
| 20x4 LCD (JHD 204A) | 1 | Dashboard display |
| LEDs | 8 | Window position bar |
| Push buttons | 3 | Window and reverse control |
| Buzzer | 1 | Critical distance alert |

<br>

---

# 💻 Software Tools

| Tool | Purpose |
|------|---------|
| Keil uVision | Code, build and debug |
| Embedded C | Firmware language |
| Flash Magic (or any LPC2129 ISP tool) | Flashing the boards |
| Git | Version control |

<br>

---

# 📂 Folder Layout

```text
CAN_project/
│
├── MAIN_NODE/                  # Dashboard, LCD, switches, temperature
├── WINDOW_GLASS_CONTROL_NODE/  # Window simulation with LEDs
├── REVERSE_ALERT_NODE/         # GP2D12 distance measurement
├── images/                     # LCD output screenshots
├── README.md
├── LICENSE
└── .gitignore
```

<br>

---

# 📨 CAN Message Table

| ID | Direction | Data | Meaning |
|----|-----------|------|---------|
| `0x101` | Main ➜ Window | 0 / 1 / 2 | 0 = Stop, 1 = Up, 2 = Down |
| `0x102` | Main ➜ Reverse | 0 / 1 | 0 = Reverse OFF, 1 = Reverse ON |
| `0x103` | Reverse ➜ Main | 0 – 80 | Distance in cm |
| `0x201` | Window ➜ Main | state | Window status (alive / current state) |

<br>

---

# 🎛 Switch Controls

| Switch | Pin | Action |
|--------|-----|--------|
| SW1 (hold) | EINT0 (P0.16) | Window up |
| SW2 (hold) | EINT1 (P0.14) | Window down |
| SW3 | EINT2 (P0.15) | Reverse mode on / off |

<br>

---

# 🚀 Key Features

- ✅ Three-node distributed system over CAN
- ✅ Live engine temperature with four status levels
- ✅ Overheat warning screen at 90 °C and above
- ✅ Window up / down control with a level bar
- ✅ Reverse mode with four distance zones
- ✅ Buzzer alert in the critical zone
- ✅ Error screen when a node stops responding
- ✅ Automatic return to the dashboard after a fault

<br>

---

# 🌡 Temperature Levels

| Temperature | Status |
|-------------|--------|
| Below 40 °C | 🟢 NORMAL |
| 40 – 69 °C | 🟡 WARMING |
| 70 – 89 °C | 🟠 HIGH TEMP |
| 90 °C and above | 🔴 CRITICAL (overheat warning) |

<br>

---

# 🚧 Reverse Distance Zones

| Distance | Zone | LCD Message |
|----------|------|-------------|
| Above 50 cm | 🟢 SAFE | PATH CLEAR |
| 21 – 50 cm | 🟡 WARNING | OBJECT NEARBY |
| 11 – 20 cm | 🟠 DANGER | SLOW DOWN |
| 10 cm or less | 🔴 CRITICAL | STOP VEHICLE (buzzer) |

<br>

---

# 🖥 LCD Output Gallery

> 📸 All screens below are shown on the 20x4 LCD of the **Main Node**.

### 🏁 Startup and Dashboard

<table align="center">
<tr>
<th align="center">🚀 Startup Screen</th>
<th align="center">🌡 Dashboard (Normal)</th>
</tr>
<tr>
<td align="center"><img src="images/lcd_startup.png" alt="Startup screen" width="420"/></td>
<td align="center"><img src="images/lcd_dashboard_normal.png" alt="Dashboard normal" width="420"/></td>
</tr>
</table>

### 🪟 Window Control

<table align="center">
<tr>
<th align="center">⬆️ Window Opening (SW1 held)</th>
<th align="center">⬇️ Window Closing (SW2 held)</th>
</tr>
<tr>
<td align="center"><img src="images/lcd_window_open.png" alt="Window opening" width="420"/></td>
<td align="center"><img src="images/lcd_window_close.png" alt="Window closing" width="420"/></td>
</tr>
</table>

### 🚧 Reverse Mode

<table align="center">
<tr>
<th align="center">🟢 Safe Zone</th>
<th align="center">🟡 Warning Zone</th>
</tr>
<tr>
<td align="center"><img src="images/lcd_reverse_safe.png" alt="Reverse safe zone" width="420"/></td>
<td align="center"><img src="images/lcd_reverse_warning.png" alt="Reverse warning zone" width="420"/></td>
</tr>
<tr>
<th align="center">🟠 Danger Zone</th>
<th align="center">🔴 Critical Zone (buzzer ON)</th>
</tr>
<tr>
<td align="center"><img src="images/lcd_reverse_danger.png" alt="Reverse danger zone" width="420"/></td>
<td align="center"><img src="images/lcd_reverse_critical.png" alt="Reverse critical zone" width="420"/></td>
</tr>
</table>

### 🚨 Warnings

<table align="center">
<tr>
<th align="center">🔥 Engine Overheat (90 °C and above)</th>
<th align="center">⚠️ Node Error (example: window node)</th>
</tr>
<tr>
<td align="center"><img src="images/lcd_overheat.png" alt="Engine overheat warning" width="420"/></td>
<td align="center"><img src="images/lcd_error_window.png" alt="Window node error" width="420"/></td>
</tr>
</table>

<br>

---

# 🚨 Node Fault Handling

The Main Node sends a command and then waits for the matching reply. If the Window or Reverse node does not answer (node powered off, or CANH / CANL disconnected), the Main Node:

- Shows a node error message on the LCD
- Returns to the dashboard instead of waiting forever
- Keeps reading temperature and responding to the switches

```mermaid
flowchart TD
    A["Switch pressed"] --> B["Send CAN command"]
    B --> C{"Reply received?"}
    C -- "Yes" --> D["Continue window / reverse mode"]
    C -- "No" --> E["Show node error on LCD"]
    E --> F["Return to dashboard"]
    D --> G["Switch released / mode off"]
    G --> F
```

<br>

---

# ▶ How to Build and Run

1. Open the `.uvproj` file of each node in Keil uVision and build it.
2. Flash each node to its own LPC2129 board.
3. Connect all three boards to one CAN bus (CANH to CANH, CANL to CANL).
4. Power on every board. The Main Node shows the startup screen, then the dashboard.
5. Use SW1 / SW2 for the window and SW3 for reverse mode.

<br>

---

# 📈 Possible Improvements

- Interrupt-driven CAN reception
- Automatic reconnection when a node comes back
- CAN bus-off and error-passive monitoring
- Fault codes for each node
- CAN message logging

<br>

---

# 👩‍💻 Author

**Naseema Shaik**

Embedded Systems | Embedded C | LPC2129 | CAN Bus
