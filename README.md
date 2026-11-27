# Student Performance Factors Analysis — Project Documentation

This document serves as the project documentation for the Exploratory Data Analysis (EDA) and Data Cleaning pipeline executed on the Student Performance Factors dataset.

---

## 1. Project Overview
The goal of this project is to explore and analyze various factors affecting students' exam scores. By identifying key drivers such as parental involvement, hours studied, school type, and teacher quality, this analysis aims to provide actionable educational insights.

---

## 2. Dataset Overview
* **Source:** `StudentPerformanceFactors.csv`
* **Dimensions:** 6,607 records and 20 columns
* **Target Feature:** `exam_score` (continuous numeric)

---

## 3. Analytical Workflow & Pipeline

### Phase 1: Exploratory Data Analysis (EDA)
* **Data Integrity Checks:** Inspected dataset dimensions, verified column types, and summary statistics.
* **Distribution of Target:** Analyzed the distribution of `exam_score` using histograms and a frequency polygon.

### Phase 2: Missing Value Treatment
* Detected missing values in: `Teacher_Quality`, `Parental_Education_Level`, and `Distance_from_Home`.
* **Imputation Strategy:** Replaced missing values in each categorical column with its respective mode.

### Phase 3: Outlier Detection
* Applied the **Interquartile Range (IQR)** method to numeric columns.

### Phase 4: Data Cleaning & Normalization
* Stripped leading/trailing whitespaces, converted headers to lowercase, and replaced spaces with underscores.
* Normalized categorical string values to lowercase.

### Phase 5: Feature Relationship Analysis
* **Correlation Analysis:** Plotted a correlation heatmap for numerical attributes to evaluate dependencies.
* **Bivariate Analysis:** Investigated the relationship of `parental_involvement` and `attendance` with `exam_score`.

---

## 4. Key Insights
* **Attendance:** Shows a strong positive correlation (~0.58) with exam scores.
* **Hours Studied:** Shows a solid positive correlation (~0.45) with exam scores.
* **Parental Involvement:** Students with high parental involvement score slightly higher on average (~68.1) compared to students with low parental involvement (~66.3).
