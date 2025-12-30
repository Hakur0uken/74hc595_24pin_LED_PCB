# Gerber_PCB1_2025-12-30

## English
This folder contains production Gerber, drill, and test data for PCB fabrication.

### Key files
| File | Purpose |
| --- | --- |
| Gerber_TopLayer.GTL | Top copper |
| Gerber_BottomLayer.GBL | Bottom copper |
| Gerber_TopSilkscreenLayer.GTO | Top silkscreen |
| Gerber_BottomSilkscreenLayer.GBO | Bottom silkscreen |
| Gerber_TopSolderMaskLayer.GTS | Top solder mask |
| Gerber_BottomSolderMaskLayer.GBS | Bottom solder mask |
| Gerber_TopPasteMaskLayer.GTP | Top paste mask |
| Gerber_BoardOutlineLayer.GKO | Board outline |
| Drill_PTH_Through.DRL | Plated through-hole drill |
| Drill_PTH_Through_Via.DRL | Via drill |
| Gerber_DrillDrawingLayer.GDD | Drill drawing |
| Gerber_DocumentLayer.GDL | Fabrication/document layer |
| FlyingProbeTesting.json | Flying probe test data |

### Diagram
![PCB diagram](pcb_diagram.png)

### Usage
1. Zip all files in this directory and submit to your PCB fab.
2. Preview with a Gerber viewer to verify layers, outline, and drills.
3. Provide fabrication parameters (thickness, copper weight, solder mask color) when ordering.

## License
Mulan PSL v2. See `LICENSE`.
