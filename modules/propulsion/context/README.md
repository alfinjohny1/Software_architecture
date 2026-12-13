# System Context (`propulsion_design`)

This page shows the big-picture view (C4 Level 1 — System Context) of the `propulsion_design` module: who uses it, which external systems supply its inputs, and where its direct outputs go.

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
flowchart LR
    classDef person fill:#08427B,stroke:#052E56,color:#FFFFFF
    classDef module fill:#1168BD,stroke:#0B4884,color:#FFFFFF
    classDef external fill:#999999,stroke:#6B6B6B,color:#FFFFFF
    classDef store fill:#438DD5,stroke:#2E6295,color:#FFFFFF

    subgraph inputs["Inputs & Triggers"]
        direction TB
        designer(["Aircraft Designer<br/>[Person]<br/>Configures design options,<br/>starts module, reviews outputs"]):::person
        workflow["UNICADO Workflow (RCE)<br/>[External System]<br/>Runs UNICADO modules in an<br/>automated aircraft design loop"]:::external
        engdb["Engine Database<br/>[External Data Store]<br/>Stores reference engine models<br/>and performance tables"]:::external
        upstream["Upstream UNICADO Modules<br/>[External Systems]<br/>Provide sizing point, MTOM,<br/>airframe geometry, and off-takes"]:::external
    end

    pd["<b>propulsion_design</b><br/>[Module]<br/>Sizes engines, builds nacelle and<br/>pylon geometry, positions engines,<br/>and estimates propulsion mass"]:::module

    subgraph outputs["Direct Outputs & Consumers"]
        direction TB
        projout["Project Outputs<br/>[Direct Output Files]<br/>Scaled engine files, HTML/XML<br/>reports, SVG plots, and log file"]:::store
        acxml["Aircraft Exchange File (acXML)<br/>[External Data Model]<br/>Central shared aircraft file<br/>read and updated by UNICADO modules"]:::store
        downstream["Downstream UNICADO Modules<br/>[External Systems]<br/>Use propulsion geometry, mass,<br/>and scaled engine data"]:::external
    end

    designer -- "Sets options and starts module" --> pd
    workflow -- "Triggers module each iteration" --> pd
    engdb -- "Supplies reference engines" --> pd
    upstream -- "Write aircraft inputs" --> acxml
    acxml -- "Supplies aircraft inputs" --> pd
    pd -- "Generates reports, plots,<br/>scaled engines, and logs" --> projout
    pd -- "Updates propulsion section" --> acxml
    acxml -- "Provides propulsion results" --> downstream
```

## Actors and External Systems

| Name | Kind | Role |
|---|---|---|
| **Aircraft Designer** | Person | Defines propulsor specifications in `acXML`, adjusts settings in `propulsion_design_conf.xml`, runs the module (manually or via RCE), and reviews the generated reports and plots. |
| **UNICADO Workflow (RCE)** | External System | Automated workflow environment (`rce-workflow`) that executes `propulsion_design` once per aircraft sizing iteration. |
| **Upstream UNICADO Modules** | External Systems | Modules in `aircraft-design/` that populate the aircraft inputs read by `propulsion_design` via `acXML`: `initial_sizing`, `constraint_analysis`, `wing_design`, `fuselage_design`, `empennage_design`, `systems_design`, and `weight_and_balance_analysis`. |
| **Engine Database** | External Data Store | Directory of unscaled reference engine datasets (`engineXML` and CSV performance tables) used as starting points for rubber engine scaling. |
| **Aircraft Exchange File (`acXML`)** | External Data Model | Central shared XML file representing the aircraft. `propulsion_design` reads aircraft requirements and geometry from it and writes finished propulsion results back under `/aircraft_exchange_file/component_design/propulsion`. |
| **Project Outputs** | Direct Output Files | Files written directly to the aircraft project folder: copied/adjusted engine files, HTML and XML reports, SVG plots, and the module log file (`propulsion_design.log`). |
| **Downstream UNICADO Modules** | External Systems | Modules in `aircraft-design/` that read `/aircraft_exchange_file/component_design/propulsion` from `acXML`: `aerodynamic_analysis`, `aeroelastic_analysis`, `constraint_analysis`, `empennage_design`, `landing_gear_design`, `mission_analysis`, `performance_assessment`, `systems_design`, `weight_and_balance_analysis`, and `wing_design`. |

## Next Zoom Level

To see the runnable application and the individual files and folders inside `propulsion_design`, continue to the [Container View](../container/README.md).
