# PROTAC Builder — Digital Designer (Public Showcase)

> A visual workspace for building **proteolysis-targeting chimeras (PROTACs)**: select a **warhead**, filter from a library of **experimentally reported linkers** (via **PROTAC-DB**), choose a **ligase recruiter**, and export design files for downstream modeling and analysis.

[▶ Watch the Tutorial](https://youtu.be/CYYsG1MpsE4) · [Open via V-LiSEMOD](https://vlisemod.com) · [Contact](#contact)

---

<p align="center">
  <img src="assets/protac-builder-3panels.png" alt="Three-panel editor for Warhead, Linker, Ligase with ChemDoodle canvases" width="980">
</p>

## Table of Contents
- [What It Does](#what-it-does)
- [Quickstart](#quickstart)
- [Design Flow](#design-flow)
- [Linker Library & Filters](#linker-library--filters)
- [Ligase Recruiters](#ligase-recruiters)
- [Outputs & Interop](#outputs--interop)
- [Screenshots](#screenshots)
- [Data Source & References](#data-source--references)
- [Roadmap](#roadmap)
- [Privacy & Scope](#privacy--scope)
- [Credits](#credits)
- [License](#license)
- [Contact](#contact)

---

## What It Does
- **Mix & match PROTAC components** in a clean 3-pane editor (Warhead • Linker • Ligase).
- **Start from real chemistry**: browse **>1,500** literature-reported linkers aggregated by **PROTAC-DB** (ZJU).
- **Filter intelligently** by **molecular weight, flexibility/rigidity, polarity, xLogP, ring count**, and more.
- **Color-coded ligase recruiters** and a **Ligandalyzer** view for quick comparison.
- **Generate a candidate PROTAC** and **export** files for docking/MD/analytics pipelines.

> The builder is reachable from the V-LiSEMOD UI but is **a separate tool**. Source code is private; this repo is a **docs-only showcase**.

---

## Quickstart
1. **Open V-LiSEMOD** → choose **PROTAC Builder** (top nav).
2. **Choose a Warhead**  
   - Import a SMILES/SDF, or pull a viral warhead you explored in V-LiSEMOD.
3. **Pick a Linker** via the **Filter** dialog.  
4. **Select a Ligase Recruiter** (e.g., **CRBN**, **VHL**, **MDM2**, …).
5. Click **Generate PROTAC** → review the structure, **download SMILES**, or **export files** for analysis.

🎥 **Full walkthrough:** https://youtu.be/CYYsG1MpsE4

---

## Design Flow

### 1) Warhead (target-binding moiety)
- Draw or paste **SMILES**, or load from prior work (e.g., viral co-crystal analysis).
- Edit with **ChemDoodle** tools (R-group handles, atom edits, etc.).

### 2) Linker (experimentally grounded)
- Open the **Select a Linker** dialog to browse and **filter** (see below).
- Preview candidate linkers; select one to drop into the builder.

### 3) Ligase Recruiter (E3 binder)
- Choose a recruiter scaffold from the built-in library.
- **Color-coded** cards make families easy to scan.
- Open **details** to see an example co-crystal context and generate an interaction diagram.

### 4) Generate & Inspect
- Produce the full **PROTAC** structure.
- View **generated SMILES** and proceed to **parameterization/exports**.

<p align="center">
  <img src="assets/protac-compose.png" alt="Warhead, linker, and ligase panels filled; ready to generate" width="980">
</p>

---

## Linker Library & Filters
Library entries are curated from **PROTAC-DB** (published PROTACs). Filter by:
- **MW** (min/max)
- **Flexibility** / **Rigidity**
- **Polarity**
- **xLogP**
- **Ring count**

This narrows to linkers with the **physicochemical profile** you want before assembly.

<p align="center">
  <img src="assets/linker-filter.png" alt="Filter dialog with MW, xLogP, ring count, flexibility/rigidity controls" width="880">
</p>

---

## Ligase Recruiters
Includes common recruiters (examples shown):
- **CRBN** family (e.g., lenalidomide/pomalidomide derivatives)
- **VHL** binders
- **MDM2** series

Browse with the **Ligandalyzer** grid, open details, and (where available) view **2D/3D context** of a representative co-crystal.

<p align="center">
  <img src="assets/ligandalyzer-grid.png" alt="Grid of recruiter chemotypes with molecular weight and formula" width="980"><br>
  <img src="assets/ligase-details.png" alt="Ligase recruiter detail view with 3D co-crystal snapshot and 2D sketch" width="980">
</p>

---

## Outputs & Interop
After **Generate PROTAC**:
- **SMILES** string (copy or download)
- **Design bundle** suitable for downstream workflows (e.g., docking/MD prep)
- Optional routes to evaluate or prep in:
  - **PRosettaC-style** docking pipelines
  - **JARI** (internal linker analysis and design scoring)
  - **Deep PK**–style profiling (internal)

> These integrations are optional and may require private tooling or separate access.

<p align="center">
  <img src="assets/protac-generated.png" alt="Generated PROTAC structure with SMILES and export buttons" width="980">
</p>

---

## Screenshots
- `assets/protac-builder-3panels.png` — Main 3-pane editor  
- `assets/ligandalyzer-grid.png` — Ligase recruiter grid  
- `assets/ligase-details.png` — Recruiter details with 3D view  
- `assets/ligandalyzer-grid-mdm2-vhl.png` — Additional recruiter families  
- `assets/linker-filter.png` — Linker filter dialog  
- `assets/protac-compose.png` — Component selection complete  
- `assets/protac-generated.png` — Final PROTAC + SMILES & exports

---

## Data Source & References
- **Linker library:** **PROTAC-DB** — curated database of published PROTACs and linkers  
  https://cadd.zju.edu.cn/protacdb/
- **Upstream context:** V-LiSEMOD (viral warheads, pocket context, SASA, contacts)  
  https://vlisemod.com

---

## Roadmap
- More recruiter families & metadata
- Linker similarity search and **“design your own”** templates
- One-click export packs for PRosettaC/JARI
- Session share links and audit trail

---

## Privacy & Scope
- This is an **R&D and education** tool; it does **not** provide clinical or regulatory guidance.
- The production app and code are private; this repository is **documentation only**.
- No patient/PHI data is processed.

---

## Credits
- **Lead:** Joseph-Michael Schulz  
- Thanks to the PROTAC-DB team and the broader degraders community.

## License
Documentation in this repository is released under the **MIT License**.  
Application source code and proprietary datasets are private.

## Contact
Access requests or collaborations: **hello@mindfuldiabetes.org**

---

**Tutorial:** https://youtu.be/CYYsG1MpsE4  
**Launch (via V-LiSEMOD):** https://vlisemod.com
