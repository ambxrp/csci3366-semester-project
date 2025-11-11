# Divorce Analysis: Exploratory Study on Marital Factors and Outcomes

## Introduction
Divorce represents a complex social phenomenon influenced by numerous interacting variables, including personal finances, communication quality, and demographic characteristics. Understanding the interplay of these elements is essential for sociological and behavioral research, as well as for developing informed counseling and policy interventions.

This study performs an exploratory data analysis (EDA) on a dataset of 5,000 marriage case studies. The objective is to examine how personal, financial, and relational factors relate to the likelihood of divorce. The analysis utilizes Python libraries such as **pandas** for data cleaning and manipulation, and **matplotlib** and **seaborn** for visualization.

By identifying which factors or patterns are most strongly associated with divorce, this project seeks to provide a data-driven foundation for understanding marital stability and dissolution.

---

## Objective
The primary goal of this analysis is to identify and visualize key factors that correlate with divorce outcomes. Specifically, the study aims to address the following questions:

1. What is the overall divorce rate within the dataset?
2. How do demographic variables such as `age_at_marriage`, `education_level`, and `marriage_duration_years` relate to divorce?
3. What is the impact of relational dynamics, including `communication_score`, `conflict_frequency`, and `trust_score`, on marital outcomes?
4. Do financial factors such as `combined_income` and `financial_stress_level` serve as strong indicators of divorce?
5. Which factors, or combinations of factors, demonstrate the strongest associations with divorce?

---

## Dataset
The dataset consists of **5,000 rows**, each representing a distinct marriage, and **22 columns** detailing demographic, relational, and financial variables. It is a **synthetic dataset**, designed to simulate realistic marriage scenarios while maintaining statistical and structural validity.

**Target variable:**
- `divorced`: A binary indicator where:
  - `1` indicates that the couple divorced  
  - `0` indicates that the couple remained married

The observed divorce rate within this dataset is approximately **40%**, meaning that about four out of every ten marriages ended in separation.

---

## Summary of Findings
**Financial Factors:**  
Monetary stress emerged as one of the most significant variables associated with divorce. Couples who divorced tended to report higher levels of **financial stress** than those who remained married, despite both groups having similar **combined incomes**. This finding suggests that perceptions of financial strain may be a more critical determinant of marital dissolution than absolute income levels.

**Relational Factors:**  
Several relationship-related variables exhibited strong associations with divorce. **Infidelity** was particularly influential: the divorce rate among couples where infidelity occurred was **48.6%**, compared to **38.3%** among those without such incidents. Couples who remained married generally displayed higher **communication scores**, indicating that open communication may serve as a protective factor. Conflict style also played a role, with the highest divorce rate (**42.6%**) found among couples categorized as having a *Passive* conflict style—higher even than those with aggressive or avoidant patterns.

**Demographic and Family Factors:**  
Demographic variables yielded mixed results. The number of children showed minimal influence on divorce rates for families with 0–5 children but increased substantially for families with six or more children. Education level demonstrated a non-linear trend: individuals with **PhDs** experienced the highest divorce rate (**45.5%**), while those with **no formal education** had the lowest (**34.6%**). In contrast, **age at marriage** did not appear to substantially affect the probability of divorce, as average ages were similar across both groups.

---

## Methodology
The analysis was conducted using **Python 3.x**, with the following libraries:
- **pandas** for data cleaning, transformation, and analysis  
- **matplotlib** and **seaborn** for visualization and exploratory plots  

All work was completed within a Jupyter Notebook environment to enable reproducibility and transparency of results.

---

## Key Insights
1. Divorce affects approximately 40% of marriages within this dataset.
2. Perceived financial stress is more predictive of divorce than income itself.
3. Infidelity and poor communication are strongly correlated with higher divorce likelihood.
4. Passive conflict resolution styles are linked to the highest divorce rates.
5. Education level shows a non-linear relationship with divorce, and family size above five children increases the risk significantly.

---

## Conclusion
This exploratory study reinforces the notion that marital outcomes are shaped by a combination of relational, financial, and demographic factors. The findings highlight that **subjective experiences**, such as perceived stress and communication quality, often outweigh purely objective measures such as income or age. While causality cannot be inferred from this analysis, the results provide valuable direction for future statistical modeling and sociological research into marital stability.

---

## Reproducibility
To reproduce the analysis:

1. Clone this repository:
   ```bash
   git clone https://github.com/ambxrp/csci3366-semester-project.git
   cd csci3366-semester-project
2. Create a virtual environment:
    ```bash
    python -m venv venv
    source venv/bin/activate
3. Install dependencies:
    ```bash
    pip install -r requirements.txt