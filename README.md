# fdn-lvds-adapter

MIPI DSI to LVDS adapter board for the HD101IA-01U display panel, built around the
TI SN65DSI83-Q1 bridge. Revision C.

![Top side](out/render/revc-3d-top.png)

## The board

- 45 x 40 mm, 4 layers (JLCPCB JLC04161H-7628 stackup, 1.6 mm), four M3 mounting holes.
- All parts on the top side.
- U1 is the SN65DSI83-Q1 in the HTQFP-64 package (SN65DSI83TPAPRQ1) on a hand-solder
  footprint: longer lead pads, and a 2 mm plated hole in the thermal pad so the pad can be
  soldered from the back of the board.
- DSI in on a 15-pin 1.0 mm FPC connector, LVDS out on a 40-pin 0.5 mm connector
  (20455-040E-76), plus a 1x8 2.54 mm pin header.
- PCA9306 I2C level shifter and a TLV70018 1.8 V regulator.

## What is here

| Path | Holds |
|---|---|
| `fdn-lvds-adapter.kicad_pro`, `.kicad_sch`, `.kicad_pcb` | The KiCad 10 project |
| `lib/` | Project library: the U1 symbol and its hand-solder footprint |
| `production/` | Gerbers and drill files (zip), BOM with LCSC part numbers, positions |
| `out/render/` | Renders of each layer, 3D views, and the schematic |

## Opening it

Open `fdn-lvds-adapter.kicad_pro` in KiCad 10. Four parts use symbols and footprints from
a library that is not in this repository. They are embedded in the schematic and board, so
the project opens and checks without it; only their 3D models will be missing.

## Status

Revision C passes KiCad's design rule check with no violations and matches its schematic.
The Gerber files in `production/` were exported under the board's earlier working name,
`dsi-lvds`, and the schematic render still shows that file name. No build or bring-up results
are recorded here.

Datasheet: https://www.ti.com/product/SN65DSI83-Q1
