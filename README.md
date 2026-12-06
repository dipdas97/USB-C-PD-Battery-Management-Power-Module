# USB-C PD Battery Management & Power Module (Step3A)

A multi-cell battery management and power distribution PCB designed in KiCad integrating **USB Type-C Power Delivery**, an **I2C buck-boost battery charger**, a **MAX17263** fuel gauge, dual regulated output rails (`VSW` and `VLDO`), and hardware solder-jumper configuration.

## Main Subsystems & Components
- **USB-C & PD Sink Controller:** USB Type-C 2.0 16-pin receptacle (`J1`) with ESD/TVS protection (`ESDA6V-5SC6`, `SMF24A`) and **HUSB238** USB-PD controller for `USB_VSET` / `USB_ISET` negotiation
- **Power Path & Input Selector:** Dual-MOSFET source selector (`VBUS` vs `VEXT`), battery ship-switch, and reverse-polarity protection (`DMC3071LVT`, `1N5819WS`)
- **Battery Charger & Fuel Gauge:**
  - I2C-controlled buck-boost battery charger & power-path IC (`U5`) with `PMID`/`VSYS` bulk filtering and status indicators (`D8`, `D9`)
  - **MAX17263** (`U3`) multi-cell fuel gauge monitoring cell voltages (`CELL1`, `CELL2`, `CELLX`), pack current via sense resistor (`R30`), and thermistor inputs (`FG_TS1`, `FG_TS2`) over I2C (`SDA`, `SCL`, `ALRT`)
- **Regulated Power Rails:**
  - **TPS63061** (`U4`) buck-boost switching regulator (`VSW` output rail) with `1uH` inductor (`L1`) and selectable feedback dividers (`VSW_FB1`, `VSW_FB2`)
  - Dedicated **LDO Regulator** (`VLDO` rail) with selectable input source (`VSW` or `VSYS`) and adjustable feedback (`VLDO_FB1`, `VLDO_FB2`)
- **Hardware Configuration & Interfaces:**
  - Solder-jumper matrix (`JP1`–`JP24`) for configuring `BAT_PRG_ILIM`, `BAT_PRG_PACK`, `USB_VSET`, `USB_ISET`, `VSW`, `VLDO`, and I2C pull-ups (`JP6`)
  - Dual 18-pin expansion headers (`J2`, `J3`), 5-pin battery balance/sense header (`J4`), and test points (`TP1`–`TP10`)

## Repository Files
- `Step3A.kicad_pro`, `Step3A.kicad_sch`, `Step3A.kicad_pcb` — KiCad project, schematic, and PCB layout files
- `Step3A-*.gbr` — Gerber fabrication files (`F_Cu`, `B_Cu`, `F_Mask`, `B_Mask`, `F_Silkscreen`, `B_Silkscreen`, `Edge_Cuts`)
- `Step3A-*.drl` & `Step3A-job.gbrjob` — Drill and Gerber job files
- `Step3A_Top.jpg` — 3D PCB top preview image

## Status
- Schematic, PCB layout, 3D preview, and Gerber/drill files generated in KiCad (excluding `*.lck`, `*.kicad_prl`, and `*_Paste.gbr`).
```[cite: 19, 20]
