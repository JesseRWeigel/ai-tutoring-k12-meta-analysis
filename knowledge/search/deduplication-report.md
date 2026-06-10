# Deduplication Report

**Date:** 2026-03-24
**Status:** TEMPLATE — to be completed after database searches are executed

---

## Import Summary

| Source | File | Records Imported |
|--------|------|-----------------|
| PubMed | data/search-results/pubmed-export.ris | [TBD] |
| ERIC | data/search-results/eric-export.ris | [TBD] |
| PsycINFO | data/search-results/psycinfo-export.ris | [TBD] |
| Web of Science | data/search-results/wos-export.ris | [TBD] |
| Grey literature | manual entries | [TBD] |
| Citation chasing | manual entries | [TBD] |
| **Total imported** | | **[TBD]** |

## Deduplication Rounds

### Round 1: DOI Exact Match
- Duplicates found: [TBD]
- Duplicates removed: [TBD]

### Round 2: Title + First Author Fuzzy Match
- Method: Levenshtein distance ≤ 3 or cosine similarity ≥ 0.90
- Potential duplicates flagged: [TBD]
- Confirmed duplicates removed: [TBD]

### Round 3: Manual Review
- Flagged for review: [TBD]
- Confirmed duplicates: [TBD]
- Retained as unique: [TBD]

## Final Counts

| Metric | Count |
|--------|-------|
| Total imported | [TBD] |
| Duplicates removed (Round 1) | [TBD] |
| Duplicates removed (Round 2) | [TBD] |
| Duplicates removed (Round 3) | [TBD] |
| **Total duplicates removed** | **[TBD]** |
| **Unique records for screening** | **[TBD]** |

## Expected Overlap Rates (from RESEARCH-phase2.md §4.2)
- ERIC ↔ PsycINFO: 30-40%
- Any ↔ Web of Science: 20-30%
- PubMed ↔ others: 10-20%
- Expected unique after dedup: 400-700

## PRISMA Identification Counts

```
Records from databases (n = [TBD]):
  PubMed (n = [TBD])
  ERIC (n = [TBD])
  PsycINFO (n = [TBD])
  Web of Science (n = [TBD])

Records from other methods (n = [TBD]):
  Grey literature (n = [TBD])
  Citation searching (n = [TBD])

Records removed before screening:
  Duplicate records (n = [TBD])

Records screened (n = [TBD])
```

## Export
- Unique records exported as: data/search-results/master-unique-records.ris
- Format: RIS
- Tool used: [TBD — Zotero recommended]
