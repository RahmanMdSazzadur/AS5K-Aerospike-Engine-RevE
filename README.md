# AS-5K Rev E — Annular Regeneratively Cooled Aerospike Rocket Engine

**Author:** Md Sazzadur Rahman  
**Institution:** LUT University — Energy Technology

Manufacturing-ready CAD assembly, print-ready L-PBF blanks, ISO A2 engineering drawings (`S01`–`S10`), shop BOM & P&ID, and **Ansys 2025 R2** FEA & CFD validation for a **5 kN LOX / 95% Ethanol** pressure-fed annular aerospike rocket engine (`Pc = 30 bar`, `78 bar` hydrostatic proof, `26.18 kg` dry mass, fits standard `250 × 250 mm` L-PBF build plate in Inconel 718 AMS 5663).

---

## Interactive 3D Models (Rev E)

All active **Rev E** 3D CAD & mesh files are right in [`3D_Models_RevE/`](./3D_Models_RevE/) (plus every individual `.step` part & L-PBF blank inside [`RFQ_Release_Package/`](./RFQ_Release_Package/)):
- **Interactive GitHub 3D View (`.stl`, `7.2 MB`):** [AS5K_Aerospike_Engine_RevE_3D_Validated.stl](./3D_Models_RevE/AS5K_Aerospike_Engine_RevE_3D_Validated.stl)
- **Full Assembly B-Rep (`.step`, `14.5 MB`):** [AS5K_Aerospike_Engine_RevE_3D_Validated.step](./RFQ_Release_Package/01_Assembly_STEP/AS5K_Aerospike_Engine_RevE_3D_Validated.step)
- **PBR Web / Blender / Viewer Model (`.glb`, `21.3 MB`):** [AS5K_Aerospike_Engine_RevE.glb](./3D_Models_RevE/AS5K_Aerospike_Engine_RevE.glb)
- **Native SolidCraft CAD Source (`.sc`, `27.5 MB`):** [AS5K_Aerospike_Engine_RevE_3D_Validated.sc](./3D_Models_RevE/AS5K_Aerospike_Engine_RevE_3D_Validated.sc)

---

## Ansys Workbench 2025 R2 Schematic (`A`–`J`)

![AS-5K Rev E Ansys Workbench 2025 R2 Systems A-J](./Ansys_2025R2_GUI_Screenshots/37_Workbench_Schematic_ABCDEFGHIJ_All_10_Solved.png)

## Key Verified Results (`A`–`J`)

| System | Study | Key Verified Result |
|---|---|---|
| **A** | Static Structural — Thrust Dome (`78 bar` proof) | `50.811 MPa` peak von-Mises, `4.865 µm` max deformation (`104,258` nodes) |
| **B** | Modal — Rev E Spike (`60-ch` Bifurcated) | `f₁ = 1,342.8 Hz` (`4.48×` above ~300 Hz chugging; `27,797` nodes / `113,651` elems) |
| **C** | Steady-State Thermal — Rev E Spike *(shares `B` mesh)* | Min `154.5 °C`, Avg `957.02 °C`, Max `1,645.2 °C` |
| **D** | Static Structural — Rev E Spike *(`C6→D5` coupled)* | `552.48 MPa` max von-Mises, `2.080 mm` max deformation |
| **E** | Steady-State Thermal — Shroud (`36-ch` contoured) | Min `278.67 °C`, Avg `775.31 °C`, Max `1,390.4 °C` (`18,668` nodes / `67,714` elems) |
| **F** | Static Structural — Shroud *(`E6→F5` coupled)* | Linear-elastic macro `5,524 MPa`, `2.221 mm` max deformation |
| **G** | Fluent — High Altitude 12 km (`NPR = 150`) | `Mach 3.91` closed wake |
| **H** | Fluent — Sea Level (`NPR = 29.6`) | `Mach 3.03` open wake |
| **I** | Fluent — Rev E Shroud `72-ch` 3D Coolant (`k-ω SST`) | Static temp `293–591 K` (`426.1 K` avg hot wall, `1.35 bar`/pass) |
| **J** | Fluent — Rev E Spike `60-ch` 3D Coolant (`k-ω SST`) | Static temp `328–612 K` (`416.3 K` avg hot wall, `1.85 bar`/pass) |

### Highlighted Live Solver Renders

| Rev E Spike Coupled Thermal Stress (`D`) | Fluent 3D Coolant Channel (`J`) | Fluent High-Altitude Plume (`G`) |
|---|---|---|
| ![Spike Thermal Stress](./Ansys_2025R2_GUI_Screenshots/35_Workbench_Mechanical_RevE_Spike_ThermalStress.png) | ![Spike 3D Coolant Temp](./Ansys_2025R2_GUI_Screenshots/33_Workbench_Fluent_H_Spike_3DCoolant_Temp.png) | ![Alt 12km Plume](./Ansys_2025R2_GUI_Screenshots/29_Workbench_Fluent_E_Alt12km_Mach3p91.png) |

---

## Major Engineering Upgrade (Rev D → Rev E)

3D half-pitch cyclic sector coupled thermal + 2-cycle BISO elasto-plastic FEA in MAPDL 2025 R2 exposed severe wide-rib hot spots invisible in 2D axisymmetric models:
- **Outer Chamber Shroud:** `36 → 72` channels (`1.45 mm` rib, 2-pass series `1.0 mm` deep) dropped peak rib temperature **`1,101.6 → 881.5 K`** (`−220.1 K`, `−51%` plastic strain).
- **Central Aerospike Plug:** `24 → 60` channels (`1.57 mm` rib, `60 → 30` base bifurcation, 2-pass series `1.0 mm` deep) dropped peak rib temperature **`1,318.8 → 866.1 K`** (`−452.7 K`, `−51%` plastic strain).
- **Full 2-Pass Series Loop (Fluent `3ddp`):** `ΔP ≈ 8.6 bar`, `T_out ≈ 363.6 K` (**`141 K` subcooling margin** below ethanol `T_sat = 505 K`).

> *Raw multi-GB solver databases (`.rst`, `.rth`, `.db`) are excluded via `.gitignore`; all 37 unique live GUI screenshots and APDL `.inp` input decks are included.*

---

## Repository Structure

- [`RFQ_Release_Package/`](./RFQ_Release_Package/) — Clean, vendor-ready Rev E quoting package:
  - `01_Assembly_STEP/` — Rev E 33-body watertight assembly (`26.18 kg`, 0 interferences)
  - `02_Individual_Parts_STEP/` — Active Rev E Shroud, Spike, Thrust Dome, EDM Injector, fasteners & seals
  - `03_LPBF_AsPrinted_Blanks/` — `+1.5 mm` CNC-stock print-ready L-PBF blanks (`.sc`, `.step`, `.stl`)
  - `04_Drawings_PDF/` — Combined 10-sheet ISO A2 drawing pack (`S01`–`S10`)
  - `05_Specs_BOM_And_PID/` — SAE AS5202 ports, Heli-Coil/Keensert inserts, COTS vendor BOM, test-stand P&ID & `≥200 Hz` abort redlines, Rev E JSONs
- [`Ansys_2025R2_GUI_Screenshots/`](./Ansys_2025R2_GUI_Screenshots/) — All **37** unique `1920×1080` live Ansys 2025 R2 captures
- [`Ansys_APDL_Scripts/`](./Ansys_APDL_Scripts/) — MAPDL `.inp` decks & `AS5K_RevE_Manual.wbpj`
- [`Thermodynamics_And_Sizing/`](./Thermodynamics_And_Sizing/) — Python sizing/verification scripts & Rev E JSONs
- [`Documentation/`](./Documentation/) — [Validation Report](./Documentation/AS5K_RevE_3D_FEA_And_CFD_Validation.md) · [Manufacturing Dossier](./Documentation/AS5K_Aerospike_Manufacturing_Dossier.md) · [Shop BOM](./Documentation/AS5K_Shop_Port_Thread_And_Vendor_BOM.md) · [Feed System P&ID](./Documentation/AS5K_Feed_System_PID_And_Redlines.md) · [PDF Report](./Documentation/AS5K_Aerospike_Engine_Report.pdf)

---

## Author

All original CAD designs, simulation documentation, scripts, and reports in this repository are authored by **Md Sazzadur Rahman**.
