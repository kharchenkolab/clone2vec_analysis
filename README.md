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
