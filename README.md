# 🛒 Market Basket Analysis using Association Rule Mining

> Bachelor's Thesis — Applied Data Science, Mahasarakham University (2025)

**Authors:** Nonthakorn Chueanak, Navapon Seeharee  
**Advisor:** Assoc. Prof. Dr. Panida Songram

---

## 📌 Overview

This project applies **Market Basket Analysis (MBA)** using **Association Rule Mining** to discover patterns of products frequently purchased together. The study compares the performance of two well-known algorithms — **Apriori** and **FP-Growth** — on two real-world grocery transaction datasets.

---

## 🎯 Objectives

1. Discover association rules between products in market basket data
2. Compare the performance of the Apriori and FP-Growth algorithms in terms of execution time and memory usage

---

## 📂 Datasets

| Dataset | Source | Records | Item Types |
|---------|--------|---------|------------|
| Market Basket Analysis Data | Kaggle (AHMET BAŞ, 2021) | 999 | 17 |
| Market Basket Analysis | Kaggle (nikesh Dubey, 2021) | 9,835 | 169 |

**Sample items (Dataset 1):** Apple, Bread, Butter, Cheese, Corn, Dill, Eggs, Ice Cream, Kidney Beans, Milk, Nutmeg, Onion, Sugar, Unicorn Cereal, Yogurt, Chocolate

---

## ⚙️ Methodology

```
Raw Data → Data Preparation → Apriori / FP-Growth → Performance Evaluation → Best Model
```

### 1. Data Preparation
- Removed irrelevant column (`Unnamed: 0`)
- Verified data integrity via bar chart visualization (Boolean matrix: TRUE/FALSE only)
- No missing values or anomalies found

### 2. Parameters
| Parameter | Value |
|-----------|-------|
| Minimum Support | 20% (0.20) |
| Minimum Confidence | 30% (0.30) |

### 3. Performance Metrics
- **Execution Time** (seconds)
- **Memory Usage** (megabytes)
- Results averaged over **5 runs** per configuration

---

## 📊 Results

### Association Rules Found (12 rules at Support ≥ 20%, Confidence ≥ 30%)

| Antecedent | Consequent | Support | Confidence |
|-----------|-----------|---------|-----------|
| Chocolate | Milk | 0.21 | 0.50 |
| Milk | Chocolate | 0.21 | 0.52 |
| Ice Cream | Butter | 0.21 | 0.50 |
| Butter | Ice Cream | 0.21 | 0.49 |
| Butter | Kidney Beans | 0.20 | 0.48 |
| Kidney Beans | Butter | 0.20 | 0.50 |
| Chocolate | Butter | 0.20 | 0.48 |
| Butter | Chocolate | 0.20 | 0.48 |
| Ice Cream | Chocolate | 0.20 | 0.49 |
| Chocolate | Ice Cream | 0.20 | 0.48 |
| Cheese | Kidney Beans | 0.20 | 0.50 |
| Kidney Beans | Cheese | 0.20 | 0.49 |

### Algorithm Performance Comparison

| Metric | Apriori | FP-Growth |
|--------|:-------:|:---------:|
| Execution Time | ✅ Faster | Slower |
| Memory Usage | ✅ Lower | Higher |
| Number of Rules | Equal | Equal |
| Rule Consistency | Identical | Identical |

> **Conclusion:** For small-to-medium datasets, **Apriori outperforms FP-Growth** in both speed and memory consumption, as FP-Growth incurs overhead from building the FP-Tree structure. Both algorithms produce identical association rules.

---

---

## 💡 Business Applications

| Application | Example |
|-------------|---------|
| **Product Placement** | Place Chocolate near Milk and Ice Cream to boost cross-sales |
| **Promotions** | "Buy Butter + Cheese — get a special discount" |
| **Recommendation System** | "Customers who bought X also bought Y" |
| **Inventory Management** | Stock frequently co-purchased items together to avoid shortages |

---

## 📚 References

1. Hermina C, Gopalakrishnan B, Balajishankar A. *Market Basket Analysis for a Supermarket*. IJMTE, 2022.
2. Sajwan I, Tripathi R. *Unveiling Consumer Behavior Patterns: A Comprehensive Market Basket Analysis for Strategic Insights*. CCICT, 2024.
3. Xie H. *Research and Case Analysis of Apriori Algorithm Based on Mining Frequent Item-Sets*. Open Journal of Social Sciences, 2021.
4. Lawal M, et al. *FP-Growth Algorithm: Mining Association Rules without Candidate Sets Generation*. 2024.
5. Hashad AA, et al. *Exploratory Analysis with Association Rule Mining Algorithms in the Retail Industry*. Malaysian Journal of Computing, 2024.
6. Liu H, Wang B. *An Association Rule Mining Algorithm Based on a Boolean Matrix*. Data Science Journal, 2007.

---

## 👥 Authors

| Name | GitHub |
|------|--------|
| Navapon Seeharee | [@NavaponS](https://github.com/NavaponS) |


---
