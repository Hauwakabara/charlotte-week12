Wine Classification using Machine Learning
Student: Hauwa Ibrahim Kabara
Dataset: Wine Dataset - 178 samples, 13 features, 3 classes

1. IntroductionThis project aims to classify wines into three classes based on their chemical properties. The goal is to understand which chemical features best separate the classes and build a model that can predict the class of a new wine sample.

2. Dataset Description
Rows: 178
Features: 13 + sample_id + target
Target: 0, 1, 2 (3 wine cultivars)
Features: alcohol, malic_acid, ash, alcalinity_of_ash, magnesium, total_phenols, flavanoids, nonflavanoid_phenols, proanthocyanins, color_intensity, hue, od280/od315_of_diluted_wines, proline

Class distribution:Class 0: 59 samples
Class 1: 71 samples
Class 2: 48 samples

3. Exploratory Data Analysis (EDA)

1 Descriptive StatisticsNo missing values were found. All features are numeric. Proline had the largest scale (mean ∼746), while nonflavanoid_phenols had the smallest (mean ∼0.36).
2 Correlation with Target
Correlation analysis showed:
Feature         Correlation with Target
flavanoids         -0.85od280/od315_of_diluted_wines  -0.79
total_phenols    -0.72
proline      -0.63hue-0.62 
proanthocyanins    -0.50
alcalinity_of_ash   +0.52
nonflavanoid_phenols  +0.49
malic_acid    +0.44
ash       -0.05
Finding: Flavanoids, OD280 and Total Phenols are strongly negatively correlated with target, meaning they decrease as class increases.

3 Boxplots

Boxplot of Proline by class showed clear separation:
Class 0: ∼1100-1300 (very high)Class 1: ∼400-600 (very low)Class
 2: ∼600-800 (middle)
 This indicated the classes are easily separable.

4. Methodology

Data Cleaning: Checked for missing values - none found.
Train/Test Split: 80% train (142 samples), 20% test (36 samples), stratified to preserve class balance.
Scaling: StandardScaler applied to features.Model: RandomForestClassifier (random_state=42)

5. Results
Accuracy: 100% (1.0)
Class       Precision      Recall
0             1.00          1.00
1             1.00          1.00
2             1.00          1.00

Confusion Matrix:
Class 0: 12 correct, 0 wrong
Class 1: 14 correct, 0 wrong
Class 2: 10 correct, 0 wrong

Feature Importance:
Feature       Importance
flavanoids0.199
od280/od315_of_diluted_wines   0.162
proline        0.162
alcohol       0.131
hue           0.103
color_intensity       0.068
total_phenols        0.058

6. Conclusion

The Random Forest model achieved perfect classification (100% accuracy) on the test set. This is because the wine classes are chemically very distinct, especially in flavanoids, proline, and OD280. These three features alone are almost enough to separate the classes. The model can reliably be used to classify new wine samples based on their chemical analysis.

limitation and future work

Dataset is small (178 samples) - results should be validated on a larger dataset.100% accuracy suggests the dataset is clean and well-separated; real-world data may be noisier.Future work could compare with other models like Logistic Regression, SVM, and KNN.