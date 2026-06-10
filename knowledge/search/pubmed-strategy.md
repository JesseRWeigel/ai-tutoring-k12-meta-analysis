# PubMed/MEDLINE Search Strategy

**Database:** PubMed/MEDLINE
**Platform/Interface:** PubMed (NLM)
**Date range coverage:** January 2018 – December 2026
**Date executed:** [TBD — to be filled when search is run]
**Expected yield:** 50–100 records

## Search String

| Line | Search Terms | Results |
|------|-------------|---------|
| 1 | "Computer-Assisted Instruction"[MeSH] OR "Artificial Intelligence"[MeSH] | [TBD] |
| 2 | "intelligent tutor*"[tiab] OR "AI tutor*"[tiab] OR "AI-powered tutor*"[tiab] OR "AI-based tutor*"[tiab] OR "adaptive tutor*"[tiab] OR "adaptive learning"[tiab] OR "personalized learning system*"[tiab] OR "cognitive tutor*"[tiab] OR "conversational tutor*"[tiab] OR "chatbot tutor*"[tiab] OR "virtual tutor*"[tiab] OR "digital tutor*"[tiab] OR "automated tutor*"[tiab] OR "knowledge tracing"[tiab] OR "Bayesian knowledge tracing"[tiab] | [TBD] |
| 3 | "Carnegie Learning"[tiab] OR "Cognitive Tutor"[tiab] OR "MATHia"[tiab] OR "ALEKS"[tiab] OR "DreamBox"[tiab] OR "Khan Academy"[tiab] OR "Khanmigo"[tiab] OR "IXL"[tiab] OR "ASSISTments"[tiab] OR "Squirrel AI"[tiab] OR "Photomath"[tiab] OR "Zearn"[tiab] OR "ST Math"[tiab] OR "Imagine Math"[tiab] OR "i-Ready"[tiab] OR "Mathspace"[tiab] OR "Century Tech"[tiab] OR "Third Space Learning"[tiab] | [TBD] |
| 4 | #1 OR #2 OR #3 | [TBD] |
| 5 | "Students"[MeSH] OR "Child"[MeSH] OR "Adolescent"[MeSH] OR "Schools"[MeSH] | [TBD] |
| 6 | "K-12"[tiab] OR "K12"[tiab] OR "primary school*"[tiab] OR "elementary school*"[tiab] OR "middle school*"[tiab] OR "high school*"[tiab] OR "secondary school*"[tiab] OR "child*"[tiab] OR "adolescen*"[tiab] | [TBD] |
| 7 | #5 OR #6 | [TBD] |
| 8 | "Mathematics"[MeSH] | [TBD] |
| 9 | "mathematic*"[tiab] OR "math"[tiab] OR "arithmetic"[tiab] OR "algebra*"[tiab] OR "geometry"[tiab] OR "calculus"[tiab] OR "numeracy"[tiab] OR "number sense"[tiab] OR "mathematical reasoning"[tiab] | [TBD] |
| 10 | #8 OR #9 | [TBD] |
| 11 | #4 AND #7 AND #10 | [TBD] |
| 12 | #11 AND 2018/01/01:2026/12/31[dp] AND English[la] | [TBD] |

## Notes
- Block A (AI tutoring) = Lines 1–3, combined in Line 4
- Block B (K-12 population) = Lines 5–6, combined in Line 7
- Block C (Mathematics) = Lines 8–9, combined in Line 10
- Block D (Achievement) intentionally omitted to maximize sensitivity; applied during screening
- MeSH terms supplement free-text to capture indexed articles with variant terminology
- Truncation (*) used for morphological variants (e.g., "tutor*" → tutoring, tutors, tutorial)
- Named systems as [tiab] since they won't appear in MeSH vocabulary
- No study design filter per protocol; RCT/quasi-experimental eligibility enforced at screening
