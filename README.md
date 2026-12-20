# SmartCart Segmentation System

## Overview
SmartCart Segmentation System is a machine learning and data analysis project built in Python that processes retail customer records—covering demographics, household structure, tenure, and spending habits—to segment customers into distinct behavioural groups.

## Tech Stack
- **Language:** Python
- **Data Manipulation:** Pandas
- **Visualisation:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-learn *(e.g., StandardScaler, PCA, K-Means / Hierarchical Clustering)*
- **Environment:** Jupyter Notebook / VS Code

## Dataset
- **File:** `smartcart_customers.csv` *(excluded from this repository)*
- **Size:** 2,240 customer records across 22 initial columns, including birth year, education, marital status, income, children at home, enrolment date, recency, category-wise spending (wines, fruits, meat, fish, sweets, gold), purchase channels (deals, web, catalogue, store), complaints, and campaign response.

## Project Workflow
1. **Data Inspection & Missing Value Imputation**
   - Checked dataset shape (`2240 × 22`) and missing values.
   - Imputed 24 missing entries in the `Income` column using the column median.
2. **Feature Engineering**
   - **`Age`:** Calculated from `Year_Birth` (`2026 - Year_Birth`).
   - **`Customer_Tenure_Days`:** Parsed `Dt_Customer` (`dayfirst=True`) and computed days since joining relative to the latest enrolment date in the dataset.
   - **`Total_Spending`:** Summed expenditure across all six product categories (`MntWines`, `MntFruits`, `MntMeatProducts`, `MntFishProducts`, `MntSweetProducts`, and `MntGoldProds`).
   - **`Total_Children`:** Combined `Kidhome` and `Teenhome`.
   - **`Education`:** Grouped into three tiers—`Undergraduate` (`Basic`, `2n Cycle`), `Graduate` (`Graduation`), and `Postgraduate` (`Master`, `PhD`).
   - **`Living_With`:** Simplified `Marital_Status` into `Partner` (`Married`, `Together`) and `Alone` (`Single`, `Divorced`, `Widow`, `Absurd`, `YOLO`).
3. **Feature Cleanup**
   - Dropped 12 redundant/identifier columns (`ID`, `Year_Birth`, `Marital_Status`, `Kidhome`, `Teenhome`, `Dt_Customer`, and the 6 individual `Mnt*` columns), producing `df_cleaned` with 15 features.
4. **Outlier Detection & Exploratory Data Analysis**
   - Generated a Seaborn pairplot to inspect feature distributions, relationships, and extreme outliers (such as unrealistic `Age` or `Income` values).
5. **Encoding, Scaling & Customer Clustering**
   - *(Update this section with your final steps: e.g., outlier filtering, encoding categorical features, feature scaling with `StandardScaler`, PCA, and selecting optimal clusters `k` via Elbow Method / Silhouette Score.)*

   | Cluster | Customer Profile | Key Traits |
   | :---: | :--- | :--- |
   | **Cluster 0** | *e.g., High-Income Big Spenders* | *High income, high total spending, fewer children* |
   | **Cluster 1** | *e.g., Budget-Conscious Families* | *Moderate income, lower spending, more children* |
   | **Cluster 2** | *e.g., Moderate / Occasional Shoppers* | *Average income and mid-range spending* |