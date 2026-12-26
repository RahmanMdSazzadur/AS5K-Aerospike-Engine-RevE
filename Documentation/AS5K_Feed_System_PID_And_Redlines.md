# AS-5K Rev E — Test-Stand Feed System P&ID, Valve Timing & Abort Redlines

Designed for **pressure-fed LOX (90 K) / 95% Ethanol (293 K)** hot-fire testing at **$P_c = 30.0\text{ bar}$ nominal (5,000 N SL)** using the **Fluent-validated Rev E 2-pass series cooling loop** (`ΔP_regen ≈ 8.6 bar`, `T_exit ≈ 364 K`).

---

## 1. Piping & Instrumentation Diagram (P&ID)

```mermaid
flowchart LR
    GN2["GN2 Pressurant\n(200 bar Bottle -> Dome Reg)"]
    PURGE["GN2 Purge Bank\n(15 bar Regulated)"]

    subgraph LOX_SIDE["LOX Run Line (90 K, 40 bar Tank, Stainless 316L LOX-Cleaned)"]
        LT["LOX Tank\n40 bar"] --> LV1["MV-LOX\n(Cryo Ball / Pneumatic\nFail-Closed)"]
        LV1 --> LF1["10 µm Sintered\nFilter"]
        LF1 --> CVL["Cavitating Venturi\n(1.375 kg/s Lock)"]
        CVL --> LPT["PT-LOX / TT-LOX\n(Manifold Inlet)"]
        LPT --> AS12["AS5202-12\nLOX Plenum"]
    end

    subgraph FUEL_SIDE["95% Ethanol Run Line (293 K, 48 bar Tank, 2-Pass Series Regen!)"]
        FT["Ethanol Tank\n48 bar"] --> FV1["MV-FUEL\n(Pneumatic Ball\nFail-Closed)"]
        FV1 --> FF1["25 µm Filter"]
        FF1 --> CVF["Cavitating Venturi\n(1.022 kg/s Lock)"]
        CVF --> FPT1["PT-F1 / TT-F1\n(Inlet ~44.6 bar)"]
        FPT1 --> SH["Outer Shroud\n72-ch 2-Pass Series\n(ΔP ~3.1 bar, +35 K)"]
        SH --> SP["Central Spike\n60/30-ch 2-Pass Series\n(ΔP ~4.0 bar, +35 K)"]
        SP --> FPT2["PT-F2 / TT-F2\n(Outlet ~36 bar, ~364 K)"]
        FPT2 --> INJ["EDM Injector Ring\n(ΔP = 6.0 bar -> Pc 30 bar)"]
    end

    GN2 --> LT
    GN2 --> FT
    PURGE -->|"PV-LOX (Check Valve)"| LPT
    PURGE -->|"PV-FUEL (Check Valve)"| INJ
    PURGE -->|"PV-BLEED (1.8% = 0.042 kg/s)"| BB["AS5202-6\nBase Bleed Bore"]

    subgraph IGN["Torch / Spark Igniter"]
        IG["GOX / Eth Torch\n+ Spark Exciter"] --> CH["Annular Chamber\n(Pc = 30 bar, PT-Pc1/Pc2)"]
    end

    AS12 --> CH
    INJ --> CH
    BB --> CH
```

---

## 2. Pressure Budget & Cavitating Venturi Sizing (Rev E Series Loop)

| Station | LOX Leg (`1.375 kg/s`, $\rho = 1,141\text{ kg/m}^3$) | 95% Ethanol Leg (`1.022 kg/s`, $\rho = 789\text{ kg/m}^3$) | Margin / Check |
|---|---:|---:|---|
| **Run Tank Pressure** | **40.0 bar** | **48.0 bar** | PRV set: LOX 46 bar / Fuel 55 bar |
| **Main Valve + Filter + Line ΔP** | 1.5 bar | 1.4 bar | ≤ 1.5 bar w/ 1/2"–3/4" OD tube |
| **Cavitating Venturi (min 15% ΔP)** | **2.5 bar** *(throat $\approx \mathbf{\varnothing 4.8\text{ mm}}$)* | **2.0 bar** *(if used; omit or boost tank to 51 bar!)* | Decouples feed from chugging |
| **Regen Cooling Loop ΔP (Fluent)** | — *(no regen)* | **8.6 bar** *(3.1 Shroud + 4.0 Spike + 1.5 ducts)* | Validated in Fluent 3ddp |
| **EDM Injector ΔP** | **6.0 bar** (`20% Pc`) | **6.0 bar** (`20% Pc`) | Chugging stiffness PASS |
| **Nominal Chamber Pressure ($P_c$)** | **30.0 bar** | **30.0 bar** | **LOX: 40.0 = 30+6+1.5+2.5 ✓**<br>**Eth: 48.0 ≥ 30+6+8.6+1.4 = 46.0 ✓** *(+2 bar reserve!)* |

> **Important Hydraulic Note:** With a **48.0 bar** ethanol tank and the **8.6 bar** Rev E series regen loop, total steady-state pressure drop leaves **2.0 bar** margin (before adding a cavitating venturi). If using a **cavitating venturi** on the ethanol leg (which needs ~15% = `~6–7 bar` ΔP to lock!), **raise ethanol tank pressure to `52–54 bar`** (still safely below the jacket's `78 bar` proof / `52 bar` MEOP — bump proof to `81 bar` if operating at `54 bar`!) **OR** replace the ethanol venturi with a **Coriolis flowmeter + calibrated orifice plate** (`ΔP = 1.5 bar`) and keep tank at **`48 bar`**.

---

## 3. Automated Hot-Fire Valve Timing Sequence (Typical 3.0 s Checkout Burn)

| Time `t` (s) | Action | Verification Gate / Physics Purpose |
|---:|---|---|
| **`T − 10.0`** | Open `PV-LOX` & `PV-FUEL` (GN₂ purge `15 bar`), open `PV-BLEED` (`1.8%`) | Sweep moisture/air; confirm `PT-Pc1/2` baseline `1.01 bar`, He/GN₂ leak clear |
| **`T − 2.0`** | Close `PV-FUEL`, verify tank pressures (`LOX 40 bar`, `Fuel 48 bar`) | Hold `PV-LOX` open until `T − 0.10 s` to prevent fuel backflow into LOX |
| **`T − 0.60`** | **Command `MV-FUEL` OPEN** (fuel-rich regen pre-fill & chill) | Wait for `PT-F2` (regen outlet) rise > `10 bar` confirming full liquid prime! |
| **`T − 0.25`** | **Spark/Torch Igniter ON** (GOX/Eth pilot torch verified) | Confirm igniter chamber pressure / UV flame sensor `OK` |
| **`T − 0.05`** | Close `PV-LOX` purge | Avoid trapping GN₂ slug at ignition |
| **`T + 0.00`** | **Command `MV-LOX` OPEN** (ramp 100–150 ms) | Ignition light-off (`PT-Pc1/2` jumps > `15 bar` within `150 ms`!) |
| **`T + 0.25`** | Igniter OFF; monitor steady-state ($P_c = 30\text{ bar}$, $F = 5.0\text{ kN}$) | Verify $T_{\text{cool,out}} < 380\text{ K}$, $T_{\text{skin}} < 650\text{ K}$, `MR ≈ 1.40` |
| **`T + 3.00`** | **Command `MV-LOX` CLOSED** (100 ms fuel-rich shutdown lead!) | Avoids oxygen-rich spike / metal combustion on spike & shroud! |
| **`T + 3.08`** | Open `PV-LOX` (15 bar GN₂ purge) | Flush residual LOX from manifold & EDM LOX orifices |
| **`T + 3.25`** | **Command `MV-FUEL` CLOSED**, open `PV-FUEL` (GN₂ purge) | Post-fire ethanol quench prevents soak-back film boiling! |
| **`T + 15.0`** | Close `PV-LOX`, `PV-FUEL`, `PV-BLEED` → Safe stand | Visual + borescope inspection before next progressive burn (0.5 → 2 → 5 → 15 s) |

---

## 4. Automated Hard Abort Redlines (PLC / LabVIEW @ ≥ 200 Hz)

Any single redline held for **> 50 ms** (after `T + 0.25 s` startup mask where noted) immediately executes **Emergency Shutdown** (`MV-LOX` FAIL-CLOSED → `80 ms` delay → `MV-FUEL` FAIL-CLOSED → ALL GN₂ purges OPEN):

| Sensor / Channel | Nominal | Warning (Yellow) | **Hard Abort (Red)** | Failure Mode Protected |
|---|---:|---:|---:|---|
| **`PT-Pc1 / PT-Pc2`** (High $P_c$) | 30.0 bar | > 33.5 bar | **> 36.0 bar** (MEOP) | Overpressure / hard start / throat blockage |
| **`PT-Pc1 / PT-Pc2`** (Low / Fail-to-Ignite) | 30.0 bar | < 26.0 bar | **< 15.0 bar** @ `T+0.20 s` (or < 22 bar steady) | Failed ignition / unburned propellant pooling |
| **`PT-Pc` RMS (50–300 Hz band)** | < 0.5 bar | > 1.5 bar (`5% Pc`) | **> 3.0 bar (`10% Pc`)** | Low-frequency chugging instability |
| **`PT-Pc1 − PT-Pc2`** (Sensor Disagreement) | 0 bar | > 1.5 bar | **> 3.5 bar** | Port clog / failed transducer |
| **`PT-F2`** (Regen Outlet Pressure) | ~36 bar | < 32 bar | **< 30 bar** (or `ΔP > 14 bar`) | Boiling vapor lock / channel blockage / shroud leak |
| **`TT-F2`** (Coolant Exit Temp) | ~364 K | > 410 K | **> 445 K** *(60 K below `T_sat`)* | Approaching film boiling / DNB burnout |
| **`PT-F1` Tank Decay / Runaway** | 48 bar | < 44 bar | **< 41 bar** | Fuel-starved oxygen-rich runaway (`MR >> 1.65`) |
| **`TC-Shroud / TC-Spike`** (External Skin) | < 420 K | > 580 K | **> 680 K** | Internal wall burn-through / TBC spall |
| **`Load Cell` Thrust** | 5,000 N | < 4,200 N | **> 6,000 N** or **< 3,000 N** | Off-nominal combustion / nozzle anomaly |
| **Inter-Seal Vent `PT-Vent`** | 1.01 bar | > 1.5 bar | **> 3.0 bar** | Primary Metal C-seal failure (LOX/Fuel mix risk!) |
