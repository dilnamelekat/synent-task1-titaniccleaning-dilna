# Titanic Data Cleaning Project

## Problem Statement

The Titanic dataset contains missing values and inconsistencies that must be cleaned before performing data analysis or machine learning. The goal of this project is to preprocess the dataset and prepare a clean version for further use.

## Dataset Details

* Dataset: Titanic Dataset
* Source: Kaggle
* File Used: train.csv

## Data Cleaning Steps

1. Loaded the dataset using Pandas.
2. Examined dataset structure and missing values.
3. Filled missing values in the Age column using the median.
4. Filled missing values in the Embarked column using the mode.
5. Removed the Cabin column due to a large number of missing values.
6. Removed duplicate records.
7. Converted Survived, Pclass, and Sex to categorical data types.
8. Saved the cleaned dataset as titanic_cleaned.csv.

## Results

### Before Cleaning

* Rows: 891
* Columns: 12
* Missing Values:

  * Age: 177
  * Cabin: 687
  * Embarked: 2

### After Cleaning

* Rows: 891
* Columns: 11
* Missing Values: 0

 ### Conclusion

The dataset was successfully cleaned and prepared for future exploratory data analysis and machine learning tasks.
