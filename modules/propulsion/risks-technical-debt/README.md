# Risks and Technical Debt (`propulsion_design`)

This page summarizes three structural technical debts identified in the `propulsion_design` module and its build environment.

| ID | Technical Debt | Related Requirement |
|---|---|---|
| **TD-1** | Direct XML Coupling within Calculation Operators | R2 — Explicit Component Responsibilities & Interfaces |
| **TD-2** | Hard-Coded Strategy Selection | R3 — Standardized Extension Points |
| **TD-3** | Unstandardized Build Environments and Missing Automated Build/Test Validation | R6 — Dependency Standardization & Build Validation |

---

## TD-1: Direct XML Coupling within Calculation Operators

### Description
Although top-level phase boundaries (`initialize`, `run`, `update`, `report`, `save`) are clear, formal interface contracts between submodules remain missing. Internal calculation submodules do not communicate solely through explicit, standardized input and output parameters; instead, they directly query raw XML configuration files (`propulsion_design_conf.xml`) and aircraft exchange files (`acXML`) during execution. For example, sizing routines in the engine, integration, and mass submodules actively search through the XML file in the middle of their mathematical operations and coded processes.

### Problems when Not Addressed
- **Redundant reads and hidden input requirements:** The same data (such as engine mass parameters) are parsed separately across multiple submodules, creating implicit input requirements that are hidden from a developer's understanding of the module unless they read its entire source code.
- **Silent risk of corrupted outputs:** Missing XML entries can default to zero rather than alerting the user with an explicit error message, which creates a risk for downstream aircraft calculations by feeding them corrupted or incorrect outputs.

---

## TD-2: Hard-Coded Strategy Selection

### Description
The `propulsion_design` module bypasses UNICADO's central strategy registry (`StrategySelector`) and relies instead on manually hard-coded decision branches (`if / else`) inside `propulsion_design.cpp` to choose and launch its calculation methods. While UNICADO was designed so developers can integrate new design methods dynamically without altering core framework code, `propulsion_design` performs five distinct sub-tasks—engine sizing, nacelle geometry, airframe positioning, pylon design, and mass calculation—each requiring different setup data, which makes a uniform, automatic loading system harder to implement.

### Problems when Not Addressed
- **Obstacles to adding or testing new methods:** Whenever new calculation methods are to be tested or integrated, developers must manually alter the core coordinator file (`propulsion_design.cpp`), creating a development bottleneck.
- **Increased risk of breaking existing workflows:** Editing the central module coordinator for every new method increases merge-conflict risk and the chance of accidentally breaking existing workflows.

---

## TD-3: Unstandardized Build Environments and Missing Automated Build/Test Validation

### Description
External software dependencies, local environment setups, and build configuration scripts are not fully standardized across developer environments. While dependency diagrams document required libraries and headers, visual diagrams alone do not validate build environments, and standardized build configuration templates and automated compilation and test validation checks are incomplete.

### Problems when Not Addressed
- **Frequent build and runtime errors:** Library version drift, conflicting local environment setups, and missing setup standardization cause recurring build and runtime failures across diverse research computing environments and operating systems.
- **Unverified changes:** Without automated compilation and test validation checks integrated into the workflow, build regressions or broken module behavior are not caught automatically before integration.
