# Web of Science Search Strategy

**Database:** Web of Science Core Collection
**Platform/Interface:** Clarivate Web of Science
**Date range coverage:** January 2018 – December 2026
**Date executed:** [TBD — to be filled when search is run]
**Expected yield:** 150–300 records

## Search String

| Line | Search Terms | Results |
|------|-------------|---------|
| 1 | TS=("intelligent tutor*" OR "AI tutor*" OR "AI-powered tutor*" OR "AI-based tutor*" OR "adaptive tutor*" OR "adaptive learning" OR "personalized learning system*" OR "cognitive tutor*" OR "conversational tutor*" OR "chatbot tutor*" OR "virtual tutor*" OR "digital tutor*" OR "automated tutor*" OR "knowledge tracing" OR "Bayesian knowledge tracing") | [TBD] |
| 2 | TS=("Carnegie Learning" OR "Cognitive Tutor" OR "MATHia" OR "ALEKS" OR "DreamBox" OR "Khan Academy" OR "Khanmigo" OR "IXL" OR "ASSISTments" OR "Squirrel AI" OR "Photomath" OR "Zearn" OR "ST Math" OR "Imagine Math" OR "i-Ready" OR "Mathspace" OR "Century Tech" OR "Third Space Learning") | [TBD] |
| 3 | #1 OR #2 | [TBD] |
| 4 | TS=("K-12" OR "K12" OR "primary school*" OR "elementary school*" OR "middle school*" OR "high school*" OR "secondary school*" OR "child*" OR "adolescen*") | [TBD] |
| 5 | TS=("mathematic*" OR "math" OR "arithmetic" OR "algebra*" OR "geometry" OR "calculus" OR "numeracy" OR "number sense" OR "mathematical reasoning") | [TBD] |
| 6 | #3 AND #4 AND #5 | [TBD] |
| 7 | #6 AND PY=(2018-2026) AND LA=(English) | [TBD] |

## Notes
- Block A (AI tutoring) = Lines 1–2, combined in Line 3
- Block B (K-12 population) = Line 4
- Block C (Mathematics) = Line 5
- Block D (Achievement) intentionally omitted to maximize sensitivity; applied during screening
- Web of Science uses free-text only (no controlled vocabulary); TS= searches title, abstract, author keywords, Keywords Plus
- Named systems in separate line for readability, combined via OR in Line 3
- Core Collection includes SSCI, ESCI, CPCI-SSH — good for AI/CS crossover papers
- No study design filter per protocol; enforced at screening
