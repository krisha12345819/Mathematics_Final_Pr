# 📊 Employee Performance Analysis using Python

<div align="center">

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557c?style=for-the-badge&logo=python&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

### 📈 Data Science | Statistics | Workforce Insights

*A comprehensive statistical analysis of employee performance, promotion probability, and workforce productivity using Python.*

</div>

---


# 📌 Project Overview

Employee performance evaluation is essential for organizations to understand workforce productivity, improve management strategies, and identify promotion opportunities.

This project performs **statistical analysis and visualization** on an employee dataset to uncover patterns such as:

- Promotion probability
- Department-wise performance
- Salary vs performance relationship
- Employee productivity trends
- Distribution of performance scores

The project uses Python's data science ecosystem including **Pandas, NumPy, Matplotlib, and SciPy**.

---



# 📂 Dataset Description

Dataset File:

```
employee_performance.csv
```

The dataset contains the following columns:

| Column | Description |
|------|-------------|
| Employee_ID | Unique employee identifier |
| Department | Department name |
| Age | Age of employee |
| Salary | Annual salary |
| Projects_Completed | Number of projects completed |
| Working_Hours | Weekly working hours |
| Performance_Score | Performance score out of 100 |
| Promotion_Status | Whether promoted or not |

---

# 🧮 Statistical Techniques Used

This project applies several statistical concepts including:

### Measures of Central Tendency

- Mean
- Median
- Mode

### Measures of Dispersion

- Variance
- Standard Deviation
- Range

### Probability Analysis

Conditional probability for promotions:

```
P(Promotion | Performance Score > 80)
```

### Distribution Analysis

- Histogram
- Q-Q Plot
- Skewness
- Kurtosis

### Linear Algebra Application

- Correlation Matrix
- Relationship between salary and performance

---

# 📊 Exploratory Data Analysis

Example Python code used in the project:

```python
import pandas as pd

df = pd.read_csv("employee_performance.csv")

print(df.head())
print(df.describe())
```

This provides summary statistics such as mean, median, and standard deviation.

---

# 📉 Data Visualization

Visualization helps understand patterns within employee data.

### Boxplot

```python
import seaborn as sns
import matplotlib.pyplot as plt

sns.boxplot(x=df["Performance_Score"])
plt.title("Performance Score Distribution")
plt.show()
```
<tr>
    <td align="center"><strong>📦 Boxplot Analysis</strong></td>
  </tr>

<tr>
    <td><img src="./images/boxplot.png" width="400"/></td>
  </tr>

### Histogram

```python
plt.hist(df["Performance_Score"], bins=10)
plt.title("Performance Score Histogram")
plt.xlabel("Score")
plt.ylabel("Frequency")
plt.show()
```
<tr>
    <td align="center"><strong>📊 Performance Histogram</strong></td>
  </tr>

<tr>
    <td><img src="./images/hist_performance.png" width="400"/></td>
  </tr>


### Q-Q Plot

```python
import scipy.stats as stats

stats.probplot(df["Projects_Completed"], dist="norm", plot=plt)
plt.title("Q-Q Plot")
plt.show()
```
<tr>
    <td align="center"><strong>📉 Q-Q Plot (Projects)</strong></td>
  </tr>
  <tr>
    <td><img src="./images/qq_projects.png" width="400"/></td>
  </tr>

---


## 💡 Key Findings

| # | Insight | Value |
|---|---------|-------|
| 🏅 | Employees with Score **> 80** → Promotion chance | **27.0%** |
| 📉 | Employees with Score **≤ 80** → Promotion chance | **16.2%** |
| 🥇 | Department with **highest avg performance** | **HR** |
| 🔗 | Salary vs Performance Score correlation | **r = -0.035** |
| 📂 | Avg projects — **Promoted** employees | **12.3** |
| 📂 | Avg projects — **Non-promoted** employees | **11.2** |

---

# 📁 Project Structure

```
Employee Performance Analysis
│
├── employee_performance.csv
├── Performance.ipynb
├── boxplot.png
├── hist_performance.png
├── qq_projects.png
├── skeweness_kurtosis.png
└── README.md
```


---

## 🛠️ Tech Stack

- 🐍 **Python 3.10+**
- 🐼 **Pandas** — Data manipulation
- 🔢 **NumPy** — Numerical computing
- 📊 **Matplotlib / Seaborn** — Visualization
- 📐 **SciPy** — Statistical testing
- 📓 **Jupyter Notebook** — Interactive analysis


---



<div align="center">

Made with ❤️ and 📊 data
    
 Krisha Anghan

</div>