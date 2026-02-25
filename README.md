# Workforce-Data-Preprocessing-Pipeline
This project focuses on building a complete and reliable data preprocessing workflow for an employee dataset. The goal is to enhance data quality by addressing missing values, outliers, inconsistencies, and formatting issues, ensuring the dataset is ready for meaningful analysis and machine learning applications.

## 📂 Dataset
The dataset contains employee information with the following features:

Company

Age

Salary

Place

Country

Gender

## 🔍 1. Data Exploration
Loaded the dataset using Pandas and inspected its structure.

Displayed column names, unique values, and descriptive statistics.

Checked for missing values and duplicate rows.

## 🧹 2. Data Cleaning
Removed duplicate rows to maintain data integrity.

Identified missing values in Age, Salary, Company, and Place.

Replaced invalid age values (0 → NaN).

Filled missing values using:

Mean for numerical columns (Age, Salary)

Mode for categorical columns (Company, Place)

Checked for outliers using IQR; no salary outliers were detected.

## 📊 3. Data Analysis
Filtered employees with Age > 40 and Salary < 5000.

Visualized the relationship between Age and Salary using a line plot.

Counted employees by location and plotted the distribution.

## 🔠 4. Data Encoding
Applied Label Encoding to categorical features:

Company

Place

Country

Converted all categorical variables into numerical form for ML compatibility.

## 📏 5. Feature Scaling
Used three scaling techniques from Scikit‑learn:

MinMaxScaler → Created age_mm and salary_mm

StandardScaler → Created age_std and salary_std

(RobustScaler imported but not applied)

## 🛠️ Tech Stack
Python

Pandas

NumPy

Matplotlib

Seaborn

Scikit‑learn
