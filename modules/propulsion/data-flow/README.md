# Data Flow (`propulsion_design`)

This page shows how data move, transform, and are stored across the `propulsion_design` module using a standard **Data Flow Diagram (DFD)**. It focuses strictly on data movement and mathematical/geometric transformations rather than step-by-step control flow (see [Runtime](../runtime/README.md) for execution sequence).

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
flowchart LR
    classDef store fill:#1168BD,stroke:#0B4884,color:#FFFFFF
    classDef external fill:#999999,stroke:#6B6B6B,color:#FFFFFF
    classDef process fill:#85BBF0,stroke:#5D82A8,color:#000000

    subgraph in_stores["Input Data Stores (from Container View)"]
        direction TB
        d_ac_in[("D1: Aircraft Exchange File (acXML)<br/>[External XML File]")]:::external
        d_conf[("D2: propulsion_design_conf.xml<br/>[Container: XML Config File]")]:::store
        d_engdb[("D3: Engine Database<br/>[External Folder]")]:::external
        d_geom[("D4: Geometry & Airfoil Profiles<br/>[External Folder]")]:::external
    end

    subgraph procs["Data Transformation Processes (inside propulsion_design)"]
        direction TB
        p1(["P1: Compute Required Thrust & Build Airframe<br/>src/propulsion_design.cpp, src/utility.cpp"]):::process
        p2(["P2: Select & Scale Engine<br/>src/engine_design/engine_design.cpp, rubber/*.cpp"]):::process
        p3(["P3: Build Nacelle & Core Surfaces<br/>src/nacelle/default/default_nacelle.cpp, turbofan.cpp, openrotorfan.cpp"]):::process
        p4(["P4: Compute 3D Engine Position<br/>src/integration/default/default_integration.cpp, turbofan.cpp, openrotorfan.cpp"]):::process
        p5(["P5: Build Pylon Surface<br/>src/pylon/default/default_pylon.cpp, turbofan.cpp, openrotorfan.cpp"]):::process
        p6(["P6: Estimate Mass, CG & Inertia<br/>src/mass/point_mass.cpp, default/turbofan.cpp, default/openrotorfan.cpp"]):::process
        p7(["P7: Package XML Results, Reports & Plots<br/>src/io/aircraft_xml.cpp, src/report/report_data.cpp, create_*.cpp"]):::process
    end

    subgraph out_stores["Output Data Stores (from Container View)"]
        direction TB
        d_proj[("D5: Project Engine Directory<br/>[Container: Folder]")]:::store
        d_ac_out[("D1: Aircraft Exchange File (acXML)<br/>[External XML File]")]:::external
        d_rep[("D6: Reports & Plots<br/>[Container: Folder]")]:::store
    end

    d_ac_in -- "T/W, MTOM, cruise condition,<br/>off-takes, propulsors, airframe XML" --> p1
    d_conf -- "Methods, tech factors,<br/>shifts, profile & model overrides" --> p2
    d_engdb -- "Reference engineXML & CSV decks" --> p2
    d_geom -- "Airframe, nacelle & pylon .dat contours" --> p3

    p1 -- "Per-engine required thrust,<br/>off-takes & cruise condition" --> p2
    p2 -- "Scale factor, scaled dimensions,<br/>fan diameter & dry mass" --> p3
    p3 -- "3D nacelle & core surfaces" --> p4
    p1 -- "3D wing, fuselage &<br/>empennage surfaces" --> p4
    p4 -- "Global 3D engine position" --> p5
    p5 -- "3D pylon surface" --> p6
    p6 -- "Engine, nacelle & pylon<br/>mass, CG & inertia" --> p7

    p2 -- "Copied engineXML &<br/>efficiency-scaled *_WF.csv" --> d_proj
    p7 -- "component_design/propulsion subtree" --> d_ac_out
    p7 -- "HTML report, XML results & SVG plots" --> d_rep
```

## Data Transformations and Equations

Every mathematical and geometric transformation implemented inside `aircraft-design/propulsion_design/src/` is summarized below. Internal thermodynamic deck interpolation and shaft/bleed off-take penalty iterations are delegated to the external UNICADO library `UnicadoLibs::engine` (`libraries/engine/`).

| Process | Transformation / Formula | Exact Source File(s) |
|---|---|---|
| **P1 — Thrust & Off-take Allocation** | Total required thrust: `total_thrust = G_FORCE × MTOM × (T/W)` (N). Per propulsor: `required_thrust_i = total_thrust × thrust_share_i`; `offtakes_i = total_offtakes × thrust_share_i`. | `src/propulsion_design.cpp`, `src/utility.cpp` |
| **P2 — Rubber Engine Scaling** | Unscaled reference SLST (`T_unscaled_SLST`) is evaluated at sea-level static takeoff (`altitude = 0`, `Mach = 0`, zero off-takes). Scale factor: `SF = required_thrust_i / T_unscaled_SLST` (defaults to `1.0` if required thrust `<= 0`). Raymer scaling: `height`, `width`, and `fan_diameter` scale with `SF^0.5`; `length` scales with `SF^0.4`; `engine_dry_mass = dry_mass_ref × SF^1.1 × engine_mass_tech_factor`. For `Openrotorfan`, cruise tip Mach is also checked (`> 1.2` emits a warning). | `src/engine_design/rubber/turbofan.cpp`, `src/engine_design/rubber/openrotorfan.cpp` |
| **P2 — Efficiency Deck Scaling** | Fuel-flow CSV deck values (`*_WF.csv`, entries `!= -9999`) are multiplied by `1 + (1 - engine_efficiency)`. If an existing project engine XML already contains a different `engine_xml_efficiency_factor`, an incremental factor `new_eff = 2 - (2 - efficiency_factor) / (2 - engine_xml_efficiency_factor)` is applied first. | `src/engine_design/engine_design.cpp`, `src/engine_design/rubber/rubber_design.cpp` |
| **P2 — Per-Engine Cruise Bucket Point** | Steps `N1` from `idle` upward in `0.01` increments at cruise `(Mach, Altitude, delta_ISA)` with off-takes (passing `shaft_power / 1000`) until `TSFC = fuel_flow / thrust` begins increasing, recording the minimum-TSFC `(thrust, TSFC)` point. | `src/engine_design/rubber/rubber_design.cpp` (`Rubber::calculate_bucket_point()`) |
| **P3 — Nacelle & Core 3D Surfaces** | Fits inner diameter `max(width, height, fan_diameter)` to the selected `.dat` or elliptical cross-section and builds a multi-section 3D surface: 4 sections (`1.0 → 1.21 → 1.21 → 1.0`) for `Turbofan`, or 12 sections (`0.0 → 0.3 → 0.4 → 1.0 → ... → 0.2`) for `Openrotorfan`, plus an inner engine core surface. | `src/nacelle/default/default_nacelle.cpp`, `turbofan.cpp`, `openrotorfan.cpp` |
| **P4 — 3D Engine Placement** | Computes global 3D coordinates on the target parent surface (`Wing`, `WingBody`, `Fuselage`, or `Empennage`) and applies user repositioning offsets (`x += shift_x`, `y += shift_z`, `z -= shift_y`, mirrored symmetrically for left/right engines). Falls back to `(0, 0, 0)` if airframe geometry is missing. | `src/integration/default/default_integration.cpp`, `turbofan.cpp`, `openrotorfan.cpp` |
| **P5 — Pylon 3D Surface** | Computes attachment points between the nacelle and parent surface and builds a 2-section 3D airfoil surface from the selected `.dat` profile (skipped if `Vertical::In` or airframe geometry is missing). | `src/pylon/default/default_pylon.cpp`, `turbofan.cpp`, `openrotorfan.cpp` |
| **P6 — Component Mass, CG & Inertia** | **Engine:** if dry mass is `0.0`, fallback regression `tf_engine × (0.0159 × thrust + 306.57)` (`× 1.2` for `Openrotorfan`); local CG at `(0.5 × length, 0, 0)`; solid-cylinder inertia using `r_avg = (height + width) / 4` (`I_xx = m·r_avg²/2`, `I_yy = I_zz = m·(3·r_avg² + length²)/12`). **Nacelle:** mass `tf_nacelle × (0.0039 × thrust + 595.42)`; CG and inertia via `geom2::measure::centroid()` and `geom2::measure::inertia()`. **Pylon** (if geometry exists): mass `tf_pylon × (0.0024 × thrust + 233.29)` (`× 1.5` for `Openrotorfan`); CG and inertia via `geom2::measure`. **Combined assembly:** `operator+(PointMass, PointMass)` sums masses, computes mass-weighted CG, and combines inertia tensors using Steiner's parallel-axis theorem. | `src/mass/default/turbofan.cpp`, `src/mass/default/openrotorfan.cpp`, `src/mass/point_mass.cpp` |
| **P7 — Report Curves & Totals** | Samples 100 evenly spaced `N1` points from `idle` to `takeoff` at cruise `(Mach, Altitude, delta_ISA)` to build combined aircraft `BucketCurve` objects (`"with offtakes"` and `"without offtakes"`), finds the minimum-TSFC bucket point, and sums total SLST, sea-level max takeoff thrust, and takeoff fuel flow across all installed propulsors. | `src/report/report_data.cpp` (`report::generate_data()`, `BucketCurve::from_engine_data()`) |

## Related Views

- For the exact chronological order in which these steps execute during a run, see [Runtime](../runtime/README.md).
- For the exact XML paths and files crossing the module boundary, see [Interfaces](../interfaces/README.md).
