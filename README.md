 📈 Product Growth Analytics: From RICE Prioritization to A/B Decision
 ## 📌 Project Overview

This project applies data-driven decision-making to product growth strategy through two main stages:

1\. **Hypothesis prioritization using ICE and RICE frameworks**

2\. **Full A/B experiment analysis with statistical validation**

The goal was to identify which growth initiatives should be prioritised and to determine whether an A/B test produced statistically significant performance differences.

---

## 🎯 Objectives

- Rank growth hypotheses using ICE and RICE

- Compare prioritisation strategies

- Analyse A/B test performance (Groups A vs B)

- Detect and handle outliers

- Apply statistical hypothesis testing

- Make a final data-driven business decision

---

# 🧠 Part 1 --- Hypothesis Prioritisation

## 📂 Dataset

`hypotheses_us.csv`

Each hypothesis includes:

- Reach

- Impact

- Confidence

- Effort

## 📊 Frameworks Used

### ICE Score

ICE = (Impact × Confidence) / Effort

Focuses on:

- Potential impact

- Level of certainty

- Implementation cost

### RICE Score

RICE = (Reach × Impact × Confidence) / Effort

Adds:

- Estimated number of affected users (Reach)

## 🔎 Key Insight

When Reach is introduced, the prioritisation ranking changes significantly.

Some hypotheses with moderate individual impact move to the top due to their large audience exposure.

### Conclusion (Part 1)

RICE provides a more strategic prioritisation framework for companies with a large user base, as it identifies initiatives with scalable impact.

---

# 🧪 Part 2 --- A/B Test Analysis

## 📂 Datasets

- `orders_us.csv`

- `visits_us.csv`

## 🔧 Data Preparation

- Normalised column names defensively

- Converted data types

- Removed users present in both groups

- Created daily and cumulative metrics

- Identified extreme outliers using:

  - 95th percentile

  - 99th percentile

- Filtered:

  - Extremely high-value orders

  - Heavy buyers (top 1%)

---

## 📊 Metrics Analysed

- Cumulative revenue

- Conversion rate

- Average Order Value (AOV)

- Relative differences between groups

---

## 📈 Statistical Testing

### Conversion Rate

Two-proportion Z-test:

- H0: pA = pB

- α = 0.05

### Average Order Value

Mann-Whitney U test:

- Non-parametric comparison

- Used due to skewed revenue distribution

Tests were performed:

- Before outlier removal

- After outlier removal

---

## 📌 Results

- No statistically significant difference in conversion rate (p > 0.05)

- No statistically significant difference in AOV (p > 0.05)

- Results remained consistent after filtering outliers

Revenue trends were similar across both groups.

---

# ✅ Final Decision

The A/B test does not provide sufficient statistical evidence to declare Group B superior to Group A.

Recommendation:

- Stop the test

- Conclude no significant performance difference

- Prioritise future experiments based on top RICE-ranked hypotheses

- Consider longer experiment duration or larger sample sizes

---

# 🛠️ Technologies Used

- Python

- pandas

- numpy

- matplotlib

- scipy

- statsmodels

# 📁 Repository Structure


├── notebooks/
│ └── growth_ab_analysis.ipynb
├── data/
│ ├── hypotheses_us.csv
│ ├── orders_us.csv
│ └── visits_us.csv
├── README.md


---

# 🔎 Core Competencies Demonstrated

- Growth hypothesis evaluation using ICE and RICE frameworks
- Experimental design validation and bias detection
- Statistical hypothesis testing (Z-test for proportions)
- Non-parametric testing (Mann–Whitney U)
- Outlier detection using percentile thresholds (P95 / P99)
- Cumulative metric tracking and performance monitoring
- Business-oriented decision reporting
- End-to-end experimentation workflow
---

## 💼 Business Value

This project demonstrates how structured prioritisation combined with rigorous statistical testing prevents biased decision-making and supports evidence-based product growth strategies.

---

### 👨‍💻 Author

Daniel Alves  
Business Management MSc  
Data Analytics | Product & Growth Analytics
