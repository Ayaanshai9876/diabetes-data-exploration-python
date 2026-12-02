# Diabetes Dataset Analysis using Pandas

This project demonstrates basic **data exploration, data quality checking, selection, and filtering** using Python and Pandas on a diabetes prediction dataset.

## Overview

The notebook works with a dataset containing 100,000 records and 9 columns. It explores the dataset structure, checks data quality, and performs different data selection and filtering operations.

## Topics Covered

### 1. Dataset Exploration
- Viewing first and last rows using `head()` and `tail()`
- Checking dataset dimensions using `shape`
- Displaying column names
- Inspecting data types using `dtypes`
- Dataset information using `info()`
- Statistical summary using `describe()`

### 2. Data Quality Checks
- Checking missing values using `isnull()`
- Checking duplicate records using `duplicated()`
- Counting unique values using `nunique()`
- Checking zero values in `blood_glucose_level` and `hypertension`

### 3. Data Selection
- Selecting a single column
- Selecting multiple columns
- Accessing rows using `iloc`

### 4. Data Filtering
- Filtering records based on age
- Applying multiple conditions
- Filtering patients above 65 by BMI
- Separating records based on the diabetes column

## Dataset Features

The dataset contains these 9 columns:

- `gender`
- `age`
- `hypertension`
- `heart_disease`
- `smoking_history`
- `bmi`
- `HbA1c_level`
- `blood_glucose_level`
- `diabetes`

## Technologies Used

- Python
- Pandas

## Installation

```bash
pip install pandas
```

## How to Run

1. Clone this repository.
2. Place `diabetes_prediction_dataset.csv` in the appropriate location.
3. Open `diabetes.ipynb` in Jupyter Notebook or Google Colab.
4. Run the cells sequentially.

**Note:** The notebook currently reads the CSV from `/content/diabetes_prediction_dataset.csv`. Update the file path if running locally.

## Project Structure

```text
diabetes-dataset-pandas-analysis/
│
├── diabetes.ipynb
├── diabetes_prediction_dataset.csv
└── README.md
```

## Learning Objective

To understand how Pandas can be used to explore datasets, inspect data quality, select columns, filter records, and access rows for data analysis.
