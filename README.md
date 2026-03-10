# SKIN-DISORDER
<br>
1️⃣ Introduction

This project focuses on classifying six types of erythemato-squamous skin diseases using clinical and histopathological features. Since this is a multi-class classification problem, multiple machine learning algorithms were implemented and compared to identify the most suitable model based on accuracy, stability, and generalization performance.

2️⃣ Models Implemented

The following machine learning models were trained and evaluated::

Logistic Regression

K-Nearest Neighbors (KNN)

Support Vector Machine (SVM)

Decision Tree

Random Forest

The dataset was split into 80% training and 20% testing data. Feature scaling was applied using StandardScaler where required.

3️⃣ Model Performance Comparison
🔹 Logistic Regression

Test Accuracy: 98.18%

Cross-Validation Accuracy: 97.66%

Low standard deviation (~2%)

Balanced precision, recall, and F1-score across all classes

Observation:
Logistic Regression demonstrated the highest and most stable performance among all models.

🔹 K-Nearest Neighbors (KNN)

Accuracy: Approximately 97.27%

Performance depends on choice of K

Slightly sensitive to scaling

Observation:
KNN performed well but was slightly less stable compared to Logistic Regression.

🔹 Support Vector Machine (SVM)

Accuracy: Around 96.36%

Good classification capability

Computationally heavier than Logistic Regression

Observation:
SVM showed strong performance but did not outperform Logistic Regression.

🔹 Decision Tree

Accuracy: Around 96.36%

Higher risk of overfitting

Less stable compared to ensemble methods

Observation:
Decision Tree achieved good accuracy but showed more variance.

🔹 Random Forest

Accuracy: Around 96.36%

Reduced overfitting compared to Decision Tree

Strong generalization ability

Observation:
Random Forest improved stability but still did not exceed Logistic Regression’s performance.

4️⃣ Cross-Validation and Hyperparameter Tuning

To ensure reliability:

5-fold cross-validation was performed.

Mean CV Accuracy before tuning: ~96.7%

After hyperparameter tuning (GridSearchCV), CV Accuracy improved to 97.66%.

Best parameters: C = 10, L2 penalty, lbfgs solver.

Test accuracy remained stable at 98.18%, confirming no overfitting.

5️⃣ Final Model Selection

Logistic Regression was selected as the final model because:

It achieved the highest test accuracy (98.18%).

It showed strong cross-validation consistency.

It maintained balanced class-wise performance.

It showed no signs of overfitting.

It is interpretable, which is important in healthcare applications.

6️⃣ Challenges Faced
🔸 1. Multi-Class Classification Complexity

The dataset contains six disease categories with overlapping symptoms, making differentiation challenging.

Solution:
Multiple models were evaluated to ensure balanced performance across all classes.

🔸 2. Risk of Overfitting

With only 366 samples, there was a possibility of overfitting.

Solution:
Cross-validation was used to validate stability and ensure generalization.

🔸 3. Model Selection Difficulty

Several models produced similar high accuracy (96–98%), making final selection challenging.

Solution:
Selection was based not only on accuracy but also on stability, cross-validation performance, and interpretability.

🔸 4. Hyperparameter Optimization

Choosing the right regularization strength required systematic testing.

Solution:
GridSearchCV was implemented to scientifically determine optimal parameters.

7️⃣ Conclusion

Multiple machine learning algorithms were trained and evaluated for skin disease classification. While all models demonstrated strong performance, Logistic Regression achieved the highest and most stable accuracy. After cross-validation and hyperparameter tuning, the model demonstrated excellent generalization ability and balanced class-wise performance.
