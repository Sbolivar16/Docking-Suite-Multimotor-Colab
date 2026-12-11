# 🧬 Docking-Suite-Multimotor-Colab

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Sbolivar16/Docking-Suite-Multimotor-Colab/blob/main/Suite_Docking_Multimotor_BindView_Colab.ipynb)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25094350.svg)](https://doi.org/10.5281/zenodo.25094350)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Languages](https://img.shields.io/badge/Languages-ES%20%7C%20EN%20%7C%20PT-206359)](#)

Suite interactiva de **Docking Molecular Multimotor, Validación y Reporte Estructural** para **Google Colab**, con interfaz trilingüe (**Español / English / Português**), preparación rigurosa dependiente del pH, detección de sitios ortostéricos/alostéricos y aguas puente, validación estilo DUD-E (ROC / BEDROC / EF), docking rígido y flexible con animación exportable, diagramas 2D/3D con **BindView + PLIP** y redacción automática de la metodología con citas BibTeX.

---

## 🖼️ Capturas Visuales del Flujo en Google Colab

### 1. Bienvenida Interactiva, Selector de Idioma y Guía Animada
![Hero y flujo interactivo](assets/01_hero_y_flujo_interactivo.svg)

### 2. Preparación Dependiente del pH (PROPKA3/PDB2PQR), Aguas Puente y Sitios Ortostérico vs. Alostérico
![Preparación por pH y detección de sitios](assets/02_preparacion_ph_y_sitios.svg)

### 3. Semáforo RMSD, Validación DUD-E (ROC / BEDROC / EF) y Gráfico Top-N con Estructuras 2D
![RMSD, ROC/BEDROC y Top-N con estructuras 2D](assets/03_rmsd_roc_y_top10_2d.svg)

### 4. Docking Flexible, Animación Exportable, BindView 2D/3D y Protocolo Metodológico
![Docking flexible, animación y BindView](assets/04_docking_flexible_animacion_y_bindview.svg)

---

## ✨ Características principales

1. **Interfaz Trilingüe (`ES` / `EN` / `PT`) + Guía Animada:** Explicación visual interactiva del acoplamiento molecular y flujo paso a paso.
2. **Carga o Predicción 3D de Proteínas:**
   - Subida directa de `.pdb` / `.cif` / `.mmcif` (PC o Google Drive)
   - Descarga automática por código **RCSB PDB** o **AlphaFold DB** (UniProt)
   - Predicción desde secuencia **FASTA** usando **Boltz-2** o **ESMFold API**
3. **Preparación Proteica Rigurosa por pH:**
   - Limpieza de cadenas/conformaciones alternas y reparación de átomos pesados con **PDBFixer**
   - Titulación dependiente de **pH interactivo** mediante **PROPKA3 + PDB2PQR (AMBER)** con tabla de estados asignados (`HID`/`HIE`/`HIP`, `ASH`, `GLH`, etc.)
   - Exportación automática multi-formato (`.pdb`, `.pqr`, `.pdbqt` con **Meeko**, `.mol2`)
4. **Sitio Activo, Aguas Puente y Bolsillos Ortostérico vs. Alostéricos:**
   - Extracción automática de caja y detección de **aguas puente** ($\le 3.5$ Å) cuando existe ligando co-cristalizado
   - Detección ciega con **PocketVina / P2Rank** y **fpocket**, clasificando cavidades candidatas en **ortostéricas** y **alostéricas**
5. **Preparación de Ligandos (`SMILES + CÓDIGO`):** Caja interactiva para pegar cualquier cantidad de SMILES, ajuste de protonación al pH de trabajo (`dimorphite-dl`), confórmeros 3D (`ETKDGv3` + `MMFF94`) y parametrización con **Meeko**.
6. **Validación Metodológica (DUD-E + ROC / BEDROC / EF):** Construcción de decoys emparejados por propiedades fisicoquímicas, cálculo de **ROC-AUC**, **PR-AUC**, **BEDROC ($\alpha = 20$)** y **Enrichment Factor (EF 1%, 5%, 10%)**.
7. **Docking Multimotor Selectivo:**
   - **Uni-Dock** (GPU: `vina`, `vinardo`, `ad4`)
   - **AutoDock-GPU** (AutoGrid4 + LGA GPU)
   - **QuickVina / AutoDock Vina**
   - **rDock / RxDock**
   - **PLANTS** (`CHEMPLP`, requiere binario académico)
   - **UCSF DOCK 6** (requiere binario académico)
   - **DynamicBind** (Deep Learning *induced-fit*)
   - **SurfDock** (Deep Learning de difusión guiado por superficie)
8. **RMSD, Tablas Coloreadas y Gráfico Top-N con Estructuras 2D:** Semáforo de calidad de RMSD (*Óptima* $< 2.0$ Å, *Aceptable* $2.0\text{–}3.0$ Å, *Inexacta* $> 3.0$ Å), tabla destacando el control co-cristalizado y gráficos Top-N estilo publicación con estructuras 2D de RDKit junto a cada barra.
9. **Docking Flexible Post-Rígido y Animación Exportable:** Sugerencia interactiva de residuos cercanos ($\le 4.8$ Å), re-docking con Meeko + Vina `--flex`, comparativa $\Delta\Delta G$ y exportación de animación en **HTML 3D interactivo (3Dmol.js)**, **GIF** y **MP4**.
10. **Análisis de Interacciones con BindView:** Integración de `jakob-steuer/bindview` + PLIP (`2D detailed/schematic`, `pLDDT glow`, `book()`, `pocket()`, `sticks()`, `consensus`, `difference`, `interact3d.several()`, `FingerprintTable` y Tabla Maestra de Aminoácidos).
11. **Protocolo y Citas Automáticas:** Redacción dinámica de la sección de Materiales y Métodos en `.md` y `.docx` + archivo `references.bib` con todas las referencias activadas, empaquetado en `.zip`.

---

## 🚀 Cómo usar
Haz clic en el botón **Open in Colab** arriba y ejecuta las celdas en orden del **Paso 1 al Paso 13**.

---

## 📖 Cómo citar este cuaderno
Si utilizas este cuaderno en tu investigación, por favor cita este repositorio mediante su DOI oficial de Zenodo (`10.5281/zenodo.25094350`) junto con los programas específicos que hayas activado en tu protocolo (el propio cuaderno genera tu `references.bib` personalizado en el Paso 13):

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
