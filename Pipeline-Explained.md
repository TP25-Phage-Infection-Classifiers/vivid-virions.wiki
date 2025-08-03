# Phage Classification Pipeline – Usage Guide

## 📋 Overview

This pipeline processes phage gene expression datasets from raw counts to model comparison reports.  
It supports **automatic classification**, **feature extraction**, **multiple train/test splits**, and **MLP / RandomForest / XGBoost training** with an optional **Markdown report**.

---

## ⚙️ Steps in the Pipeline

1. **Normalize**  
   Finds `*_full_raw_counts_tpm.tsv` files, normalizes them → `pipeline_results/datasets_normalized/`.

2. **Quality Assessment**  
   Flags issues, saves marked datasets → `pipeline_results/marked/`.

3. **Cleaning**  
   Removes low-quality rows → `pipeline_results/filtered/`.

4. **Classification**  
   Labels genes as **early/middle/late** → `pipeline_results/classified/`.

5. **Feature Extraction**  
   - Fetches DNA & protein sequences  
   - DNA features → `pipeline_results/dna_feature_table/`  
   - Protein k-mer + physchem → `pipeline_results/features/protein/protein_primary_table_k=3/`  
   - Optional structure features (DSSP)  
   - Merges features → `pipeline_results/feature_tables/`

6. **Data Splits** *(optional)*  
   - **LOGO** → `pipeline_results/splits_logo/`  
   - **Stratified 80/20** → `pipeline_results/splits_stratified/`

7. **Model Training** *(optional)*  
   - MLP, RandomForest, XGBoost  
   - Trains on both split types  
   - Saves models in `pipeline_results/models/<mlp|RandomForest|xgboost>/`

8. **Comparison & Report** *(optional)*  
   - Aggregates metrics across splits  
   - Saves plots + `report.md` in `pipeline_results/report/`

---

## 🚀 Full Pipeline Command

Run everything from **repo root** and choose your input (current build only supports the files in the pipeline_data_set folder):

```bash
python -m src.phage_classification_pipeline \
  --input data/pipeline_data_set \
  --split-stratified \
  --split-logo \
  --train-all \
  --report
```

flowchart TD
    A[Start] --> B[Input folder<br/>data/pipeline_data_set]

    subgraph S1[Preprocessing]
      B --> N1[Normalize raw counts<br/>→ pipeline_results/datasets_normalized]
      N1 --> Q1[Quality assessment<br/>→ pipeline_results/marked]
      Q1 --> C1[Cleaning / curation<br/>→ pipeline_results/filtered]
      C1 --> CL1[Classification (early/middle/late)<br/>→ pipeline_results/classified]
    end

    subgraph S2[Feature Extraction]
      CL1 --> F1[Fetch DNA & protein sequences<br/>→ pipeline_results/feature_extraction]
      F1 --> D1[DNA features (GC, k-mers, etc.)<br/>→ pipeline_results/dna_feature_table]
      F1 --> P1[Protein k=3 + physchem<br/>→ pipeline_results/features/protein/protein_primary_table_k=3]
      F1 -->|optional| SStruct[Secondary structure (DSSP)<br/>→ pipeline_results/protein_structures/features]
      D1 --> M1[Merge features (DNA + Protein [+ Structure])<br/>→ pipeline_results/feature_tables]
      P1 --> M1
      SStruct --> M1
    end

    subgraph S3[Data Splits (optional)]
      M1 --> L1[LOGO split (0–5)<br/>→ pipeline_results/splits_logo]
      M1 --> ST1[Stratified 80/20 (6)<br/>→ pipeline_results/splits_stratified]
    end

    subgraph S4[Model Training (optional)]
      L1 --> TRIG[Train on splits]
      ST1 --> TRIG
      TRIG --> MLP[MLP (PyTorch)<br/>→ pipeline_results/models/mlp]
      TRIG --> RF[RandomForest (sklearn)<br/>→ pipeline_results/models/RandomForest]
      TRIG --> XGB[XGBoost<br/>→ pipeline_results/models/xgboost]
    end

    subgraph S5[Comparison & Report (optional)]
      MLP --> CMP[Aggregate metrics & plots]
      RF --> CMP
      XGB --> CMP
      CMP --> RPT[Markdown report<br/>→ pipeline_results/report/report.md]
    end

    RPT --> Z[Finish]

