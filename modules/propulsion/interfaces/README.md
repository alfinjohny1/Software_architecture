# Interfaces (`propulsion_design`)

This page documents the exact files, XML paths, command-line behavior, and error checks crossing the boundary of the `propulsion_design` module. All container, external store, and internal component names match the [System Context](../context/README.md), [Container View](../container/README.md), and [Component View](../components/README.md).

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
flowchart LR
    classDef module fill:#1168BD,stroke:#0B4884,color:#FFFFFF
    classDef store fill:#438DD5,stroke:#2E6295,color:#FFFFFF
    classDef external fill:#999999,stroke:#6B6B6B,color:#FFFFFF

    subgraph ins["Direct Module Inputs"]
        direction TB
        i_conf[("propulsion_design_conf.xml<br/>[Container: XML Config File]")]:::store
        i_ac[("Aircraft Exchange File (acXML)<br/>[External XML File — Input Sections]")]:::external
        i_db[("Engine Database<br/>[External Folder: engineXML & CSV]")]:::external
        i_geom[("Geometry & Airfoil Profiles<br/>[External Folder: .dat Files]")]:::external
    end

    pd["<b>propulsion_design</b><br/>[Module]<br/>Command line: propulsion_design"]:::module

    subgraph outs["Direct Module Outputs"]
        direction TB
        o_ac[("Aircraft Exchange File (acXML)<br/>[External XML File — component_design/propulsion]")]:::external
        o_eng[("Project Engine Directory<br/>[Container: Folder]")]:::store
        o_rep[("Reports & Plots<br/>[Container: Folder]")]:::store
        o_log[("propulsion_design.log<br/>[Container: Log File]")]:::store
    end

    i_conf --> pd
    i_ac --> pd
    i_db --> pd
    i_geom --> pd
    pd --> o_ac
    pd --> o_eng
    pd --> o_rep
    pd --> o_log
```

## Interface Traceability (Origin, Destination, and Internal Handler)

| Interface | Direction | Source / Consumer (from Context & Container Views) | Handled By (Internal Component in `propulsion_design`) |
|---|---|---|---|
| `propulsion_design_conf.xml` `[Container: XML Config File]` | Input | Edited by **Aircraft Designer** | **Program Entry & Coordinator** and **Five Engineering Design Steps** |
| `Aircraft Exchange File (acXML)` `[External XML File]` | Input | Populated by **Upstream UNICADO Modules** (`initial_sizing`, `constraint_analysis`, `wing_design`, `fuselage_design`, `empennage_design`, `systems_design`, `weight_and_balance_analysis`) | **Program Entry & Coordinator** (`PropulsionDesign::initialize()`) and **Helper Utilities** |
| `Engine Database` `[External Folder]` | Input | External UNICADO engine library (`path_engine_database`) | **XML & Engine File I/O** (`io::load_engine_data()`, `io::load_engine_scaled()`) and **1. Engine Designer** |
| `Geometry & Airfoil Profiles` `[External Folder]` | Input | Project airfoil and geometry directories (`getAirfoilDataDir()`, `getGeometryDir()`) | **Program Entry & Coordinator** (airframe), **2. Nacelle Designer**, and **4. Pylon Designer** |
| `Aircraft Exchange File (acXML)` `[External XML File]` | Output | Consumed by **Downstream UNICADO Modules** (`aerodynamic_analysis`, `aeroelastic_analysis`, `constraint_analysis`, `empennage_design`, `landing_gear_design`, `mission_analysis`, `performance_assessment`, `systems_design`, `weight_and_balance_analysis`, `wing_design`) | **XML & Engine File I/O** (`io::AircraftXML` / `io::AircraftXMLv3`) and **Program Entry & Coordinator** (`PropulsionDesign::save()`) |
| `Project Engine Directory` `[Container: Folder]` | Output | Stored in aircraft project directory (`getEngineDataDir()`) for downstream mission/performance modules | **1. Engine Designer** (`Rubber::save()`, `EngineDesigner::write_deck_value()`) |
| `Reports & Plots` `[Container: Folder]` | Output | Reviewed by **Aircraft Designer** (`getHtmlDir()`, `getXmlDir()`, `getPlotDir()`) | **Reporting & Plotting** (`create_html_report.cpp`, `create_xml_report.cpp`, `create_plots.cpp`) |
| `propulsion_design.log` `[Container: Log File]` | Output | Reviewed by **Aircraft Designer** / **UNICADO Workflow (RCE)** | **Helper Utilities** (`utility::print()`) via `UnicadoLibs::moduleBasics` |

---

## 1. Command-Line Interface (CLI)

`propulsion_design` is executed as a standalone command-line program (either directly by the Aircraft Designer or automatically by **UNICADO Workflow (RCE)**):

```bash
propulsion_design
```

- **Exit code `0`:** Execution completed normally (`PropulsionDesign::execute()` in `src/main.cpp`).
- **Exit code `1` (`EXIT_FAILURE`):** An unhandled exception occurred; the error message is printed to standard error (`std::cerr`).

---

## 2. Inputs Read from `Aircraft Exchange File (acXML)`

An **XML path** identifies a nested element inside an XML file from its root tag down to the target node.

| Exact XML Path | Meaning | Required? | Source Code Location |
|---|---|---|---|
| `aircraft_exchange_file/sizing_point/thrust_to_weight` | Aircraft design thrust-to-weight ratio (`T/W`) | Required (`<= 0` throws error) | `src/propulsion_design.cpp` (`create_propulsors()`, `check_validity()`) |
| `aircraft_exchange_file/analysis/masses_cg_inertia/maximum_takeoff_mass/mass_properties/mass` | Maximum takeoff mass (`MTOM`, in kg) | Required (`<= 0` throws error) | `src/propulsion_design.cpp` (`create_propulsors()`, `check_validity()`) |
| `aircraft_exchange_file/requirements_and_specifications/requirements/top_level_aircraft_requirements/design_mission/initial_cruise_mach_number` | Design cruise Mach number | Required | `src/propulsion_design.cpp` (`get_design_condition()`) |
| `aircraft_exchange_file/requirements_and_specifications/requirements/top_level_aircraft_requirements/design_mission/initial_cruise_altitude` | Design cruise altitude (m) | Required | `src/propulsion_design.cpp` (`get_design_condition()`) |
| `aircraft_exchange_file/requirements_and_specifications/requirements/top_level_aircraft_requirements/design_mission/delta_ISA` | Temperature offset from ISA (K) | Required | `src/propulsion_design.cpp` (`get_design_condition()`) |
| `aircraft_exchange_file/requirements_and_specifications/design_specification/energy_carriers` | List of `<energy_carrier ID="...">` entries (`kerosene` or `liquid_hydrogen`) | Required | `src/propulsion_design.cpp`, `src/utility.cpp` (`create_energy_carrier_map()`) |
| `aircraft_exchange_file/requirements_and_specifications/design_specification/propulsion/propulsor` | Per-propulsor specification (`ID`, `powertrain`, `type`, `energy_carrier_ID`, `thrust_share`, `position/parent_component`, `position/x`, `position/y`, `position/z`) | Required | `src/propulsion_design.cpp`, `src/utility.cpp` (`create_engine()`) |
| `aircraft_exchange_file/component_design/systems/specific/average_bleed_air_demand` | Average bleed air off-take (kg/s) | Optional (defaults to `0.0` with warning if either off-take is missing) | `src/propulsion_design.cpp` (`create_propulsors()`) |
| `aircraft_exchange_file/component_design/systems/specific/average_power_demand` | Average shaft power off-take (W) | Optional (defaults to `0.0` with warning if either off-take is missing) | `src/propulsion_design.cpp` (`create_propulsors()`) |
| `aircraft_exchange_file/component_design/wing/specific/geometry/aerodynamic_surface`, `.../fuselage/specific/geometry/fuselage`, `.../empennage/specific/geometry/aerodynamic_surface` (plus each component's `position/x,y,z`) | 3D airframe surface geometry for wing, fuselage, and empennage | Optional (if missing, logs warning and places engines at `(0, 0, 0)`) | `src/propulsion_design.cpp` (`create_aircraft_geometry()`) |

---

## 3. Input Files Read from Disk

| Input Store | Files Read | Source Code Location |
|---|---|---|
| **`propulsion_design_conf.xml`** | Module control and program settings (see [Configuration](../configuration/README.md) for all keys) | `src/propulsion_design.cpp` (`initialize()`) and strategy classes |
| **`Engine Database`** | `<engine_name>/<engine_name>.xml` and associated CSV performance decks (e.g., `<engine_name>_WF.csv`) | `src/io/engine_xml.h`, `src/engine_design/rubber/rubber_design.cpp` |
| **`Geometry & Airfoil Profiles`** | Airfoil `.dat` files from `getAirfoilDataDir()` (wings and empennage); fuselage, nacelle, and pylon `.dat` files from `getGeometryDir()` | `src/propulsion_design.cpp` (`create_aircraft_geometry()`), `src/nacelle/default/default_nacelle.cpp`, `src/pylon/default/default_pylon.cpp` |

---

## 4. Outputs Written to `Aircraft Exchange File (acXML)`

Written under `aircraft_exchange_file/component_design/propulsion` by Class `io::AircraftXMLv3` (`src/io/aircraft_xml.cpp`) during `PropulsionDesign::update()` and persisted to disk during `PropulsionDesign::save()`:

| Exact XML Subtree | Written Data |
|---|---|
| `.../propulsion/position` | Reference position (`x`, `y`, `z` in m) of the propulsion assembly |
| `.../propulsion/mass_properties` | Combined propulsion `mass` (kg), global `center_of_gravity` (`x`, `y`, `z` in m), and 9-component `inertia` tensor (`j_xx` .. `j_zy` in kg·m²) |
| `.../propulsion/specific/propulsion@ID/nacelle` | 3D nacelle hull geometry (position relative to engine) and `nacelle/mass_properties` |
| `.../propulsion/specific/propulsion@ID/pylon` | 3D pylon airfoil surface geometry (position relative to engine) and `pylon/mass_properties` |
| `.../propulsion/specific/propulsion@ID/engine` | `model` name, global `position`, `mass_properties`, `SLST` (N), `scale_factor` (1), and cruise `bucket_point` (`thrust` in N, `tsfc` in kg/(N·s)) |

---

## 5. Output Files Written to Disk

| Output Store | Exact Output Files | Controlled By (`propulsion_design_conf.xml`) | Source Code Location |
|---|---|---|---|
| **`Project Engine Directory`** | Copied `<engine_name>/` folder (`<engine_name>.xml` + CSV decks) and efficiency-adjusted `<engine_name>_WF.csv` | Always written during `save()` (and `initialize()` if preselected folder already exists) | `src/engine_design/rubber/rubber_design.cpp`, `src/engine_design/engine_design.cpp` |
| **`Reports & Plots` (HTML)** | `propulsion_design_report.html` and `style.css` | `control_settings/report_output` | `src/report/create_html_report.cpp` |
| **`Reports & Plots` (XML)** | `propulsion_design_results.xml` (copy of `component_design/propulsion` subtree plus execution metadata) | `control_settings/xml_output` | `src/report/create_xml_report.cpp` |
| **`Reports & Plots` (SVG)** | `propulsion_design_bucket_curve.svg`, `propulsion_design_top_view.svg`, `propulsion_design_<nacelle>_front.svg`, `propulsion_design_<nacelle>_side.svg` | `control_settings/report_output` AND `control_settings/plot_output/enable` | `src/report/create_plots.cpp`, `src/report/file_names.h` |
| **`propulsion_design.log`** | Plain-text run log (default filename `propulsion_design.log`) | `control_settings/log_file_output` and `control_settings/log_file` | `src/utility.cpp` via `UnicadoLibs::moduleBasics` |

---

## 6. Validation Checks and Error Behavior

| Condition | Module Behavior | Source Code Location |
|---|---|---|
| `thrust_to_weight <= 0` or `MTOM <= 0` | Stops with `std::runtime_error` (`No design thrust given` / `No MTOM given`) | `src/propulsion_design.cpp` (`check_validity()`) |
| Sum of engine thrusts differs from `G_FORCE * MTOM * (T/W)` by `>= 10.0 N` | Stops with `std::runtime_error` (`Total thrust share of engines is not equal to one.`) | `src/propulsion_design.cpp` (`check_validity()`) |
| Net lateral thrust moment (`sum(thrust * y)`) is `>= 10.0 Nm` | Stops with `std::runtime_error` (`Non-symmetrical thrust.`) | `src/propulsion_design.cpp` (`check_validity()`) |
| Unsupported energy carrier, powertrain/type, or mounting position string | Stops with `std::runtime_error` | `src/utility.cpp` |
| Unsupported design method name in `propulsion_design_conf.xml` | Stops with `std::runtime_error` | `src/propulsion_design.cpp` (`select_*()`) |
| Unimplemented engine variant (such as `Turboprop`) reached during `run()` | Stops with `std::invalid_argument` | `src/propulsion_strategy.h` |
| Reference engine XML missing from search directories | Stops with `std::runtime_error` | `src/io/engine_xml.h` |
| Invalid engine count, wing/empennage collision, or unsupported parent combination | Stops with `std::runtime_error` | `src/integration/default/turbofan.cpp`, `openrotorfan.cpp`, `src/pylon/default/default_pylon.cpp` |
| Missing airframe geometry in `acXML` | Logs warning and places engines at `(0, 0, 0)` | `src/propulsion_design.cpp` (`create_aircraft_geometry()`), `integration::Default::guess_position()` |
| Missing system bleed/power off-takes in `acXML` | Logs warning and uses `0.0` for both off-takes | `src/propulsion_design.cpp` (`create_propulsors()`) |
