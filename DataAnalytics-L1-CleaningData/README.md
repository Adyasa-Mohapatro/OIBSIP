**Data Cleaning – Titanic Dataset**



Project Overview:

This project focuses on cleaning and preparing the Titanic passenger dataset using Python and Pandas. The objective is to identify and handle missing values, check duplicate records, examine categorical consistency, detect potential outliers, and verify data types.



Dataset Information:

\- Dataset: Titanic Passenger Dataset

\- Original records: 891

\- Original columns: 12

\- Cleaned records: 891

\- Cleaned columns: 11



Tools and Technologies:

\- Python

\- Pandas

\- NumPy

\- Matplotlib

\- Seaborn

\- Jupyter Notebook



Data Cleaning Steps:



1\. Data Inspection-

\- Examined dataset dimensions, column names, data types, and summary statistics.

\- Identified missing values and duplicate records.



2\. Missing Value Treatment-

\- Filled missing Age values using the median.

\- Filled missing Embarked values using the mode.

\- Dropped Cabin because approximately 77.10% of its values were missing.



3\. Duplicate Checking-

\- Checked for duplicate records.

\- No duplicate rows were found.



4\. Categorical Data Inspection-

\- Examined Name, Sex, Ticket, and Embarked.

\- No unnecessary categorical standardisation was required.



5\. Outlier Detection-

\- Used the Interquartile Range (IQR) method.

\- Identified potential outliers in Age, SibSp, Parch, and Fare.

\- Retained flagged values because they could represent valid passenger information.



6\. Data Type Verification-

\- Checked numerical and categorical column types.

\- All remaining data types were appropriate.



Before and After Cleaning:



| Metric | Before | After |

|---|---:|---:|

| Rows | 891 | 891 |

| Columns | 12 | 11 |

| Missing Values | 866 | 0 |

| Duplicate Rows | 0 | 0 |



Final Outcome:

The dataset was successfully cleaned and exported as `titanic\_cleaned.csv`. All remaining missing values were handled, and all 891 passenger records were retained.



Project Files:

\- `data/titanic.csv` – Original dataset

\- `output/titanic\_cleaned.csv` – Cleaned dataset

\- `01\_Data\_Cleaning.ipynb` – Complete analysis and cleaning process

