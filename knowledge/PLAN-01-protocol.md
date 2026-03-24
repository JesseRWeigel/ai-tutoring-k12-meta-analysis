# Phase 1: Protocol Development — Plan

**Phase goal:** Develop review protocol, define eligibility criteria, register on PROSPERO
**Created:** 2026-03-24
**Status:** draft
**Research basis:** knowledge/RESEARCH-phase1.md

---

## Wave 1: Define Eligibility Criteria (tasks run sequentially)

### Task 1.1: Draft PICO eligibility criteria
**Description:** Formalize inclusion/exclusion criteria from the PICO framework into a protocol-ready specification.
**Input:** RESEARCH-phase1.md Section 6.1 (AI definition), Section 3 (outcome measures)
**Output:** `knowledge/protocol/eligibility-criteria.md`
**Details:**
- Population: K-12 students (ages 5-18, grades K-12, any country)
- Intervention: AI-powered tutoring systems (operationalized per the AI definition rubric — must use ML, knowledge tracing, NLP, neural networks, or LLMs; exclude simple branching logic)
- Comparator: Traditional instruction, business-as-usual, no tutoring, or non-AI technology
- Outcome: Mathematics achievement measured by standardized tests, researcher-developed assessments with reported reliability, or curriculum-embedded assessments external to the AI platform
- Study design: RCTs (individual or cluster) and quasi-experimental designs with a control/comparison group
- Date: Published 2018-01-01 through 2026-12-31
- Language: English (document as limitation)
- Minimum intervention duration: >= 2 weeks (exclude single-session lab studies)
- Include a decision tree for classifying borderline AI systems (e.g., ALEKS, DreamBox, Khan Academy pre-Khanmigo)
- Include grey literature (dissertations, conference papers, technical reports)

### Task 1.2: Define outcome hierarchy and effect size extraction rules
**Description:** Specify the priority order for selecting outcomes and the rules for computing effect sizes.
**Input:** RESEARCH-phase1.md Section 3 (outcome measures), Section 6.3-6.4 (multiple outcomes/arms)
**Output:** `knowledge/protocol/outcome-extraction-rules.md`
**Details:**
- Outcome priority: standardized test > researcher-developed > curriculum-embedded
- Score priority: total math score > broadest subtest > specific subtest
- Effect size: Hedges' g (SMD with small-sample correction)
- Extraction priority: adjusted means from ANCOVA > pre/post means+SDs > test statistics > p-values
- For cluster-RCTs without clustering adjustment: apply design effect correction (ICC = 0.20 default for classroom-level, 0.15 for school-level, per Hedges & Hedberg 2007)
- For multiple treatment arms: split shared control group n
- For multiple outcomes within a study: use robust variance estimation (RVE) as primary, single-outcome selection as sensitivity analysis
- Exclude platform-internal metrics with no external validation

---

## Wave 2: Design Data Extraction and Quality Assessment (can run in parallel)

### Task 2.1: Design data extraction form
**Description:** Create a comprehensive extraction form template covering study characteristics, participant demographics, intervention details, outcomes, and effect size data.
**Input:** RESEARCH-phase1.md Section 5.1 (moderator coding scheme)
**Output:** `data/extraction/extraction-form-template.md`
**Details:**
Fields organized into sections:
- **Study ID**: author, year, title, DOI, publication type, country
- **Population**: N (treatment, control), grade level, age, % female, % FRL/low-SES, % ELL, % special education, prior math achievement level, setting (urban/suburban/rural)
- **Intervention**: AI system name, AI type (knowledge-tracing / adaptive platform / generative AI / game-based / hybrid), specific AI techniques, math content domain, dosage (hours/week, total weeks, total hours), implementation context (supplemental/replacement/homework), delivery mode, teacher role
- **Comparator**: Description, type (BAU/active/no tutoring)
- **Study design**: RCT-individual, RCT-cluster, quasi-experimental, randomization unit, attrition rate, ITT vs per-protocol
- **Outcome**: Measure name, measure type (standardized/researcher/curriculum), reliability reported, math domain assessed, time of assessment, near vs. far transfer
- **Effect size data**: Means, SDs, Ns per group (pre and post), adjusted means, test statistics, CIs, p-values
- **Risk of bias**: Developer involvement (yes/no/partial), funding source, pandemic-era (yes/no)
- **Notes**: Free text for unusual features

### Task 2.2: Prepare RoB 2 and ROBINS-I assessment templates
**Description:** Create study quality assessment templates tailored to AI tutoring studies.
**Input:** RESEARCH-phase1.md Section 6.6 (domain-specific bias threats)
**Output:** `data/extraction/rob2-template.md`, `data/extraction/robins-i-template.md`
**Details:**
- RoB 2 domains: randomization, deviations from intended intervention, missing outcome data, measurement of outcome, selection of reported result
- Add signaling questions specific to AI tutoring: Was AI system usage monitored? Was the comparison condition clearly described? Were outcome measures independent of the AI platform?
- ROBINS-I domains: confounding, selection, classification of intervention, deviations, missing data, measurement, reported result
- Create summary judgment rubric (low/some concerns/high for RoB 2; low/moderate/serious/critical for ROBINS-I)

---

## Wave 3: Specify Analysis Plan (sequential after Wave 1)

### Task 3.1: Write statistical analysis plan
**Description:** Formalize the complete analysis plan including primary analysis, subgroup analyses, meta-regression, sensitivity analyses, and publication bias assessment.
**Input:** RESEARCH-phase1.md Sections 4, 5.2-5.3, 6.7
**Output:** `knowledge/protocol/analysis-plan.md`
**Details:**
- **Primary analysis:** Random-effects meta-analysis (REML estimator), Hedges' g, forest plot
- **Heterogeneity:** Q, I², tau², prediction interval; interpret per Cochrane guidelines
- **Subgroup analyses (pre-specified):**
  - Grade level band (elementary / middle / high school)
  - Comparison condition (traditional instruction / no tutoring)
  - AI system type (knowledge-tracing / adaptive platform / generative AI)
  - Study design (RCT / quasi-experimental)
  - Developer involvement (developer-led / independent)
  - Implementation context (supplemental / replacement)
- **Meta-regression (if k >= 10):**
  - Total dosage hours
  - Publication year
  - Sample size
- **Sensitivity analyses:**
  - RCT-only (exclude quasi-experimental)
  - Low/some-concerns RoB only (exclude high RoB)
  - Exclude developer-funded studies
  - Exclude platform-internal outcomes
  - Exclude pandemic-era studies
  - Fixed-effect model comparison
  - Leave-one-out
- **Publication bias:**
  - Funnel plot + Egger's test (if k >= 10)
  - Trim-and-fill
  - PET-PEESE
  - Selection models (if feasible)
- **Certainty of evidence:** GRADE framework
- **Software:** R (`metafor`, `clubSandwich`, `meta`, `dmetar`)
- **RVE:** Use `clubSandwich` for robust variance estimation with correlated effects

### Task 3.2: Define PROSPERO registration fields
**Description:** Prepare all required and optional PROSPERO fields for protocol registration.
**Input:** All prior protocol documents
**Output:** `knowledge/protocol/prospero-registration.md`
**Details:**
- Title, named contacts, ORCID
- Review question, searches, condition/domain, participants, intervention, comparator, outcome
- Data extraction, risk of bias, strategy for data synthesis
- Analysis of subgroups, dissemination plans
- Timeline, funding, conflicts of interest
- Note: PROSPERO registration should be submitted before formal searches begin

---

## Wave 4: Assemble and Finalize Protocol

### Task 4.1: Assemble full protocol document
**Description:** Combine all protocol components into a single PRISMA-P compliant protocol document.
**Input:** All outputs from Waves 1-3
**Output:** `knowledge/protocol/PROTOCOL-v1.md`
**Details:**
- Follow PRISMA-P 2015 checklist structure
- Include: rationale, objectives, eligibility criteria, information sources, search strategy (draft), study selection process, data extraction, risk of bias assessment, data synthesis plan, meta-bias assessment, confidence in cumulative evidence
- Mark sections that will be finalized in Phase 2 (e.g., final search strings)

### Task 4.2: Protocol review checklist
**Description:** Self-check protocol against PRISMA-P checklist and common protocol issues.
**Input:** PROTOCOL-v1.md
**Output:** Checklist verification in `knowledge/protocol/protocol-checklist.md`
**Details:**
- Verify all 17 PRISMA-P items addressed
- Check internal consistency (eligibility criteria match analysis plan)
- Verify all moderator analyses have clear operationalization
- Confirm effect size rules cover all anticipated scenarios
- Flag any items needing user decision

---

## Dependencies

```
Wave 1: Task 1.1 → Task 1.2 (sequential — outcome rules depend on eligibility)
Wave 2: Task 2.1 + Task 2.2 (parallel — independent of each other, depend on Wave 1)
Wave 3: Task 3.1 → Task 3.2 (sequential — PROSPERO needs analysis plan)
Wave 4: Task 4.1 → Task 4.2 (sequential — checklist needs assembled protocol)

Wave 1 → Wave 2 (parallel start)
Wave 1 → Wave 3 (parallel start)
Wave 2 + Wave 3 → Wave 4
```

## Estimated Task Count: 8 tasks across 4 waves
