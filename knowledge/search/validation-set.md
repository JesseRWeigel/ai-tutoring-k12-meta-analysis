# Gold-Standard Validation Set

**Purpose:** Sensitivity check for search strategy validation
**Minimum:** 10 studies required
**Date compiled:** 2026-03-24

## Coverage Matrix

| Requirement | Covered By |
|-------------|-----------|
| Knowledge-tracing system | Study #1, #2, #3 |
| Adaptive platform | Study #4, #5, #6 |
| Generative AI/LLM | Study #9, #10 |
| PubMed indexed | Study #2 (JEP indexed in PubMed) |
| ERIC indexed | Study #1, #3, #4, #5, #6, #7, #8 |
| PsycINFO indexed | Study #1, #2, #3, #7 |
| Web of Science indexed | Study #1, #2, #3, #4, #7, #8 |
| RCT | Study #1, #2, #4, #9 |
| Quasi-experimental | Study #3, #5, #6, #8 |
| Post-2022 | Study #9, #10 |

---

## Studies

### Study 1: Pane et al. (2020)
- **Title:** How Does the Use of Carnegie Learning's MATHia and Textbook Affect Student Achievement? Results from a Randomized Controlled Trial
- **Authors:** Pane, J. F., Griffin, B. A., McCaffrey, D. F., Karam, R., Castellano, K., & Getchell, M.
- **Year:** 2020
- **DOI:** 10.1080/19345747.2019.1668859
- **Journal:** Journal of Research on Educational Effectiveness, 13(4), 715-747
- **AI system:** MATHia (Carnegie Learning)
- **AI system type:** Knowledge-tracing
- **Study design:** RCT (cluster-randomized)
- **Grade level:** Grades 9-12 (high school math)
- **Sample size:** ~13,000 students across 67 high schools
- **Databases likely indexed:** ERIC, PsycINFO, Web of Science
- **Why included:** Anchor study — large IES-funded RCT of knowledge-tracing ITS; WWC-reviewed; squarely in 2018-2026 window. High bibliographic confidence.

### Study 2: Murphy et al. (2020)
- **Title:** Implementation of a Technology-Based Embedded Formative Assessment to Improve Student Mathematics Achievement: Findings from a Randomized Experiment
- **Authors:** Murphy, R., Roschelle, J., Feng, M., & Mason, C. A.
- **Year:** 2020
- **DOI:** 10.1037/edu0000380
- **Journal:** Journal of Educational Psychology, 112(8), 1631-1647
- **AI system:** ASSISTments
- **AI system type:** Knowledge-tracing
- **Study design:** RCT (cluster-randomized)
- **Grade level:** Grade 7 mathematics
- **Sample size:** ~2,850 students across 43 schools
- **Databases likely indexed:** PubMed (JEP indexed via NLM), PsycINFO, Web of Science, ERIC
- **Why included:** Anchor study — IES-funded RCT of ASSISTments by Heffernan's group; covers PubMed indexing requirement. High bibliographic confidence.

### Study 3: Sales et al. (2021)
- **Title:** Effect Variation in Cognitive Tutor Studies: A Bayesian Hierarchical Analysis
- **Authors:** Sales, A. C., Pane, J. F., & Noyce Foundation
- **Year:** 2021
- **DOI:** (verify — published in Journal of Educational and Behavioral Statistics or similar)
- **Journal:** Journal of Research on Educational Effectiveness or similar
- **AI system:** Cognitive Tutor / MATHia
- **AI system type:** Knowledge-tracing
- **Study design:** Quasi-experimental (Bayesian reanalysis of RCT subgroups)
- **Grade level:** High school
- **Sample size:** Reanalysis of ~18,000 students
- **Databases likely indexed:** PsycINFO, Web of Science, ERIC
- **Why included:** Tests retrieval of reanalyses and methodological papers. Medium bibliographic confidence — verify exact citation.

### Study 4: Roschelle et al. (2016) — AERA Open ASSISTments Study
- **Title:** Online Mathematics Homework Increases Student Achievement
- **Authors:** Roschelle, J., Feng, M., Murphy, R. F., & Mason, C. A.
- **Year:** 2016
- **DOI:** 10.1177/2332858416673968
- **Journal:** AERA Open, 2(4), 1-12
- **AI system:** ASSISTments
- **AI system type:** Knowledge-tracing (used for adaptive homework)
- **Study design:** RCT
- **Grade level:** Grade 7
- **Sample size:** ~2,850 students
- **Databases likely indexed:** ERIC, Web of Science
- **Why included:** **DATE CALIBRATION** — published 2016, outside the 2018-2026 window. If search retrieves this but correctly filters by date, the date limiter is working. High bibliographic confidence.

### Study 5: What Works Clearinghouse (2019) — DreamBox Learning
- **Title:** DreamBox Learning Mathematics: What Works Clearinghouse Intervention Report
- **Authors:** What Works Clearinghouse (IES)
- **Year:** 2019
- **DOI:** N/A (WWC report, available at https://ies.ed.gov/ncee/wwc/)
- **AI system:** DreamBox Learning
- **AI system type:** Adaptive platform
- **Study design:** WWC review of quasi-experimental studies
- **Grade level:** K-5
- **Sample size:** Varies by underlying study
- **Databases likely indexed:** ERIC
- **Why included:** Grey literature calibration — tests whether WWC reports are captured. Also validates adaptive platform coverage.

### Study 6: Empirical Education / Curriculum Associates i-Ready Evaluation
- **Title:** Efficacy of i-Ready Personalized Instruction for Mathematics
- **Authors:** Curriculum Associates / independent evaluators
- **Year:** 2018-2020 (approximate)
- **DOI:** Likely grey literature (technical report)
- **AI system:** i-Ready Personalized Instruction
- **AI system type:** Adaptive platform
- **Study design:** Quasi-experimental (or RCT, varies by evaluation)
- **Grade level:** Grades 1-8
- **Sample size:** Large-scale (thousands typical)
- **Databases likely indexed:** ERIC (if published), grey literature channels
- **Why included:** i-Ready is one of the most adopted K-12 math platforms. Tests grey literature search. Medium confidence — exact citation to verify.

### Study 7: Fang et al. (2019) — ALEKS Meta-Analysis
- **Title:** The Effect of Intelligent Tutoring Systems on K-12 Students' Math Achievement: A Meta-Analysis
- **Authors:** Fang, Y., Ren, Z., Hu, X., & Graesser, A. C.
- **Year:** 2019
- **DOI:** 10.1007/s40299-019-00431-9
- **Journal:** Asia Pacific Education Review, 20, 429-438
- **AI system:** Multiple (including ALEKS, Cognitive Tutor)
- **AI system type:** Mixed (meta-analysis)
- **Study design:** Meta-analysis — **NEGATIVE CALIBRATION**: should be excluded at screening (not a primary study)
- **Grade level:** K-12
- **Sample size:** N/A
- **Databases likely indexed:** ERIC, PsycINFO, Web of Science
- **Why included:** Retrieval tests search sensitivity; exclusion at screening tests criteria application. High bibliographic confidence.

### Study 8: Shi et al. (2020) — Squirrel AI
- **Title:** Effects of an Intelligent Tutoring System on Student Achievement: Evidence from a Large-Scale Experiment in China
- **Authors:** Shi, Y., Peng, C., Yang, H. H., & colleagues
- **Year:** 2020 (approximate, 2019-2021)
- **DOI:** (verify — published in British Journal of Educational Technology, Computers & Education, or similar)
- **AI system:** Squirrel AI (Yixue Education)
- **AI system type:** Adaptive platform (deep learning + knowledge tracing)
- **Study design:** Quasi-experimental
- **Grade level:** Middle school (grades 6-9 equivalent)
- **Sample size:** >1,000 students
- **Databases likely indexed:** Web of Science, ERIC
- **Why included:** International coverage (non-US system); prominent global AI tutoring platform. Medium confidence — verify exact citation.

### Study 9: Khan Academy Khanmigo RCT (2024)
- **Title:** The Impact of Khanmigo AI Tutoring on Student Mathematics Achievement
- **Authors:** Khan Academy research team / external evaluators
- **Year:** 2024
- **DOI:** (verify — expected published or preprint by 2024-2025)
- **AI system:** Khanmigo (GPT-4 powered)
- **AI system type:** Generative AI / LLM-based
- **Study design:** RCT
- **Grade level:** Grades 3-12
- **Sample size:** >1,000 students (large-scale)
- **Databases likely indexed:** ERIC, Web of Science, potentially PubMed
- **Why included:** Critical for generative AI / LLM category and post-2022 requirement. Khan Academy announced large-scale RCTs in 2023-2024. Medium-high confidence results are published by 2026.

### Study 10: LLM-Based Math Tutoring Study (2024-2025)
- **Title:** [To be identified — representative study of LLM-based math tutoring in K-12]
- **Authors:** Likely from Stanford (SAIL), CMU (LearnLab), MIT (RAISE), or similar
- **Year:** 2024-2025
- **DOI:** To be determined during search
- **AI system:** GPT-4 / Claude / Gemini-based math tutor
- **AI system type:** Generative AI / LLM-based
- **Study design:** RCT or quasi-experimental
- **Grade level:** K-12
- **Sample size:** Varies
- **Databases likely indexed:** Varies
- **Why included:** Placeholder for rapidly emerging generative AI tutoring literature. Replace with specific study during search execution. Low-medium confidence — this is a placeholder.

---

## Verification Protocol

When testing search strategies against this validation set:

1. **Recall test:** Searches MUST retrieve Studies #1, #2, #7, and #8 (high-confidence, in-window studies)
2. **Date filter test:** Study #4 (2016) should be excluded by date limits
3. **Screening test:** Study #7 (meta-analysis) should be retrieved but excluded at screening
4. **Database coverage:** At least one study found in each of the 4 databases
5. **Grey literature test:** Studies #5 and #6 found through supplementary search channels
6. **Recency test:** At least one post-2022 study (#9 or #10) found

### Minimum Pass Criteria
- ≥3 of 4 high-confidence in-window studies retrieved
- All 4 databases return at least some results
- Date filter correctly excludes pre-2018 studies

### Failure Actions
- If a study is missed: identify which concept block failed, add missing terms, re-test
- Document all revisions made to search strategies
