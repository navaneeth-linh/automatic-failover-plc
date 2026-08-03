# automatic-failover-plc

PLC Ladder Logic program for an **Automatic Pump Failover System** — simulated and tested in **CODESYS V3.5 SP22 Patch 2**. When the primary pump (Pump 1) trips on overload, the system automatically switches to the secondary pump (Pump 2) without any manual intervention, ensuring continuous operation.

---

## 📸 Screenshots

| Ladder Logic (PLC_PRG) | CODESYS Visualization (HMI) |
|---|---|
| ![Ladder](images/ladder_logic.png) | ![Visualization](images/visualization.png) |

---

## ⚙️ System Overview

| Parameter | Detail |
|---|---|
| Platform | CODESYS V3.5 SP22 Patch 2 |
| Language | Ladder Diagram (LD) |
| Mode | Simulation (no physical hardware) |
| Program | PLC_PRG |
| Total Rungs | 11 |

---

## 📋 Variable Table

### Inputs

| Variable | Type | Description |
|---|---|---|
| `START` | BOOL | Machine start pushbutton |
| `STOP` | BOOL | Machine stop pushbutton |
| `E_STOP` | BOOL | Emergency stop (safety interlock) |
| `PUMP1_OVERLOAD` | BOOL | Pump 1 overload fault signal |
| `PUMP2_OVERLOAD` | BOOL | Pump 2 overload fault signal |
| `LOW_LEVEL` | BOOL | Low level sensor — triggers pump demand |
| `HIGH_LEVEL` | BOOL | High level sensor — stops pump demand |

### Internal / Flags

| Variable | Type | Description |
|---|---|---|
| `MACHINE_RUN` | BOOL | Machine running internal coil (latched) |
| `MACHINE_OK` | BOOL | Safety interlock — all faults clear |
| `NEED_WATER` | BOOL | Pump demand flag (level control SR) |
| `PUMP1_AVAILABLE` | BOOL | Pump 1 fault-free flag |
| `PUMP2_AVAILABLE` | BOOL | Pump 2 fault-free flag |
| `RUN_PUMP1` | BOOL | Internal command to start Pump 1 |
| `RUN_PUMP2` | BOOL | Internal command to start Pump 2 (failover) |
| `DIS` | BOOL | Branching helper bit |

### Outputs

| Variable | Type | Description |
|---|---|---|
| `PUMP_1` | BOOL | Primary pump output |
| `PUMP_2` | BOOL | Secondary (failover) pump output |
| `PUMP1_FAULT_LAMP` | BOOL | Pump 1 fault indicator lamp |
| `PUMP2_FAULT_LAMP` | BOOL | Pump 2 fault indicator lamp |
| `CRITICAL_FAULT` | BOOL | Both pumps faulty — critical alarm |

---

## 🔢 Rung-by-Rung Logic

| Rung | Logic | Description |
|---|---|---|
| 1 | `START` → `MACHINE_RUN` (latched, `STOP` NC) | Start/stop latch for machine run |
| 2 | `E_STOP` NC + `PUMP1_OVERLOAD` NC + `PUMP2_OVERLOAD` NC → `MACHINE_OK` | Safety interlock — all faults must be clear |
| 3 | `LOW_LEVEL` → `NEED_WATER` (latched, `HIGH_LEVEL` NC) | Level SR — pump demand ON at low, OFF at high |
| 4 | `PUMP1_OVERLOAD` NC → `PUMP1_AVAILABLE` | Pump 1 available only if no overload |
| 5 | `PUMP2_OVERLOAD` NC → `PUMP2_AVAILABLE` | Pump 2 available only if no overload |
| 6 | `MACHINE_OK` + `MACHINE_RUN` + `NEED_WATER` + `PUMP1_AVAILABLE` → `RUN_PUMP1` | Run Pump 1 when all conditions met |
| 7 | `MACHINE_RUN` + `NEED_WATER` + `PUMP1_AVAILABLE` NC + `PUMP2_AVAILABLE` → `RUN_PUMP2` | Failover — run Pump 2 only when Pump 1 unavailable |
| 8 | `RUN_PUMP1` → `PUMP_1` / `RUN_PUMP2` → `PUMP_2` | Output coils for both pumps |
| 9 | `PUMP1_OVERLOAD` → `PUMP1_FAULT_LAMP` | Pump 1 fault lamp |
| 10 | `PUMP2_OVERLOAD` → `PUMP2_FAULT_LAMP` | Pump 2 fault lamp |
| 11 | `PUMP1_OVERLOAD` + `PUMP2_OVERLOAD` → `CRITICAL_FAULT` | Critical alarm when both pumps fail |

---

## 🔄 Failover Logic Flow

```
START pressed
    └── MACHINE_RUN latched
            └── MACHINE_OK (E_STOP + overloads clear)
                    └── LOW_LEVEL triggers NEED_WATER
                            ├── PUMP1 available? → RUN PUMP_1 (primary)
                            └── PUMP1 faulty?   → RUN PUMP_2 (failover)
                                    └── Both faulty? → CRITICAL_FAULT alarm
```

---

## 🖥️ CODESYS Visualization

The built-in HMI visualization panel includes:

| Element | Type | Function |
|---|---|---|
| MACHINE OK | Indicator lamp | Shows safety interlock status |
| MACHINE RUN | Indicator lamp | Shows machine running state |
| PUMP1 / PUMP2 | Indicator lamps | Shows which pump is active |
| START / STOP | Pushbuttons | Machine start and stop |
| E_STOP | Pushbutton | Emergency stop |
| PUMP1_OVERLOAD / PUMP2_OVERLOAD | Pushbuttons | Simulate overload faults |
| LOW_LEVEL_SENSOR / HIGH_LEVEL_SENSOR | Pushbuttons | Simulate tank level |
| PUMP1 OVERLOAD / PUMP2 OVERLOAD | Fault lamps | Individual pump fault indicators |
| BOTH PUMP FAULTY | Fault lamp | Critical fault indicator |

---

## 🚀 How to Run (Simulation)

1. Open `Automatic_Failover_V1.project` in **CODESYS V3.5**
2. Go to **Build → Build** (or press F11)
3. Click **Online → Simulate**
4. Click **Online → Login** then **Debug → Start**
5. Open the **Visualization** tab
6. Use the buttons to simulate: START → trigger LOW_LEVEL → observe PUMP_1 running → trigger PUMP1_OVERLOAD → observe automatic switch to PUMP_2

---

## 📁 File Structure

```
automatic-failover-plc/
├── Automatic_Failover_V1.project   # CODESYS project file
├── images/
│   ├── ladder_logic.png            # Ladder diagram screenshot
│   └── visualization.png           # CODESYS HMI visualization screenshot
└── README.md
```

---

## 👤 Author

**S Navaneeth Krishna**
B.Tech EEE — Muthoot Institute of Science and Technology (MITS), Kerala
[GitHub](https://github.com/navaneeth-linh) · [LinkedIn](https://www.linkedin.com/in/navaneeth-linh)

---

## 📌 Tags

`PLC` `CODESYS` `LadderLogic` `AutomaticFailover` `PumpControl` `IndustrialAutomation` `EEE` `Simulation` `SCADA` `ElectricalEngineering`
