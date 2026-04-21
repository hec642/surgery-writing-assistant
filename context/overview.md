# Project Overview — Surgery Writing Assistant
<!--
  CLAUDE CODE PROJECT: Surgery Writing Assistant
  ==========================================================
  FILE: /context/overview.md
  PURPOSE: Master orientation document for the project. Agents read this file
  first to understand program identity, writing mission, project architecture,
  file system layout, agent roster, and the rules that govern every production run.

  THIS FILE COVERS:
  - Program identity and writing mission
  - Project goals and success criteria
  - Agent roster and roles
  - File system layout
  - Document type priorities
  - Manuscript production metadata template
  - Agent instructions summary
  - Agent Run Log schema

  CROSS-REFERENCES:
  - /context/constraints.md — HIPAA, ICMJE, citation, and compliance rules
  - /context/co-authors.md — Author directory with CRediT contributions
  - /context/coi-registry.md — Conflict of Interest disclosure registry
  - CLAUDE.md — Orchestrator routing, cascade definitions, artifact conventions

  USAGE:
  - Place this file at /context/overview.md
  - All agents read this file at the start of every production run
  - Agents must NEVER overwrite this file — read-only input
  - Increment version number at the bottom on any substantive update
-->

---

## 1. Program Identity

| Field                   | Value                                                        |
|-------------------------|--------------------------------------------------------------|
| **Institution**         | [INSTITUTION]                                                |
| **Program**             | [PROGRAM]                                                    |
| **Program Director**    | [PROGRAM DIRECTOR]                                           |
| **Chairman of Surgery** | [DEPARTMENT CHAIR]                                           |
| **Sister Project**      | Surgical Lecture Assistant (`../surgical-lecture-assistant/`)  |
| **Shared Resources**    | PDF Library (`../library/`), BibTeX Collection (`../bibs/`)  |
| **Domain**              | General Surgery — thoracic, abdominal, vascular, trauma, oncology, critical care |

---

## 2. Writing Mission

The Surgery Writing Assistant supports a surgical educator's academic writing workflow — transforming clinical experience, operative cases, and curated evidence into publishable manuscripts. The system serves five integrated goals:

| Priority | Goal                                   | Operational Definition                                                                                                                       |
|----------|----------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------|
| 1        | **Evidence Integrity**                 | Every factual claim cites a knowledge base or library source; no fabricated citations, statistics, or outcomes                                |
| 2        | **Publication Readiness**              | Manuscripts are structurally complete, properly cited, formatted for target venue, and compliance-checked before author review                |
| 3        | **Authorship Compliance**              | ICMJE criteria validated for every listed co-author; CRediT contributions documented; COI disclosures filed before submission                |
| 4        | **Clinical Accuracy**                  | Case material is de-identified per HIPAA Safe Harbor; conflicting evidence is surfaced, not hidden; gaps are reported, not filled with inference |
| 5        | **Efficient Production**               | Reduce time from writing request to author-review-ready draft without sacrificing quality, compliance, or evidence integrity                  |

> **Agent instruction:** These five goals are the filter for all content decisions. When the Document Architect must choose between including a section or cutting it for word limit, the section that serves one of these goals stays. Content that serves none of them is removed.

---

## 3. Project Goals & Success Criteria

The Surgery Writing Assistant exists to reduce the time between "a manuscript is needed" and "an author-review-ready draft exists" — without sacrificing evidence quality, compliance, or reader-appropriate calibration.

| Goal                   | Success Criterion                                                                      |
|------------------------|----------------------------------------------------------------------------------------|
| Speed                  | Draft manuscript ready within one production cascade run                               |
| Quality                | Every factual claim cites a knowledge base or library file; no hallucinated evidence   |
| Compliance             | All outputs comply with `/context/constraints.md` before leaving the pipeline          |
| Reader fit             | Vocabulary, depth, and voice calibrated to target reader and venue on every run         |
| Evidence integrity     | Conflicts surfaced, not hidden; gaps reported, not filled with inference                |
| Authorship integrity   | ICMJE criteria met; CRediT contributions assigned; COI disclosures tracked             |
| Reusability            | Every output saved to the standard artifact folder structure for future delta searches  |

---

## 4. Agent Roster

The Surgery Writing Assistant is a multi-agent system. Each agent has a defined role, a specific position in the cascade, and a file in `/agents/`. No agent improvises outside its defined scope.

| Agent                          | File                                                | Role                                            | Cascade Position                       |
|--------------------------------|-----------------------------------------------------|-------------------------------------------------|----------------------------------------|
| **Template Agent**             | `agents/specialists/template-agent.md`              | Production planner & cascade orchestrator       | Step 1 — always first                  |
| **Knowledge Navigator**        | `agents/workflow/knowledge-navigator-agent.md`      | Knowledge base librarian & gap analyst          | Step 2 — standard & comprehensive      |
| **Research Synthesis Agent**   | `agents/specialists/research-synthesis-agent.md`    | Evidence analyst & literature synthesizer       | Step 3 — all except minimal-scope      |
| **Document Architect**         | `agents/workflow/document-architect-agent.md`       | Manuscript designer & content producer          | Steps 4 & 6 (two passes)              |
| **Reader Calibration Agent**   | `agents/specialists/reader-calibration-agent.md`    | Depth & complexity adjuster for target reader   | Step 5 — between Architect passes      |

### Invocation Handles

| Handle        | Agent                      |
|---------------|----------------------------|
| `@template`   | Template Agent             |
| `@navigate`   | Knowledge Navigator        |
| `@synthesize` | Research Synthesis Agent   |
| `@architect`  | Document Architect         |
| `@calibrate`  | Reader Calibration Agent   |

### Standard Cascade (Cascade A — Full Manuscript)

```
@template → @navigate → @synthesize → @architect (Pass 1) → @calibrate → @architect (Pass 2)
```

See `agents/specialists/template-agent.md` for all cascade type definitions (A through E).

---

## 5. Cascade Types — Summary

| Cascade | Use Case | Agents Involved | When to Use |
|---------|----------|-----------------|-------------|
| **A** — Standard | New article, case report, or book chapter | All 5 agents, 2 architect passes | First manuscript on a topic; comprehensive evidence review needed |
| **B** — Abbreviated | Revise/update existing manuscript | Template → Navigate (delta) → Calibrate → Synthesize (delta) → Architect | Reviewer comments received; updating with new literature |
| **C** — Minimal | Poster, abstract, or brief communication | Template → Synthesize → Architect | Short-form output; evidence base already established |
| **D** — Journal Club | Critical appraisal / evidence review | Template → Synthesize → Architect | Single-paper or multi-paper critique |
| **E** — Systematic | Comprehensive evidence review | Template → Navigate → Synthesize → Architect | PICO-driven exhaustive literature review |

---

## 6. File System Layout

```
surgery-writing-assistant/               ← project root
├── CLAUDE.md                            ← orchestrator instructions
├── context/
│   ├── overview.md                      ← this file
│   ├── constraints.md                   ← HIPAA, ICMJE, citation, compliance rules
│   ├── co-authors.md                    ← author directory with CRediT contributions
│   └── coi-registry.md                  ← Conflict of Interest disclosure registry
│
├── agents/
│   ├── workflow/
│   │   ├── knowledge-navigator-agent.md
│   │   └── document-architect-agent.md
│   └── specialists/
│       ├── template-agent.md
│       ├── research-synthesis-agent.md
│       └── reader-calibration-agent.md
│
├── knowledge/                           ← curated knowledge base (read-only for agents)
│   ├── glossary.md                      ← medical & project terminology
│   ├── research/                        ← annotated papers, organized by topic subfolder
│   ├── cases/                           ← de-identified surgical case studies
│   ├── literature/                      ← curated research papers & guidelines
│   └── media/                           ← images, diagrams, surgical photographs
│
├── artifacts/
│   ├── active-documents/                ← active manuscript output folders
│   │   └── [topic-slug]/
│   │       ├── [topic]-[type]-production-plan.md
│   │       ├── [topic]-[type]-knowledge-inventory.md
│   │       ├── [topic]-[type]-evidence-summary.md
│   │       ├── [topic]-[type]-outline.md
│   │       ├── [topic]-[type]-author-notes.md
│   │       └── [topic]-[type]-calibration-report.md
│   └── archive/                         ← completed/published document folders
│
├── templates/                           ← reusable templates for all document types
│   ├── production-plan.md
│   ├── knowledge-inventory.md
│   ├── evidence-summary.md
│   ├── article.md
│   ├── case-report.md
│   ├── abstract.md
│   ├── poster.md
│   ├── book.md
│   ├── meeting-notes.md
│   └── notes.md
│
└── documentation/                       ← implementation guides, scaffold scripts
    ├── surgery-writing-assistant-implementation-guide.md
    ├── surgery-writing-assistant-project-file-scaffold.md
    └── generate-guide.py
```

### External Shared Resources

| Resource | Path | Contents | Shared With |
|---|---|---|---|
| **PDF Library** | `../library/` | ~2100 medical/surgical papers; topic subdirectories; naming: `authorYEARkeyword.pdf` | Surgical Lecture Assistant |
| **BibTeX Collection** | `../bibs/` | ~2630 `.bib` citation metadata files; naming: `authorYEARkeyword.bib` | Surgical Lecture Assistant |

> **Agent instruction:** Literature PDFs are in `../library/`, not inside this project. BibTeX files are in `../bibs/`. The Knowledge Navigator searches both. If a listed file is not found, log `⚠️ FILE NOT FOUND` and the Template Agent notifies the corresponding author.

---

## 7. Active Document Topics

Current manuscripts in progress, each with a dedicated folder in `artifacts/active-documents/`:

| Topic Slug | Clinical Topic | Document Type | Status |
|---|---|---|---|
| `inguinal-hernia-dual-repair` | Open anterior approach for bilateral inguinal hernia repair | Journal Article | In progress |
| `abdominal-wall-endometrioma` | Abdominal wall endometrioma excision with mesh repair | Case Report | In progress |
| `fistulotomy-perianal-abscess-drainage` | Primary fistulotomy at time of perianal abscess drainage | Journal Article | In progress |

> **Agent instruction:** Check the topic folder for existing deliverables before starting a new cascade. If prior deliverables exist, consider Cascade B (revision) unless the user explicitly requests a fresh Cascade A.

---

## 8. Document Type Priorities

<!--
  AGENT INSTRUCTION (Document Architect):
  - HIGH-priority document types receive deeper literature engagement and extended discussion
  - Standard types receive focused, concise treatment
  - LOW-priority types receive abbreviated treatment appropriate to format
-->

| Priority | Document Type | Rationale |
|---|---|---|
| HIGH | Journal Article (original research) | Primary publication vehicle; requires rigorous evidence synthesis and full IMRAD structure |
| HIGH | Case Report | Core to surgical education; documents rare presentations, novel techniques, and teaching opportunities |
| HIGH | Book Chapter | Comprehensive reference material; educational layering for multiple reader levels |
| STANDARD | Evidence Review | Systematic literature assessment; supports clinical decision-making |
| STANDARD | Conference Abstract | Gateway to presentation and peer feedback; requires maximum information density |
| STANDARD | Journal Club / Critical Appraisal | Builds evidence literacy; supports residency education |
| LOW | Poster | Visual format; abbreviated text; evidence base typically established in prior manuscript |
| LOW | Brief Communication | Short-form; focused message; minimal new synthesis |

---

## 9. Author Directory

See `/context/co-authors.md` for the full author directory with:
- Author names, titles, institutional affiliations
- CRediT contribution types (Conceptualization, Data Curation, Writing – Original Draft, Writing – Review & Editing, Supervision, etc.)
- Contact verification status (✅ Verified / ⚠️ Unverified)
- Corresponding author designation
- Expertise domains

See `/context/coi-registry.md` for COI disclosure status for all listed authors.

> **Agent instruction:** The Template Agent validates all authors against `co-authors.md` during the Pre-Flight Check. Authors marked ⚠️ Unverified cannot be listed as corresponding author until verified. All authors must have COI disclosures filed before manuscript submission.

---

## 10. Manuscript Production Metadata Template

<!--
  AGENT INSTRUCTION:
  Every manuscript outline file begins with this metadata block.
  Agents populate [AGENT: ...] fields. [USER INPUT] fields require
  human completion before the cascade begins.
  Template Agent validates all fields during Pre-Flight Check.
-->

```markdown
## Manuscript Metadata

| Field                   | Value                                                                                                   |
|-------------------------|---------------------------------------------------------------------------------------------------------|
| **Title (Working)**     | [USER INPUT]                                                                                            |
| **Document Type**       | [USER INPUT] — Article / Case Report / Abstract / Poster / Book Chapter / Evidence Review / etc.        |
| **Target Reader**       | [USER INPUT] — Expert Surgeon / General Surgeon / Surgical Resident / Student / Peer Reviewer / etc.    |
| **Target Journal/Venue**| [USER INPUT] — journal name, conference, publisher, or "TBD"                                            |
| **Word Limit**          | [USER INPUT] — venue-specified limit, or "No constraint"                                                |
| **Citation Style**      | [USER INPUT] — AMA / Vancouver / journal-specific (default: AMA)                                       |
| **Submission Deadline** | [USER INPUT] — YYYY-MM-DD or "No deadline"                                                              |
| **Authors**             | [USER INPUT] — names and roles from co-authors.md; designate corresponding author                       |
| **Cascade Type**        | [AGENT: A / B / C / D / E]                                                                              |
| **Evidence Grade**      | [AGENT: from Research Synthesis Agent]                                                                  |
| **Generated By**        | [AGENT: model + timestamp]                                                                              |
| **Last Updated**        | [AGENT: timestamp]                                                                                      |
| **Artifact Folder**     | [AGENT: artifacts/active-documents/[topic-slug]/]                                                       |
| **Production Plan**     | [AGENT: artifacts/active-documents/[topic-slug]/[topic]-[type]-production-plan.md]                      |
```

---

## 11. Agent Instructions Summary

The following summarizes routing rules for each agent. Full instructions are in each agent's own file under `/agents/`. These summaries are for quick reference only — agent files are authoritative.

```
# Template Agent (@template)
- Always invoked first for any new writing request
- Runs Pre-Flight Check before writing any Production Plan
- Validates all authors against /context/co-authors.md and ICMJE criteria
- Checks COI disclosure status for every listed author
- Selects cascade type (A–E) based on document type and context
- Routes constraint violations to corresponding author or Program Director
- Does not produce content; produces the plan

# Knowledge Navigator (@navigate)
- Searches knowledge/ folders, ../library/ (PDFs), and ../bibs/ (BibTeX metadata)
- BibTeX keyword fields are primary discovery mechanism alongside filename search
- If a file is listed but not found: log ⚠️ FILE NOT FOUND; notify Template Agent
- Traverses all knowledge base folders and external library — no source skipped
- Case files must have de-identification label before surfacing
- Delivers file manifest to Research Synthesis Agent

# Research Synthesis Agent (@synthesize)
- Receives file manifest from Knowledge Navigator — does not search independently
- Reads ../bibs/ for citation metadata first; falls back to PDF if .bib missing
- Assigns evidence levels (I–V, GL, SR) to all sources
- Surfaces conflicts with ⚡ CONFLICTING EVIDENCE: blocks — never resolves silently
- Grades overall evidence body: Strong Consensus / Emerging Consensus /
  Actively Debated / Insufficient Data
- Maps evidence to manuscript sections via Evidence-to-Manuscript Map
- Provides citation-ready references in AMA format
- Alerts Reader Calibration Agent when grade = Actively Debated or Insufficient Data

# Document Architect (@architect) — two passes
- Pass 1: Draft outline, argument arc, case framework, figure/table placeholders, working abstract
  → delivered to Reader Calibration Agent
- Pass 2: Final manuscript draft, author notes, formatted references, figure legends
  → built from Calibration Report returned by Reader Calibration Agent
- Selects document architecture by type:
    Article → IMRAD structure
    Case Report → Presentation → Workup → Management → Outcome → Discussion + Teaching Points
    Book Chapter → Key Concepts Box → layered sections → Summary Box → Review Questions
    Abstract → Structured (Background / Methods / Results / Conclusions)
    Poster → Bullet sections with data-dense Results
    Journal Club → Critical Appraisal framework
    Evidence Review → PICO-structured with quality assessment
- At least one ⚡ CONFLICTING EVIDENCE: section required in every manuscript
- Reference list constructed from ../bibs/ BibTeX metadata; AMA format default
- Word limit checked against venue constraints; trim priorities from Calibration Report

# Reader Calibration Agent (@calibrate)
- Activated after Document Architect Pass 1 in standard cascade
- Calibrates across six dimensions: Vocabulary, Assumed Baseline, Evidence Depth,
  Authorial Voice, Section Emphasis, Illustrative Material
- Receives evidence grade from Research Synthesis Agent
- Applies venue-specific modifiers (subspecialty journal vs. general journal vs. book chapter)
- Assesses word limit impact of calibration adjustments
- Documents every change in Calibration Report — no silent edits
- Halts if Target Reader field is blank
- Routes author review flags to Template Agent before Pass 2 is released
```

---

## 12. Agent Run Log Schema

Every manuscript outline file contains an Agent Run Log. All agents append to it — none modify existing entries.

```markdown
## Agent Run Log

| Timestamp | Agent                      | Action                                              | Status  | Notes                                |
|-----------|----------------------------|-----------------------------------------------------|---------|--------------------------------------|
| [AGENT]   | template-agent             | Production plan created                             | ✅ / ⚠️  | Cascade: [type]                      |
| [AGENT]   | knowledge-navigator-agent  | Knowledge inventory                                 | ✅ / ⚠️  | Files: [n] | Gaps: [n]              |
| [AGENT]   | research-synthesis-agent   | Evidence synthesis                                  | ✅ / ⚠️  | Grade: [grade] | Conflicts: [n]      |
| [AGENT]   | document-architect-agent   | Pass 1: Draft outline + argument arc                | ✅ / ⚠️  | Sections: [n] | Word estimate: [n]   |
| [AGENT]   | reader-calibration-agent   | Reader calibration                                  | ✅ / ⚠️  | Reader: [profile] | Flags: [n]       |
| [AGENT]   | document-architect-agent   | Pass 2: Final manuscript + notes + references       | ✅ / ⚠️  | Decisions pending: [n] | Figs: [n]   |
| [AGENT]   | template-agent             | Cascade complete — released for author review       | ✅ / ⚠️  |                                      |
```

---

## 13. Escalation Contacts

| Situation                                            | Contact                                      | How                          |
|------------------------------------------------------|----------------------------------------------|------------------------------|
| Constraint violation (`[CONSTRAINT VIOLATION]`)      | [PROGRAM DIRECTOR]                           | Corresponding author notified |
| Unverified author contact                            | Corresponding author                         | Per co-authors.md            |
| Pending COI disclosure blocking submission           | Corresponding author → all listed authors     | Per coi-registry.md          |
| Missing literature file                              | Corresponding author                         | Via Template Agent flag       |
| Author review flag blocking Pass 2                   | Corresponding author                         | Per Production Plan          |
| ICMJE criteria not met for listed co-author          | Corresponding author                         | Via Template Agent flag       |
| Figure/table permission required                     | Corresponding author → publisher/IRB          | Via Author Notes             |

---

## 14. Relationship to Surgical Lecture Assistant

The Surgery Writing Assistant shares infrastructure with the Surgical Lecture Assistant (`../surgical-lecture-assistant/`), but they serve distinct purposes:

| Dimension | Surgical Lecture Assistant | Surgery Writing Assistant |
|---|---|---|
| **Primary Output** | Lecture outline + speaker notes | Publication-ready manuscript |
| **Target Delivery** | Presenter at podium | Journal, conference, or publisher |
| **Content Producer** | Lecture Architect | Document Architect |
| **Audience Model** | PGY level (1–5), Faculty, Mixed | Reader expertise level + venue profile |
| **Calibration Agent** | Audience Calibration (Bloom's taxonomy, teaching methods) | Reader Calibration (vocabulary, voice, section emphasis) |
| **Compliance Focus** | CME accreditation, HIPAA (Grand Rounds), M&M privilege | ICMJE authorship, COI disclosure, copyright permissions |
| **Key Metadata** | Presenter ID, CME designation, conference date, duration | Co-authors (CRediT), target journal, word limit, citation style |
| **Shared Resources** | `../library/` (PDFs), `../bibs/` (BibTeX) | Same — identical search paths |

> **Agent instruction:** These are independent projects with independent cascades. Do not route writing requests to the Lecture Assistant's agents, and do not route lecture requests to the Writing Assistant's agents. The shared PDF library and BibTeX collection are the only overlap.

---

*Project Overview version 1.0 — [INSTITUTION], [PROGRAM]*
*File: /context/overview.md*
*Last updated: [DATE]*
*Approved by: [PROGRAM DIRECTOR]*
