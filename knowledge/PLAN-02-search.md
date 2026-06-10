# Phase 2: Search Strategy — Plan

**Phase goal:** Develop and execute comprehensive search across databases
**Created:** 2026-03-24
**Revised:** 2026-03-24 (post-verification — addressed P7, P2, P4 issues)
**Status:** validated
**Research basis:** knowledge/RESEARCH-phase2.md, knowledge/RESEARCH-phase1.md

---

## Mandatory Search Filters (apply to ALL database strategies)

Per protocol (PROTOCOL-v1.md §3a):
- **Date range:** January 2018 – December 2026
- **Language:** English
- **No study design filter** — screen manually to avoid missing quasi-experimental studies

---

## Wave 1: Build Search Strings (tasks run sequentially)

### Task 1.1: Build PubMed/MEDLINE search strategy
**Description:** Develop the complete PubMed search string using MeSH terms and free-text, combining concept blocks A (AI tutoring) + B (K-12) + C (Mathematics).
**Input:** RESEARCH-phase1.md §1.2 (MeSH terms), §1.5 (free-text terms), RESEARCH-phase2.md §2.1 (PubMed syntax)
**Output:** `knowledge/search/pubmed-strategy.md`
**Details:**
- Use both MeSH and [tiab] free-text for each concept block
- Include named AI tutoring systems as OR terms in Block A (18 systems from protocol)
- **Date filter:** `2018/01/01:2026/12/31[dp]`
- **Language filter:** `English[la]`
- Do NOT apply study design filter (screen manually)
- Number each search line for reproducibility
- Record expected hit count rationale

### Task 1.2: Build ERIC search strategy
**Description:** Develop the ERIC (EBSCO) search using ERIC descriptors and free-text.
**Input:** RESEARCH-phase1.md §1.3 (ERIC descriptors), §1.5 (free-text terms), RESEARCH-phase2.md §2.2 (ERIC syntax)
**Output:** `knowledge/search/eric-strategy.md`
**Details:**
- Use DE (descriptor) and TI/AB free-text for each concept
- ERIC descriptors: "Intelligent Tutoring Systems", "Computer Assisted Instruction", "Artificial Intelligence", "Adaptive Learning Systems"
- Include named systems in free-text block
- **Date limiter:** `DT 2018-2026`
- **Language:** English language filter via EBSCO limiter
- Number each search line

### Task 1.3: Build PsycINFO search strategy
**Description:** Develop the PsycINFO search using thesaurus terms and free-text.
**Input:** RESEARCH-phase1.md §1.4 (PsycINFO thesaurus), §1.5 (free-text terms), RESEARCH-phase2.md §2.3
**Output:** `knowledge/search/psycinfo-strategy.md`
**Details:**
- Use APA thesaurus terms and TI/AB free-text
- Document which platform used (EBSCO or Ovid) — syntax differs
- Include named systems
- **Date filter:** `PY 2018-2026`
- **Language filter:** English via platform limiter
- Number each search line

### Task 1.4: Build Web of Science search strategy
**Description:** Develop the Web of Science search using free-text only (no controlled vocabulary).
**Input:** RESEARCH-phase1.md §1.5 (free-text terms), RESEARCH-phase2.md §2.4
**Output:** `knowledge/search/wos-strategy.md`
**Details:**
- Free-text only using TS= (topic) field
- Use NEAR/N proximity operators where helpful (e.g., `"artificial intelligence" NEAR/3 tutor*`)
- Include named systems
- **Date filter:** `PY=(2018-2026)`
- **Language filter:** `LA=(English)`
- Number each search line

---

## Wave 2: Validate Search Strategies (after Wave 1; Task 2.1 can start in parallel with Wave 1)

### Task 2.1: Assemble gold-standard validation set
**Description:** Identify 10-12 known relevant studies that any adequate search MUST retrieve. These serve as sensitivity checks across all databases.
**Input:** RESEARCH-phase1.md §2 (existing reviews), protocol eligibility criteria, knowledge of major AI tutoring RCTs
**Output:** `knowledge/search/validation-set.md`
**Details:**
- Include at least 1 study per AI system type (knowledge-tracing, adaptive platform, generative AI)
- Include at least 1 study per database (PubMed, ERIC, PsycINFO, Web of Science)
- Include at least 1 quasi-experimental and 1 RCT
- Include at least 1 post-2022 study (generative AI era)
- For each study: author, year, title, DOI, **which databases index it** (verified)
- Sources: reference lists of Kulik & Fletcher (2016), Fang et al. (2019), What Works Clearinghouse intervention reports for AI tutoring systems
- Minimum 10 studies to ensure adequate sensitivity testing

### Task 2.2: Test all search strategies against validation set
**Description:** Verify that each database search retrieves all gold-standard studies indexed in that database.
**Input:** All 4 search strategies + validation set
**Output:** `knowledge/search/validation-results.md`
**Details:**
- For each gold-standard study: confirm which databases index it
- For each indexed database: verify the search strategy retrieves it
- If a study is missed: identify which concept block failed, add missing terms, re-test
- Document any revisions made to search strategies
- **Gate:** All gold-standard studies must be retrievable before proceeding to Wave 3

### Task 2.3: PRESS checklist self-review
**Description:** Apply the PRESS 2015 checklist to all four search strategies.
**Input:** All 4 search strategies, RESEARCH-phase2.md §5.1 (PRESS criteria)
**Output:** `knowledge/search/press-review.md`
**Details:**
- Evaluate each of the 6 PRESS domains for each strategy:
  1. Translation of research question
  2. Boolean operators and nesting
  3. Subject headings (appropriate, exploded)
  4. Text word searching (synonyms, truncation, spelling)
  5. Spelling, syntax, line numbers
  6. Limits and filters
- Document any issues found and corrections made
- **Limitation note:** Ideally a librarian would peer-review; document this as a limitation

---

## Wave 3: Execute Searches, Supplementary Sources, and Deduplication (sequential after Wave 2)

### Task 3.1: Document search execution and export results
**Description:** Execute all database searches, export results in standard bibliographic format, and document per PRISMA-S.
**Input:** All validated search strategies, RESEARCH-phase2.md §5.3 (PRISMA-S)
**Output:** `knowledge/search/search-execution-log.md` + exported citation files in `data/search-results/`
**Details:**
- For each of the 4 databases: name, platform/interface, coverage dates, search date, full strategy, number of results
- **Export verification:** All results must be exported as RIS or BibTeX files from database interfaces; record file names and record counts
- **Authenticity check:** Cross-reference exported record count against database-reported hit count; document any discrepancy
- If using an LLM agent for execution: a human must verify at least one database export file against the live database

### Task 3.2: Search grey literature and supplementary sources
**Description:** Search all supplementary sources specified in protocol §3b (items 5-8).
**Input:** Protocol §3b, RESEARCH-phase2.md §3.3
**Output:** `knowledge/search/grey-literature-log.md` + exported citations in `data/search-results/`
**Details:**
- ProQuest Dissertations & Theses Global (simplified search terms)
- Conference proceedings: AIED, EDM, LAK, L@S (2018-2026 proceedings)
- Preprint servers: EdArXiv, SSRN
- IES / What Works Clearinghouse reports on AI tutoring interventions
- Trial registries: ClinicalTrials.gov, ISRCTN, AEA RCT Registry
- Google Scholar (first 200 results per key query, 3 queries)
- For each source: date searched, terms used, number of results, export format
- Export all results for deduplication

### Task 3.3: Backward and forward citation searching
**Description:** Search reference lists of included studies and forward-cite key studies, per protocol §3b (items 9-10).
**Input:** Gold-standard validation set (as seed studies), reference lists of existing reviews
**Output:** `knowledge/search/citation-chasing-log.md`
**Details:**
- **Backward:** Check reference lists of the 5 existing systematic reviews (Kulik & Fletcher 2016, Steenbergen-Hu & Cooper 2013, Fang et al. 2019, Cheung & Slavin 2013, Li & Ma 2010) for studies meeting our date range (2018+)
- **Forward:** Use Google Scholar "Cited by" for 5-8 seminal studies across AI system types
- Record: source study, number of references/citations checked, number of potentially relevant records identified
- Add unique records to the master citation pool

### Task 3.4: Deduplicate and compile master record set
**Description:** Deduplicate all records from databases, grey literature, and citation chasing into a single master set.
**Input:** All exported citation files from Tasks 3.1-3.3, RESEARCH-phase2.md §4
**Output:** `knowledge/search/deduplication-report.md` + `data/search-results/master-unique-records.ris`
**Details:**
- Import all citations into Zotero
- Round 1: DOI exact match dedup
- Round 2: Title + first author fuzzy match (Levenshtein ≤ 3 or cosine ≥ 0.90)
- Round 3: Manual review of flagged potential duplicates
- Record: N imported per source, N duplicates per round, N unique for screening
- Export unique records as RIS for screening tool
- Update PRISMA flow diagram with identification-stage numbers:
  - Records from databases (per database)
  - Records from other sources (per source type)
  - Duplicates removed
  - Records for screening

---

## Dependencies

```
Wave 1: Task 1.1 → 1.2 → 1.3 → 1.4 (sequential — maintain consistency across strategies)
Wave 2: Task 2.1 can start in parallel with Wave 1
         After Wave 1: Task 2.2 → 2.3 (sequential — validate then PRESS review)
Wave 3: Task 3.1 + 3.2 (parallel — database and grey lit searches independent)
         Task 3.3 (can start after 3.1 — uses included studies as seeds, but can begin with review reference lists immediately)
         Task 3.4 (after 3.1 + 3.2 + 3.3 — needs all exported records)

Wave 1 → Wave 2 → Wave 3
```

## Estimated Task Count: 10 tasks across 3 waves
