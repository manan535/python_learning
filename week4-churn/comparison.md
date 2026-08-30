# Model Comparison and Selection

## Objective

The objective of this project is to predict customer churn and help the business identify customers who may leave. Because the business wants to avoid missing customers who are likely to churn, **recall for the churn class** was selected as the primary evaluation metric.

The models were compared using the same validation set after training and tuning.

## Validation Results

| Model | Accuracy | Precision | Recall | F1 Score |
|---|---:|---:|---:|---:|
| Baseline Dummy Classifier | 0.7348 | 0.0000 | 0.0000 | 0.0000 |
| Tuned Random Forest | 0.7396 | 0.5056 | **0.8107** | **0.6228** |
| XGBoost | **0.7992** | **0.6417** | 0.5500 | 0.5923 |
| Tuned XGBoost | 0.7964 | 0.6327 | 0.5536 | 0.5905 |

## Baseline

The DummyClassifier predicted the most frequent class. Although it achieved 73.48% accuracy because most customers did not churn, it failed to identify any churned customers. Its churn recall was therefore zero.

This demonstrates why accuracy alone is not sufficient for this problem.

## Random Forest vs. Boosting

The Random Forest and XGBoost models represent two different ensemble-learning approaches:

- **Random Forest uses bagging**, where multiple decision trees are trained independently and their predictions are combined. This approach is particularly useful for reducing variance.
- **XGBoost uses boosting**, where trees are built sequentially and later trees attempt to correct errors made by earlier trees. This can create a strong predictive model by gradually improving performance.

In this experiment, XGBoost achieved higher accuracy and precision. However, the tuned Random Forest achieved substantially higher recall and the highest F1 score.

## Final Model Selection

The **Tuned Random Forest** was selected as the final model.

Its validation recall of **81.07%** was the highest among the evaluated models. Since the main purpose of the model is to identify customers who are likely to churn, recall was given greater importance than accuracy alone.

This choice involves a trade-off: the Random Forest produces more false positives than XGBoost, meaning some customers may receive retention attention even though they would not have churned. However, missing a genuinely at-risk customer may be more costly to the business than contacting a customer who ultimately remains.

## Final Test Performance

After selecting the final model, it was evaluated on the untouched test set.

| Metric | Final Random Forest |
|---|---:|
| Accuracy | 75.78% |
| Precision | 53.09% |
| Recall | 76.51% |
| F1 Score | 62.68% |
| ROC-AUC | 85.29% |

The test performance was reasonably close to validation performance, although recall decreased from approximately 81.07% to 76.51%. This suggests that the model generalizes reasonably well to unseen data while still showing the expected variation between validation and test samples.

## Conclusion

The final Random Forest model was selected because it best aligned with the business objective of identifying customers at risk of churn. While it is not perfect and produces false positives, its relatively high recall makes it useful for prioritizing customer retention efforts.
