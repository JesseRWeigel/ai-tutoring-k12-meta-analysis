# Domain Research: AI Tutoring Systems for K-12 Mathematics Achievement

**Date:** 2026-03-24
**Purpose:** Inform protocol development for systematic review and meta-analysis
**Research Mode:** Balanced

---

## 1. Key Terms and Controlled Vocabulary

### 1.1 Core Concept Blocks (PICO → Search)

| Block | Concept | Role |
|-------|---------|------|
| A | AI-powered tutoring systems | Intervention |
| B | K-12 students | Population |
| C | Mathematics | Domain |
| D | Achievement / learning outcomes | Outcome |

### 1.2 MeSH Terms (PubMed)

- **Intervention:** "Computer-Assisted Instruction"[MeSH], "Artificial Intelligence"[MeSH]
- **Population:** "Students"[MeSH], "Child"[MeSH], "Adolescent"[MeSH], "Schools"[MeSH]
- **Domain:** "Mathematics"[MeSH]
- **Outcome:** "Educational Measurement"[MeSH], "Academic Performance"[MeSH]

### 1.3 ERIC Descriptors

- **Intervention:** "Intelligent Tutoring Systems", "Computer Assisted Instruction", "Artificial Intelligence", "Adaptive Learning Systems", "Personalized Learning"
- **Population:** "Elementary School Students", "Middle School Students", "High School Students"
- **Domain:** "Mathematics Instruction", "Mathematics Achievement", "Arithmetic", "Algebra", "Geometry"
- **Outcome:** "Academic Achievement", "Achievement Gains", "Standardized Tests", "Pretests Posttests"

### 1.4 PsycINFO Thesaurus Terms

- **Intervention:** "Intelligent Tutoring Systems", "Computer Assisted Instruction", "Artificial Intelligence"
- **Population:** "Elementary School Students", "Middle School Students", "High School Students"
- **Domain:** "Mathematics", "Mathematics Education", "Mathematics Achievement"
- **Outcome:** "Academic Achievement"

### 1.5 Free-Text Terms (All Databases)

**Block A — AI Tutoring (OR):**
"intelligent tutor*", "AI tutor*", "AI-powered tutor*", "AI-based tutor*", "adaptive tutor*", "adaptive learning", "personalized learning system*", "cognitive tutor*", "conversational tutor*", "chatbot tutor*", "virtual tutor*", "digital tutor*", "automated tutor*", "knowledge tracing", "Bayesian knowledge tracing"

**Named Systems:** Carnegie Learning, Cognitive Tutor, MATHia, ALEKS, DreamBox, Khan Academy, Khanmigo, IXL, ASSISTments, Squirrel AI, Photomath, Zearn, ST Math, Imagine Math, i-Ready, Mathspace, Century Tech, Third Space Learning

**Block B — K-12 (OR):**
"K-12", "K12", "primary school*", "elementary school*", "middle school*", "high school*", "secondary school*", "grade 1" through "grade 12", "child*", "adolescen*"

**Block C — Mathematics (OR):**
"mathematic*", "math", "arithmetic", "algebra*", "geometry", "calculus", "numeracy", "number sense", "mathematical reasoning"

**Block D — Achievement (OR):**
"achievement", "academic performance", "learning outcome*", "learning gain*", "test score*", "posttest", "proficiency", "attainment"

---

## 2. Existing Systematic Reviews — Gap Analysis

| Review | Scope | Key Finding | Our Differentiator |
|--------|-------|-------------|-------------------|
| Kulik & Fletcher (2016) | ITS all subjects, all ages | d = 0.66 | We focus on K-12 math, 2018-2026, modern AI |
| Steenbergen-Hu & Cooper (2013) | ITS in K-12 | d = 0.09 (vs teacher), 0.36 (vs no tutor) | Predates modern AI/ML systems |
| Fang et al. (2019) | Computer tutoring, math | d ~ 0.20-0.40 | Includes non-AI systems; we restrict to AI-powered |
| Li & Ma (2010) | Computer tech, math | d = 0.28 | Very broad; predates AI tutoring era |
| Cheung & Slavin (2013) | Ed tech in math K-12 | d = 0.15 | Pre-AI era; all ed-tech |

**Primary gap:** No existing meta-analysis synthesizes modern AI tutoring (2018-2026, post-transformer/LLM era) specifically for K-12 mathematics. The 2018-2026 window captures the watershed in AI capabilities that prior reviews missed.

---

## 3. Common Outcome Measures

### Standardized Assessments
- MAP (Measures of Academic Progress) — most common
- State standardized tests (SBAC, PARCC, STAAR, etc.)
- STAR Math, KeyMath, AIMSweb
- SAT/ACT math (high school)

### Researcher-Developed Measures
- Pre/post content knowledge tests (quality varies)
- Often built from released state test items
- Require reported reliability (Cronbach's alpha)

### Outcome Hierarchy for This Review
1. Standardized test (external) — preferred
2. Researcher-developed with reported reliability
3. Curriculum-embedded (if independent of AI platform)
4. **Exclude:** Platform-internal metrics only (mastery badges, etc.)

---

## 4. Effect Size Benchmarks

| Source | Context | Effect Size (d) |
|--------|---------|----------------|
| Kulik & Fletcher (2016) | ITS overall | 0.66 |
| Steenbergen-Hu & Cooper (2013) | ITS K-12 vs. teacher | 0.09 |
| Steenbergen-Hu & Cooper (2013) | ITS K-12 vs. no tutoring | 0.36 |
| Fang et al. (2019) | Computer tutoring, math | 0.20-0.40 |
| Cheung & Slavin (2013) | Ed tech K-12 math | 0.15 |
| What Works Clearinghouse | "Substantively important" | >= 0.25 |

**Expected range for our review:** d = 0.15-0.40 (AI tutoring vs. traditional instruction)

---

## 5. Moderator Variables

### Priority 1 (Pre-specified subgroup analyses)
1. **Grade level band:** Elementary (K-5), Middle (6-8), High school (9-12)
2. **Comparison condition:** Traditional instruction vs. no tutoring
3. **AI system type:** Knowledge-tracing / adaptive platform / generative AI

### Priority 2
4. Dosage (total hours)
5. Implementation context (supplemental vs. replacement)
6. Study design (RCT vs. quasi-experimental)
7. Developer involvement (developer-led vs. independent)

### Priority 3
8. SES / student demographics
9. Math content domain
10. Pandemic-era (yes/no)

### Meta-Regression Candidates (continuous, if k >= 10)
- Total dosage hours, publication year, sample size, attrition rate

---

## 6. Methodological Considerations

### 6.1 Defining "AI-Powered"
**Include:** Systems using ML, Bayesian knowledge tracing, deep knowledge tracing, NLP/LLMs, neural network student modeling, reinforcement learning, or automated reasoning with adaptive behavior.
**Exclude:** Simple branching logic, fixed percent-correct thresholds, digital textbooks without adaptation, calculator tools.
**Grey area:** ALEKS (knowledge space theory), DreamBox (proprietary adaptive engine), Khan Academy pre-Khanmigo. Requires decision tree in protocol.

### 6.2 Clustering Adjustment
Cluster-RCTs without clustering correction: apply design effect (DEFF = 1 + (m-1) * ICC). Default ICCs: classroom = 0.20, school = 0.15 (Hedges & Hedberg, 2007).

### 6.3 Multiple Outcomes
Primary: Robust Variance Estimation (RVE) via `clubSandwich`. Sensitivity: single-outcome selection per hierarchy.

### 6.4 Publication Bias
Funnel plot, Egger's test, trim-and-fill, PET-PEESE, selection models. Include grey literature. Search trial registries for unpublished studies.

### 6.5 Domain-Specific Bias Threats
- Developer involvement bias (larger effects when developer runs study)
- Hawthorne/novelty effects (longer studies more reliable)
- Teaching to the test (platform-internal vs. external outcomes)
- Contamination (post-2023 ChatGPT availability in control groups)
- Pandemic confound (2020-2021 remote learning disruption)

### 6.6 Equity Lens
Code demographic composition. Examine interaction effects (AI tutoring x SES, x prior achievement). Note studies targeting underserved populations.

---

## 7. Database Coverage Assessment

| Database | Expected Contribution |
|----------|----------------------|
| **ERIC** | Primary source — best ed-tech vocabulary, highest yield |
| **PsycINFO** | Strong complement — learning sciences framing |
| **Web of Science** | AI/CS crossover papers, conference proceedings |
| **PubMed** | Low yield but needed for completeness |
| **Grey lit** | Dissertations (ProQuest), conference proceedings (AIED, EDM, LAK), IES/WWC reports, trial registries |

---

## References (for verification during formal search)

- Cheung & Slavin (2013). *Educational Research Review*, 9, 88-113.
- Hedges & Hedberg (2007). *EEPA*, 29(1), 60-87.
- Hedges, Tipton & Johnson (2010). *Research Synthesis Methods*, 1(1), 39-65.
- Kulik & Fletcher (2016). *Review of Educational Research*, 86(1), 42-78.
- Li & Ma (2010). *Educational Psychology Review*, 22, 215-243.
- Steenbergen-Hu & Cooper (2013). *Journal of Educational Psychology*, 105(4), 970-987.
