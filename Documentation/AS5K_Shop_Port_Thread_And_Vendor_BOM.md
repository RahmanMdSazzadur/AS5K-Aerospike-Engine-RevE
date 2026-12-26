# AS-5K Rev E — Shop-Ready Port/Thread Specs & Vendor Procurement BOM

This document turns the neutral `.STEP` files into a **quote-ready, shop-floor machining and procurement package** (no ambiguous hole callouts, no generic "O-ring" notes).

---

## 1. SAE AS5202 Straight-Thread O-Ring Ports & Boss Spotfaces

All fluid bosses are machined post-HIP/aging to **SAE AS5202 (formerly MS33649)** with **63 µin (`Ra 1.6 µm`) or better** on the 15° chamfered O-ring sealing seat, **32 µin (`Ra 0.8 µm`)** for LOX-wetted seats, and flat spotfaces perpendicular to the thread axis within `0.10 mm`:

| Port Tag / Part | Qty | AS5202 Dash | Thread (UNJF-3B) | Minor Bore / Drill (mm) | Spotface Ø (mm) | Min. Thread Depth (mm) | Seal / LOX Service |
|---|---:|---|---|---:|---:|---:|---|
| `Boss_LOX_Inlet` (Thrust Dome, `+11.25°`) | 1 | **AS5202-12** | `1-1/16"-12 UNJF-3B` | Ø12.0 thru to plenum | **Ø36.5** | 18.0 | **LOX 90 K** — PTFE/PCTFE or FFKM energized seal (NO hydrocarbon oil!) |
| `Boss_FuelIn_PosX/NegX` (Shroud, `±X, Z=15`) | 2 | **AS5202-10** | `7/8"-14 UNJF-3B` | Ø11.5 thru to collector | **Ø30.5** | 16.0 | **95% Ethanol** — FKM (Viton) or PTFE-encapsulated FKM |
| `Boss_SpikeCool_In/Out` (Thrust Dome, `±Y, Z=148`) | 2 | **AS5202-8** | `3/4"-16 UNJF-3B` | Ø8.0 thru to downcomer | **Ø26.5** | 14.5 | **95% Ethanol** — FKM / PTFE-FKM |
| `Boss_BaseBleed_Inlet` (Thrust Dome, `−X, Z=152`) | 1 | **AS5202-6** | `9/16"-18 UNJF-3B` | Ø8.0 thru to bore | **Ø21.0** | 12.5 | **GN₂ / Fuel-Rich Bleed** — FKM |
| `Boss_Pc1/Pc2` (Shroud, `−90°/−135°, Z=62`) | 2 | **AS5202-4** | `7/16"-20 UNJF-3B` | Ø2.5 tap / Ø9.5 c'bore | **Ø17.5** | 11.0 | **$P_c$ Transducers** — standoff ≥ 75 mm coil for thermal isolation |
| `Boss_DepowderPosY/NegY` (Shroud, `±Y, Z=15`) | 2 | **AS5202-4** | `7/16"-20 UNJF-3B` | Ø6.8 flush port | **Ø17.5** | 11.0 | **L-PBF Flush + Cap Plug** (lockwire hex plug `AN814-4D` or welded cap) |
| `Vent_InterSeal_Pos/Neg` (Dome, `45°/−135°`) | 2 | **AS5202-2** *(or open vent)* | `5/16"-24 UNJF-3B` | Ø2.5 L-drill | **Ø13.0** | 8.5 | **Leak-check port** (route overboard away from igniter; attach He sniffer for proof) |
| `Boss_Igniter` (Shroud, `+Y, Z=58, +25°`) | 1 | **M10×1.0-6H** | Metric fine ISO | Ø10.0 thru | **Ø22.0** | 14.0 | **Copper/Ni crush gasket** (sealed torque `18 N·m`) |

---

## 2. Structural Fastener Threads & Thread-Insert Callouts (Inconel 718 AMS 5663)

Because **tapping bare Inconel 718 causes galling and rapid tap breakage** during repeated hot-fire teardowns, specify **screw-thread inserts (STI)** on all reusable bolted joints:

| Joint / Location | Qty | Fastener Callout | Insert Spec (STI) | Engagement | Torque (Ag-Plated AMS 2410) | Notes |
|---|---:|---|---|---|---|---|
| **Main Flange** (`Shroud ↔ Dome`, BCD `Ø218`) | 16 | `ISO 4762 M8×30` IN718 (AMS 5663, 1200 MPa) | **Heli-Coil® M8×1.25-2D** (Nimonic 90 / IN X-750, dry-film Ag) or **Keensert® KNM8×1.25** | `2.0 × d` (`16 mm`) | **31.5 N·m** (star pattern: 30/70/100%) | **Never** reuse galled bolt; Krytox 240AC on threads only |
| **Spike Retention** (`Spike ↔ Dome`, BCD `Ø60`) | 8 | `ISO 4762 M6×70` IN718 (AMS 5663) | **Heli-Coil® M6×1.0-2D** (IN X-750, Ag-plated) | `2.0 × d` (`12 mm`) | **13.0 N·m** (star pattern: 30/70/100%) | Check thread protrusion zero interference w/ `Cut_SpikeTopCollect` |
| **Thrust-Stand Mount** (`Dome Top`, BCD `Ø116`) | 8 | `ISO 4762 M10×25` A286 / 17-4PH | **Heli-Coil® M10×1.5-1.5D** (304/316 SS or IN X-750) | `1.5 × d` (`15 mm`) | **45.0 N·m** | Load-cell interface flatness ≤ `0.02 mm` |
| **Base-Bleed Plug** (`Spike Base`, `Z=−85.9`) | 1 | Custom CNC `M22×1.0-6g` IN718 | Direct fine thread + `Ø2.5` spanner holes | `10 mm` | **20.0 N·m** + lockwire | Anti-seize: **pure Ni or Krytox** (NO copper near hot exhaust!) |

---

## 3. Commercial Off-The-Shelf (COTS) Vendor BOM & Representative Part Numbers

> *Verify final dimensional tolerance & dash-number availability against vendor datasheet before PO issue. Representative P/Ns reflect standard aerospace catalog series.*

| Item | Component | Qty | Critical Spec | Representative Vendor / Series P/N | Service / Finish |
|---|---|---:|---|---|---|
| 1 | **Outer Static Metal C-Seal** | 1 | Groove `R89.2–93.0 × 2.40 deep` (`ID 178.4 mm`, `CS 2.3 mm`, `Ra 0.4 µm`) | **Technetics / Helicoflex®** `H-CS-178.4-2.3-INX750-Ag` (or **Parker** Metal C-Seal `MSC-7023` series) | Inconel X-750 + `50–100 µm` **Ag plate** (LOX/hot side, single-use crush!) |
| 2 | **Inner Static Metal C-Seal** | 1 | Groove `R32.0–36.0 × 2.40 deep` (`ID 64.0 mm`, `CS 2.3 mm`, `Ra 0.4 µm`) | **Technetics / Helicoflex®** `H-CS-64.0-2.3-INX750-Ag` | Inconel X-750 + `50–100 µm` **Ag plate** (single-use crush!) |
| 3 | **Outer Fuel O-Ring** | 1 | Groove `R99.2–102.0 × 2.20 deep` (`ID ~198.4 mm`, `CS 2.62 mm`) | **AS568-167** (note: `AS568-156` in early rev notes is too small ID — verify **ID 177–200 mm**!) → **Parker / Trelleborg** `FEP/PFA-Encapsulated FKM`, **OR** custom **Viton® GF-600S** / `Kalrez® 6375` | Ethanol-compatible (`293–390 K`) |
| 4 | **Main Flange Bolts** | 16 | `ISO 4762 M8×30`, AMS 5663 Inconel 718, **Ag-plated AMS 2410** | **SPS Technologies / Howmet** `NAS1351` / `AMS 5663 SHCS M8×30-Ag` (or **McMaster-Carr** Alloy 718 + NADCAP Ag plate) | 31.5 N·m (order **32 pcs** — 100% spare set for teardowns) |
| 5 | **Spike Retention Bolts** | 8 | `ISO 4762 M6×70`, AMS 5663 Inconel 718, **Ag-plated AMS 2410** | **SPS / Howmet** `AMS 5663 SHCS M6×70-Ag` | 13.0 N·m (order **16 pcs** — 100% spare set) |
| 6 | **Surface-Gap Spark Igniter** | 1 | `M10×1.0`, `Ø9.7 mm` shank, Alumina/IN718, ≥ 50 bar rated | **Champion Aerospace** `CH307` / custom `M10×1.0` GOX-Ethanol Torch Igniter (recommended over bare spark plug!) | High-energy exciter `1–4 J`, `10–20 Hz` |
| 7 | **LOX Clean Grease (Assembly)** | 1 | Oxygen-compatible PFPE fluorinated grease (NASA-STD-6001) | **Chemours Krytox™ 240AC** (or **Fomblin® Y-L Vac**) | Threads & O-ring assembly ONLY (never hydrocarbon!) |
| 8 | **Chamber Pressure Transducers** | 2 | `0–60 bar` absolute, `1 kHz+` freq. response, `AS5202-4` | **Kulite® XTE-190 / XTL-190** or **Omega PX409** + `75 mm` SS pigtail | Redundant $P_c$ + chugging FFT monitoring |
| 9 | **Metal Skin Thermocouples** | 4 | Type K mineral-insulated grounded sheath `Ø1.0 mm` | **Omega® HKQSS-IM100G-150** | Spot-tacked outside shroud throat/barrel & spike boss |
| 10 | **AS5202 Hydraulic Plugs (Depowder)** | 2 | `AS5202-4` (`7/16"-20`), 316L/IN718 + FKM O-ring | **Swagelok / Parker** `SS-4-SAEO` / `4 HP5ON-S` + lockwire | Seal ±Y depowdering ports post-CT scan |

> [!WARNING]
> **Critical O-Ring Dash-Number Catch:** Early documentation referenced `AS568-156` (`ID 107.62 mm`) for the Outer Fuel O-Ring groove (`R99.2–102.0`, mean **`Ø201.2 mm`**). **Do NOT order AS568-156** — measure the exact CNC groove ID (`Ø198.4 mm`, width `2.80 mm`, depth `2.20 mm`) and order a **`Ø196–198 mm` ID × `2.62 mm` CS PTFE-encapsulated FKM O-ring** (e.g., `AS568-174` / metric `196×2.5` or `198×2.62` custom)!
