# Machine-Readable Models (`propulsion_design`)

This folder stores editable, XML-based `.drawio` architecture diagrams for the `propulsion_design` module. Because `.drawio` files are plain-text XML, they can be version-controlled alongside the C++ source code and opened directly for visual inspection or editing.

## 1. Build and Dependency Diagram

This diagram is kept separate from the C4 Level 4 diagrams below because it describes **how the software is assembled and linked at build time** (static project structure and external libraries in `CMake`), rather than how the program executes step-by-step when it runs.

| File | What It Shows |
|---|---|
| [`PropulsionDesign_CMake.drawio`](PropulsionDesign_CMake.drawio) | How `CMake` organizes `propulsion_design` inside `unicado-package/` and `aircraft-design/`, which source files are compiled into the `propulsion_design` executable, and which UNICADO and third-party libraries it links against. |

## 2. C4 Level 4 (Code-Level) Diagrams

These six diagrams zoom into the C++ source code of `propulsion_design` (`aircraft-design/propulsion_design/src/`). Together, they show how the program starts in `main.cpp` and executes its five standard UNICADO stages (`initialize`, `run`, `update`, `report`, and `save`) step by step.

| File | Stage / Source Entry | What It Shows |
|---|---|---|
| [`PropulsionDesign_MainCPP.drawio`](PropulsionDesign_MainCPP.drawio) | Program entry (`src/main.cpp`, `src/propulsion_design.cpp`) | How the executable starts, catches top-level errors, and launches the five-stage execution sequence. |
| [`PropulsionDesign_Initialize.drawio`](PropulsionDesign_Initialize.drawio) | `PropulsionDesign::initialize()` | How the tool opens configuration and aircraft XML files, loads airframe geometry, creates and checks the list of engines, and sets up the five design modules. |
| [`PropulsionDesign_Run.drawio`](PropulsionDesign_Run.drawio) | `PropulsionDesign::run()` | How each engine is processed in order: engine sizing, nacelle design, airframe placement, pylon design, and mass calculation. |
| [`PropulsionDesign_Update.drawio`](PropulsionDesign_Update.drawio) | `PropulsionDesign::update()` | How calculated engine data are written back into the aircraft exchange file (`acXML`) and prepared for reporting (`report::generate_data()`). |
| [`PropulsionDesign_Report.drawio`](PropulsionDesign_Report.drawio) | `PropulsionDesign::report()` | How the HTML summary report, XML results file, and SVG geometry/performance plots are generated when enabled. |
| [`PropulsionDesign_Save.drawio`](PropulsionDesign_Save.drawio) | `PropulsionDesign::save()` | How the output engine data directory is prepared and how the updated aircraft exchange file (`acXML`) is saved to disk. |

## How to Open and Edit

Open any `.drawio` file using [diagrams.net (draw.io)](https://app.diagrams.net/) or the **Draw.io Integration** extension in Visual Studio Code.
