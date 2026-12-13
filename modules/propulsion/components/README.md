# Component View (`propulsion_design`)

This page zooms inside the **`propulsion_design` [Compiled Application]** container from the [Container View](../container/README.md) (C4 Level 3 — Component Diagram).

Every box inside the dashed boundary lives inside `aircraft-design/propulsion_design/src/`; every box outside the dashed boundary is a container or external file store from the [Container View](../container/README.md).

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
flowchart TB
    classDef component fill:#85BBF0,stroke:#5D82A8,color:#000000
    classDef store fill:#1168BD,stroke:#0B4884,color:#FFFFFF
    classDef external fill:#999999,stroke:#6B6B6B,color:#FFFFFF

    %% Input Containers (aligned above the internal components that read them)
    subgraph top_inputs["Input Containers & External Stores"]
        direction LR
        conf[("propulsion_design_conf.xml<br/>[Container: XML Config File]")]:::store
        geomdir[("Geometry & Airfoil Profiles<br/>[External Folder: .dat Files]")]:::external
        engdb[("Engine Database<br/>[External Folder: engineXML & CSV]")]:::external
    end

    %% Zoomed-in propulsion_design Compiled Application
    subgraph app_boundary["propulsion_design [Compiled Application — aircraft-design/propulsion_design/src/]"]
        direction TB

        subgraph layer_ctrl["Control & Data Access"]
            direction LR
            entry["<b>Program Entry & Coordinator</b><br/>[Component]<br/>src/main.cpp, src/propulsion_design.h/.cpp"]:::component
            model["<b>Shared Data Model</b><br/>[Component]<br/>src/propulsion.h, energy_carrier.h,<br/>aircraft_geometry.h, point_mass.h/.cpp"]:::component
            io["<b>XML & Engine File I/O</b><br/>[Component]<br/>src/io/"]:::component
        end

        subgraph strategies["Five Engineering Design Steps (share Common Strategy Blueprint: src/propulsion_strategy.h)"]
            direction LR
            s1["<b>1. Engine Designer</b><br/>[Component]<br/>src/engine_design/"]:::component
            s2["<b>2. Nacelle Designer</b><br/>[Component]<br/>src/nacelle/"]:::component
            s3["<b>3. Propulsion Integrator</b><br/>[Component]<br/>src/integration/"]:::component
            s4["<b>4. Pylon Designer</b><br/>[Component]<br/>src/pylon/"]:::component
            s5["<b>5. Mass Analyzer</b><br/>[Component]<br/>src/mass/"]:::component
            s1 --> s2 --> s3 --> s4 --> s5
        end

        subgraph layer_out["Logging & Report Generation"]
            direction LR
            util["<b>Helper Utilities</b><br/>[Component]<br/>src/utility.h/.cpp"]:::component
            rep["<b>Reporting & Plotting</b><br/>[Component]<br/>src/report/"]:::component
        end

        entry -- "Reads & updates aircraft<br/>and engine data" --> model
        entry -- "Calls steps 1 to 5<br/>for each engine" --> strategies
        strategies -- "Read & update<br/>engine properties" --> model
        io -- "Reads & writes<br/>engine data" --> model
        entry -- "Logs messages &<br/>creates engines" --> util
        entry -- "Generates summaries,<br/>reports, and plots" --> rep
        rep -- "Reads final<br/>engine data" --> model
    end

    %% Output & Shared Containers (aligned below the internal components that write them)
    subgraph bottom_outputs["Output & Shared Containers"]
        direction LR
        logfile[("propulsion_design.log<br/>[Container: Log File]")]:::store
        projeng[("Project Engine Directory<br/>[Container: Folder]")]:::store
        acxml[("Aircraft Exchange File (acXML)<br/>[External XML File]")]:::external
        repdir[("Reports & Plots<br/>[Container: Folder]")]:::store
    end

    %% Clean straight boundary connections (top inputs -> app -> bottom outputs)
    conf -- "Read XML settings" --> entry
    geomdir -- "Read airframe, nacelle,<br/>and pylon profiles" --> strategies
    engdb -- "Read reference<br/>engine files" --> io

    util -- "Write status and<br/>error logs" --> logfile
    s1 -- "Copy and save<br/>scaled engine decks" --> projeng
    io -- "Read inputs & write<br/>propulsion results" <--> acxml
    rep -- "Write HTML, XML,<br/>and SVG files" --> repdir
```

## Code Traceability Map (All Files Inside `aircraft-design/propulsion_design/src/`)

> **C++ identifier key:**
> - **Namespace** (written with `::`, e.g. `design::Rubber`): a named group organizing related code.
> - **Class / Struct**: a blueprint for an object holding data and/or operations.
> - **Enum**: a fixed list of named options (such as fuel types or mounting positions).
> - **Function**: a standalone operation performing a specific task.

| Internal Component (inside `propulsion_design`) | Exact Source Files (`src/`) | Key Code Identifiers (with Kind) |
|---|---|---|
| **Program Entry & Coordinator** | `main.cpp`, `toolinfo.h`, `propulsion_design.h`, `propulsion_design.cpp`, `resources.rc` | Function `main()`; Class `PropulsionDesign` (inherits UNICADO Class `Module`) |
| **Common Strategy Blueprint** | `propulsion_strategy.h` | Class `PropulsionStrategy` (inherits UNICADO Class `Strategy`) |
| **1. Engine Designer** | `engine_design/engine_design.h`, `engine_design/engine_design.cpp`, `engine_design/rubber/rubber_design.h`, `engine_design/rubber/rubber_design.cpp`, `engine_design/rubber/turbofan.cpp`, `engine_design/rubber/openrotorfan.cpp` | Namespace `design`; Class `design::EngineDesigner`; Class `design::Rubber` |
| **2. Nacelle Designer** | `nacelle/nacelle_design.h`, `nacelle/default/default_nacelle.h`, `nacelle/default/default_nacelle.cpp`, `nacelle/default/turbofan.cpp`, `nacelle/default/openrotorfan.cpp` | Namespace `geometry::nacelle`; Class `geometry::NacelleDesigner`; Class `geometry::nacelle::Default` |
| **3. Propulsion Integrator** | `integration/propulsion_integration.h`, `integration/default/default_integration.h`, `integration/default/default_integration.cpp`, `integration/default/turbofan.cpp`, `integration/default/openrotorfan.cpp` | Namespace `design::integration`; Class `design::PropulsionIntegrator`; Class `design::integration::Default`; Struct `EngineCount` |
| **4. Pylon Designer** | `pylon/pylon_design.h`, `pylon/default/default_pylon.h`, `pylon/default/default_pylon.cpp`, `pylon/default/turbofan.cpp`, `pylon/default/openrotorfan.cpp` | Namespace `geometry::pylon`; Class `geometry::PylonDesigner`; Class `geometry::pylon::Default` |
| **5. Mass Analyzer** | `mass/mass_analysis.h`, `mass/default/default_mass.h`, `mass/default/turbofan.cpp`, `mass/default/openrotorfan.cpp` | Namespace `mass`; Class `mass::MassAnalyzer`; Class `mass::Default` |
| **XML & Engine File I/O** | `io/aircraft_xml.h`, `io/aircraft_xml.cpp`, `io/engine_xml.h`, `io/engine_xml.cpp` | Namespace `io`; Class `io::AircraftXML`; Struct `io::detail::AircraftXMLInterface`; Class `io::AircraftXMLv3`; Functions `io::load_engine_data()`, `io::load_engine_scaled()` |
| **Reporting & Plotting** | `report/report_data.h`, `report/report_data.cpp`, `report/file_names.h`, `report/create_html_report.cpp`, `report/create_xml_report.cpp`, `report/create_plots.cpp` | Namespace `report`; Struct `report::Data`; Class `report::BucketCurve`; Function `report::generate_data()`; Namespaces `plot`, `draw` |
| **Helper Utilities** | `utility.h`, `utility.cpp` | Namespace `utility`; Enum `Level`; Functions `utility::to_energy_carrier()`, `utility::create_energy_carrier_map()`, `utility::create_engine()`, `utility::print()` |
| **Shared Data Model** | `propulsion.h`, `energy_carrier.h`, `aircraft_geometry.h`, `mass/point_mass.h`, `mass/point_mass.cpp` | Template Classes `Propulsion`, `Turbofan`, `Turboprop`, `Openrotorfan`; Type Alias `PropulsionType`; Structs `PointMass`, `geometry::Aircraft`, `BucketPoint`, `Dimension_3`, `FlightCondition`, `Offtakes`, `Fan`, `Propeller`; Enums `EnergyCarrier`, `Component`, `Parent`, `Lateral`, `Longitudinal`, `Vertical` |

## Related Views

- For each internal component's exact role and boundaries, see [Component Responsibilities](../responsibilities/README.md).
- For step-by-step C4 Level 4 (Code-Level) diagrams, see [Machine-Readable Models](../machine-readable-model/README.md).
