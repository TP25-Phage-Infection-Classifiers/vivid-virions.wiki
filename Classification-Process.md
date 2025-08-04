<img width="100" height="100" alt="image" src="https://github.com/user-attachments/assets/a7cf5ac9-1aa7-4d5f-8af3-32f97a2ab9c1" />
<br>
<sub>Source: flaticon.com</sub>

In order to classify all genes into stage of infection of their respective occurence ("early", "middle", "late") and thus use them as training data for machine learning of this classification, several steps were necessary, namely the [handling of outliers](#handling-of-outliers), [normalization](#normalization), and the actual [classification](#classification-scheme) into the three classes.

### Processing of transcriptome data
For the project data sets from various phage infections were used: 

| Dataset               | Phage ann.           | Phage fasta           | Phage ID     | GEO/SRA   | Info                     |
|-----------------------|----------------------|-----------------------|--------------|-----------|--------------------------|
| Brandao_MCCM_raw.tsv   | Pseudomonas_LUZ19.gff3 | Pseudomonas_LUZ19.fasta | NC_010326.1  | GSE162278 | cultured in MCCM medium  |
| Finstrlova_Newman.tsv  | Staphylococcus_K.gff3 | Staphylococcus_K.fasta | NC_005880.2  | GSE190637 | host strain Newman       |
| Guegler_T4_minusToxIN.tsv | Enterobacteria_T4.gff3 | Enterobacteria_T4.fasta | NC_000866.4  | GSE161794 | T4 on E. coli no toxIN   |
| Guegler_T7_plusToxIN.tsv  | Enterobacteria_T7.gff3 | Enterobacteria_T7.fasta | NC_001604.1  | GSE161795 | T7 on E. coli with toxIN |
| Lood_raw.tsv           | Pseudomonas_PA5oct.gff3 | Pseudomonas_PA5oct.fasta | MK797984.1  | GSE130190 | paired and single-end    |
| Sprenger_VC_WT_VP882.tsv  | Vibrio_VP882.gff3       | Vibrio_VP882.fasta     | NC_009016.1  | GSE247770 | delta cpdS phage         |
| Yang_raw.tsv            | Acinetobacter_Abp1.gff3 | Acinetobacter_Abp1.fasta | NC_021316.1  | GSE117396 | -                        |


#### Handling of ‘outliers’ :x:
The first step was to examine the count tables (gene x time points) for completeness and outliers to be able to conduct the model training with data of high quality.
| Outlier Criterion                                       | Definition / Description                                                                                                                                | Detection                          |
|--------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------|
| 1. Missing values                                      | Empty cells in the table                                                                                                                                | pandas NaN detection                      |
| 2. Genes with similar strong expression across phases  | Genes with <10% variation in coefficient of variance across all phases, not helpful for classification                                                 | pandas + statistical methods (e.g. variance) |
| 3. Outlier replicates in multiple runs                  | Noticeable deviations of replicate runs compared to others (faulty samples, measurement or pipetting errors)                                           | PCA method                               |
| 4. Host genes                                           | Genes of host organisms, since program aims to classify phage genes                                                                                     | pandas marking                          |
| 5. Genes with high expression at time 0                 | Genes with unusually high expression values (> 500) at time 0                                                                                        | Heatmap and PCA                         |

By this the following ouliers were detected, marked and removed from the data sets:
| Dataset                                                                                      | Missing values | Negligible genes | Genes with too high count at time 0 |
|----------------------------------------------------------------------------------------------|----------------|------------------|------------------------------------|
| ../data/datasets_normalized/Lood_full_raw_counts_tpm.tsv                                    | 0              | 0                | 237                                |
| ../data/datasets_normalized/Yang_full_raw_counts_tpm.tsv                                    | 0              | 0                | 0                                  |
| ../data/datasets_normalized/Finstrlova_Newman_full_raw_counts_tpm.tsv                       | 0              | 0                | 430                                |
| ../data/datasets_normalized/Brandao_MCCM_full_raw_counts_tpm.tsv                            | 0              | 0                | 325                                |
| ../data/datasets_normalized/Guegler_T4_minusToxIN_full_raw_counts_tpm.tsv                   | 0              | 0                | 398                                |
| ../data/datasets_normalized/Sprenger_VC_WT_VP882_delta_cpdS_full_raw_counts_tpm.tsv         | 0              | 322              | 499                                |
| ../data/datasets_normalized/Guegler_T7_plusToxIN_full_raw_counts_tpm.tsv                    | 0              | 0                | 359                                |


#### Normalization
Next, the count tables were normalized so that the differences in gene expression in the different data sets are comparable. For this the TPM normalization method was applied ("Transcripts Per Million").
Before-and-after visualization:
| Brandao                                                                                  | Finstrlova, Newman                                                                     | Guegler (T4)                                                                           |
|------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------|
| <img src="https://raw.githubusercontent.com/TP25-Phage-Infection-Classifiers/vivid-virions/main/.media/PCA_normalization_Brandao.png" width="400" alt="Brandao"/> | <img src="https://raw.githubusercontent.com/TP25-Phage-Infection-Classifiers/vivid-virions/main/.media/PCA_normalization_Finstrlova.png" width="400" alt="Finstrlova"/> | <img src="https://raw.githubusercontent.com/TP25-Phage-Infection-Classifiers/vivid-virions/main/.media/PCA_normalization_GueglerT4.png" width="400" alt="Guegler T4"/> |

| Guegler (T7)                                                                            | Yang                                                                                 | Lood                                                                                  |
|------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------|
| <img src="https://raw.githubusercontent.com/TP25-Phage-Infection-Classifiers/vivid-virions/main/.media/PCA_normalization_GueglerT7.png" width="400" alt="Guegler T7"/> | <img src="https://raw.githubusercontent.com/TP25-Phage-Infection-Classifiers/vivid-virions/main/.media/PCA_normalization_Yang.png" width="400" alt="Yang"/> | <img src="https://raw.githubusercontent.com/TP25-Phage-Infection-Classifiers/vivid-virions/main/.media/PCA_normalization_Lood.png" width="400" alt="Lood"/> |

| Sprenger                                                                               |
|----------------------------------------------------------------------------------------|
| <p align="center"><img src="https://raw.githubusercontent.com/TP25-Phage-Infection-Classifiers/vivid-virions/main/.media/PCA_normalization_Sprenger.png" width="400" alt="Sprenger"/></p> |

#### Classification scheme
The filtered, normalized data were then classified so that each gene can be assigned a unique label.
As in the studies from which the data sets were taken, the genes were classified according to the time of their maximum expression. To determine the time intervals for early, middle, and late, both the original studies and the graphical visualization of gene expression over time were analyzed for each data set. Each GeneID was thus assigned a unique class label.
In accordance with the classification procedure used in the respective studies, the time point of maximum expression count is used to assign a gene to the early/middle/late infection phase.

<img src="https://github.com/TP25-Phage-Infection-Classifiers/vivid-virions/blob/main/.media/Brandao_MCCM_GeneExpression.png?raw=true" width="400"/>

<img src="https://github.com/TP25-Phage-Infection-Classifiers/vivid-virions/blob/main/.media/Finstrlova_GeneExpression.png?raw=true" width="400"/>

<img src="https://github.com/TP25-Phage-Infection-Classifiers/vivid-virions/blob/main/.media/Guegler_T4_GeneExpression.png?raw=true" width="400"/>

<img src="https://github.com/TP25-Phage-Infection-Classifiers/vivid-virions/blob/main/.media/Guegler_T7_GeneExpression.png?raw=true" width="400"/>

<img src="https://github.com/TP25-Phage-Infection-Classifiers/vivid-virions/blob/main/.media/Lood_GeneExpression.png?raw=true" width="400"/>

<img src="https://github.com/TP25-Phage-Infection-Classifiers/vivid-virions/blob/main/.media/Sprenger_GeneExpression.png?raw=true" width="400"/>

<img src="https://github.com/TP25-Phage-Infection-Classifiers/vivid-virions/blob/main/.media/Yang_GeneExpression.png?raw=true" width="400"/>

<img src="https://github.com/TP25-Phage-Infection-Classifiers/vivid-virions/blob/main/.media/CombinedClassCountsForAllDatasets.png?raw=true" width="400"/>

As can be seen from the graph, the class distribution of the Sprenger data set is very uneven (all genes are classified into the late class), which is due to the large time intervals between the individual samples. For this reason, the Sprenger data set is not taken into account for the training of the models.





