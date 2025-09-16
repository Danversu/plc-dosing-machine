# ⚗️ PLC Project – Dosing Machine

A practical **industrial automation project** simulating a **Liquid Dosing Machine** – widely used in food, chemical, and pharmaceutical industries.  
Implemented in **CODESYS** with **Ladder Logic + Structured Text**.  

---

## ⚙️ System Overview
- **Motor + Conveyor** → Moves containers into filling position  
- **Pump Actuator** → Dispenses liquid into container  
- **Sensors** → Detect container presence, measure level  
- **Safety** → Overload protection, emergency stop  

---

## 🖥️ PLC Logic
1. Container arrives → detected by sensor.  
2. Conveyor stops, pump starts → fills container.  
3. Filling stops when level sensor is triggered.  
4. Pump turns off, conveyor restarts → next container.  
5. Emergency stop or overload → halts entire process.  

---

## 🔑 Inputs & Outputs

| Signal | Type | Description |
|--------|------|-------------|
| `Start` | BOOL | Start push button |
| `Stop` | BOOL | Stop push button |
| `EMGC` | BOOL | Emergency stop |
| `Conveyor_Sensor` | BOOL | Detects container presence |
| `Level_Sensor` | BOOL | Detects fill level |
| `Pump_Actuator` | BOOL | Controls liquid pump |
| `Conveyor_Motor` | BOOL | Drives conveyor |
| `Overload` | BOOL | Protects motor/pump |

---

## 📜 Example Code (Structured Text)

```pascal
PROGRAM PLC_PRG
VAR
    Start, Stop, EMGC : BOOL;
    Conveyor_Sensor, Level_Sensor, Overload : BOOL;
    Pump_Actuator, Conveyor_Motor : BOOL;
END_VAR

// Start sequence
IF Start AND NOT EMGC THEN
    Conveyor_Motor := TRUE;
END_IF;

// Stop / safety logic
IF Stop OR EMGC OR Overload THEN
    Conveyor_Motor := FALSE;
    Pump_Actuator := FALSE;
END_IF;

// Filling process
IF Conveyor_Sensor AND NOT Level_Sensor THEN
    Conveyor_Motor := FALSE;   // stop conveyor
    Pump_Actuator := TRUE;     // start filling
END_IF;

IF Level_Sensor THEN
    Pump_Actuator := FALSE;    // stop pump when full
    Conveyor_Motor := TRUE;    // restart conveyor
END_IF;
