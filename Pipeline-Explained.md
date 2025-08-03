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


