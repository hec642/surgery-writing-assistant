# COI Registry — Surgery Writing Assistant
<!--
  CLAUDE CODE PROJECT: Surgery Writing Assistant
  ==========================================================
  FILE: /context/coi-registry.md
  PURPOSE: Single source of truth for Conflict of Interest (COI) disclosure
  status for all personnel eligible to be listed as authors on manuscripts
  produced by this system. Agents read this file to validate COI compliance
  before manuscript submission.

  THIS FILE COVERS:
  - ICMJE COI disclosure requirements
  - Individual COI declarations for all faculty and residents
  - External collaborator COI tracking
  - Disclosure timelines and renewal schedules
  - Manuscript-specific COI statement templates

  CROSS-REFERENCES:
  - /context/co-authors.md — Author directory with contribution tracking
  - /context/constraints.md § 3 — COI disclosure requirements
  - /context/overview.md — Project identity, agent roster
  - agents/specialists/template-agent.md — Pre-Flight Check validates COI status

  USAGE:
  - Place this file at /context/coi-registry.md
  - Template Agent checks this file during Pre-Flight Check (step 5)
  - Agents must NEVER overwrite this file — read-only input
  - COI disclosures must be renewed annually or when relationships change
  - All listed authors must have ✅ Filed status before manuscript submission
  - Update through the corresponding author or [PROGRAM DIRECTOR]

  THIS IS A TEMPLATE. The entries below are illustrative placeholder structure.
  Replace with real disclosures before production use.
-->

---

## 1. ICMJE COI Disclosure Requirements

### 1.1 Standard
All authors on manuscripts produced by this system must complete a COI disclosure in accordance with the **ICMJE Recommendations for the Conduct, Reporting, Editing, and Publication of Scholarly Work in Medical Journals**.

### 1.2 What Must Be Disclosed
Each author must disclose all financial and non-financial relationships that could be perceived as potential conflicts of interest, including:

| Category | Examples |
|----------|----------|
| **Grants / Research funding** | Industry-sponsored research, government grants related to the topic |
| **Consulting / Advisory** | Paid consulting, advisory board membership, expert testimony |
| **Speaker fees / Honoraria** | Speaker bureaus, invited lectures with industry sponsorship |
| **Stock / Equity** | Ownership interest in companies related to manuscript content |
| **Royalties / Patents** | Intellectual property related to devices, drugs, or techniques discussed |
| **Employment** | Current or recent employment by entities with interest in the work |
| **Personal relationships** | Board membership, leadership roles in relevant organizations |
| **Institutional relationships** | Institutional grants, contracts, or agreements with relevant entities |

### 1.3 Disclosure Window
- **Lookback period:** 36 months prior to the date of manuscript submission
- **Threshold:** Any financial relationship totaling **$5,000 or more** in aggregate over the lookback period, or any equity interest regardless of value
- **Non-financial relationships:** No monetary threshold — disclose if a reasonable person could perceive a conflict

### 1.4 Renewal Schedule
- COI disclosures must be **renewed annually** from the date of filing
- COI disclosures must be **updated immediately** when a new relationship is established
- Expired disclosures revert to `⚠️ Expired` status and block manuscript submission

---

## 2. Faculty COI Declarations

### 2a. Program Director

| Field | Value |
|-------|-------|
| **Author** | [PROGRAM DIRECTOR] |
| **ID** | ATT-01 |
| **COI Status** | ✅ Filed |
| **Declaration** | No relevant financial relationships to disclose |
| **Date Filed** | [YYYY-MM-DD] |
| **Expiration** | [YYYY-MM-DD] |
| **ICMJE Form** | On file |
| **Notes** | — |

### 2b. Department Chair

| Field | Value |
|-------|-------|
| **Author** | [DEPARTMENT CHAIR] |
| **ID** | ATT-02 |
| **COI Status** | ✅ Filed |
| **Declaration** | No relevant financial relationships to disclose |
| **Date Filed** | [YYYY-MM-DD] |
| **Expiration** | [YYYY-MM-DD] |
| **ICMJE Form** | On file |
| **Notes** | — |

### 2c. Attending Faculty

<!--
  Example rows use fictional placeholder names. Replace with real entries.
-->

| ID | Name | COI Status | Declaration | Date Filed | Expiration | ICMJE Form |
|----|------|-----------|-------------|------------|------------|------------|
| ATT-03 | Dr. Jane Doe, MD | ✅ Filed | No relevant financial relationships | [YYYY-MM-DD] | [YYYY-MM-DD] | On file |
| ATT-04 | Dr. John Smith, MD | ✅ Filed | No relevant financial relationships | [YYYY-MM-DD] | [YYYY-MM-DD] | On file |
| ATT-05 | [Faculty Name, Degree] | [✅ / ⚠️] | [Declaration] | [YYYY-MM-DD] | [YYYY-MM-DD] | [On file / —] |

> **Agent instruction:** If any faculty member acquires a new financial relationship (consulting, speaking, equity, research funding) relevant to a manuscript topic, this table must be updated before that manuscript is submitted. The corresponding author is responsible for verifying currency.

---

## 3. Resident COI Declarations

<!--
  Populate these tables with actual resident COI disclosures by PGY level.
  Rows below are placeholder structure only.
-->

### 3a. Chief Residents (PGY-5)

| ID | Name | COI Status | Declaration | Date Filed | Expiration |
|----|------|-----------|-------------|------------|------------|
| RES-01 | [Resident Name, Degree] | [✅ / ⚠️] | [Declaration] | [YYYY-MM-DD] | [YYYY-MM-DD] |

### 3b. Senior Residents (PGY-4)

| ID | Name | COI Status | Declaration | Date Filed | Expiration |
|----|------|-----------|-------------|------------|------------|
| RES-02 | [Resident Name, Degree] | [✅ / ⚠️] | [Declaration] | [YYYY-MM-DD] | [YYYY-MM-DD] |

### 3c. Junior Residents (PGY-3)

| ID | Name | COI Status | Declaration | Date Filed | Expiration |
|----|------|-----------|-------------|------------|------------|
| RES-03 | [Resident Name, Degree] | [✅ / ⚠️] | [Declaration] | [YYYY-MM-DD] | [YYYY-MM-DD] |

### 3d. PGY-2 Residents

| ID | Name | COI Status | Declaration | Date Filed | Expiration |
|----|------|-----------|-------------|------------|------------|
| RES-04 | [Resident Name, Degree] | [✅ / ⚠️] | [Declaration] | [YYYY-MM-DD] | [YYYY-MM-DD] |

### 3e. PGY-1 Interns

| ID | Name | COI Status | Declaration | Date Filed | Expiration |
|----|------|-----------|-------------|------------|------------|
| RES-05 | [Resident Name, Degree] | [✅ / ⚠️] | [Declaration] | [YYYY-MM-DD] | [YYYY-MM-DD] |

> **Agent instruction:** Residents in academic community hospital programs rarely have industry financial relationships. However, COI disclosures are still required. If a resident discloses a relationship (e.g., industry-sponsored research fellowship, device company educational grant), update the Declaration field with specifics.

---

## 4. External Collaborator COI Declarations

<!--
  Add external collaborator COI disclosures here as they are identified.
  External collaborators must file COI disclosures before any manuscript
  listing them as co-author is submitted for publication.
-->

| ID | Name | Institution | COI Status | Declaration | Date Filed | Expiration |
|----|------|------------|-----------|-------------|------------|------------|
| EXT-01 | — | — | — | — | — | — |

### Agent Instructions — External COI
- Every external collaborator listed in `/context/co-authors.md` must have a corresponding entry here
- External collaborators must complete the **ICMJE Uniform Disclosure Form** before submission
- If an external collaborator has disclosed financial relationships, the corresponding author must review the disclosure and determine if mitigation is needed
- If an external collaborator's COI entry is missing, emit: `<!-- COI: External collaborator [Name] (EXT-XX) has no COI disclosure on file. ICMJE form required before submission. -->`

---

## 5. COI Status Definitions

| Status | Symbol | Meaning | Agent Action |
|--------|--------|---------|-------------|
| Filed | ✅ | ICMJE form completed; no conflicts or conflicts disclosed and documented | May proceed with manuscript |
| Pending | ⚠️ | ICMJE form not yet completed | Flag in Production Plan; do not block cascade; block submission |
| Expired | ⚠️ | ICMJE form on file but past 12-month renewal date | Treat as Pending; notify corresponding author to renew |
| Conflict Disclosed | ✅ + ⚡ | ICMJE form completed; one or more relationships disclosed | May proceed; include disclosure details in manuscript COI statement |
| Waived | N/A | Not applicable (e.g., acknowledged contributor, not author) | No COI entry required |

---

## 6. Pending / Expired COI — Resolution Tracker

| ID | Name | Issue | Priority | Assigned To | Target Date | Resolved | Notes |
|----|------|-------|----------|-------------|-------------|----------|-------|
| — | — | — | — | — | — | [ ] | — |

> **Agent instruction:** This table tracks all individuals whose COI status is not ✅ Filed. When a pending COI is resolved, update the status in the relevant section above, mark as resolved here, and add the resolution date. Corresponding author or [PROGRAM DIRECTOR] must confirm.

---

## 7. Per-Manuscript COI Statement Templates

### 7.1 All Authors — No Conflicts

```markdown
## Conflict of Interest Disclosure

The authors declare no conflicts of interest relevant to this manuscript. All authors
have completed the ICMJE Uniform Disclosure Form. The authors have no financial
relationships with any organizations that might have an interest in the submitted work,
and no other relationships or activities that could appear to have influenced the
submitted work.
```

### 7.2 One or More Authors — Conflicts Disclosed

```markdown
## Conflict of Interest Disclosure

[Author Name] reports [nature of relationship] from [Entity Name], outside the
submitted work. All other authors declare no conflicts of interest. All authors
have completed the ICMJE Uniform Disclosure Form.
```

### 7.3 Funding Statement — No External Funding

```markdown
## Funding

This research received no specific grant from any funding agency in the public,
commercial, or not-for-profit sectors.
```

### 7.4 Funding Statement — External Funding

```markdown
## Funding

This work was supported by [Funding Source] [Grant Number]. The funder had no role
in study design, data collection, analysis, manuscript preparation, or the decision
to publish.
```

> **Agent instruction:** The Document Architect selects the appropriate template based on the COI status of all listed authors. If all authors have "No relevant financial relationships," use template 7.1. If any author has a disclosed conflict, use template 7.2 with the specific details from this registry. Always pair the COI statement with the appropriate funding statement (7.3 or 7.4).

---

## 8. Agent Instructions — Global COI Rules

```
# Applies to ALL agents reading this file

# Pre-Flight COI Check (Template Agent, step 5)
- For every author listed in the manuscript, look up their COI status in this file
- If status is ✅ Filed: record as compliant in Production Plan
- If status is ⚠️ Pending or ⚠️ Expired: flag in Production Plan but DO NOT block cascade
  Production can proceed; submission cannot.
- If author is not found in this registry: emit
  ⚠️ COI NOT FOUND: [Name] ([ID]) has no entry in coi-registry.md.
  ICMJE disclosure form required before manuscript submission.

# Submission Gate
- A manuscript CANNOT be marked ready for submission unless ALL listed authors
  have COI status = ✅ Filed (or ✅ + ⚡ Conflict Disclosed)
- If any author is ⚠️ Pending or ⚠️ Expired at submission time:
  🛑 SUBMISSION BLOCKED: COI disclosure not filed for [Author Name] ([ID]).
  Resolve before submission.

# COI Statement Construction
- Document Architect constructs the COI statement using templates in § 7
- COI statement must list EVERY author's disclosure status — not just those with conflicts
- "No conflicts" must be explicitly stated; never leave the section blank or omit it

# Expiration Monitoring
- When reading this file, check all Expiration dates against the current date
- If any author's COI has expired, treat as ⚠️ Expired and add to Resolution Tracker (§ 6)
- Notify: ⚠️ COI EXPIRED: [Name] ([ID]) — disclosure expired [Date].
  Renewal required before manuscript submission.

# Registry Completeness
- If this registry has fewer entries than /context/co-authors.md, emit:
  ⚠️ COI REGISTRY INCOMPLETE: [n] authors in co-authors.md have no COI entry.
  List: [IDs without entries].

# Confidentiality
- COI disclosure details are confidential until published in a manuscript
- Do not include COI details in informal communications, meeting notes, or
  documents not intended for submission
```

---

## 9. ICMJE Disclosure Form Reference

All COI disclosures in this registry correspond to the **ICMJE Uniform Disclosure Form for Potential Conflicts of Interest**.

- **Form location:** [icmje.org/disclosure-of-interest](https://www.icmje.org/disclosure-of-interest/)
- **Institutional copy:** On file with the [PROGRAM DIRECTOR]'s office
- **Completion method:** Each author completes the form individually and submits to the corresponding author
- **Storage:** Original forms stored securely; this registry is a summary index

> **Note:** Some journals require the original ICMJE forms to be submitted alongside the manuscript. The corresponding author is responsible for collecting and submitting original forms. This registry does not replace the forms — it tracks their completion status.

---

*COI Registry version 1.0 — Surgery Writing Assistant*
*[INSTITUTION], [PROGRAM]*
*File: /context/coi-registry.md*
*Last updated: [DATE]*
*Maintained by: Corresponding Author / [PROGRAM DIRECTOR]*
*Next scheduled review: [DATE]*
*Approved by: [PROGRAM DIRECTOR]*
