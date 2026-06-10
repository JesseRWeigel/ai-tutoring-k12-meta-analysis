# Search Execution Log

**Review title:** Effectiveness of AI-Powered Tutoring Systems on K-12 Mathematics Achievement
**Date log created:** 2026-03-24
**PRISMA-S compliant:** Yes
**Status:** STRATEGIES READY — human execution of database queries required

---

## Database Searches

### 1. PubMed/MEDLINE
- **Platform:** PubMed (NLM) — https://pubmed.ncbi.nlm.nih.gov/advanced/
- **Coverage dates:** 1966–present
- **Date searched:** [TBD — human must execute]
- **Search strategy:** knowledge/search/pubmed-strategy.md (12 lines)
- **Expected results:** 50–100 records
- **Actual results:** [TBD]
- **Export format:** RIS
- **Export file:** data/search-results/pubmed-export.ris
- **Verification:** [TBD — compare export count to database-reported count]

### 2. ERIC (EBSCOhost)
- **Platform:** EBSCOhost — https://search.ebscohost.com (select ERIC)
- **Coverage dates:** 1966–present
- **Date searched:** [TBD]
- **Search strategy:** knowledge/search/eric-strategy.md (16 lines)
- **Expected results:** 200–400 records
- **Actual results:** [TBD]
- **Export format:** RIS
- **Export file:** data/search-results/eric-export.ris
- **Verification:** [TBD]

### 3. PsycINFO (EBSCOhost)
- **Platform:** EBSCOhost — https://search.ebscohost.com (select APA PsycINFO)
- **Coverage dates:** 1887–present
- **Date searched:** [TBD]
- **Search strategy:** knowledge/search/psycinfo-strategy.md (16 lines)
- **Expected results:** 100–200 records
- **Actual results:** [TBD]
- **Export format:** RIS
- **Export file:** data/search-results/psycinfo-export.ris
- **Verification:** [TBD]

### 4. Web of Science Core Collection
- **Platform:** Clarivate — https://www.webofscience.com
- **Coverage dates:** 1900–present
- **Date searched:** [TBD]
- **Search strategy:** knowledge/search/wos-strategy.md (7 lines)
- **Expected results:** 150–300 records
- **Actual results:** [TBD]
- **Export format:** RIS
- **Export file:** data/search-results/wos-export.ris
- **Verification:** [TBD]

---

## Preliminary Candidate Studies Identified via Web Search

The following studies are known to exist and should be retrieved by the database searches. Serves as both retrieval validation and seed studies for citation chasing.

### ASSISTments
| # | Authors | Year | Title | Design | DOI/Source |
|---|---------|------|-------|--------|------------|
| 1 | Murphy, R., Roschelle, J., Feng, M., & Mason, C. A. | 2020 | Implementation of a technology-based embedded formative assessment... | Cluster RCT, Grade 7, N~2,850 | 10.1037/edu0000380 (JEP) |
| 2 | Roschelle, J., Feng, M., Murphy, R. F., & Mason, C. A. | 2016 | Online mathematics homework increases student achievement | Cluster RCT, Grade 7 | 10.1177/2332858416673968 (AERA Open) |
| 3 | Prihar, E., Haim, A., Sales, A., & Heffernan, N. | 2022 | Investigating the impact of hint quality on math learning | Within-platform RCT | EDM 2022 proceedings |

### Carnegie Learning / MATHia / Cognitive Tutor
| # | Authors | Year | Title | Design | DOI/Source |
|---|---------|------|-------|--------|------------|
| 4 | Pane, J. F., et al. | 2014 | Effectiveness of Cognitive Tutor Algebra I at scale | Cluster RCT, N~18,700, 73 schools | 10.3102/0162373713507480 (EEPA) |
| 5 | Sales, A. C., Willett, J. B., & Pane, J. F. | 2021 | Exploring heterogeneous treatment effects of Cognitive Tutor | Bayesian reanalysis of RCT | JREE (approx.) |
| 6 | Fancsali, S. E., Ritter, S., et al. | 2020-2023 | Evaluations of MATHia | Quasi-experimental | Carnegie Learning tech reports |

### ALEKS
| # | Authors | Year | Title | Design | DOI/Source |
|---|---------|------|-------|--------|------------|
| 7 | Fang, Y., Ren, Z., Hu, X., & Graesser, A. C. | 2019 | A meta-analysis of the effectiveness of ALEKS | Meta-analysis | 10.1007/s40299-019-00431-9 |

### Other AI Systems
| # | Authors | Year | Title | System | Design | DOI/Source |
|---|---------|------|-------|--------|--------|------------|
| 8 | Muralidharan, K., Singh, A., & Ganimian, A. J. | 2019 | Disrupting education? Experimental evidence from India | Mindspark | RCT, N~619 | 10.1257/aer.20171112 (AER) |
| 9 | Rutherford, T., et al. | 2020 | Spatial-temporal mathematics at scale | ST Math | Cluster RCT | JREE (approx.) |
| 10 | Bastani, H., et al. | 2024 | Generative AI can harm learning | GPT-4 tutor | RCT, HS math (Turkey) | SSRN working paper |
| 11 | Nickow, A., Oreopoulos, P., & Quan, V. | 2024 | The impressive effects of tutoring on PreK-12 learning | Multiple (incl. ITS) | Meta-analysis | AER/NBER |

---

## PRISMA Flow Counts (Running Tally)

```
Records from databases:                    [TBD]
  PubMed:                                  [TBD]
  ERIC:                                    [TBD]
  PsycINFO:                                [TBD]
  Web of Science:                          [TBD]
Records from other sources:                [TBD]
  Grey literature:                         [TBD]
  Citation searching:                      [TBD]
                                           --------
Total before deduplication:                [TBD]
Duplicates removed:                        [TBD]
Records screened (title/abstract):         [TBD]
```

---

## Human Verification Checklist
- [ ] Confirm institutional access to all 4 databases
- [ ] Execute each search strategy and record per-line hit counts
- [ ] Export results in RIS format to data/search-results/
- [ ] Verify export counts match database-reported counts
- [ ] At minimum verify one export file line-by-line (per plan: "human must verify at least one database export")
- [ ] Update this log with all [TBD] fields
