# Heart Disease — Logistic Regression (Deliverables)

This folder contains:
- **Trained model**: `logistic_regression_heart_disease_model.joblib`
- **Evaluation report**: `evaluation_report.md` (and `evaluation_report.txt`)
- **README**: `README.md`

## What this does
1. Loads the dataset `Heart Disease Dataset.csv`
2. Splits into **train/test** (80/20, stratified)
3. Trains a **Logistic Regression** model
4. Evaluates on the test set (accuracy, precision, recall, F1, confusion matrix, classification report, ROC-AUC if available)

## Files
- `logistic_regression_heart_disease_model.joblib`
  - A Joblib bundle containing:
    - `model` (a sklearn Pipeline: preprocessing + logistic regression)
    - `target_col` (detected target column name)
    - `feature_cols` (columns used as features)
    - train/test shapes + random_state
- `evaluation_report.md` / `evaluation_report.txt`
  - Test metrics + confusion matrix + interpretation

## How to use in Google Colab
1. Upload the CSV to Colab (Files → Upload) or mount Google Drive.
2. Install dependencies (usually already available in Colab):
   ```bash
   pip install -q pandas scikit-learn joblib
   ```
3. Load and predict using the saved model:
   ```python
   import joblib, pandas as pd

   bundle = joblib.load("logistic_regression_heart_disease_model.joblib")
   model = bundle["model"]
   target_col = bundle["target_col"]

   df = pd.read_csv("Heart Disease Dataset.csv")
   X = df.drop(columns=[target_col])
   preds = model.predict(X)
   print(preds[:10])
   ```

## Notes
- Numeric columns are standardized using `StandardScaler`.
- Categorical columns are one-hot encoded using `OneHotEncoder(handle_unknown="ignore")`.
- Positive class is assumed to be `1` and negative class `0`.
