![License](https://img.shields.io/github/license/nalpako2027/cross_subject_fe_model_timss?style=for-the-badge)
![Last Commit](https://img.shields.io/github/last-commit/nalpako2027/cross_subject_fe_model_timss?style=for-the-badge)
![Python](https://img.shields.io/badge/python-%233670A0.svg?style=for-the-badge&logo=python&logoColor=ffdd54)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/orhan-kaplan-phd-5a4a84212/)

# <center> ✨ Separating Signal from Reverse Influence in Self-Reported Ratings: Within-Student Evidence on Perceived Instructional Clarity and Learning (TIMSS 2023 Longitudinal, Grades 8–9, Republic of Korea) </center>

📄 Read the [2-page Executive Summary](Executive_Summary.pdf).
---

## 1. 📝 Summary

This project asks whether students who perceive clearer instruction in a subject also learn more in that subject over one school year, and whether this differs by socioeconomic status (SES). It follows 4,410 Korean students from Grade 8 (2023) to Grade 9 (2024) and compares each student with themselves, across years and across mathematics and science.

**Main result:** perceived clarity shows no robust link to learning gains, and SES does not change this. Instead, students later rate instruction as clearer in the subject where they were already doing better. This suggests that ratings partly reflect past achievement.

---

## 2. 🎯 Objectives

### Business Case and Motivation

Organizations often use ratings to judge the people who provide a service: employees rate managers, customers rate support teams, students rate teachers. A positive link between ratings and results is easy to misread, for two reasons:

- **Confounding:** people who give higher ratings may differ in ability, motivation or resources.
- **Reverse influence:** people who are already doing well may give higher ratings *because* they are doing well.

This project shows a reusable way to separate these explanations: compare each unit with itself, remove everything it shares across two "products" (here, achievement scores in two school subjects), and then test whether past results predict later ratings.

### Research Questions

| # | Question |
|---|----------|
| RQ1 | Do students who perceive clearer instruction in a subject learn more in that subject between Grade 8 and Grade 9? |
| RQ2 | Does the clarity–achievement relationship differ by students' home educational resources (SES)? |
| RQ3 | Does the result hold up when we account for three alternative explanations: (a) achievement influencing how clear students perceive the instruction, rather than the reverse; (b) students' confidence in the subject; and (c) many students giving the highest possible clarity rating? |

### Hypotheses

| Hypothesis | Result |
|---|---|
| **H1.** Within-student gains in perceived clarity are positively associated with achievement growth in the same subject. | Not supported |
| **H2.** The association is larger for lower-SES students, following the argument that school characteristics can moderate the SES–achievement relation (Gustafsson et al., 2018). | Not supported |

### Technical Goals

1. Build a student × subject × wave panel that handles plausible values, replicate weights and missing data together.
2. Estimate a ladder of fixed-effects models and show what each added layer of control changes.
3. Test the assumptions where possible, especially strict exogeneity (Allison, 2009; Imai & Kim, 2019; Wooldridge, 2010), to judge how far the estimates support a causal interpretation.

---

## 3. 📂 Dataset

- **Source:** TIMSS 2023 Longitudinal International Database (IEA / TIMSS & PIRLS International Study Center, Boston College; Fishbein et al., 2026). The same students were assessed in Grade 8 (2023) and Grade 9 (2024).
- **Link:** <https://timss2023.org/longitudinal/data>
- **Files used:** student context (with achievement) and school context files, merged in notebook 01.
- **Data availability:** the data are free to download but are not included in this repository, because redistribution requires IEA's permission.

### Sample

| Country | Students | Used in the analysis |
|---|---:|---|
| Jordan | 7,051 | No |
| Republic of Korea | 4,410 | **Yes** |
| Sweden | 5,303 | No |
| **Total merged** | **16,764** | |

### Scope Decision: Korea Data only

Notebook 01 merges and weights all three Grade 8–9 countries. Only Korea is carried forward, because the design needs clarity to be measured in the same way across subjects *and* across years.

- **Jordan:** science clarity uses one general science scale in 2023 but four separate subject scales in 2024, so the change is not comparable.
- **Sweden:** science is taught and measured as separate subjects in both years, so science clarity is not the same type of measure as mathematics clarity.
- **Korea:** uses the same general mathematics and science scales in both years.

### Variables

| Role | Construct | TIMSS variable (2023 / 2024) | Missing % (2023 / 2024) |
|---|---|---|---|
| Outcome | Mathematics achievement (5 plausible values) | `BSMMAT11–15` / `BSMMAT21–25` | 0 / 0 |
| Outcome | Science achievement (5 plausible values) | `BSSSCI11–15` / `BSSSCI21–25` | 0 / 0 |
| Predictor | Perceived instructional clarity, mathematics | `BSBGICM` / `BSBLGICM` | 3.85 / 9.93 |
| Predictor | Perceived instructional clarity, science | `BSBGICS` / `BSBLGICS` | 3.99 / 10.09 |
| Moderator (2023 value) and M1 control (change) | SES: home educational resources scale | `BSBGHER` / `BSBLGHER` | 3.70 / 9.75 |
| Control, all models | Confidence in mathematics | `BSBGSCM` / `BSBLGSCM` | 4.60 / 10.61 |
| Control, all models | Confidence in science | `BSBGSCS` / `BSBLGSCS` | 5.01 / 10.52 |
| Control, M1 only | Digital self-efficacy | `BSBGSEC` / `BSBLGSEC` | 3.81 / 9.82 |
| Control, M1 only | Educational expectations | `BSBG07` / `BSBLG07` | 3.99 / 9.93 |
| Control, M1 only | School emphasis on academic success | `BCBGEAS` / `BCBLGEAS` | 2.90 / 16.85 |
| Design | Student weight, jackknife zone and replicate | `TOTWGT`, `JKZONE`, `JKREP` | 0 / 0 |

### Filtering and Preparation

- No Korean student was dropped. Three cases with extreme multivariate distances in 2024 were kept, because no clear gap separated them from the rest.
- Special missing codes were recoded, and missing values were imputed (Section 4.1).
- Achievement, clarity and confidence were standardized within subject, **pooled across both years**, so the growth from Grade 8 to Grade 9 is preserved. Coefficients read as the SD change in achievement per 1 SD of clarity.

---

## 4. 🔧 Methodology

### 4.1 Pipeline

1. **Merge and weight (notebook 01).** Merge student and school files, check the merge, and generate jackknife (JRR) replicate weights separately for each country (two replicates per sampling zone; 176 for Korea).
2. **Clean and impute (notebook 02).** Impute missing values in wide format with multiple imputation by chained equations and predictive mean matching (MICE-PMM), so that each year can inform the other (van Buuren, 2018). Settings: 25 imputed datasets, 10 burn-in iterations, 5 donors. A pilot run with 10 imputed datasets recommended a minimum of 19 (von Hippel, 2020), so 25 imputed datasets were generated. The diagnostics table in notebook 02 comes from this final run, not the pilot. Its highest recommended value is 8 because the fraction of missing information is estimated more precisely with 25 datasets than with 10. The function is available as a separate package: [mice_imputation_diagnostics_helper](https://github.com/nalpako2027/mice_imputation_diagnostics_helper).
3. **Reshape (notebooks 02 and 03).** Build a student × subject × wave stack with four rows per student (17,640 rows per imputed dataset).
4. **Estimate and combine (notebook 03).** Fit every model on 25 imputed datasets × 5 plausible values with the total student weight. Sampling variance comes from the replicate weights (Fishbein et al., 2024). Results are combined with nested multiple-imputation rules (Rubin, 2003; Weirich et al., 2014).

### 4.2 Specifications

**Why a cross-subject design?** Following the same student over time removes stable traits, but not things that change from one year to the next, such as motivation, home circumstances, or conditions on the test day. Because these can affect both clarity ratings and achievement, the observed link between the two may not be causal, or may be only partly causal. The cross-subject design addresses this by comparing mathematics and science within the same student and year: anything that affects both subjects equally cancels out. Between-subject variation has been used in the same way with TIMSS data to control for unobserved student traits in research on teaching practices (Schwerdt & Wuppermann, 2011). This makes the key causal assumption, that no omitted factor drives both clarity and achievement, more plausible. This design does not guarantee causality though. The main remaining threats are influences specific to one subject, such as a new mathematics teacher, and feedback from achievement to later ratings.


Each model removes more of the possible confounding than a simple comparison between students. In the equations, *i* is the student, *s* the subject and *t* the year. *Y* is achievement, *C* is perceived clarity, *K* is confidence, and *SES* is baseline (2023) SES. Δ means 2024 minus 2023. A **gap** is mathematics minus science for the same student. In every model, β is the clarity effect (RQ1) and γ shows whether it differs by SES (RQ2). A fixed baseline trait such as SES can still be used as a moderator in fixed-effects models, because its interaction with clarity varies within students (Allison, 2009). The cross-subject comparison follows Dee (2005), Schwerdt and Wuppermann (2011) and Lavy (2015).

| Model | Comparison | What it removes | What can still bias it |
|---|---|---|---|
| **M1** First difference, by subject | The same student and subject, 2024 vs. 2023 | Stable student traits in that subject | Anything that changes over time, beyond the controls |
| **M2** Cross-subject | The same student and year, mathematics vs. science | Everything shared across subjects in a year (ability, effort, home, school, test day) | Subject-specific factors, such as a lasting preference for mathematics |
| **M3** Double difference (**main model**) | The change in the student's mathematics–science gap | Everything in M2, plus stable student × subject differences | Subject-specific changes; feedback from achievement to clarity |
| **M4** Lagged cross-subject | The 2023 clarity gap and the 2024 achievement gap | Shared shocks; clarity is measured before the outcome | Selection on the 2023 achievement gap |

**M1, first difference within each subject**

```math
\Delta Y_{is} = \tau + \beta\,\Delta C_{is} + \gamma\,(\Delta C_{is} \times SES_i) + \delta\,\Delta K_{is} + \theta\,SES_i + \Delta x_i'\pi + \varepsilon_{is}
```

**M2, cross-subject model with student × wave fixed effects**

```math
Y_{ist} = \beta\,C_{ist} + \gamma\,(C_{ist} \times SES_i) + \delta\,K_{ist} + \lambda_{st} + (SES_i \times \lambda_{st}) + \alpha_{it} + \varepsilon_{ist}
```

**M3, double difference**

```math
\Delta(Y_{iM} - Y_{iS}) = \tau + \beta\,\Delta(C_{iM} - C_{iS}) + \gamma\,[\Delta(C_{iM} - C_{iS}) \times SES_i] + \delta\,\Delta(K_{iM} - K_{iS}) + \theta\,SES_i + \varepsilon_i
```

**M4, lagged cross-subject model**

```math
(Y_{iM} - Y_{iS})_{2024} = \tau + \beta\,(C_{iM} - C_{iS})_{2023} + \gamma\,[(C_{iM} - C_{iS})_{2023} \times SES_i] + \rho\,(Y_{iM} - Y_{iS})_{2023} + \delta\,(K_{iM} - K_{iS})_{2023} + \theta\,SES_i + \varepsilon_i
```

*x* is the vector of shared covariates (SES, digital self-efficacy, educational expectations, school emphasis on academic success). They appear only in M1, because the cross-subject contrast removes anything a student shares across subjects.

### 4.3 Assumptions Check

| Assumption | How it was checked | Result | Status |
|---|---|---|---|
| Linear clarity term | Residual plots for M3 | Bin means stay near zero | Satisfied |
| Constant residual variance | Residual plots for M3 | Even spread, no funnel shape | Satisfied |
| Approximately normal residuals | Q-Q plot for M3 | Skewness −0.08, excess kurtosis 0.30 | Satisfied |
| Clustered sample design | JRR replicate weights | Built into the standard errors | Addressed by design |
| Equal clarity effect in both subjects | Clarity × mathematics term in M2 | −0.001 | Satisfied |
| No distortion from the clarity ceiling | Students at the ceiling excluded | Estimates unchanged | Satisfied |
| **Strict exogeneity**: past achievement does not change later clarity (Wooldridge, 2010; Imai & Kim, 2019) | Feedback check (Section 5) | 0.164 SD when 2023 clarity is controlled | **Not clearly satisfied** |

![Figure 9. Residual diagnostics for the main model (M3)](figures/fig9_residuals_m3.png)

*Figure 9. Residual diagnostics for M3 (imputed dataset 1, plausible value 1).*

### 4.4 Reporting

- Effects are reported in standard deviation units with 95% confidence intervals.
- All four models are shown side by side. M3 is the main estimate because it is the most demanding within-student model.
- Every model is also estimated without confidence (except M4), because confidence may itself be an outcome of clear instruction and so a "bad control" (Angrist & Pischke, 2009).

---

## 5. 📊 Key Findings & Model Performance

### 5.1 Descriptive Results

**Table 1. Achievement and perceived clarity by SES group (weighted means)**

| SES group | Math 2023 | Math 2024 | Gain | Science 2023 | Science 2024 | Gain | Math clarity 2023 / 2024 | Science clarity 2023 / 2024 |
|---|---:|---:|---:|---:|---:|---:|:---:|:---:|
| Low | 543.0 | 553.6 | +10.6 | 503.6 | 511.4 | +7.8 | 9.86 / 9.98 | 9.89 / 9.94 |
| Medium | 600.1 | 609.5 | +9.3 | 547.8 | 556.6 | +8.8 | 10.15 / 10.29 | 10.02 / 10.14 |
| High | 632.0 | 636.6 | +4.6 | 576.0 | 583.8 | +7.9 | 10.34 / 10.36 | 10.26 / 10.20 |
| **All students** | **595.6** | **603.6** | **+8.0** | **545.5** | **553.7** | **+8.2** | **10.13 / 10.23** | **10.07 / 10.11** |

- **Achievement depends strongly on SES.** High-SES students score 83–89 points higher in mathematics and about 72 points higher in science.
- **Perceived clarity depends only weakly on SES.** The gap is less than half a scale point.
- **Many students give the highest clarity rating.** About 28–33% are at the scale maximum in each year. In at least one subject, 27.1% of high-SES and 18.5% of low-SES students are at the maximum in *both* years.
- **Clarity relates weakly to achievement even before any controls** (correlations below 0.2). Confidence relates more strongly (about 0.36 to 0.50).

![Figure 1. Perceived instructional clarity by SES group](figures/fig1_clarity_kde_by_ses.png)

*Figure 1. Distribution of perceived clarity by SES group. The dashed line is the scale maximum.*

![Figure 2. Mathematics and science clarity by SES group](figures/fig2_clarity_violin_by_ses.png)

*Figure 2. Mathematics and science clarity compared within each SES group.*

![Figure 3. Correlations among the analysis variables](figures/fig3_correlations.png)

*Figure 3. Weighted correlations among the analysis variables, 2023 and 2024.*

![Figure 4. Mean perceived clarity by SES group](figures/fig4_clarity_means_by_ses.png)

*Figure 4. Mean perceived clarity by SES group, with 95% confidence intervals.*

![Figure 5. Mean achievement by SES group](figures/fig5_achievement_means_by_ses.png)

*Figure 5. Mean achievement by SES group, with 95% confidence intervals.*

### 5.2 Main Models (RQ1 and RQ2)

**Table 2. Effect of perceived clarity on achievement, in SD units (n = 4,410)**

| Model | Clarity β (SE) | 95% CI | p | Clarity × SES γ (SE) | p |
|---|---:|:---:|---:|---:|---:|
| M1 First difference: mathematics | 0.003 (0.009) | −0.014, 0.020 | .742 | 0.002 (0.008) | .817 |
| M1 First difference: science | **0.036 (0.007)** | 0.021, 0.050 | <.001 | −0.001 (0.006) | .909 |
| M2 Cross-subject | 0.011 (0.009) | −0.006, 0.028 | .187 | −0.003 (0.008) | .683 |
| **M3 Double difference (main)** | −0.001 (0.008) | −0.017, 0.014 | .859 | 0.000 (0.007) | .980 |
| M4 Lagged cross-subject | 0.004 (0.013) | −0.021, 0.029 | .748 | −0.005 (0.009) | .526 |

- **RQ1: no robust effect of perceived clarity on learning.** The only significant estimate is M1 for science, the model that leaves the most confounding in. It shrinks to near zero once the cross-subject design removes what a student shares across subjects.
- **RQ2: no difference by SES.** The interaction is near zero in every model.
- **In practical terms,** moving a student from the 25th to the 75th percentile of perceived clarity (about 1.35 SD) goes with essentially no change in achievement in M3. The upper end of the 95% confidence interval implies at most about 1.9 TIMSS points in mathematics.

![Figure 6. Clarity estimates across models](figures/fig6_coefficient_plot.png)

*Figure 6. Clarity and clarity × SES estimates across the main and robustness models.*

![Figure 7. Marginal effect of clarity by SES](figures/fig7_marginal_effect_by_ses.png)

*Figure 7. Effect of clarity across the range of baseline SES (M2 and M3).*

### 5.3 Alternative Explanations (RQ3)

**Table 3. Feedback check: does the 2023 achievement gap predict the change in the clarity gap?**

| Version | Estimate (SE) | 95% CI | p |
|---|---:|:---:|---:|
| Without controlling the 2023 clarity gap | 0.052 (0.052) | −0.050, 0.154 | .321 |
| Controlling the 2023 clarity gap | **0.164 (0.039)** | 0.087, 0.241 | <.001 |

**Table 4. Robustness Checks**

| Check | Model | n | Estimate (SE) | 95% CI | p |
|---|---|---:|---:|:---:|---:|
| Without confidence | M1 Mathematics | 4,410 | 0.004 (0.009) | −0.014, 0.021 | .679 |
| Without confidence | M1 Science | 4,410 | **0.038 (0.007)** | 0.024, 0.052 | <.001 |
| Without confidence | M2 | 4,410 | **0.061 (0.010)** | 0.042, 0.080 | <.001 |
| Without confidence | M3 | 4,410 | 0.003 (0.008) | −0.012, 0.019 | .679 |
| Excluding students at the ceiling | M2 | 3,422 | 0.009 (0.010) | −0.010, 0.028 | .359 |
| Excluding students at the ceiling | M3 | 3,422 | 0.000 (0.008) | −0.016, 0.016 | .998 |
| Equal effect in both subjects (clarity × mathematics) | M2 | 4,410 | −0.001 (0.011) | −0.022, 0.021 | .960 |

- **(a) Reverse influence: suggestive evidence.** Among students with the same 2023 clarity gap, those who did better in one subject later rated its instruction as clearer. The evidence is not conclusive, because the uncontrolled estimate is not significant and the 2023 clarity gap is a noisy control.
- **(b) Confidence: overlaps with clarity.** Without confidence, the M2 estimate rises from 0.011 to 0.061, but M3 stays at zero. The M2 increase therefore likely reflects a stable view of oneself as "a math person" or "a science person".
- **(c) Ceiling: does not explain the result.** Excluding the 988 students at the maximum in both years in at least one subject does not change the conclusions.

---

## 6. 🧩 Business Questions & Key Insights

The first two answers come from this study. The third is a possible extension to other settings, not a finding.

- **Do higher clarity ratings go with better later performance, and is the gain largest for the least-advantaged group?**
  Not in these data. The estimate is near zero for all SES levels. One explanation is that instructional clarity itself contributes little to later performance. Another, equally plausible, is that student ratings do not fully capture how clear the instruction actually is. If this gap is wider among lower-SES students, a larger benefit for this group could remain hidden. Separating these explanations calls for additional measures of clarity, such as classroom observation, expert-scored lesson videos, or student ratings paired with teachers' own ratings.
- **Can ratings serve as a leading indicator of future performance?**
  Perceived clarity behaves more like a *lagging* indicator: it appears to follow past achievement more than it predicts future learning. Student ratings should not be used alone, or for high-stakes decisions, to judge teachers. They work better next to classroom observation and achievement growth.
- **How could the same design transfer to an employee, customer or store panel?**
  Any panel with two outcomes per unit could use it, for example one employee rated on two projects, or one customer using two product lines. Before a rating is used as a performance metric, the feedback check offers a simple test: do past results predict later ratings?

**What this does not mean:** clear teaching may still matter. The study tests students' *perceptions* of clarity, not clarity itself.

### Business Implications

These findings come from education, but the same risk may exist wherever people rate those who serve them. A customer whose problem was solved, or an employee who was just promoted, may give a higher rating because of that outcome. 
 
Ratings also raise a question of **construct validity**: whether a measure represents the construct it is meant to represent (Shadish, Cook, & Campbell, 2002). A customer's rating captures *perceived* service quality, which is not the same construct as the quality of the service itself. Relying on ratings as the only measure adds **mono-method bias**, because the result then partly reflects the rating method and not only the service. The same distinction applies to product ratings. 

Organizations that use ratings to evaluate people could take five steps:

- **Do not rely on ratings alone.** Pair them with evidence the rater does not control, such as quality-scored support calls, mystery shopper visits, or customer retention.
- **Use the average rating from others served by the same person,** so that one person's good or bad outcome has little influence. This does not remove bias shared by the whole group, so it works best together with independent evidence.
- **Compare perspectives.** A large gap between a manager's self-rating and the team's rating is a reason to look closer, not proof that either is right.
- **Use alternative measurement and evaluation methods.** Score specific behaviors with a standard rubric, collect ratings before the outcome is known, and, where possible, test a change such as manager coaching with a randomized pilot (A/B test).
- **Check for reverse causality before using a rating as a performance metric.** Test whether past results predict later ratings, and measure growth from each person's own starting point.
---

## 7. ⚙️ Requirements

Python with the packages below.

![Python](https://img.shields.io/badge/Python-3.13.9-blue?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-2.3.3-blue?logo=pandas&logoColor=white)
![numpy](https://img.shields.io/badge/numpy-2.3.5-blue?logo=numpy&logoColor=white)
![pyarrow](https://img.shields.io/badge/pyarrow-21.0.0-blue)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.7.2-blue?logo=scikitlearn&logoColor=white)
![scipy](https://img.shields.io/badge/scipy-1.16.3-blue?logo=scipy&logoColor=white)
![statsmodels](https://img.shields.io/badge/statsmodels-0.14.5-blue)
![matplotlib](https://img.shields.io/badge/matplotlib-3.10.6-blue)
![seaborn](https://img.shields.io/badge/seaborn-0.13.2-blue)
![adjustText](https://img.shields.io/badge/adjustText-1.4.0-blue)
![tabulate](https://img.shields.io/badge/tabulate-0.9.0-blue)
![jupyter](https://img.shields.io/badge/jupyter-1.1.1-blue?logo=jupyter&logoColor=white)


**Package notes:** pyarrow reads and writes the Parquet data files. scikit-learn supports the imputation (nearest-neighbor donor search) and outlier detection, and statsmodels computes the weighted descriptive statistics. adjustText positions the labels in the influx–outflux plot, and tabulate formats the printed tables. The fixed-effects models use custom NumPy code, because standard packages do not combine replicate weights, plausible values and multiple imputation.


The IEA IDB Analyzer is also needed to prepare the raw files.

---

## 8. ▶️ How to Reproduce

1. **Clone the repository and install the packages.**

   ```bash
   git clone https://github.com/nalpako2027/cross_subject_fe_model_timss.git
   cd cross_subject_fe_model_timss
   pip install pandas numpy pyarrow scikit-learn scipy statsmodels matplotlib seaborn adjustText tabulate jupyter
   ```

2. **Download the data.** Get the Grades 8–9 files from <https://timss2023.org/longitudinal/data>.
3. **Prepare the input files.** Use the IEA IDB Analyzer to combine the student context files and the school context files for Jordan, Korea and Sweden. Save them as `student_context8.csv` and `schcontext8.csv` in the same folder as the notebooks.
4. **Run the notebooks in order.**

| Step | Notebook | Input | Output |
|---|---|---|---|
| 1 | `01_merge_and_rweights.ipynb` | `student_context8.csv`, `schcontext8.csv` | `data_korea_rweights.parquet` (also Jordan and Sweden) |
| 2 | `02_multicountry_data_cleaning_imputation.ipynb` | `data_korea_rweights.parquet` | `timss_imp_panel_korea.parquet` |
| 3 | `03_cross_subject_fixed_effects.ipynb` | `timss_imp_panel_korea.parquet` | `results/` and `figures/` |

The imputation uses a fixed random seed (1234).

---

## 9. 🗂️ Project Structure

```text
.
├── README.md
├── LICENSE
├── .gitignore
├── Executive_Summary.pdf                           # Short summary for non-technical readers
├── 01_merge_and_rweights.ipynb                     # Merge files, replicate weights, scope decision
├── 02_multicountry_data_cleaning_imputation.ipynb  # Clean, impute (MICE-PMM), reshape to panel (Korea)
├── 03_cross_subject_fixed_effects.ipynb            # Models M1–M4, assumption and robustness checks
├── figures/
│   ├── fig1_clarity_kde_by_ses.png
│   ├── fig2_clarity_violin_by_ses.png
│   ├── fig3_correlations.png
│   ├── fig4_clarity_means_by_ses.png
│   ├── fig5_achievement_means_by_ses.png
│   ├── fig6_coefficient_plot.png
│   ├── fig7_marginal_effect_by_ses.png
│   └── fig9_residuals_m3.png
└── results/
    ├── model_results.csv                           # Key coefficients from all models
    └── model_results_full.csv                      # All coefficients from all models
```

Data files (`.csv` and `.parquet` inputs) are created locally and are not part of the repository.

---

## 10. ⚠️ Limitations & Further Recommendations

1. **The estimates are not experimental.** The design removes stable and shared confounders, but not subject-specific changes. For example, a new mathematics teacher can affect both clarity and achievement.
2. **Strict exogeneity may not hold.** The feedback check suggests that past achievement influences later clarity. If so, M3 is biased downward and may hide a small positive effect. With only two-waves panel data, this cannot be tested directly.
3. **Measurement error can hide an effect.** The mathematics–science clarity gap is almost unrelated from one year to the next (implied correlation of about 0.08), and differencing makes this kind of error worse (Griliches & Hausman, 1986). The result means that *no effect could be detected with these measures*, not that clarity has no effect.
4. **Clarity is student-reported.** The scale measures how clear students perceive the instruction to be, not how clear it actually is. Student ratings may also be influenced by achievement, confidence, or general attitude toward the subject. Because no other measure of clarity was available, mono-method bias may exist (Shadish et al., 2002).
5. **Clarity has a ceiling.** The estimates come mainly from students below the scale maximum.
6. **The imputation model is approximate.** It uses only the first plausible value, imputes the school variable at the student level (this affects only M1), and assumes data are missing at random. The plausible values are also the same in every imputed dataset, so the nested combining rules are an approximation.
7. **Achievement was scaled jointly.** TIMSS estimated achievement for both years together, using questionnaire information from both years (Fishbein et al., 2025). This may create some correlation between changes in achievement and changes in the context scales.
8. **One country, one school year.** The results may not apply to other school systems or to workplaces. Students who did not take part in both years are not represented.

**Further recommendations**

- Follow the same students over more waves. Two waves give only limited support for causal claims. Additional waves would provide stronger evidence on temporal order, separate lasting changes in perceived clarity from short-term noise, and allow a test of strict exogeneity by adding future clarity to the model as a lead (Wooldridge, 2010).
- Repeat the analysis with the Grades 4–5 cohort to examine whether the link between perceived clarity and achievement differs at an earlier developmental stage. 
- Use the average clarity rating of a student's classmates instead of the student's own rating, if class identifiers are available in both years. This reduces individual bias but not bias shared by the whole class, so it should be combined with an independent measure, such as classroom observation.
- Compare student ratings with other measures of teaching clarity, such as classroom observation, expert-scored lesson videos and lesson materials, and teachers' own ratings. Agreement across methods would support the construct validity of student ratings, while disagreement would show where perception and actual clarity differ.


---

## 11. 📚 References

**Data and documentation**

- Fishbein, B., et al. (2025). *TIMSS 2023 Longitudinal technical report*. TIMSS & PIRLS International Study Center, Boston College. https://timss2023.org/wp-content/uploads/methods/T23L_TechnicalReport.pdf
- Fishbein, B., Siegel, P., Atasever, U., Cooney, D., & Gonzalez, G. (2024). Standard error estimation in TIMSS. In M. von Davier, B. Fishbein, & A. Kennedy (Eds.), *TIMSS 2023 technical report (Methods and procedures)*. TIMSS & PIRLS International Study Center, Boston College. https://doi.org/10.6017/lse.tpisc.timss.rs6950
- Fishbein, B., Taneva, M., & Kowolik, K. (2026). *TIMSS 2023 Longitudinal user guide for the international database*. TIMSS & PIRLS International Study Center, Boston College. https://timss2023.org/longitudinal/data

**Fixed-effects and cross-subject design**

- Allison, P. D. (2009). *Fixed effects regression models*. SAGE. https://doi.org/10.4135/9781412993869
- Angrist, J. D., & Pischke, J.-S. (2009). *Mostly harmless econometrics: An empiricist's companion*. Princeton University Press.
- Dee, T. S. (2005). A teacher like me: Does race, ethnicity, or gender matter? *American Economic Review, 95*(2), 158–165.
- Griliches, Z., & Hausman, J. A. (1986). Errors in variables in panel data. *Journal of Econometrics, 31*(1), 93–118.
- Imai, K., & Kim, I. S. (2019). When should we use unit fixed effects regression models for causal inference with longitudinal data? *American Journal of Political Science, 63*(2), 467–490.
- Lavy, V. (2015). Do differences in schools' instruction time explain international achievement gaps? Evidence from developed and developing countries. *The Economic Journal, 125*(588), F397–F424. https://doi.org/10.1111/ecoj.12233
- Schwerdt, G., & Wuppermann, A. C. (2011). Is traditional teaching really all that bad? A within-student between-subject approach. *Economics of Education Review, 30*(2), 365–379. https://doi.org/10.1016/j.econedurev.2010.11.005
- Wooldridge, J. M. (2010). *Econometric analysis of cross section and panel data* (2nd ed.). MIT Press.

**Missing data and combining rules**

- Rubin, D. B. (2003). Nested multiple imputation of NMES via partially incompatible MCMC. *Statistica Neerlandica, 57*(1), 3–18.
- van Buuren, S. (2018). *Flexible imputation of missing data* (2nd ed.). Chapman and Hall/CRC. https://doi.org/10.1201/9780429492259
- von Hippel, P. T. (2020). How many imputations do you need? A two-stage calculation using a quadratic rule. *Sociological Methods & Research, 49*(3), 699–718. https://doi.org/10.1177/0049124117747303
- Weirich, S., Haag, N., Hecht, M., Böhme, K., Siegle, T., & Lüdtke, O. (2014). Nested multiple imputation in large-scale assessments. *Large-scale Assessments in Education, 2*, Article 9.

**Substantive literature**

- Gustafsson, J.-E., Nilsen, T., & Hansen, K. Y. (2018). School characteristics moderating the relation between student socio-economic status and mathematics achievement in grade 8: Evidence from 50 countries in TIMSS 2011. *Studies in Educational Evaluation, 57*, 16–30. https://doi.org/10.1016/j.stueduc.2016.09.004
- Shadish, W. R., Cook, T. D., & Campbell, D. T. (2002). *Experimental and quasi-experimental designs for generalized causal inference*. Houghton Mifflin.

The full reference lists are at the end of notebooks 02 and 03.

---

## 12. License

![License](https://img.shields.io/github/license/nalpako2027/cross_subject_fe_model_timss?style=for-the-badge)

The license covers the code only. The TIMSS data belong to IEA and follow IEA's terms of use.

---

---

## 13. 🤖 AI Use Statement

I used Claude (Anthropic), including Claude Opus 5.6, to explore research design options and to support the analysis, code checking, interpretation of results, and drafting of the documentation, including this README and the executive summary. I reviewed and verified the code, results and text, made the necessary changes, and take full responsibility for the content. The research questions, study design, and all final statistical decisions, are my own.

## 14. 👤 Author / Attribution

Orhan KAPLAN, PhD
