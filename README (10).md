# Customer Behaviour Statistics & Churn Analysis  
**Full Statistical Modelling, Hypothesis Testing, and Inference Project (2025)**

This project performs a complete statistical analysis of customer behaviour using Python.  
It focuses heavily on **statistical inference**, including hypothesis testing, distribution analysis, confidence intervals, and relationships between variables that influence churn, spending behaviour, and marketing campaign effectiveness.

The analysis is implemented in the notebook **`statistics_project.ipynb`**, using the dataset **`customer_behavior.csv`**.

---

## 1. Project Overview

The project investigates how different demographic and behavioural factors influence purchase activity and churn.  
It involves rigorous statistical methods—moving beyond descriptive analytics to make defensible, inference‑based conclusions supported by hypothesis testing.

The notebook includes:

- Cleaning and exploring a multi-variable customer dataset  
- Performing descriptive statistics and distribution checks  
- Conducting formal hypothesis tests: t‑tests, chi‑square tests, and ANOVA  
- Evaluating normality assumptions and using non-parametric alternatives when needed  
- Building confidence intervals using the Central Limit Theorem  
- Assessing churn patterns and campaign effectiveness  
- Producing data‑driven insights relevant for customer retention, pricing, and marketing strategy  

---

## 2. Dataset Description

The dataset contains the following columns:

- **CustomerID**  
- **Gender**  
- **Region**  
- **PurchaseAmount**  
- **ProductCategory**  
- **Churn (Yes/No)**  
- **CampaignGroup (A/B)**  

The dataset supports both **numerical** and **categorical** analysis, enabling multiple forms of statistical inference.

---

## 3. Methodology and Statistical Techniques Used

### **A. Descriptive Statistics**
The notebook begins with foundational exploratory analysis, computing:

- Means, medians, modes  
- Standard deviation and variance  
- Distribution shape using skewness and kurtosis  
- Boxplots and IQR-based outlier detection  

This establishes the statistical properties of `PurchaseAmount` before applying formal inference techniques.

---

### **B. Normality and Distribution Testing**

To justify the use of parametric tests, distribution checks are performed:

- **Histogram + KDE plots**  
- **Q-Q Plots**  
- **Shapiro–Wilk Test** for normality  
- Interpretation of skewness/kurtosis to determine whether data meets Gaussian assumptions  

This step ensures that hypothesis tests are valid and appropriately selected.

---

### **C. Hypothesis Testing**

A structured hypothesis testing framework is applied:

#### **1. Two-Sample t-test (Gender vs PurchaseAmount)**  
Evaluates if male and female customers differ significantly in their spending levels.  
The notebook defines:
- Null hypothesis (no difference in means)  
- Alternative hypothesis  
- Test statistic, p-values, and interpretation  

---

#### **2. ANOVA (PurchaseAmount Across Regions)**  
Tests whether spending differs across multiple geographical regions.  
Includes:
- ANOVA table output  
- Post-hoc interpretation (where relevant)  
- Validation of assumptions  

---

#### **3. Chi-Square Test (ProductCategory vs Churn)**  
Examines whether churn is associated with specific product categories.  
Includes:
- Contingency table  
- Expected frequencies  
- Chi-square statistic and significance analysis  

---

### **D. Campaign Performance Analysis (A/B Group)**

A comparison of **Campaign A** and **Campaign B** purchase behaviour:

- Group-wise mean comparison  
- Variance checks  
- Hypothesis testing to evaluate which campaign produced higher average purchases  

This provides insight into marketing effectiveness.

---

### **E. Confidence Interval Estimation**

A **95% confidence interval** is constructed for the population mean PurchaseAmount:

- Manual calculation using standard error  
- Interpretation of interval meaning  
- Justification using **Central Limit Theorem (CLT)**  

---

### **F. CLT Demonstration**

A simulated demonstration shows:

- Repeated random sampling from PurchaseAmount  
- Sampling distribution of sample means  
- Convergence of sample mean distribution to normality  

This validates the statistical basis for inference even if raw data is non-normal.

---

## 4. Key Insights from the Analysis

Based on the statistical work completed in the notebook:

1. **PurchaseAmount shows measurable skewness**, requiring distribution checks before selecting tests.  
2. **Gender-based spending differences** were tested using a formal t-test, providing evidence for or against behavioural variation.  
3. **Regional spending differences** were evaluated through ANOVA, identifying whether geography influences purchasing behaviour.  
4. **ProductCategory and Churn** display measurable dependency (tested via chi-square), highlighting segments at higher churn risk.  
5. **Campaign A vs B** comparison allowed assessing marketing effectiveness via statistical inference rather than simple averages.  
6. **The CLT validates the use of confidence intervals**, even with mild non-normality in raw PurchaseAmount data.  
7. **Outlier behaviour** was systematically identified using IQR and visualised through boxplots, supporting more robust decision-making.

---

## 5. Tools and Libraries Used

- **Python**  
- **Pandas**  
- **NumPy**  
- **SciPy**  
- **Matplotlib**  
- **Seaborn**  
- **Statistics module**  

---

## 6. Project Structure

```
.
├── statistics_project.ipynb     # Full analysis and code
├── customer_behavior.csv        # Dataset used
└── README.md                    # Project documentation
```

---

## 7. How to Run

Install the required dependencies:

```bash
pip install pandas numpy scipy matplotlib seaborn
```

Open the notebook:

```bash
jupyter notebook statistics_project.ipynb
```

Ensure the dataset is in the same directory.

---

## 8. Author

**Amal Thomas**  
BSc (Hons) Artificial Intelligence (2025)  
Statistical Modelling & Data Analysis

---

This README reflects the actual work performed in the notebook, with detailed emphasis on **statistical inference**, **hypothesis testing**, and **methodological reasoning**.
