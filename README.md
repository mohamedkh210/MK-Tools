# MK Tools — Electrical BIM & CAD Automation Suite

A production-ready suite of **Autodesk Revit (2021–2026)** C# add-ins and **AutoCAD** AutoLISP electrical automation tools built by **Muhammed Khalid Abd Elrasoul** (Electrical BIM Engineer).

[![Latest Release](https://img.shields.io/github/v/release/mohamedkh210/MK-Tools?style=for-the-badge&color=10B981)](https://github.com/mohamedkh210/MK-Tools/releases/latest)
[![Portfolio](https://img.shields.io/badge/Portfolio-Live%20Site-22D3EE?style=for-the-badge)](https://mohamedkh210.github.io/muhammed-khalid-portfolio/)

---

## Included Tools (6 Tools)

### 1. MK Electrical SLD Generator *(Revit 2021–2026)*
Automated **Modeless** Single Line Diagram generator drafting Consultant Upper SLD Standard views in one click:
- Reads electrical panels, circuits, breakers, and loads directly from Revit
- Includes Digital Power Meter (MFM + 3xCTs + Fuses), SPD Type 2, and Phase Indicating Lamps (L1/L2/L3)
- Smart circuit merging, editable IEC cable specs (1X3CX2.5sqmm to 2X4CX240sqmm), dummy/spare loads
- 100% native editable Revit Drafting View (1:20) + 1-click **DWG & PDF Export**

### 2. MK Tags Wizard *(Revit 2021–2026)*
Real-time **Modeless** Tag Alignment & Leader Organizer across Plans, Elevations, Sections (incl. rotated/sawtooth), and Locked 3D Views:
- True visual head-bound compensation for custom tag families (zero leader kinks)
- Live Offset, Gap, and Angle sliders with Vertical/Horizontal modes and Dark/Light UI
- Exact 2D segment-intersection uncrossing solver (Leaders Not Intersected) + Multi-Leader support

### 3. MK Tray Draw *(Revit 2021–2026)*
Modeless **3D Cable Tray Routing**, Parallel Multi-Layer, Automated Supports & Obstacle Bypass add-in:
- Draw complete cable tray runs directly in 3D views with live ViewCube-synced work planes (`TOP`, `BOTTOM`, `FRONT`, `BACK`, `LEFT`, `RIGHT`, `ISO`)
- Host & linked model depth modes (`On my click`, `Middle of the room`, `Off the wall`, `In line with`)
- Parallel & multi-layer runs (`Beside`, `Over`, `Under`) with configurable clear gap and Tab-select support
- Multi-tier parametric trapeze supports with C-channel struts, M12 threaded rods, clamping nuts & overhead slab raycasting
- 3-point obstacle bypass (`45°` or `90°`), wall-mounted routing, drops, auto-join, and Service Type colour coding

### 4. MK Room Tag Halftone *(Revit 2021–2026)*
One-click **Room Tag Visibility, Host & Linked Architectural Auto-Tagging & Halftone Manager**:
- Automatically unhides Room Tags (category & elements), reports the exact controlling **View Template** if locked, and respects Primary/Dependent views
- Tags all untagged rooms across **both Host Models and Linked Architectural Models** on **Revit 2021–2026** (with accurate View Range + CropBox filtering on Revit 2021–2023 and native link-view collectors on 2024–2026)
- Architectural-priority duplicate Room Tag filtering (keeps only 1 Arch tag per Room & max 1 per MEP Space) + safe per-room placement with automatic orphaned-tag cleanup
- SplitButton controls: **Room Tag Halftone**, **Filter Duplicate Room Tags**, **Halftone Existing Tags** (Plans/Sections/Elevations), **Reset Tag Halftone**, and persistent **Auto-Halftone ON/OFF** toggle

### 5. MK Fire Alarm CAD *(AutoCAD AutoLISP + DCL)*
Interactive DCL-driven AutoCAD routine (`firealarm.lsp` / `firealarm.dcl`) for rapid fire alarm device placement and layout automation.

### 6. MK LightPlan CAD *(AutoCAD AutoLISP + DCL)*
Interactive DCL-driven AutoCAD routine (`lightplan.lsp` / `lightplan.dcl`) for lighting plan layout and drafting automation.

---

## Quick Installation

### Revit Add-ins (`MK-Tools-Revit-v1.2.1.zip`)
1. Go to [**Releases → v1.2.1**](https://github.com/mohamedkh210/MK-Tools/releases/latest) and download **MK-Tools-Revit-v1.2.1.zip**.
2. Close Autodesk Revit, unzip the folder, and double-click **Install.bat**.
3. Open Revit → **Add-Ins** tab → **MK Add-ins** panel (**Single Line Diagram**, **Tags Wizard**, **Tray Draw**, and **Room Tag Halftone**).

### AutoCAD LISP Tools (`MK-CAD-Tools-v1.0.0.zip`)
1. Download **MK-CAD-Tools-v1.0.0.zip** from [**Releases**](https://github.com/mohamedkh210/MK-Tools/releases/latest) and extract all 4 files into one folder.
2. Add the folder to AutoCAD *Options → Files → Support File Search Path*, then run `APPLOAD`.

---

## Author
**Muhammed Khalid Abd Elrasoul** — Electrical BIM Engineer  
- Portfolio: https://mohamedkh210.github.io/muhammed-khalid-portfolio/
- Email: mohamedkhaledabdelrasoul@gmail.com