# Domain Research: Search Strategy for AI Tutoring K-12 Math Meta-Analysis

**Date:** 2026-03-24
**Purpose:** Inform search strategy development for Phase 2
**Basis:** RESEARCH-phase1.md (concept blocks, controlled vocabulary, database coverage)

---

## 1. Search Strategy Architecture

### 1.1 Concept Block Design

The search combines **3 mandatory concept blocks** using AND:

| Block | Concept | Boolean Logic |
|-------|---------|---------------|
| A | AI-powered tutoring systems | (free-text OR controlled vocab OR named systems) |
| B | K-12 students | (free-text OR controlled vocab) |
| C | Mathematics | (free-text OR controlled vocab) |

**Block D (Achievement)** is intentionally omitted from the search to maximize sensitivity — achievement terms will be applied during screening instead.

**Final structure:** `(Block A) AND (Block B) AND (Block C)`

### 1.2 Named Systems Strategy

A critical supplement to conceptual terms. Many studies reference only the system name without "AI" or "intelligent tutoring." Include as OR terms within Block A:

**Pre-classified systems (from protocol):**
Carnegie Learning, Cognitive Tutor, MATHia, ALEKS, DreamBox (now Adaptive Learning by DreamBox), Khan Academy, Khanmigo, IXL, ASSISTments, Squirrel AI, Photomath, Zearn, ST Math, Imagine Math, i-Ready, Mathspace, Century Tech, Third Space Learning

**Search note:** Some names require exact phrase matching (e.g., "ST Math", "i-Ready") to avoid false positives.

---

## 2. Database-Specific Syntax

### 2.1 PubMed

- **Field tags:** `[MeSH]`, `[MeSH:NoExp]`, `[tiab]` (title/abstract), `[tw]` (text word)
- **Truncation:** `*` (e.g., `tutor*` matches tutoring, tutorial, tutored)
- **Phrase search:** `"intelligent tutoring system*"[tiab]`
- **No proximity operators** — use phrase searching
- **Explosion:** Default for MeSH (includes narrower terms)
- **Date filter:** `2018/01/01:2026/12/31[dp]`
- **Expected yield:** Low (50-100 records) — PubMed is not primary for education research

### 2.2 ERIC (EBSCO)

- **Field tags:** `DE` (ERIC descriptor/subject heading), `TI` (title), `AB` (abstract)
- **Truncation:** `*`
- **Proximity:** `Nn` (within N words, any order) — e.g., `adaptive N3 learning`
- **Descriptors:** Use `DE "Intelligent Tutoring Systems"` etc.
- **Date filter:** `DT 2018-2026`
- **Expected yield:** Highest (200-400 records) — best ed-tech vocabulary coverage

### 2.3 PsycINFO (EBSCO or Ovid)

- **EBSCO field tags:** `DE` (subject heading), `TI`, `AB`
- **Ovid field tags:** `exp term/`, `.mp.`, `.ti,ab.`
- **Truncation:** `*` (EBSCO), `*` or `$` (Ovid)
- **Thesaurus:** Use both thesaurus terms and free text
- **Date filter:** `PY 2018-2026`
- **Expected yield:** Moderate (100-200 records)

### 2.4 Web of Science (Core Collection)

- **Field tags:** `TS=` (topic: title/abstract/keywords), `TI=`, `AB=`
- **Truncation:** `*`
- **Proximity:** `NEAR/N` (within N words, any order)
- **No controlled vocabulary** — free-text only
- **Date filter:** `PY=(2018-2026)`
- **Expected yield:** Moderate (150-300 records) — good for CS/AI crossover papers

---

## 3. Supplementary Search Methods

### 3.1 Backward Citation Searching
- Check reference lists of all included studies
- Check reference lists of existing systematic reviews (Kulik & Fletcher 2016, Steenbergen-Hu & Cooper 2013, Fang et al. 2019, Cheung & Slavin 2013)

### 3.2 Forward Citation Searching
- Use Google Scholar "Cited by" for seminal studies in each AI system category
- Use Web of Science cited reference search for included studies

### 3.3 Grey Literature Sources
- **Dissertations:** ProQuest Dissertations & Theses Global
- **Conference proceedings:** AIED (Artificial Intelligence in Education), EDM (Educational Data Mining), LAK (Learning Analytics & Knowledge), L@S (Learning at Scale), SIGCSE
- **Preprint servers:** EdArXiv, SSRN, arXiv (cs.AI + cs.CY)
- **Government/agency reports:** IES/What Works Clearinghouse, NCER, EEF (UK)
- **Trial registries:** ISRCTN, AEA RCT Registry (education-specific)
- **Developer white papers:** Carnegie Learning research, ALEKS research page (note: code for developer involvement bias)

### 3.4 Author Contact
- Contact corresponding authors of included studies for unpublished results
- Contact developers of major AI tutoring systems for internal evaluation data
- 2-week response window per protocol

---

## 4. Deduplication Strategy

### 4.1 Recommended Approach
1. Export all database results in RIS or BibTeX format
2. Import into reference manager (Zotero recommended for open-source reproducibility)
3. **Round 1:** Automated exact-match dedup by DOI
4. **Round 2:** Automated fuzzy-match by title + first author + year
5. **Round 3:** Manual review of flagged potential duplicates
6. Record: total imported per database, duplicates removed, unique records for screening

### 4.2 Expected Deduplication Rate
- Typical overlap between ERIC and PsycINFO: 30-40%
- Typical overlap with Web of Science: 20-30%
- PubMed overlap with others: 10-20% (different journal coverage)
- Expected unique records after dedup: 400-700 (estimated)

---

## 5. Quality Assurance

### 5.1 PRESS Checklist (Peer Review of Electronic Search Strategies)
The PRESS 2015 guideline evaluates:
1. Translation of research question to search concepts
2. Boolean operators and nesting
3. Subject headings (appropriate, exploded correctly)
4. Text word searching (synonyms, truncation, spelling variants)
5. Spelling, syntax, line numbers
6. Limits and filters (appropriate, not overly restrictive)

### 5.2 Sensitivity Validation
Test each database search against a set of **known included studies** (gold-standard set):
- At minimum 5-10 studies known to be relevant from prior reviews and hand-searching
- All must be retrieved by the search; if not, revise search terms
- Document the validation set and results

### 5.3 PRISMA-S Documentation Requirements
For each database, document:
- Database name, interface/platform, date range searched
- Complete search strategy (with line numbers)
- Number of results retrieved
- Date search was executed
- Any limits/filters applied

---

## 6. Common Pitfalls for This Topic

1. **Terminology gap:** Many studies use "adaptive learning" or specific system names without "AI" or "intelligent tutoring" — the named systems list is essential
2. **ERIC descriptor changes:** ERIC revised descriptors in 2020; check both old and new terms
3. **Study design filters:** Do NOT apply RCT filters in the search — quasi-experimental designs use diverse terminology; filter during screening instead
4. **Date restriction caution:** Some foundational AI tutoring studies (e.g., Cognitive Tutor) have publications spanning decades; the 2018 cutoff captures modern AI but should be noted as a scope decision
5. **Platform name changes:** DreamBox → DreamBox Learning → Adaptive Learning by DreamBox; Carnegie Learning's Cognitive Tutor → MATHia
6. **Preprint-to-publication duplicates:** Same study may appear as preprint and journal article; deduplicate carefully
