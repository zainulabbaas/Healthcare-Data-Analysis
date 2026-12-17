# 🏥 Healthcare Data Analysis

A data cleaning and analysis project on a hospital dataset of **55,500 patient records** using **Python and Pandas**. The project answers 18 questions, from first inspection through cleaning and feature engineering to analysis of billing and length of stay by medical condition.

---

## 📌 Project Overview

Real-world data is rarely clean. In this project I took a raw hospital dataset and:

1. **Explored** its structure, data types and missing values
2. **Cleaned** it by removing duplicates and invalid records and fixing text and date formats
3. **Engineered new features** such as length of stay, age group and a high-bill flag
4. **Analyzed** billing and hospital stay patterns across medical conditions

## 📂 Dataset

- **File:** `healthcare_dataset.csv`
- **Size:** 55,500 rows × 15 columns
- **Period:** admissions from May 2019 to May 2024
- **Missing values:** none

| Column | Description |
|---|---|
| `Name`, `Age`, `Gender`, `Blood Type` | Patient details |
| `Medical Condition` | Arthritis, Asthma, Cancer, Diabetes, Hypertension or Obesity |
| `Date of Admission`, `Discharge Date` | Hospital admission and discharge dates |
| `Doctor`, `Hospital`, `Room Number` | Treatment details |
| `Admission Type` | Type of admission (e.g. Emergency, Elective, Urgent) |
| `Insurance Provider`, `Billing Amount` | Billing details |
| `Medication`, `Test Results` | Treatment and test outcome |

## 🛠️ Tools & Libraries

- **Python 3**
- **Pandas**: data loading, cleaning, transformation and aggregation
- **Jupyter Notebook**

## ❓ Questions Answered

**Understanding the data**
1. Load the dataset
2. Summarize columns, non-null counts and data types
3. Display the first 5 rows
4. How many rows and columns are there?
5. What is the data type of each column?
6. Are there any missing values?
7. What are the unique medical conditions?
8. Select only Name, Age, Medical Condition and Billing Amount
9. Filter diabetic patients older than 50

**Data cleaning**

10. Remove duplicate rows
11. Remove invalid (negative) billing amounts
12. Standardize patient names to title case
13. Convert admission and discharge dates to datetime

**Feature engineering**

14. Create `Length of Stay` (discharge date minus admission date)
15. Create `Age Group` (Child, Teen, Adult, Senior)
16. Create `High Bill` (billing above the average)

**Analysis**

17. Find the top 10 patients by billing amount
18. Find the average billing and average length of stay for each medical condition

## 🧹 Data Cleaning Summary

| Step | Records affected |
|---|---|
| Duplicate rows removed | 534 |
| Negative billing amounts removed | 106 |
| **Clean dataset** | **54,860 records** |

Patient names were also converted to a consistent format (e.g. `jOhN sMiTh` → `John Smith`), and both date columns were converted from text to datetime so they could be used in calculations.

## 📊 Key Insights

- 🩺 **Six medical conditions** are evenly represented, with about 9,100–9,200 patients each.
- 💰 **The average bill is about 25,595**, and **half of all patients (50%)** are billed above this average.
- 🛏️ **Patients stay 15.5 days on average**, ranging from 1 to 30 days.
- 📈 **Obesity has the highest average bill (≈25,859)** and **Cancer the lowest (≈25,206)**. The gap between conditions is small (under 3%), so in this dataset the medical condition alone does not strongly drive cost or length of stay.
- 👥 **Adults (19–58) make up most patients (≈59%)**, followed by Seniors (≈40%). Ages range from 13 to 89, so there are no children in the data.
- ⚠️ **4,753 patients are diabetic and over 50**, a high-risk group worth tracking separately.

## 🔧 Techniques Used

- Exploratory data analysis (`info`, `head`, `shape`, `dtypes`, `isnull`, `unique`)
- Selecting columns and filtering rows with multiple conditions (`&`)
- Data cleaning: `drop_duplicates()`, filtering invalid values, `str.title()`
- Date handling with `pd.to_datetime()` and date arithmetic
- Feature engineering with custom functions and `apply()` with `lambda`
- Sorting with `sort_values()` and grouping with `groupby().agg()` using named aggregations

## 🚀 How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/<zainulabbaas>/<Healthcare-Data-Analysis>.git
   cd <Healthcare-Data-Analysis>
   ```
2. Install the required libraries:
   ```bash
   pip install pandas jupyter
   ```
3. Open the notebook:
   ```bash
   jupyter notebook Healthcare.ipynb
   ```
4. Run all cells (**Kernel → Restart & Run All**).

## 📁 Project Structure

```
├── healthcare_dataset.csv   # Raw hospital patient dataset
├── Healthcare.ipynb         # Notebook with questions, cleaning and analysis
└── README.md                # Project documentation
```

## 🔮 Future Improvements

- Add charts (Matplotlib / Seaborn) for billing and length of stay by condition, age group and admission type
- Compare billing across insurance providers and hospitals
- Analyze how test results relate to medical condition and medication
- Build an interactive dashboard with Streamlit or Power BI

## 👤 Author

**Zainul Abbas**
B.Tech Computer Science & Engineering, AKTU Lucknow
- GitHub:(https://github.com/zainulabbaas)
- LinkedIn:(https://linkedin.com/in/zainul-abbas-862517381/)

---

⭐ If you found this project useful, consider giving it a star!
