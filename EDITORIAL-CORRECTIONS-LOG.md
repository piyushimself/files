# Editorial and Content Corrections

**Status:** Active workstream  
**Started:** 9 December 2026  
**Branch:** `editorial/content-corrections-2026-12-09`  
**Base:** `main` at `17f7e1a80786b7f64b8ccddb5de6842bf4ceef2f`

## Scope

This workstream is limited to editorial and source-content quality: factual accuracy, catalogue counts, completeness, source attribution, bibliographic metadata, URLs, age suitability, ratings provenance, clarity and layout fidelity.

Do not spend time on deployment, styling, automated browser regression, workflow cleanup or other non-editorial remediation in this workstream unless an editorial correction requires a narrowly scoped validation.

## Preservation and evidence rules

1. Never overwrite, rename or delete original uploaded source files.
2. Make corrections in a separate corrected derivative or generated-content file, with the source filename and revision clearly recorded.
3. Do not invent missing titles, authors, publication details, ratings, URLs, licences or citations.
4. Separate verified facts from editorial interpretation and unverified claims.
5. For every count, record the counting unit and deduplication rule. Distinguish numbered slots, non-empty entries, unique works and editions.
6. For every time-sensitive claim, record the source and the date checked. If it cannot be verified, qualify or remove the claim.
7. Preserve unresolved owner decisions as explicit questions; do not silently choose a scope or classification.

## Priority queue

### P0 — Global Kids Books
- Reconcile the eight age-band counts (317 entries) against the 600+ headline claim.
- Establish whether the two guides are alternate editions, overlapping selections or separate collections; quantify overlap using a documented matching rule.
- Review developmental statements. Remove unsupported neuroscience or universal claims; distinguish evidence-backed guidance from suggestions and editorial opinion.
- Check age-band placement, title/author/edition metadata, duplicate records and table/column reading order.
- Do not call the collection a 600+ guide unless the count is demonstrated.

### P0 — Cinema 900
- Reconcile the cover claim (100 × 3 = 300), body structure (300 × 3 = 900) and related library count (835).
- Determine whether the figures count sections, numbered slots, entries or distinct films.
- Publish a transparent count statement only after a reproducible title/director/year deduplication pass.
- Do not silently relabel the collection or infer that 835 is the correct total without record-level comparison.

### P0 — Asian Books
- Resolve the intended scope: Asian literature, comparative Asian/world literature, or a broader curriculum.
- Audit the 25 placeholder markers and 40 “Not Asian” statements at record level; these are marker counts, not necessarily unique invalid titles.
- Replace placeholders only when reliable bibliographic evidence exists. Reclassify or remove entries only under the agreed scope.
- Review regional labels, author identity, title/translation/edition metadata and cultural framing.

### P1 — Remaining source catalogue
- Reconcile title/count mismatches and duplicate entries.
- Verify URLs and access claims; verify licence claims separately from link availability.
- Check bibliographies, quotations, attributions, author names, editions and translations.
- Review age suitability and mature-content labels.
- Add source URLs and an explicit as-of date for ratings; otherwise label ratings as unverified or remove current-sounding claims.

## Completion record

A finding is complete only when the corrected derivative is saved, its source evidence and counting/matching rule are recorded, and the result has been checked against the source. If evidence or an owner decision is missing, record the exact blocker and leave the finding open.

## Initial known findings (not yet marked corrected)

| Collection | Finding | Current status |
|---|---|---|
| Global Kids Books | 317 age-band entries versus 600+ headline; substantial overlap between two guides; uncited developmental claims | Partial — count and narrative claims corrected in a separate derivative; overlap and record-level review remain open |
| Cinema 900 | 300 / 900 / 835 counts conflict; counting and deduplication rule unsettled | Open — record-level reconciliation required |
| Asian Books | Scope decision pending; 25 placeholder markers and 40 “Not Asian” statements | Open — editorial scope decision required |
| Other catalogues | Count, URL, licence, bibliography, quotation, attribution, metadata, age suitability and ratings-provenance checks | Open — itemized source review required |

**No original source file has been changed by creating this log.**

## Global Kids Books — first editorial correction pass (9 December 2026)

**Source inspected:** `Global_Kids_Books_Complete_Guide_layout-fixed2.pdf`, a 30-page prior generated/layout-corrected derivative available in the working Library. The original repository upload `Global_Kids_Books_Complete_Guide.pdf` and all original uploads remain unchanged.

### Verified count

The contents page lists eight age-band entry counts:

| Age band | Listed entries |
|---|---:|
| 0–2 | 39 |
| 3–4 | 39 |
| 5–6 | 46 |
| 7–8 | 44 |
| 9–10 | 39 |
| 11–12 | 33 |
| 13–14 | 31 |
| 15–17 | 46 |
| **Total** | **317** |

Counting unit: age-band entries as listed in the contents page. This is **not** a count of unique works: repeated titles across age bands and duplicate editions have not yet been deduplicated. The cover's “600+” claim was therefore unsupported by the guide's own displayed counts.

### Corrections made in a separate derivative

Generated file: `Global_Kids_Books_Complete_Guide_editorially-corrected_v1.pdf` (30 pages; SHA-256 `479183c3b23ef48be9e409a6f089e76b48c381f0a23f9bb3d9748c461ebe13e1`). This is a separate deliverable, not a replacement for the original upload.

- Cover: changed “600+” to “317 age-band entries”; removed the unverified “50+ countries” count; changed the claim of being fully sequenced by developmental stage to a description of eight broad age bands.
- Page 2: removed uncited claims that cultural exposure reliably produces higher empathy, vocabulary, critical thinking and resilience; removed the claim that the age bands align to developmental milestones. Replaced them with qualified, non-causal descriptions and a reminder that age bands are browsing guidance.
- Page 4: removed the “brain-building gold” claim and made the infant-reading tip responsive to the baby's attention.
- Page 17: removed the implied requirement to read at least one book from every continent.
- Page 26: removed the unsupported claim that reading at this age builds lifelong emotional intelligence and critical thinking; added a note to review mature themes and individual editions before choosing.
- Page 29: revised claims about neural pathways, country totals, rereading, question-led learning, parental reading habits, weekly library visits, lifelong negative associations and reward-based reading milestones.

### Validation performed

- Confirmed the eight contents-page counts sum to 317.
- Confirmed the corrected derivative retains 30 pages; page 13 was already blank in the inspected source derivative.
- Re-extracted text and confirmed the “600+”, “50+ countries”, “neural pathways”, “higher empathy scores”, developmental-alignment and other identified unsupported claims no longer appear in the corrected output.
- Rendered and visually inspected changed pages 1, 2, 4, 17, 26 and 29. Original source files were not edited.

### Remaining open work — Global Kids Books

1. The reported ~55% overlap with `Global_Kids_Reading_Guide_FINAL (1).pdf` has **not** been independently reproduced in this pass. The comparison source was not available in the Library retrieval results. Do not treat the overlap as confirmed or resolved until both complete files can be compared using a documented title/author/edition matching rule.
2. The exact number of distinct countries/origins is not verified. The “50+ countries” claim was removed rather than replaced with another unverified number.
3. The 317 entries still require record-level review for duplicate works, author/title accuracy, editions, translations, origin labels and age-band placement.
4. Mature-content suitability requires a title-by-title review across all age bands. The new note on the 15–17 section is a caution, not a completed suitability audit.
5. Bibliography, publication details, external links and rights/permission status remain unverified. This derivative is not publication or rights clearance.

**Global Kids Books status: PARTIALLY CORRECTED — NOT COMPLETE.**

**Preservation check:** no original source upload was overwritten, renamed or deleted.
