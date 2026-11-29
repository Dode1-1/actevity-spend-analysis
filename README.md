# 2323 CIS Group Lab Project: Activity & Spend Analysis

## Objective & Research Question
Analyze how total spend, average spend per person, and activity levels (`act_level`) vary across activity groups after data cleaning, transformation, and aggregation.

## Data Source
Public sample dataset (`tips.csv`) loaded directly via URL in the notebook, with no confidential or restricted data included.

## Preparation & Analysis Steps
1. Inspected dataset shape, data types, missing values, and summary statistics.
2. Cleaned duplicates and invalid/missing records, then applied **transformation** (`total_spend`, `spend_per_person`, `act_level`) and **aggregation** by `activity`.
3. Generated three labeled visualizations and saved them under `outputs/figures/`.

## How to Reproduce
Open `notebooks/analysis.ipynb` in Google Colab or Jupyter, restart the runtime/kernel, and select **Run all**.

## Team Contributions (4 Sections)
* **Overview & Data Understanding:** Environment setup, loading the dataset via URL, and inspecting shape, data types, missing values, and descriptive statistics.
* **Data Cleaning & Transformation:** Removing duplicate or invalid rows and creating derived columns (`total_spend`, `spend_per_person`, and `act_level`).
* **Data Aggregation & Export:** Grouping records by `activity`, calculating totals and averages (`activity_summary`), and exporting analysis-ready data files.
* **Visualizations, Reproducibility & Repository:** Creating three labeled visualizations with interpretations, verifying full notebook execution, organizing the GitHub repository, and preparing the presentation.
