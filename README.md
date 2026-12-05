# Pandora's Box R3

Klipper config (Kalico) for my Pandora's Box.

## Hardware

- Baby Chube hotend, 0.4 mm nozzle
- Orbiter 2 extruder on an NH36 toolhead board
- BTT Manta M8P
- Beacon probe (contact), Z tilt; no bed mesh (120 mm bed)
- Boxxy/Provok3d bed

## Config layout

- `printer.cfg`: includes, plus this printer's values for the shared macros. The comments there say what each value
  does.
- `common/`: [klipper-common](https://github.com/EricZimmerman/klipper-common), the macros shared by all my printers
  (PRINT_START/END, purge, park, LEDs, filament, Spoolman). Cloned here, not part of this repo; its README has a
  "Where to adjust what" table.
- `config/*.cfg`: this printer's hardware (MCUs, steppers, Beacon, heaters with MPC values, fans, sensors, LEDs).

## Slicer side

OrcaSlicer presets for this printer are in klipper-common's
[`orca/`](https://github.com/EricZimmerman/klipper-common/tree/main/orca) folder.

- First-layer Z: `z_offset` in `printer.cfg` is the base; per-filament changes are in the Orca filament presets
  (Filament start G-code: `SET_GCODE_OFFSET Z_ADJUST=<mm> MOVE=1`).
- Pressure advance, retraction and flow are set per filament in Orca, not in Klipper.
- Meshes are adaptive and never saved.
