[README_online_store_ab_test.md](https://github.com/user-attachments/files/27325735/README_online_store_ab_test.md)
# 🛒 A/B Test Evaluation — Online Store

**Statistical evaluation of a conversion optimization experiment to determine whether a product change should be permanently adopted.**

---

## 📌 Project Overview

This project analyzes the results of an A/B test run on an e-commerce platform to determine whether a proposed change produces a statistically significant improvement in conversion rate and average order value. The analysis includes outlier detection, hypothesis testing, and a final business recommendation.

---

## 🎯 Business Question

> *Does the change introduced in Group B meaningfully improve conversion — and should it replace the current version?*

---

## 🔬 Methodology

1. **Exploratory Data Analysis** — Reviewed order distributions, cumulative metrics, and group behavior over time
2. **Outlier Detection & Removal** — Identified anomalous users skewing results and reran tests on the cleaned dataset
3. **Hypothesis Testing** — Compared conversion rates and average order size between groups using statistical tests
4. **Business Interpretation** — Translated statistical results into a clear, actionable recommendation

---

## 📊 Key Results

### Conversion Rate
| Metric | Result |
|--------|--------|
| p-value (after outlier removal) | **0.0069** |
| Significance level (α) | 0.05 |
| Statistically significant? | ✅ Yes |
| Conversion uplift (Group B vs A) | **+18.9%** |

> The improvement held after removing outliers, confirming the effect is real and not driven by anomalies.

### Average Order Size
| Metric | Result |
|--------|--------|
| Statistically significant difference? | ❌ No |

> Group B did not produce larger individual orders — but the higher probability of purchase explains its greater cumulative revenue.

### Revenue Impact
Even without a change in average order size, the increase in purchase probability drives measurably higher total revenue for Group B, making the business case clear.

---

## ✅ Recommendation

**Stop the test. Adopt Group B as the new standard.**

The data shows a consistent, statistically robust improvement in conversion rate (+18.9%, p = 0.0069) that is not explained by outliers or random variation. There is sufficient evidence to conclude that the implemented change positively impacts user purchasing behavior.

---

## 🛠️ Tools & Libraries

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat&logo=scipy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557c?style=flat)

- **Python** — data processing and statistical testing
- **Pandas** — data cleaning, grouping, and cumulative metric computation
- **SciPy** — Mann-Whitney U test and proportion z-test
- **Matplotlib** — cumulative conversion and revenue visualizations

---

## 📁 Project Structure

```
online-store-ab-test/
│
├── online_store_ab_test.ipynb  # Main analysis notebook
├── data/
│   ├── orders.csv              # Order-level data
│   └── visits.csv              # Visit and group assignment data
└── README.md
```

---

## 👩‍💻 Author

**Mónica Arango**  
Data Analyst & Psychologist  
[LinkedIn](https://www.linkedin.com/in/monica-arango-ba271737a) · [Portfolio](https://monicaarangobyte.github.io) · [GitHub](https://github.com/monicaarangobyte)
