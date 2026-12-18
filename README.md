# titanic_EDA_analysis
Titanic of EDA analysis

# Exploratory Data Analysis (EDA)

## Objective
Extract insights from data using visual and statistical exploration.

## Dataset
Titanic dataset (Kaggle, train.csv): 891 passengers, 12 columns.

## Tools Used
Python, Pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook

## Files in this Repository
| File | Description |
|---|---|
| train.csv | Titanic dataset |
| Titanic_EDA.ipynb | Jupyter notebook with code, charts and observations |
| Titanic_EDA_Report.pdf | PDF report of the findings |

## What I Did
1. Checked the data with info(), describe() and value_counts()
2. Found missing values (Age, Cabin, Embarked) with a heatmap
3. Univariate analysis: histograms and countplots
4. Bivariate analysis: survival by Sex, Class and Embarked, boxplots, scatterplot
5. Multivariate analysis: correlation heatmap and pairplot
6. Handled skewed data (Fare) with a log transform
7. Created a family size feature
8. Wrote an observation under every visual

## Key Findings
1. Only about 38% of the 891 passengers survived.
2. Sex was the strongest factor: about 74% of women survived compared to about 19% of men.
3. Survival fell with class: about 63% in first class and 24% in third class.
4. Fare is highly right skewed with outliers; a log transform reduces the skew.
5. Age has 20% missing values and Cabin has 77% missing values.
6. Small families survived more than people travelling alone or in very large families.

## Interview Questions
1. **What is EDA and why is it important?** Exploring data with charts and statistics to find patterns, outliers and errors before modelling.
2. **Which plots check correlation?** Heatmap, scatterplot and pairplot.
3. **How do you handle skewed data?** Log or square root transform, Box-Cox, or treat outliers.
4. **How do you detect multicollinearity?** Correlation heatmap and VIF (above 5 to 10 is a problem).
5. **Univariate, bivariate, multivariate?** One variable (histogram), two variables (scatterplot), more than two (pairplot, heatmap).
6. **Heatmap vs pairplot?** A heatmap shows correlation numbers as colors; a pairplot shows scatterplots for every pair of columns.
7. **How do you summarize insights?** Pick the 3 to 5 key findings and support each with a number and a chart.
