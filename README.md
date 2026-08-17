# Waze User Churn — Statistical Analysis & Hypothesis Testing

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas)
![SciPy](https://img.shields.io/badge/SciPy-Statistical%20Analysis-8CAAE6?logo=scipy)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)
![Statistics](https://img.shields.io/badge/Statistics-Hypothesis%20Testing-green)
![Status](https://img.shields.io/badge/Project-Completed-success)

## 📌 Project Overview

This project is part of **Course 3 — The Power of Statistics** from the **Google Advanced Data Analytics Professional Certificate**.

The project uses a synthetic Waze user dataset to investigate whether there is a statistically significant difference in the average number of drives between users who access Waze using **iPhone** devices and users who access Waze using **Android** devices.

The analysis demonstrates how statistical methods can be used to move beyond simple observations and determine whether an apparent difference in data is statistically meaningful.

The project includes:

* Exploratory data analysis
* Descriptive statistics
* Group-level comparison
* Hypothesis formulation
* Two-sample hypothesis testing
* Welch's independent two-sample t-test
* Statistical interpretation
* Business recommendations
* Executive communication of findings

---

## 🎯 Business Problem

The Waze data team is working on a machine learning project designed to better understand and predict **user churn**.

As part of the project, leadership requested an analysis of user driving behavior based on device type.

The key business question was:

> **Do drivers who use an iPhone have the same average number of drives as drivers who use Android devices?**

Understanding whether device type is associated with differences in driving activity could help the Waze team identify potential differences in user behavior and determine whether device-specific user experience improvements may be necessary.

---

## 🔬 Research Question

> **Do drivers who open the Waze application using an iPhone have the same number of drives on average as drivers who use Android devices?**

The analysis focuses on:

* **Independent variable:** Device type (`iPhone` vs. `Android`)
* **Dependent variable:** Number of drives (`drives`)
* **Statistical method:** Independent two-sample t-test
* **Significance level:** α = 0.05

---

# 📊 Dataset

The project uses `waze_dataset.csv`, a synthetic dataset created for the Google Advanced Data Analytics Professional Certificate in partnership with Waze.

### Dataset dimensions

* **Rows:** 14,999
* **Columns:** 12
* **Observation unit:** Individual Waze user

### Variables

| Variable                  | Type    | Description                                            |
| ------------------------- | ------- | ------------------------------------------------------ |
| `label`                   | Object  | User retention/churn status                            |
| `sessions`                | Integer | Number of times a user opened the app during the month |
| `drives`                  | Integer | Number of driving occurrences of at least 1 km         |
| `device`                  | Object  | Device used to start a session                         |
| `total_sessions`          | Float   | Estimated total sessions since onboarding              |
| `n_days_after_onboarding` | Integer | Number of days since signup                            |
| `total_navigations_fav1`  | Integer | Total navigations to favorite place 1                  |
| `total_navigations_fav2`  | Integer | Total navigations to favorite place 2                  |
| `driven_km_drives`        | Float   | Total kilometers driven during the month               |
| `duration_minutes_drives` | Float   | Total driving duration in minutes                      |
| `activity_days`           | Integer | Number of days the user opened the app                 |
| `driving_days`            | Integer | Number of days the user drove at least 1 km            |

---

# 🧠 Analytical Approach

The project follows the **PACE framework**:

> **Plan → Analyze → Construct → Execute**

### Plan

Define the research question and determine the appropriate statistical method.

### Analyze

Explore the dataset and calculate descriptive statistics to compare driving behavior across device groups.

### Construct

Formulate the null and alternative hypotheses and perform a two-sample hypothesis test.

### Execute

Interpret the statistical results and communicate actionable insights to stakeholders.

---

# 📈 Exploratory Data Analysis

The `device` variable is categorical and contains two groups:

* `iPhone`
* `Android`

For the statistical analysis, the device categories were mapped to numerical values while preserving the original `device` column.

```python
map_dictionary = {
    'iPhone': 1,
    'Android': 2
}

df['device_type'] = df['device']
df['device_type'] = df['device_type'].map(map_dictionary)
```

The average number of drives was then calculated for each device group.

```python
df.groupby('device_type').agg(
    average_number_of_drives=('drives', 'mean')
)
```

### Average Number of Drives

| Device  | Average Drives |
| ------- | -------------: |
| iPhone  |  **67.859078** |
| Android |  **66.231838** |

At first glance, iPhone users appear to have a slightly higher average number of drives.

The difference is approximately:

**67.859 − 66.232 = 1.627 drives**

However, an observed difference in sample means does not automatically mean that a real difference exists in the underlying populations.

The next step was therefore to determine whether this difference was **statistically significant**.

---

# 🧪 Hypothesis Testing

## Hypotheses

The analysis used a two-sided hypothesis test.

### Null Hypothesis — H₀

> There is **no difference** in the average number of drives between iPhone and Android users.

Mathematically:

**H₀: μᵢₚₕₒₙₑ = μₐₙdᵣₒᵢd**

### Alternative Hypothesis — Hₐ

> There **is a difference** in the average number of drives between iPhone and Android users.

Mathematically:

**Hₐ: μᵢₚₕₒₙₑ ≠ μₐₙdᵣₒᵢd**

---

## Significance Level

The significance level was set to:

**α = 0.05**

This means that a p-value below 0.05 would provide sufficient statistical evidence to reject the null hypothesis.

---

# 🔬 Statistical Test

Because the analysis compares the means of two independent groups, an **independent two-sample t-test** was appropriate.

The analysis used **Welch's t-test**, which does not require the two groups to have equal population variances.

```python
iphone = df[df['device_type'] == 1]['drives']

android = df[df['device_type'] == 2]['drives']

stats.ttest_ind(
    a=iphone,
    b=android,
    equal_var=False
)
```

### Test Results

```text
Test statistic: 1.4635232068852353
p-value:        0.1433519726802059
```

Therefore:

* **t-statistic:** 1.4635
* **p-value:** 0.14335
* **Significance level:** 0.05

---

# ✅ Statistical Conclusion

The p-value is:

**0.14335 > 0.05**

Therefore, we **fail to reject the null hypothesis**.

### Conclusion

> There is **not sufficient statistical evidence** to conclude that the average number of drives differs between iPhone and Android users.

Although iPhone users had a slightly higher observed average number of drives, the difference was **not statistically significant** at the 5% significance level.

### Important distinction

The result does **not** prove that the two device groups have exactly identical behavior.

Instead, it means that the available sample does not provide sufficient evidence to conclude that their population means are different.

---

# 💼 Business Insights

The descriptive statistics initially suggested that iPhone users have a higher average number of drives:

* iPhone: **67.86**
* Android: **66.23**

However, hypothesis testing showed that this difference is not statistically significant.

Therefore, device type alone does not appear to provide strong evidence of a meaningful difference in the average number of drives.

This suggests that Waze should avoid implementing major device-specific product changes solely on the basis of this observed difference.

---

# 🚀 Recommendations & Next Steps

Based on the statistical findings, the following steps are recommended.

### 1. Investigate other behavioral factors

Explore whether variables such as:

* Number of sessions
* Activity days
* Driving days
* Total driving distance
* Driving duration
* Total sessions
* User tenure

have stronger relationships with driving behavior and churn.

### 2. Analyze churn directly

Since the broader project focuses on user churn, future analysis should investigate whether device type is associated with:

* Churn rate
* User engagement
* Session frequency
* Driving frequency
* Retention

A device may have little effect on the number of drives while still having an association with another user behavior.

### 3. Perform additional statistical tests

Additional hypothesis tests could investigate questions such as:

* Do churned and retained users have different average numbers of drives?
* Do iPhone and Android users have different average session counts?
* Do device groups have different average activity days?
* Do users with different engagement levels have different churn rates?

### 4. Consider controlled experiments

If product or interface changes are proposed, Waze could use controlled experiments or A/B testing to evaluate whether changes actually improve:

* User engagement
* Driving activity
* Retention
* User experience

### 5. Avoid overinterpreting the device difference

Because the current test did not identify a statistically significant difference, major device-specific UX changes should not be prioritized based solely on the average number of drives.

---

# 🛠️ Technologies & Tools

The project was completed using Python and the following tools and libraries:

| Tool / Library                     | Purpose                                                        |
| ---------------------------------- | -------------------------------------------------------------- |
| **Python**                         | Data analysis and statistical computing                        |
| **Pandas**                         | Data loading, manipulation, grouping, and descriptive analysis |
| **SciPy**                          | Hypothesis testing and statistical analysis                    |
| **Jupyter Notebook**               | Interactive analysis and documentation                         |
| **Google Advanced Data Analytics** | Course framework and methodology                               |

### Main Python libraries

```python
import pandas as pd
from scipy import stats
```

---

# 📁 Repository Structure

```text
waze-statistical-analysis/
│
├── Waze project lab.ipynb
│   └── Complete Python analysis, EDA, and hypothesis test
│
├── waze_dataset.csv
│   └── Synthetic Waze user dataset
│
├── Waze-executive-summary.pptx
│   └── Executive summary presenting findings and recommendations
│
└── README.md
    └── Project documentation
```

---

# ▶️ How to Run the Project

## 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/waze-statistical-analysis.git
```

Replace `YOUR_USERNAME` with your GitHub username.

## 2. Navigate to the project

```bash
cd waze-statistical-analysis
```

## 3. Install the required libraries

```bash
pip install pandas scipy jupyter
```

Alternatively, if you already have Anaconda installed, the required libraries may already be available.

## 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

## 5. Open the notebook

Open:

```text
Waze project lab.ipynb
```

Make sure `waze_dataset.csv` is located in the same directory as the notebook.

## 6. Run the notebook

Run the notebook cells sequentially to reproduce the analysis.

---

# 📋 Key Results at a Glance

| Metric                   |                Result |
| ------------------------ | --------------------: |
| iPhone mean drives       |           **67.8591** |
| Android mean drives      |           **66.2318** |
| Difference in means      |            **1.6272** |
| t-statistic              |            **1.4635** |
| p-value                  |           **0.14335** |
| Significance level       |              **0.05** |
| Statistical significance |                **No** |
| Decision                 | **Fail to reject H₀** |

### Final finding

> **The analysis did not find a statistically significant difference in the average number of drives between iPhone and Android users.**

---

# 📊 Statistical Interpretation

This project demonstrates an important principle in statistical analysis:

> **A difference observed in sample data does not necessarily represent a statistically significant difference in the population.**

The sample means differed by approximately **1.63 drives**, but the p-value of **0.14335** was greater than the chosen significance level of **0.05**.

Consequently, the observed difference could reasonably be attributed to sampling variation.

This is why hypothesis testing is valuable in data analytics: it provides a formal framework for determining whether an observed pattern has sufficient statistical evidence behind it.

---

# 🧩 Skills Demonstrated

This project demonstrates practical experience with:

### Data Analysis

* Loading CSV datasets with Pandas
* Inspecting structured datasets
* Creating derived variables
* Encoding categorical variables
* Grouping and aggregating data
* Calculating descriptive statistics
* Comparing population samples

### Statistics

* Research question formulation
* Null and alternative hypotheses
* Significance levels
* p-values
* Two-sample hypothesis testing
* Welch's t-test
* Statistical decision-making
* Interpretation of statistical results

### Data Communication

* Translating statistical findings into business insights
* Creating an executive summary
* Communicating results to non-technical stakeholders
* Developing data-driven recommendations

### Python

* Pandas
* SciPy
* Jupyter Notebook

---

# 🎓 Learning Context

This project was completed as part of:

**Google Advanced Data Analytics Professional Certificate**

**Course 3 — The Power of Statistics**

The project builds on statistical concepts including:

* Descriptive statistics
* Sampling
* Hypothesis testing
* Statistical significance
* t-tests
* p-values
* Business-oriented data interpretation

The project follows the **PACE (Plan, Analyze, Construct, Execute)** problem-solving framework.

---

# ⚠️ Dataset & Project Disclaimer

The dataset used in this project is **synthetic data created for educational purposes** as part of the Google Advanced Data Analytics Professional Certificate in partnership with Waze.

The analysis should therefore be considered a demonstration of statistical methodology rather than an analysis of real Waze user behavior.

All workplace scenario names used in the course are fictional.

---

# 📚 Project Deliverables

This repository contains the complete project deliverables:

### 🐍 Python Analysis

`Waze project lab.ipynb`

Contains:

* Data loading
* Data preparation
* Descriptive statistics
* Device grouping
* Hypothesis formulation
* Welch's two-sample t-test
* Statistical interpretation
* Business insights

### 📊 Executive Summary

`Waze-executive-summary.pptx`

Contains the stakeholder-facing summary of:

* Statistical methodology
* Hypothesis test results
* Key findings
* Business insights
* Recommended next steps

### 📄 Dataset

`waze_dataset.csv`

Contains the synthetic Waze user-level data used throughout the analysis.

---

# 🔑 Key Takeaway

The analysis initially showed that iPhone users had a slightly higher average number of drives than Android users.

However, the two-sample Welch's t-test produced a **p-value of 0.14335**, which is greater than the **0.05 significance level**.

Therefore:

> **There is insufficient statistical evidence to conclude that iPhone and Android users differ in their average number of drives.**

The recommended next step is to investigate other behavioral and engagement variables that may provide stronger evidence about the factors influencing user activity and churn.

---

## 👤 Author

**Heinn Htet Zan**

Computer Science | Data Science & Machine Learning

GitHub: [Koheinn](https://github.com/Koheinn)

LinkedIn: [Heinn Htet Zan](https://www.linkedin.com/in/heinn-htet-zan-040794291/)

Portfolio: [hhzportfolio.netlify.app](https://hhzportfolio.netlify.app)

---

## ⭐ If you found this project useful

Feel free to explore the notebook and executive summary to see the complete statistical analysis and how the results were translated into business recommendations.
