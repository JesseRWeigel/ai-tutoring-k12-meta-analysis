# AI-Powered Tutoring Systems for K-12 Mathematics Achievement — State

**Milestone**: v1.0
**Phase**: (none)
**Plan**: PLAN-02-search
**Research Mode**: balanced
**Autonomy**: supervised
**Updated**: 2026-03-24T19:01:20.291857+00:00

## PRISMA Flow Summary

- Studies identified: 0
- Studies screened: 0
- Studies included: 0
- Studies excluded: 0

## Phases

- [x] **Phase 1**: Protocol Development (completed)
  - Plans: 1/1
- [x] **Phase 2**: Search Strategy (completed)
  - Plans: 0/1
- [ ] **Phase 3**: Screening (not_started)
- [ ] **Phase 4**: Data Extraction (not_started)
- [ ] **Phase 5**: Quality Assessment (not_started)
- [ ] **Phase 6**: Data Synthesis (not_started)
- [ ] **Phase 7**: Manuscript (not_started)

## Convention Locks

- **research_question**: What is the effectiveness of AI-powered tutoring systems on mathematics achievement in K-12 students compared to traditional instruction, non-AI technology, no tutoring, or human tutoring? Primary: overall pooled effect (Hedges' g). Secondary: moderation by grade level, AI system type, dosage, developer involvement, and SES.
  - Rationale: Defined in PROTOCOL-v1.md §2b. Addresses gap in literature for modern AI era (2018-2026) in K-12 mathematics.
- **inclusion_criteria**: Population: K-12 students (ages 5-18), any country. Intervention: AI-powered tutoring systems for mathematics (must employ ML, knowledge tracing, NLP/LLM, neural network student modeling, knowledge space theory, or rule-based expert systems with adaptation). Comparator: BAU, active control (non-AI tech), no tutoring/waitlist, or human tutoring. Outcomes: Math achievement via standardized tests, researcher-developed assessments (α≥0.60), or curriculum-embedded assessments independent of AI platform. Designs: RCTs and quasi-experimental with comparison group and pre-test, N≥20. Dates: Jan 2018–Dec 2026. Language: English. Duration: ≥2 weeks. Publication types: journal articles, conference papers, dissertations, technical reports, preprints.
  - Rationale: Full PICO criteria defined in eligibility-criteria.md with AI classification decision tree.
- **exclusion_criteria**: 10 categories: (1) Non-AI systems (fixed branching only), (2) Platform-internal outcomes only, (3) No comparison group, (4) Non-mathematics outcomes only, (5) Duplicate reports, (6) Single-session/duration <2 weeks, (7) University/college students, (8) Teacher training studies, (9) Non-empirical (reviews, commentaries, protocols), (10) Insufficient data for effect size computation after author contact.
  - Rationale: Defined in eligibility-criteria.md. Covers all anticipated exclusion scenarios with clear decision rules.
- **search_databases_and_dates**: Databases: (1) PubMed/MEDLINE, (2) ERIC (EBSCOhost), (3) PsycINFO (EBSCOhost or Ovid), (4) Web of Science (SSCI, ESCI, CPCI-SSH). Supplementary: ProQuest Dissertations & Theses, conference proceedings (AIED, EDM, LAK, L@S), IES/WWC, trial registries (ClinicalTrials.gov, ICTRP), preprint servers (EdArXiv, SSRN), Google Scholar (first 200 results per query). Citation chasing: backward (5 existing reviews) and forward (5-8 seminal studies via Google Scholar). Date range: January 2018–December 2026.
  - Rationale: Defined in PROTOCOL-v1.md §3b. Comprehensive coverage across education, psychology, and interdisciplinary sources plus grey literature.
- **search_strategy**: Four concept blocks combined with AND: (A) AI tutoring systems — MeSH/descriptors + free-text + 13 named systems, (B) K-12 students, (C) Mathematics, (D) Achievement outcomes. Terms within blocks combined with OR. Database-specific syntax: MeSH for PubMed, ERIC descriptors, PsycINFO thesaurus, free-text for WoS. No study design filter applied (screen manually). Validated against gold-standard set of 10-12 known studies. PRESS 2015 checklist self-review applied.
  - Rationale: Defined in PROTOCOL-v1.md §3c and PLAN-02-search.md. Maximizes sensitivity by avoiding design filters.
- **quality_assessment_tool**: RCTs: Cochrane RoB 2 (5 domains). Quasi-experimental: ROBINS-I (7 domains). Both augmented with AI-tutoring-specific signaling questions for contamination, implementation fidelity, and platform-internal outcomes. Assessment by one reviewer, verified by a second. Summary RoB table and RoB plot in manuscript.
  - Rationale: Defined in PROTOCOL-v1.md §3f. RoB 2 and ROBINS-I are gold-standard tools; AI-specific augmentation addresses unique threats.
- **outcome_definitions**: Primary: Mathematics achievement (Hedges' g). Outcome hierarchy: (1) standardized test > (2) researcher-developed (α≥0.60) > (3) curriculum-embedded independent of AI platform. Score scope: total math > broadest subtest > specific subtest. Timing: immediate post-test for primary; delayed post-test for retention analysis. Analytic approach: adjusted scores > gain scores > raw post-test. Secondary outcomes: achievement by math domain, retention, differential effects by subgroup.
  - Rationale: Defined in PROTOCOL-v1.md §3e and outcome-extraction-rules.md. Clear hierarchy prevents post-hoc outcome selection.
- **effect_size_measure**: Hedges' g (SMD with small-sample correction). Formula: g = d × J, where J = 1 - 3/(4df-1). Positive values = AI tutoring outperformed comparator. Computation priority: (1) adjusted means from ANCOVA, (2) pre-post means (Morris 2008), (3) raw post-test means, (4) test statistics (t, F, η²), (5) exact p-values, (6) reported effect sizes (convert to g), (7) dichotomous outcomes (probit/OR conversion). Cluster-RCT correction: DEFF = 1+(m-1)×ICC; default ICC 0.20 (classroom), 0.15 (school).
  - Rationale: Defined in outcome-extraction-rules.md. Hedges' g standard for education meta-analyses; priority order prevents cherry-picking.
- **synthesis_method**: Random-effects meta-analysis using REML estimation. Dependency handling: Robust Variance Estimation (RVE) with correlated-and-hierarchical effects (CHE) working model, assumed within-study ρ=0.60 (sensitivity at 0.40, 0.80). Small-sample corrections (Satterthwaite df). Software: R with metafor (rma.mv), clubSandwich (CR2), meta, dmetar, weightr. Model: random = ~1|study_id/es_id. Qualitative synthesis for subsets with insufficient data for pooling.
  - Rationale: Defined in analysis-plan.md §2. RVE-CHE handles dependent effect sizes without requiring exact within-study correlations.
- **heterogeneity_assessment**: Q statistic (p<0.10 threshold), I² (low <25%, moderate 25-75%, substantial >75%), τ² (between-study variance), τ, and 95% prediction intervals. If I²>50%, proceed with pre-specified moderator analyses (subgroup and meta-regression).
  - Rationale: Defined in analysis-plan.md §3. Standard heterogeneity metrics with prediction intervals for clinical interpretability.
- **publication_bias_assessment**: Visual: funnel plot + contour-enhanced funnel plot. Statistical (require k≥10): Egger's regression, trim-and-fill, PET-PEESE, 3-parameter selection model (Vevea-Hedges via weightr), p-curve (dmetar). Grey literature comparison: published vs. grey literature pooled effects. If significantly different, report both estimates.
  - Rationale: Defined in analysis-plan.md §7. Multiple complementary methods since no single test is definitive.
- **certainty_of_evidence**: GRADE framework across 5 domains: risk of bias, inconsistency, indirectness, imprecision, publication bias. Rated High/Moderate/Low/Very Low for each comparison. Downgrade criteria: RoB if majority high-RoB; inconsistency if I²>75% and PI crosses null; imprecision if 95% CI crosses g=0.20 and includes null; publication bias if Egger's significant or trim-and-fill substantially changes estimate. Indirectness unlikely (direct evidence).
  - Rationale: Defined in analysis-plan.md §8 and PROTOCOL-v1.md §3i. GRADE is the standard framework for rating certainty of evidence in systematic reviews.
- **sensitivity_analysis_params**: 12 pre-specified analyses: S1 RCT-only, S2 low/some-concerns RoB only, S3 exclude developer-funded, S4 exclude platform-internal outcomes, S5 exclude pandemic-era (2020-2021), S6 exclude low-confidence AI classifications, S7 fixed-effect model, S8 leave-one-out, S9 alternative ρ (0.40, 0.80), S10 single outcome per study (hierarchy selection), S11 exclude outliers (studentized residuals >3), S12 REML vs DL estimator.
  - Rationale: Defined in analysis-plan.md §6. Comprehensive robustness checks covering design, quality, bias, methods, and outlier concerns.
- **subgroup_analysis_criteria**: 3 priority tiers, minimum k=5 per subgroup. Priority 1 (always): grade level (elem/middle/high), comparison condition (BAU vs no-tutoring), AI system type (knowledge-tracing/adaptive/generative). Priority 2 (if k≥5): study design (RCT/QE), developer involvement, implementation context (supplemental/replacement), dosage category (<10h/10-30h/>30h). Priority 3 (exploratory): SES (>50% FRL vs other), math domain, pandemic-era, outcome type. Meta-regression for continuous moderators (dosage hours, publication year, sample size) if k≥10. Mixed-effects models for subgroups. PROGRESS-Plus equity framework where data permit.
  - Rationale: Defined in analysis-plan.md §4-5. Pre-specified to prevent data-dredging; tiered to manage multiple comparisons.

## Metrics

- Tasks completed: 0
- Verification passes: 0
- Verification failures: 0
