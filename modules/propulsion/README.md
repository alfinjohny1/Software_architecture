# `propulsion_design` — Software Architecture Documentation

Architecture documentation for the UNICADO **`propulsion_design`** sizing module (`aircraft-design/propulsion_design/`, version `0.5.0`).

`propulsion_design` sizes aircraft engines to meet required thrust, constructs 3D nacelle and pylon geometry, positions each propulsor on the airframe, estimates propulsion mass, center of gravity, and inertia, and exports scaled engine decks and reports for downstream UNICADO modules.

## Documentation Structure

The documentation follows a progressive top-down structure combining the **C4 model** (System Context → Container → Component → Code-Level diagrams) and **arc42** views:

| Section | Standard | What It Answers |
|---|---|---|
| [System Context](context/README.md) | C4 Level 1 / arc42 | Who uses `propulsion_design`, what supplies its inputs, and where do its direct outputs go? |
| [Container View](container/README.md) | C4 Level 2 / arc42 | Which compiled application and separate configuration/output files make up the module? |
| [Component View](components/README.md) | C4 Level 3 / arc42 | How is the C++ source code inside `aircraft-design/propulsion_design/src/` organized into internal components? |
| [Component Responsibilities](responsibilities/README.md) | arc42 | What is each internal component responsible for, what does it not do, and where does it live in `src/`? |
| [Interfaces](interfaces/README.md) | arc42 | Which exact files, `acXML` paths, command-line rules, and error checks cross the module boundary? |
| [Dependencies](dependencies/README.md) | arc42 | How does `CMake` build the module, and which UNICADO, third-party, transitive, and runtime tools does it depend on? |
| [Configuration](configuration/README.md) | arc42 | Which settings can users configure in `propulsion_design_conf.xml` and `acXML`, and what are the known configuration gaps? |
| [Data Flow](data-flow/README.md) | DFD / arc42 | How do data move and transform mathematically and geometrically from input stores to output stores? |
| [Runtime View](runtime/README.md) | arc42 | In what exact order do stages and components execute when `propulsion_design` runs? |
| [Risks and Technical Debt](risks-technical-debt/README.md) | arc42 | Which known structural weaknesses affect maintainability, extensibility, and build reliability? |
| [Machine-Readable Models](machine-readable-model/README.md) | C4 Level 4 / Build XML | Editable `.drawio` diagrams covering the `CMake` build hierarchy and code-level execution flows. |
