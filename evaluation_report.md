# Evaluation Report — Logistic Regression (Heart Disease)

## Dataset

- Source file: `Heart Disease Dataset.csv`

- Rows: 1025

- Features: 13

- Target column: `target`

- Target distribution (overall):

|   target |   count |
|---------:|--------:|
|        1 |     526 |
|        0 |     499 |

## Train/Test Split

- Train shape: (820, 13)

- Test shape: (205, 13)

- Split: 80% train / 20% test

- Stratified: Yes (preserves class balance)


## Model

- Algorithm: Logistic Regression

- Preprocessing:

  - Numeric: StandardScaler

  - Categorical: OneHotEncoder (handle_unknown='ignore')


## Metrics (Test Set)

- Accuracy: **0.8098**

- Precision: **0.7619**

- Recall: **0.9143**

- F1-score: **0.8312**

- ROC-AUC: **0.9298**


## Confusion Matrix

Assuming `1` = Positive (disease) and `0` = Negative (no disease)


```
[[70 30]
 [ 9 96]]
```

- TN=70, FP=30, FN=9, TP=96


## Classification Report


```
              precision    recall  f1-score   support

           0       0.89      0.70      0.78       100
           1       0.76      0.91      0.83       105

    accuracy                           0.81       205
   macro avg       0.82      0.81      0.81       205
weighted avg       0.82      0.81      0.81       205

```


## Interpretation

- **Accuracy**: overall correctness.

- **Precision**: when the model predicts *disease (1)*, how often it is correct.

- **Recall**: how many true disease cases the model successfully detects (important for screening).

- **Confusion matrix** helps understand the trade-off:

  - FP (false positives): predicted disease but actually no disease (false alarm).

  - FN (false negatives): predicted no disease but actually disease (missed case; typically most risky).
