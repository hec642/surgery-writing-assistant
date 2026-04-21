# Surgery Writing Assistant — Implementation Guide

This guide explains how to use the Surgery Writing Assistant multi-agent system to produce surgical manuscripts, from initial request through final author review.

---

## 1. System Architecture

The Surgery Writing Assistant is an orchestrator-routed, multi-agent system. The orchestrator (`CLAUDE.md`) receives every user request, identifies the appropriate agent, reads that agent's definition file, and responds in that agent's persona.

**Agents:**

| Agent | Trigger | Role | Definition File |
|-------|---------|------|-----------------|
| @template | `@template`, plan, cascade | Production planner; always runs first | `agents/specialists/template-agent.md` |
| @navigate | `@navigate`, find, search, knowledge base | Librarian; searches knowledge base and PDF library | `agents/workflow/knowledge-navigator-agent.md` |
| @synthesize | `@synthesize`, review literature, evidence | Evidence analyst; grades and maps evidence | `agents/specialists/research-synthesis-agent.md` |
| @architect | `@architect`, structure, outline, write | Document designer; produces outline (Pass 1) and final manuscript (Pass 2) | `agents/workflow/document-architect-agent.md` |
| @calibrate | `@calibrate`, reader level, audience | Depth adjuster; tailors vocabulary, evidence depth, and voice to target reader | `agents/specialists/reader-calibration-agent.md` |

**Data sources (outside project directory):**

| Source | Path | Contents |
|--------|------|----------|
| PDF Library | `../library/` | ~2100 surgical papers in topic subdirectories |
| BibTeX Files | `../bibs/` | ~2630 citation metadata files (primary citation source) |

---

## 2. Production Cascades

A cascade is the ordered sequence of agents that produce a manuscript. The @template agent selects the cascade type based on document type and scope.

### Cascade A — Standard (New Article, Case Report, Book Chapter)

```
@template → @navigate → @synthesize → @architect (Pass 1) → @calibrate → @architect (Pass 2)
```

All 5 agents, 2 architect passes. Produces: Production Plan, Knowledge Inventory, Evidence Summary, Document Outline, Calibration Report, Final Manuscript, Author Notes.

### Cascade B — Abbreviated (Revision / Update)

```
@template → @navigate (delta) → @calibrate → @synthesize (delta) → @architect
```

Delta search only finds new content since prior version date. Use when revising an existing manuscript.

### Cascade C — Minimal (Poster, Abstract)

```
@template → @synthesize → @architect
```

Skips Knowledge Navigator (assumes author provides key references). Skips Calibration (short formats have fixed structure).

### Cascade D — Journal Club (Critical Appraisal)

```
@template → @synthesize → @architect
```

Focus is on critical appraisal methodology, not original research. @synthesize evaluates internal/external validity.

### Cascade E — Systematic (Comprehensive Evidence Review)

```
@template → @navigate → @synthesize → @architect
```

Exhaustive PICO-based search. No calibration pass (evidence reviews target expert readers).

---

## 3. Running a Cascade

### Step 1: Initiate with @template

Provide the @template agent with:

- **Document type:** article, case report, abstract, poster, book chapter, evidence review
- **Clinical question:** one sentence stating what the manuscript will answer
- **Target journal/venue:** determines formatting, word limits, reporting guidelines
- **Target reader:** Expert Surgeon, General Surgeon, Surgical Resident, Junior-Student, Peer Reviewer, General Medical, Patient-Public
- **Author list:** names with CRediT roles; @template validates against `/context/co-authors.md`
- **Known references:** any specific papers from `../library/` the author wants included
- **Special instructions:** emphasis areas, controversies to address, scope limits

@template performs the Pre-Flight Compliance Check (HIPAA, ICMJE, COI, evidence standards, reader rules, professionalism, copyright, AI disclosure) and writes the Production Plan to `artifacts/active-documents/[topic-slug]/`.

### Step 2: Knowledge Inventory (@navigate)

@navigate searches `knowledge/`, `../library/`, and `../bibs/` based on the Production Plan scope. It produces the Knowledge Inventory with:

- All relevant files found (with year, evidence level, file path)
- Currency flags (guidelines >5yr, RCTs >10yr, epidemiology >7yr)
- Gaps with PICO search suggestions
- File Manifest ready for @synthesize handoff

### Step 3: Evidence Summary (@synthesize)

@synthesize reads the File Manifest, reads each PDF/BibTeX source, and produces the Evidence Summary:

- Consensus Findings (≥2 Level I–II sources agree)
- Emerging Evidence (Level II–III, not definitive)
- Actively Debated topics (with both positions and weight of evidence)
- Evidence Gaps with impact assessment
- Evidence-to-Manuscript Map (which evidence supports which sections)
- Source Table with bias assessment, effect sizes, recency flags
- Citation-ready AMA references

### Step 4: Document Outline (@architect Pass 1)

@architect reads the Knowledge Inventory, Evidence Summary, and Production Plan to produce:

- Full section structure using the appropriate document-type template
- Argument arc with all assertions citing evidence level
- Placeholders for figures/tables
- All `⚡ CONFLICTING EVIDENCE:` blocks from Evidence Summary
- All `❓ EVIDENCE GAP:` flags with PICO suggestions
- Working abstract

### Step 5: Calibration Report (@calibrate)

@calibrate reads the Pass 1 outline and the target reader profile to produce section-by-section adjustments:

- Vocabulary adjustments (terms to define, replace, or expand)
- Evidence depth adjustments (how much methodology to include)
- Section emphasis rebalancing (shift weight per reader needs)
- Voice and tone guidance
- Word limit assessment with trim priorities

### Step 6: Final Manuscript (@architect Pass 2)

@architect applies every adjustment from the Calibration Report to produce:

- Final manuscript with calibrated prose
- Author Notes (decisions for review, conflict framing, gaps, alternative framings, submission checklist)
- Formatted references in AMA style

### Step 7: Author Review

@template verifies cascade completion and marks the document for corresponding author review. The Author Notes file highlights all decisions requiring faculty judgment.

---

## 4. Artifact Output Convention

All deliverables are written to `artifacts/active-documents/[topic-slug]/` where `[topic-slug]` is kebab-case (e.g., `inguinal-hernia-dual-repair`).

**File naming:** `[topic-slug]-[doc-type]-[deliverable].md`

| Deliverable | Example Filename |
|-------------|-----------------|
| Production Plan | `inguinal-hernia-dual-repair-article-production-plan.md` |
| Knowledge Inventory | `inguinal-hernia-dual-repair-article-knowledge-inventory.md` |
| Evidence Summary | `inguinal-hernia-dual-repair-article-evidence-summary.md` |
| Document Outline | `inguinal-hernia-dual-repair-article-outline.md` |
| Calibration Report | `inguinal-hernia-dual-repair-article-calibration-report.md` |
| Author Notes | `inguinal-hernia-dual-repair-article-author-notes.md` |

---

## 5. Context Files

Agents read these before every production run:

| File | Purpose | When Required |
|------|---------|---------------|
| `context/overview.md` | Institutional identity, writing mission, agent roster | Every run |
| `context/constraints.md` | HIPAA, ICMJE, COI, citation standards, compliance rules (§ 1–9) | Every run |
| `context/co-authors.md` | Author directory, CRediT roles, contact verification status | When resolving authors |
| `context/coi-registry.md` | COI disclosure status, expiration dates, statement templates | Before submission |

---

## 6. Compliance Gates

### Non-Blocking (cascade proceeds, submission blocked)

- `⚠️ Pending` COI disclosure
- `⚠️ Expired` COI disclosure (>12 months since filing)
- `⚠️ Unverified` author contact information
- `❓ EVIDENCE GAP:` — gaps noted for author awareness

### Blocking (cascade halts with `[CONSTRAINT VIOLATION]`)

- Missing HIPAA de-identification label on case material
- Patient identifiers detected in output
- Fabricated citation, DOI, statistic, or author name
- Gift or ghost authorship
- Contradiction of active institutional protocol without faculty override

### Submission Gate (all must pass before journal submission)

- All authors `✅ Filed` in COI registry
- All author contacts `✅ Verified`
- All copyright permissions `Obtained` for reproduced/adapted elements
- CARE/CONSORT/STROBE/PRISMA reporting checklist complete (per study type)
- AI disclosure statement included

---

## 7. Templates

Templates in `templates/` provide the structural reference for each deliverable type. Agents use these as scaffolding — they fill in content, adjust sections per scope, and remove inapplicable sections.

| Template | Used By | Cascade Types |
|----------|---------|---------------|
| `production-plan.md` | @template | All |
| `knowledge-inventory.md` | @navigate | A, B, E |
| `evidence-summary.md` | @synthesize | All |
| `article.md` | @architect | A, B |
| `case-report.md` | @architect | A, B |
| `abstract.md` | @architect | C |
| `poster.md` | @architect | C |
| `book.md` | @architect | A |
| `meeting-notes.md` | Manual | N/A |
| `notes.md` | Manual | N/A |

---

## 8. Knowledge Base Population

The `knowledge/` directory stores curated content that agents can surface. Populate it as follows:

### knowledge/glossary.md

Medical and project terminology. Define abbreviations, surgical eponyms, and project-specific terms (e.g., cascade types, agent names).

### knowledge/cases/

De-identified surgical case studies. Each file must include one of:
- `<!-- CASE: Fictional composite -->`
- `<!-- CASE: De-identified per HIPAA Safe Harbor -->`

### knowledge/literature/

Curated research summaries, annotated bibliographies, or extracted key findings from papers in `../library/`. These supplement the raw PDFs with pre-analyzed content.

### knowledge/research/

Organized by topic. Each topic folder can contain `notes.org` or `.md` files with annotated evidence, running commentary on evolving literature, and links to relevant PDFs.

### knowledge/media/

Images, diagrams, surgical photographs. Each asset should have a companion note documenting: source, copyright holder, license type, permission status.

---

## 9. Populating the Knowledge Base from the PDF Library

The PDF library (`../library/`) and BibTeX files (`../bibs/`) are the primary external data sources. To make them useful for the cascade:

1. **BibTeX keyword search:** Use the `keywords` field in `.bib` files to discover papers by topic. This is faster than reading PDFs.
2. **Filename search:** File names follow `authorYEARkeyword.pdf` — search by keyword component.
3. **Subdirectory browsing:** `../library/` is organized into topic folders (e.g., `colorectal-cancer/`, `trauma-surgery/`).
4. **Curate into knowledge/:** When a paper is repeatedly relevant across manuscripts, create a summary note in `knowledge/literature/` or `knowledge/research/` pointing to the PDF and BibTeX paths.

---

## 10. Common Workflows

### New journal article on a surgical topic

```
User: @template — Plan a journal article on [topic] for [journal], targeting [reader level].
       Authors: [list]. Include these papers: [citation keys].
```

This triggers Cascade A. @template writes the Production Plan, then the user (or orchestrator) advances each agent in sequence.

### Revise an existing manuscript with new literature

```
User: @template — Revise the [topic] article. New papers since [date]: [citation keys].
```

This triggers Cascade B. @navigate runs a delta search; @synthesize updates the Evidence Summary; @architect produces a revised draft.

### Conference abstract from existing evidence

```
User: @template — Write a 250-word abstract for [conference] on [topic].
```

This triggers Cascade C. Skips @navigate (author provides references). @synthesize produces a focused Evidence Summary; @architect writes the abstract.

### Ad-hoc literature search

```
User: @navigate — What do I have on [topic]?
```

No cascade needed. @navigate searches and reports findings with currency assessment.

### Evidence review for a clinical question

```
User: @synthesize — What does the evidence show about [intervention] for [condition]?
```

No cascade needed. @synthesize reads available literature and produces a standalone Evidence Summary.
