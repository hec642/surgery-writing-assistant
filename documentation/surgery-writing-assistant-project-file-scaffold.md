# Surgery Writing Assistant — Project File Scaffold

This document maps every file and directory in the project, its purpose, current population status, and what it should contain.

---

## Directory Tree

```
surgery-writing-assistant/
├── CLAUDE.md                                          ✅ Populated — Orchestrator
├── agents/
│   ├── workflow/
│   │   ├── knowledge-navigator-agent.md               ✅ Populated — @navigate agent
│   │   └── document-architect-agent.md                ✅ Populated — @architect agent
│   └── specialists/
│       ├── template-agent.md                          ✅ Populated — @template agent
│       ├── research-synthesis-agent.md                ✅ Populated — @synthesize agent
│       └── reader-calibration-agent.md                ✅ Populated — @calibrate agent
├── context/
│   ├── overview.md                                    ✅ Populated — Institutional identity
│   ├── constraints.md                                 ✅ Populated — Compliance rules (§ 1–9)
│   ├── co-authors.md                                  ✅ Populated — Author directory
│   └── coi-registry.md                                ✅ Populated — COI disclosures
├── knowledge/
│   ├── glossary.md                                    ❌ Empty — Needs terminology definitions
│   ├── cases/                                         ❌ Empty — Needs de-identified case studies
│   ├── literature/                                    ❌ Empty — Needs curated research summaries
│   ├── media/                                         ❌ Empty — Needs images/diagrams
│   └── research/                                      ⚠️ Partial — Has category-bib-note.sh utility only
├── artifacts/
│   ├── active-documents/
│   │   ├── abdominal-wall-endometrioma/               ❌ Empty — No cascade run yet
│   │   ├── fistulotomy-perianal-abscess-drainage/     ❌ Empty — No cascade run yet
│   │   └── inguinal-hernia-dual-repair/               ❌ Empty — No cascade run yet
│   └── archive/                                       ❌ Empty — No completed documents
├── templates/
│   ├── production-plan.md                             ✅ Populated — @template output scaffold
│   ├── knowledge-inventory.md                         ✅ Populated — @navigate output scaffold
│   ├── evidence-summary.md                            ✅ Populated — @synthesize output scaffold
│   ├── article.md                                     ✅ Populated — IMRAD journal article
│   ├── case-report.md                                 ✅ Populated — CARE-structured case report
│   ├── abstract.md                                    ✅ Populated — Conference/journal abstract
│   ├── poster.md                                      ✅ Populated — Conference poster
│   ├── book.md                                        ✅ Populated — Book chapter with review questions
│   ├── meeting-notes.md                               ✅ Populated — Meeting documentation
│   ├── notes.md                                       ✅ Populated — General notes
│   └── evidence-summary.md                            ✅ Populated — Evidence synthesis output
├── documentation/
│   ├── surgery-writing-assistant-implementation-guide.md   ✅ Populated — Usage guide
│   ├── surgery-writing-assistant-project-file-scaffold.md ✅ Populated — This file
│   └── generate-guide.py                              ⚠️ Present — Utility script
```

---

## File Specifications

### CLAUDE.md (Orchestrator)

**Status:** ✅ Complete

Defines agent routing, cascade types, artifact naming, quality standards, and critical rules. This is the entry point for every interaction.

---

### agents/ — Agent Definitions

Each agent file defines: Identity, Scope & Boundaries, operational methodology, constraints integration, coordination rules, and output specification.

| File | Agent | Lines | Key Responsibilities |
|------|-------|-------|---------------------|
| `specialists/template-agent.md` | @template | ~527 | Pre-flight checks, cascade selection, production plan, compliance gates |
| `specialists/research-synthesis-agent.md` | @synthesize | ~468 | Evidence grading, conflict surfacing, gap analysis, AMA citations |
| `specialists/reader-calibration-agent.md` | @calibrate | ~467 | Vocabulary, evidence depth, voice, section emphasis per reader profile |
| `workflow/knowledge-navigator-agent.md` | @navigate | ~506 | Library search, BibTeX lookup, currency flagging, file manifest |
| `workflow/document-architect-agent.md` | @architect | ~936 | Pass 1 outline, Pass 2 final manuscript, author notes |

---

### context/ — Institutional Context

| File | Content | Key Data Points |
|------|---------|-----------------|
| `overview.md` | Program identity, writing mission, agent roster, document priorities | [INSTITUTION] identity; 5 priority goals; active document topics |
| `constraints.md` | Compliance rules §1–9 | HIPAA Safe Harbor, ICMJE 4 criteria, COI $5K threshold, evidence levels I–V, reporting guidelines, copyright tracking |
| `co-authors.md` | Author directory | Faculty (ATT-XX), residents (RES-XX), CRediT roles, contact verification, corresponding author eligibility |
| `coi-registry.md` | COI disclosures | Filing dates, expiration dates, statement templates, pending tracker |

---

### knowledge/ — Curated Knowledge Base

This directory is the agents' internal reference library. Content here is pre-analyzed and curated, unlike the raw PDFs in `../library/`.

#### knowledge/glossary.md

**Status:** ❌ Empty — needs population

Should contain:
- Medical abbreviations and acronyms used across manuscripts
- Surgical eponyms with definitions
- Project-specific terminology (cascade types, agent names, artifact types)
- Evidence-level definitions (Level I–V, GL, SR)
- Reporting guideline abbreviations (CONSORT, STROBE, PRISMA, CARE, etc.)

#### knowledge/cases/

**Status:** ❌ Empty — needs population

Each case file must:
- Include de-identification label: `<!-- CASE: Fictional composite -->` or `<!-- CASE: De-identified per HIPAA Safe Harbor -->`
- Remove all 18 HIPAA identifiers (names, exact dates, geographic data <state, MRN, etc.)
- Use age ranges instead of exact ages
- Be structured as: Patient Information, Presentation, Workup, Intervention, Outcome
- Cross-reference related literature in `../library/` where applicable

#### knowledge/literature/

**Status:** ❌ Empty — needs population

Curated summaries of key papers. Each file should contain:
- Citation metadata (from `../bibs/`)
- Key findings summary
- Evidence level and study design
- Relevance to active manuscript topics
- File path to source PDF in `../library/`

#### knowledge/media/

**Status:** ❌ Empty — needs population

Each media asset should have a companion metadata note:
- Source attribution (AMA citation)
- Copyright holder
- License type (CC-BY, CC-BY-NC, All rights reserved)
- Permission status (Not yet requested / Pending / Obtained)
- Description and intended use

#### knowledge/research/

**Status:** ⚠️ Has `category-bib-note.sh` utility only

Intended for topic-organized research notes. Structure as subdirectories by topic (matching `../library/` subdirectories where applicable). Each topic folder should contain annotated notes linking evidence to clinical questions.

---

### artifacts/ — Manuscript Output

#### artifacts/active-documents/

Three topic folders created, all empty:

| Folder | Document Type | Cascade Type |
|--------|--------------|-------------|
| `abdominal-wall-endometrioma/` | Case Report | A — Standard |
| `fistulotomy-perianal-abscess-drainage/` | Journal Article | A — Standard |
| `inguinal-hernia-dual-repair/` | Journal Article | A — Standard |

Each folder will accumulate deliverables as the cascade runs:
1. `[topic]-[type]-production-plan.md`
2. `[topic]-[type]-knowledge-inventory.md`
3. `[topic]-[type]-evidence-summary.md`
4. `[topic]-[type]-outline.md`
5. `[topic]-[type]-calibration-report.md`
6. `[topic]-[type]-author-notes.md`

#### artifacts/archive/

Completed/published documents are moved here after acceptance or publication.

---

### templates/ — Document Scaffolds

| Template | Used By | Structure |
|----------|---------|-----------|
| `production-plan.md` | @template | Metadata, author list, pre-flight check, scope, knowledge inputs, cascade sequence, compliance log |
| `knowledge-inventory.md` | @navigate | Search parameters, direct matches (literature/guidelines/cases/media), gaps, currency summary, file manifest |
| `evidence-summary.md` | @synthesize | Consensus/emerging/debated findings, gaps, evidence-to-manuscript map, source table, AMA references |
| `article.md` | @architect | IMRAD: title page, abstract, introduction, methods, results, discussion, conclusions, references, tables, figures |
| `case-report.md` | @architect | CARE structure: title page, abstract, case presentation (timeline, intervention, outcome), discussion with teaching points, CARE checklist |
| `abstract.md` | @architect | Structured: background, methods, results, conclusions; submission checklist |
| `poster.md` | @architect | Bullet-format panels: intro, methods, results (data-dense), discussion, conclusions; design notes |
| `book.md` | @architect | Layered: key concepts, anatomy, epidemiology, presentation, diagnosis, management, outcomes, review questions |
| `meeting-notes.md` | Manual | Agenda, discussion, action items, manuscript implications |
| `notes.md` | Manual | Free-form with metadata and action items |

---

### documentation/

| File | Purpose |
|------|---------|
| `surgery-writing-assistant-implementation-guide.md` | End-to-end usage guide: architecture, cascades, workflows, compliance gates, knowledge base population |
| `surgery-writing-assistant-project-file-scaffold.md` | This file: complete file map with status and specifications |
| `generate-guide.py` | Utility script (present but not part of the agent system) |

---

## Remaining Work to Make the System Fully Operational

### Priority 1: Knowledge Base Content

The cascade can run without curated knowledge base content — agents will search `../library/` and `../bibs/` directly. However, populating `knowledge/` improves search speed and evidence quality:

1. **glossary.md** — Define core terminology so agents use consistent language
2. **cases/** — Add de-identified case material for each active document topic
3. **literature/** — Curate summaries for landmark papers relevant to the three active topics
4. **research/** — Create topic folders with annotated research notes

### Priority 2: First Cascade Run

With templates and documentation in place, run Cascade A on one of the three active topics to:

1. Validate the Production Plan template against @template agent requirements
2. Test @navigate search coverage across `../library/` and `../bibs/`
3. Confirm @synthesize can produce a complete Evidence Summary from the file manifest
4. Verify @architect produces structurally complete output using article/case-report templates
5. Check that @calibrate adjustments are actionable for @architect Pass 2

### Priority 3: Iterative Refinement

After the first cascade run, refine templates based on actual output quality. Common adjustments:
- Section ordering or emphasis per journal requirements
- Evidence depth calibration for specific reader profiles
- Word limit enforcement strategies
- Copyright tracking workflow for multi-figure manuscripts
