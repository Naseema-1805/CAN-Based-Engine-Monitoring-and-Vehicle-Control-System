# CAN-Based Engine Monitoring & Vehicle Control System

![MCU](https://img.shields.io/badge/MCU-LPC2129-blue)
![Protocol](https://img.shields.io/badge/Protocol-CAN%202.0B%20%7C%20125%20kbps-green)
![IDE](https://img.shields.io/badge/IDE-Keil%20uVision-orange)
![Language](https://img.shields.io/badge/Language-Embedded%20C-lightgrey)

A distributed automotive ECU network built on **three NXP LPC2129 (ARM7TDMI-S) microcontrollers** communicating over an **ISO 11898 CAN bus at 125 kbps**. A Main Node acts as the instrument cluster, monitors engine temperature, and supervises a Window Glass Control Node and a Reverse Alert Node, with **active node-failure detection and automatic dashboard recovery**.

---

## Table of Contents

1. [System Overview](#system-overview)
2. [System Architecture](#system-architecture)
3. [Node Connection Diagrams](#node-connection-diagrams)
4. [Pin Connections](#pin-connections)
5. [CAN Communication Protocol](#can-communication-protocol)
6. [Fault Detection](#fault-detection)
7. [Hardware Requirements](#hardware-requirements)
8. [Repository Structure](#repository-structure)
9. [Build and Flash](#build-and-flash)
10. [Author](#author)

---

## System Overview

| Node | Role | Responsibility |
|------|------|----------------|
| **Main Node** (ECU 1) | Master instrument cluster | Drives the 20x4 LCD, samples engine temperature from a DS18B20, reads the window and reverse switches, supervises CAN response timeouts, and shows error screens when a node disconnects |
| **Window Glass Control Node** (ECU 2) | Body control | Moves the window across 8 position levels shown on LEDs, supporting single-tap steps, continuous press-and-hold, and end-of-travel protection |
| **Reverse Alert Node** (ECU 3) | Parking proximity | Reads the Sharp GP2D12 IR sensor through the ADC using a 20-sample trimmed-mean filter, a digital low-pass filter, and deadband hysteresis |

**Key specifications**

| Item | Value |
|------|-------|
| Microcontroller | NXP LPC2129, ARM7TDMI-S @ 60 MHz |
| Crystal | 12.0 MHz |
| Bus | CAN 2.0B, ISO 11898, 125 kbps |
| Bit timing | PCLK 15 MHz, BRP = 11, TSEG1 = 6, TSEG2 = 1 |
| Transceiver | MCP2551 (one per node) |
| Display | 20x4 HD44780 LCD |
| Sensors | DS18B20 (1-Wire), GP2D12 (analog IR) |

---

## System Architecture

```text
┌────────────────────────────────────────────────┐  ┌────────────────────────────┐  ┌────────────────────────────┐
│               MAIN NODE (ECU 1)                │  │ WINDOW GLASS NODE (ECU 2)  │  │ REVERSE ALERT NODE (ECU 3) │
│                                                │  │                            │  │                            │
│ ┌───────────┐   ┌───────────┐   ┌───────────┐  │  │      ┌───────────────┐     │  │      ┌───────────────┐     │
│ │  DS18B20  │   │ Switches  │   │ 20x4 LCD  │  │  │      │8-Level LED Bar│     │  │      │    GP2D12     │     │
│ │ (1-Wire)  │   │SW1/SW2/SW3│   │  HD44780  │  │  │      │ (Active LOW)  │     │  │      │   IR Sensor   │     │
│ └───────────┘   └───────────┘   └───────────┘  │  │      └───────────────┘     │  │      └───────────────┘     │
│       │               │               ▲        │  │              ▲             │  │              │             │
│       │ P0.22         │ P0.14-P0.16   │        │  │              │ P0.0-P0.7   │  │              │ P0.27/AD0.0 │
│       │               │    P0.0-P0.10 │        │  │              │             │  │              │             │
│       ▼               ▼               │        │  │              │             │  │              ▼             │
│ ┌─────────────────────────────────────┴─────┐  │  │      ┌───────┴───────┐     │  │      ┌───────────────┐     │
│ │                  LPC2129                  │  │  │      │    LPC2129    │     │  │      │    LPC2129    │     │
│ │                ARM7TDMI-S                 │  │  │      │  ARM7TDMI-S   │     │  │      │  ARM7TDMI-S   │     │
│ │            CAN1 | GPIO | EINT             │  │  │      │  CAN1 | GPIO  │     │  │      │  CAN1 | ADC   │     │
│ └───────────────────────────────────────────┘  │  │      └───────────────┘     │  │      └───────────────┘     │
│                     │   ▲                      │  │            │   ▲           │  │            │   ▲           │
│          TD1 P0.24  │   │ RD1 P0.25            │  │ TD1 P0.24  │   │ RD1 P0.25 │  │ TD1 P0.24  │   │ RD1 P0.25 │
│                     ▼   │                      │  │            ▼   │           │  │            ▼   │           │
│               ┌───────────────┐                │  │      ┌───────────────┐     │  │      ┌───────────────┐     │
│               │    MCP2551    │                │  │      │    MCP2551    │     │  │      │    MCP2551    │     │
│               │CAN Transceiver│                │  │      │CAN Transceiver│     │  │      │CAN Transceiver│     │
│               └───────────────┘                │  │      └───────────────┘     │  │      └───────────────┘     │
│                 │           │                  │  │        │           │       │  │        │           │       │
└─────────────────┼───────────┼──────────────────┘  └────────┼───────────┼───────┘  └────────┼───────────┼───────┘
             CANH │           │ CANL                    CANH │           │ CANL         CANH │           │ CANL
                  │           │     CANH (High)              │           │                   │           │
      ┌───────────┴───────────┼──────────────────────────────┴───────────┼───────────────────┴───────────┼─────┐
   ┌──┴──┐                    │                                          │                               │  ┌──┴──┐
   │120 Ω│                    │                                          │                               │  │120 Ω│
   └──┬──┘                    │                                          │                               │  └──┬──┘
      └───────────────────────┴──────────────────────────────────────────┴───────────────────────────────┴─────┘
                                    CANL (Low)

CAN BUS  |  125 kbps  |  CAN 2.0B (ISO 11898)  |  Differential pair CANH / CANL  |  120 Ω termination at both ends
```

---

## Node Connection Diagrams

### Main Node

```mermaid
%%{init: {"flowchart": {"curve": "linear"}}}%%
flowchart LR
    DS["DS18B20"] -- "1-Wire DQ<br/>P0.22" --> MCU["LPC2129<br/>Main Node"]
    SW1["Window UP"] -- "P0.16 / EINT0" --> MCU
    SW2["Window DOWN"] -- "P0.14 / EINT1" --> MCU
    SW3["Reverse Gear"] -- "P0.15 / EINT2" --> MCU
    MCU -- "D0-D7: P0.0-P0.7<br/>EN: P0.8, RS: P0.9, RW: P0.10" --> LCD["20x4 LCD"]
    MCU <-- "TD1 P0.24 / RD1 P0.25" --> TR["MCP2551"]
    TR <-- "CANH / CANL" --> BUS["CAN Bus"]
```

### Window Glass Control Node

```mermaid
%%{init: {"flowchart": {"curve": "linear"}}}%%
flowchart LR
    MCU["LPC2129<br/>Window Node"] -- "P0.0 - P0.7" --> LEDS["8-Level LED Bar<br/>(Active LOW)"]
    MCU <-- "TD1 P0.24 / RD1 P0.25" --> TR["MCP2551"]
    TR <-- "CANH / CANL" --> BUS["CAN Bus"]
```

### Reverse Alert Node

```mermaid
%%{init: {"flowchart": {"curve": "linear"}}}%%
flowchart LR
    IR["GP2D12<br/>IR Sensor"] -- "Vo (analog)<br/>P0.27 / AD0.0" --> MCU["LPC2129<br/>Reverse Node"]
    MCU <-- "TD1 P0.24 / RD1 P0.25" --> TR["MCP2551"]
    TR <-- "CANH / CANL" --> BUS["CAN Bus"]
```

---

## Pin Connections

### Main Node (Master ECU)

| LPC2129 Pin | Peripheral | Peripheral Pin / Function | Description |
|-------------|------------|---------------------------|-------------|
| P0.0 – P0.7 | 20x4 LCD | D0 – D7 | 8-bit parallel data bus (mask `0xFF`) |
| P0.8 | 20x4 LCD | EN (Enable) | Active-high strobe pulse |
| P0.9 | 20x4 LCD | RS (Register Select) | 0 = command, 1 = data |
| P0.10 | 20x4 LCD | RW (Read / Write) | 0 = write (tied to GND / low) |
| P0.22 | DS18B20 | DQ (data) | 1-Wire line with 4.7 kΩ pull-up to +5 V |
| P0.16 (EINT0) | Window UP pushbutton | Terminal 1 | Active LOW, single tap or continuous hold |
| P0.14 (EINT1) | Window DOWN pushbutton | Terminal 1 | Active LOW, single tap or continuous hold |
| P0.15 (EINT2) | Reverse gear switch | Terminal 1 | Active LOW, reverse engage |
| P0.24 (TD1) | MCP2551 | TXD (pin 1) | CAN controller 1 transmit |
| P0.25 (RD1) | MCP2551 | RXD (pin 4) | CAN controller 1 receive |

### Window Glass Control Node

| LPC2129 Pin | Peripheral | Function | Description |
|-------------|------------|----------|-------------|
| P0.0 – P0.7 | Window position LED bar | LED 0 – LED 7 | 8-level position indicator (active LOW) |
| P0.24 (TD1) | MCP2551 | TXD | CAN transmit |
| P0.25 (RD1) | MCP2551 | RXD | CAN receive |

### Reverse Alert Node

| LPC2129 Pin | Peripheral | Function | Description |
|-------------|------------|----------|-------------|
| P0.27 (AD0.0 / AIN0) | Sharp GP2D12 | Vo (analog out) | 10-bit ADC, 20-sample trimmed-mean filter with hysteresis |
| P0.24 (TD1) | MCP2551 | TXD | CAN transmit |
| P0.25 (RD1) | MCP2551 | RXD | CAN receive |

### MCP2551 Transceiver to Bus (all nodes)

| MCP2551 Pin | Connects To |
|-------------|-------------|
| TXD (pin 1) | LPC2129 TD1 (P0.24) |
| RXD (pin 4) | LPC2129 RD1 (P0.25) |
| CANH | Bus CANH |
| CANL | Bus CANL |
| VDD / VSS | +5 V / common ground |

---

## CAN Communication Protocol

| CAN ID | Frame | DLC | Source | Destination | Payload | Timeout / Handling |
|--------|-------|----:|--------|-------------|---------|--------------------|
| `0x101` | Data | 1 | Main Node | Window Node | `0x01` = UP, `0x02` = DOWN | 500 ms response timeout |
| `0x102` | Data | 1 | Main Node | Reverse Node | `0x01` = ENABLE, `0x00` = DISABLE | Activates / deactivates reverse proximity sensing |
| `0x103` | Data | 2 | Reverse Node | Main Node | Byte 0: filtered distance (cm)<br/>Byte 1: zone ID (1..4) | 800 ms watchdog with automatic recovery |
| `0x201` | Data | 2 | Window Node | Main Node | Byte 0: level (0..8)<br/>Byte 1: percentage (0..100 %) | Acknowledges exact window position |

---

## Fault Detection

The Main Node runs a software watchdog on every node it depends on.

- A window command that gets no reply within **500 ms** raises a Window Module fault.
- Missing distance frames for **800 ms** while reverse mode is active raise a Reverse Radar fault.
- On a fault the Main Node shows a dedicated node-error screen, then returns to the dashboard automatically, with no restart needed.
- The dashboard also reports an offline ECU and a DS18B20 (1-Wire) sensor fault.

```mermaid
%%{init: {"flowchart": {"curve": "linear"}}}%%
flowchart TD
    A["Switch pressed"] --> B["Send CAN command"]
    B --> C{"Reply within timeout?"}
    C -- "Yes" --> D["Continue window / reverse operation"]
    C -- "No" --> E["Show node error screen"]
    E --> F["Return to dashboard"]
    D --> G["Switch released / mode off"]
    G --> F
```

---

## Hardware Requirements

| Component | Qty |
|-----------|----:|
| NXP LPC2129 development board | 3 |
| MCP2551 CAN transceiver | 3 |
| DS18B20 temperature sensor | 1 |
| 4.7 kΩ pull-up resistor (DS18B20) | 1 |
| Sharp GP2D12 IR distance sensor | 1 |
| 20x4 HD44780 LCD | 1 |
| LEDs (window position) | 8 |
| Push buttons / switches | 3 |
| 120 Ω resistors (bus termination) | 2 |

---

## Repository Structure

```text
CAN_project/
├── MAIN_NODE/                   # Instrument cluster, LCD, switches, temperature, watchdog
├── WINDOW_GLASS_CONTROL_NODE/   # 8-level window control with LED indication
├── REVERSE_ALERT_NODE/          # GP2D12 ADC measurement and filtering
├── README.md
└── .gitignore
```

---

## Build and Flash

1. Open the `.uvproj` / `.uvprojx` file of each node in **Keil uVision** and build it.
2. Flash each build to its own LPC2129 board (for example with Flash Magic).
3. Wire the three boards to one CAN bus: CANH to CANH, CANL to CANL, common ground, with 120 Ω termination at both ends.
4. Power all boards and run the system.

### Flashing with Flash Magic

1. Build the project in Keil uVision so it generates the `.hex` file.
2. Connect the LPC2129 board to the PC through the serial (UART0) port and put the board in ISP (bootloader) mode.
3. Open **Flash Magic** and select the device **LPC2129**, the correct **COM port**, and the baud rate. Set the oscillator frequency to **12.0 MHz**.
4. Browse to the node's `.hex` file and tick **Erase blocks used by Hex file**.
5. Click **Start** to program the board, then return the board to run mode and reset it.
6. Repeat for the other two nodes.

---

## Author

**Naseema Shaik**

Embedded Systems | Embedded C | ARM7 | CAN Protocol | Linux
