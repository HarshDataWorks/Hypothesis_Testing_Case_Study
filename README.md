# Basic Statistics & Hypothesis Testing: Five Business Case Studies (Python)

A statistics project in Python that applies hypothesis testing and exploratory analysis to **five real-world business problems**: peer-to-peer lending, manufacturing price quotes, a residential treatment facility, software job prioritisation and an outdoor film-series customer survey. Every problem is tested at a **5% significance level (alpha = 0.05)** and ends with a plain-language business recommendation.

**Author:** Harsh Kumar Sharma
**Tools:** Python, pandas, NumPy, SciPy (`scipy.stats`), Matplotlib, Seaborn, Jupyter Notebook

---

## Table of Contents
1. [Case Studies at a Glance](#case-studies-at-a-glance)
2. [Datasets](#datasets)
3. [Results Summary](#results-summary)
4. [Problem 1: Lending Club Interest Rates](#problem-1-lending-club-interest-rates)
5. [Problem 2: Price Quotes from Two Experts](#problem-2-price-quotes-from-two-experts)
6. [Problem 3: Treatment Facility Reengineering](#problem-3-treatment-facility-reengineering)
7. [Problem 4: Job Priority and Completion Time](#problem-4-job-priority-and-completion-time)
8. [Problem 5: Film on the Rocks Customer Survey](#problem-5-film-on-the-rocks-customer-survey)
9. [Repository Contents](#repository-contents)
10. [How to Run](#how-to-run)
11. [Skills Demonstrated](#skills-demonstrated)

---

## Case Studies at a Glance

| # | Business domain | Question | Statistical methods |
| :-: | :--- | :--- | :--- |
| 1 | Peer-to-peer lending | What drives the interest rate? (4 hypotheses) | Pearson correlation, Welch's two-sample t-test, one-way ANOVA |
| 2 | Manufacturing pricing | Do two pricing experts quote different prices? | Paired t-test |
| 3 | Residential treatment facility | Did a reengineering programme reduce behavioural problems? | Independent two-sample t-tests |
| 4 | Software project management | Do high-priority jobs finish faster? | One-way ANOVA with an outlier-sensitivity check |
| 5 | Event marketing | How satisfied are patrons, why, who are they and where should ads go? | Descriptive profiling, correlation, ANOVA |

## Datasets

The project uses five datasets. **They are not included in this repository.** They were provided as part of my data analyst training and are not mine to redistribute. The notebook expects the files in the same folder as the notebook.

| File | Problem | Size | Contents |
| :--- | :-: | :--- | :--- |
| `LoansData.csv` | 1 | 2,500 loans, 14 columns | Loan amount, interest rate, loan length, purpose, FICO range, home ownership, income and more |
| `Price_Quotes.csv` | 2 | 12 orders | One price from each expert (Barry, Mary) for the same 12 orders |
| `Treatment_Facility.csv` | 3 | 20 months | Before/after label, employee turnover, temporary removals (TRFF), critical incidents (CI) |
| `Priority_Assessment.csv` | 4 | 642 jobs | Days to complete and priority level (High, Medium, Low) |
| `Films.csv` | 5 | 330 surveys | Satisfaction and venue ratings, demographics, how the patron heard about the series |

### Data preparation highlights
- Interest rates and debt-to-income ratios were stored as text (for example `8.90%`) and were converted to numbers.
- The FICO range label (for example `735-739`) was converted to a numeric midpoint so scores can be compared.
- Survey labels in `Films.csv` mixed numeric codes and text, and contained a typo, so they were standardised.
- Multi-select survey answers (for example `2,5`) were split so that every media mention is counted.

## Results Summary

| Problem | Question | Test | Result | Decision (alpha = 0.05) |
| :--- | :--- | :--- | :--- | :--- |
| 1a | Loan amount vs. interest rate | Pearson correlation | r = +0.337, p = 2.41e-67 | Reject H0 |
| 1b | Loan length (36 vs. 60 months) vs. interest rate | Welch's t-test | t = -21.96, p = 3.60e-84 | Reject H0 |
| 1c | Interest rate across 14 loan purposes | One-way ANOVA | F = 7.48, p = 1.19e-14 | Reject H0 |
| 1d | FICO score vs. home ownership | One-way ANOVA | F = 32.40, p = 1.28e-14 | Reject H0 |
| 2 | Barry vs. Mary average quote | Paired t-test | t = 2.52, p = 0.0284 | Reject H0 |
| 3 | Reengineering effect: critical incidents / removals / turnover | Independent t-tests | p = 0.121 / 0.012 / 0.094 | Removals: reject H0. Incidents and turnover: fail to reject |
| 4 | Completion days across priority levels | One-way ANOVA | F = 1.81, p = 0.164 | Fail to reject H0 |
| 5 | Satisfaction, drivers, profile, media | Correlation, ANOVA, EDA | Parking r = 0.52, Signage r = 0.38, Cleanliness r = 0.35 (p < 0.001) | Venue factors are linked to satisfaction |

*H0 = null hypothesis. "Reject H0" means the data show a statistically significant effect.*

---

## Problem 1: Lending Club Interest Rates

**Business problem:** Lending Club is a peer-to-peer lending platform. Four hypotheses about what affects the interest rate on a loan are tested.

### 1a. Does the interest rate vary with the loan amount?
The claim was that larger loans carry lower rates. The data say the opposite: there is a significant **positive** correlation (r = +0.34, p < 0.001), so larger loans carry **higher** rates on average, which is consistent with greater risk exposure for lenders.

![Loan amount vs interest rate](images/p1a_loan_amount_vs_interest_rate.png)

### 1b. Does the loan length affect the interest rate?
Yes. **60-month loans average 16.41%** versus **12.12% for 36-month loans**, a gap of 4.29 percentage points (Welch's t-test, p < 0.001).

![Interest rate by loan length](images/p1b_interest_rate_by_loan_length.png)

### 1c. Does the interest rate differ by loan purpose?
Yes (ANOVA, p < 0.001). **Moving (13.62%), debt consolidation (13.59%) and house (13.45%)** loans carry the highest average rates; **renewable energy (9.88%), major purchase (10.80%) and educational (11.01%)** carry the lowest.

![Average interest rate by loan purpose](images/p1c_avg_interest_rate_by_loan_purpose.png)

### 1d. Is FICO score related to home ownership?
Yes (ANOVA, p < 0.001). Borrowers with a **mortgage (713.7)** or who **own** their home (708.6) have higher average FICO scores than **renters (702.1)**, which supports the business hypothesis.

![FICO score by home ownership](images/p1d_fico_by_home_ownership.png)

---

## Problem 2: Price Quotes from Two Experts

**Business problem:** Two pricing experts, Mary and Barry, each quoted the same 12 orders independently. Is there a difference in their average quote? Because both quoted the same orders, each order is a matched pair, so a **paired t-test** is used.

**Result:** There is a significant difference (t = 2.52, p = 0.0284). **Barry quotes $9.58 more per order on average** ($124.33 vs. Mary's $114.75) and quoted higher than Mary on 8 of the 12 orders.

**Recommendation:** Standardise the quoting guidelines or pricing sheet to reduce expert-to-expert variation.

![Price quotes: Barry vs Mary](images/p2_price_quotes_barry_vs_mary.png)

---

## Problem 3: Treatment Facility Reengineering

**Business problem:** A residential treatment facility ran a reengineering programme (shorter shifts, more staff involvement, a larger activities budget, a new performance system and stricter behavioural expectations). Data from 13 months before and 7 months after the programme are compared on three measures using independent two-sample t-tests.

| Measure | Before | After | p-value | Significant? |
| :--- | :-: | :-: | :-: | :-: |
| Critical incidents (CI) | 53.89% | 23.35% | 0.1209 | No |
| Temporary removals (TRFF) | 20.54% | 9.23% | 0.0123 | **Yes** |
| Employee turnover | 11.74% | 18.69% | 0.0936 | No |

**Interpretation:**
- **Temporary removals fell significantly**, which is strong evidence of improvement on this measure.
- **Critical incidents more than halved on average**, but the result is not statistically significant. The "before" months vary a lot (standard deviation 48.7%) and there are only 7 "after" months, so more post-programme data is needed to confirm it.
- **Turnover rose on average** (not significant at 5%), so management should monitor staff retention.

![Treatment facility: before vs after reengineering](images/p3_treatment_facility_prior_vs_post.png)

---

## Problem 4: Job Priority and Completion Time

**Business problem:** A software developer split projects into prioritised jobs, expecting high-priority jobs to finish faster than medium, and medium faster than low. A one-way ANOVA on 642 jobs checks this, with a second run after capping extreme values (1st to 99th percentile) to test sensitivity to outliers.

**Result:**
- On the raw data the difference is **not significant** (F = 1.81, p = 0.164).
- After capping outliers it becomes borderline significant (p = 0.0471), but the averages show the system is **not working as intended**: **High-priority jobs (3.02 days raw) are not faster than Medium-priority jobs (2.50 days)**. Only Low-priority jobs (4.23 days) take longer.
- **Priority inflation:** 326 of 642 jobs (51%) are tagged High, which dilutes the meaning of the label.

**Recommendation:** Tighten the criteria for assigning High priority.

![Job completion time by priority](images/p4_job_completion_time_by_priority.png)

---

## Problem 5: Film on the Rocks Customer Survey

**Business problem:** The promoters of a summer outdoor film series surveyed 330 patrons at three screenings. Four questions are answered.

### 5a. How satisfied are patrons?
Very satisfied: **94.8% rated the experience Good (48.8%) or Excellent (46.0%)**, with a mean score of 1.62 on a 1 to 5 scale where 1 is Excellent.

![Overall satisfaction](images/p5a_overall_satisfaction.png)

### 5b. Which factors are linked to satisfaction?
All three venue factors are significantly linked to satisfaction (p < 0.001): **parking (r = 0.52)** is the strongest, then **signage (r = 0.38)** and **cleanliness (r = 0.35)**. Age, income, gender, marital status and the movie shown have no significant link. **Improving parking and directional signage is the biggest lever.**

![Correlation matrix](images/p5b_satisfaction_correlation_matrix.png)

### 5c. Who attends?
The typical patron is **single (69.5%)**, **female (64.5%)**, **aged 13 to 30 (53.4%)** and from a household earning **under $50,000 (45.2%)**. The second-largest age group is 31 to 60 (35.7%).

![Demographic profile](images/p5c_patron_demographic_profile.png)

### 5d. Where should the series be advertised?
**Word of mouth (71.8%)** is by far the main way patrons found out, followed by the **website (13.9%)**, television (7.1%), radio (5.3%) and newspaper (4.3%).

**Recommendation:** Put the advertising budget into the website and digital or social channels (matching the 13 to 30 audience) and pair them with referral or group-ticket incentives to amplify word of mouth.

![Media discovery channels](images/p5d_media_discovery_channels.png)

---

## Repository Contents

| File / folder | Description |
| :--- | :--- |
| `Basic_Statistics_Hypothesis_Testing.ipynb` | Full analysis: data cleaning, hypotheses, tests, charts, decisions and business conclusions for all five problems |
| `Hypothesis_Testing_Case_Study_Brief.pdf` | Project brief: the five business problems and data descriptions (written in my own words) |
| `images/` | The 11 charts produced by the notebook, used in this README |
| `.gitignore` | Keeps dataset files out of version control |

## How to Run

1. Clone or download this repository.
2. Install the requirements:
   ```bash
   pip install pandas numpy scipy matplotlib seaborn jupyter
   ```
3. Place your own copies of the five CSV files (`LoansData.csv`, `Price_Quotes.csv`, `Treatment_Facility.csv`, `Priority_Assessment.csv`, `Films.csv`) in the same folder as the notebook. The `.gitignore` stops them from being committed.
4. Open and run the notebook:
   ```bash
   jupyter notebook Basic_Statistics_Hypothesis_Testing.ipynb
   ```

The notebook is saved with all outputs, so the results can be read on GitHub without running anything.

## Skills Demonstrated

- Framing business questions as null and alternative hypotheses
- Choosing the right test: Pearson correlation, Welch's t-test, paired t-test, independent t-test, one-way ANOVA
- Cleaning messy data (text-formatted numbers, mixed labels, multi-select answers)
- Checking whether a result holds up (outlier sensitivity in Problem 4)
- Reading statistical significance in business terms, including results that contradict the original claim (1a) or are not significant (3, 4)
- Data visualisation with Matplotlib and Seaborn
