# Car Price Prediction with Machine Learning

**Oasis Infobyte SIP | Data Science | Task 3**

## Objective
Predict the selling price of used cars using the CarDekho dataset.

## What I did
- Cleaned the data: removed 763 duplicates, standardised categories
- Feature engineering: car age from year, brand from car name
- EDA: price distribution, price vs fuel type, price vs car age
- One-Hot Encoding for categorical variables
- Correlation heatmap
- 80/20 train/test split
- Trained Linear Regression, Random Forest and Gradient Boosting
- Evaluated with MAE, RMSE and R2
- Feature importance chart for the best model

## Results
Best model: Gradient Boosting (R2 about 0.62). Car age and transmission
type were among the most important features.

## Tools
Python, pandas, scikit-learn, matplotlib, seaborn, Jupyter Notebook
