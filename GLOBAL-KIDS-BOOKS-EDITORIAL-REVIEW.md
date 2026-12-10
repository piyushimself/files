# Global Kids Books — Editorial Review and First Correction Pass

**Review date:** 9 December 2026  
**Status:** Bounded first-pass deliverable complete; comprehensive catalogue review remains open  
**Working branch:** `editorial/content-corrections-2026-12-09`

## Source and preservation

The review inspected the 30-page prior generated/layout-corrected derivative `Global_Kids_Books_Complete_Guide_layout-fixed2.pdf` from the working Library. It did not overwrite, rename or delete the original repository upload `Global_Kids_Books_Complete_Guide.pdf`.

A separate corrected derivative was generated in the active work session as `Global_Kids_Books_Complete_Guide_editorially-corrected_FINAL.pdf` (30 pages; SHA-256: `c8ea604b570d7413f5ab8854f2d30dac8337c60443061e8f71735fbc2fa2fb6f`). It is supplied separately in the conversation and is not represented as a committed repository source file.

## 1. Count reconciliation

The contents page lists the following age-band counts:

| Age band | Entries |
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

The sum is 317. The count unit is **age-band entries**, not unique titles or unique editions. Repeated works across age bands and editions have not been deduplicated. The cover's “600+” claim is unsupported by the guide's own contents page.

The “50+ countries” claim was not independently established from a canonical list of distinct country/origin values. It was removed rather than replaced with another unverified total.

## 2. Corrections in the separate derivative

| Page | Issue | Correction |
|---|---|---|
| 1 | “600+ Stories/Books” contradicted by the contents-page counts; “50+ Countries” unverified; “fully sequenced by age and developmental stage” implies a formal developmental basis | Replaced with “317 age-band entries”, “Multiple regions” and “Organised into eight broad age bands”. |
| 2 | Uncited causal claims that culturally diverse stories reliably produce higher empathy, vocabulary, critical thinking and resilience | Replaced with a qualified description of the guide's purpose and the perspectives stories may introduce. |
| 2 | Age bands claimed to align with cognitive and emotional development milestones | Clarified that bands are broad browsing suggestions, not validated milestones or fixed reading levels. |
| 4 | “Any book at this stage is brain-building gold” | Replaced with a practical tip to follow the baby's attention and pause when needed. |
| 17 | Implied requirement to read at least one book from every continent | Replaced with an interest-led discussion suggestion and a publisher-age warning for *The House of the Scorpion* (listed in this section but publisher-listed for ages 12+). |
| 26 | Unsupported claim that reading at this age builds lifelong emotional intelligence and critical thinking | Replaced with a discussion prompt. Added a caution that some titles contain mature themes and editions should be reviewed before selection. |
| 29 | Unsupported/absolute claims about neural pathways, 50+ countries, rereading mastery, question-led learning, parental reading habits, library visits, lifelong negative associations and rewards | Reworded as practical, non-causal suggestions without numerical or lifelong outcome claims. |

## 3. Validation

- Parsed all 317 catalogue rows from the age-band tables. Per-band row counts exactly match the contents page: 39, 39, 46, 44, 39, 33, 31 and 46 (317 total).
- Confirmed the corrected derivative retains 30 pages. Page 13 was already blank in the inspected source derivative.
- Re-extracted the corrected PDF text and confirmed the “600+”, “50+ countries”, “neural pathways”, “higher empathy scores”, developmental-alignment and other identified unsupported claims no longer appear.
- Rendered and visually inspected changed pages 1, 2, 4, 17, 18, 23, 25, 26, 27, 28 and 29.
- No original source upload was modified.

## 4. Remaining work — not closed

1. **Overlap with `Global_Kids_Reading_Guide_FINAL (1).pdf`:** the previously reported ~55% overlap has not been independently reproduced. The comparison PDF was not available in Library retrieval. It requires both complete files and a documented matching rule using title, author and edition.
2. **Repeated entries:** a preliminary exact normalized title+author match found 16 repeated pairs (32 entries) across age bands; after excluding the held record, there are 300 distinct recommendation title-author pairs. This is not a unique-work count: editions, retellings and intentional re-reading are not distinguished.
3. **Bibliographic accuracy:** a first source-verified pass corrected three visible issues (full title of *The Absolutely True Diary of a Part-Time Indian*; author name Frances Hodgson Burnett for *The Secret Garden* and *A Little Princess*; missing-glyph rendering of Ryszard Kapuscinski). The remaining entries still require record-level title/author/edition/translation and origin checks.
4. **Age suitability:** *The House of the Scorpion* appears in the 9–10 band, while its publisher lists ages 12+. A specific warning was added, but the title has not been moved pending a consistent age-band policy. A title-by-title suitability and content-note review across all eight bands remains open.
5. **Research and advice:** the derivative removes unsupported causal claims, but no new empirical claim has been added. If research claims are reintroduced, they require appropriate sources and careful wording.
6. **Links, bibliography and rights:** external URLs, bibliography completeness and publication permission remain unverified. This work does not grant publication or republication clearance.

**Disposition:** the bounded first-pass deliverable is complete in the separate final derivative. A comprehensive record-level audit remains open.

## 5. Record-level count, duplicate and metadata checks

A row parser extracted 317 title-author entries from the catalogue tables and matched each age-band total to the contents page. The compact manifest `GLOBAL-KIDS-BOOKS-ENTRY-MANIFEST_COMPACT.csv` contains the 317 entries with page references and repeat-group identifiers (SHA-256: `094e041fe0ef202c84728aa7c5ca85524717fa457672b0194c9ca39b08e614dc`). It is supplied separately in the conversation.

The exact normalized title+author pass found these repeated pairs:

| Title | Author | Age bands |
|---|---|---|
| The Tiger Who Came to Tea | Judith Kerr | 0–2; 5–6 |
| Lalani of the Distant Sea | Erin Entrada Kelly | 5–6; 7–8 |
| The Little Black Fish | Samad Behrangi | 7–8; 11–12 |
| Emil and the Detectives | Erich Kästner | 7–8; 11–12 |
| Chinese Cinderella | Adeline Yen Mah | 9–10; 11–12 |
| The Breadwinner | Deborah Ellis | 9–10; 13–14 |
| The Garbage King | Elizabeth Laird | 9–10; 11–12 |
| Journey to Jo'burg | Beverley Naidoo | 9–10; 11–12 |
| Children of Blood and Bone | Tomi Adeyemi | 11–12; 13–14 |
| The Diary of a Young Girl | Anne Frank | 11–12; 13–14 |
| Esperanza Rising | Pam Muñoz Ryan | 11–12; 13–14 |
| The Kite Runner | Khaled Hosseini | 13–14; 15–17 |
| The Famished Road | Ben Okri | 13–14; 15–17 |
| The Book Thief | Markus Zusak | 13–14; 15–17 |
| The Alchemist | Paulo Coelho | 13–14; 15–17 |
| Never Let Me Go | Kazuo Ishiguro | 13–14; 15–17 |

Editorial decision for this first pass: retain all 16 repeated title-author pairs as cross-age revisit options. The manifest marks all 32 rows with their repeat-group IDs and explains that these count as separate age-band entries but not separate unique title-author pairs. Edition-level identity and suitability still require a deeper audit.

### Publisher-verified metadata corrections in v3

- Page 25: `The Absolutely True Diary of a Rez` was restored to the full title, *The Absolutely True Diary of a Part-Time Indian*, by Sherman Alexie. The publisher lists the full title and author: https://www.hachettebookgroup.com/titles/sherman-alexie/the-absolutely-true-diary-of-a-part-time-indian/9780316013680/
- Page 18: `Frances Burnett` was corrected to Frances Hodgson Burnett for both *The Secret Garden* and *A Little Princess*. Official publisher pages: https://www.simonandschuster.co.in/books/The-Secret-Garden/Frances-Hodgson-Burnett/Aladdin-Classics/9780689831416 and https://www.simonandschuster.co.in/books/A-Little-Princess/Frances-Hodgson-Burnett/Aladdin-Classics/9780689844072
- Page 27: missing glyphs in the rendering of Ryszard Kapuściński were replaced with the publisher-style ASCII transliteration `Ryszard Kapuscinski` in the PDF. Penguin lists the author as Ryszard Kapuscinski: https://www.penguin.co.uk/books/26115/the-shadow-of-the-sun-by-kapuscinski-ryszard/9780141928753

### Age-band issue recorded

*The House of the Scorpion* remains in the 9–10 section, but the publisher lists ages 12–99 (and grades 7+). A note was added to the section to prevent readers treating it as a 9–10 recommendation. It is not moved until the age-band policy is applied consistently across all entries. Publisher source: https://www.simonandschuster.co.in/books/The-House-of-the-Scorpion/Nancy-Farmer/The-House-of-the-Scorpion/9780689852237

**Current corrected derivative:** `Global_Kids_Books_Complete_Guide_editorially-corrected_FINAL.pdf` — 30 pages, SHA-256 `c8ea604b570d7413f5ab8854f2d30dac8337c60443061e8f71735fbc2fa2fb6f`.

**Disposition:** the bounded first-pass deliverable is complete. The comprehensive review remains open for source and evidence reasons listed below.


## 6. One record held pending bibliographic verification

The 15–17 section contains The Diary of a Young Bride, for which no traceable author/editor, publisher, ISBN or edition has been verified. Targeted exact-title searches did not surface a reliable publisher or catalogue record matching that title and attribution. This does **not** prove that no such work exists; it means the entry is not currently traceable enough to recommend.

In v4, the entry is visibly marked **HOLD**; the author/editor field is replaced with “No verifiable author/editor”, and the core lesson cell tells readers not to recommend it until a traceable citation is supplied. Page 2 also discloses that one entry is held. The final derivative distinguishes 316 age-band recommendation entries from the one held record. The 316 recommendation entries represent 300 distinct title-author pairs because 16 pairs recur across age bands.

The final manifest marks entry GKB-312 as HELD and explicitly excludes it from the recommendation count.

This is a verification hold, not a claim that the title is fictitious. If an editor supplies the exact edition, author/editor, publisher and ISBN, the record can be restored or corrected.


## 7. Remaining source-access blockers — Cinema 900 and Asian Books

The repository contains `cinema_900 (1).pdf` (197,357 bytes) and `asian_books_curriculum.pdf` (125,870 bytes). No local Library copies were available in this work session. The connected repository interface exposes these as binary PDF content rather than readable page text, so a reliable page-by-page correction cannot be made from the current session. The public Actions workflow also explicitly avoids extracting source documents into public logs or downloadable artifacts. **No edits were made to either original PDF.**

For Cinema 900, related HTML collections were inspected as context: `cinematic-database (1).html` contains 1,124 rows and `cinematic_canon (1).html` contains 1,413 records, with 637 normalized-title matches between them. They are separate collections and are not a valid substitute for the Cinema 900 PDF's 300/900/835 reconciliation. No count has been inferred from them.

For Asian Books, the known findings remain 25 placeholder markers and 40 “Not Asian” statements. The correction also depends on the intended scope: strict Asian literature, or Asian literature with comparative world-reading entries. No classification or placeholder replacement has been made without the PDF and an explicit scope rule.

**Required to continue:** attach `cinema_900 (1).pdf` and `asian_books_curriculum.pdf` in the chat (or provide local copies through an accessible file source). This will allow source-page inspection without extracting private review material into public CI.


## 8. Age-band and excerpt corrections in v6

The 13–14 section now states that it includes adult novels and selected excerpts, not only YA books, and asks readers to check age guidance and content notes for each edition.

- **Jade City:** the author’s official page describes it as suitable for adult readers. The row is marked as not a 13–14 recommendation; it has not been silently moved to another band. Source: https://www.fondalee.com/books/jade-city/
- **A Long Way Gone:** Common Sense Media lists publisher-recommended ages 14–18. The row now says to use it for age 14+ with context. This is a third-party age guide, not a publisher age label. Source: https://www.commonsensemedia.org/book-reviews/a-long-way-gone-memoirs-of-a-boy-soldier
- **Half of a Yellow Sun:** the row now makes clear that it is an adult novel and the guide is offering selected excerpts only. Author/publisher description: https://www.chimamanda.com/half-of-a-yellow-sun/
- **Americanah:** the label `Americanah (YA sections)` was changed to `Americanah (excerpts)`. The official author and publisher pages describe it as a novel; the guide did not identify a YA edition or provide the excerpt selection. The new wording avoids implying that a YA edition exists. Sources: https://www.chimamanda.com/americanah/ and https://www.penguinrandomhouse.com/books/878/americanah-by-chimamanda-ngozi-adichie/

These are warnings and description corrections, not a complete age-suitability audit. The manifest marks the affected entries and records the evidence status.

## 9. Final bounded first-pass closure — 10 December 2026

The final derivative supersedes v6 for this workstream.

### Final count model

- **317** catalogue rows total.
- **1** row (GKB-312, The Diary of a Young Bride) remains on HOLD and is excluded from recommendations.
- **316** age-band recommendation entries.
- **16** repeated title-author pairs (32 entries) are retained as cross-age revisit options.
- **300** distinct normalized title-author pairs among the recommendation entries.
- The eight age-band counts remain 39, 39, 46, 44, 39, 33, 31 and 46 catalogue rows. The 15–17 contents summary now clarifies **45 recommendations + 1 held record**.

### Final files supplied separately in the conversation

- Global_Kids_Books_Complete_Guide_editorially-corrected_FINAL.pdf — 30 pages; SHA-256 c8ea604b570d7413f5ab8854f2d30dac8337c60443061e8f71735fbc2fa2fb6f.
- GLOBAL-KIDS-BOOKS-ENTRY-MANIFEST_FINAL.csv — 317 rows, repeat-group policy and hold state recorded; SHA-256 094e041fe0ef202c84728aa7c5ca85524717fa457672b0194c9ca39b08e614dc.

The final PDF was text-validated and key amended pages were rendered and visually inspected. It retains 30 pages. The original repository upload remains unchanged. Neither final derivative is committed as a replacement for the original source.

### Closure boundary

**Complete today:** first-pass editorial corrections, count reconciliation, explicit hold treatment, repeated-pair policy, final PDF and final manifest.

**Still open:** source comparison with Global_Kids_Reading_Guide_FINAL (1).pdf; title-by-title bibliographic/origin and age/content verification; full URL, bibliography and rights review. Cinema 900 and Asian Books remain blocked until their source PDFs are supplied in readable form; Asian Books additionally needs a scope decision.

**Final status: GLOBAL KIDS BOOKS FIRST-PASS COMPLETE; FULL CATALOGUE AUDIT NOT CLAIMED COMPLETE.**