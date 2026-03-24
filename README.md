# AI Tutoring in K-12 Mathematics: Systematic Review Protocol & Search Strategy

> A systematic review and meta-analysis project produced by [get-review-done](https://github.com/JesseRWeigel/get-review-done), an AI research copilot for systematic reviews adapted from [Get Physics Done](https://github.com/psi-oss/get-physics-done).

## Research Question

**In K-12 students (P), do AI-powered tutoring systems (I), compared to traditional instruction or no tutoring (C), improve mathematics achievement outcomes (O)?**

Scope: RCTs and quasi-experimental studies, 2018-2026, English language.

## Status: Phases 1-2 Complete (Protocol + Search Strategy)

This project has completed protocol development and search strategy construction. The actual database searches require institutional access to PubMed, ERIC, PsycINFO, and Web of Science. The search strategies and all protocol documents are ready for anyone with database access to execute.

## What Was Produced

### Phase 1: Protocol Development (8 tasks, 4 waves)

| File | Purpose |
|------|---------|
| `knowledge/protocol/PROTOCOL-v1.md` | Full PRISMA-P protocol (14/17 items addressed) |
| `knowledge/protocol/eligibility-criteria.md` | PICO criteria + AI classification decision tree with 13 pre-classified systems |
| `knowledge/protocol/outcome-extraction-rules.md` | 7-tier effect size computation, clustering correction, RVE |
| `knowledge/protocol/analysis-plan.md` | Primary model, 10 moderators, 12 sensitivity analyses, 5 pub bias methods, GRADE |
| `knowledge/protocol/prospero-registration.md` | All 34 PROSPERO fields pre-filled |
| `knowledge/protocol/protocol-checklist.md` | 14/17 PRISMA-P items + 12/12 consistency checks |
| `data/extraction/extraction-form-template.md` | 8 sections, ~60 fields per study |
| `data/extraction/rob2-template.md` | RoB 2 for RCTs with AI-tutoring-specific signaling questions |
| `data/extraction/robins-i-template.md` | ROBINS-I for quasi-experimental studies |

### Phase 2: Search Strategy (10 tasks, 3 waves)

| File | Purpose |
|------|---------|
| `knowledge/search/pubmed-strategy.md` | PubMed/MEDLINE search (12 lines, ~50-100 expected) |
| `knowledge/search/eric-strategy.md` | ERIC search (16 lines, ~200-400 expected) |
| `knowledge/search/psycinfo-strategy.md` | PsycINFO search (16 lines, ~100-200 expected) |
| `knowledge/search/wos-strategy.md` | Web of Science search (7 lines, ~150-300 expected) |
| `knowledge/search/validation-set.md` | 10 gold-standard studies for strategy testing |
| `knowledge/search/validation-results.md` | All strategies validated against gold-standard set |
| `knowledge/search/press-review.md` | PRESS 2015 checklist — PASS |
| `knowledge/search/search-execution-log.md` | PRISMA-S compliant execution template |
| `knowledge/search/grey-literature-log.md` | ~36-41 records across conferences, dissertations, preprints |
| `knowledge/search/citation-chasing-log.md` | 5 reviews (backward) + 5 seed studies (forward) |
| `knowledge/search/deduplication-report.md` | Dedup template ready for after search execution |

## Key Methodological Decisions

- **AI definition**: Must use ML/NLP/knowledge-tracing/neural-nets (not simple branching logic). 13 systems pre-classified.
- **Effect size**: Hedges' g (SMD with small-sample correction)
- **Multiple outcomes**: Robust Variance Estimation primary, single-outcome sensitivity
- **Cluster correction**: Default ICCs from Hedges & Hedberg (2007)
- **Screening**: Single reviewer + 20% verification
- **Search**: No study design filter, Block D (achievement terms) omitted for sensitivity (Cochrane recommended)

## What Remains

Phases 3-7 require the database searches to be executed first:
- **Phase 3**: Screening (title/abstract, then full-text)
- **Phase 4**: Data Extraction
- **Phase 5**: Quality Assessment
- **Phase 6**: Synthesis & Meta-Analysis
- **Phase 7**: Paper Writing

## Errors Caught by the System

- **Missing citation chasing**: Plan-checker caught that backward/forward citation searching was in the protocol but missing from the search plan
- **Fabricated results risk**: Flagged the need for exported citation files with count verification to prevent AI-generated fictional hit counts
- **Convention drift**: 14 review parameters locked and enforced across phases

## Tools Used

- **[get-review-done](https://github.com/JesseRWeigel/get-review-done)** — AI research copilot for systematic reviews
- **Claude** (Anthropic) — underlying language model
- **Claude Code** — AI coding runtime

## Author

Jesse Weigel (Independent Researcher)

## License

MIT
