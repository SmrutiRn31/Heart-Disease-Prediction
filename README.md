# Heart Disease Prediction

An educational machine learning project comparing Logistic Regression, Random Forest and XGBoost for binary heart disease classification.

## Workflow
- Exploratory data analysis and visualization
- Stratified 80/20 train-test split
- Standard scaling for logistic regression
- Model training, accuracy, confusion matrices and classification reports
- Five-fold cross-validation and regularization experiments

## Getting started
Install dependencies with `pip install -r requirements.txt`. Obtain the appropriate `heart.csv` dataset separately and place it alongside the notebook. Run `jupyter notebook Heart_Disease_Prediction.ipynb` and execute the cells in order.

## Limitations
The dataset is not included. Results have not been independently reproduced. Perfect test scores require investigation for duplicate records, leakage and overfitting. Hyperparameter selection should use validation data rather than the test set, and scaling should be included in a cross-validation pipeline.

For educational use only; not a clinical diagnostic tool.
