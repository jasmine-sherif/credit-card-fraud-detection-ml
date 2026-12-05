# credit-card-fraud-detection-ml
 Overview:
 
This project builds a machine learning model to detect fraudulent credit card transactions using Python and Scikit-learn. The dataset is highly imbalanced, and special techniques were applied to improve fraud detection performance.

 Techniques Used:
 
Exploratory Data Analysis (EDA)
Feature scaling (StandardScaler)
SMOTE for handling class imbalance (applied inside the pipeline, so only training data is oversampled, including within each cross-validation fold)
Feature Selection (SelectKBest)
Ensemble Learning (Voting Classifier)
Models: Logistic Regression, Random Forest, XGBoost
Hyperparameter tuning (RandomizedSearchCV)
Cross-validation (StratifiedKFold)
Decision cutoff selection using a cross-validated precision/recall chart on the training data

Evaluation Metrics:

Precision
Recall
F1-score
ROC-AUC
Confusion Matrix
Accuracy (shown next to the baseline of always predicting "Not Fraud", since accuracy alone is misleading on imbalanced data)

Focus was placed on recall due to the importance of detecting fraudulent transactions. The decision cutoff can be lowered from the default 0.5 to catch more fraud, at the cost of more false alarms.

 Model Output:

The final trained model was saved using joblib for future deployment, together with the chosen decision cutoff.

 Technologies:

Python, Pandas, NumPy, Scikit-learn, XGBoost, Imbalanced-learn, Matplotlib, Seaborn

Disclaimer:

The dataset used in this project is a publicly available credit card fraud detection dataset commonly used for machine learning benchmarking. It is not included in this repository due to size constraints.

How to Run:

1. Install Python 3.13 (the version this project was built with).

2. Install the required libraries:

   pip install pandas==2.3.3 numpy==2.3.3 scikit-learn==1.7.2 imbalanced-learn==0.14.0 xgboost==3.1.2 matplotlib==3.10.6 seaborn==0.13.2 joblib==1.5.2

3. Download the dataset from Kaggle:
   https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud
   Unzip it and place creditcard.csv in the same folder as machine_learning.ipynb.

4. Open machine_learning.ipynb and run all cells from top to bottom.

5. Look at the precision/recall chart, set CUTOFF in the next cell to the value you want,
   then run the remaining cells. The trained model and the cutoff are saved to fraud_model.pkl.
