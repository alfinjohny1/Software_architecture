# Container View (`propulsion_design`)

This page zooms into the `propulsion_design` module from the [System Context](../context/README.md) (C4 Level 2 — Container Diagram), showing its compiled application and the separate configuration and output files it reads and writes.

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
flowchart LR
    classDef person fill:#08427B,stroke:#052E56,color:#FFFFFF
    classDef container fill:#438DD5,stroke:#2E6295,color:#FFFFFF
    classDef store fill:#1168BD,stroke:#0B4884,color:#FFFFFF
    classDef external fill:#999999,stroke:#6B6B6B,color:#FFFFFF

    subgraph triggers["Inputs & External Data"]
        direction TB
        designer(["Aircraft Designer<br/>[Person]"]):::person
        workflow["UNICADO Workflow (RCE)<br/>[External System]"]:::external
        engdb[("Engine Database<br/>[External Folder: engineXML & CSV]")]:::external
        geomdir[("Geometry & Airfoil Profiles<br/>[External Folder: .dat Files]")]:::external
    end

    subgraph module_boundary["propulsion_design [Module]"]
        direction LR
        conf[("propulsion_design_conf.xml<br/>[Container: XML Config File]<br/>Stores selected methods, factors,<br/>shifts, and folder paths")]:::store
        app["<b>propulsion_design</b><br/>[Container: Compiled Application]<br/>Runs engine sizing, nacelle & pylon<br/>geometry, placement, mass,<br/>and reporting"]:::container
        subgraph module_outputs["Direct Output Stores"]
            direction TB
            projeng[("Project Engine Directory<br/>[Container: Folder]<br/>Copied and efficiency-adjusted<br/>engineXML & CSV files")]:::store
            repdir[("Reports & Plots<br/>[Container: Folder]<br/>HTML report, XML results,<br/>and SVG plots")]:::store
            logfile[("propulsion_design.log<br/>[Container: Log File]<br/>Console and run logs")]:::store
        end
    end

    acxml[("Aircraft Exchange File (acXML)<br/>[External XML File]<br/>Shared aircraft inputs and<br/>propulsion results")]:::external

    designer -- "Edit XML settings" --> conf
    conf -- "Read XML settings" --> app
    workflow -- "Run each design iteration" --> app
    engdb -- "Read reference engine files" --> app
    geomdir -- "Read nacelle and pylon<br/>profile files" --> app

    app -- "Copy and save scaled<br/>engine decks" --> projeng
    app -- "Write HTML, XML, and<br/>SVG files" --> repdir
    app -- "Write run and error logs" --> logfile
    app -- "Read aircraft inputs and<br/>update propulsion results" <--> acxml
```

## Containers Inside `propulsion_design`

| Container | Type | Purpose |
|---|---|---|
| **`propulsion_design`** | Compiled C++ Application (`aircraft-design/propulsion_design/src/`) | Standalone program that reads inputs, executes all five propulsion engineering steps, updates `acXML`, and generates outputs. |
| **`propulsion_design_conf.xml`** | XML Configuration File (`aircraft-design/propulsion_design/propulsion_design_conf.xml`) | Controls file paths, output switches (HTML/XML/plots/logs), selected design methods (`Rubber`, `Default`), technology factors, repositioning shifts, and per-engine profile overrides. |
| **Project Engine Directory** | Folder (`engineXML` & CSV files) | Stores copied reference engine folders and efficiency-adjusted fuel-flow tables (`*_WF.csv`) for the active aircraft project. |
| **Reports & Plots** | Folder (HTML, XML, and SVG files) | Stores `propulsion_design_report.html` (with `style.css`), `propulsion_design_results.xml`, and SVG plots (`propulsion_design_bucket_curve.svg`, `propulsion_design_top_view.svg`, and nacelle front/side views). |
| **`propulsion_design.log`** | Plain-Text Log File | Records execution status, warnings, and error messages according to the configured logging level (`log_file_output`). |

## External Files and Systems Connected to These Containers

| External Element | Type | Interaction |
|---|---|---|
| **Aircraft Exchange File (`acXML`)** | External XML File | Shared across UNICADO modules. Read at startup for aircraft sizing inputs and updated before saving with finished propulsion geometry, performance, and mass data. |
| **Engine Database** | External Folder (`engineXML` & CSV) | Read-only catalog of unscaled reference engine datasets (`path_engine_database`). |
| **Geometry & Airfoil Profiles** | External Folder (`.dat` files) | Read-only contour files used to construct airframe surfaces, nacelle cross-sections, and pylon airfoils. |

## Next Zoom Level

To look inside the **`propulsion_design` [Compiled Application]** container and see its internal C++ components, continue to the [Component View](../components/README.md).
