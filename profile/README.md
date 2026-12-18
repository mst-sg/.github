# Moore Solution Technology

Moore Solution Technology Pte. Ltd. (`MST`) builds engineering tools and coordination workflows for semiconductor and industrial teams.

MST focuses on three practical workstreams:

- mature-node MPW tapeout and manufacturing coordination;
- NeuroBox D P&ID-to-native-SOLIDWORKS assembly proposal workflows for semiconductor equipment makers;
- RFQ-based sourcing support for industrial parts, BOMs, drawing-based parts and semiconductor materials.

## MPW And Prototype Silicon

MST helps fabless teams, university labs, research groups and industrial chip developers prepare mature-node MPW requests for review.

The public first step is a non-confidential brief:

- target node or acceptable node range;
- process family;
- estimated die area;
- sample quantity;
- package, wafer-probe and final-test assumptions;
- target timeline;
- customer country or region;
- end-use context;
- NDA / PDK status.

Public intake should not include GDS, OASIS, netlists, RTL, source code, PDK files, schematics, masks or proprietary design IP.

MST is not a wafer foundry and does not manufacture wafers directly. Availability, pricing, PDK access, schedule, package/test scope and manufacturing route are confirmed case by case through the appropriate review path.

## Public Tools & Cloud CAD Workbench

Public open-source repositories:

- [mst-sg/mst-brepa-benchmark](https://github.com/mst-sg/mst-brepa-benchmark) - MIT-licensed **MST-BRepA v5-MechAware** benchmark & verification kit (26.02M B-Rep model, 93,386 B-Rep graphs, MFCAD++ 99.87% mIoU, 83.95% 3D Port Seg, 0.07 ms pure-CPU PDM 3D duplicate search, 100% SOLIDWORKS 2024 SP5 clean rebuild) + 100% offline local STEP folder duplicate pre-auditor.
- [mst-sg/semi-f78-igs-step-library](https://github.com/mst-sg/semi-f78-igs-step-library) - MIT-licensed clean-room **SEMI F78 IGS 1.125" & 1.500" 3D STEP library** (30 OpenCASCADE B-Rep substrate blocks & flat-bottom surface-mount valves/MFC/filters + 2 assembled Gas Box STEP/BOM/SOLIDWORKS macro packs).
- [mst-sg/mst-cad-mcp](https://github.com/mst-sg/mst-cad-mcp) - MIT-licensed MCP server (13 tools) for mechanical & semiconductor CAD: offline DXF/STEP inspection, offline STEP folder duplicate pre-audit & SEMI F78 IGS catalog + cloud MST-BRepA v5 STEP→SOLIDWORKS Feature Tree, 0.07 ms PDM 3D dedup, P&ID→3D Gas Box, 2D→3D STEP & DrawingDiff V2 via [app.mst-us.ai](https://app.mst-us.ai/step-to-feature-tree).
- [mst-sg/mechanical-design-tools](https://github.com/mst-sg/mechanical-design-tools) - MIT-licensed browser tools for drawing-to-BOM extraction, BOM revision comparison, title block registers, P&ID tag checks, and delivery package verification ([live directory](https://mst-us.ai/tools/)).
- [mst-sg/mpw-tools](https://github.com/mst-sg/mpw-tools) - browser tools for MPW readiness, no-GDS RFQ preparation, local GDSII metadata inspection, PDK/NDA checklists, P&ID intake and BOM/RFQ cleanup ([live directory](https://mst-sg.com/tools/)).
- [mst-sg/semiconductor-prototyping-reference](https://github.com/mst-sg/semiconductor-prototyping-reference) ([Web Portal](https://mst-sg.github.io/semiconductor-prototyping-reference/)) - CC-BY-4.0 open engineering reference tables (Markdown + CSV) for [ALNP & ALNC open-cavity IC packages](https://mstchip.com/store/empty-ic-packages), [Kovar & ceramic IC package lids](https://mstchip.com/store/ic-package-lids), [QFN/QFP test & burn-in sockets](https://mstchip.com/store/ic-test-sockets), 569 datasheet-screened molded power inductor cross-references ([alternatives](https://mstchip.com/alternatives)), [AS568 FFKM/FKM semiconductor O-rings](https://mstchip.com/store/as568-o-rings), and [monocrystalline silicon chamber parts](https://mstchip.com/store/silicon-parts).

### MST AI Engineer Cloud (`app.mst-us.ai`)

Self-serve browser CAD & BIM workbench for non-confidential evaluation and quick commercial conversions (free online 3D preview & inspection, pay-per-export starting at $2.99):

- **Dumb STEP → Native SOLIDWORKS Feature Tree & CNC DFM (`MST-BRepA v5-MechAware`)**: Reverse-engineer dumb STEP solids into machining features, CNC DFM checks, 3D assembly ports & verified SOLIDWORKS 2024 SP5 Feature Tree VBA macros — https://app.mst-us.ai/step-to-feature-tree (live benchmarks: https://app.mst-us.ai/benchmarks/mst-brepa-v3)
- **PDM 3D Duplicate Audit (`0.07 ms` Pure CPU)**: Uncover hidden duplicate 3D STEP/DWG parts across opaque PDM part numbers — https://app.mst-us.ai/pdm-duplicate-search
- **P&ID to 3D Semiconductor Gas Box & Rule BOM (IGS 1.125" / 1.500" & 1/4" VCR)**: Upload a P&ID PDF/DXF or open our built-in 3-stick SiH4+N2+Vent gas box and switch 1-click between SEMI F78 IGS surface-mount blocks and 1/4" VCR orbital-weld assemblies with instant Rule BOM & SOLIDWORKS VBA macro — https://app.mst-us.ai/pid-to-3d
- **2D CAD to Editable 3D STEP/IFC**: Convert orthographic 2D DXF/DWG drawings into B-Rep solid STEP models with deterministic OpenCASCADE HLR projection verification — https://app.mst-us.ai/2d-to-3d
- **Library-Driven 3D STEP Assembly**: Bind standard catalog fittings or upload your own `.step`/`.stp` part library to assemble matched components with OpenCASCADE port geometry — https://app.mst-us.ai/2d-to-3d/library-driven-assembly
- **Equipment Envelope & Revit Clearance Pack**: Convert multi-view vendor equipment drawings into BIM/IFC/Revit clearance envelopes and MEP connection zones — https://app.mst-us.ai/2d-to-3d/revit-equipment-clearance-zone
- **Visual 2D Drawing Revision Diff**: Pixel-accurate overlay comparison and fake-dimension inspection for PDF/DXF/DWG revisions — https://app.mst-us.ai/drawing-diff

*(For confidential production drawings, ITAR/NDA projects, or private PDM/ERP part libraries, deploy the Enterprise On-Premise edition via NeuroBox D.)*

MPW service overview:

- https://mst-sg.com/mpw/

No-GDS first brief guide:

- https://mst-sg.com/mpw/start-mpw-rfq-without-gds/

Plan a test chip:

- [2027 mature-node MPW planning windows](https://mstchip.com/mpw/guides/2027-mature-node-mpw-schedule)
- [Request a non-confidential feasibility check](https://mstchip.com/mpw)

## NeuroBox D

NeuroBox D is built for semiconductor equipment makers that design gas cabinets, gas panels, gas sticks and process modules.

The workflow combines P&ID understanding, tag/BOM context, customer part libraries, interface rules and spatial constraints to prepare reviewable native SOLIDWORKS assembly proposals and command plans for engineering approval.

Product page:

- https://mst-sg.com/pid-to-native-solidworks-assembly/

## Contact

- Cloud CAD Workbench: https://app.mst-us.ai/
- US Engineering Site: https://mst-us.ai/
- Website: https://mst-sg.com/
- Store / RFQ: https://mstchip.com/
- Email: sales@mst-sg.com
- LinkedIn: https://www.linkedin.com/company/mst-sg/
- Hugging Face: https://huggingface.co/mst-sg/MST-BRepA-v5-MechAware
- Crunchbase: https://www.crunchbase.com/organization/moore-solution-technology

