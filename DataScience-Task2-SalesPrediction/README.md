# Sales Prediction Using Python

**Oasis Infobyte SIP | Data Science | Task 5 (Sales Prediction)**

## Objective
Predict product sales from advertising spend on TV, Radio and Newspaper.

## What I did
- Loaded Advertising.csv and checked shape, data types and missing values
- Visualised the data with a pairplot, scatter plots of Sales vs each channel,
  and a correlation heatmap
- 80/20 train/test split
- Trained Linear Regression (baseline) and Random Forest Regressor
- Evaluated both using MAE, RMSE and R2
- Plotted residuals for the best model
- Interpreted channel impact using coefficients and feature importance

## Results
Best model: Random Forest (R2 about 0.98). TV has the highest impact on
sales, followed by Radio. Newspaper has almost no effect.

## Tools
Python, pandas, scikit-learn, matplotlib, seaborn, Jupyter Notebook
