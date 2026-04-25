# clone2vec – analysis code

Reproducibility repository for the manuscript:

> **Clonal embeddings allow exploratory analysis of lineage-resolved single-cell data**  
> Sergey Isaev, Alek G Erickson, Igor Adameyko*, Peter V Kharchenko*

This repository contains only notebooks used to generate the figures and results in the paper. The clone2vec algorithm
itself lives in a separate repository: https://github.com/kharchenkolab/clone2vec

## Datasets

The analyses use the following published datasets:

| Dataset | Tissue / system | Reference | Accession |
|---|---|---|---|
| Haan et al. | Murine CNS, E9.5/E10.5 | [10.1126/science.adq9248](https://doi.org/10.1126/science.adq9248) | [E-MTAB-14817](https://www.ebi.ac.uk/biostudies/ArrayExpress/studies/E-MTAB-14817?query=E-MTAB-14817) |
| Ireland et al. | SCLC murine organoids | [10.1038/s41586-025-09503-z](https://doi.org/10.1038/s41586-025-09503-z) | [10.5281/zenodo.15857303](https://zenodo.org/records/15857303) |
| Weinreb et al. | In vitro murine hematopoiesis | [10.1126/science.aaw3381](https://doi.org/10.1126/science.aaw3381) | [`cospar.datasets.hematopoiesis_130K`](https://cospar.readthedocs.io/en/latest/cospar.datasets.hematopoiesis_130K.html#cospar.datasets.hematopoiesis_130K) |
| Sureshchandra et al. | Human PBMCs and tonsils | [10.1016/j.immuni.2025.10.025](https://doi.org/10.1016/j.immuni.2025.10.025) | [10.5281/zenodo.18868813](https://zenodo.org/records/18868813) and [10.5281/zenodo.13119615](https://zenodo.org/records/13119615) |
| Chen et al. | Human CRC | [10.1016/j.ccell.2024.06.009](https://doi.org/10.1016/j.ccell.2024.06.009) | [GSE236581](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE236581) |
| Luoma et al. | Human colon | [10.1016/j.cell.2020.06.001](https://doi.org/10.1016/j.cell.2020.06.001) | [GSE144469](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE144469) |
| Caushi et al. | Human NSCLC | [10.1038/s41586-021-03752-4](https://doi.org/10.1038/s41586-021-03752-4) | [GSE176022](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE176022) |
| Liu et al. | Human NSCLC | [10.1038/s43018-021-00292-8](https://doi.org/10.1038/s43018-021-00292-8) | [GSE179994](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE179994) |
| McCord et al. | Human HNSCC | [10.1126/sciimmunol.aec3133](https://doi.org/10.1126/sciimmunol.aec3133) | [GSE287301](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE287301) and [GSE300147](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE300147) |
| Wang et al. | Human brain tumors | [10.1158/2159-8290.CD-23-0913](https://doi.org/10.1158/2159-8290.cd-23-0913) | [10.5281/zenodo.10672442](https://zenodo.org/records/10672442) |

## Notebooks

All analysis notebooks are linked below via [nbviewer](https://nbviewer.org/), which renders large notebooks more reliably than GitHub's built-in preview.

<details>
<summary><b>nbviewer links</b> &nbsp;<sub>— click to expand. Links open in nbviewer (more reliable than GitHub's preview).</sub></summary>

<pre>
.
├── 00_Benchmarks/
│   ├── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/00_Benchmarks/00_Properties.ipynb">00_Properties</a>
│   └── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/00_Benchmarks/01_Subsampling.ipynb">01_Subsampling</a>
├── 01_Exploratory_analysis/
│   ├── 01_Andersson/
│   │   ├── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/01_Exploratory_analysis/01_Andersson/00_Preparation.ipynb">00_Preparation</a>
│   │   ├── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/01_Exploratory_analysis/01_Andersson/01_Neurons_analysis.ipynb">01_Neurons_analysis</a>
│   │   ├── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/01_Exploratory_analysis/01_Andersson/02_Spatial_validation.ipynb">02_Spatial_validation</a>
│   │   ├── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/01_Exploratory_analysis/01_Andersson/03_Spatial_autocorrelation.ipynb">03_Spatial_autocorrelation</a>
│   │   └── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/01_Exploratory_analysis/01_Andersson/04_Additional_example.ipynb">04_Additional_example</a>
│   └── 02_Ireland/
│       └── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/01_Exploratory_analysis/02_Ireland/00_Clonal_embedding.ipynb">00_Clonal_embedding</a>
├── 02_Gene_expression_analysis/
│   └── 01_Weinreb/
│       ├── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/02_Gene_expression_analysis/01_Weinreb/00_d6_prediction.ipynb">00_d6_prediction</a>
│       ├── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/02_Gene_expression_analysis/01_Weinreb/01_Neu.ipynb">01_Neu</a>
│       ├── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/02_Gene_expression_analysis/01_Weinreb/02_Monocytes.ipynb">02_Monocytes</a>
│       ├── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/02_Gene_expression_analysis/01_Weinreb/03_Illustration.ipynb">03_Illustration</a>
│       └── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/02_Gene_expression_analysis/01_Weinreb/04_ClonoClusters.ipynb">04_ClonoClusters</a>
├── 03_Immune_datasets/
│   ├── 01_Human_PBMC/
│   │   ├── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/03_Immune_datasets/01_Human_PBMC/00_Data_preparation.ipynb">00_Data_preparation</a>
│   │   ├── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/03_Immune_datasets/01_Human_PBMC/01_PBMC_embedding.ipynb">01_PBMC_embedding</a>
│   │   └── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/03_Immune_datasets/01_Human_PBMC/02_Tonsils_embedding.ipynb">02_Tonsils_embedding</a>
│   └── 02_Colon_Luoma/
│       ├── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/03_Immune_datasets/02_Colon_Luoma/00_Embedding_preparation.ipynb">00_Embedding_preparation</a>
│       ├── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/03_Immune_datasets/02_Colon_Luoma/01_Clonal_embedding.ipynb">01_Clonal_embedding</a>
│       └── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/03_Immune_datasets/02_Colon_Luoma/02_Integration.ipynb">02_Integration</a>
├── 04_Cancer_datasets/
│   ├── 01_NSCLC_Liu/
│   │   ├── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/04_Cancer_datasets/01_NSCLC_Liu/00_Data_preparation.ipynb">00_Data_preparation</a>
│   │   └── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/04_Cancer_datasets/01_NSCLC_Liu/01_Embedding_construction.ipynb">01_Embedding_construction</a>
│   ├── 02_NSCLC_Caushi/
│   │   ├── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/04_Cancer_datasets/02_NSCLC_Caushi/00_Preparation.ipynb">00_Preparation</a>
│   │   ├── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/04_Cancer_datasets/02_NSCLC_Caushi/01_Gex_embeddings.ipynb">01_Gex_embeddings</a>
│   │   ├── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/04_Cancer_datasets/02_NSCLC_Caushi/02_clone2vec.ipynb">02_clone2vec</a>
│   │   └── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/04_Cancer_datasets/02_NSCLC_Caushi/03_CD8_plots.ipynb">03_CD8_plots</a>
│   ├── 03_HNSCC_McCord/
│   │   ├── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/04_Cancer_datasets/03_HNSCC_McCord/00_Data_preprocessing.ipynb">00_Data_preprocessing</a>
│   │   ├── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/04_Cancer_datasets/03_HNSCC_McCord/01_Embedding_construction.ipynb">01_Embedding_construction</a>
│   │   ├── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/04_Cancer_datasets/03_HNSCC_McCord/02_Clonal_embedding.ipynb">02_Clonal_embedding</a>
│   │   ├── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/04_Cancer_datasets/03_HNSCC_McCord/03_Spatial_analysis.ipynb">03_Spatial_analysis</a>
│   │   └── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/04_Cancer_datasets/03_HNSCC_McCord/04_PBMC_TCR_analysis.ipynb">04_PBMC_TCR_analysis</a>
│   ├── 04_CRC_Chen/
│   │   ├── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/04_Cancer_datasets/04_CRC_Chen/00_Embedding_preparation.ipynb">00_Embedding_preparation</a>
│   │   └── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/04_Cancer_datasets/04_CRC_Chen/01_Clonal_embedding.ipynb">01_Clonal_embedding</a>
│   ├── 05_GBM_Wang/
│   │   ├── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/04_Cancer_datasets/05_GBM_Wang/00_Data_loading.ipynb">00_Data_loading</a>
│   │   ├── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/04_Cancer_datasets/05_GBM_Wang/01_Cohort_1.ipynb">01_Cohort_1</a>
│   │   └── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/04_Cancer_datasets/05_GBM_Wang/02_Cohort_2.ipynb">02_Cohort_2</a>
│   └── 06_Integration/
│       ├── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/04_Cancer_datasets/06_Integration/01_Clonal_embeddings_integration.ipynb">01_Clonal_embeddings_integration</a>
│       └── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/04_Cancer_datasets/06_Integration/02_Seurat.ipynb">02_Seurat</a>
└── 05_Additional_analysis/
    ├── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/05_Additional_analysis/00_Clone_size_distribution.ipynb">00_Clone_size_distribution</a>
    └── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/05_Additional_analysis/01_Illustrations.ipynb">01_Illustrations</a>
</pre>

</details>

