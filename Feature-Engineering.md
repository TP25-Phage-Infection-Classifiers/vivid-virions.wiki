<img width="100" height="100" alt="image" src="https://github.com/user-attachments/assets/6e65c235-d2da-4991-ad5b-70ac245e79de" />
<br>
<sub>Source: flaticon.com</sub>

Findings from existing studies were taken into account in order for the feature engineering to be build on already proven biological characteristics. To implement these features, [genome charts](#genomic-localization-of-the-classes) were first created and [DNA and protein sequences](#selection-of-sequence-types-proteindna) extracted. From this various [DNA-based](#dna-based-features) and [protein-based](#protein-based-features) features were generated.

### Genomic localization of the classes
After the classification process, a genome map with class positions was created for each individual phage in order to determine whether certain classes occur preferentially in certain genome regions. The genome charts show all genes of a phage colored with the classification of that gene, e.g. early, middle, late.

| Brandao                                                                                  | Finstrlova, Newman                                                                         | Guegler (T4)                                                                             |
|------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------|
| <img src="https://raw.githubusercontent.com/TP25-Phage-Infection-Classifiers/vivid-virions/main/data/genomecharts/brandao_Pseudomonas_phage_LUZ19_genechart.png" width="300"/> | <img src="https://raw.githubusercontent.com/TP25-Phage-Infection-Classifiers/vivid-virions/main/data/genomecharts/finstrlova_Staphylococcus_phage_K_genechart.png" width="300"/> | <img src="https://raw.githubusercontent.com/TP25-Phage-Infection-Classifiers/vivid-virions/main/data/genomecharts/gueglerT4_Enterobacteria_phage_T4_genechart.png" width="300"/> |

| Guegler (T7)                                                                            | Lood                                                                                      | Sprenger                                                                                 |
|------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------|
| <img src="https://raw.githubusercontent.com/TP25-Phage-Infection-Classifiers/vivid-virions/main/data/genomecharts/gueglerT7_Enterobacteria_phage_T7_genechart.png" width="300"/> | <img src="https://raw.githubusercontent.com/TP25-Phage-Infection-Classifiers/vivid-virions/main/data/genomecharts/lood_Pseudomonas_phage_vB_PaeM_PA5oct_genechart.png" width="300"/> | <img src="https://raw.githubusercontent.com/TP25-Phage-Infection-Classifiers/vivid-virions/main/data/genomecharts/sprenger_Vibrio_phage_VP882_genechart.png" width="300"/> |

| Yang                                                                                     |
|------------------------------------------------------------------------------------------|
| <img src="https://raw.githubusercontent.com/TP25-Phage-Infection-Classifiers/vivid-virions/main/data/genomecharts/yang_Acinetobacter_phage_Abp1_genechart.png" width="300"/> |                                                                                          

### Selection of sequence types (protein/DNA)
For each gene the DNA- and protein-sequence were extracted in order to use them for feature engineering.
Both DNA and protein sequences enable us to capture complementary aspects of phage biology: regulation from DNA and function from proteins. DNA features (e.g., GC content, CpG bias, motifs) help explain transcriptional regulation and host interaction, while protein features (e.g., amino acid composition, domains) relate directly to gene function and evolutionary conservation. The combined approach improves biological interpretability and supports more robust models without discarding any critical layer of information.

### DNA based features 
<img width="50" height="50" alt="image" src="https://github.com/user-attachments/assets/b13f500b-ff25-4f14-bc7e-5c5712657dca" />
<br>
<sub>Source: flaticon.com</sub>

- **CG-count**: Despite being a simple metric, GC presents a huge variation across genomes (ranging from approximately 20% to 70% ). GC content is reasonably constant within a given genome, and was already found to be correlated with several universal factors of microbial lifestyles such as temperature, niche complexity and aerobiosis
- **sequence-length**
- **K-Mer-frequency**: k3 -> codon composition
- **nucleotide composition** (Base percentages and purin/pyrimidin percentages)
- **CpG bias**: relevant for interaction with host, methylation, epigenetic regulation, 
 Interpretation:

    CpG < 1: CpG is underrepresented

    CpG ≈ 1: expected frequency, no bias

    CpG > 1: CpG is overrepresented
- **motifs**:

    "TATA_box": "TATAAA",       # Promotor

    "CAAT_box": "GGCCAATCT",    # Enhancer

    "PolyA_signal": "AATAAA",   # Signal for transcriptation
- **relative position in genome**

### Protein-based features  
<img width="50" height="50" alt="image" src="https://github.com/user-attachments/assets/779adfc4-60e4-4c63-bcb8-779da77e3c91" />  
<br>  
<sub>Source: flaticon.com</sub>

- **Primary Structure – Tripeptide Composition (TPC)**:  
  Tripeptide composition encodes the frequency of all possible amino acid triplets (k=3) in a protein sequence. This captures higher-order residue dependencies and subtle local motifs relevant to protein function within phages. TPC features have proven effective in reflecting structural and functional signatures.

- **Global Protein Properties**:  
  These features capture physicochemical characteristics of the whole protein and contribute significantly to model interpretability and performance:
  
  - *Isoelectric Point (pI)*: Indicates the pH at which the protein carries no net electrical charge, relevant for interaction potential and subcellular localization.  
  - *GRAVY (Grand Average of Hydropathy)*: Reflects the average hydrophobicity/hydrophilicity of the protein, correlating with solubility and structural behavior.  
  - *Instability Index*: Predicts the stability of a protein in a cellular environment—higher values suggest a protein is less stable in vivo.

- **Secondary Structure Features**:  
  Predicted using [ESM3](https://huggingface.co/facebook/esmfold_v1) (see `data/protein_structures/pdb`) to infer structural attributes beyond primary sequence:
  
  - *Secondary-structure content*: Fraction of residues in α-helices, β-sheets, and coils.  
  - *Solvent accessibility*: Predicts the exposure level of residues to solvent—important for understanding protein interaction surfaces.  
  - *Secondary-structure transitions*: Encodes patterns of transitions between structural states (e.g., helix-to-sheet), which can indicate functional or regulatory domains.

