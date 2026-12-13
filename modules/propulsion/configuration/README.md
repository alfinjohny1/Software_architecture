# Configuration (`propulsion_design`)

This page explains what users can configure before running `propulsion_design`, where each setting lives, what values are accepted by the current C++ implementation, and which template settings are not currently used.

Users configure `propulsion_design` in two XML files:
1. **`propulsion_design_conf.xml`** (`aircraft-design/propulsion_design/propulsion_design_conf.xml`): controls file paths, output switches, design methods, technology factors, position shifts, and engine/profile overrides.
2. **Aircraft Exchange File (`acXML`)**: defines the aircraft's energy carriers (`energy_carriers`) and propulsors (`propulsion/propulsor`), including engine type, fuel, thrust share, and mounting location.

---

## 1. Control Settings (`propulsion_design_conf.xml` → `control_settings`)

These general settings are read by UNICADO's shared `moduleBasics::RuntimeIO` framework and checked during `propulsion_design` execution:

| Exact XML Key (`control_settings/...`) | Default Value | Allowed Values / Purpose |
|---|---|---|
| `aircraft_exchange_file_name/value` | `UNICADO-SMR-01.xml` | Filename of the target aircraft exchange file (`acXML`). |
| `aircraft_exchange_file_directory/value` | `../projects/UNICADO/UNICADO-SMR-01/` | Folder containing the target `acXML`. |
| `own_tool_level/value` | `3` | Tool fidelity level passed to `aixml::saveDocument()` when saving `acXML`. |
| `console_output/value` | `mode_1` | Console verbosity: `mode_0` (off), `mode_1` (out/warn/err), `mode_2` (+ info), `mode_3` (+ debug). |
| `log_file_output/value` | `mode_1` | Log-file verbosity (`mode_0`–`mode_3`). |
| `log_file/value` | `propulsion_design.log` | Name of the output log file. |
| `report_output/value` | `true` | `true` / `false` — generates `propulsion_design_report.html`. **Note:** if `false`, SVG plots are also skipped even when `plot_output/enable` is `true` (`src/propulsion_design.cpp`). |
| `xml_output/value` | `true` | `true` / `false` — generates `propulsion_design_results.xml`. |
| `plot_output/enable/value` | `true` | `true` / `false` — generates SVG plots when `report_output` is also `true`. |
| `gnuplot_path/value` | `../gnuplot/` | Path to local `gnuplot` folder (`DEFAULT` uses UNICADO repo location), required only when plots are enabled. *(See [Risks and Technical Debt — TD-3](../risks-technical-debt/README.md#td-3-unstandardized-build-environments-and-missing-automated-buildtest-validation) regarding local environment path dependencies.)* |

---

## 2. Active Program Settings (`propulsion_design_conf.xml` → `program_settings`)

| Exact XML Key (`program_settings/...`) | Default Value | Accepted Values & Behavior |
|---|---|---|
| `method/engine_designer/value` | `Rubber` | **Only `"Rubber"` is implemented.** Any other string stops the module with an error. *(See gap note below & [TD-2](../risks-technical-debt/README.md#td-2-hard-coded-strategy-selection).)* |
| `method/nacelle_designer/value` | `Default` | **Only `"Default"` is implemented.** Any other string stops the module with an error. |
| `method/pylon_designer/value` | `Default` | **Only `"Default"` is implemented.** Any other string stops the module with an error. |
| `method/propulsion_integrator/value` | `Default` | **Only `"Default"` is implemented.** Any other string stops the module with an error. |
| `method/mass_analyzer/value` | `Default` | **Only `"Default"` is implemented.** Any other string stops the module with an error. |
| `path_engine_database/value` | `../databases/engines/` | Folder containing reference engine subfolders (`<model>/<model>.xml` + CSV decks). |
| `name_wing_engines/value` | `front_wing` | Name of the wing surface where wing-mounted engines are placed when an aircraft has multiple wings. If not found, logs a warning and uses the first wing. |
| `technology_factors/engine_mass/value` | `1.0` | Multiplier on scaled engine mass (`> 0.0`). Values `< 1.0` represent lighter future engines. |
| `technology_factors/nacelle_mass/value` | `1.0` | Multiplier on estimated nacelle mass (`> 0.0`). |
| `technology_factors/pylon_mass/value` | `1.0` | Multiplier on estimated pylon mass (`> 0.0`). |
| `technology_factors/engine_efficiency/value` | `1.0` | Scales fuel-flow CSV deck values by `1 + (1 - engine_efficiency)` (`> 0.0`). Values `> 1.0` decrease fuel flow (more efficient engine). |
| `repositioning/shift_x/value`, `shift_y/value`, `shift_z/value` | `0.0` m | Manual engine position offsets (`-5.0` to `+5.0` m). Applied in `integration::Default` as `x += shift_x`, `y += shift_z`, `z -= shift_y` (with symmetric sign handling for left/right wing engines). |
| `propulsion[@ID="Default" or @ID="n"]/engine/Rubber/engine_model/value` | `PW1127G-JM` | Preselects a reference engine model (e.g., `PW1127G-JM`, `V2527-A5`, `CROR`). If the `<engine_model>` node is omitted, `Rubber::select_engine()` automatically picks the database engine whose sea-level static thrust is closest to the required thrust. |
| `propulsion[@ID="Default" or @ID="n"]/nacelle/profile/value` | `nacelle.dat` | `"circle"`, `"ellipse"`, or a `.dat` filename inside the project geometry directory (`getGeometryDir()`). Case-insensitive (`ID="Default"` applies to all engines unless overridden by a numeric `ID`). |
| `propulsion[@ID="Default" or @ID="n"]/pylon/profile/value` | `pylon.dat` | Airfoil `.dat` filename inside `getGeometryDir()` (`ID="Default"` applies unless overridden by a numeric `ID`). |

---

## 3. Known Configuration Gaps and Technical Debt Contradictions

Several entries inside `propulsion_design_conf.xml` and `acXML` templates contradict or are ignored by the current C++ code. Keep these in mind when editing configuration files:

1. **Advertised engine methods that are not implemented (linked to [TD-2](../risks-technical-debt/README.md#td-2-hard-coded-strategy-selection)):**
   - `propulsion_design_conf.xml` lists `Selector: Empirical / Rubber / GasTurb` and includes empty `<Empirical><BPR>` and `<GasTurb>` blocks, but `PropulsionDesign::select_engine_designer()` (`src/propulsion_design.cpp`) hard-codes **only `"Rubber"`**. Choosing `"Empirical"` or `"GasTurb"` stops the run with an unsupported-method error.
   - Because engine preselection sits under `propulsion/engine/Rubber/engine_model/value`, the XML path is coupled directly to the `"Rubber"` method name.
2. **XML reads scattered across calculation classes (linked to [TD-1](../risks-technical-debt/README.md#td-1-direct-xml-coupling-within-calculation-operators)):**
   - Settings such as `engine_mass` and `engine_efficiency` are read independently by multiple strategy classes (`EngineDesigner`, `Rubber`, and `MassAnalyzer`).
   - When adjusting efficiency in an existing project engine deck, `Rubber::initialize()` and `Rubber::save()` query the generic path `module_configuration_file/program_settings/propulsion/engine/Rubber/engine_model/value` directly rather than passing a resolved per-engine model parameter.
   - Missing numeric nodes inside an engine XML file can silently default to `0.0` in the `engine` library rather than stopping with a clear configuration error.
3. **Template settings present in `propulsion_design_conf.xml` but NOT read by `propulsion_design`:**
   - `program_settings/propulsion/nacelle/duct_type` (`short`), `program_settings/propulsion/engine/Empirical/BPR`, `program_settings/propulsion/engine/GasTurb`, `control_settings/tex_report`, `control_settings/write_info_files`, and `control_settings/inkscape_path` are present in the XML file but have **zero effect** on `propulsion_design`.
4. **Longitudinal position wording mismatch in `acXML`:**
   - Some UNICADO `acXML` template comments say `"front or back"`, but `utility::get_parent_component()` (`src/utility.cpp`) accepts **only `"front"` or `"rear"`** (`"back"` throws an error).

---

## 4. Supported Engine Types, Fuels, and Mounting Positions (`acXML`)

### Engine Types and Energy Carriers

In `acXML`, `powertrain` + `type` are concatenated (`"turbo"` + `"fan"` → `"turbofan"`), and `energy_carrier_ID` links to `<energy_carriers>`.

| `powertrain` | `type` | Combined Engine Type | Supported `energy_carrier` Values | Implementation Status |
|---|---|---|---|---|
| `turbo` | `fan` | `Turbofan` | `kerosene`, `liquid_hydrogen` | Implemented across all 5 design steps |
| `openrotor` | `fan` | `Openrotorfan` | `kerosene` | Implemented across all 5 design steps |
| `turbo` | `prop` | `Turboprop` | `kerosene`, `liquid_hydrogen` | Recognized at startup (`utility::create_engine()`), but design step methods are not yet implemented (stops during `run()`) |

### Supported Mounting Positions (`position/parent_component`, `x`, `y`, `z`)

Verified from `src/integration/default/turbofan.cpp`, `src/integration/default/openrotorfan.cpp`, and `src/pylon/default/default_pylon.cpp`:

| Engine Type | `parent_component` | Allowed `x` | Allowed `y` | Allowed `z` | Supported Engine Count & Notes |
|---|---|---|---|---|---|
| **Turbofan** | `wing` | `front` | `left`, `right` | `under`, `over` | `2` or `4` wing engines |
| **Turbofan** | `wing_body` | `rear` | `left`, `right` | `over` | `1` or `2` engines (Blended Wing Body; checks empennage clearance) |
| **Turbofan** | `fuselage` | `rear` | `left`, `right` | `mid` | Exactly `2` fuselage engines |
| **Turbofan** | `empennage` | `front` | `mid` | `in` | `1` vertical-tail engine (no pylon built) |
| **Openrotorfan** | `wing` | `front` | `left`, `right` | `under`, `in`, `over` | `2` or `4` wing engines |
| **Openrotorfan** | `fuselage` | `rear` | `left`, `right` | `mid`, `over` | Exactly `2` fuselage engines |
| **Openrotorfan** | `empennage` | `front` | `mid` | `in` | `1` vertical-tail engine (no pylon built) |

---

## 5. Beginner Configuration Examples

### Example A — Minimal `propulsion_design_conf.xml` Program Settings (with Engine 0 Override)

```xml
<program_settings>
  <method>
    <engine_designer><value>Rubber</value></engine_designer>
    <nacelle_designer><value>Default</value></nacelle_designer>
    <pylon_designer><value>Default</value></pylon_designer>
    <propulsion_integrator><value>Default</value></propulsion_integrator>
    <mass_analyzer><value>Default</value></mass_analyzer>
  </method>
  <path_engine_database><value>../databases/engines/</value></path_engine_database>
  <name_wing_engines><value>front_wing</value></name_wing_engines>
  <technology_factors>
    <engine_mass><value>1.0</value></engine_mass>
    <nacelle_mass><value>1.0</value></nacelle_mass>
    <pylon_mass><value>1.0</value></pylon_mass>
    <engine_efficiency><value>1.05</value></engine_efficiency> <!-- 5% lower fuel flow -->
  </technology_factors>
  <repositioning>
    <shift_x><value>0.0</value></shift_x>
    <shift_y><value>0.0</value></shift_y>
    <shift_z><value>0.0</value></shift_z>
  </repositioning>
  <!-- Default settings applied to all engines -->
  <propulsion ID="Default">
    <engine><Rubber><engine_model><value>PW1127G-JM</value></engine_model></Rubber></engine>
    <nacelle><profile><value>nacelle.dat</value></profile></nacelle>
    <pylon><profile><value>pylon.dat</value></profile></pylon>
  </propulsion>
  <!-- Optional override for propulsor ID="0" only (uses elliptical nacelle cross-section) -->
  <propulsion ID="0">
    <nacelle><profile><value>ellipse</value></profile></nacelle>
  </propulsion>
</program_settings>
```

### Example B — Defining One Under-Wing Kerosene Turbofan in `acXML`

```xml
<design_specification>
  <energy_carriers>
    <energy_carrier ID="0"><value>kerosene</value></energy_carrier>
  </energy_carriers>
  <propulsion>
    <propulsor ID="0">
      <powertrain><value>turbo</value></powertrain>
      <type><value>fan</value></type>
      <position>
        <parent_component><value>wing</value></parent_component>
        <x><value>front</value></x>      <!-- Use "front" or "rear" (not "back") -->
        <y><value>right</value></y>      <!-- Pair with a matching "left" engine for symmetry -->
        <z><value>under</value></z>
      </position>
      <energy_carrier_ID><value>0</value></energy_carrier_ID>
      <thrust_share><value>0.5</value></thrust_share> <!-- All propulsor shares must sum to 1.0 -->
    </propulsor>
  </propulsion>
</design_specification>
```
