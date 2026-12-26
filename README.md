# sky130_miller_ota

Two-stage Miller-compensated CMOS operational amplifier (OTA) designed on **SKY130A** using **IIC-OSIC-TOOLS** (`Xschem`, `ngspice`, `Magic`, `KLayout`, `Netgen`).

## Project Status
- [ ] Milestone 1: Schematic (`xschem`) & pre-layout verification (`ngspice`)
- [ ] Milestone 2: Physical layout (`Magic` / `KLayout`) & DRC/LVS signoff (`Netgen`)
- [ ] Milestone 3: Parasitic extraction (PEX), post-layout comparison & release

## Planned Repository Structure
- `xschem/` — OTA schematic, symbol, and testbenches
- `sim/logs/` — Operating-point, AC, transient, noise, and corner logs
- `layout/magic/` — Layout views, DRC/LVS reports, and extracted netlists
- `docs/` — Schematic captures, waveform plots, and layout screenshots
