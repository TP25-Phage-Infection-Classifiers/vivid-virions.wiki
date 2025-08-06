For training our models, we first needed to split the genes and their corresponding features into non-overlapping training and test datasets to enable proper model validation. To achieve this, we employed two different approaches: [stratified splitting](#stratified-8020), which maintains the distribution of classes across datasets, and [leave-one-group-out (LOGO) splitting](#leave-one-group-out), which excludes an entire group during testing to assess model generalization to unseen groups.

Using these splits, we trained three distinct machine learning models on the training data — a [Multilayer Perceptron (MLP)](#mlp), a [Random Forest](#random-forest), and an [XGBoost classifier](#xgboost). We then compared their performance using a set of [relevant evaluation metrics](#models) to determine the most effective model and split-strategy for the classification task.

### Traings-/Testsplits
#### Stratified 80/20
<img width="190" height="70" alt="image" src="https://github.com/TP25-Phage-Infection-Classifiers/vivid-virions/blob/main/.media/80_20.png" />

To establish a baseline for model performance, we performed an initial stratified 80/20 split of the data using `train_test_split` from `sklearn.model_selection`. In this approach, 80% of the data is used for training and 20% for testing, while preserving the relative distribution of the target classes (“early”, “middle”, “late”) in both subsets.
  
This stratification ensures that each class is proportionally represented in both the training and test sets, which is beneficial for imbalanced datasets. Among the two different splitting strategies evaluated, the stratified 80/20 split consistently yielded the best results during model development.
  
_Note_: Unlike the leave-one-group-out strategy, this approach takes the class labels ("early", "middle", "late") into account when splitting the data. As a result, similar samples from the same class can end up in both the training and test sets, which may lead to slightly overestimated performance because the model is tested on data that is not entirely independent from what it was trained on.

#### Leave-one-group-out
<img width="124" height="106" alt="image" src="https://github.com/user-attachments/assets/240f2f32-8c16-46e6-ba6f-5e56219e241d" />
<br>
<sub>Source: Skript 'Grundlagen der Bioinformatik', S. Nahnsen</sub>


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

<img src="https://raw.githubusercontent.com/TP25-Phage-Infection-Classifiers/vivid-virions/main/.media/randomForest.png" alt="XGBoost" width="250" />
<br>
<sub>Source: BioRender.com</sub>

Random Forest is a machine learning algorithm that builds multiple decision trees using random subsets of the data and features. Each tree makes its own prediction, and for classification tasks, the final output is determined by majority voting across all trees; for regression, it is the average of the trees’ predictions. This ensemble approach reduces errors and overfitting by combining diverse models, leading to more accurate and reliable results. Random Forest also provides measures of feature importance and works well with large, complex datasets

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Split</th>
      <th>Model</th>
      <th>Accuracy</th>
      <th>Precision</th>
      <th>Recall</th>
      <th>F1</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0</td>
      <td>RandomForest</td>
      <td>0.351852</td>
      <td>0.123800</td>
      <td>0.351852</td>
      <td>0.183156</td>
    </tr>
    <tr>
      <th>1</th>
      <td>1</td>
      <td>RandomForest</td>
      <td>0.337553</td>
      <td>0.430292</td>
      <td>0.337553</td>
      <td>0.278765</td>
    </tr>
    <tr>
      <th>2</th>
      <td>2</td>
      <td>RandomForest</td>
      <td>0.336806</td>
      <td>0.561161</td>
      <td>0.336806</td>
      <td>0.306308</td>
    </tr>
    <tr>
      <th>3</th>
      <td>3</td>
      <td>RandomForest</td>
      <td>0.316667</td>
      <td>0.116667</td>
      <td>0.316667</td>
      <td>0.170513</td>
    </tr>
    <tr>
      <th>4</th>
      <td>4</td>
      <td>RandomForest</td>
      <td>0.403471</td>
      <td>0.556455</td>
      <td>0.403471</td>
      <td>0.396326</td>
    </tr>
    <tr>
      <th>5</th>
      <td>5</td>
      <td>RandomForest</td>
      <td>0.574074</td>
      <td>0.749427</td>
      <td>0.574074</td>
      <td>0.456410</td>
    </tr>
    <tr>
      <th>6</th>
      <td>6</td>
      <td>RandomForest</td>
      <td>0.683983</td>
      <td>0.683259</td>
      <td>0.683983</td>
      <td>0.682773</td>
    </tr>
  </tbody>
</table>
</div>

In conclusion, the Random Forest model performed best on the stratified split. For the classification on this split, the model relies primarily on the following features:

<img src="https://raw.githubusercontent.com/TP25-Phage-Infection-Classifiers/vivid-virions/main/.media/RF_feature_importances.png" alt="XGBoost" width="400" />

#### MLP

<img src="https://raw.githubusercontent.com/TP25-Phage-Infection-Classifiers/vivid-virions/main/.media/mlp.png" alt="XGBoost" width="250" />
<br>
<sub>Source: BioRender.com</sub>

MLP is a type of artificial neural network composed of multiple layers of interconnected neurons: an input layer, one or more hidden layers, and an output layer. Each neuron receives weighted inputs, applies a nonlinear activation function, and passes its output forward. The network learns by adjusting weights through backpropagation to minimize prediction errors. MLPs excel at modeling complex, nonlinear relationships and are widely used for classification and regression tasks by learning hierarchical feature representations.

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Split</th>
      <th>Model</th>
      <th>Accuracy</th>
      <th>Precision</th>
      <th>Recall</th>
      <th>F1</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0</td>
      <td>mlp</td>
      <td>0.388889</td>
      <td>0.518258</td>
      <td>0.388889</td>
      <td>0.402792</td>
    </tr>
    <tr>
      <th>1</th>
      <td>1</td>
      <td>mlp</td>
      <td>0.320675</td>
      <td>0.358351</td>
      <td>0.320675</td>
      <td>0.283051</td>
    </tr>
    <tr>
      <th>2</th>
      <td>2</td>
      <td>mlp</td>
      <td>0.434028</td>
      <td>0.573730</td>
      <td>0.434028</td>
      <td>0.446296</td>
    </tr>
    <tr>
      <th>3</th>
      <td>3</td>
      <td>mlp</td>
      <td>0.433333</td>
      <td>0.549116</td>
      <td>0.433333</td>
      <td>0.421262</td>
    </tr>
    <tr>
      <th>4</th>
      <td>4</td>
      <td>mlp</td>
      <td>0.381779</td>
      <td>0.552926</td>
      <td>0.381779</td>
      <td>0.365399</td>
    </tr>
    <tr>
      <th>5</th>
      <td>5</td>
      <td>mlp</td>
      <td>0.444444</td>
      <td>0.590494</td>
      <td>0.444444</td>
      <td>0.461137</td>
    </tr>
    <tr>
      <th>6</th>
      <td>6</td>
      <td>mlp</td>
      <td>0.874459</td>
      <td>0.874418</td>
      <td>0.874459</td>
      <td>0.874416</td>
    </tr>
  </tbody>
</table>
</div>

In conclusion, the MLP model performed best on the stratified split. For the classification on this split, the model relies primarily on the following features:

<img src="https://raw.githubusercontent.com/TP25-Phage-Infection-Classifiers/vivid-virions/main/.media/MLP_feature_importances.png" alt="XGBoost" width="400" />

#### XGBoost

<img src="https://raw.githubusercontent.com/TP25-Phage-Infection-Classifiers/vivid-virions/main/.media/xgboost.png" alt="XGBoost" width="250" />
<br>
<sub>Source: BioRender.com</sub>

XGBoost (Extreme Gradient Boosting) is an efficient and scalable implementation of gradient boosted decision trees. It builds an ensemble of decision trees sequentially, where each new tree is trained to correct errors of the prior trees by optimizing a loss function through gradient descent. XGBoost incorporates regularization to prevent overfitting, handles missing data well, and supports parallel processing. It is highly effective in tabular data tasks and known for its accuracy, speed, and flexibility in classification and regression problems.

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Split</th>
      <th>Model</th>
      <th>Accuracy</th>
      <th>Precision</th>
      <th>Recall</th>
      <th>F1</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0</td>
      <td>xgboost</td>
      <td>0.444444</td>
      <td>0.672222</td>
      <td>0.444444</td>
      <td>0.439153</td>
    </tr>
    <tr>
      <th>1</th>
      <td>1</td>
      <td>xgboost</td>
      <td>0.333333</td>
      <td>0.359253</td>
      <td>0.333333</td>
      <td>0.276570</td>
    </tr>
    <tr>
      <th>2</th>
      <td>2</td>
      <td>xgboost</td>
      <td>0.333333</td>
      <td>0.617491</td>
      <td>0.333333</td>
      <td>0.319100</td>
    </tr>
    <tr>
      <th>3</th>
      <td>3</td>
      <td>xgboost</td>
      <td>0.350000</td>
      <td>0.161696</td>
      <td>0.350000</td>
      <td>0.202821</td>
    </tr>
    <tr>
      <th>4</th>
      <td>4</td>
      <td>xgboost</td>
      <td>0.429501</td>
      <td>0.573175</td>
      <td>0.429501</td>
      <td>0.408172</td>
    </tr>
    <tr>
      <th>5</th>
      <td>5</td>
      <td>xgboost</td>
      <td>0.574074</td>
      <td>0.570722</td>
      <td>0.574074</td>
      <td>0.532597</td>
    </tr>
    <tr>
      <th>6</th>
      <td>6</td>
      <td>xgboost</td>
      <td>0.705628</td>
      <td>0.704533</td>
      <td>0.705628</td>
      <td>0.704156</td>
    </tr>
  </tbody>
</table>
</div>

In conclusion, the XGBoost model performed best on the stratified split. For the classification on this split, the model relies primarily on the following features:

<img src="https://raw.githubusercontent.com/TP25-Phage-Infection-Classifiers/vivid-virions/main/.media/xgboost_feature_importances.png" alt="XGBoost" width="400" />

#### Model comparison

All models were trained on both the 80/20 stratified split and the logo splits. All performed best on the 80/20 stratified split, and even adjusting the split ratio (e.g., 70/30) did not further improve the result. They rely most heavily on the relative positions of the genes in the genome. 

<img src="https://github.com/TP25-Phage-Infection-Classifiers/vivid-virions/blob/main/.media/confusion_matrices_stratified.png" alt="XGBoost" width="800" />

MLP achieved the best performance across all metrics:

<img src="https://github.com/TP25-Phage-Infection-Classifiers/vivid-virions/blob/main/.media/radar.png" alt="XGBoost" width="400"/>
<br>
<img src="https://github.com/TP25-Phage-Infection-Classifiers/vivid-virions/blob/main/.media/radar_stratified.png" alt="XGBoost" width="350"/>

→ MLP models are very effective in classifying phage genes and are based primarily on localization in the genome, solvent accessibility, various nucleotide 3mers, and sequence length. The stratified split of the data into training and test sets is best suited for machine learning in this case (produces the best performance), but it is important to remember that logo-splits are better suited to prevent the models from overfitting. 

The resulting automation of the classification of phage genes into temporal classes (early, middle, late) offers the following advantages:

**Functional insights:** Dynamics of phage infection (life cycle transitions), gene regulation patterns, phage-host interactions → synthetic biology, host range engineering

**Scalability and speed:** Automated annotation pipeline → analysis of large data sets (essential as the number of sequenced phage genomes is rapidly increasing)

**Consistency and reproducibility:** Reduction of human bias and discrepancies between annotators → reproducible and standardized gene classification across studies



