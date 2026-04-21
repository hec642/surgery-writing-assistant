# Co-Authors — Surgery Writing Assistant
<!--
  CLAUDE CODE PROJECT: Surgery Writing Assistant
  ==========================================================
  FILE: /context/co-authors.md
  PURPOSE: Single source of truth for all personnel eligible to be listed as
  authors on manuscripts produced by this system. Agents read this file to
  validate authorship, populate author bylines, assign CRediT contributions,
  confirm ICMJE compliance, and route correspondence.

  THIS FILE COVERS:
  - Author profiles with institutional affiliations
  - CRediT contribution taxonomy assignments
  - ICMJE authorship criteria tracking
  - Contact verification status
  - Corresponding author eligibility
  - Expertise domains for manuscript routing
  - Resident co-author guidelines

  CROSS-REFERENCES:
  - /context/coi-registry.md — COI disclosure status for all listed authors
  - /context/constraints.md — ICMJE authorship rules, HIPAA, compliance
  - /context/overview.md — project identity, active document topics

  USAGE:
  - Place this file at /context/co-authors.md
  - Template Agent validates all authors against this file during Pre-Flight Check
  - Agents must NEVER overwrite this file — read-only input
  - Authors marked ⚠️ UNVERIFIED cannot serve as corresponding author
  - Update author information through the corresponding author or [PROGRAM DIRECTOR]
  - Increment version number at the bottom on any substantive update

  THIS IS A TEMPLATE. The entries below are illustrative fictional placeholders.
  Replace with the real personnel roster for your program before production use.
-->

---

## 1. ICMJE Authorship Criteria

All listed co-authors must meet **all four** ICMJE criteria to qualify for authorship. The Template Agent validates these during the Pre-Flight Check. Contributors who do not meet all four criteria should be listed in the Acknowledgments section, not the author byline.

| # | Criterion | Description |
|---|-----------|-------------|
| 1 | **Substantial contribution** | Conception or design of the work; OR acquisition, analysis, or interpretation of data |
| 2 | **Drafting or revision** | Drafting the work or revising it critically for important intellectual content |
| 3 | **Final approval** | Approval of the version to be published |
| 4 | **Accountability** | Agreement to be accountable for all aspects of the work in ensuring that questions related to the accuracy or integrity of any part are appropriately investigated and resolved |

> **Agent instruction:** If an author's stated CRediT contributions do not satisfy all four criteria, the Template Agent must flag: `⚠️ ICMJE CRITERIA NOT MET: [Author Name] — contribution profile does not satisfy criterion [#]. Resolve with corresponding author before manuscript submission.`

---

## 2. CRediT Contributor Roles Taxonomy

The [CRediT (Contributor Roles Taxonomy)](https://credit.niso.org/) standardizes how author contributions are described. Each author is assigned one or more CRediT roles. These roles map to ICMJE criteria as shown below.

| CRediT Role | Definition | Maps to ICMJE # |
|---|---|---|
| **Conceptualization** | Ideas; formulation of the research question or clinical hypothesis | 1 |
| **Data Curation** | Management activities to produce, annotate, scrub, or maintain research data | 1 |
| **Formal Analysis** | Application of statistical, mathematical, or computational techniques to analyze data | 1 |
| **Funding Acquisition** | Financial support for the project | — (alone does not meet ICMJE) |
| **Investigation** | Conducting the research or data collection; performing the surgical procedure | 1 |
| **Methodology** | Development or design of methodology; study protocol | 1 |
| **Project Administration** | Management and coordination of the research activity | — (alone does not meet ICMJE) |
| **Resources** | Provision of study materials, patients, equipment, or computing resources | — (alone does not meet ICMJE) |
| **Software** | Programming, software development; statistical tool implementation | 1 |
| **Supervision** | Oversight and leadership responsibility for the research activity | 1, 4 |
| **Validation** | Verification of results, replication, or reproducibility of findings | 1 |
| **Visualization** | Preparation and creation of published figures, tables, or graphics | 2 |
| **Writing – Original Draft** | Preparation of the initial manuscript text | 2 |
| **Writing – Review & Editing** | Critical review, commentary, or revision of the manuscript | 2 |

> **Agent instruction:** An author must have at least one role mapping to ICMJE criterion 1 AND at least one role mapping to criterion 2 to satisfy criteria 1 and 2. Criteria 3 (final approval) and 4 (accountability) are affirmed by the author at submission and are tracked as checkboxes, not CRediT roles.

---

## 3. Faculty Authors

### 3a. Program Director — Senior Author

| Field | Value |
|---|---|
| **Name** | [PROGRAM DIRECTOR] |
| **ID** | ATT-01 |
| **Title** | Program Director, [PROGRAM] |
| **Institution** | [INSTITUTION], [CITY, STATE] |
| **Department** | Department of Surgery |
| **Contact** | [EMAIL] |
| **ORCID** | [To be added] |
| **Status** | ✅ Verified |
| **Corresponding Author Eligible** | ✅ Yes |
| **Default Role** | Senior author / Supervising author |
| **Expertise Domains** | [e.g., general surgery, colorectal surgery, hernia surgery, surgical education] |

**Default CRediT Contributions:**

| CRediT Role | Active | Notes |
|---|---|---|
| Conceptualization | ✅ | Research question formulation; case selection for case reports |
| Supervision | ✅ | Oversight of all manuscript production |
| Investigation | ✅ | Primary or supervising surgeon for operative cases |
| Writing – Review & Editing | ✅ | Critical revision of manuscript drafts |
| Writing – Original Draft | ○ | Activate when authoring manuscript sections directly |
| Formal Analysis | ○ | Activate when directly performing data analysis |
| Methodology | ○ | Activate when designing study protocol |
| Visualization | ○ | Activate when creating original figures or tables |

**ICMJE Compliance:**
- [x] Criterion 1 — Conceptualization, Supervision, Investigation
- [x] Criterion 2 — Writing – Review & Editing
- [ ] Criterion 3 — Final approval (affirmed at submission)
- [ ] Criterion 4 — Accountability (affirmed at submission)

---

### 3b. Department Chair

| Field | Value |
|---|---|
| **Name** | [DEPARTMENT CHAIR] |
| **ID** | ATT-02 |
| **Title** | Chair, Department of Surgery |
| **Institution** | [INSTITUTION], [CITY, STATE] |
| **Department** | Department of Surgery |
| **Contact** | [EMAIL] |
| **ORCID** | [To be added] |
| **Status** | ✅ Verified |
| **Corresponding Author Eligible** | ✅ Yes |
| **Default Role** | Co-author on department-level publications |
| **Expertise Domains** | [e.g., general surgery, surgical oncology, departmental leadership] |

**Default CRediT Contributions:**

| CRediT Role | Active | Notes |
|---|---|---|
| Supervision | ✅ | Department-level oversight |
| Writing – Review & Editing | ✅ | Critical revision when listed as co-author |
| Conceptualization | ○ | Activate when involved in research question formulation |
| Investigation | ○ | Activate when directly involved in clinical care |

**ICMJE Compliance:**
- [x] Criterion 1 — Supervision
- [x] Criterion 2 — Writing – Review & Editing
- [ ] Criterion 3 — Final approval (affirmed at submission)
- [ ] Criterion 4 — Accountability (affirmed at submission)

> **Agent instruction:** ATT-02 should only be listed as co-author when directly involved in the work. Departmental chairmanship alone does not meet ICMJE criteria. If ATT-02 is listed, confirm at least one active CRediT role beyond Supervision.

---

### 3c. Attending Faculty

<!--
  Example rows below use fictional placeholder names so the template structure
  is clear to a fork/user. Replace with real faculty before production use.
-->

| ID | Name | Subspecialty | Institution | Contact | Status | Corresponding Eligible | Expertise Domains |
|---|---|---|---|---|---|---|---|
| ATT-03 | Dr. Jane Doe, MD | Acute Care Surgery | [INSTITUTION] | [EMAIL] | ✅ Verified | ✅ Yes | Trauma surgery, acute care, emergency general surgery |
| ATT-04 | Dr. John Smith, MD | Vascular Surgery | [INSTITUTION] | [EMAIL] | ✅ Verified | ✅ Yes | Vascular surgery, endovascular procedures |
| ATT-05 | [Faculty Name, Degree] | [Subspecialty] | [INSTITUTION] | [EMAIL] | [✅ / ⚠️] | [✅ / ○] | [Domains] |

**Agent Instructions — Attending Faculty Co-Authors:**
- When an attending is listed as co-author, their CRediT contributions must be specified per manuscript in the Production Plan
- Match faculty subspecialty to manuscript topic — flag if subspecialty mismatch: `ℹ️ NOTE: [Author] subspecialty ([subspecialty]) does not match manuscript topic ([topic]). Confirm intended contribution with corresponding author.`
- All faculty listed as co-authors must have COI disclosures filed (see `/context/coi-registry.md`)

---

## 4. Resident Co-Authors

<!--
  Populate these tables with actual resident rosters by PGY level.
  Rows below are placeholder structure — replace with real entries before production use.
-->

### 4a. Chief Residents (PGY-5)

| ID | Name | PGY | Contact | Status | Corresponding Eligible | Notes |
|---|---|---|---|---|---|---|
| RES-01 | [Resident Name, Degree] | 5 | [EMAIL] | [✅ / ⚠️] | ✅ Yes (with faculty co-corresponding) | Eligible for first-author case reports and resident research |

### 4b. Senior Residents (PGY-4)

| ID | Name | PGY | Contact | Status | Corresponding Eligible | Notes |
|---|---|---|---|---|---|---|
| RES-02 | [Resident Name, Degree] | 4 | [EMAIL] | [✅ / ⚠️] | ○ No (faculty corresponding required) | |

### 4c. Junior Residents (PGY-3)

| ID | Name | PGY | Contact | Status | Corresponding Eligible | Notes |
|---|---|---|---|---|---|---|
| RES-03 | [Resident Name, Degree] | 3 | [EMAIL] | [✅ / ⚠️] | ○ No | |

### 4d. PGY-2 Residents

| ID | Name | PGY | Contact | Status | Corresponding Eligible | Notes |
|---|---|---|---|---|---|---|
| RES-04 | [Resident Name, Degree] | 2 | [EMAIL] | [✅ / ⚠️] | ○ No | |

### 4e. PGY-1 Interns

| ID | Name | PGY | Contact | Status | Corresponding Eligible | Notes |
|---|---|---|---|---|---|---|
| RES-05 | [Resident Name, Degree] | 1 | [EMAIL] | [✅ / ⚠️] | ○ No | |

### Agent Instructions — Resident Co-Authors

```
# Authorship eligibility by PGY level
- PGY-5 (Chief): Eligible for first author on case reports and resident-led research.
  May serve as corresponding author with a faculty co-corresponding author.
- PGY-3/4: Eligible for first author on case reports with faculty supervision.
  Cannot serve as sole corresponding author; faculty corresponding required.
- PGY-1/2: Eligible for co-author when substantive contribution documented.
  Cannot serve as first or corresponding author without explicit Program Director approval.

# CRediT contributions for resident co-authors
- Residents must have at least one active CRediT role specified per manuscript
- Typical resident contributions:
    First author:  Writing – Original Draft, Investigation, Data Curation
    Co-author:     Investigation, Data Curation, Writing – Review & Editing
    Case report:   Investigation (participated in patient care), Writing – Original Draft

# ICMJE validation for residents
- Resident contributions are validated against the same ICMJE criteria as faculty
- "Participated in the surgery" alone = Investigation; satisfies criterion 1
  but requires Writing – Original Draft or Writing – Review & Editing for criterion 2
- If a resident's only contribution is Investigation, flag:
  ⚠️ ICMJE CRITERIA NOT MET: [Name] — only Investigation listed;
  criterion 2 (drafting or revision) not satisfied. Assign Writing role or
  move to Acknowledgments.
```

---

## 5. External Collaborators

<!--
  Add external collaborators here as they are identified for specific manuscripts.
  External collaborators are not bound by the institutional email domain.
  All external collaborators must have COI disclosures filed before submission.
-->

| ID | Name | Institution | Expertise | Contact | Status | Corresponding Eligible | ORCID |
|---|---|---|---|---|---|---|---|
| EXT-01 | — | — | — | — | Pending | — | — |

### Agent Instructions — External Collaborators
- External collaborators must be assigned an `EXT-XX` ID before being referenced in any manuscript
- All external collaborators require COI disclosure before submission — no exceptions
- External collaborator contact information must be verified before inclusion in any submitted document
- If an external collaborator is listed but not in this file, emit: `⚠️ AUTHOR NOT FOUND: [Name] is not listed in co-authors.md. Add entry and verify before including in manuscript.`

---

## 6. Acknowledgments Pool

Contributors who do not meet ICMJE authorship criteria but whose contributions should be recognized are listed in the Acknowledgments section of the manuscript. Common categories:

| Category | Example Contributions | Acknowledgment Language |
|---|---|---|
| **Technical assistance** | Data collection, chart review, IRB paperwork | "The authors thank [Name] for assistance with [contribution]." |
| **Statistical support** | Statistical consultation (without formal analysis role) | "Statistical consultation was provided by [Name], [Title], [Institution]." |
| **Administrative support** | Manuscript preparation, reference formatting | "The authors acknowledge [Name] for administrative support." |
| **Pathology / Radiology** | Image interpretation or preparation (without formal co-authorship) | "The authors thank [Name], [Specialty], for providing [imaging/pathology] interpretation." |
| **Departmental support** | Department chair granting access or resources (without substantive contribution) | "This work was supported by the Department of Surgery, [Institution]." |

> **Agent instruction:** If a contributor is moved from the author byline to Acknowledgments because they do not meet ICMJE criteria, the corresponding author must confirm: (1) the contributor agrees to be acknowledged, and (2) the acknowledgment language accurately describes their contribution. Flag: `ℹ️ ACKNOWLEDGMENT CONFIRMATION NEEDED: [Name] moved to Acknowledgments from author byline. Corresponding author must confirm.`

---

## 7. Author Order Conventions

Author order on manuscripts follows the conventions of academic surgical publishing:

| Position | Convention | Who |
|---|---|---|
| **First author** | Made the most substantial contribution to conception and writing | Usually the resident or fellow who did the primary work |
| **Second / Middle authors** | Contributed substantively to data, analysis, or writing | Co-investigators, data contributors, co-writers |
| **Second-to-last** | Senior collaborator or co-mentor | Faculty with significant intellectual contribution |
| **Last author (Senior)** | Overall supervision, mentorship, and project oversight | Attending surgeon / Program Director |

### Special Cases

| Scenario | Convention |
|---|---|
| **Equal contribution** | Denote with footnote: "Authors X and Y contributed equally to this work." |
| **Corresponding author** | May be any position; denoted with asterisk (*) and correspondence address |
| **Group authorship** | List individual authors and cite the group in byline: "for the [Group Name]" |

> **Agent instruction:** Author order is determined by the corresponding author, not by the agent. The Template Agent populates the author byline in the order provided in the writing request or Production Plan. If no order is specified, use the convention table above as guidance and flag: `ℹ️ AUTHOR ORDER: No explicit order provided. Using standard convention (first author = primary contributor; last author = senior). Corresponding author should confirm.`

---

## 8. Per-Manuscript Author Assignment Template

Each Production Plan includes a manuscript-specific author table. The Template Agent populates this from the information in the writing request, validated against this file.

```markdown
## Author Team — [Manuscript Title]

| Position | Name | ID | CRediT Roles | Corresponding | ICMJE | COI Status |
|---|---|---|---|---|---|---|
| First | [Name, Degree] | [ID] | [Role1, Role2, ...] | [Yes/No] | [✅ / ⚠️] | [Filed / ⚠️ Pending] |
| Second | [Name, Degree] | [ID] | [Role1, Role2, ...] | [No] | [✅ / ⚠️] | [Filed / ⚠️ Pending] |
| Last (Senior) | [Name, Degree] | [ID] | [Role1, Role2, ...] | [Yes/No] | [✅ / ⚠️] | [Filed / ⚠️ Pending] |

**Author Contributions Statement (for manuscript):**
[First Author] contributed to [CRediT roles in narrative form]. [Second Author] contributed to
[CRediT roles]. [Last Author] contributed to [CRediT roles] and supervised the project.
All authors approved the final manuscript and agree to be accountable for all aspects of the work.

**Corresponding Author:**
[Name, Degree]
[Department], [Institution]
[Address]
[Email]
[Phone — if required by venue]
```

---

## 9. Contact Verification Status

| Status | Meaning | Agent Action |
|---|---|---|
| ✅ Verified | Contact confirmed current and accurate | May use in submitted manuscripts |
| ⚠️ Unverified | Contact has not been verified or may be outdated | Do not include in submitted manuscripts; flag for corresponding author to resolve |

### Unverified Contacts — Resolution Tracker

| ID | Name | Issue | Priority | Resolved | Resolution Notes |
|---|---|---|---|---|---|
| — | — | — | — | [ ] | — |

> **Agent instruction:** Before any manuscript is marked ready for submission, ALL listed authors must have ✅ Verified contact status. If any author is ⚠️ Unverified at submission time, emit: `🛑 SUBMISSION BLOCKED: [Author Name] contact unverified. Resolve before submission.`

---

## 10. Agent Instructions — Global Rules

```
# Applies to ALL agents reading this file

# Authorship validation
- Template Agent validates every listed co-author against this file during Pre-Flight Check
- Every co-author must have an entry in this file before being listed on a manuscript
- If a name is provided that does not match any entry, emit:
  ⚠️ AUTHOR NOT FOUND: [Name] not listed in co-authors.md. Add entry before proceeding.

# ICMJE compliance
- All listed authors must meet all four ICMJE criteria
- CRediT contributions must map to at least ICMJE criteria 1 and 2
- Contributors who do not meet criteria go to Acknowledgments, not the byline
- Flag any authorship concern before — not after — manuscript drafting begins

# COI cross-reference
- For every author listed in a manuscript, check /context/coi-registry.md
- If COI status is ⚠️ Pending: flag in Production Plan but do not block cascade
- If COI status is still ⚠️ Pending at submission: block submission

# Contact use
- Only use contacts marked ✅ Verified in submitted manuscripts
- ⚠️ Unverified contacts must be replaced with [ID — CONTACT UNVERIFIED]
  in any document that will be submitted, emailed, or shared externally

# Name formatting
- Use full name with degree as listed (e.g., "Dr. Jane Doe, MD") in author bylines
- Use last name only (e.g., "Dr. Doe") in informal or inline references within author notes
- Do not infer, guess, or auto-complete partial names

# Corresponding author
- Every manuscript must have exactly one corresponding author designated
- Only authors marked "Corresponding Eligible: ✅ Yes" may serve
- PGY-5 residents may serve as corresponding with a faculty co-corresponding author
- PGY-1 through PGY-4 residents cannot serve as corresponding author
```

---

*Co-authors context file version 1.0 — [INSTITUTION], [PROGRAM]*
*File: /context/co-authors.md*
*Last updated: [DATE]*
*Maintained by: Corresponding Author / [PROGRAM DIRECTOR]*
*Next scheduled review: [DATE]*
*Approved by: [PROGRAM DIRECTOR]*
