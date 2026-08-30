# Customer Churn Prediction

## Week 4 Kaggle-Style ML Challenge

## Problem Statement

A subscription-based telecommunications company wants to identify customers who are likely to churn. Historical customer information is used to build a classification model that predicts whether a customer will leave the company. These predictions can help the business prioritize retention efforts and proactively support customers who are at higher risk of churn.

## Dataset

This project uses the **IBM Telco Customer Churn** dataset. The dataset contains customer demographic, subscription, service, billing, and support information.

The target variable used in this project is **`Churn Label`**:

- `Yes` — the customer churned.
- `No` — the customer did not churn.

The dataset has a moderate class imbalance, with approximately 26.5% of customers belonging to the churn class. Because of this, accuracy alone is not sufficient for evaluating the models. Recall for the churn class was selected as the primary evaluation metric.

## Project Structure

```text
week4-churn/
├── README.md
├── requirements.txt
├── train_model.ipynb
├── predict_model.ipynb
├── spark_feature_engineering.ipynb
├── comparison.md
└── model/
    └── customer_churn_model.joblib
```

## Notebooks

### Notebook 1 — Train & Save

The training notebook performs the complete machine learning workflow:

- Data loading and exploratory data analysis
- Data cleaning and leakage checks
- Train, validation, and test splitting
- Baseline model creation
- Feature engineering
- Random Forest and XGBoost training
- Cross-validation and hyperparameter tuning
- Model comparison and selection
- Final test evaluation and visual analysis
- Saving the complete machine learning pipeline

### Notebook 2 — Load & Predict

The inference notebook demonstrates how to:

- Load the saved pipeline without retraining
- Provide raw customer records as input
- Generate churn predictions and probabilities
- Perform predictions for individual and multiple customers

The saved pipeline contains feature engineering, preprocessing, and the trained model so that transformations are applied consistently during inference.

### Notebook 3 — Spark Feature Engineering

The Spark notebook translates two feature-engineering transformations from the training workflow into PySpark:

- **Avg Monthly Spend**
- **Tenure Group**

It demonstrates how familiar Pandas feature-engineering logic can be implemented using Spark DataFrame transformations when data becomes too large for efficient processing on a single machine.

## Feature Engineering

Four engineered features were created during model development:

1. **Avg Monthly Spend** — calculated using Total Charges divided by Tenure Months. This provides an estimate of average historical spending.
2. **Tenure Group** — groups customers into lifecycle stages based on their tenure.
3. **Monthly Charges Group** — categorizes customers into low, medium, and high monthly-charge groups.
4. **Premium Support** — combines information about online security and technical support services.

These features were designed to make useful customer patterns easier for the model to learn.

## Feature Engineering Concepts

### One-Hot Encoding

One-hot encoding converts a categorical feature into separate binary columns for each category. It is useful when categories do not have a meaningful numerical order. A limitation is that features with many unique categories can create a large number of columns.

### Ordinal / Label Encoding

Ordinal or label encoding converts categories into numerical values. Ordinal encoding is useful when categories have a natural order, such as low, medium, and high. A risk is that using arbitrary numbers for unordered categories can incorrectly imply that one category is greater than another.

### Target / Mean Encoding

Target encoding replaces a category with a statistic based on the target, such as the average churn rate for that category. It can be useful for high-cardinality categorical features. However, it can easily cause target leakage or overfitting if the target information is calculated using the same data being evaluated.

### Scaling / Standardization

Scaling transforms numerical features so that they have comparable ranges. Standardization commonly centers values around zero with a standard deviation of one. Scaling is useful for models that depend on distances or feature magnitudes, but tree-based models generally do not require it because they split features based on thresholds.

### Missing-Value Imputation

Imputation replaces missing values with reasonable estimates, such as the median for numerical features or the most frequent value for categorical features. It allows models to work with incomplete data. The main risk is that poor imputation choices can distort the original distribution or hide useful information contained in missingness.

### Binning

Binning converts a continuous numerical feature into categories or ranges. It can help capture broader patterns and non-linear relationships, such as grouping customers by tenure stage. A limitation is that poorly chosen boundaries can discard useful detail.

### Interaction Features

Interaction features combine two or more variables to represent how they work together. They can help a model capture relationships that may not be apparent from individual features alone. However, too many interactions can increase complexity and overfitting.

### Ratio Features

Ratio features combine two numerical variables through division. They can represent relationships such as spending per month or usage per customer. Ratios require care when the denominator can be zero or very small.

### Date / Time Features

Date and time features extract useful information such as day, month, year, season, duration, or elapsed time. They are useful when customer behavior changes over time. A risk is accidentally using future information that would not be available when making a prediction.

### Target Leakage

Target leakage occurs when a model receives information that would not actually be available at prediction time or information derived from the target itself. Leakage can produce unrealistically high validation performance but fail in real-world use. Potential leakage-related columns were checked and excluded during this project.

## Modeling and Evaluation

A **DummyClassifier** was used as the baseline. It predicted the majority class and achieved 73.48% validation accuracy, but it identified no churned customers, resulting in zero recall for the churn class.

Two tree-based models were then trained and tuned using stratified cross-validation:

- Random Forest
- XGBoost

Recall for churn was used as the primary metric because the main business goal is to identify customers who are likely to leave. Missing a churner can mean losing a customer and potential future revenue.

The final model was evaluated only after model selection using the held-out test set.

## Final Result

The final Random Forest model achieved the following results on the unseen test set:

| Metric | Score |
|---|---:|
| Accuracy | 75.78% |
| Precision | 53.09% |
| Recall | 76.51% |
| F1 Score | 62.68% |
| ROC-AUC | 85.29% |

The model correctly identified 215 churned customers and missed 66 churners. It also flagged 190 customers as potential churners who did not actually churn. This trade-off is reasonable when the business considers missing a likely churner more costly than offering a retention intervention to a customer who ultimately stays.

## Key Insights

Feature importance analysis indicated that contract type, customer tenure, online security, technical support, and internet service were among the important factors associated with churn.

The results suggest that the business could:

- Prioritize high-risk customers for retention efforts.
- Encourage customers to move from month-to-month plans to longer-term contracts.
- Offer relevant bundles involving online security and technical support.
- Pay particular attention to newer customers with shorter tenure.

## How to Run

1. Clone the repository.
2. Create and activate a Python virtual environment.
3. Install the dependencies:

```bash
pip install -r requirements.txt
```

4. Run `train_model.ipynb` to train and save the pipeline.
5. Run `predict_model.ipynb` to load the saved pipeline and make predictions.
6. Run `spark_feature_engineering.ipynb` in an environment with PySpark configured.

## Conclusion

This project demonstrates a complete machine learning workflow for customer churn prediction, from raw data exploration and leakage-safe preprocessing to model tuning, evaluation, model saving, inference, and Spark-based feature engineering.

The final Random Forest model is best suited as a decision-support tool for prioritizing retention efforts. Model predictions should be used alongside business judgment and monitored over time as customer behavior changes.
