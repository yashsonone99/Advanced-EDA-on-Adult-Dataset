# 🧠 Advanced Exploratory Data Analysis (EDA) on Adult Dataset  

## 💡 Project Overview  
This project performs a **comprehensive Exploratory Data Analysis (EDA)** on the **UCI Adult Income Dataset**, aiming to understand the relationship between demographic factors and income levels.  

The notebook walks through each phase — from **data cleaning, preprocessing, visualization, feature engineering, to outlier detection and predictive power analysis** — preparing the dataset for advanced machine learning tasks.

---

## 🎯 Objectives  
- Perform detailed **data cleaning** and handle missing values  
- Conduct **univariate and bivariate analyses**  
- Visualize relationships using advanced **Seaborn and Matplotlib** plots  
- Apply **feature engineering** to create meaningful attributes  
- Detect and handle **outliers** using Isolation Forest  
- Compute **Predictive Power Score (PPS)** for non-linear insights  

---

## ⚙️ Technologies Used  
- **Python** 🐍  
- **Pandas**, **NumPy** — Data manipulation  
- **Matplotlib**, **Seaborn** — Visualization  
- **Scikit-learn** — Machine Learning utilities (Isolation Forest)  
- **PPSCore** — Predictive Power Score analysis  

---

## 📁 Files Included  
| File Name | Description |
|------------|-------------|
| `EDA2.ipynb` | Complete Jupyter notebook with all analyses |
| `adult_with_headers.csv` | Cleaned version of the UCI Adult dataset |
| `README.md` | Project documentation |

---

## 📊 Key Analyses  
- **Data Cleaning & Preprocessing:** Replaced missing values, standardized column names, and removed duplicates  
- **Univariate Analysis:** Histograms and count plots for feature distribution  
- **Bivariate Analysis:** Boxplots and countplots showing relationships between features and income  
- **Correlation Heatmap:** Identified linear relationships among numerical variables  
- **Outlier Detection:** Applied Isolation Forest to remove anomalous data points  
- **Predictive Power Score (PPS):** Revealed hidden non-linear dependencies  

---

## 📈 Visualizations  
- Distribution plots for numeric features  
- Count plots for categorical variables  
- Boxplots comparing `income` with `age`, `education_num`, and `hours_per_week`  
- Correlation heatmap of numerical features  
- PPS Heatmap showing both linear & non-linear dependencies  

*(Upload colorful, clear screenshots from your output here to make it visually engaging!)*

---

## 🚀 How to Run  
1. Clone the repository  
   ```bash
   git clone https://github.com/<your-username>/Advanced-EDA-on-Adult-Dataset.git
   cd Advanced-EDA-on-Adult-Dataset
