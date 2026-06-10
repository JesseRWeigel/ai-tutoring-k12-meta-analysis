# PRESS Checklist Self-Review

**Date:** 2026-03-24
**Reviewer:** Automated (self-review)
**Limitation:** Ideally an information specialist or librarian would perform an independent peer-review. This self-review is documented as a study limitation per PRESS 2015 guidelines (McGowan et al., 2016).

**Strategies Reviewed:**
- PubMed/MEDLINE (12 lines, MeSH + [tiab])
- ERIC via EBSCO (16 lines, DE + TI/AB)
- PsycINFO via EBSCO (16 lines, DE + TI/AB)
- Web of Science (7 lines, TS= free-text only)

---

## Domain 1: Translation of Research Question

PICO → Search blocks: P (K-12) = Block B, I (AI tutoring) = Block A, C (comparator) = omitted for sensitivity, O (math achievement) = Block C (math domain) with outcome terms omitted for sensitivity.

| Database | Rating | Notes |
|----------|--------|-------|
| PubMed | OK | All PICO elements appropriately translated. Omission of comparator and specific outcome terms is intentional and correct. |
| ERIC | OK | Same structure. Education-specific descriptors add precision. |
| PsycINFO | OK | Same structure. Psychology thesaurus terms complement ERIC. |
| Web of Science | OK | Same structure via free-text. Appropriate for interdisciplinary coverage. |

---

## Domain 2: Boolean Operators and Nesting

| Database | Rating | Notes |
|----------|--------|-------|
| PubMed | OK | OR within blocks (Lines 1-3→4, 5-6→7, 8-9→10), AND between blocks (Line 11), filters applied last (Line 12). Correct nesting. |
| ERIC | OK | OR within blocks (Lines 1-5→6, 7-9→10, 11-13→14), AND between blocks (Line 15), filters last (Line 16). Correct. |
| PsycINFO | OK | Parallel to ERIC structure. Correct. |
| Web of Science | OK | Compact structure (Lines 1-2→3, 4, 5→6→7). Fewer lines but same logical structure. Correct. |

---

## Domain 3: Subject Headings (Controlled Vocabulary)

| Database | Rating | Notes |
|----------|--------|-------|
| PubMed | OK | MeSH: "Computer-Assisted Instruction," "Artificial Intelligence," "Students," "Child," "Adolescent," "Schools," "Mathematics." Default explosion captures narrower terms. |
| ERIC | OK | DE: "Intelligent Tutoring Systems," "Computer Assisted Instruction," "Artificial Intelligence," "Adaptive Learning Systems," "Personalized Learning," grade-level descriptors, math descriptors. Comprehensive. |
| PsycINFO | OK | DE: "Intelligent Tutoring Systems," "Computer Assisted Instruction," "Artificial Intelligence," "Mathematics," "Mathematics Education," "Mathematics Achievement," "Academic Achievement." Appropriate thesaurus mapping. |
| Web of Science | N/A | No controlled vocabulary available — correct to use free-text only. |

**Note:** PubMed lacks a specific MeSH term for "Intelligent Tutoring Systems" — compensated by "Computer-Assisted Instruction"[MeSH] + "Artificial Intelligence"[MeSH] plus extensive [tiab] searching.

---

## Domain 4: Text Word Searching (Synonyms, Truncation, Spelling)

| Database | Rating | Notes |
|----------|--------|-------|
| PubMed | OK | 15 free-text terms + 18 named systems in Block A. Truncation (*) used correctly. |
| ERIC | OK | Same 15 free-text terms + 18 named systems, searched in both TI and AB fields. |
| PsycINFO | OK | Parallel to ERIC. Same terms. |
| Web of Science | OK | Same terms via TS= field (covers title, abstract, keywords). |

**Term consistency verified:** All 18 named AI tutoring systems appear in all 4 strategies. All 15 Block A free-text terms, all Block B terms, and all Block C terms are consistent across strategies.

**Truncation:** Correctly applied throughout. Key examples:
- `tutor*` → tutoring, tutors, tutorial, tutored
- `mathematic*` → mathematics, mathematical
- `algebra*` → algebra, algebraic
- `adolescen*` → adolescent, adolescents, adolescence
- `school*` → school, schools, schooling

**Spelling variants:** UK/US handled by truncation (e.g., "personali*" captures personalised/personalized). No additional variants needed.

**Potential additions (LOW priority, not required):**
- "technology-aided instruction" — used in some international studies (e.g., Muralidharan 2019)
- "computer-aided learning" — variant of "computer-assisted"
- These edge cases are likely captured by existing terms; risk of missing studies is very low.

---

## Domain 5: Spelling, Syntax, and Line Numbers

| Database | Rating | Notes |
|----------|--------|-------|
| PubMed | OK | [MeSH], [tiab], [dp], [la] tags correct. Line numbers sequential. Combination references accurate. |
| ERIC | OK | DE, TI, AB field codes correct for EBSCO. S-numbering (S1-S16) correct. |
| PsycINFO | OK | Parallel EBSCO syntax. Correct. |
| Web of Science | OK | TS=, PY=, LA= syntax correct for Clarivate. Line numbering correct. |

No typos, syntax errors, or line-numbering errors identified.

---

## Domain 6: Limits and Filters

| Database | Rating | Notes |
|----------|--------|-------|
| PubMed | OK | Date: 2018/01/01:2026/12/31[dp]. Language: English[la]. No study design filter. Appropriate. |
| ERIC | OK | Date: 20180101-20261231. Language: English. Appropriate. |
| PsycINFO | OK | PY: 2018-2026. Language: English. Appropriate. |
| Web of Science | OK | PY=(2018-2026). LA=(English). Appropriate. |

**Key decisions correctly implemented:**
- No study design filter (maximizes sensitivity; screen manually)
- No publication type filter (captures dissertations, conference papers, preprints)
- Date range 2018-2026 matches protocol
- English language limit documented as limitation

---

## Issues Summary

| # | Severity | Domain | Issue | Status |
|---|----------|--------|-------|--------|
| 1 | INFO | D1 | Block D (achievement) omitted from search | Intentional — documented |
| 2 | INFO | D6 | English language restriction | Standard — documented as limitation |
| 3 | LOW | D4 | "technology-aided/assisted" variants not explicitly included | Covered by existing terms; very low miss risk |
| 4 | N/A | All | Self-review rather than independent peer review | Documented as limitation per PRESS guidelines |

---

## Overall Assessment

**PASS**

All four search strategies are well-constructed with correct syntax, comprehensive controlled vocabulary, extensive text-word coverage including 18 named AI systems, and appropriate non-restrictive filters. No corrections needed. The deliberate omission of outcome/achievement terms and study design filters is a strength for maximizing sensitivity, consistent with Cochrane Handbook recommendations for systematic reviews.
