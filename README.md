# ESP32 power hub

A small passive board that shares 5V and 3.3V between six 3-pin connectors.
All six are wired in parallel, so any one of them can be the power input.

![3D render of the rev B board](docs/board-render-rev-b.png)

**Status:** rev B. Passes KiCad's electrical and design rule checks. Not yet
ordered, built or tested.

## Connectors

Six JST-XH 3-pin headers (B3B-XH-A, 2.5 mm pitch), J1 to J6.

| Pin | Net  |
| --- | ---- |
| 1   | 5V   |
| 2   | GND  |
| 3   | 3.3V |

The board is 34 x 20 mm with two M2.5 mounting holes, 11 mm between centres.

![Board drawing with dimensions, top and bottom views](docs/board-drawing-rev-b.png)

## Schematic

![Schematic: six 3-pin connectors wired in parallel](docs/schematic-rev-b.png)

Also available as a [PDF](docs/schematic-rev-b.pdf).

## Before you power it

- The input must supply **both** 5V and 3.3V. There is no regulator.
- There is no fuse and no reverse-polarity protection. A plug wired in reverse
  swaps 5V and 3.3V.

## To confirm before ordering

- The connector type (JST-XH) is an assumption.
- The order of the outer pins (5V on 1, 3.3V on 3) is an assumption.

## Files

- `power-hub.kicad_pro`, `.kicad_sch`, `.kicad_pcb`: the design source. Needs KiCad 9 or newer.
- `docs/`: 3D render, board drawing, and the schematic as an image and a PDF.
- `fabrication/`: gerber and drill files, zipped for upload to a board maker.

The files in `docs/` and `fabrication/` are exports. Regenerate them when the design changes.

## Run the checks

```bash
kicad-cli sch erc --exit-code-violations power-hub.kicad_sch
kicad-cli pcb drc --schematic-parity --exit-code-violations power-hub.kicad_pcb
```

## License

- **PCB:** [CERN-OHL-W v2](LICENSES/CERN-OHL-W-2.0.txt)
- **Documentation:** [CC BY 4.0](LICENSES/CC-BY-4.0.txt)

See [LICENSE.md](LICENSE.md) for the details.
