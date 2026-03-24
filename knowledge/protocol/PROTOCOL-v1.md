# Protocol: Effectiveness of AI-Powered Tutoring Systems on Mathematics Achievement in K-12 Students

**Version:** 1.0
**Date:** 2026-03-24
**Status:** Draft — pending PROSPERO registration
**Reporting guideline:** PRISMA-P 2015

---

## 1. Administrative Information

### 1a. Title
Effectiveness of AI-Powered Tutoring Systems on Mathematics Achievement in K-12 Students: A Systematic Review and Meta-Analysis

### 1b. Registration
PROSPERO ID: [Pending — submit before formal searches]
See: `knowledge/protocol/prospero-registration.md` for complete registration fields.

### 1c. Authors
[To be completed]

### 1d. Amendments
Any protocol amendments after PROSPERO registration will be documented with date, description, and rationale in this section.

### 1e. Support
Funding source: [To be completed]
Role of funder: [To be completed]

---

## 2. Introduction

### 2a. Rationale
AI-powered tutoring systems have proliferated rapidly in K-12 mathematics education, particularly since 2018 with advances in machine learning and the emergence of large language models (2022+). Prior meta-analyses (Kulik & Fletcher, 2016; Steenbergen-Hu & Cooper, 2013; Fang et al., 2019) examined earlier generations of intelligent tutoring systems, but no existing synthesis covers the modern AI era (2018-2026) with a focus on K-12 mathematics.

The 2018-2026 period represents a watershed in AI capabilities — from established systems using Bayesian knowledge tracing (e.g., ASSISTments, Cognitive Tutor) to generative AI tutors (e.g., Khanmigo). This review addresses a critical evidence gap by synthesizing the effectiveness of these diverse AI tutoring approaches.

### 2b. Objectives
**Primary:** To estimate the overall effect of AI-powered tutoring systems on K-12 mathematics achievement compared to traditional instruction or no tutoring.

**Secondary:**
1. To examine whether effectiveness varies by grade level (elementary, middle, high school)
2. To compare AI system types (knowledge-tracing, adaptive platforms, generative AI)
3. To identify dose-response relationships (hours of AI tutoring and achievement gains)
4. To assess whether developer involvement in research is associated with larger effects
5. To evaluate whether AI tutoring differentially benefits students from low-SES backgrounds

---

## 3. Methods

### 3a. Eligibility Criteria

Full eligibility criteria with decision rules are specified in `knowledge/protocol/eligibility-criteria.md`. Summary:

**Population:** K-12 students (ages 5-18), any country
**Intervention:** AI-powered tutoring systems for mathematics (operationally defined — see AI classification decision tree in eligibility-criteria.md)
**Comparator:** Traditional instruction, non-AI technology, no tutoring, or human tutoring
**Outcomes:** Mathematics achievement via standardized tests, researcher-developed assessments (α ≥ 0.60), or curriculum-embedded assessments independent of the AI platform
**Study designs:** RCTs and quasi-experimental designs with comparison group and pre-test
**Date range:** January 2018 – December 2026
**Language:** English
**Duration:** Minimum 2 weeks
**Publication types:** Journal articles, conference papers, dissertations, technical reports, preprints

### 3b. Information Sources
1. **PubMed/MEDLINE** — biomedical and health; limited but necessary for completeness
2. **ERIC** (EBSCOhost) — education-specific; primary source
3. **PsycINFO** (EBSCOhost or Ovid) — psychology and educational psychology
4. **Web of Science** (SSCI, ESCI, CPCI-SSH) — interdisciplinary; AI/CS crossover
5. **ProQuest Dissertations & Theses** — grey literature
6. **Conference proceedings:** AIED, EDM, LAK, L@S
7. **IES / What Works Clearinghouse** — federally funded evaluations
8. **ClinicalTrials.gov / ICTRP** — registered but potentially unpublished trials
9. **Reference lists** of included studies and relevant reviews
10. **Forward citation tracking** of key studies via Google Scholar

### 3c. Search Strategy
Draft search strategies using controlled vocabulary and free-text terms are documented in `knowledge/RESEARCH-phase1.md` (Section 7). Final search strings will be developed and peer-reviewed in Phase 2, using the PRESS checklist.

Search terms organized into four concept blocks: (A) AI tutoring systems, (B) K-12 students, (C) mathematics, (D) achievement outcomes. Blocks combined with AND; terms within blocks combined with OR.

### 3d. Study Records

**Data management:** Search results exported to reference management software. Deduplication using automated tools (e.g., ASReview dedup, Endnote) followed by manual review.

**Selection process:**
- Stage 1: Title/abstract screening against eligibility criteria
- Stage 2: Full-text screening with exclusion reason coding (10 categories)
- Screening by single reviewer with 20% independent verification, or dual independent screening
- Disagreements resolved by consensus or third reviewer
- PRISMA flow diagram documenting all stages

**Data extraction:** Standardized extraction form (see `data/extraction/extraction-form-template.md`). One reviewer extracts; second reviewer verifies. Discrepancies resolved by consensus. Author contact protocol for missing data (2-week response window).

### 3e. Outcomes and Prioritization
**Primary outcome:** Mathematics achievement (Hedges' g)
- Outcome selection hierarchy and effect size computation rules: `knowledge/protocol/outcome-extraction-rules.md`
- Priority: standardized test > researcher-developed > curriculum-embedded
- Effect size computation priority: adjusted means > pre-post means > raw post-test > test statistics > p-values

**Secondary outcomes (extracted but analyzed separately):**
- Achievement by math content domain
- Retention (delayed post-test)
- Differential effects by student subgroup (within-study interactions)

### 3f. Risk of Bias
- **RCTs:** Cochrane RoB 2 across 5 domains (see `data/extraction/rob2-template.md`)
- **Quasi-experimental:** ROBINS-I across 7 domains (see `data/extraction/robins-i-template.md`)
- Both tools augmented with AI-tutoring-specific signaling questions (contamination, implementation fidelity, platform-internal outcomes)
- Assessment by one reviewer, verified by a second
- Summary RoB table and RoB plot in manuscript

### 3g. Data Synthesis

**Quantitative synthesis:** Full analysis plan in `knowledge/protocol/analysis-plan.md`. Summary:

- Random-effects meta-analysis (REML), Hedges' g
- Robust variance estimation (CHE working model, ρ = 0.60)
- Heterogeneity: Q, I², τ², prediction intervals
- Pre-specified subgroup analyses (3 priority tiers, 10 moderators)
- Meta-regression for continuous moderators (dosage, publication year, sample size)
- 12 sensitivity analyses
- Publication bias: funnel plots, Egger's, trim-and-fill, PET-PEESE, selection models

**Qualitative synthesis:** If quantitative synthesis is not possible for a subset of studies (e.g., insufficient data for effect size), results described narratively with direction, magnitude, and quality assessment.

### 3h. Meta-Bias Assessment
- Publication bias methods as described above
- Comparison of published vs. grey literature effect sizes
- Examination of developer-funded vs. independent studies
- GRADE framework applied to overall certainty of evidence

### 3i. Confidence in Cumulative Evidence
GRADE assessment across five domains: risk of bias, inconsistency, indirectness, imprecision, publication bias. Rated as High, Moderate, Low, or Very Low for each comparison.

---

## 4. Documents Referenced

| Document | Location | Content |
|----------|----------|---------|
| Eligibility criteria | `knowledge/protocol/eligibility-criteria.md` | PICO criteria, AI classification decision tree, screening process |
| Outcome extraction rules | `knowledge/protocol/outcome-extraction-rules.md` | Outcome hierarchy, effect size computation, missing data protocols |
| Data extraction form | `data/extraction/extraction-form-template.md` | Comprehensive extraction template |
| RoB 2 template | `data/extraction/rob2-template.md` | Quality assessment for RCTs |
| ROBINS-I template | `data/extraction/robins-i-template.md` | Quality assessment for quasi-experimental |
| Analysis plan | `knowledge/protocol/analysis-plan.md` | Complete statistical analysis plan |
| PROSPERO draft | `knowledge/protocol/prospero-registration.md` | Registration fields |
| Domain research | `knowledge/RESEARCH-phase1.md` | Background research informing all protocol decisions |
| Phase 1 plan | `knowledge/PLAN-01-protocol.md` | Task breakdown for protocol development |

---

## 5. Timeline

| Milestone | Target Date |
|-----------|-------------|
| Protocol finalized | [TBD] |
| PROSPERO registration submitted | [TBD — before formal searches] |
| Search execution (Phase 2) | [TBD] |
| Screening (Phase 3) | [TBD] |
| Data extraction (Phase 4) | [TBD] |
| Quality assessment (Phase 5) | [TBD] |
| Data synthesis (Phase 6) | [TBD] |
| Manuscript draft (Phase 7) | [TBD] |
| Manuscript submission | [TBD] |

---

## PRISMA-P 2015 Checklist Cross-Reference

| Item | Section | Location in Protocol |
|------|---------|---------------------|
| 1. Title (identification) | Title | Section 1a |
| 2. Title (update) | N/A | N/A (original review) |
| 3. Registration | Registration | Section 1b |
| 4. Authors (contact) | Authors | Section 1c |
| 5. Authors (contributions) | Authors | Section 1c |
| 6. Amendments | Amendments | Section 1d |
| 7. Support (sources) | Support | Section 1e |
| 8. Support (role) | Support | Section 1e |
| 9. Rationale | Introduction | Section 2a |
| 10. Objectives | Introduction | Section 2b |
| 11. Eligibility criteria | Methods | Section 3a + eligibility-criteria.md |
| 12. Information sources | Methods | Section 3b |
| 13. Search strategy | Methods | Section 3c + RESEARCH-phase1.md §7 |
| 14. Study records (management) | Methods | Section 3d |
| 15a. Study records (selection) | Methods | Section 3d |
| 15b. Study records (extraction) | Methods | Section 3d + extraction form |
| 15c. Outcomes and prioritization | Methods | Section 3e + outcome-extraction-rules.md |
| 16. Risk of bias | Methods | Section 3f + RoB templates |
| 17. Data synthesis | Methods | Section 3g + analysis-plan.md |
| 18. Meta-bias assessment | Methods | Section 3h |
| 19. Confidence in evidence | Methods | Section 3i |
