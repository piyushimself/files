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

Generated file: `Global_Kids_Books_Complete_Guide_editorially-corrected_v6.pdf` (30 pages; SHA-256 `79b5473101c83297a54f4ee228b9f1fc13119bd3f31bc798fff3d539b908bd30`). This is a separate deliverable, not a replacement for the original upload.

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


## Global Kids Books — expanded verification (9 December 2026)

The table-level parser extracted all **317** entries. Per-age-band row counts match the contents page exactly: 0–2: 39; 3–4: 39; 5–6: 46; 7–8: 44; 9–10: 39; 11–12: 33; 13–14: 31; 15–17: 46.

A preliminary exact normalized title+author comparison found **16 repeated pairs** (32 entries), leaving 301 distinct normalized title-author pairs. These are not automatically errors; some may be intentional repeats or re-reading suggestions. Edition-level identity and intent remain unresolved. A 317-row manifest with source page and repeat-group identifiers is supplied separately as `GLOBAL-KIDS-BOOKS-ENTRY-MANIFEST_COMPACT.csv` (SHA-256: `bc457d7278099048c87aa6b45cbc88f992a14db556d67fdb42ea70d50eadadc6`).

### Source-verified metadata corrections in v3

- Page 25: `The Absolutely True Diary of a Rez` corrected to *The Absolutely True Diary of a Part-Time Indian* by Sherman Alexie. Publisher source: https://www.hachettebookgroup.com/titles/sherman-alexie/the-absolutely-true-diary-of-a-part-time-indian/9780316013680/
- Page 18: `Frances Burnett` corrected to Frances Hodgson Burnett for *The Secret Garden* and *A Little Princess*. Publisher sources: https://www.simonandschuster.co.in/books/The-Secret-Garden/Frances-Hodgson-Burnett/Aladdin-Classics/9780689831416 and https://www.simonandschuster.co.in/books/A-Little-Princess/Frances-Hodgson-Burnett/Aladdin-Classics/9780689844072
- Page 27: missing glyphs in Ryszard Kapuściński's surname corrected to the publisher-style ASCII rendering `Ryszard Kapuscinski`. Publisher source: https://www.penguin.co.uk/books/26115/the-shadow-of-the-sun-by-kapuscinski-ryszard/9780141928753

### Age-band warning

*The House of the Scorpion* remains listed in the 9–10 band, but Simon & Schuster lists ages 12–99 (grades 7+). A warning was added to the 9–10 section; the book has not been moved until the age-band policy is applied consistently. Publisher source: https://www.simonandschuster.co.in/books/The-House-of-the-Scorpion/Nancy-Farmer/The-House-of-the-Scorpion/9780689852237

**Current derivative:** `Global_Kids_Books_Complete_Guide_editorially-corrected_v6.pdf` (30 pages; SHA-256 `79b5473101c83297a54f4ee228b9f1fc13119bd3f31bc798fff3d539b908bd30`). It includes the earlier count/narrative corrections plus the verified title, author and age-note changes.

**Global Kids Books remains PARTIALLY CORRECTED — NOT COMPLETE.**


### Additional held record — page 28

`The Diary of a Young Bride` is attributed only to `Various Middle Eastern authors`, with no editor, publisher, ISBN or edition. Targeted exact-title searches did not surface a reliable publisher/catalogue record matching that title and attribution. This is **not** proof that the title does not exist; it is insufficient bibliographic evidence for a reader-facing recommendation.

The v4 derivative marks the row **HOLD**, removes the unsupported generic author attribution, and tells readers not to recommend it until the exact title, author/editor, publisher and ISBN are verified. The 317 row count still includes this held record; it must not be described as 317 verified recommendations.

Manifest entry `GKB-312` is marked held. The record may be restored or corrected if an editor supplies a traceable citation.

**Current derivative:** `Global_Kids_Books_Complete_Guide_editorially-corrected_v6.pdf` (30 pages; SHA-256 `79b5473101c83297a54f4ee228b9f1fc13119bd3f31bc798fff3d539b908bd30`). Manifest SHA-256: `bc457d7278099048c87aa6b45cbc88f992a14db556d67fdb42ea70d50eadadc6`.


### Cinema 900 and Asian Books — current source-access blocker

- Repository paths confirmed: `cinema_900 (1).pdf` (197,357 bytes) and `asian_books_curriculum.pdf` (125,870 bytes). No local Library copies were available in this session. The repository connector exposes them as binary PDF content, not inspectable page text; no edits were made to either original.
- Related HTML collections were checked only as context: `cinematic-database (1).html` has 1,124 rows and `cinematic_canon (1).html` has 1,413 records, with 637 normalized-title matches. These are distinct collections and cannot resolve the Cinema 900 PDF's 300/900/835 discrepancy.
- Asian Books still has 25 placeholder markers and 40 “Not Asian” statements; the strict-Asian versus comparative Asian/world scope must be settled before classification or replacement.
- **Next required input:** attach both PDFs in chat or provide accessible local copies. Do not infer source corrections from the related HTML collections.


### Additional 13–14 age-band corrections in v6

- The section now warns that some entries are adult novels or selected excerpts, not only YA books.
- `Jade City` is marked “not a 13–14 recommendation” because the author's official site says it is suitable for adult readers: https://www.fondalee.com/books/jade-city/
- `A Long Way Gone` now notes that Common Sense Media lists ages 14–18 and recommends context for readers aged 14+: https://www.commonsensemedia.org/book-reviews/a-long-way-gone-memoirs-of-a-boy-soldier
- `Half of a Yellow Sun` is explicitly labelled as an adult novel with selected excerpts only: https://www.chimamanda.com/half-of-a-yellow-sun/
- `Americanah (YA sections)` was changed to `Americanah (excerpts)`. The author and publisher describe the work as a novel; the guide did not identify a YA edition or the selected passage range: https://www.chimamanda.com/americanah/ and https://www.penguinrandomhouse.com/books/878/americanah-by-chimamanda-ngozi-adichie/

The 317-row manifest now carries review-status notes for six entries: the held bibliographic record and five age/excerpt flags. This does not complete the age-suitability review.

**Current derivative:** `Global_Kids_Books_Complete_Guide_editorially-corrected_v6.pdf` (30 pages; SHA-256 `79b5473101c83297a54f4ee228b9f1fc13119bd3f31bc798fff3d539b908bd30`). Manifest SHA-256: `bc457d7278099048c87aa6b45cbc88f992a14db556d67fdb42ea70d50eadadc6`.

## Final checkpoint — 10 December 2026

### Global Kids Books first-pass deliverable closed

- Final derivative: Global_Kids_Books_Complete_Guide_editorially-corrected_FINAL.pdf (30 pages; SHA-256 c8ea604b570d7413f5ab8854f2d30dac8337c60443061e8f71735fbc2fa2fb6f).
- Final manifest: GLOBAL-KIDS-BOOKS-ENTRY-MANIFEST_FINAL.csv (317 rows; SHA-256 094e041fe0ef202c84728aa7c5ca85524717fa457672b0194c9ca39b08e614dc).
- Reconciled count: 317 catalogue rows = 316 age-band recommendation entries + 1 held bibliographic record.
- 16 repeated title-author pairs (32 entries) are retained as cross-age revisit options. The manifest marks the repeats; 300 distinct normalized title-author pairs remain among recommendations.
- The 15–17 contents line now states 45 recommendations + 1 held record. The PDF cover and editorial note distinguish age-band entries, distinct title-author pairs and the held item.
- The PDF has 30 pages; amended pages were text-checked and visually inspected. Original uploads remain unchanged.

### Remaining project blockers

The Global Kids Books first pass is closed, not the full bibliographic/age suitability/rights audit. Comparison against the second guide and full record-level metadata checks remain open. Cinema 900 and Asian Books cannot be responsibly corrected until their source PDFs are available in readable form; Asian Books also needs an agreed scope rule.

**Workstream status: bounded first-pass complete; comprehensive review open.**