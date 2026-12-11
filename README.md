# 🧬 Docking-Suite-Multimotor-Colab

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Sbolivar16/Docking-Suite-Multimotor-Colab/blob/main/Suite_Docking_Multimotor_BindView_Colab.ipynb)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25094350.svg)](https://doi.org/10.5281/zenodo.25094350)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Languages](https://img.shields.io/badge/UI%20Languages-EN%20%7C%20ES%20%7C%20PT-206359)](#)

An interactive, end-to-end **Multi-Engine Molecular Docking, Validation & Structural Reporting Suite** for **Google Colab**. Features a trilingual interface (**English / Español / Português**), pH-dependent receptor preparation, bridging-water & orthosteric/allosteric pocket detection, DUD-E style benchmarking (**ROC / BEDROC / EF**), rigid & flexible induced-fit docking with exportable animations, publication-grade 2D/3D interaction mapping via **BindView + PLIP**, and automated **Materials & Methods + BibTeX** drafting.

---

## 🖼️ Visual Showcase

![Docking Suite Showcase Poster](assets/linkedin_showcase_poster.svg)

### 1. Interactive Welcome, Language Selector (`EN / ES / PT`) & Animated Workflow Guide
![Interactive workflow hero](assets/01_hero_y_flujo_interactivo.svg)

### 2. pH-Dependent Titration (`PROPKA3/PDB2PQR`), Bridging Waters & Orthosteric/Allosteric Discovery (`PocketVina`)
![pH preparation and pocket detection](assets/02_preparacion_ph_y_sitios.svg)

### 3. RMSD Traffic-Light, DUD-E Validation (`ROC / BEDROC / EF`) & Top-N Chart with 2D Structures
![RMSD, ROC/BEDROC and Top-N 2D chart](assets/03_rmsd_roc_y_top10_2d.svg)

### 4. Flexible Induced-Fit Animation (`HTML / GIF / MP4`), `BindView` 2D/3D Reporting & Auto-Protocol
![Flexible docking animation and BindView](assets/04_docking_flexible_animacion_y_bindview.svg)

---

## ✨ Key Features

1. **Trilingual Interactive Interface (`EN` / `ES` / `PT`) + Animated Guide:** Visual CSS/SVG overview of molecular docking, induced fit, and the 13-step workflow.
2. **Flexible Protein Input & Folding:**
   - Upload local `.pdb` / `.cif` / `.mmcif` files (PC or Google Drive)
   - Fetch directly by **RCSB PDB** ID or **AlphaFold DB** UniProt ID
   - Predict 3D structures from **FASTA** sequences via **Boltz-2** or **ESMFold API**
3. **Scientifically Rigorous pH Preparation:**
   - Chain selection, alternate-conformation cleanup, and missing heavy-atom repair with **PDBFixer**
   - Interactive **pH slider** with **PROPKA3 + PDB2PQR (AMBER)** titration reporting (`HID`/`HIE`/`HIP`, `ASH`, `GLH`, etc.)
   - Automated multi-format export (`.pdb`, `.pqr`, `.pdbqt` via **Meeko**, `.mol2`)
4. **Binding Site, Bridging Waters & Orthosteric vs. Allosteric Pockets:**
   - Automatic grid-box extraction and **bridging water detection** ($\le 3.5$ Å) around co-crystallized ligands
   - Blind cavity detection using **PocketVina / P2Rank** and **fpocket**, classifying **orthosteric** vs. **allosteric** candidate sites
5. **Interactive Ligand Box (`SMILES + ID`) & Meeko Prep:** Paste any number of ligands, adjust protonation states to working pH (`dimorphite-dl`), embed 3D conformers (`ETKDGv3` + `MMFF94`), and parameterize with **Meeko**.
6. **Methodological Validation (`DUD-E` + `ROC / BEDROC / EF`):** Build property-matched decoys (`Tanimoto ≤ 0.35`) around reference actives and evaluate **ROC-AUC**, **PR-AUC**, **BEDROC ($\alpha=20$)**, and **Enrichment Factors (EF 1%, 5%, 10%)**.
7. **Selective Multi-Engine Docking:**
   - **Uni-Dock** (GPU: `vina`, `vinardo`, `ad4`)
   - **AutoDock-GPU** (AutoGrid4 + LGA GPU)
   - **QuickVina / AutoDock Vina**
   - **rDock / RxDock**
   - **PLANTS** (`CHEMPLP`, academic binary supported)
   - **UCSF DOCK 6** (academic binary supported)
   - **DynamicBind** (equivariant deep-learning induced fit)
   - **SurfDock** (surface-informed diffusion)
8. **RMSD Quality Badges, Highlighted Tables & Top-N 2D Chart:** Symmetry-corrected *in-situ* RMSD (*Optimal* $< 2.0$ Å, *Acceptable* $2.0\text{–}3.0$ Å, *Inaccurate* $> 3.0$ Å), reference-highlighted tables, and publication-style Top-N horizontal bar charts with RDKit 2D cards.
9. **Post-Rigid Flexible Docking & Exportable Animation:** Suggests pocket residues within $\le 4.8$ Å, runs Meeko + Vina `--flex`, reports $\Delta\Delta G$, and exports an interactive **3Dmol.js HTML viewer**, **GIF**, and **MP4**.
10. **Complete `BindView` Interaction Mapping:** Integrates `jakob-steuer/bindview` + PLIP (`2D detailed/schematic`, `pLDDT glow`, `book()`, `pocket()`, `sticks()`, `consensus`, `difference`, `interact3d.several()`, `FingerprintTable`, and Master Key-Residue Table + heatmap).
11. **Automated Methods & BibTeX:** Dynamically drafts a publication-ready **Materials & Methods** section (`.md`, `.docx`) + `references.bib` matching only the tools and parameters actually executed.

---

## 🚀 Quick Start
Click the **Open in Colab** badge at the top and run Steps 1 through 13 sequentially.

---

## 📖 How to Cite
If you use this notebook in your research, please cite this repository using its Zenodo DOI (`10.5281/zenodo.25094350`) along with the underlying docking and analysis engines used in your workflow (auto-exported in Step 13 as `references.bib`):

```bibtex
@software{bolivar_avila_2026_25094350,
  author       = {Bolívar Ávila, Santiago},
  title        = {{Docking-Suite-Multimotor-Colab: Interactive Multi-Engine Molecular Docking, Validation, Flexible Induced-Fit \& BindView Pipeline}},
  month        = dec,
  year         = 2026,
  publisher    = {Zenodo},
  version      = {v1.0.0},
  doi          = {10.5281/zenodo.25094350},
  url          = {https://doi.org/10.5281/zenodo.25094350}
}
```
