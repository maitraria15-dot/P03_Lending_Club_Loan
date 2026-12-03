# Complete Guide to the 15 Core Types of Data & Business Analysis

## Part 1: The 4 Overarching Analytics Pillars

| Pillar | Core Question | Key Techniques Included |
| :--- | :--- | :--- |
| **1. Descriptive Analytics** | *What happened?* | Trend, Waterfall, Cohort/Vintage, Segmentation, Pareto |
| **2. Diagnostic Analytics** | *Why did it happen?* | Root Cause/Driver, Funnel, Roll Rate, Variance |
| **3. Predictive Analytics** | *What will happen next?* | Survival Analysis, Churn & Default Scoring (ML Models) |
| **4. Prescriptive Analytics** | *What should we do?* | Sensitivity / What-If, A/B Testing, Market Basket, Attribution |

---

## Part 2: All 15 Common Analysis Types

| No. | Analysis Type | Core Question It Answers | Practical Example (Lending Club / Business) |
| :--- | :--- | :--- | :--- |
| 1 | **Cohort (Vintage) Analysis** | How do groups with the same starting point perform over time? | Comparing default curves of 2016 loans vs. 2018 loans at Month 12. |
| 2 | **Waterfall (Bridge) Analysis** | What exact step-by-step additions and subtractions explain the change from Start A to End B? | Tracking row counts dropped at each data-cleaning filter, or stepping from Gross Revenue to Net Profit. |
| 3 | **Funnel Analysis** | Where do users or applications drop off in a multi-step sequence? | Tracking loan applicants from *Applied* → *Verified* → *Approved* → *Funded*. |
| 4 | **Trend (Time-Series) Analysis** | How is a single metric moving over days, months, or years? | Plotting average interest rates or total loan volume issued per quarter. |
| 5 | **Segmentation (Cluster) Analysis** | What distinct subgroups exist inside our population? | Grouping borrowers by credit tier (`Grade A` vs. `Grade E`) or income brackets. |
| 6 | **Root Cause / Driver Analysis** | *Why* did a metric spike or drop, and which variables drive it? | Identifying why `Charged Off` rates jumped (e.g., high `dti` combined with low `fico_range_low`). |
| 7 | **Variance (Actual vs. Budget) Analysis** | How did actual performance compare against expected targets or forecasts? | Comparing predicted portfolio default losses against actual charge-offs. |
| 8 | **RFM / Churn & Retention Analysis** | Who is most valuable, and who is likely to leave or default? | Scoring customers by **R**ecency, **F**requency, and **M**onetary value, or predicting loan default/prepayment. |
| 9 | **Roll Rate (Transition) Analysis** | What percentage of accounts move from one delinquency stage to a worse one? | Tracking how many loans move from *Current* → *30 Days Late* → *60 Days Late* → *Charged Off*. |
| 10 | **Survival (Time-to-Event) Analysis** | *When* is an event likely to happen, not just *whether* it happens? | Estimating how many months it takes before a borrower defaults or prepays a loan early. |
| 11 | **Sensitivity / What-If Analysis** | How much does our outcome change if one key input or assumption shifts? | Simulating how portfolio losses change if interest rates rise by 2% or unemployment spikes. |
| 12 | **Pareto (80/20) Analysis** | Which small subset of causes drives the majority of the impact? | Finding which 20% of loan purposes or grades account for 80% of total default losses. |
| 13 | **A/B Testing (Hypothesis / Uplift Analysis)** | Did a specific change actually cause a statistically significant improvement? | Testing whether offering a lower interest rate to Grade B borrowers increases acceptance without raising defaults. |
| 14 | **Market Basket (Association) Analysis** | Which products, features, or actions frequently happen together? | Discovering which financial products (e.g., personal loan + credit card consolidation) borrowers use together. |
| 15 | **Attribution Analysis** | Which marketing channel or touchpoint deserves credit for a conversion? | Measuring whether a loan applicant converted via email, search ads, or partner referrals. |

# Complete Guide to Statistical Tests for Data Analysis

## Part 1: Quick Decision Cheat Sheet (Which Test Should I Pick?)

| Goal / Data Type | Parametric (Normal Data) | Non-Parametric (Skewed / Outliers / Ranks) |
| :--- | :--- | :--- |
| **Compare 1 sample to a known benchmark** | One-Sample t-Test / Z-Test | Wilcoxon Signed-Rank Test |
| **Compare 2 independent groups** | Independent Two-Sample t-Test (Welch's) | Mann-Whitney U Test |
| **Compare 2 paired/before-after groups** | Paired t-Test | Wilcoxon Signed-Rank Test |
| **Compare 3+ independent groups** | One-Way ANOVA | Kruskal-Wallis Test |
| **Compare 3+ repeated/paired groups** | Repeated-Measures ANOVA | Friedman Test |
| **Test relationship between 2 numeric variables** | Pearson Correlation ($r$) | Spearman Rank Correlation ($\rho$) |
| **Test relationship between 2 categorical variables** | Chi-Square Test ($\chi^2$) / Fisher's Exact | Chi-Square Test ($\chi^2$) / Fisher's Exact |

---

## Part 2: All 14 Core Statistical Tests Explained

### Group A: Comparing Averages / Medians Across Groups

| No. | Test Name | Data Requirement | What It Checks | Lending Club / Business Example |
| :--- | :--- | :--- | :--- | :--- |
| 1 | **Z-Test** | Numeric, Normal, Large sample ($n > 30$) with known population variance | Compares a sample mean against a known population mean or compares two proportions. | Testing whether the default rate (proportion) of Q3 loans differs significantly from Q2 loans. |
| 2 | **One-Sample t-Test** | Numeric, Normal, small/medium sample | Checks if the average of one group differs from a fixed target value. | Testing if the average FICO score of approved borrowers differs from a target benchmark of `700`. |
| 3 | **Independent Two-Sample t-Test (Welch's)** | Numeric, Normal, 2 unrelated groups | Compares the means of two separate groups (Welch's version handles unequal variances). | Comparing average interest rate (`int_rate`) between `Fully Paid` and `Charged Off` loans. |
| 4 | **Paired t-Test** | Numeric, Normal, same subjects measured twice | Compares before-and-after measurements on the exact same group. | Comparing a borrower's credit utilization (`revol_util`) before and 6 months after debt consolidation. |
| 5 | **Mann-Whitney U Test** | Numeric/Ordinal, **Skewed / Outliers**, 2 unrelated groups | Non-parametric alternative to the 2-sample t-test; compares distributions/medians. | Comparing **`annual_inc`** or **`dti`** between `Fully Paid` and `Charged Off` loans (best choice for skewed income data). |
| 6 | **Wilcoxon Signed-Rank Test** | Numeric/Ordinal, **Skewed**, 2 paired/before-after groups | Non-parametric alternative to the paired t-test. | Testing median change in borrower balances before and after a policy change. |
| 7 | **One-Way ANOVA (F-Test)** | Numeric, Normal, 3+ unrelated groups | Checks if *at least one* group mean differs across 3 or more categories. | Comparing average `int_rate` across all 7 Lending Club loan grades (`Grade A` through `Grade G`). |
| 8 | **Kruskal-Wallis Test** | Numeric/Ordinal, **Skewed**, 3+ unrelated groups | Non-parametric alternative to One-Way ANOVA. | Comparing median **`annual_inc`** across `home_ownership` types (`MORTGAGE`, `RENT`, `OWN`). |

---

### Group B: Testing Relationships Between Categorical Variables

| No. | Test Name | Data Requirement | What It Checks | Lending Club / Business Example |
| :--- | :--- | :--- | :--- | :--- |
| 9 | **Chi-Square Test of Independence ($\chi^2$)** | 2 Categorical variables (large sample, expected count $\ge 5$ per cell) | Checks if two categorical variables are related or completely independent. | Testing whether `loan_status` (`Fully Paid` vs. `Charged Off`) depends on `grade` or `verification_status`. |
| 10 | **Fisher's Exact Test** | 2 Categorical variables (small sample sizes) | Exact probability test used when any cell in a contingency table has fewer than 5 observations. | Testing default rates across rare loan purposes (like `renewable_energy` or `educational`) with small counts. |

---

### Group C: Testing Correlation, Normality & Variance Assumptions

| No. | Test Name | Data Requirement | What It Checks | Lending Club / Business Example |
| :--- | :--- | :--- | :--- | :--- |
| 11 | **Pearson Correlation Test ($r$)** | 2 Continuous numeric variables (linear relationship, no extreme outliers) | Measures the strength and direction of a **linear** relationship ($-1$ to $+1$). | Measuring linear correlation between `loan_amnt` and monthly `installment`. |
| 12 | **Spearman Rank Correlation ($\rho$)** | 2 Numeric or Ordinal variables (**skewed / non-linear monotonic**) | Measures monotonic rank correlation without being distorted by extreme outliers. | Measuring correlation between **`annual_inc`** and **`revol_bal`** (far safer than Pearson when income has `$5M+` outliers). |
| 13 | **Shapiro-Wilk / Kolmogorov-Smirnov Test** | 1 Numeric variable | Tests whether a feature follows a normal bell-curve distribution ($p < 0.05$ = non-normal/skewed). | Checking whether `dti` or `annual_inc` is normal before choosing between a **t-test** and **Mann-Whitney U**. |
| 14 | **Levene's Test** | Numeric across 2+ groups | Checks if different groups have equal variance (homoscedasticity). | Verifying whether variance in `int_rate` is equal across `Grade A` and `Grade G` before running standard ANOVA. |

---

## Part 3: How to Interpret Any Statistical Test Result
1. **Null Hypothesis ($H_0$):** Assumes *"no difference"* or *"no relationship"* exists (e.g., `Fully Paid` and `Charged Off` loans have the same median DTI).
2. **p-value (Threshold $\alpha = 0.05$):**
   * **$p < 0.05$:** Reject $H_0$ — the difference or relationship is **statistically significant** (unlikely due to random chance).
   * **$p \ge 0.05$:** Fail to reject $H_0$ — no statistically significant difference found.
3. **Practical Tip for Big Datasets (like Lending Club):** With 1M+ rows, almost every test will produce $p < 0.0001$ even for tiny differences—so always report **effect size** (like actual median difference or Cramér's V) alongside the p-value!
