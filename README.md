# Dataset Summary

This phase of the project focuses on selecting and preparing a dataset for future machine learning modeling. The dataset was loaded using Pandas and examined to understand its structure, data types, and overall quality.

Data cleaning steps included handling missing values, removing duplicates, correcting inconsistencies, and identifying potential noisy data to ensure reliability. Exploratory Data Analysis (EDA) was performed using Matplotlib and Seaborn to visualize feature distributions, detect outliers, analyze correlations between numerical variables, and examine relationships between categorical features and the target variable.

The insights gained from EDA help guide future modeling decisions, including feature selection, encoding methods, scaling strategies, and addressing potential multicollinearity or class imbalance. 

The dataset 'healthcare-dataset-stroke-data.csv' is based on "Healthcare Stroke Prediction" that has a large number of features like demographics, health and lifestyle of patients in relation to stroke occurrences.

# Data Cleaning Steps

The dataset underwent several preprocessing steps in order to clean the data prior to the analysis. In the first step, missing data entries were found to exist in dataset, and the bmi attribute was then inputed with the median. The median was used to replace missing values for bmi, since bmi is likely to contain extreme or outlier values. As such, the use of the median will provide an estimated value that is reasonable and will also help preserve the total number of rows in the dataset. In the second step, duplicate records were checked and eliminated to ensure that each record in the dataset represents a different person. This is important so that analysis does not produce biased results.
Finally, the dataset was evaluated for noisy or inaccurate data based on realistic clinical constraints. For example, age values were constrained to fall in a reasonable range from 0 through 100 years, while BMI and average glucose level values were constrained to be greater than zero, and were further constrained to be within ranges that are clinically acceptable. Any values that did not meet these constraints were assigned as missing, and subsequently imputed to maintain consistent data, and to enhance the quality of the dataset in general.

# Exploratory Data Analysis (EDA)

Several visualizations were made to get a better understanding of the data set:

Key Visualizations:
- Bars displaying the distribution of strokes
- Histograms for numeric values
- Box plots to look for outliers
- Scatter plot (Age vs. Average Glucose Level)
- Correlation matrix for all numeric value pairs

# Key Findings:
- Dataset is unbalanced. There are many more non-stroke cases than stroke cases.
- Age has an impact on stroke. Stroke occurs more often among older people.
- Elevated average glucose level appears more often among stroke cases.
- Numeric features like BMI & glucose have outliers.
- All but one or two numeric features show a low to moderate correlation.

# Challenges Encountered and Solutions

There were several challenges experienced throughout the Data Preparation and Exploration stage. The first was missing values for the BMI attribute. Median Imputation was used to address this so that the data would remain stable and as unbiased as possible. There was also an imbalance of the Target Variable as there were many more cases where a stroke did not occur compared to cases where a stroke did occur. This imbalance was recognized at the beginning of Exploratory Analysis and will be addressed in future modeling by use of relevant evaluation metrics and strategies to balance the data. In addition, the data included Outliers and possibly Noisy Values in numeric attributes such as BMI and Average Glucose Level. Box plots and Validation Checks were utilized to identify these issues. Scaling and Realistic value constraints were used to handle these issues instead of eliminating or deleting the records in order to preserve important information.
