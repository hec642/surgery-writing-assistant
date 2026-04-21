# Surgery Writing Assistant

A multi-agent manuscript authoring framework for surgical educators and residency programs. It orchestrates five specialized agents through defined production cascades to turn clinical experience, operative cases, and curated evidence into publication-ready drafts — case reports, journal articles, conference abstracts, posters, book chapters, and evidence reviews.

> **This repository contains the framework only.** Personnel rosters, COI disclosures, patient case material, curated literature, and finished manuscripts belong in user-specific directories that are excluded from version control. See [Populating the knowledge base](#populating-the-knowledge-base) below.

## What this is

A set of Markdown-defined agents plus routing/orchestration instructions that Claude Code can execute against your local literature library. The framework enforces:

- **Evidence integrity** — every factual claim cites a knowledge base or library source
- **ICMJE authorship validation** — all listed co-authors are validated against your author directory
- **COI disclosure tracking** — every listed author has a tracked disclosure status
- **HIPAA Safe Harbor** — case material is either fictional composite or formally de-identified
- **Structured handoffs** — each cascade step produces a named deliverable consumed by the next agent

It is explicitly **not** a drop-in SaaS product. It's a set of conventions and prompts you fork, populate with your program's specifics, and run against a local literature library.

## The five agents

| Trigger | Agent | Role | Cascade position |
|---|---|---|---|
| `@template` | Template Agent | Production planner, Pre-Flight author/COI validator, cascade selector | Step 1 — always first |
| `@navigate` | Knowledge Navigator | Knowledge base librarian; searches `../library/`, `../bibs/`, and `knowledge/` | Step 2 |
| `@synthesize` | Research Synthesis Agent | Evidence analyst; assigns levels (I–V), surfaces conflicts, grades the body | Step 3 |
| `@architect` | Document Architect | Manuscript designer and content producer; two passes in the standard cascade | Steps 4 and 6 |
| `@calibrate` | Reader Calibration Agent | Adjusts vocabulary, depth, and voice for target reader and venue | Step 5 |

Agent definitions live in `agents/workflow/` and `agents/specialists/`.

## Production cascades

| Cascade | Use case | Sequence |
|---|---|---|
| **A** — Standard | New article, case report, or book chapter | `@template → @navigate → @synthesize → @architect → @calibrate → @architect` |
| **B** — Abbreviated | Revise / update existing manuscript | `@template → @navigate (Δ) → @calibrate → @synthesize (Δ) → @architect` |
| **C** — Minimal | Poster, abstract, or brief | `@template → @synthesize → @architect` |
| **D** — Journal Club | Critical appraisal / evidence review | `@template → @synthesize → @architect` |
| **E** — Systematic | Comprehensive evidence review | `@template → @navigate → @synthesize → @architect` |

## Repository layout

```
surgery-writing-assistant/
├── CLAUDE.md                 # Orchestrator — routing, cascades, conventions
├── agents/
│   ├── workflow/             # Knowledge Navigator, Document Architect
│   └── specialists/          # Template, Research Synthesis, Reader Calibration
├── context/
│   ├── overview.md           # Program identity, agent roster, active documents
│   ├── constraints.md        # HIPAA, ICMJE, citation, compliance rules
│   ├── co-authors.md         # Author directory with CRediT contributions
│   └── coi-registry.md       # COI disclosure tracker
├── knowledge/                # (Local) curated knowledge base — gitignored except glossary
│   ├── glossary.md           # Medical + project terminology
│   ├── cases/                # De-identified case studies (gitignored)
│   ├── grants/               # Grant documents (gitignored)
│   ├── literature/           # Annotated papers (gitignored)
│   ├── media/                # Figures, photographs (gitignored)
│   └── research/             # Annotated evidence (gitignored)
├── templates/                # Reusable deliverable templates
│   ├── article.md, case-report.md, abstract.md, poster.md, book.md,
│   ├── evidence-summary.md, knowledge-inventory.md, production-plan.md,
│   └── meeting-notes.md, notes.md
├── artifacts/
│   ├── active-documents/     # In-progress manuscripts (folder contents gitignored)
│   └── archive/              # Completed / historical artifacts (gitignored)
├── documentation/            # Implementation guides, scaffold scripts
└── .claude/                  # Local Claude Code configuration
```

## Prerequisites

- **[Claude Code](https://claude.com/claude-code)** CLI installed and authenticated
- A local PDF library (defaults to `../library/` relative to this project) — this repo does not ship literature
- Optional: a BibTeX collection (defaults to `../bibs/`) — BibTeX metadata is the primary citation source

The library and BibTeX conventions are:

- PDFs named `authorYEARkeyword.pdf` (e.g., `sauer2002adjuvant.pdf`)
- BibTeX files named `authorYEARkeyword.bib` matching their PDF counterparts
- Organization into topic subdirectories (e.g., `colorectal-cancer/`, `hernia-surgery/`)

If your library lives elsewhere, update the paths in `CLAUDE.md` and `context/overview.md`.

## Setup

```bash
git clone https://github.com/<your-username>/surgery-writing-assistant.git
cd surgery-writing-assistant
```

Then fill in the template placeholders — every file uses bracketed tokens like `[INSTITUTION]`, `[PROGRAM]`, `[PROGRAM DIRECTOR]`, and `[CITY, STATE]` that you can find-and-replace in a single pass:

```bash
# example — adjust to taste
grep -rl '\[INSTITUTION\]' context/ templates/ agents/ CLAUDE.md \
  | xargs sed -i 's/\[INSTITUTION\]/Your Medical Center/g'
```

Files you must populate before production use:

- `context/overview.md` — institution, program, director, chair, domain
- `context/constraints.md` — institutional policy references, jurisdiction-specific law
- `context/co-authors.md` — faculty and resident roster with CRediT defaults
- `context/coi-registry.md` — COI disclosure status for each listed author
- `templates/*.md` — affiliation lines on title pages

The `@template` agent's Pre-Flight Check will block any cascade that references an author not found in `context/co-authors.md`, so keeping the roster accurate is load-bearing.

## Populating the knowledge base

The `knowledge/` subdirectories (other than `glossary.md`) and `artifacts/archive/` are gitignored. This is deliberate — these folders typically hold patient-adjacent material (case files, de-identified imaging), intellectual property (grant applications, unpublished manuscripts), and personnel documents (biosketches) that should never be pushed to a public remote.

Put your local content directly into those folders. The agents will find it.

| Folder | What goes here |
|---|---|
| `knowledge/cases/` | De-identified case vignettes, operative notes with Safe-Harbor compliance labels |
| `knowledge/literature/` | Curated peer-reviewed papers, annotated PDFs, guidelines |
| `knowledge/research/` | Annotated evidence papers, meta-analysis worksheets |
| `knowledge/media/` | De-identified surgical photographs, diagrams, tables |
| `knowledge/grants/` | Grant applications and reporting documents |
| `artifacts/active-documents/[topic-slug]/` | Cascade deliverables for a manuscript in progress |
| `artifacts/archive/` | Completed or historical documents |

The HIPAA Safe Harbor standard (45 CFR § 164.514(b)(2)) applies to any real case material placed here. See `context/constraints.md § 1` for the full list of 18 identifiers that must be removed.

## Invocation examples

```
@template
Document: Case Report
Topic: Abdominal wall endometrioma excision with mesh repair
Authors: [Senior author, corresponding], [Resident co-author]
Target reader: General surgeon
Target journal: [Journal name]
Deadline: 2026-05-01
```

```
@template
Document: Journal Article (original research)
Topic: Dual inguinal hernia repair — open anterior approach
Authors: [Senior author, corresponding], [Resident co-author]
Target reader: Expert surgeon (hernia specialist)
Target journal: Hernia
Word limit: 3500
```

See `agents/specialists/template-agent.md` for the full invocation grammar, cascade definitions, and Pre-Flight Check behavior.

## Artifact output convention

All deliverables are written to `artifacts/active-documents/[topic-slug]/` using the prefix pattern `[topic-slug]-[doc-type]-`:

| Deliverable | Producing agent | Filename |
|---|---|---|
| Production plan | `@template` | `[topic]-[type]-production-plan.md` |
| Knowledge inventory | `@navigate` | `[topic]-[type]-knowledge-inventory.md` |
| Evidence summary | `@synthesize` | `[topic]-[type]-evidence-summary.md` |
| Document outline (Pass 1 + 2) | `@architect` | `[topic]-[type]-outline.md` |
| Author notes | `@architect` (Pass 2) | `[topic]-[type]-author-notes.md` |
| Calibration report | `@calibrate` | `[topic]-[type]-calibration-report.md` |

## Quality standards

- All factual claims cite a knowledge base file path so the author can verify
- Evidence citations carry level labels inline: `[Smith2023][Level II]`
- Conflicting evidence is surfaced with `⚡ CONFLICTING EVIDENCE:` — never resolved silently
- Gaps are reported with `❓ EVIDENCE GAP:` and a PICO-formatted search suggestion
- Case vignettes are fictional composites or formally de-identified
- Content older than 5 years is flagged for currency review

## Critical rules for agents

Agents will refuse (or should refuse) to:

- Fabricate clinical evidence, outcomes, citations, statistics, DOIs, or author names
- Include patient identifiers in any output
- Resolve conflicting evidence silently
- Include a listed co-author not found in `context/co-authors.md`
- Release a manuscript for submission with any author's COI status `⚠️ Pending`

If an agent can't satisfy a constraint, it halts the affected section and emits `[CONSTRAINT VIOLATION]` with the specific rule reference rather than producing non-compliant output.

## Customization

- **Agent behavior** — edit the Markdown files in `agents/`. Each agent defines its identity, scope, methodology, and constraints in one file.
- **Cascades** — edit `agents/specialists/template-agent.md` (cascade definitions) and `CLAUDE.md` (routing table).
- **Compliance rules** — edit `context/constraints.md`. Add institutional policy references, update jurisdiction-specific citations.
- **Templates** — edit `templates/*.md`. Match the structure your target venues expect.

## License

MIT — see [LICENSE](LICENSE).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).
