HR Analytics --Data Wrangling and Data Cleaning Project




Project Overview

This project focuses on cleaning and wrangling a messy real-world HR Analytics dataset obtained from Kaggle. The goal of the project was to identify and fix common data quality issues before analysis.

The dataset contains employee information such as:

education level
work experience
company size
training hours
job change behavior

Real-world datasets are rarely clean, so this project demonstrates the complete data wrangling workflow using Python and Pandas.

* Dataset Information

Dataset Used: HR Analytics Job Change Dataset

Dataset Source: Kaggle

The dataset contains employee demographic and professional information used to study job change behavior.


* Initial Dataset Exploration

The dataset was loaded into Jupyter Notebook using Pandas.

Initial exploration included:

checking dataset shape
viewing the first rows
reviewing data types
identifying missing values



Data Quality Issues Found

Several issues were discovered during exploration:

Missing values in multiple columns
Inconsistent string formats
Incorrect data types
Special text values such as >4 and never
Potential duplicate rows

These issues needed to be corrected before analysis.

Missing Value Analysis

The dataset was checked using:

df.isnull().sum()

Columns with missing values were identified and appropriate cleaning strategies were planned before applying any code.

Handling Missing Values


1. Mode Imputation for Categorical Columns

Categorical columns such as:

gender
education_level
company_size
company_type

were filled using the mode (most frequent value).


Mode is suitable for categorical variables because it preserves the most common category in the dataset.



* Final Outcome

After cleaning:

missing values were handled
data types were corrected
text values were standardized
duplicates were removed
the dataset became cleaner and more analysis-ready

The final dataset was more reliable for future statistical analysis and machine learning tasks.




* Key Learning Outcomes

Through this project, the following skills were demonstrated:

Data cleaning
Missing value handling
Data type conversion
String transformation
Duplicate removal
Data reshaping using pivot tables
Real-world data wrangling workflow
Conclusion

This project demonstrated the importance of cleaning messy real-world data before analysis and how different cleaning techniques can be applied depending on the type of data issue encountered.

* Proper data wrangling improves:

data quality
consistency
reliability
analytical accuracy




Author : Prestige
Date : Feb, 2026.


See You On The Next One!