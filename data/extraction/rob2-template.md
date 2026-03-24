# Risk of Bias Assessment — RoB 2 (for RCTs)

**Study ID:** _______________  **Assessor:** _______________  **Date:** _______________

---

## Domain 1: Bias arising from the randomization process

| Signaling Question | Response | Notes |
|-------------------|----------|-------|
| 1.1 Was the allocation sequence random? | [ ] Y  [ ] PY  [ ] PN  [ ] N  [ ] NI | |
| 1.2 Was the allocation sequence concealed until participants were enrolled and assigned? | [ ] Y  [ ] PY  [ ] PN  [ ] N  [ ] NI | |
| 1.3 Did baseline differences between groups suggest a problem with the randomization? | [ ] Y  [ ] PY  [ ] PN  [ ] N  [ ] NI | |

**Domain 1 judgment:** [ ] Low  [ ] Some concerns  [ ] High

---

## Domain 2: Bias due to deviations from intended interventions

*Effect of assignment (intention-to-treat)*

| Signaling Question | Response | Notes |
|-------------------|----------|-------|
| 2.1 Were participants aware of their assigned intervention during the trial? | [ ] Y  [ ] PY  [ ] PN  [ ] N  [ ] NI | *Note: blinding is typically impossible in ed-tech studies — participants know if they are using AI tutoring* |
| 2.2 Were carers and people delivering the interventions aware of the assigned intervention? | [ ] Y  [ ] PY  [ ] PN  [ ] N  [ ] NI | *Teachers usually know which students have AI access* |
| 2.3 If Y/PY to 2.1 or 2.2: Were there deviations from the intended intervention that arose because of the experimental context? | [ ] Y  [ ] PY  [ ] PN  [ ] N  [ ] NI | *e.g., teachers compensating for control group, control students accessing AI tools independently* |
| 2.4 If Y/PY to 2.3: Were these deviations likely to have affected the outcome? | [ ] Y  [ ] PY  [ ] PN  [ ] N  [ ] NI | |
| 2.5 If Y/PY to 2.4: Were these deviations from intended intervention balanced between groups? | [ ] Y  [ ] PY  [ ] PN  [ ] N  [ ] NI | |
| 2.6 Was an appropriate analysis used to estimate the effect of assignment? | [ ] Y  [ ] PY  [ ] PN  [ ] N  [ ] NI | *Was ITT analysis used?* |
| 2.7 If N/PN to 2.6: Was there potential for a substantial impact on the result? | [ ] Y  [ ] PY  [ ] PN  [ ] N  [ ] NI | |

**AI-tutoring-specific considerations:**
- Was contamination assessed? (Control students accessing AI tutoring tools outside the study, especially post-2023 ChatGPT)
- Was implementation fidelity monitored? (Did treatment students actually use the AI system as intended?)
- Was dosage/usage data reported for the treatment group?

**Domain 2 judgment:** [ ] Low  [ ] Some concerns  [ ] High

---

## Domain 3: Bias due to missing outcome data

| Signaling Question | Response | Notes |
|-------------------|----------|-------|
| 3.1 Were data for this outcome available for all, or nearly all, participants randomized? | [ ] Y  [ ] PY  [ ] PN  [ ] N  [ ] NI | *Report attrition rate: T = ___%, C = ___% * |
| 3.2 If N/PN to 3.1: Is there evidence that the result was not biased by missing outcome data? | [ ] Y  [ ] PY  [ ] PN  [ ] N  [ ] NI | |
| 3.3 If N/PN to 3.2: Could missingness depend on the outcome? | [ ] Y  [ ] PY  [ ] PN  [ ] N  [ ] NI | *e.g., students who struggled with AI system more likely to drop out* |
| 3.4 If Y/PY to 3.3: Is it likely that missingness depended on the true value of the outcome? | [ ] Y  [ ] PY  [ ] PN  [ ] N  [ ] NI | |

**Threshold:** Attrition > 20% overall or > 10% differential between groups → flag as concerning

**Domain 3 judgment:** [ ] Low  [ ] Some concerns  [ ] High

---

## Domain 4: Bias in measurement of the outcome

| Signaling Question | Response | Notes |
|-------------------|----------|-------|
| 4.1 Was the method of measuring the outcome inappropriate? | [ ] Y  [ ] PY  [ ] PN  [ ] N  [ ] NI | |
| 4.2 Could measurement or ascertainment of the outcome have differed between groups? | [ ] Y  [ ] PY  [ ] PN  [ ] N  [ ] NI | *e.g., different tests for T and C; platform-internal assessment for T only* |
| 4.3 If N/PN to 4.2: Were outcome assessors aware of the intervention received? | [ ] Y  [ ] PY  [ ] PN  [ ] N  [ ] NI | *Standardized tests are typically immune to assessor bias* |
| 4.4 If Y/PY to 4.3: Could assessment of the outcome have been influenced by knowledge of intervention? | [ ] Y  [ ] PY  [ ] PN  [ ] N  [ ] NI | |
| 4.5 If Y/PY to 4.4: Is it likely that assessment of the outcome was influenced by knowledge of intervention? | [ ] Y  [ ] PY  [ ] PN  [ ] N  [ ] NI | |

**AI-tutoring-specific considerations:**
- Is the outcome measure independent of the AI platform? (Platform-internal measures → high risk)
- Is this a near-transfer or far-transfer measure? (Near-transfer to AI-trained content → potential teaching-to-the-test bias)
- Was the same assessment instrument used for both groups?

**Domain 4 judgment:** [ ] Low  [ ] Some concerns  [ ] High

---

## Domain 5: Bias in selection of the reported result

| Signaling Question | Response | Notes |
|-------------------|----------|-------|
| 5.1 Were the data that produced this result analyzed in accordance with a pre-specified analysis plan? | [ ] Y  [ ] PY  [ ] PN  [ ] N  [ ] NI | *Was the study pre-registered? Check trial registries.* |
| 5.2 Is the numerical result likely to have been selected on the basis of results from multiple eligible outcome measurements? | [ ] Y  [ ] PY  [ ] PN  [ ] N  [ ] NI | |
| 5.3 Is the numerical result likely to have been selected on the basis of results from multiple eligible analyses? | [ ] Y  [ ] PY  [ ] PN  [ ] N  [ ] NI | |

**AI-tutoring-specific considerations:**
- Did the study report all pre-specified outcomes?
- Were multiple math subtests administered but only some reported?
- Was the chosen analysis method (ITT vs. per-protocol, covariates included) pre-specified?

**Domain 5 judgment:** [ ] Low  [ ] Some concerns  [ ] High

---

## Overall Risk of Bias

| Domain | Judgment |
|--------|----------|
| 1. Randomization | |
| 2. Deviations from interventions | |
| 3. Missing outcome data | |
| 4. Measurement of outcome | |
| 5. Selection of reported result | |
| **Overall** | [ ] Low  [ ] Some concerns  [ ] High |

**Overall judgment algorithm:**
- **Low risk:** Low risk in all domains
- **Some concerns:** Some concerns in at least one domain, no high risk in any domain
- **High risk:** High risk in at least one domain, OR some concerns in multiple domains in a way that substantially lowers confidence

**Summary justification:**

_______________________________________________________________________________
