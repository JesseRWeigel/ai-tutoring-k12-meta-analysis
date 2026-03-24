# Outcome Hierarchy and Effect Size Extraction Rules

## 1. Outcome Selection Hierarchy

When a study reports multiple mathematics outcomes, select using this priority order:

### Tier 1: Measure Type
1. **Standardized achievement test** (MAP, state assessment, STAR Math, SAT-10, etc.)
2. **Researcher-developed assessment** with reported reliability (α ≥ 0.60)
3. **Curriculum-embedded assessment** independent of the AI platform

### Tier 2: Score Scope (within the same measure type)
1. **Total mathematics score** (broadest composite)
2. **Broadest subtest** (e.g., "Mathematics Problem Solving" over "Fraction Addition")
3. **Specific subtest** most aligned with the intervention content

### Tier 3: Assessment Timing
1. **Immediate post-test** (administered within 2 weeks of intervention end)
2. **Delayed post-test / retention** (administered > 2 weeks after intervention end)
   - Extract both if available; use immediate post-test for primary analysis
   - Delayed post-test used in supplementary retention analysis

### Tier 4: Analytic Approach
1. **Adjusted scores** (ANCOVA, regression-adjusted, controlling for pre-test)
2. **Gain scores** (post minus pre)
3. **Raw post-test scores** (only if pre-test equivalence is established)

---

## 2. Effect Size Metric

### Primary Metric: Hedges' g
- Standardized mean difference with small-sample correction
- Formula: g = d × J, where J = 1 - (3 / (4df - 1))
- d = (M_treatment - M_control) / SD_pooled
- Positive values indicate AI tutoring outperformed the comparator

### Computation Priority

Extract effect sizes using the first available method in this order:

#### Priority 1: Adjusted Mean Differences
- From ANCOVA or regression output controlling for pre-test
- g = (Adjusted M_T - Adjusted M_C) / SD_pooled_raw × J
- Use the pooled SD from raw (unadjusted) post-test scores as the denominator
- If only adjusted SE or CI is reported, back-calculate the mean difference

#### Priority 2: Pre-Post Means and SDs
- Both groups, both time points reported
- Calculate using Morris (2008) pre-post control design formula:
  g = [(M_T_post - M_T_pre) - (M_C_post - M_C_pre)] / SD_pooled_pre × J
- This controls for baseline differences

#### Priority 3: Raw Post-Test Means and SDs
- When pre-test equivalence is established (non-significant baseline difference or randomization)
- g = (M_T_post - M_C_post) / SD_pooled_post × J

#### Priority 4: Test Statistics
- From reported t-statistics: g = t × √(1/n_T + 1/n_C) × J
- From reported F-statistics (df_num = 1): g = √(F) × √(1/n_T + 1/n_C) × J
- From reported η² or partial η²: d = √(η² / (1 - η²)) × √(N/n_T + N/n_C)... simplified: use conversion formulas from Borenstein et al. (2009)

#### Priority 5: Exact p-values
- Convert p-value to t-statistic using inverse t-distribution with df = n_T + n_C - 2
- Then apply Priority 4 formula
- Only use when the test statistic itself is not reported

#### Priority 6: Reported Effect Sizes
- If study reports Cohen's d: apply small-sample correction to get Hedges' g
- If study reports Glass's Δ: convert using control group SD
- If study reports Hedges' g directly: use as reported (verify calculation if data available)

#### Priority 7: Dichotomous Outcomes
- If study reports only proportion proficient/not proficient:
  - Convert using probit transformation: d = (logit(p_T) - logit(p_C)) / 1.65
  - Or use odds ratio → d conversion: d = ln(OR) × √3 / π
  - Flag these conversions; conduct sensitivity analysis excluding them

---

## 3. Variance of Effect Size

### Standard Error of g
- SE(g) = √[(n_T + n_C) / (n_T × n_C) + g² / (2(n_T + n_C))]

### For Cluster-Randomized Trials
When the study does NOT account for clustering in its analysis:

1. Identify the unit of randomization (classroom or school)
2. Identify the average cluster size (m)
3. Apply design effect correction:
   - DEFF = 1 + (m - 1) × ICC
   - Effective n = n / DEFF (apply to both treatment and control)
   - Recalculate SE using effective n

**Default ICC values** (from Hedges & Hedberg, 2007):
| Randomization Unit | Math Achievement ICC |
|-------------------|---------------------|
| Classroom | 0.20 |
| School | 0.15 |

If the study reports its own ICC, use the reported value instead.

When the study DOES account for clustering (reports cluster-adjusted SEs, uses multilevel modeling, or reports design-effect-corrected results): use the reported statistics directly without further adjustment.

---

## 4. Handling Multiple Effect Sizes Per Study

### Scenario A: Multiple Outcome Measures
- **Primary approach:** Extract all eligible outcomes; use Robust Variance Estimation (RVE) with correlated effects working model (Hedges, Tipton, & Johnson, 2010)
  - Assumed within-study correlation: ρ = 0.60 (default for math achievement measures)
  - Sensitivity: re-run with ρ = 0.40 and ρ = 0.80
- **Secondary approach (sensitivity):** Select single outcome per hierarchy above

### Scenario B: Multiple Treatment Arms
- Extract each AI treatment arm vs. control as a separate effect size
- **Split the shared control group:** Divide control n equally among comparisons to avoid double-counting
  - If 1 control (n=60) shared by 3 treatment arms: each comparison uses n_C = 20
- Use RVE to account for dependence
- For subgroup analyses: select the most representative arm (e.g., highest dosage, most standard implementation)

### Scenario C: Multiple Time Points
- Extract immediate post-test for primary analysis
- Extract delayed post-test(s) for retention analysis
- Different time points treated as different outcomes within RVE framework

### Scenario D: Multiple Independent Samples Within One Publication
- If a study reports results for truly independent samples (e.g., different schools in different districts, studied separately):
  - Treat as separate effect sizes
  - Do NOT split control group (samples are independent)

---

## 5. Missing Data Protocols

### Missing SDs
1. Calculate from reported SE: SD = SE × √n
2. Calculate from reported CI: SD = (Upper - Lower) × √n / (2 × t_crit)
3. Calculate from reported p-value + mean difference: back-calculate t, then SD
4. **Imputation (last resort):** Use the median SD from other studies using the same outcome measure
   - Flag imputed SDs; conduct sensitivity analysis excluding these studies

### Missing Means
1. Extract from figures (using WebPlotDigitizer or similar tool)
2. Contact corresponding author (allow 2-week response window)
3. If only test statistics available: compute effect size directly from test statistics (Priority 4-5)
4. If none available: exclude study and document reason

### Missing Sample Sizes
1. Check methods section, CONSORT flow diagram, or tables
2. Contact corresponding author
3. If total N is reported but not per-group: assume equal allocation (n_T = n_C = N/2) unless allocation ratio is stated
4. If N cannot be determined: exclude study

---

## 6. Special Cases

### Studies Reporting Only "Significant" or "Non-Significant"
- Do NOT assume d = 0 for non-significant results
- If p is reported as "p < .05" without exact value: use p = .05 (conservative) and note
- If p is reported as "ns" with no further information: contact author
- If author contact fails: exclude from primary analysis; conduct sensitivity analysis imputing d = 0

### Studies Using Different Scales Across Groups
- Some studies compare AI tutoring with a platform-specific assessment to control with a different assessment
- Exclude from primary analysis (non-comparable metrics)
- Note: this is different from both groups taking the same standardized test

### Crossover / Switching Replications Designs
- Use data from the first phase only (before crossover)
- If only post-crossover data reported: treat as within-subjects and adjust SE accordingly

### Matched-Pair Designs
- Use matched-pair formula for SE: account for the matching correlation
- If correlation not reported: assume r = 0.50 (conservative)
