# EnrichLite

**A reproducible Python toolkit for gene-set over-representation analysis, FDR correction, and functional enrichment visualisation.**

[![Open in Colab](https://img.shields.io/badge/Open%20in-Google%20Colab-F9AB00?logo=googlecolab&logoColor=white)](https://colab.research.google.com/github/AdhishMazumder/EnrichLite/blob/main/notebooks/EnrichLite_Colab.ipynb)
[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Analysis](https://img.shields.io/badge/Analysis-Gene%20Set%20Enrichment-168B83)](#features)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Notebook validation](https://github.com/AdhishMazumder/EnrichLite/actions/workflows/notebook-check.yml/badge.svg)](https://github.com/AdhishMazumder/EnrichLite/actions/workflows/notebook-check.yml)

## Overview

EnrichLite is a lightweight, notebook-based implementation of gene-set over-representation analysis (ORA). It tests whether a selected gene list overlaps predefined gene sets more than expected under a one-sided hypergeometric model, adjusts p-values using the Benjamini-Hochberg procedure, and generates publication-oriented visual summaries.

The notebook is designed for transparent exploratory analysis and teaching. It accepts user-supplied gene sets and a user-defined background universe. It does not download or maintain a pathway database.

## Features

- Input validation and identifier deduplication
- Explicit background-universe handling
- User-supplied gene-set collection
- One-sided hypergeometric over-representation test
- Benjamini-Hochberg false discovery rate correction
- Fold enrichment, expected overlap, gene-set coverage, and overlap genes
- Gene-set size quality-control report
- Enrichment bar plot and dot plot
- Observed-versus-expected overlap plot
- Gene-set size versus significance plot
- Selected-gene membership heatmap
- Optional interactive gene-set explorer
- CSV and JSON export of results and analysis parameters

## Workflow

1. Load the selected genes, background universe, and gene-set membership table.
2. Validate and deduplicate identifiers.
3. Restrict selected genes and gene sets to the supplied background.
4. Apply gene-set size filters.
5. Calculate hypergeometric p-values.
6. Adjust p-values using Benjamini-Hochberg FDR.
7. Explore enrichment statistics and visualisations.
8. Export complete results and analysis metadata.

## Quick start: Google Colab

Open the notebook using the badge above, or navigate to:

`notebooks/EnrichLite_Colab.ipynb`

Run the cells from top to bottom. The notebook installs its dependencies and runs a synthetic teaching example by default.

To analyse your own data, set `INPUT_MODE = "file"` and upload three CSV files:

| File | Required structure |
|---|---|
| Selected gene list | One column containing selected gene identifiers |
| Background universe | One column containing eligible background identifiers |
| Gene sets | Two columns named `GeneSet` and `Gene` |

All identifiers must use the same namespace and organism. The background should represent genes that could reasonably have been selected or detected in the experiment.

## Statistical method

For each gene set, EnrichLite uses the one-sided hypergeometric tail probability:

`P(X >= k) = hypergeom.sf(k - 1, N, K, n)`

where `N` is the background size, `K` is the effective gene-set size, `n` is the selected-list size within the background, and `k` is the observed overlap.

P-values are adjusted across all tested gene sets using Benjamini-Hochberg FDR. Fold enrichment is calculated as `(k/n) / (K/N)`.

## Output files

The notebook creates `enrichlite_results/` containing:

- `enrichlite_ora_results.csv`: complete ORA results, including non-significant gene sets
- `enrichlite_gene_set_qc.csv`: effective gene-set sizes and filtering status
- `enrichlite_analysis_parameters.json`: organism, identifier type, thresholds, method, and timestamp

## Example data

The `examples/` directory contains a synthetic selected gene list, background universe, and gene-set membership table. These files are intended only for software demonstration and testing.

## Interpretation and limitations

- ORA tests over-representation of gene membership. It does not establish pathway activation, inhibition, causality, or mechanism.
- EnrichLite is not ranked-list GSEA.
- It does not perform differential expression, gene identifier conversion, pathway topology analysis, or causal inference.
- It does not retrieve gene sets from external databases. Cite the exact source, release, and access date of any gene-set collection used.
- Results are sensitive to the selected background universe, identifier mapping, gene-set definitions, and size filters.
- The supplied synthetic data are not biological observations.
- For count-based RNA-seq, use a suitable count-based differential expression workflow before selecting genes for ORA.

EnrichLite is a lightweight educational and exploratory utility, not a replacement for specialist pathway-analysis platforms.

## Repository structure

```text
EnrichLite/
├── .github/workflows/notebook-check.yml
├── examples/
│   ├── background_genes.csv
│   ├── gene_sets.csv
│   └── selected_genes.csv
├── notebooks/
│   └── EnrichLite_Colab.ipynb
├── CITATION.cff
├── LICENSE
├── README.md
└── requirements.txt
```

## Requirements

Python 3.10 or later. See `requirements.txt`.

## Citation

If you use or adapt this project, cite the repository and the gene-set database used in the analysis.

```bibtex
@software{mazumder_enrichlite,
  author = {Mazumder, Adhish},
  title = {EnrichLite},
  year = {2026},
  version = {0.1.0},
  url = {https://github.com/AdhishMazumder/EnrichLite}
}
```

## Author

**Adhish Mazumder**

- GitHub: https://github.com/AdhishMazumder
- Google Scholar: https://scholar.google.com/citations?user=gkdwT58AAAAJ&hl=en
- ResearchGate: https://www.researchgate.net/profile/Adhish-Mazumder-2

## License

Distributed under the MIT License. See `LICENSE`.
