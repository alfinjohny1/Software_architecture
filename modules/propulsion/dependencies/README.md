# Dependencies (`propulsion_design`)

This page documents how `propulsion_design` is assembled in the `CMake` build system and which UNICADO libraries, third-party libraries, and external tools it depends on. For the detailed multi-level CMake and file-level dependency diagrams, see [`PropulsionDesign_CMake.drawio`](../machine-readable-model/PropulsionDesign_CMake.drawio).

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
flowchart LR
    classDef build fill:#08427B,stroke:#052E56,color:#FFFFFF
    classDef module fill:#1168BD,stroke:#0B4884,color:#FFFFFF
    classDef ulib fill:#438DD5,stroke:#2E6295,color:#FFFFFF
    classDef third fill:#6B7280,stroke:#4B5563,color:#FFFFFF
    classDef indirect fill:#CBD5E1,stroke:#64748B,color:#000000

    subgraph cmake_hierarchy["CMake Build Hierarchy"]
        direction TB
        root["unicado-package/CMakeLists.txt<br/>[Top-Level Build]"]:::build
        ad["aircraft-design/CMakeLists.txt<br/>[Aircraft Design Package]"]:::build
        root --> ad
    end

    pd["<b>propulsion_design</b><br/>[Module Build Target]<br/>aircraft-design/propulsion_design/CMakeLists.txt"]:::module
    ad --> pd

    subgraph direct_libs["Directly Linked Libraries (CMakeLists.txt)"]
        direction TB
        u1["UnicadoLibs::moduleBasics<br/>[Lifecycle, RuntimeIO, HTML, SVG]"]:::ulib
        u2["UnicadoLibs::strategy<br/>[Header target in moduleBasics: Strategy base]"]:::ulib
        u3["UnicadoLibs::aixml<br/>[XML file reading and writing]"]:::ulib
        u4["UnicadoLibs::aircraftGeometry2<br/>[3D wing, fuselage, nacelle, pylon geometry]"]:::ulib
        u5["UnicadoLibs::engine<br/>[Engine XML, CSV decks, N1 off-take model]"]:::ulib
        u6["UnicadoLibs::atmosphere<br/>[ISA atmospheric model]"]:::ulib
        t1["Eigen3::Eigen<br/>[3D vectors and 3x3 inertia matrices]"]:::third
        t2["Matplot++::matplot<br/>[Bucket-curve plotting library]"]:::third
    end

    subgraph indirect_deps["Indirect Libraries & Optional Runtime Tool"]
        direction TB
        ind1["Transitive Libraries<br/>runtimeInfo, unitConversion (G_FORCE),<br/>CGAL, Boost (boost/range.hpp)"]:::indirect
        ind2["gnuplot [External Tool]<br/>Invoked internally by Matplot++<br/>only for bucket-curve SVG plot"]:::indirect
    end

    pd --> u1
    pd --> u2
    pd --> u3
    pd --> u4
    pd --> u5
    pd --> u6
    pd --> t1
    pd --> t2
    u1 -. "Brings in headers" .-> ind1
    u4 -. "Brings in headers" .-> ind1
    t2 -. "Calls behind the scenes<br/>when plots enabled" .-> ind2
```

## 1. Directly Linked Libraries (`aircraft-design/propulsion_design/CMakeLists.txt`)

These eight libraries are explicitly linked into the `propulsion_design` target via `target_link_libraries`:

| Exact CMake Target | Category | Headers Included in `src/` | Purpose |
|---|---|---|---|
| `UnicadoLibs::moduleBasics` | UNICADO Library | `moduleBasics/module.h`, `html.h`, `report.h`, `svg.h` | Provides the `Module` five-stage lifecycle (`initialize` → `run` → `update` → `report` → `save`), `RuntimeIO` path/switch access, HTML report generation, and direct C++ SVG drawing. |
| `UnicadoLibs::strategy` | UNICADO Header Target (defined inside `libraries/moduleBasics/CMakeLists.txt`) | `moduleBasics/strategySelector.h` | Exposes the `Strategy` base class inherited by `PropulsionStrategy`. |
| `UnicadoLibs::aixml` | UNICADO Library | `aixml/node.h`, `aixml/endnode.h` | Reads and writes `acXML`, `propulsion_design_conf.xml`, `propulsion_design_results.xml`, and engine XML files. |
| `UnicadoLibs::aircraftGeometry2` | UNICADO Library | `aircraftGeometry2/airfoil_surface.h`, `fuselage.h`, `geometry/builder.h`, `geometry/entity3d.h`, `geometry/surface.h`, `io/convert.h`, `io/dat.h`, `processing/measure.h`, `processing/transform.h` | Builds 3D multi-section surfaces for wings, fuselages, empennage, nacelles, and pylons; reads `.dat` profiles; measures centroids (CG) and inertia tensors; converts geometry to `acXML`. |
| `UnicadoLibs::engine` | UNICADO Library | `engine/engine.h`, `engine/engine_data.h`, `engine/engine_deck.h` | Parses reference engine XML and CSV decks (`DeckData::from_csv`), interpolates engine performance, and computes `N1` operating points with bleed/shaft off-take penalties. |
| `UnicadoLibs::atmosphere` | UNICADO Library | `atmosphere/atmosphere.h` | Initializes ISA atmospheric conditions with `delta_ISA` offsets for engine scaling and bucket-curve evaluation. |
| `Eigen3::Eigen` | Third-Party Library | `Eigen/Dense` | Provides `Eigen::Vector3d` (center of gravity vectors) and `Eigen::Matrix3d` (3×3 inertia tensors) in `PointMass` and `MassAnalyzer`. |
| `Matplot++::matplot` | Third-Party Library | `matplot/matplot.h` | Generates the cruise thrust-vs.-TSFC bucket-curve chart (`propulsion_design_bucket_curve.svg`). |

## 2. Indirect (Transitive) Libraries Used in Source Code

A **transitive** library is not listed in `propulsion_design/CMakeLists.txt` directly, but is pulled in automatically because one of the direct libraries above depends on it:

| Library | How Used in `propulsion_design/src/` | Brought In Via |
|---|---|---|
| `runtimeInfo` | `#include <runtimeInfo/runtimeInfo.h>` (`src/utility.cpp`) for console and log-file messaging (`myRuntimeInfo`) | `UnicadoLibs::moduleBasics` |
| `unitConversion` | `G_FORCE` physical constant (`src/propulsion_design.cpp`) for converting mass to weight | `UnicadoLibs::atmosphere` / `UnicadoLibs::moduleBasics` |
| `CGAL` | 3D points, vectors, directions, and parallel checks (`CGAL::ORIGIN`, `CGAL::parallel`) across geometry and integration files | `UnicadoLibs::aircraftGeometry2` |
| `Boost` | `#include <boost/range.hpp>` (`src/report/create_plots.cpp`) and `boost::array` (`src/engine_design/engine_design.cpp`) | `UnicadoLibs::aircraftGeometry2` / `UnicadoLibs::engine` |

## 3. Optional Test Dependencies (`aircraft-design/propulsion_design/test/CMakeLists.txt`)

Built only when CMake options `BUILD_UNITTEST` or `BUILD_BLACKBOXTESTS` are enabled:

| Exact CMake Target | Used By | Purpose |
|---|---|---|
| `GTest::gtest_main` / `GTest::gtest` | `test_propulsion_design` and `blackbox_propulsion_design` | GoogleTest unit-testing and black-box testing framework. |
| `UnicadoLibs::blackboxTest` | `blackbox_propulsion_design` | UNICADO black-box test runner helper library. |

## 4. Optional External Runtime Tool

| Tool | When Required | Purpose |
|---|---|---|
| **`gnuplot`** | Only when both `report_output` and `plot_output/enable` are `true` | Invoked behind the scenes by `Matplot++` (`src/report/create_plots.cpp`) to render `propulsion_design_bucket_curve.svg`. All other SVG plots (`top_view`, `nacelle_front`, `nacelle_side`) are generated directly in C++ without `gnuplot`. |

> For known build-environment standardization and test-automation gaps, see [Risks and Technical Debt — TD-3](../risks-technical-debt/README.md#td-3-unstandardized-build-environments-and-missing-automated-buildtest-validation).
