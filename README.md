# Smart waste bin circuit boards

Circuit boards for an AI waste-sorting bin, a capstone project by a team of four at Universiti Teknologi Malaysia, 2026. The project won a Silver Medal (Professional) at the Virtual Innovation Competition 2026.

**My part:** I designed these three boards in EasyEDA, soldered and tested them, and did the full system testing. This repository holds only the boards. The sorting model and dashboard were my teammates' work and are not included.

| Raspberry Pi shield | Bin boards |
| --- | --- |
| ![Raspberry Pi shield](images/waste-shield.jpg) | ![Bin boards](images/waste-nodes.jpg) |

- **Raspberry Pi shield:** connects the Pi to the bin sensors and servos.
- **Two bin boards:** one per bin (recyclable and non-recyclable), with voltage dividers that protect the Pi's 3.3 V inputs from 5 V sensors.

## Open the files

The `easyeda` folder has schematics (`sch`) and board layouts (`pcb`), including earlier versions. In EasyEDA Standard, choose File, Open, EasyEDA Source and pick a `.json` file.
