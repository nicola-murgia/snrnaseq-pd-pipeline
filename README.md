# snRNA-seq PD Pipeline

[![Python](https://img.shields.io/badge/python-3.11+-blue.svg)](https://python.org/)
[![Scanpy](https://img.shields.io/badge/scanpy-latest-green.svg)](https://scanpy.readthedocs.io/)
[![scVI](https://img.shields.io/badge/scvi--tools-latest-orange.svg)](https://scvi-tools.org/)
[![License: MIT](https://img.shields.io/badge/license-MIT-yellow.svg)](LICENSE)

Comprehensive single-cell RNA sequencing (snRNA-seq) analysis pipeline for Parkinson's Disease, applied to GSE184950 (substantia nigra, Sci Rep 2025).

**To run a new dataset, edit only the CONFIG cell** — accession, batch key, markers, thresholds, drug list.

---

## Research Context

This pipeline aims to reproduce the findings of:

> **Pappu et al., *Scientific Reports* 15, 2025** — [10.1038/s41598-025-09417-w](https://doi.org/10.1038/s41598-025-09417-w)

The study analyzed 426,886 nuclei from substantia nigra snRNA-seq data (GSE184950), identifying **nine distinct cell types** (neurons, astrocytes, microglia, oligodendrocytes, etc.). Key findings reproduced by this pipeline:

- **18 common DEGs** across neuronal and glial cell types enriched for Parkinson's disease pathways
- **6 hub genes** (HSPA1A, DNAJB1, BAG3, SYN1, CALB2, NEFL) identified via PPI network analysis
- **Top TF regulators** (SP1, ABL1, AHR, CREB1) revealed through TRRUST GRN analysis
- **3 candidate repurposed drugs** (Celastrol, Withaferin A, Apomorphine) with favorable drug-likeness profiles

The pipeline implements the full computational workflow: data download → QC → doublet removal → scVI integration → cell typing → pseudobulk DE → enrichment → PPI → GRN → drug-likeness → report.

## Pipeline

1. **Load (GEO)** — Download and parse series matrix + RAW tar
2. **QC** — MAD-based outliers + hemoglobin/ambient gene removal
3. **Doublets** — SOLO (scvi-tools)
4. **Integration** — 6000 HVG → scVI (10-dim latent)
5. **Annotation** — Leiden + markers (or CellTypist)
6. **DE** — Pseudobulk DESeq2 (or t-test) → cDEGs
7. **Enrichment** — GO/KEGG via Enrichr
8. **PPI** — STRING + cytoHubba KG ranking
9. **GRN** — TRRUST TF regulators
10. **Drug-likeness** — RDKit/Lipinski
11. **Report**

---

## Quick Start

### 1. Create Conda environment

```bash
conda create -n scrnaseq python=3.11 -y
conda activate scrnaseq
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

Or install manually:
```bash
pip install scanpy anndata scvi-tools leidenalg igraph
pip install numpy pandas matplotlib seaborn torch
pip install gseapy requests networkx
pip install pydeseq2 rdkit-pypi
```

### 3. Run the pipeline

```bash
jupyter lab snrnaseq_pd_pipeline.ipynb
```

1. Open the notebook
2. Run the install cell first
3. Edit the CONFIG block for your dataset
4. Run cells in order (checkpoint resume supported)

---

## Requirements

- Python ≥ 3.11
- `scanpy`, `anndata`, `scvi-tools`
- `leidenalg`, `igraph` (for Leiden clustering)
- `pydeseq2` (for pseudobulk DE)
- `rdkit-pypi` (for drug-likeness)
- `gseapy`, `networkx`, `requests`
- `numpy`, `pandas`, `matplotlib`, `seaborn`, `torch`

See `requirements.txt` for pinned versions.

---

## Dataset

**GSE184950** — Substantia nigra snRNA-seq from Parkinson's Disease patients and controls.

- 32 samples (PD vs Control)
- ~405K cells loaded → ~127K after QC
- 9 cell types identified

Reference: *Scientific Reports* 2025, s41598-025-09417-w

---

## Output

| File | Description |
|------|-------------|
| `cdegs.csv` | Common DEGs (significant across cell types) |
| `enrichment_cdegs.csv` | GO/KEGG enrichment results |
| `ppi_network.gml` / `.png` | STRING PPI network |
| `ppi_hub_scores.csv` | cytoHubba node rankings |
| `grn_network.gml` / `.png` | TRRUST TF regulatory network |
| `grn_hub_tfs.csv` | Top TF regulators |
| `drug_likeness.csv` | RDKit drug-likeness descriptors |
| `qc_metrics.png` | QC violin plots |
| `scvi_model/` | Trained scVI model |
| `analysis_report.md` | Summary report |
| `adata_step*.h5ad` | Checkpoint files for resume |

---

## Configuration

All dataset-specific parameters are in the CONFIG cell at the top of the notebook:

```python
GSE_ACCESSION = 'GSE184950'       # GEO accession
BATCH_KEY = 'sample_id'            # scVI batch column
CONDITION_KEY = 'condition'
DE_GROUP, DE_REFERENCE = 'PD', 'Control'
QC_NMADS = 5                       # QC outlier width
N_HVG = 6000                       # Number of HVGs
N_LATENT = 10                      # scVI latent dimensions
LEIDEN_RES = 0.5                   # Leiden resolution
ANNOTATION_METHOD = 'marker'       # 'marker' or 'celltypist'
DE_METHOD = 'pseudobulk'           # 'pseudobulk' or 'ttest'
```

---

## References

- **Scanpy**: Wolf et al., *Genome Biology* 2018
- **scVI**: Lopez et al., *Nature Methods* 2018
- **SOLO**: De Donno et al., *Nature Computational Science* 2020
- **DESeq2**: Love et al., *Genome Biology* 2014
- **CellTypist**: Domínguez Conde et al., *Science* 2022
- **TRRUST**: Han et al., *Nucleic Acids Research* 2018
- **cytoHubba**: Chin et al., *BMC Systems Biology* 2014

---

**Author:** Nicola Murgia
**License:** MIT
