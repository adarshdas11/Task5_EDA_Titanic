
# Titanic EDA - Task 5

**Files**
- train.csv (used for EDA) -- source: /mnt/data/train.csv
- EDA_report.pdf -- generated report with plots and observations
- README.md -- this file

## Summary of EDA
- Dataset shape: (891, 12)
- Missing values: {'PassengerId': 0, 'Survived': 0, 'Pclass': 0, 'Name': 0, 'Sex': 0, 'Age': 177, 'SibSp': 0, 'Parch': 0, 'Ticket': 0, 'Fare': 0, 'Cabin': 687, 'Embarked': 2}
- Quick observations:
  - Survival counts: {0: 549, 1: 342}
  - Pclass distribution: {3: 491, 1: 216, 2: 184}
  - Sex distribution: {'male': 577, 'female': 314}
- Key insights:
  - Sex and Pclass are strong indicators of survival.
  - Age has missing values and should be imputed for modeling.
  - Fare is right-skewed; consider log transform.

## Interview Questions (brief answers)
1. **What is EDA and why is it important?**\
   Exploratory Data Analysis is the process of summarizing main characteristics of a dataset, often with visual methods. It helps find patterns, spot anomalies, check assumptions, and guide feature engineering and modeling choices.

2. **Which plots do you use to check correlation?**\
   Scatter plots, correlation matrix (heatmap), and pairwise plots (pairplot / scatter matrix).

3. **How do you handle skewed data?**\
   Apply transformations like log, sqrt, or Box-Cox; or use robust models that handle skewness. Also consider winsorizing or trimming outliers.

4. **How to detect multicollinearity?**\
   Use correlation matrices, Variance Inflation Factor (VIF), and check condition numbers of feature matrix.

5. **What are univariate, bivariate, and multivariate analyses?**\
   - Univariate: single variable analysis (histograms, boxplots).\
   - Bivariate: two variables (scatterplots, cross-tabulations).\
   - Multivariate: more than two variables (pairplots, PCA, multivariate regression).

6. **Difference between heatmap and pairplot?**\
   Heatmap (of correlations) shows aggregated correlation values between variables. Pairplot (scatter matrix) shows pairwise scatterplots and distributions for variable pairs, enabling visual inspection of relationships and distributions.

7. **How do you summarize your insights?**\
   Provide concise bullet points: main patterns, anomalies, recommended next steps (imputation, transforms, features), and potential model approaches.
