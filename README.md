# Code repository for "Molecularly-guided spatial proteomics captures single-cell identity of the healthy and diseased nervous system"

This repository contains analysis code associated with the manuscript:

**Molecularly-guided spatial proteomics captures single-cell identity of the healthy and diseased nervous system**  
*DOI: [10.1101/2025.02.10.637505](https://www.biorxiv.org/content/10.1101/2025.02.10.637505v2)*  
**Authors:**  
Sayan Dutta#, Marion Pang#, Gerard M. Coughlin, Sirisha Gudavalli,  
Michael L. Roukes, Tsui-Fen Chou, Viviana Gradinaru*

\# Equal contribution  
\* Corresponding author

**Code archive (Zenodo):** [10.5281/zenodo.21987350](https://doi.org/10.5281/zenodo.21987350)

The manuscript has been accepted for publication. This repository provides the Python notebooks used to generate the figures. Analyses rely on processed proteomics and transcriptomics reports together with the authors’ open-source package [**scpviz**](https://github.com/gnaprs/scpviz).

## Contents

- `analysis_scSP_revision.ipynb`  
  Proteomics figures and analyses for the revised/accepted manuscript (Figures 1–6 and related supplements: size series, region, non-neuronal cells, SNpc subtypes, 6-month mouse SNpc, 1/3/6-month mouse time course, human, and NHP).

- `analysis_scSP_fixation.ipynb`  
  Fixation-method comparison (frozen, PFA, formalin, glutaraldehyde, glyoxal) using `data/2607_fixation`.

- `analysis_scSPmanuscript_transcriptomics.ipynb`  
  Transcriptomics-informed analyses and cross-omics comparisons (Allen Brain Atlas / Dropviz).

- `analysis_sScPmanuscript.ipynb`  
  Proteomics analyses from the original preprint, retained for reference.

- `environment.yml`  
  Conda environment used to run the notebooks.

- `data/`  
  Expected layout for processed input files. **The reports themselves are not stored in this GitHub repository** (they total ~4.3 GB and include files larger than GitHub’s 100 MB limit). Download them from Zenodo as described below, then place them in `data/` so the folder names match the notebooks. See [`data/README.md`](data/README.md) for the directory map.

- `supplementary tables/`  
  Supplementary tables and source data for the manuscript (see [Supplementary tables](#supplementary-tables) below).

Paths to downloaded data may need to be adjusted at the top of each notebook.

## Data availability

### Supplementary tables

The supplementary tables are provided in [`supplementary tables/`](supplementary%20tables/):

- `Source data for graphs.xlsx`: source data for the graphs in the manuscript
- `Supp. Table 1_OmicsComparison.xlsx`: omics comparison
- `Supp. Table 2_dropviz data_SNpc_Cortex.xlsx`: Dropviz data for SNpc and cortex
- `Supp. Table 3_RNA-FISH-probes.xlsx`: RNA-FISH probes
- `Supp. Table 4_LaserCaptureMicrodissectionSettings.xlsx`: laser capture microdissection settings
- `Supp. Table 5_LCMSMSSettings.xlsx`: LC-MS/MS settings
- `Supp. Table 6_DE.xlsx`: differential expression results
- `Supp. Table 7_SampleCounts_Info.xlsx`: sample counts and information

### Processed reports (required to run the notebooks)

Download the processed proteomics and transcriptomics reports from Zenodo and unpack them into `data/`:

- **Zenodo:** *[10.5281/zenodo.23702708](https://zenodo.org/records/23702708)*

After download, the working tree should look like:

```text
data/
  README.md
  file_annotation.csv
  2411_size/
  2505_rna_prot_full/
  2509_human/
  2509_NHP/
  2511_ast-SWI-only/
  2511_Mus6moSnpcONLY/
  2511_MusSNPC-1mo-3mo-6mo-combined/
  2512_Ab-HCR/
  2607_fixation/
  fixation-bulk/
  transcriptomics/
```

Only these processed reports (`.tsv`, `.csv`, `.parquet`, Proteome Discoverer `.txt`) are required to reproduce the figures. Raw mass spectrometry files are not needed.

### Raw mass spectrometry data

- **MassIVE:** [MSV000100704](https://massive.ucsd.edu/ProteoSAFe/dataset.jsp?task=dd7f039446bd4db79a506b35a8dbb312)
- **ProteomeXchange:** [PXD074008](https://proteomecentral.proteomexchange.org/ui?pxid=PXD074008)

Transcriptomic reference data were obtained from the Allen Brain Atlas and Dropviz, as described in the manuscript. A pre-joined transcriptomics table used by the notebook is included in the Zenodo deposit (`data/transcriptomics/`).

## Setup

Analyses were performed using **Python 3.11**.  
The complete software environment, including all dependencies and exact package versions, is provided in `environment.yml`.

To recreate the environment:

```bash
conda env create -f environment.yml
conda activate scpviz
```

This environment includes the authors' open-source analysis package [`scpviz`](https://github.com/gnaprs/scpviz) and all additional dependencies required to run the notebooks.
