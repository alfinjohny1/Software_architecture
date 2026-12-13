# Runtime View (`propulsion_design`)

This page shows the chronological execution sequence of `propulsion_design` when invoked as a single-process, single-threaded command-line program, including which source files execute during each stage.

## Execution Sequence

```mermaid
sequenceDiagram
    autonumber
    participant Caller as UNICADO Workflow (RCE) / CLI
    participant Main as main.cpp
    participant Coord as Program Entry & Coordinator<br/>(src/propulsion_design.cpp)
    participant Eng as 1. Engine Designer<br/>(src/engine_design/)
    participant Nac as 2. Nacelle Designer<br/>(src/nacelle/)
    participant Int as 3. Propulsion Integrator<br/>(src/integration/)
    participant Pyl as 4. Pylon Designer<br/>(src/pylon/)
    participant Mass as 5. Mass Analyzer<br/>(src/mass/)
    participant IO as XML & Engine File I/O<br/>(src/io/)
    participant Rep as Reporting & Plotting<br/>(src/report/)

    Caller->>Main: Launch propulsion_design
    Main->>Coord: Construct PropulsionDesign & call execute()

    rect rgb(235, 244, 255)
        Note over Coord,Mass: Stage 1 — initialize() [src/propulsion_design.cpp, src/utility.cpp, strategy initialize()]
        Coord->>Coord: Open config XML & acXML; build airframe geometry
        Coord->>Coord: Create propulsors, sort (>2 wing engines), check_validity()
        Coord->>Coord: Select active strategies (Rubber / Default)
        Coord->>Eng: initialize() (read tech factors, database path, preselected engines)
        Coord->>Int: initialize()
        Coord->>Nac: initialize() (read nacelle profile names)
        Coord->>Pyl: initialize() (read pylon profile names)
        Coord->>Mass: initialize() (read mass tech factors)
    end

    rect rgb(235, 250, 240)
        Note over Coord,Mass: Stage 2 — run() [src/propulsion_design.cpp + 5 strategy subfolders]
        loop For each propulsor in engines
            Coord->>Eng: Size engine & compute cruise bucket point
            Coord->>Nac: Build 3D nacelle & core surfaces
            Coord->>Int: Compute global 3D position on airframe
            Coord->>Pyl: Build 3D pylon surface
            Coord->>Mass: Compute engine, nacelle & pylon mass, CG, inertia
        end
        Coord->>Coord: check_validity() (total thrust & lateral symmetry)
    end

    rect rgb(255, 248, 235)
        Note over Coord,Rep: Stage 3 — update() [src/propulsion_design.cpp, src/io/aircraft_xml.cpp, src/report/report_data.cpp]
        Coord->>Coord: Restore original propulsor order (swapped_order)
        Coord->>IO: Insert reference position, total mass & per-engine nodes into acXML
        opt report_output enabled
            Coord->>Rep: report::generate_data() (totals & bucket curves)
        end
    end

    rect rgb(245, 240, 255)
        Note over Coord,Rep: Stage 4 — report() [src/propulsion_design.cpp, src/report/create_*.cpp]
        opt xml_output enabled
            Coord->>Rep: create_xml_report() (propulsion_design_results.xml)
        end
        opt report_output enabled
            Coord->>Rep: create_html_report() (propulsion_design_report.html)
            opt plot_output/enable enabled
                Coord->>Rep: create_plots() (bucket curve, top view, nacelle SVGs)
            end
        end
    end

    rect rgb(240, 240, 240)
        Note over Coord,Eng: Stage 5 — save() [src/propulsion_design.cpp, src/engine_design/rubber/rubber_design.cpp]
        Coord->>Coord: Create Project Engine Directory if missing & save acXML
        Coord->>Eng: save() (copy new engine folders & apply efficiency scaling)
    end
```

## Execution Order and Why It Matters

| Stage | Primary Source File(s) | Exact Order & Rationale |
|---|---|---|
| **Program Boot** | `src/main.cpp` | Wraps `PropulsionDesign` construction and `Module::execute()` in top-level exception handling, returning `0` on success or `EXIT_FAILURE` (`1`) on error. |
| **1. `initialize()`** | `src/propulsion_design.cpp`, `src/utility.cpp`, `src/engine_design/rubber/rubber_design.cpp`, `src/nacelle/default/default_nacelle.cpp`, `src/pylon/default/default_pylon.cpp`, `src/mass/mass_analysis.h` | Opens XML files, builds airframe geometry, creates propulsors, reorders engines when more than two wing engines exist (`sort_propulsors()` so inner/outer placement runs consistently), runs the first `check_validity()`, instantiates all five strategies, and calls each strategy's `initialize()`. |
| **2. `run()`** | `src/propulsion_design.cpp`, `src/engine_design/rubber/*.cpp`, `src/nacelle/default/*.cpp`, `src/integration/default/*.cpp`, `src/pylon/default/*.cpp`, `src/mass/default/*.cpp` | Loops through every propulsor in fixed discipline order: **Engine Designer → Nacelle Designer → Propulsion Integrator → Pylon Designer → Mass Analyzer**. Nacelle sizing must precede placement (integrator uses nacelle dimensions for spacing/clearance), placement must precede pylon design (pylon connects nacelle to airframe at the placed coordinates), and mass analysis runs last because it measures the finished nacelle and pylon surfaces. Runs `check_validity()` a second time after the loop to verify total thrust and lateral moment balance (`< 10 N` and `< 10 Nm`). |
| **3. `update()`** | `src/propulsion_design.cpp`, `src/io/aircraft_xml.cpp`, `src/report/report_data.cpp` | Restores the original propulsor ordering (`swapped_order`), shifts coordinates to the global reference frame, writes reference position, combined propulsion mass, and per-engine data into `acXML` via Class `io::AircraftXML`, reverts to the local frame, and computes `report::Data` when `report_output` is enabled. |
| **4. `report()`** | `src/propulsion_design.cpp`, `src/report/create_xml_report.cpp`, `src/report/create_html_report.cpp`, `src/report/create_plots.cpp` | Exports `propulsion_design_results.xml` when `xml_output` is `true`. When `report_output` is `true`, generates `propulsion_design_report.html` and, if `plot_output/enable` is also `true`, generates all SVG plots. If `report_output` is `false`, both HTML report and SVG plots are skipped. |
| **5. `save()`** | `src/propulsion_design.cpp`, `src/engine_design/rubber/rubber_design.cpp`, `src/engine_design/engine_design.cpp` | Ensures the Project Engine Directory exists, writes the updated `acXML` file to disk (`aixml::saveDocument()`), and invokes `Rubber::save()` to copy each newly designed reference engine folder (once per unique model) and apply fuel-flow efficiency scaling. |

## C4 Level 4 (Code-Level) Diagrams

For detailed code-level execution diagrams of every stage above, see the editable `.drawio` files in [Machine-Readable Models](../machine-readable-model/README.md):

- [`PropulsionDesign_MainCPP.drawio`](../machine-readable-model/PropulsionDesign_MainCPP.drawio) — Program entry (`src/main.cpp`) and 5-stage orchestration (`src/propulsion_design.cpp`)
- [`PropulsionDesign_Initialize.drawio`](../machine-readable-model/PropulsionDesign_Initialize.drawio) — Stage 1 (`PropulsionDesign::initialize()`)
- [`PropulsionDesign_Run.drawio`](../machine-readable-model/PropulsionDesign_Run.drawio) — Stage 2 (`PropulsionDesign::run()`)
- [`PropulsionDesign_Update.drawio`](../machine-readable-model/PropulsionDesign_Update.drawio) — Stage 3 (`PropulsionDesign::update()`)
- [`PropulsionDesign_Report.drawio`](../machine-readable-model/PropulsionDesign_Report.drawio) — Stage 4 (`PropulsionDesign::report()`)
- [`PropulsionDesign_Save.drawio`](../machine-readable-model/PropulsionDesign_Save.drawio) — Stage 5 (`PropulsionDesign::save()`)
