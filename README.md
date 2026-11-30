# House Price Prediction Using Machine Learning

## Project Overview

This project uses machine learning to predict residential house prices based on different property characteristics.

The objective was to explore the data, train regression models, compare their performance, and improve prediction accuracy through model selection and preprocessing.

## Dataset

The project uses the [House Prices: Advanced Regression Techniques](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques) dataset from Kaggle.

- Training observations: 1,460 houses
- Test observations: 1,459 houses
- Numerical and categorical features
- Prediction target: `SalePrice`

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Project Workflow

### 1. Exploratory Data Analysis
- Inspected the dataset structure and statistical summaries.
- Analyzed house price distribution.
- Explored correlations between numerical features and sale prices.

### 2. Feature Selection
Selected relevant numerical features based on their correlation with `SalePrice`.

### 3. Model Development
Trained and evaluated:
- Decision Tree Regressor
- Random Forest Regressor

### 4. Model Optimization
- Tested different Decision Tree leaf-node limits.
- Compared Random Forest models with different numbers of trees.
- Used a validation dataset to compare performance.

### 5. Data Preprocessing
Built a Scikit-learn preprocessing pipeline:
- Missing numerical values: median imputation.
- Missing categorical values: most-frequent imputation.
- Categorical features: One-Hot Encoding.
- Combined preprocessing and model training using a Pipeline.

## Model Results

Performance was evaluated using Mean Absolute Error (MAE). Lower values indicate better predictions.

| Model | Validation MAE |
|---|---:|
| Initial Decision Tree | $27,312.81 |
| Tuned Decision Tree | $25,745.19 |
| Random Forest (6 features) | $19,456.12 |
| Random Forest (79 features, 100 trees) | $16,916.45 |
| Random Forest (79 features, 500 trees) | **$16,781.43** |

The best result was achieved using a Random Forest model with 500 trees and a preprocessing pipeline.

## Model Performance Visualization

The following chart compares the validation performance of the different models tested during this project.

![Model Comparison](results/model_comparison.png)

The full Random Forest model with 500 trees achieved the lowest validation MAE of **$16,781.43**.

## Final Model

The final model uses:
- 79 input features
- 500 decision trees
- Median imputation for numerical features
- Most-frequent imputation and One-Hot Encoding for categorical features

The validation MAE was **$16,781.43**.

## Project Structure

```text
house-price-prediction/
│
├── House-Price-Prediction-Random-Forest.ipynb
├── README.md
├── requirements.txt
├── .gitignore
│
└── results/
    └── submission.csv
```

## Key Learnings

Through this project, I gained practical experience with:

- Exploratory Data Analysis
- Regression algorithms
- Feature selection
- Model evaluation using MAE
- Hyperparameter experimentation
- Handling missing data
- Categorical feature encoding
- Scikit-learn pipelines
- Generating predictions for unseen data

## Future Improvements

- Experiment with Gradient Boosting models.
- Perform more systematic hyperparameter tuning.
- Explore additional feature engineering techniques.
- Improve model evaluation and generalization.

## Author

Created as part of my journey into Machine Learning and Artificial Intelligence.
