# Exploratory Data Analysis of Nigerian Car Prices

## Project Overview

This project performs an Exploratory Data Analysis (EDA) on a dataset containing car prices in Nigeria. The main goal is to clean, preprocess, and analyze the data to extract meaningful insights and prepare it for further machine learning tasks.

## Dataset

- **File:** `Nigerian_Car_Prices.csv`
- **Description:** Contains information about various cars, including make, year of manufacture, condition, mileage, engine size, fuel type, transmission, price, and build type.

## Steps Performed

### 1. Library Installation and Import

- Installed essential Python libraries: `pandas`, `numpy`, and `scikit-learn`.
- Imported these libraries for data manipulation and preprocessing.

### 2. Data Loading

- Loaded the dataset using `pandas.read_csv()`.
- Displayed the first and last few rows to understand the structure and contents.

### 3. Data Inspection

- Used `df.info()` to check data types and identify missing values.
- Displayed the length of the dataset and calculated the percentage of missing values per column.

### 4. Handling Missing Values

- Dropped unnecessary columns such as `Build` and `Unnamed: 0`.
- Filled missing values in:
  - `Mileage` with the mean value.
  - `Year of manufacture` with the median value.
  - `Condition` with the mode (most frequent value).

### 5. Handling Duplicates

- Identified duplicate rows using `df.duplicated()`.
- Displayed the number and details of duplicate rows.
- Removed duplicates from the dataset.

### 6. Outlier Removal

- Defined a custom function to calculate Z-scores and remove outliers from numerical columns.
- Applied this function to `Mileage` and `Price` columns to remove extreme values.
- Converted the `Price` column to numeric by removing commas and converting to float.

### 7. Encoding Categorical Variables

- Used `LabelEncoder` from `scikit-learn` to encode categorical columns: `Make`, `Condition`, `Fuel`, and `Transmission`.

### 8. Data Standardization

- Applied `StandardScaler` to standardize the `Mileage` and `Price` columns, ensuring they have a mean of 0 and standard deviation of 1.

## Final Output

- The cleaned and preprocessed DataFrame is ready for further analysis or machine learning tasks.
- All steps are documented in the notebook `DSML_01_(EDA).ipynb`.

## How to Run

1. Open the notebook `DSML_01_(EDA).ipynb` in Jupyter or VS Code.
2. Run each cell sequentially to reproduce the analysis and preprocessing steps.

## Key Learnings

- Data cleaning and preprocessing are crucial for reliable analysis.
- Handling missing values, duplicates, and outliers improves data quality.
- Encoding and standardization prepare data for machine learning models.

## Requirements

- Python 3.x
- pandas
- numpy
- scikit-learn

Install requirements using:

```bash
pip install pandas numpy scikit-learn
```

## Author

**Name:** Donald Chinazaekpere Ezenwa
**Email:** luxdeiofficial@gmail.com
**LinkedIn:** https://www.linkedin.com/in/donaldezenwa
**Affiliation:** Data Science of Nigeria (DSN)
