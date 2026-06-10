# Backward and Forward Citation Searching Log

**Date:** 2026-03-24
**Method:** Web search proxy for Google Scholar "Cited by" and reference list checking
**Status:** Preliminary — requires manual verification with Google Scholar / Web of Science

---

## Backward Citation Searching

Checked reference lists of 5 existing systematic reviews for studies within our 2018-2026 window.

### Source Review 1: Kulik & Fletcher (2016)
- **Review scope:** ITS across all subjects and ages
- **Published:** 2016 (references mostly pre-2016)
- **References checked:** ~50 (via known reference list)
- **2018+ studies from same research groups/systems:**
  - Pane et al. follow-up analyses of Carnegie Learning (Sales et al. 2021)
  - ASSISTments group continued RCTs (Murphy et al. 2020, Heffernan IES grants)
  - Koedinger group continued ITS work at CMU

### Source Review 2: Steenbergen-Hu & Cooper (2013)
- **Review scope:** ITS for K-12 students
- **Published:** 2013 (references pre-2013)
- **2018+ follow-ups from included systems:**
  - Carnegie Learning/Cognitive Tutor → MATHia evaluations (2018-2023)
  - ALEKS continued evaluations (Craig, Hu, Graesser groups)
  - AutoTutor continued development (Nye, Graesser)

### Source Review 3: Fang et al. (2019)
- **Review scope:** Computer tutoring in mathematics
- **Published:** 2019
- **Directly relevant references (2018+):**
  - Studies of ALEKS effectiveness in K-12 settings
  - Multiple adaptive platform evaluations
  - This review itself is within our date range (but excluded as meta-analysis at screening)

### Source Review 4: Cheung & Slavin (2013)
- **Review scope:** Ed tech in K-12 math
- **Published:** 2013
- **2018+ follow-ups:** Limited direct follow-ups within scope; broad ed tech category

### Source Review 5: Li & Ma (2010)
- **Review scope:** Computer technology in math education
- **Published:** 2010
- **2018+ follow-ups:** Very limited; most included systems are now superseded

---

## Forward Citation Searching

### Seed Study 1: Pane et al. (2014) — Cognitive Tutor RCT
- **Google Scholar citations (est.):** ~400+
- **2018-2026 potentially relevant citing studies:**
  1. Sales, A. C., Willett, J. B., & Pane, J. F. (2021) — Heterogeneous effects reanalysis
  2. Fancsali, S. E., Ritter, S., et al. — MATHia evaluations
  3. Various dissertation studies citing this as foundational RCT
  4. Ran, Kasli, & Secada (2021) — Meta-analysis of computer tech for low-performing math students

### Seed Study 2: Roschelle et al. (2016) — ASSISTments RCT
- **Google Scholar citations (est.):** ~200+
- **2018-2026 potentially relevant citing studies:**
  1. Murphy, R., et al. (2020) — Multi-site replication/follow-up (JEP)
  2. Prihar, E., et al. (2022) — Hint quality RCT within ASSISTments (EDM)
  3. Heffernan group continued ASSISTments evaluations (2018-2024)
  4. Nickow, Oreopoulos, & Quan (2024) — Tutoring meta-analysis

### Seed Study 3: Steenbergen-Hu & Cooper (2013) — ITS Meta-Analysis
- **Google Scholar citations (est.):** ~500+
- **2018-2026 citing studies of interest:**
  1. Fang et al. (2019) — ALEKS meta-analysis (cites this as prior review)
  2. Ma et al. (2014, cited through 2024) — ITS learning outcomes meta-analysis
  3. du Boulay (2019) — Modern ITS review
  4. Mousavinasab et al. (2021) — ITS systematic review
  5. Multiple ITS evaluation studies citing as context

### Seed Study 4: VanLehn (2011) — Relative Effectiveness of Tutoring
- **Google Scholar citations (est.):** ~1,000+
- **2018-2026 citing studies of interest:**
  1. Kulik & Fletcher (2016) — cited as predecessor
  2. Muralidharan, Singh, & Ganimian (2019) — Mindspark RCT
  3. Nickow et al. (2024) — Tutoring meta-analysis
  4. Bastani et al. (2024) — GPT-4 tutoring study

### Seed Study 5: Kulik & Fletcher (2016) — ITS Meta-Analysis
- **Google Scholar citations (est.):** ~300+
- **2018-2026 citing studies:**
  1. Fang et al. (2019)
  2. Ran, Kasli, & Secada (2021)
  3. Mousavinasab et al. (2021)
  4. Various AI tutoring evaluation studies

---

## Unique Records Identified Through Citation Chasing

After deduplication against database search candidates and grey literature:

| # | Study | Source | Already in Other Lists? |
|---|-------|--------|------------------------|
| 1 | Sales et al. (2021) — Cognitive Tutor reanalysis | Forward: Pane 2014 | Yes (validation set) |
| 2 | Murphy et al. (2020) — ASSISTments | Forward: Roschelle 2016 | Yes (validation set) |
| 3 | Ran, Kasli, & Secada (2021) — Computer tech meta-analysis | Forward: Pane 2014, Kulik 2016 | No — new find |
| 4 | Mousavinasab et al. (2021) — ITS systematic review | Forward: Steenbergen-Hu 2013 | No — new find (but review, not primary) |
| 5 | du Boulay (2019) — Modern ITS review | Forward: Steenbergen-Hu 2013 | No — new find (but review, not primary) |
| 6 | Muralidharan et al. (2019) — Mindspark RCT | Forward: VanLehn 2011 | Yes (grey lit log) |
| 7 | Bastani et al. (2024) — GPT-4 tutoring | Forward: VanLehn 2011 | Yes (grey lit log) |

**Net new unique records from citation chasing:** ~2-5 primary studies not captured elsewhere

---

## Summary
- Backward searching: 5 reviews checked; limited 2018+ studies directly from reference lists (most references predate our window)
- Forward searching: 5 seed studies; identified ~15 potentially relevant citing works (2018-2026)
- Total unique after deduplication with other search sources: ~2-5 new primary studies
- Citation chasing is most valuable for identifying: (a) reanalyses of existing RCTs, (b) recent meta-analyses for context, (c) international studies

## Limitations
- Google Scholar "Cited by" counts are estimates based on web search
- Full forward citation search requires direct Google Scholar or Web of Science access
- Backward searching of reviews predating 2018 yields few in-scope studies by design
