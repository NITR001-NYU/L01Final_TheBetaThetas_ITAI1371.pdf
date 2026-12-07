# Predicting Stroke with Classification Models

**ITAI 1371 Intro to Machine Learning | Final Project | Group: BetaThetas**

We trained and compared six classification models and two ensembles that predict the `stroke` column (0 = no, 1 = yes). This is a class exercise, not a medical tool.

## Deliverables

| File | What it is |
|---|---|
| [Final_Notebook_BetaThetas_ITAI1371.ipynb](Final_Notebook_BetaThetas_ITAI1371.ipynb) | Code with all outputs and the validation vs testing plots ([PDF copy](Final_Notebook_BetaThetas_ITAI1371.pdf)) |
| [Final_Model_Comparison_BetaThetas_ITAI1371.pdf](Final_Model_Comparison_BetaThetas_ITAI1371.pdf) | Validation and testing metrics for every model ([Excel copy](Final_Model_Comparison_BetaThetas_ITAI1371.xlsx)) |
| [Final_Report_BetaThetas_ITAI1371.pdf](Final_Report_BetaThetas_ITAI1371.pdf) | Full approach, with the best and worst models and why |
| [Final_Presentation_BetaThetas_ITAI1371.pdf](Final_Presentation_BetaThetas_ITAI1371.pdf) | Four-slide deck |
| [Final_Journals_BetaThetas_ITAI1371.pdf](Final_Journals_BetaThetas_ITAI1371.pdf) | Contribution and reflection journals from the group members |
| [data/](data/) | Original dataset and the prepared training, validation and testing files |

## Corrections from the midterm

- **Stratified sampling:** the original data was split again into 70% training, 15% validation and 15% testing with the same stroke rate in each set.
- **Consistent preprocessing:** one function learns from the training data only and prepares all three sets the same way.

## Results

| Model | Validation ROC-AUC | Testing ROC-AUC | Testing recall |
|---|---|---|---|
| Logistic Regression | 0.842 | 0.854 | 0.846 |
| Decision Tree | 0.840 | 0.813 | 0.829 |
| Random Forest | 0.837 | 0.842 | 0.803 |
| **Gradient Boosting (XGBoost)** | **0.847** | **0.849** | **0.795** |
| K-Nearest Neighbors | 0.826 | 0.844 | 0.803 |
| Support Vector Classifier | 0.838 | 0.849 | 0.761 |
| Average of best 3 | 0.850 | 0.846 | 0.821 |
| Bayesian ensemble | 0.849 | 0.842 | 0.795 |

XGBoost was the best single model on validation. The Decision Tree was the weakest overall. Precision was only 4% to 6% for every model, because about 1.8% of the records are strokes.

## How to run

Open the notebook in Google Colab and run all cells. When it asks for a file, upload `data/dataset.csv`. The Support Vector Classifier takes a few minutes. It uses `pandas`, `numpy`, `matplotlib`, `scikit-learn` and `xgboost`.

## Data source

[Cerebral Stroke Prediction-Imbalanced Dataset](https://www.kaggle.com/datasets/shashwatwork/cerebral-stroke-predictionimbalaced-dataset), Kaggle, shashwatwork.
