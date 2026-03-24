# Eligibility Criteria

## Inclusion Criteria

### Population
- Students enrolled in kindergarten through grade 12 (K-12), or equivalent international grade levels (ages approximately 5-18)
- Any country or geographic region
- General education and special education populations both eligible
- No restrictions on demographic characteristics (sex, race/ethnicity, SES)

### Intervention
- AI-powered tutoring systems used for mathematics instruction or practice
- **Operational definition of "AI-powered":** The tutoring system must employ one or more of the following computational techniques for adapting to individual student learning:
  1. Machine learning algorithms (supervised, unsupervised, or reinforcement learning)
  2. Bayesian knowledge tracing or deep knowledge tracing
  3. Natural language processing or understanding (including LLM-based systems)
  4. Neural network-based student modeling
  5. Knowledge space theory with adaptive item selection (e.g., ALEKS)
  6. Expert systems with rule-based reasoning that adapts to student performance patterns
- The system must interact directly with students (not teacher-only analytics tools)
- Delivery via any digital device (computer, tablet, smartphone)

### Comparator
At least one of the following comparison conditions:
- **Business-as-usual (BAU):** Regular classroom mathematics instruction without the AI tutoring system
- **Active control:** Non-AI educational technology (e.g., digital worksheets, non-adaptive software)
- **No tutoring:** Waitlist, no-treatment, or attention control
- **Human tutoring:** One-on-one or small-group human tutoring (for direct comparison)

### Outcomes
- Mathematics achievement as measured by:
  1. Standardized achievement tests (e.g., MAP, state assessments, STAR Math)
  2. Researcher-developed content assessments with reported reliability (Cronbach's α ≥ 0.60)
  3. Curriculum-embedded assessments administered independently of the AI platform
- Must report sufficient data to compute or estimate a standardized mean difference (means + SDs, or test statistics, or exact p-values with sample sizes)

### Study Design
- Randomized controlled trials (individual or cluster randomization)
- Quasi-experimental designs with a non-equivalent comparison group and pre-test data
- Minimum sample size: N ≥ 20 total (treatment + control)

### Publication
- Published between January 1, 2018 and December 31, 2026
- English language (full text)
- Peer-reviewed journal articles, conference papers (full papers, not abstracts-only), dissertations, technical reports, and preprints

### Intervention Duration
- Minimum 2 weeks of intervention exposure
- No maximum duration limit

---

## Exclusion Criteria

1. **Non-AI systems:** Tutoring software using only fixed branching logic (if score < X, show easier problem) without student modeling or learning algorithms
2. **Platform-internal outcomes only:** Studies reporting only platform-generated metrics (e.g., mastery badges, levels completed) with no external achievement measure
3. **No comparison group:** Single-group pre-post designs without a control or comparison group
4. **Non-mathematics outcomes only:** Studies measuring only attitudes, self-efficacy, motivation, or engagement without a mathematics achievement measure
5. **Duplicate reports:** When multiple publications report the same study sample, retain the most complete report; extract unique outcomes from secondary reports
6. **Single-session studies:** Interventions lasting less than 2 weeks or consisting of a single session
7. **University/college students:** Post-secondary populations, even if the math content is remedial
8. **Teacher training studies:** Studies where the AI system is used to train teachers rather than tutor students directly
9. **Non-empirical:** Reviews, commentaries, editorials, protocol papers without results
10. **Insufficient data:** Studies that do not report and cannot provide (after author contact) sufficient statistical information to compute an effect size

---

## AI System Classification Decision Tree

For each candidate study, apply this decision tree to determine AI eligibility:

```
Q1: Does the system interact directly with students for math learning?
    NO  → EXCLUDE (teacher-only tool)
    YES → Q2

Q2: Does the system adapt its behavior based on individual student responses?
    NO  → EXCLUDE (static content delivery)
    YES → Q3

Q3: What computational technique drives the adaptation?

    A) Machine learning (supervised/unsupervised/RL)          → INCLUDE (High confidence)
    B) Bayesian or deep knowledge tracing                     → INCLUDE (High confidence)
    C) Natural language processing / LLM                      → INCLUDE (High confidence)
    D) Neural network student modeling                        → INCLUDE (High confidence)
    E) Knowledge space theory with adaptive item selection    → INCLUDE (Medium confidence)
    F) Rule-based expert system with pattern adaptation       → INCLUDE (Medium confidence)
    G) Algorithm described as "adaptive" but technique
       not specified in publication                           → Q4
    H) Fixed threshold branching only (e.g., if <70%,
       show easier problems)                                  → EXCLUDE

Q4: Can the AI technique be determined from supplementary sources?
    - Check: developer website, technical documentation, prior publications about the system
    - Contact developers if needed

    TECHNIQUE IDENTIFIED → Return to Q3
    TECHNIQUE UNKNOWN    → INCLUDE with LOW confidence; conduct sensitivity
                           analysis excluding low-confidence classifications
```

### Confidence Ratings

| Rating | Definition | Action |
|--------|-----------|--------|
| **High** | AI technique clearly described in study or developer documentation | Include in all analyses |
| **Medium** | System uses known adaptive technique but details are sparse | Include in primary analysis; note in limitations |
| **Low** | System marketed as "AI" but technique cannot be verified | Include in primary analysis; exclude in sensitivity analysis |

---

## Named System Pre-Classifications

Based on available documentation (to be verified during screening):

| System | AI Technique | Confidence | Classification |
|--------|-------------|------------|----------------|
| Carnegie Learning / Cognitive Tutor / MATHia | Bayesian knowledge tracing, model tracing | High | INCLUDE |
| ALEKS | Knowledge space theory, adaptive item selection | Medium | INCLUDE |
| ASSISTments | Bayesian knowledge tracing, ML-based hints | High | INCLUDE |
| DreamBox Learning | Adaptive engine (proprietary, described as ML-based) | Medium | INCLUDE |
| Khan Academy (pre-2023) | Recommendation algorithm, knowledge map | Low | INCLUDE (sensitivity) |
| Khanmigo (2023+) | LLM-based conversational tutoring (GPT-4) | High | INCLUDE |
| IXL | Adaptive question selection (proprietary algorithm) | Low | INCLUDE (sensitivity) |
| Squirrel AI | Deep learning, knowledge tracing | High | INCLUDE |
| i-Ready | Adaptive diagnostic + instruction (proprietary) | Medium | INCLUDE |
| Zearn | Adaptive sequencing (limited documentation) | Low | INCLUDE (sensitivity) |
| ST Math | Visual approach, some adaptive elements | Low | INCLUDE (sensitivity) |
| Photomath | Computer vision + step-by-step solving | Medium | INCLUDE |
| Mathspace | Adaptive practice with worked examples | Medium | INCLUDE |

*Note: These pre-classifications are preliminary. Each study's specific implementation must be evaluated individually during screening.*

---

## Screening Process

### Stage 1: Title/Abstract Screening
- Apply to all deduplicated records
- Dual independent screening recommended (or single screener + 20% verification sample)
- Include if: mentions AI/adaptive/intelligent tutoring AND K-12/school-age AND mathematics AND empirical study
- Exclude if: clearly not relevant (wrong population, wrong subject, no intervention, non-empirical)
- When in doubt: advance to full-text screening

### Stage 2: Full-Text Screening
- Apply all inclusion/exclusion criteria
- Apply AI classification decision tree
- Record exclusion reason for each excluded study (primary reason only)
- Exclusion reason categories:
  1. Wrong population (not K-12)
  2. Wrong intervention (not AI-powered per decision tree)
  3. Wrong comparator (no comparison group)
  4. Wrong outcome (no math achievement measure)
  5. Wrong study design (not RCT or quasi-experimental)
  6. Wrong date range (outside 2018-2026)
  7. Insufficient data (cannot compute effect size)
  8. Duplicate report
  9. Duration too short (< 2 weeks)
  10. Language (not English full text)
