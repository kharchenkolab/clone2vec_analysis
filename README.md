# clone2vec – analysis code

Reproducibility repository for the manuscript:

> **Clonal embeddings allow exploratory analysis of lineage-resolved single-cell data**  
> Sergey Isaev, Alek G Erickson, Igor Adameyko\*, Peter V Kharchenko\*  
> *bioRxiv* 2026.04.30.720820; doi: [10.64898/2026.04.30.720820](https://doi.org/10.64898/2026.04.30.720820)  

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

<pre>
.
├── 00_Benchmarks/
│   ├── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/00_Benchmarks/00_Properties.ipynb">00_Properties.ipynb</a>
│   └── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/00_Benchmarks/01_Subsampling.ipynb">01_Subsampling.ipynb</a>
├── 01_Exploratory_analysis/
│   ├── 00_Haan/
│   │   ├── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/01_Exploratory_analysis/00_Haan/00_Preparation.ipynb">00_Preparation.ipynb</a>
│   │   ├── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/01_Exploratory_analysis/00_Haan/01_Neurons_analysis.ipynb">01_Neurons_analysis.ipynb</a>
│   │   ├── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/01_Exploratory_analysis/00_Haan/02_Spatial_validation.ipynb">02_Spatial_validation.ipynb</a>
│   │   ├── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/01_Exploratory_analysis/00_Haan/03_Spatial_autocorrelation.ipynb">03_Spatial_autocorrelation.ipynb</a>
│   │   └── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/01_Exploratory_analysis/00_Haan/04_Additional_example.ipynb">04_Additional_example.ipynb</a>
│   └── 01_Ireland/
│       ├── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/01_Exploratory_analysis/01_Ireland/00_Clonal_embedding.ipynb">00_Clonal_embedding.ipynb</a>
│       └── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/01_Exploratory_analysis/01_Ireland/01_Hyperparameters.ipynb">01_Hyperparameters.ipynb</a>
├── 02_Gene_expression_analysis/
│   └── 00_Weinreb/
│       ├── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/02_Gene_expression_analysis/00_Weinreb/00_d6_prediction.ipynb">00_d6_prediction.ipynb</a>
│       ├── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/02_Gene_expression_analysis/00_Weinreb/01_Neu.ipynb">01_Neu.ipynb</a>
│       ├── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/02_Gene_expression_analysis/00_Weinreb/02_Monocytes.ipynb">02_Monocytes.ipynb</a>
│       ├── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/02_Gene_expression_analysis/00_Weinreb/03_Illustration.ipynb">03_Illustration.ipynb</a>
│       ├── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/02_Gene_expression_analysis/00_Weinreb/04_ClonoClusters.ipynb">04_ClonoClusters.ipynb</a>
│       └── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/02_Gene_expression_analysis/00_Weinreb/05_Permutations.ipynb">05_Permutations.ipynb</a>
├── 03_Immune_datasets/
│   ├── 00_Sureshchandra/
│   │   ├── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/03_Immune_datasets/00_Sureshchandra/00_Data_preparation.ipynb">00_Data_preparation.ipynb</a>
│   │   ├── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/03_Immune_datasets/00_Sureshchandra/01_PBMC_embedding.ipynb">01_PBMC_embedding.ipynb</a>
│   │   ├── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/03_Immune_datasets/00_Sureshchandra/02_Tonsils_embedding.ipynb">02_Tonsils_embedding.ipynb</a>
│   │   └── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/03_Immune_datasets/00_Sureshchandra/03_Time_memory_benchmark.ipynb">03_Time_memory_benchmark.ipynb</a>
│   └── 01_Luoma/
│       ├── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/03_Immune_datasets/01_Luoma/00_Embedding_preparation.ipynb">00_Embedding_preparation.ipynb</a>
│       ├── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/03_Immune_datasets/01_Luoma/01_Clonal_embedding.ipynb">01_Clonal_embedding.ipynb</a>
│       └── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/03_Immune_datasets/01_Luoma/02_Integration.ipynb">02_Integration.ipynb</a>
├── 04_Cancer_datasets/
│   ├── 00_NSCLC_Liu/
│   │   ├── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/04_Cancer_datasets/00_NSCLC_Liu/00_Data_preparation.ipynb">00_Data_preparation.ipynb</a>
│   │   └── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/04_Cancer_datasets/00_NSCLC_Liu/01_Embedding_construction.ipynb">01_Embedding_construction.ipynb</a>
│   ├── 01_NSCLC_Caushi/
│   │   ├── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/04_Cancer_datasets/01_NSCLC_Caushi/00_Preparation.ipynb">00_Preparation.ipynb</a>
│   │   ├── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/04_Cancer_datasets/01_NSCLC_Caushi/01_Gex_embeddings.ipynb">01_Gex_embeddings.ipynb</a>
│   │   ├── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/04_Cancer_datasets/01_NSCLC_Caushi/02_clone2vec.ipynb">02_clone2vec.ipynb</a>
│   │   ├── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/04_Cancer_datasets/01_NSCLC_Caushi/03_CD8_plots.ipynb">03_CD8_plots.ipynb</a>
│   │   ├── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/04_Cancer_datasets/01_NSCLC_Caushi/04_TCR_representation.ipynb">04_TCR_representation.ipynb</a>
│   │   └── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/04_Cancer_datasets/01_NSCLC_Caushi/05_WNN.ipynb">05_WNN.ipynb</a>
│   ├── 02_HNSCC_McCord/
│   │   ├── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/04_Cancer_datasets/02_HNSCC_McCord/00_Data_preprocessing.ipynb">00_Data_preprocessing.ipynb</a>
│   │   ├── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/04_Cancer_datasets/02_HNSCC_McCord/01_Embedding_construction.ipynb">01_Embedding_construction.ipynb</a>
│   │   ├── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/04_Cancer_datasets/02_HNSCC_McCord/02_Clonal_embedding.ipynb">02_Clonal_embedding.ipynb</a>
│   │   ├── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/04_Cancer_datasets/02_HNSCC_McCord/03_Spatial_analysis.ipynb">03_Spatial_analysis.ipynb</a>
│   │   └── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/04_Cancer_datasets/02_HNSCC_McCord/04_PBMC_TCR_analysis.ipynb">04_PBMC_TCR_analysis.ipynb</a>
│   ├── 03_CRC_Chen/
│   │   ├── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/04_Cancer_datasets/03_CRC_Chen/00_Embedding_preparation.ipynb">00_Embedding_preparation.ipynb</a>
│   │   └── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/04_Cancer_datasets/03_CRC_Chen/01_Clonal_embedding.ipynb">01_Clonal_embedding.ipynb</a>
│   ├── 04_GBM_Wang/
│   │   ├── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/04_Cancer_datasets/04_GBM_Wang/00_Data_loading.ipynb">00_Data_loading.ipynb</a>
│   │   ├── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/04_Cancer_datasets/04_GBM_Wang/01_Cohort_1.ipynb">01_Cohort_1.ipynb</a>
│   │   └── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/04_Cancer_datasets/04_GBM_Wang/02_Cohort_2.ipynb">02_Cohort_2.ipynb</a>
│   └── 05_Integration/
│       ├── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/04_Cancer_datasets/05_Integration/00_Clonal_embeddings_integration.ipynb">00_Clonal_embeddings_integration.ipynb</a>
│       └── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/04_Cancer_datasets/05_Integration/01_Seurat.ipynb">01_Seurat.ipynb</a>
├── 05_Additional_analysis/
│   ├── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/05_Additional_analysis/00_Clone_size_distribution.ipynb">00_Clone_size_distribution.ipynb</a>
│   └── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/05_Additional_analysis/01_Illustrations.ipynb">01_Illustrations.ipynb</a>
└── 06_C_elegans_benchmark/
    ├── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/06_C_elegans_benchmark/00_Obtaining_data.ipynb">00_Obtaining_data.ipynb</a>
    ├── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/06_C_elegans_benchmark/01_Simulation_of_clones.ipynb">01_Simulation_of_clones.ipynb</a>
    ├── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/06_C_elegans_benchmark/02_Benchmark.ipynb">02_Benchmark.ipynb</a>
    ├── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/06_C_elegans_benchmark/03_Hyperparameters_benchmark.ipynb">03_Hyperparameters_benchmark.ipynb</a>
    ├── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/06_C_elegans_benchmark/04_Size_distribution.ipynb">04_Size_distribution.ipynb</a>
    └── <a href="https://nbviewer.org/github/kharchenkolab/clone2vec_analysis/blob/main/06_C_elegans_benchmark/05_Min_size_inclusion.ipynb">05_Min_size_inclusion.ipynb</a>
</pre>
