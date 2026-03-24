# Statistical Analysis Plan

## 1. Software and Packages

All analyses conducted in **R** (version ≥ 4.3) using:
- `metafor` — primary meta-analysis engine (rma.mv for multivariate/multilevel models)
- `clubSandwich` — robust variance estimation (RVE)
- `meta` — supplementary analyses, forest plots
- `dmetar` — influence diagnostics, publication bias helpers
- `ggplot2` — custom visualizations
- `weightr` — Vevea-Hedges selection models

All analysis code will be deposited in this repository under `analysis/` for reproducibility.

---

## 2. Primary Analysis

### 2.1 Effect Size
- **Metric:** Hedges' g (standardized mean difference with small-sample correction)
- **Direction:** Positive values = AI tutoring outperformed comparator
- **Computation:** Per outcome-extraction-rules.md priority order

### 2.2 Model
- **Random-effects meta-analysis** using restricted maximum likelihood (REML) estimation
- **Rationale:** Studies vary in AI system, grade level, implementation, and context — a common effect size assumption is untenable
- **Dependency handling:** Robust Variance Estimation (RVE) with correlated-and-hierarchical effects (CHE) working model
  - Handles multiple effect sizes per study (multiple outcomes, treatment arms)
  - Assumed within-study correlation ρ = 0.60 (sensitivity at ρ = 0.40, 0.80)
  - Small-sample corrections applied (Satterthwaite degrees of freedom)

### 2.3 Implementation
```r
# Primary model
model <- rma.mv(yi = g, V = V_matrix,
                random = ~ 1 | study_id / es_id,
                data = dat,
                method = "REML")

# RVE-corrected inference
coef_test(model, vcov = "CR2", cluster = dat$study_id)
```

### 2.4 Reporting
- Pooled effect size (g) with 95% CI
- Prediction interval (95%)
- Heterogeneity: Q statistic (p-value), I², τ², τ
- Number of studies (k), number of effect sizes (m), total N
- Forest plot ordered by effect size with study weights

---

## 3. Heterogeneity Assessment

| Statistic | Interpretation |
|-----------|---------------|
| Q (p < 0.10) | Significant heterogeneity present |
| I² < 25% | Low heterogeneity |
| I² 25-75% | Moderate heterogeneity |
| I² > 75% | Substantial heterogeneity |
| τ² | Between-study variance in Hedges' g units² |
| Prediction interval | Range of true effects expected in 95% of settings |

If I² > 50%, proceed with moderator analyses (subgroup and meta-regression) as pre-specified below.

---

## 4. Pre-Specified Subgroup Analyses

Minimum k = 5 per subgroup required. Use mixed-effects models (random-effects within subgroups, fixed-effect test of between-subgroup differences).

### 4.1 Priority 1 Subgroups (always conducted if k sufficient)

| Moderator | Levels | Rationale |
|-----------|--------|-----------|
| **Grade level band** | Elementary (K-5), Middle (6-8), High (9-12) | Developmental differences in learning; AI systems differ by grade band |
| **Comparison condition** | BAU/traditional instruction, No tutoring/waitlist | Expected: larger effects vs. no tutoring than vs. active instruction |
| **AI system type** | Knowledge-tracing, Adaptive platform, Generative AI/LLM | Core question: does AI approach matter? |

### 4.2 Priority 2 Subgroups (conducted if k ≥ 5 per level)

| Moderator | Levels | Rationale |
|-----------|--------|-----------|
| **Study design** | RCT, Quasi-experimental | RCTs expected to show smaller effects (less confounding) |
| **Developer involvement** | Developer-led/funded, Independent | Developer studies tend to show larger effects |
| **Implementation context** | Supplemental, Replacement | Supplemental may show larger effects (additional time on math) |
| **Dosage category** | Low (<10h), Medium (10-30h), High (>30h) | Dose-response relationship expected |

### 4.3 Priority 3 Subgroups (exploratory, conducted if k ≥ 5)

| Moderator | Levels | Rationale |
|-----------|--------|-----------|
| **SES** | High-poverty (>50% FRL), Other | Equity question: does AI tutoring narrow or widen gaps? |
| **Math domain** | Arithmetic, Algebra, Geometry, Mixed | Some domains may be more amenable to AI tutoring |
| **Pandemic-era** | Yes (2020-2021), No | Pandemic conditions may confound results |
| **Outcome type** | Standardized test, Researcher-developed | Researcher-developed may show larger effects (closer alignment) |

---

## 5. Meta-Regression

Minimum k = 10 overall required. Continuous moderators analyzed individually (univariate) and in combination (multivariate, if k ≥ 10 per covariate).

### 5.1 Pre-Specified Continuous Moderators

| Moderator | Expected Direction | Rationale |
|-----------|-------------------|-----------|
| **Total dosage (hours)** | Positive (more hours → larger effect) | Dose-response; most theoretically important |
| **Publication year** | Positive (later → larger effect) or null | Newer AI systems may be more effective |
| **Sample size** | Negative (larger → smaller effect) | Small-study effects / publication bias indicator |

### 5.2 Implementation
```r
# Univariate meta-regression
model_dosage <- rma.mv(yi = g, V = V_matrix,
                       mods = ~ total_hours,
                       random = ~ 1 | study_id / es_id,
                       data = dat, method = "REML")
coef_test(model_dosage, vcov = "CR2", cluster = dat$study_id)
```

### 5.3 Multiple Testing
- Pre-specified moderators do not require multiplicity correction (confirmatory)
- Priority 3 (exploratory) analyses noted as exploratory in manuscript
- Report all planned analyses regardless of significance (avoid selective reporting)

---

## 6. Sensitivity Analyses

Each sensitivity analysis re-runs the primary model with a modified dataset or method:

| # | Analysis | Purpose |
|---|----------|---------|
| S1 | **RCT-only** (exclude quasi-experimental) | Test robustness to study design |
| S2 | **Low/some-concerns RoB only** (exclude high RoB) | Test robustness to study quality |
| S3 | **Exclude developer-funded studies** | Test for developer involvement bias |
| S4 | **Exclude platform-internal outcomes** | Test for teaching-to-the-test bias |
| S5 | **Exclude pandemic-era studies** (2020-2021) | Test for pandemic confound |
| S6 | **Exclude low-confidence AI classifications** | Test AI definition robustness |
| S7 | **Fixed-effect model** | Compare to random-effects; assess small-study effects |
| S8 | **Leave-one-out** | Identify influential studies |
| S9 | **Alternative ρ for RVE** (ρ = 0.40, 0.80) | Test sensitivity to assumed correlation |
| S10 | **Single outcome per study** (hierarchy selection) | Compare to RVE multi-outcome approach |
| S11 | **Exclude outliers** (studentized residuals > 3) | Test robustness to extreme effect sizes |
| S12 | **REML vs. DL estimator** | Test sensitivity to variance estimator |

---

## 7. Publication Bias Assessment

### 7.1 Visual Methods
- **Funnel plot:** Effect size (g) vs. SE; assess asymmetry visually
- **Contour-enhanced funnel plot:** Add significance contours (p = .10, .05, .01)

### 7.2 Statistical Tests (require k ≥ 10)

| Test | Purpose | Implementation |
|------|---------|---------------|
| **Egger's regression** | Detect funnel plot asymmetry | `regtest(model, model = "lm")` |
| **Trim-and-fill** | Estimate adjusted effect after imputing "missing" studies | `trimfill(model)` |
| **PET-PEESE** | Precision-effect test; more robust than Egger's | PET: regress g on SE; if p < .10, use PEESE (regress on SE²) |
| **3-parameter selection model** | Model probability of selection based on significance | `weightr::weightfunct()` |
| **p-curve** | Test evidential value (are the significant results real?) | `dmetar::pcurve()` |

### 7.3 Grey Literature Comparison
- Compare pooled effect sizes: published studies vs. grey literature (dissertations, reports)
- If significantly different, report both estimates

---

## 8. Certainty of Evidence (GRADE)

Apply GRADE framework to the overall body of evidence for each comparison:

| GRADE Domain | Considerations for This Review |
|-------------|-------------------------------|
| Risk of bias | Downgrade if majority of studies are high RoB |
| Inconsistency | Downgrade if I² > 75% and prediction interval crosses null |
| Indirectness | Unlikely to downgrade (direct evidence) |
| Imprecision | Downgrade if 95% CI crosses clinically meaningful threshold (g = 0.20) and includes null |
| Publication bias | Downgrade if Egger's test significant or trim-and-fill substantially changes estimate |

Rate overall certainty: High, Moderate, Low, Very Low.

---

## 9. Equity Analysis

### 9.1 Disaggregated Reporting
- Report subgroup effects by SES when k ≥ 5
- Report differential effects within studies (treatment × SES interaction) when reported
- Narrative synthesis of equity findings if insufficient data for meta-analytic subgroup

### 9.2 PROGRESS-Plus Framework
Where data permit, examine effects across PROGRESS-Plus dimensions:
- **P**lace of residence (urban/rural)
- **R**ace/ethnicity
- **O**ccupation (parent SES)
- **G**ender/sex
- **E**ducation (prior achievement level)
- **S**ocioeconomic status
- **S**ocial capital (ELL status, disability status)

---

## 10. Analysis Sequencing

1. Descriptive summary of included studies (characteristics table)
2. Primary meta-analysis (pooled g with forest plot)
3. Heterogeneity assessment
4. Priority 1 subgroup analyses
5. Priority 2 subgroup analyses (if k sufficient)
6. Meta-regression (continuous moderators)
7. Sensitivity analyses (S1-S12)
8. Publication bias assessment
9. Priority 3 exploratory analyses
10. GRADE assessment
11. Equity analysis
