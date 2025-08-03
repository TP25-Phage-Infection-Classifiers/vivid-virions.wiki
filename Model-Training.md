For training our models, we first needed to split the genes and their corresponding features into non-overlapping training and test datasets to enable proper model validation. To achieve this, we employed two different approaches: [stratified splitting](#stratified-8020), which maintains the distribution of classes across datasets, and [leave-one-group-out (LOGO) splitting](#leave-one-group-out), which excludes an entire group during testing to assess model generalization to unseen groups.

Using these splits, we trained three distinct machine learning models on the training data — a [Multilayer Perceptron (MLP)](#mlp), a [Random Forest](#random-forest), and an [XGBoost classifier](#xgboost). We then compared their performance using a set of [relevant evaluation metrics](#models) to determine the most effective model and split-strategy for the classification task.

### Traings-/Testsplits
#### Stratified 80/20
# TODO
#### Leave-one-group-out
<img width="124" height="106" alt="image" src="https://github.com/user-attachments/assets/240f2f32-8c16-46e6-ba6f-5e56219e241d" />

To evaluate the generalization capability of the models and to avoid overfitting, the leave-one-group-out cross-validation strategy was employed as implemented in scikit-learn. In this approach, each dataset —corresponding to a specific phage— is used once as the test set (singleton), while the remaining datasets collectively form the training set. This ensures that, in each split, the model is validated on data from a phage that was not seen during training, providing a robust assessment of performance across different biological backgrounds.
Note:
- The data was not explicitly stratified according to the classification classes ("early", "middle", "late") during the splitting process as that is not part of the leave-one-group-out strategy. As a result, the distribution of these classes may vary between the training and test sets in each split.
- due to its very unusal class distribution the sprenger data set is completely being left out for now
An overview of the class distribution in the training and test sets for each split:

| split | group_left_out                     | class  | train_ratio         | test_ratio          | train_count | test_count |
|-------|----------------------------------|--------|---------------------|---------------------|-------------|------------|
| 0     | Brandao_MCCM_feature_table.tsv   | early  | 0.27454545454545454 | 0.05555555555555555 | 302         | 3          |
| 0     | Brandao_MCCM_feature_table.tsv   | late   | 0.39                | 0.5925925925925926  | 429         | 32         |
| 0     | Brandao_MCCM_feature_table.tsv   | middle | 0.33545454545454545 | 0.35185185185185186 | 369         | 19         |
| 1     | Finstrlova_Newman_feature_table.tsv | early  | 0.247546346782988   | 0.3291139240506329  | 227         | 78         |
| 1     | Finstrlova_Newman_feature_table.tsv | late   | 0.43838604143947657 | 0.2489451476793249  | 402         | 59         |
| 1     | Finstrlova_Newman_feature_table.tsv | middle | 0.31406761177753545 | 0.4219409282700422  | 288         | 100        |
| 2     | Guegler_T4_minusToxIN_feature_table.tsv | early  | 0.1651270207852194  | 0.5625              | 143         | 162        |
| 2     | Guegler_T4_minusToxIN_feature_table.tsv | late   | 0.3972286374133949  | 0.40625             | 344         | 117        |
| 2     | Guegler_T4_minusToxIN_feature_table.tsv | middle | 0.4376443418013857  | 0.03125             | 379         | 9          |
| 3     | Guegler_T7_plusToxIN_feature_table.tsv  | early  | 0.27239488117001825 | 0.11666666666666667 | 298         | 7          |
| 3     | Guegler_T7_plusToxIN_feature_table.tsv  | late   | 0.40219378427787933 | 0.35                | 440         | 21         |
| 3     | Guegler_T7_plusToxIN_feature_table.tsv  | middle | 0.32541133455210236 | 0.5333333333333333  | 356         | 32         |
| 4     | Lood_feature_table.tsv           | early  | 0.37373737373737376 | 0.09978308026030369 | 259         | 46         |
| 4     | Lood_feature_table.tsv           | late   | 0.36363636363636365 | 0.45336225596529284 | 252         | 209        |
| 4     | Lood_feature_table.tsv           | middle | 0.26262626262626265 | 0.44685466377440347 | 182         | 206        |
| 5     | Yang_feature_table.tsv           | early  | 0.2690909090909091  | 0.16666666666666666 | 296         | 9          |
| 5     | Yang_feature_table.tsv           | late   | 0.3981818181818182  | 0.42592592592592593 | 438         | 23         |
| 5     | Yang_feature_table.tsv           | middle | 0.3327272727272727  | 0.4074074074074074  | 366         | 22         |


### Models
The following metrics were introduced to later on compare the performance of the different models:

| Metric        | Meaning                                                                                                                                                |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **precision** | Out of all predicted instances of a class, how many were actually correct?<br>**Formula**: TP / (TP + FP)                                              |
| **recall**    | Out of all actual instances of a class, how many did the model correctly detect?<br>**Formula**: TP / (TP + FN)                                        |
| **f1-score**  | Harmonic mean of precision and recall.<br>Good single metric for imbalanced classes.<br>**Formula**: 2 \* (precision \* recall) / (precision + recall) |
| **support**   | Number of true examples of each class in the dataset.   |
| **accuracy**     | Overall: (correct predictions) / (total samples)                                                                                 |
| **macro avg**    | Unweighted average across all classes.<br>Each class contributes equally (good for comparing classes).                           |
| **weighted avg** | Weighted average, where each class's contribution is proportional to its support.<br>More realistic when classes are imbalanced. |
#### Random Forest
# TODO
#### MLP
# TODO
#### XGBoost
# TODO