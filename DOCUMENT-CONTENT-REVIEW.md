## Owner-confirmed completion scope — 29 November 2026

The following are **not** Reading Room completion gates: copyright/ownership investigation; real-device screen-reader validation; TradingView compilation/backtesting. Do not report these as blockers or ask the owner to complete them. Preserve original uploads. In-scope work remains page layout and responsive review, browser interactions, theme/font/text scaling, keyboard focus and reduced-motion behavior, accessible labels/iframe titles, generated-site integrity, and source-content accuracy/count/layout/editorial corrections. Automated checks do not replace those in-scope reviews.

---

## Latest content-review checkpoint — 28 November 2026, 05:00 IST

No source-document editorial finding was closed by workflow #379. The run validates the site build and browser behavior, not the truth, rights, attribution or completeness of source-derived catalogue content.

- The 49 original source artifacts remain excluded from the generated Pages site because ownership/licence evidence is absent; they remain publicly accessible in the repository. This is a republication permission block, not private storage.
- Asian Books still requires an owner scope decision for its comparative Asian/world framing, 25 placeholder markers and 40 “Not Asian” statements.
- Cinema 900 still has unresolved 300/900/835 cover/body/combined-library counts without an authoritative deduplication rule.
- Global Kids Books still has 317 entries versus the 600+ claim, approximately 55% overlap with the FINAL guide, and uncited developmental claims.
- Other catalogue-count, URL/licence, bibliography, quotation, attribution, author/edition metadata, age-suitability and rating-provenance findings remain open pending source-level evidence or editorial/rights decisions.
- Historical public artifacts 15105410621 and 15104820560 remain downloadable and continue to expose a publishing-review inventory and a corrected source-derived PDF, respectively. They require owner deletion or verified expiry.
- Pine static validation passed in workflow #379. TradingView compilation/backtesting and venue-specific fee/spread/slippage/funding calibration remain external dependencies, not Reading Room website deployment gates.

The #379 Pages preview contains 68 HTML files and no PDF, DOCX, Pine source or internal publishing-review inventory. That proves source exclusion from the generated site only; it does not close the content findings or remove the original public repository copies.

**Content status: IN PROGRESS.** Do not mark any source-content finding resolved based on a successful build or artifact-exclusion check.

---

## Latest content-review checkpoint — 28 November 2026, 03:23 IST (Asia/Kolkata)

- Workflow #376 and its Pages/browser artifacts were inspected. The Pages preview has 68 HTML files and no PDF, DOCX, Pine source or `PUBLISHING-REVIEW.md`. This confirms source exclusion from the generated site, not publication rights or repository privacy.
- No source-document content finding was closed during this run. The 49 original source artifacts remain in the public repository and excluded from Pages because ownership/licence evidence is absent. The old public browser-QA artifact 15105410621 still exposes `PUBLISHING-REVIEW.md` with 50 withheld filenames/reasons; artifact 15104820560 still contains a corrected source-derived PDF. Both remain downloadable until their reported 10 December expiries unless the owner deletes them.
- Existing high-priority findings remain: Asian Books has 25 placeholder markers and 40 “Not Asian” statements and needs an owner scope decision; Cinema 900 cover/body/library counts remain 300/900/835 without a canonical deduplication rule; Global Kids Books layout is corrected, but the eight age-band counts total 317 rather than 600+, overlap with the FINAL guide is roughly 55%, and developmental claims remain uncited.
- Other source-level findings remain open: catalogue-count discrepancies, missing/unverified resource URLs and licence claims, bibliographies, quotations, attribution, author/edition metadata, age suitability, mature-content handling and ratings source URLs/as-of dates. These require record-level source evidence and/or editorial/rights decisions; no unsupported correction has been invented.
- Pine Script static checks pass, but TradingView compilation/backtesting, Bar Magnifier/order sequencing and venue-specific fee/spread/slippage/funding calibration remain external dependencies. They are not a Reading Room site-deployment gate.
- The Manga & Comics Archive dark-sidebar CSS/QA changes do not alter source-document content. The current PR code head still needs exact-head workflow validation.

**Content status: IN PROGRESS.** Keep source documents excluded from Pages until rights and editorial checks are complete. Do not mark any content finding resolved based solely on a successful build or a source-exclusion check.

---

## Latest verified checkpoint — 28 November 2026, 02:53 IST (Asia/Kolkata)

- PR [#28](https://github.com/piyushimself/files/pull/28) remains open and unmerged on `remediation/stop-public-source-review-artifacts-2026-11-26`. The code head validated immediately before this documentation-only refresh was [`c2a9c2899a89a383af743ceec4dee412868e3970`](https://github.com/piyushimself/files/commit/c2a9c2899a89a383af743ceec4dee412868e3970); it was 38 commits ahead of `main` and zero behind. No submitted PR reviews, inline review threads or PR conversation comments exist.
- Exact-head PR workflow [#375 / run 46059831548](https://github.com/piyushimself/files/actions/runs/46059831548) completed successfully for that exact SHA. The build job passed; the deploy job was correctly skipped for a `pull_request` event. This is PR-preview validation, not production deployment.
- I inspected the complete build-job log (71,943 characters) and its step summaries. It contains no `tools/document_review_extract.py` execution, no `PUBLISHING-REVIEW.md`, and no source-review/source-PDF upload. OCR-engine installation remains, and `validate_source_pdf_corrections.py` passed; the workflow uploads only browser-QA evidence and the Pages preview.
- Browser-QA artifact [15228931657](https://github.com/piyushimself/files/actions/runs/46059831548) was downloaded and inspected: 528 ZIP entries, including 525 screenshots. Its report records 34 desktop pages, 68 mobile checks, 96 iframe loads, 20 search controls, 14 select controls, 15 filter controls, 3 tabs, 4 shell controls, 7 direct mature-app gates, 21 mature iframe-sync checks, 33 theme-sync checks, 32 font-sync checks, 32 scale-sync checks, 63 filter disclosures, 34 mobile reader-shell pages, 204 mobile reader-shell controls and 34 reader navigation menus. It reports zero automated issues and zero preliminary accessibility findings. These results are not WCAG conformance or assistive-technology certification.
- The #375 artifact contains dark-desktop screenshots but no dark-mobile screenshots. Visual inspection covered the homepage mobile screenshot, 300 Animated Films mobile middle rows (ranks 7–16), Manga & Comics Archive dark desktop and Manga & Comics Master dark desktop. The homepage is readable and ranks 7–16 remain aligned. Some archive sidebar/filter labels and controls remain visually muted; measured contrast and dark-mobile acceptance are still open.
- Pages preview artifact [15229226135](https://github.com/piyushimself/files/actions/runs/46059831548) was downloaded and inspected: its tar contains 122 entries and 68 HTML files. It contains no PDF, DOCX or Pine source files, no `PUBLISHING-REVIEW.md` and no source-review inventory; `robots.txt` is the only `.txt` file.
- Main remains at `d146196bf3490ca4fff0a982dcd2ec6c669e0c0e`. Main workflow [#356 / run 45794785456](https://github.com/piyushimself/files/actions/runs/45794785456) remains the latest successful production Pages deployment; its build and deploy jobs both succeeded. However, main's current `.github/workflows/pages.yml` still runs source-document extraction and uploads temporary source-review material, while the PR branch removes those steps. The security correction is not yet deployed.
- Historical artifacts [15105410621](https://github.com/piyushimself/files/actions/runs/45794785456) and [15104820560](https://github.com/piyushimself/files/actions/runs/45794785456) remain unexpired and were downloaded again during this audit. Artifact 15105410621 contains `PUBLISHING-REVIEW.md` listing 50 withheld source filenames and review reasons; artifact 15104820560 contains a corrected source-derived Personal Reference PDF. Their scheduled expiries are 10 December 2026 at 15:26:13 IST and 15:16:04 IST respectively. The connected GitHub action interface exposes no artifact-deletion operation; owner-side deletion or verified expiry is still required. Earlier artifacts 15103848500 and 15104822142 return 404.
- All 11 manual acceptance checkboxes in `PAGE-AUDIT.md` remain unchecked. They cover exhaustive desktop/mobile review, interactions, themes/fonts/scaling, sticky controls, measured contrast, keyboard/screen-reader/reduced-motion behavior, complete PDF/DOCX/OCR review, source-to-output completeness, links/images/console/sitemap, catalogue reconciliation and title/H1 fallback. Automated zero-issue/zero-warning output does not close them.
- Editorial findings remain open: Asian Books scope/placeholders (25 placeholder markers and 40 “Not Asian” statements); Cinema 900's 300/900/835 count discrepancy; Global Kids Books' 317-versus-600+ count, roughly 55% overlap and uncited developmental claims; plus other catalogue counts, URLs, bibliographies, quotations, attribution, metadata, age suitability and rating provenance.
- The 49 original source artifacts remain excluded from Pages because publication-permission evidence is absent, but the originals remain accessible in this public repository. This is a permission limitation for republication, not private storage. Preserve originals and do not change repository visibility or rewrite history without an informed owner decision.
- Pine static validation passes. TradingView compilation/backtesting and venue-specific calibration remain external dependencies, not Reading Room website deployment gates. The live-site request could not be resolved from this runtime because DNS lookup failed; this does not establish a site outage. Production deployment is confirmed only through workflow #356.
- This checkpoint is being recorded in a documentation-only commit. It does not change the application or workflow code; the new documentation head must receive its own exact-head workflow before it is called validated. Main and original source files are unchanged.

**Status: IN PROGRESS — not a completion certificate.** Historical artifact exposure, manual/editorial acceptance, independent PR review, and production verification of the corrected workflow remain open.

### Current completion gates

1. Obtain owner deletion of artifacts 15105410621 and 15104820560, or verify direct download failure after their 10 December expiries.
2. Complete or individually evidence-disposition all 11 manual acceptance items, including measured contrast, dark-mobile evidence, keyboard/screen-reader/reduced-motion checks and exhaustive page review.
3. Correct or individually document evidence/permission blocks for every remaining editorial finding.
4. Resolve the publication-permission decision for the 49 original source artifacts without implying that public repository copies are private.
5. Obtain independent PR review; do not merge solely because CI passes.
6. After acceptance and merge, run a fresh main workflow; inspect complete logs and artifacts; verify production desktop/mobile behavior and confirm the deployed SHA.
7. Update the final status report on main against the actual production deployment.

---

## Latest verified checkpoint — 28 November 2026, 01:21 IST (Asia/Kolkata)

- PR [#28](https://github.com/piyushimself/files/pull/28) remains open and unmerged on `remediation/stop-public-source-review-artifacts-2026-11-26`. Exact current head at this checkpoint: [`f77e5de382e4db265bc88f3e0e8867340454a822`](https://github.com/piyushimself/files/commit/f77e5de382e4db265bc88f3e0e8867340454a822), 34 commits ahead of `main` and zero behind. No submitted reviews, inline review threads or PR conversation comments exist.
- Exact-head PR workflow [#373 / run 46051919004](https://github.com/piyushimself/files/actions/runs/46051919004) completed successfully for that exact SHA. The build job, generated-app validation, Pine static checks, corrected-source-PDF validation and Chromium desktop/mobile QA all passed. The deploy job was skipped correctly because this was a `pull_request` event; this is not production-deployment evidence.
- The complete build-job log (71,677 characters) was inspected. It contains no `tools/document_review_extract.py` execution, no `PUBLISHING-REVIEW.md` upload, and no source-review/source-PDF artifact upload. The workflow uploads only the browser-QA report/screenshots and generated Pages preview. OCR-engine installation and corrected-source-PDF validation remain, but no extracted source-review material is uploaded.
- Browser-QA artifact [15225730485](https://github.com/piyushimself/files/actions/runs/46051919004) was downloaded and inspected: 528 ZIP entries, including 525 screenshots. Its report records 34 catalog items, 32 apps, 34 wrappers, 34 desktop pages, 68 mobile pages, 96 iframe loads, 20 search controls, 14 select controls, 15 filter controls, 3 tabs, 4 shell controls, 7 direct mature-app gates, 21 mature iframe-sync checks, 33 theme-sync checks, 32 font-sync checks, 32 scale-sync checks, 63 filter disclosures, 34 mobile reader-shell pages, 204 mobile reader-shell controls and 34 reader navigation menus. It reports zero automated issues and zero preliminary accessibility warnings. These are automated checks, not WCAG conformance or assistive-technology certification.
- The #373 browser report contains 33 dark-desktop screenshots and no dark-mobile screenshots. Visual inspection covered the homepage desktop/mobile, 300 Animated Films mobile middle rows (ranks 7–16), Manga & Comics Archive dark desktop/mobile, and Manga & Comics Master dark desktop. The homepage is readable and ranks 7–16 remain aligned. Small dark-mode sidebar/filter labels still warrant measured contrast review; this is not a completed manual contrast test.
- Pages preview artifact [15226015198](https://github.com/piyushimself/files/actions/runs/46051919004) was downloaded and inspected: one ZIP entry containing a 122-entry Pages tar with 68 HTML files. It contains no PDF, DOCX or Pine source files; `robots.txt` is the only `.txt` file. No internal publishing-review inventory is present.
- Main remains at `d146196bf3490ca4fff0a982dcd2ec6c669e0c0e`. Main workflow [#356 / run 45794785456](https://github.com/piyushimself/files/actions/runs/45794785456) remains the latest successful production Pages deployment. Its build and deploy jobs succeeded, but its workflow still runs source-document extraction and uploads temporary source-review/corrected-PDF material. The PR branch removes those public artifact steps; it has not been merged.
- Historical artifacts [15105410621](https://github.com/piyushimself/files/actions/runs/45794785456) and [15104820560](https://github.com/piyushimself/files/actions/runs/45794785456) remain marked unexpired. The former contains `PUBLISHING-REVIEW.md` listing 50 withheld filenames/reasons and is scheduled to expire 10 December 2026 at 15:26:13 IST; the latter contains a corrected source-derived PDF and is scheduled to expire at 15:16:04 IST. The connected GitHub integration exposes no artifact-deletion action; owner deletion or verified expiry remains required. Earlier artifacts 15103848500 and 15104822142 return 404.
- 11 manual acceptance checkboxes remain unchecked in `PAGE-AUDIT.md`. They cover exhaustive desktop/mobile page review, interaction states, themes/fonts/scaling, sticky controls, measured contrast, keyboard/screen-reader/reduced-motion behavior, complete PDF/DOCX/OCR review, source-to-output completeness, links/images/console/sitemap, catalogue reconciliation and title/H1 fallback. Automated zero-issue/zero-warning output does not close these items.
- Editorial findings remain open: Asian Books scope/placeholders (25 placeholder markers and 40 “Not Asian” statements); Cinema 900's 300/900/835 count discrepancy; Global Kids Books' 317-versus-600+ count, roughly 55% overlap and uncited developmental claims; plus other catalogue counts, URLs, bibliographies, quotations, attribution, metadata, age suitability and rating provenance.
- The 49 original source artifacts remain excluded from Pages because publication-permission evidence is absent, but the originals remain accessible in this public repository. This is a documented permission limitation, not private storage. Preserve originals and do not change repository visibility or rewrite history without an informed owner decision.
- Pine static validation passes. TradingView compilation/backtesting and venue-specific calibration remain external dependencies and are not Reading Room website deployment gates.

**Status: IN PROGRESS — not a completion certificate.** Exact-head automated desktop/mobile regression and the current PR artifacts are now validated, but historical artifact exposure, manual/editorial acceptance, independent PR review, and production deployment verification remain open.

### Current completion gates

1. Obtain owner deletion of artifacts 15105410621 and 15104820560, or verify direct download failure after their 10 December expiries.
2. Complete or individually evidence-disposition all 11 manual acceptance items, including measured contrast, dark-mobile evidence, keyboard/screen-reader/reduced-motion checks and exhaustive page review.
3. Correct or individually document evidence/permission blocks for every remaining editorial finding.
4. Resolve the publication-permission decision for the 49 original source artifacts without implying that public repository copies are private.
5. Obtain independent PR review; keep PR #28 open until acceptance is complete.
6. After acceptance and merge, run a fresh main workflow; inspect complete logs and artifacts; verify production desktop/mobile behavior and confirm the deployed SHA.
7. Update the final status report on main against the actual production deployment.

---

## Latest verified checkpoint — 28 November 2026, 00:13 IST (Asia/Kolkata)

- Exact PR head [`f8df4ba2f07b8f9896856f41df8c0271371c5e20`](https://github.com/piyushimself/files/commit/f8df4ba2f07b8f9896856f41df8c0271371c5e20) passed workflow [#372](https://github.com/piyushimself/files/actions/runs/46045016330). Its build log contains no source-document extraction or legacy source-review/PDF artifact upload. The workflow did not perform OCR/content review, bibliography verification, quotation/attribution review, licence verification or full editorial reconciliation.
- Browser-QA artifact [15221928089](https://github.com/piyushimself/files/actions/runs/46045016330) reports 34 desktop pages, 68 mobile checks, 96 iframe loads, zero automated issues and zero preliminary accessibility warnings. These are automated site checks, not source-content acceptance.
- Pages preview artifact [15221698024](https://github.com/piyushimself/files/actions/runs/46045016330) contains 68 HTML files and no source PDFs, DOCX, Pine files or internal publishing-review inventory.
- The 49 original source artifacts remain excluded from Pages because publication-permission evidence is absent. They remain accessible in the public repository; this is a permission limitation, not private storage. Do not publish source-derived content or change repository visibility without evidence and an informed owner decision.
- Historical artifacts 15105410621 and 15104820560 remain downloadable/unexpired until 10 December; the first contains `PUBLISHING-REVIEW.md` listing 50 withheld filenames and reasons, and the second contains a corrected source-derived PDF. Artifacts 15103848500 and 15104822142 return 404.
- Editorial findings remain open: Asian Books scope/placeholders (25 placeholder markers and 40 “Not Asian” statements); Cinema 900's 300/900/835 count discrepancy; Global Kids Books' 317-versus-600+ count, roughly 55% overlap and uncited developmental claims; other catalogue-count conflicts; URL validity; bibliographies, quotations, attribution, author/edition metadata, age suitability and rating provenance. No finding in this list is closed by #372.
- Pine static validation is not TradingView compilation/backtesting; venue-specific compilation and calibration remain external dependencies and are not website deployment gates.

**Status: IN PROGRESS.** Do not mark source content cleared or the Reading Room complete based on a passing build.

---
---

## Latest verified checkpoint — 27 November 2026, 16:00 IST (Asia/Kolkata)

- Default branch `main` remains at [`d146196bf3490ca4fff0a982dcd2ec6c669e0c0e`](https://github.com/piyushimself/files/commit/d146196bf3490ca4fff0a982dcd2ec6c669e0c0e). Main workflow [#356](https://github.com/piyushimself/files/actions/runs/45794785456) is still the latest successful production Pages deployment for that exact SHA. PR #28 has not been merged and no post-merge production deployment exists.
- PR [#28](https://github.com/piyushimself/files/pull/28) remains open on `remediation/stop-public-source-review-artifacts-2026-11-26`, based on main. At the start of this checkpoint its head was [`ec8734401b39a10d6329a8b23dd30d6904d5fa56`](https://github.com/piyushimself/files/commit/ec8734401b39a10d6329a8b23dd30d6904d5fa56), 28 commits ahead and zero behind. It has no submitted reviews, inline review threads or conversation comments.
- Exact-head PR workflow [#370 / run 45970222950](https://github.com/piyushimself/files/actions/runs/45970222950) completed successfully for `ec8734401b39a10d6329a8b23dd30d6904d5fa56`. The build, generated-app validation, Pine static checks, corrected-source-PDF validation and Chromium desktop/mobile QA all passed. The deploy job was correctly skipped for a `pull_request` event.
- The complete #370 build-job log was inspected. It contains no `tools/document_review_extract.py` step, no source-review inventory/redaction/OCR output and no `PUBLISHING-REVIEW.md` upload. Tesseract/OCR-engine installation remains a build dependency but did not execute the removed extraction step.
- Browser-QA artifact [15184827869](https://github.com/piyushimself/files/actions/runs/45970222950) was downloaded and inspected: 528 files; 34 desktop pages; 68 mobile checks; 96 iframe loads; 20 search, 14 select and 15 filter controls; 3 tabs; 4 shell controls; 7 direct mature-app gates; 21 mature iframe-sync checks; 33 theme-sync; 32 font-sync; 32 scale-sync; 63 filter disclosures; 34 reader menus; and 204 mobile reader-shell controls. The report contains 525 screenshot entries, zero automated issues and zero preliminary accessibility findings. These automated results are not WCAG conformance or assistive-technology certification.
- Pages preview artifact [15185866420](https://github.com/piyushimself/files/actions/runs/45970222950) was downloaded and inspected: 122 tar entries, 68 HTML files, no PDF/DOCX/Pine files and only `robots.txt` as a text file. No source-review inventory or internal publishing report was present.
- Visual sampling of #370 screenshots confirmed a readable homepage mobile layout and 300 Animated Films mobile ranks 7–16 on one line. The Manga & Comics Archive dark-desktop screenshot still shows subdued sidebar/filter labels. The report contains 32 dark-desktop captures but no dark-mobile screenshots. This is a sample, not a full page-by-page manual acceptance pass; measured contrast remains open.
- Historical artifacts [15103848500] (source-review extraction) and [15104822142] (older Pages preview) now return GitHub API 404 on direct download attempts after their scheduled expiries. Treat them as no longer downloadable through GitHub Actions; the earlier 49-file source-review ZIP is no longer available through this integration.
- Two older artifacts remain publicly downloadable: browser-QA artifact [15105410621] still contains `PUBLISHING-REVIEW.md` listing 50 withheld filenames/reasons and expires 10 December 2026 at 15:26:13 IST; corrected source-derived PDF preview [15104820560] remains downloadable and expires 10 December 2026 at 15:16:04 IST. The connected GitHub integration has no artifact-deletion action. Owner deletion or verified automatic expiry is still required.
- All 11 manual acceptance items in `PAGE-AUDIT.md` remain unchecked. They cover complete desktop/mobile page review; interaction states; light/dark themes, fonts and scaling; sticky controls; measured contrast; keyboard, screen-reader and reduced-motion behavior; complete PDF/DOCX/OCR review; source-to-output completeness; links/images/console/sitemap; catalogue reconciliation; and missing-title/H1 fallback.
- Editorial findings remain open: Asian Books scope/placeholders (25 placeholder markers and 40 “Not Asian” statements); Cinema 900 cover/body 300-versus-900 and 835-item comparison; Global Kids Books 317-versus-600+, roughly 55% overlap and uncited developmental claims; other catalogue-count conflicts; URL validation; bibliographies, quotations, attribution, author/edition metadata, age suitability and rating provenance.
- All 49 original source artifacts remain excluded from Pages because publication-permission evidence is absent, but the public GitHub repository still exposes the originals. This is a documented rights/permission block, not evidence that the source copies are private. Preserve originals and do not change visibility or rewrite history without the owner's informed decision.
- Pine static checks pass. TradingView compilation/backtesting and venue-specific calibration remain external dependencies and are not Reading Room website deployment gates.
- **Status: IN PROGRESS — not a completion certificate.** Exact-head PR automation and new Pages/browser artifacts are validated, and two expired artifacts are no longer downloadable. The older publishing-review and corrected-PDF artifacts remain accessible; manual/editorial acceptance, PR review/merge and post-merge production verification remain outstanding.

### Content and publication disposition at this checkpoint

Workflow #370 validates the site build and automated browser regression only. It does not perform source-document extraction, OCR review, bibliography checking, quotation/attribution review, licence verification or a complete page-by-page content audit. No source-content finding is closed by this run.

Keep the following open until each has a source-backed correction or a concrete evidence/permission block: Asian Books scope/placeholders; Cinema 900 count mismatch; Global Kids Books count/overlap/developmental claims; other catalogue-count conflicts; resource URL validity and licences; bibliographies and quotations; attribution and author/edition metadata; age suitability; and rating source URLs/as-of dates.

The 49 original source artifacts remain excluded from Pages because publication-permission evidence is absent. That does not make copies in the public GitHub repository private. Preserve the originals; do not publish source-derived material until the owner supplies permission evidence or makes an informed repository-visibility decision.

The old extracted source-review artifact 15103848500 and old Pages preview 15104822142 now return 404 on download. The older browser-QA artifact 15105410621 still contains the internal `PUBLISHING-REVIEW.md` list of 50 withheld filenames/reasons, and corrected source-derived PDF preview 15104820560 remains downloadable. Both remain on the public-artifact exposure watch until deletion or verified expiry.

Pine static checks are not TradingView compilation/backtesting. Those venue-specific checks remain external dependencies and are not Reading Room website deployment gates.

---

# Source-document content review

## Latest verified checkpoint — 27 November 2026, 14:27 IST (Asia/Kolkata)

- Default branch `main` remains at [`d146196bf3490ca4fff0a982dcd2ec6c669e0c0e`](https://github.com/piyushimself/files/commit/d146196bf3490ca4fff0a982dcd2ec6c669e0c0e). Main workflow [#356](https://github.com/piyushimself/files/actions/runs/45794785456) remains the latest successful production build and GitHub Pages deployment for that exact SHA. No post-merge deployment of PR #28 exists.
- PR [#28](https://github.com/piyushimself/files/pull/28) remains open on `remediation/stop-public-source-review-artifacts-2026-11-26`, based on current main. Before this checkpoint it was at [`4f849f6a589f20c46d52e9c995f3382ed9199ef8`](https://github.com/piyushimself/files/commit/4f849f6a589f20c46d52e9c995f3382ed9199ef8), 27 commits ahead and zero behind. It has no submitted reviews, review threads or conversation comments. This checkpoint is being added as a new PR-branch documentation commit; that new head requires its own exact-head workflow before it can be called validated.
- Exact-head PR workflow [#369 / run 45953382752](https://github.com/piyushimself/files/actions/runs/45953382752) completed successfully for the pre-checkpoint head `4f849f6a589f20c46d52e9c995f3382ed9199ef8`. The build and Chromium desktop/mobile QA passed; deployment was correctly skipped for a `pull_request` event. All build, generated-app, Pine static, corrected-source-PDF and browser-QA steps succeeded.
- The complete #369 build-job log was inspected. It contains no `tools/document_review_extract.py` step, no source-review inventory/redaction/OCR output and no `PUBLISHING-REVIEW.md` upload. Tesseract/OCR-engine installation still occurs as a build dependency; that installation did not run the removed document-review extraction step. The workflow uploads only the browser-QA report/screenshots and generated Pages preview.
- Browser-QA artifact [15178166776](https://github.com/piyushimself/files/actions/runs/45953382752) was downloaded and inspected: 528 files; 34 desktop pages; 68 mobile checks; 96 iframe loads; 20 search, 14 select and 15 filter controls; 3 tabs; 4 shell controls; 7 direct mature-app gates; 21 mature iframe-sync checks; 33 theme-sync; 32 font-sync; 32 scale-sync; 63 filter disclosures; 34 reader menus; and 204 mobile reader-shell controls. It reports zero automated issues and zero preliminary accessibility findings. These are automated checks, not WCAG conformance or assistive-technology certification.
- Pages preview artifact [15177758557](https://github.com/piyushimself/files/actions/runs/45953382752) was downloaded and inspected: 122 tar entries, 83 regular files, 68 HTML files, zero PDF/DOCX/Pine files and one TXT file (`robots.txt`). No internal publishing report, source inventory or extracted source text is present.
- Visual inspection of #369 screenshots confirmed readable homepage desktop/mobile layouts and the 300 Animated Films mobile middle rows; ranks 7–16 remain on one line. The Manga & Comics Archive dark-desktop screenshot still has subdued sidebar/filter labels on its dark panel. The #369 artifact has dark-desktop captures but no dark-mobile screenshot set. Measured contrast and dark-mode mobile acceptance remain open. Sampled screenshot review is not a full page-by-page manual pass.
- Existing main-run artifacts remain exposed at this checkpoint. GitHub artifact metadata still reports `expired: false` for source-review artifact [15103848500](https://github.com/piyushimself/files/actions/runs/45794785456), expiry 27 November 2026 09:46:13 UTC (15:16:13 IST), and old Pages artifact [15104822142], expiry 09:56:16 UTC (15:26:16 IST). The source-review ZIP was previously downloaded and inspected: it contains 49 extracted source-text files and all 49 manifest redaction maps are empty. Old browser-QA artifact [15105410621] still contains `PUBLISHING-REVIEW.md` and expires 10 December 2026 09:56:13 UTC; corrected source-derived PDF preview [15104820560] expires 10 December 2026 09:46:04 UTC. The GitHub integration exposes no artifact-deletion action. Re-check actual downloadability after expiry; an expiry timestamp alone is not proof of removal.
- All 11 manual acceptance items in `PAGE-AUDIT.md` remain unchecked. They cover complete desktop/mobile page review; interaction states; light/dark themes, fonts and scaling; sticky controls; measured contrast; keyboard, screen-reader and reduced-motion behavior; complete PDF/DOCX/OCR review; source-to-output completeness; links/images/console/sitemap; catalogue reconciliation; and missing-title/H1 fallback.
- Editorial findings remain open: Asian Books scope/placeholders (25 placeholder markers and 40 “Not Asian” statements); Cinema 900 cover/body 300-versus-900 and 835-item comparison; Global Kids Books 317-versus-600+, roughly 55% overlap and uncited developmental claims; other catalogue-count conflicts; URL validation; bibliographies, quotations, attribution, author/edition metadata, age suitability and rating provenance. Workflow #369 did not perform a new source-content review or close these findings.
- All 49 original source artifacts remain excluded from Pages because publication-permission evidence is absent, but the public GitHub repository still exposes the originals. This is a documented rights/permission block, not evidence that the source copies are private. Do not change repository visibility, delete originals or rewrite history without the owner's informed decision.
- Pine static checks pass. TradingView compilation/backtesting and venue-specific calibration remain external dependencies and are not Reading Room website deployment gates.
- **Status: IN PROGRESS — not a completion certificate.** Exact-head PR automation is validated for the prior head, but this documentation refresh still needs exact-head validation; historical artifacts have not yet expired/been verified unavailable; manual and editorial acceptance remain open; PR review/merge and post-merge production deployment/regression remain outstanding.

### Content and publication disposition at this checkpoint

Workflow #369 validates the site build and browser regression only. It does not perform source-document extraction, OCR review, bibliography checking, quotation/attribution review, licence verification or a complete page-by-page content audit. No source-content finding is closed by this run.

Keep the following open until each has a source-backed correction or a concrete evidence/permission block: Asian Books scope/placeholders; Cinema 900 count mismatch; Global Kids Books count/overlap/developmental claims; other catalogue-count conflicts; resource URL validity and licences; bibliographies and quotations; attribution and author/edition metadata; age suitability; and rating source URLs/as-of dates.

The 49 original source artifacts remain excluded from Pages because publication-permission evidence is absent. That does not make copies in the public GitHub repository private. Preserve the originals; do not publish source-derived material until the owner supplies permission evidence or makes an informed repository-visibility decision.

Pine static checks are not TradingView compilation/backtesting. Those venue-specific checks remain external dependencies and are not Reading Room website deployment gates.


## Latest verified checkpoint — 27 November 2026, 12:06 IST (Asia/Kolkata)

- Default branch `main` remains at [`d146196bf3490ca4fff0a982dcd2ec6c669e0c0e`](https://github.com/piyushimself/files/commit/d146196bf3490ca4fff0a982dcd2ec6c669e0c0e). Main workflow [#356](https://github.com/piyushimself/files/actions/runs/45794785456) remains the latest successful production build and Pages deployment for that exact SHA. No post-merge deployment of PR #28 exists.
- PR [#28](https://github.com/piyushimself/files/pull/28) remains open on `remediation/stop-public-source-review-artifacts-2026-11-26`, exact head [`7102b9dfe858175b0cc3a924e2e1be050d6d988a`](https://github.com/piyushimself/files/commit/7102b9dfe858175b0cc3a924e2e1be050d6d988a), 26 commits ahead of main and zero behind. It has no submitted reviews, inline review threads or conversation comments. No merge was performed.
- Exact-head PR workflow [#368](https://github.com/piyushimself/files/actions/runs/45941318571) completed successfully for `7102b9dfe858175b0cc3a924e2e1be050d6d988a`. The build job passed; the deploy job was correctly skipped for a pull-request event. Build, generated-app validation, Pine static checks, corrected-source-PDF validation and Chromium desktop/mobile QA passed.
- The complete #368 build log was inspected. It contains no `tools/document_review_extract.py` step, source-review inventory, per-file source-review output, redaction/OCR inventory or `PUBLISHING-REVIEW.md` upload. The remaining OCR-engine installation is part of the build environment and did not produce the old document-review extraction output.
- Browser QA artifact [15173471615](https://github.com/piyushimself/files/actions/runs/45941318571) was downloaded and inspected. It contains 528 files. Its report records 34 desktop pages, 68 mobile pages, 96 iframe loads, 20 search controls, 14 select controls, 15 filter controls, 3 tabs, 4 shell controls, 7 direct mature-app gates, 21 mature iframe-sync checks, 33 theme-sync, 32 font-sync, 32 scale-sync, 63 filter disclosures, 34 reader menus and 204 mobile reader-shell controls. It reports zero automated issues and zero preliminary accessibility warnings. These automated results are not WCAG conformance or assistive-technology certification.
- The #368 Pages preview [15173446808](https://github.com/piyushimself/files/actions/runs/45941318571) was downloaded and inspected: 122 tar entries, 83 regular files and 68 HTML files. No PDF, DOCX, Pine source or internal publishing report/source inventory is present. The only text file is `robots.txt`; `manifest.webmanifest` is expected site metadata.
- Visual inspection of #368 screenshots confirmed readable homepage desktop/mobile captures and the 300 Animated Films mobile middle rows, with ranks 7–16 remaining on one line. The 32 dark-desktop captures include the five previously targeted pages: Asian Cinema Curriculum, The Cinematic Canon, The Fiction of Living and Top 500 Adult Manga appear materially improved; Manga & Comics Archive still looks visually subdued in parts of its filter/sidebar area. The artifact contains dark-desktop captures but no dark-mobile screenshot set. Measured contrast and dark-mode mobile acceptance remain open.
- Existing public artifacts remain unresolved. At this checkpoint, source-review artifact [15103848500](https://github.com/piyushimself/files/actions/runs/45794785456) was still downloadable and expires 27 November 2026 at 09:46:13 UTC (15:16:13 IST). It was downloaded again: its manifest has 49 records, every `redactions` map is empty, and the ZIP contains 49 extracted source-text files plus its README, summary and manifest. It is not a verified sanitized copy. Old browser-QA artifact [15105410621] was also downloaded and still contains `PUBLISHING-REVIEW.md` listing 50 withheld filenames/reasons; it expires 10 December 2026 at 09:56:13 UTC. Source-derived corrected-PDF preview [15104820560] remains downloadable until 10 December 2026 at 09:46:04 UTC. Older Pages artifact [15104822142] remains downloadable until 27 November 2026 at 09:56:16 UTC (15:26:16 IST). The connected GitHub integration exposes no artifact-deletion action; owner deletion or verified automatic expiry is required.
- All 11 manual acceptance items in `PAGE-AUDIT.md` remain unchecked at this checkpoint (unchecked entries: 11; checked entries: 0). They cover full page-by-page desktop/mobile review, interactions, themes/fonts/scaling, sticky controls, measured contrast, keyboard/screen-reader/reduced-motion acceptance, complete PDF/DOCX/OCR inspection, source-to-output completeness, links/images/console/sitemap, catalogue reconciliation and title/H1 fallback behavior.
- Editorial findings remain open: Asian Books scope/placeholders (25 placeholder markers and 40 “Not Asian” statements); Cinema 900 cover/body 300-versus-900 and 835-item comparison; Global Kids Books 317-versus-600+, roughly 55% overlap and uncited developmental claims; other catalogue-count conflicts; URL validation; bibliographies, quotations, attribution, author/edition metadata, age suitability and rating provenance.
- All 49 original source artifacts remain withheld from Pages because publication-permission evidence is absent, but the repository is public and the originals remain accessible through GitHub. Do not change repository visibility, remove originals or rewrite history without the owner's informed decision. Pine static checks pass; TradingView compilation/backtesting and venue-specific calibration remain external dependencies and are not treated as Reading Room website deployment gates.
- **Status: IN PROGRESS — not a completion certificate.** The PR-preview regression is validated, but existing public artifact exposure, incomplete manual acceptance, unresolved editorial findings, missing PR review and missing post-merge production verification remain open.

### Content and publication disposition

No new source-document fact-check, bibliography review, quotation/attribution review, licence verification or full page-by-page OCR review was performed by workflow #368. Its corrected-source-PDF validator passed, but that is not equivalent to reviewing all source pages or clearing publication rights.

Keep these findings open until individually reconciled: Asian Books scope and placeholders; Cinema 900 count mismatch; Global Kids Books count/overlap/developmental claims; the other catalogue-count conflicts; resource URLs and licences; bibliographies and quotations; attribution and author/edition metadata; age suitability; and rating source URLs/as-of dates.

The 49 source artifacts remain excluded from Pages because permission evidence is absent. That is a publication restriction, not evidence that the repository copies are private: the public GitHub repository still exposes the originals. No originals were modified in this checkpoint.



## Superseded checkpoint — 27 November 2026, 10:07 IST (Asia/Kolkata)

- Default branch `main` remains at [`d146196bf3490ca4fff0a982dcd2ec6c669e0c0e`](https://github.com/piyushimself/files/commit/d146196bf3490ca4fff0a982dcd2ec6c669e0c0e). Main workflow [#356](https://github.com/piyushimself/files/actions/runs/45794785456) is still the latest production deployment; its build and Pages deploy succeeded for that exact main SHA.
- PR [#28](https://github.com/piyushimself/files/pull/28) remains open on `remediation/stop-public-source-review-artifacts-2026-11-26`, head [`14c750e25f047c066560741687149f60b19fb927`](https://github.com/piyushimself/files/commit/14c750e25f047c066560741687149f60b19fb927), 25 commits ahead of main and zero behind. It changes six files and has no submitted reviews or inline review threads.
- Exact-head PR workflow [#367](https://github.com/piyushimself/files/actions/runs/45939270985) completed successfully for `14c750e25f047c066560741687149f60b19fb927`. The build job passed; the deploy job was skipped correctly for a pull-request event. Build, generated-app validation, Pine static checks, corrected-source-PDF validation and Chromium browser QA all passed.
- The complete #367 build log was inspected. It contains no `document_review_extract.py` step, source-review inventory, per-file source-review output, redaction inventory, OCR inventory or `PUBLISHING-REVIEW.md` upload. The Pages artifact upload lists only the generated site.
- Browser QA artifact [15171859856](https://github.com/piyushimself/files/actions/runs/45939270985) was downloaded and inspected. It contains 528 files. Its report records 34 desktop pages, 68 mobile checks, 96 iframe loads, 20 search controls, 14 select controls, 15 filter controls, 3 tabs, 4 shell controls, 7 direct mature-app gates, 21 mature iframe-sync checks, 33 theme-sync checks, 32 font-sync checks, 32 text-scale checks, 63 filter disclosures, 34 reader menus and 204 mobile reader-shell controls. It reports zero automated issues and zero preliminary accessibility warnings. These are automated checks, not WCAG or assistive-technology certification.
- Targeted #367 dark-desktop screenshots were visually inspected for Asian Cinema Curriculum, The Cinematic Canon, The Fiction of Living, Manga & Comics Archive and Top 500 Adult Manga. Four appear materially improved in the captured view. Manga & Comics Archive still has subdued filter/sidebar labels on its dark brown panel; measured contrast is not yet established. Dark-mode mobile visual acceptance and measured contrast remain open.
- Pages preview artifact [15171864842](https://github.com/piyushimself/files/actions/runs/45939270985) was downloaded and inspected. Its tar contains 122 entries / 83 files, including 68 HTML files. It contains no PDF, DOCX or Pine source files; `robots.txt` is the only TXT file. No internal review report or source-document inventory is present. The preview expires 28 November 2026 at 04:28:52 UTC (09:58:52 IST); browser QA expires 11 December 2026 at 04:28:49 UTC (09:58:49 IST).
- Existing public artifact exposure remains open. Main source-review artifact [15103848500](https://github.com/piyushimself/files/actions/runs/45794785456) is still listed as unexpired at this checkpoint and expires 27 November 2026 at 09:46:13 UTC (15:16:13 IST). It contains 49 extracted source-text files with empty redaction maps; it is not a verified sanitized copy. Main browser QA artifact [15105410621] still contains generated `PUBLISHING-REVIEW.md` and expires 10 December 2026 at 09:56:13 UTC. Main corrected-source-PDF preview [15104820560] expires 10 December 2026 at 09:46:04 UTC. Main Pages artifact [15104822142] expires 27 November 2026 at 09:56:16 UTC (15:26:16 IST). The connected GitHub integration has no artifact-deletion action; owner deletion through GitHub Actions or verified automatic expiry is required.
- All 11 manual acceptance items in `PAGE-AUDIT.md` remain unchecked: page-by-page desktop/mobile review; all interaction states; light/dark themes, fonts and scaling; sticky controls; measured contrast; keyboard focus, reduced motion, accessible labels and iframe titles; complete PDF/DOCX/image-only-page/OCR inspection; source-to-output completeness; links/images/console/sitemap; catalogue reconciliation; and missing-title/H1 fallback review.
- Editorial findings remain open: Asian Books scope/placeholders and 25 placeholder markers / 40 “Not Asian” statements; Cinema 900 cover/body 300-versus-900 and 835-item library comparison; Global Kids Books 317-versus-600+, roughly 55% overlap and uncited developmental claims; other catalogue-count conflicts; URL validation; bibliographies, quotations, attribution, author/edition metadata, age suitability and rating provenance.
- All 49 original source artifacts remain withheld from Pages because publication-permission evidence is absent, but the repository itself is public and the originals remain accessible through GitHub. Do not change repository visibility, remove originals or rewrite history without the owner's informed decision. Pine static checks pass; TradingView compilation/backtesting and venue-specific calibration remain external validation dependencies and are not treated as a Reading Room website deployment gate.
- **Status: IN PROGRESS — not a completion certificate.** A passing PR workflow does not close the artifact, manual, editorial, rights or production acceptance gates. After those gates are dispositioned and PR #28 is reviewed/accepted, a fresh main workflow, production desktop/mobile regression and Pages deployment must be verified.


## Dark-mode visual regression findings — 27 November 2026, 09:46 IST

The #364 browser-QA ZIP was downloaded and inspected locally. Its report records 34 desktop pages, 68 mobile checks, 96 iframe loads, 204 mobile reader controls and zero automated issues. A contact-sheet sweep covered all 34 wrapper desktop screenshots and all 34 wrapper mobile screenshots, plus 32 app-content top screenshots and 31 middle / 31 bottom screenshots in both desktop and mobile layouts. No general mobile overflow or clipping pattern was visible in this screenshot sweep. This does not replace interaction testing, measured contrast, keyboard-only testing or screen-reader acceptance.

The dark-desktop screenshot sweep exposed five actionable contrast defects that the automated smoke report did not flag:

1. **Asian Cinema Curriculum:** the dark theme made the hero surface pale while the eyebrow and subtitle remained translucent white.
2. **The Cinematic Canon:** the dark theme made the hero surface pale while the title, subtitle and statistic labels remained white.
3. **The Fiction of Living:** the introduction band became pale while its paragraph remained pale.
4. **Manga & Comics Archive:** dark-mode card descriptions and metadata used fixed dark-brown text on dark surfaces; its paper/ink token mapping also left the sort strip and some text colors inconsistent.
5. **Top 500 Adult Manga:** the dark-mode hero became pale while its small metadata pills retained low-contrast light text.

A page-scoped dark-mode repair was added to `site/assets/unified-app.css`. It changes only the generated shared CSS; original uploaded HTML/PDF/DOCX/source documents were not modified. Exact-head workflow #367 passed after these CSS changes. Targeted dark-desktop screenshots reviewed on 27 November 2026 show material visual improvement on Asian Cinema Curriculum, The Cinematic Canon, The Fiction of Living and Top 500 Adult Manga. Manga & Comics Archive still has subdued filter/sidebar labels on its dark brown panel. Measured contrast and dark-mode mobile review remain open, so the five-page dark-mode acceptance is not closed.

The 11 manual acceptance items remain open. The screenshot sweep is supporting visual evidence only, not a substitute for measured contrast or assistive-technology testing.


## Superseded checkpoint — 27 November 2026, 09:40 IST (Asia/Kolkata)

- Default branch `main` remains at [`d146196bf3490ca4fff0a982dcd2ec6c669e0c0e`](https://github.com/piyushimself/files/commit/d146196bf3490ca4fff0a982dcd2ec6c669e0c0e). Main workflow [#356](https://github.com/piyushimself/files/actions/runs/45794785456) completed successfully for that exact SHA; the deploy job created the Pages deployment for `d146196...` and reported success. No newer main commit or production deployment is present.
- PR [#28](https://github.com/piyushimself/files/pull/28) remains open on `remediation/stop-public-source-review-artifacts-2026-11-26`, head [`3b5a65dd651163819b49e7961ce649bdb3e2fa7a`](https://github.com/piyushimself/files/commit/3b5a65dd651163819b49e7961ce649bdb3e2fa7a), based on current main. GitHub compare confirms 20 commits ahead and zero behind. No submitted reviews or inline review threads are recorded.
- Exact-head workflow [#364](https://github.com/piyushimself/files/actions/runs/45919155862) completed successfully for the exact PR head `3b5a65dd651163819b49e7961ce649bdb3e2fa7a` (event: `pull_request`). Build, generated-app validation, Pine static checks, corrected-source-PDF validation and Chromium desktop/mobile QA passed. The deploy job was skipped as expected for a PR event.
- The complete #364 build log contains no document-review extraction step, source-review inventory, source filenames, OCR counts, rights-marker categories or redaction-count output. The unsafe extraction step and associated uploads are absent from the current workflow.
- Browser QA artifact [15163856937](https://github.com/piyushimself/files/actions/runs/45919155862) was generated for #364. The report records 34 desktop pages, 68 mobile checks, 96 iframe loads, 204 mobile reader controls, zero automated issues and zero preliminary accessibility warnings. This is automated regression evidence, not exhaustive human review, WCAG conformance, keyboard-only or screen-reader certification.
- Pages preview artifact [15163807038](https://github.com/piyushimself/files/actions/runs/45919155862) was generated for #364. The inspected preview contains 122 archive entries / 68 HTML files and excludes source documents and internal review reports. The preview is not a production deployment.
- The four remediation documents and PR description were stale at the prior 06:17 checkpoint; this 09:40 checkpoint supersedes that repository/workflow snapshot. Historical sections below are retained for traceability.
- **Status: IN PROGRESS — not a completion certificate.** Passing exact-head CI and PR-preview regression does not close the manual, editorial, artifact-exposure or production acceptance gates below.


## Current audit and workflow-artifact note — 27 November 2026, 06:17 IST (Asia/Kolkata)

- Latest main remains `d146196bf3490ca4fff0a982dcd2ec6c669e0c0e`; main workflow #356 / run [45794785456](https://github.com/piyushimself/files/actions/runs/45794785456) passed build and Pages deployment for that exact SHA. The deploy log records Pages build version `d146196...` and reports success.
- PR [#28](https://github.com/piyushimself/files/pull/28) remains open at head `1e6fab3cd995bf61b6c5cbca1d3a235cb81257ce`. Exact-head workflow #359 / run [45882706873](https://github.com/piyushimself/files/actions/runs/45882706873) passed build and Chromium desktop/mobile QA; deployment was skipped as expected for a PR event. No submitted reviews, inline review threads or open repository issues exist.
- Browser QA artifact [15148637645](https://github.com/piyushimself/files/actions/runs/45882706873) contains 528 files and reports 34 desktop pages, 68 mobile checks, 96 iframe loads, 204 mobile reader controls, zero automated issues and zero preliminary accessibility findings. The report additionally records 20 search, 14 select, 15 filter, 3 tabs, 4 shell controls, 7 direct mature-app gates, 21 mature iframe-sync checks, 33 theme-sync, 32 font-sync, 32 text-scale, 63 filter disclosures and 34 reader menus.
- I downloaded the #359 browser artifact and inspected its report and screenshots. Homepage desktop/mobile and 300 Animated Films middle desktop/mobile captures are readable; ranks 10–16 remain on one line on mobile. This is sampled visual regression, not exhaustive manual accessibility or editorial acceptance.
- Pages preview [15147284705](https://github.com/piyushimself/files/actions/runs/45882706873) contains 122 archive entries / 68 HTML files; no source PDFs, DOCX, Pine, extracted source-text or internal reports are present. #359 uploaded only browser QA and Pages artifacts; corrected Personal Reference PDF validation ran ephemerally in the build job.
- **Latest workflow-log check:** the complete #359 build log has no `tools/document_review_extract.py` step, source-review inventory, source filenames, OCR counts, rights-marker categories or redaction-count output. The source extraction/log exposure is corrected for future workflow runs on this PR branch.
- Main source-review artifact [15103848500](https://github.com/piyushimself/files/actions/runs/45794785456) remains downloadable (`expired: false`) until **27 November 2026, 09:46:13 UTC (15:16:13 IST)**. It contains 49 extracted text files, a manifest, summary and README (5,457,766 characters / 915,683 words). All 49 manifest `redactions` maps are empty; it is not a verified sanitized copy.
- Main browser QA artifact [15105410621] includes generated `PUBLISHING-REVIEW.md` and expires 10 December 2026, 09:56:13 UTC. Main corrected-PDF preview [15104820560] expires 10 December 2026, 09:46:04 UTC. PR corrected-PDF preview [15132451495] expires 10 December 2026, 15:24:54 UTC. Earlier PR browser QA [15134060952] expires 10 December 2026, 15:32:58 UTC; its Pages preview [15134215945] expires 27 November 2026, 15:33:02 UTC. New #359 Pages preview [15147284705] expires 27 November 2026, 19:27:58 UTC; browser QA [15148637645] expires 10 December 2026, 19:27:55 UTC.
- The connected GitHub integration exposes no workflow-artifact deletion operation. Existing artifacts remain until their recorded expiry unless deleted by the repository owner through GitHub Actions. The current workflow prevents future recurrence but does not revoke old artifacts.
- `PUBLISHING-REVIEW.md` is not a tracked repository-root file; it was generated during the old main build and included in the old browser QA ZIP.
- All 49 source artifacts remain withheld from Pages. No publication permission evidence has been established, and the repository itself is public; exclusion from Pages does not make originals private. This is a republication/visibility blocker, not a disposition of unrelated editorial findings.
- Editorial findings remain open: Asian Books placeholder/scope issues; Cinema 900's 300/900/835 discrepancy; Global Kids Books' 317-versus-600+ count, overlap and developmental claims; other catalogue counts; URLs, bibliographies, quotations, attribution, metadata, age suitability and rating provenance.
- All 11 manual acceptance items remain unchecked/incomplete, including full page-by-page review, interactions, theme/font/scale, sticky headers, measured contrast, keyboard/screen reader/reduced motion, complete PDF/DOCX/OCR review, source-to-output completeness, links/console/sitemap, catalogue reconciliation and title/H1 fallback.
- Pine Script findings have static CI coverage, but TradingView compilation/backtesting and venue-specific cost calibration remain external acceptance dependencies.
- **Status: IN PROGRESS — not cleared for publication or completion.**



- 49 source files are present: 43 PDFs, 3 DOCX files, 1 TXT file and 2 Pine Script files.
- One exact duplicate PDF pair was identified, leaving **48 unique source documents**: 42 unique PDFs, 3 DOCX, 1 TXT and 2 Pine files.
- The 574-page combined-film PDF is a duplicate of its (1) copy; both remain withheld, and the unique content needs to be reviewed only once.
- Text extraction completed for all 49 source files with no extraction errors. OCR was used on three low-text pages. The extracted text was reviewed for structure, count consistency, sample content, sensitive themes, attribution and obvious editorial problems.
- This is a substantive editorial triage, not a line-by-line fact-check of every book, film, author, rating or URL. Visual inspection is still required for PDFs whose column/table layouts produce garbled text extraction.
- The extraction detected no common contact or credential patterns. That is not a complete privacy review.

## Rights decision

**All 49 source files remain withheld. No document is approved for publication.**

The text scan did not establish a publication licence or ownership for any of these files. Mentions of Creative Commons, public domain, authors, publishers or ISBNs inside a document are not proof that the document itself is licensed for republication. Absence of a copyright notice is also not permission.

Several files contain substantial third-party material: poems, film descriptions, book descriptions, curated lists, ratings, quotations, and aggregated collections. Obtain evidence of authorship/licence/permission before publishing them. For compilations, confirm rights for both the compilation and any reproduced descriptions or excerpts.

**Repository exposure:** withholding a file from GitHub Pages does not make it private. The originals remain accessible in this public GitHub repository. If rights are uncertain, move the originals to a private repository or private storage before treating them as safe.

## Per-file editorial review

| Source file | Content review and issues found | Decision |
|---|---|---|
| 1000_Creative_Educational_Cultural_Links.pdf | A large resource directory with descriptions and URLs. The 1,000 numbered entries are present with unique sequential numbers, and the contents section counts sum to 1,000; however, the cover says 30 categories while the contents enumerates 36 category headings. The document's “verified/safe” framing is not substantiated by a current link check. Links can be dead, redirected, changed or unsafe over time. | Withhold; reconcile the category count, validate all links and soften “verified” claims. |
| 1000_Google_Searches_Grand_Curiosity_Atlas.pdf | Curiosity/search prompts cover cultures and communities. Some wording frames groups as “pure,” “last,” secretive or frozen in time. Rephrase to avoid exoticising and essentialising living communities; add reliable sources for factual framing. | Withhold; cultural and factual edit required. |
| 1000_Greatest_Fictional_Books.pdf | The contents counts sum to 1,000 slots, but the cover says 26 traditions while the contents lists 36 sections. A title-line audit found only 857 unique titles (143 repeats), and the list includes memoir/non-fiction works despite “Fictional Books” in the title. Many repeated entries are explicitly marked “already listed.” | Withhold; correct scope, categories, duplicates and classification. |
| 1000_Inspirations.pdf | The contents claims 1,000, while the extracted numbered list contains 1,001 items and one section is labelled 201. Minor count inconsistency; some prompts touch on sensitive social issues. | Withhold; reconcile count and add suitable content notes. |
| 1000_Writing_Prompts.docx | The file contains 835 prompts, not 1,000+. The title/cover overstates the inventory. | Withhold; rename to the actual count or complete the missing prompts. |
| 100_essential_films.pdf | A 100-film list with adult/erotic material among the selections. Descriptions and selection claims need attribution and fact-checking. | Withhold; rights review and mature-content label required. |
| 2000_Inspirations (1).pdf | The title and “200 each” framing are inaccurate: the ten section counts add to 1,462, not 2,000. The sections have materially different counts. | Withhold; complete the missing content or retitle/recount accurately. |
| 200_Films_Like_Frida.pdf | A film recommendation list with short editorial descriptions. The numbered list contains 220 entries but only 218 unique title lines, despite the 200-film title. Selection rationale and factual details need source checks; no republication rights established. | Withhold; rights and fact-check required. |
| 200_prompts_emotion_wonder_v2.pdf | Reflective prompts include grief, trauma and emotionally intense themes. The material should distinguish journaling prompts from therapeutic advice and include content notes. | Withhold; add boundaries/content notes and review attribution. |
| 200_prompts_mind_detox_v2.pdf | Useful reflective structure, but “detox” can imply a mental-health intervention. Avoid suggesting that prompts treat or cure anxiety or other conditions; add a clear non-therapy note. | Withhold; revise health framing and establish rights. |
| 200_thinkers_quiet_mind_v2.pdf | Philosophical/psychological material is presented as a course for reducing anxiety and mental noise. Claims and thinker attributions need sources; do not imply clinical efficacy. | Withhold; source-check and reframe as reflective education, not treatment. |
| 300_Films_Filmography.pdf | A 300-film list. Only 298 numbered entry lines were extracted (numbering reaches 300), so two entries need reconciliation. Names/transliterations need proofreading; examples include damaged diacritics in filmmaker names. Some evaluative claims are unattributed. | Withhold; proofread names and source factual claims. |
| 500_Films_500_Music_Global_Guide.pdf | The 500-film/500-music structure is present. Quotes and descriptive claims need attribution; selection criteria and rights for descriptions are unclear. | Withhold; rights and attribution review. |
| 500_Manga_Movies.pdf | A manga-adaptation film list with mature titles/themes. Entry descriptions and title counts need a complete audit. | Withhold; rights review and mature-content label required. |
| 50_e_art_films.pdf | An explicitly erotic/art-cinema guide. Its distinction between erotic art cinema and pornography is an editorial claim, not a self-evident fact. | Withhold; 18+ label, fact-check and rights review. |
| ATH - Pine.txt | This file is now a deprecation notice for the former monthly indicator. The retired implementation had chart-timeframe-dependent monthly signals, an unreliable weekly exit stream, displayed but unenforced stop/target levels, and invalid account-level return/drawdown calculations. Its executable predecessor remains in Git history. | Keep deprecated and withheld; do not describe it as a tested strategy. Use the weekly replacement only after external TradingView validation. |
| ATH_Weekly_Confirmed_Strategy.pine | Replacement Strategy Tester strategy introduced in PR #15. It requires a weekly chart, reads only the previous confirmed monthly candle, evaluates exits on confirmed weekly bars, submits actual `strategy.entry`/`strategy.exit` orders, sizes from strategy equity, and caps open legs/deployed capital. Static source checks pass, but it has not been compiled or backtested in TradingView. | Withhold from performance/live-use claims until TradingView compilation, symbol-specific backtests, Bar Magnifier/order-sequencing review, quantity/point-value checks and broker-cost/fill calibration are completed. |
| A_Filmmakers_Reading_List.pdf | A curated reading list. Statements about which works are influential or widely cited need references; titles/authors and edition details need checking. | Withhold; source-check and rights review. |
| A_Life_Worth_Living_500_Suggestions.docx | A 500-item life/reading/art list. There are duplicate identity/name references (e.g. Meera Bai/Mirabai) and translation/attribution issues that need checking; some recommendations are subjective but written as definitive. | Withhold; deduplicate and verify translations/attributions. |
| Aag_Ki_Kavitayen.pdf | A 100-poem Hindi compilation containing poems attributed to modern and well-known poets. Full poems are likely protected literary works; no permission evidence was found. | **High rights risk — keep withheld unless explicit permission/licence is documented.** |
| All_Film_Collections_Combined_compressed (1).pdf | 574-page, approximately 211,000-word aggregate of multiple film collections and descriptions. It is an exact duplicate of the un-suffixed file. The compilation contains extensive third-party film/book descriptions and sensitive/adult material. | Withhold; review one copy only; rights clearance required for the entire compilation. |
| All_Film_Collections_Combined_compressed.pdf | Exact byte-for-byte duplicate of the (1) file. No separate content review is needed. | Withhold as duplicate; retain only one working copy if the owner later chooses. |
| Bold_Cinema_Collection.pdf | A 300+ film collection with erotic/explicit sections. Streaming/platform availability is time-sensitive and needs current verification. | Withhold; 18+ label, current availability checks and rights review. |
| Crypto_Trend_Rider_4H.pine | PR #14 added confirmed-bar gating, a ratcheting long stop, enforced stop logic, parent-leg partial accounting and configurable fee/slippage/funding estimates. PR #20 added spread estimates on entry, partial exit and final exit, capped partial allocation at 99%, corrected cost labels and added static assertions for all three cost paths. Exact-head workflow #272 passed. It remains an indicator simulation, not a Strategy Tester strategy; it has not been compiled/backtested in TradingView or calibrated to a specific venue. | Withhold from performance/live-use claims until TradingView compilation, symbol-specific backtests and venue-specific fill/cost calibration are complete. |
| Cybersecurity_Stories_For_Your_Teams.pdf | Corrected GDPR, NIS2 and DORA reporting timelines and removed the generic “72-hour” ransomware countdown. Pages 15 and 17 were visually inspected against the official references listed below. Incident classification and legal interpretation remain organisation-specific. | Withhold pending legal/security review and rights confirmation. |
| Cybersecurity_Storytelling_Movies.pdf | Movie-to-security mappings are illustrative, not technical controls. Cost and impact claims (e.g. BEC/phishing losses) lack citations. Add sources and label analogies clearly. | Withhold; fact-check and source claims. |
| Films_That_Open_New_Human_Domains.pdf | A 200-film thematic list with strongly interpretive descriptions. Separate subjective interpretation from verifiable facts and establish rights for descriptions. | Withhold; editorial/source review. |
| Free_Art_Resource_Library.docx | Resource directory contains at least one missing URL and time-sensitive audience/subscriber claims. Every link and access/licence statement needs checking. | Withhold; repair missing links and verify resource licences. |
| Global_Kids_Books_Complete_Guide.pdf | Substantial overlap with the “FINAL” reading guide (roughly 55% token-set similarity). Original 30-page A4 source had table overflow on pages 4–12 and 14–28. PR #23 is merged; exact-head workflow #347 and main workflow #348 validated a separate 29-page, 743.2 pt-wide output with 11 repaired number cells, zero horizontal overflow and zero remaining stacked-number pairs; original page 13 was verified blank and removed from the generated copy. The corrected PDF is created in a temporary directory and is not retained as a durable artifact. The eight age-band counts still total 317, not the cover’s “600+” claim; substantial overlap with the FINAL guide and uncited/overgeneralised developmental claims remain unresolved. | Layout defect corrected and CI-validated in a separate generated output; source remains withheld and unchanged. Still reconcile the 600+ count and FINAL version, verify age suitability/metadata, and source or soften developmental claims. |
| Global_Kids_Reading_Guide_FINAL (1).pdf | Near-duplicate of the complete guide, with overlapping age bands and recommendations. Choose one canonical version and merge only genuinely unique entries; verify age suitability and book metadata. | Withhold; consolidate and source-check. |
| Personal_Reference_Film_Books_Art.pdf | A 49-entry personal reference with adult/erotic cinema. The visible ZapfDingbats placeholder defect is corrected in a separate vector-preserving 20-page preview: 117 glyph spans replaced, zero ZapfDingbats spans remain, numeric rating/page values preserved, and rendered pages 3 and 14 visually inspected from workflow artifact [15104820560](https://github.com/piyushimself/files/actions/runs/45794785456). The original upload is unchanged. Rating source URLs, collection/as-of dates and mature-content labelling remain missing. | Generated glyph correction validated; original source remains withheld. Rating provenance, mature-content labelling and publication permissions remain open. |
| Reading_Course_Emotions_Wonder.pdf | A 40-book reflective course. Strong outcome promises are subjective and should be reframed as intentions, not guaranteed personal transformation. | Withhold; soften claims and verify bibliographic details. |
| Three_Year_Old_Reading_Guide (1).pdf | Removed the unsupported neural-pathway claim and replaced universal left-to-right reading advice with script/language-aware guidance. Page 15 badge/footer layout was corrected and visually inspected. Other developmental claims, age suitability, bibliography and consolidation with the near-duplicate guide remain open. | Withhold pending developmental/source review, consolidation and rights clearance. |
| World_Stories_3YearOld_Guide.pdf | Removed the shared unsupported neural-pathway claim and replaced universal left-to-right reading advice with script/language-aware guidance. Page 15 badge layout was corrected and visually inspected. Other developmental claims, table layout, age suitability and consolidation with the near-duplicate guide remain open. | Withhold pending developmental/source review, consolidation and rights clearance. |
| asian_books_curriculum.pdf | The 31-page, 6-arc × 50 curriculum contains at least 25 literal “Placeholder” markers across pages 3–16, 24 and 27, plus 40 “Not Asian” statements across pages 3–16 and 23–24. Several non-Asian entries are followed by same-rank replacement entries; other global works are explicitly retained as “irreplaceable”. The stated 300 therefore cannot be assumed to mean 300 distinct titles without reconciling repeated/reread entries and numbering. The scope is mixed: Asian literature plus deliberate global comparators. | **Not publication-ready — editorial decision required: either retitle/reframe as comparative Asian and world literature or enforce an Asian-only scope. Remove placeholder copy, reconcile numbering/repeats, verify bibliographic and cultural classifications, and obtain rights evidence. Do not automatically delete global comparators.** |
| asian_cinema_curriculum.pdf | A 200-film curriculum with interpretive commentary. Verify country/region classifications, titles, directors and cultural framing; add sources for factual claims. | Withhold; source and editorial review. |
| cinema_900 (1).pdf | Internal contradiction: the cover lists 100 films in each of three lists (300 total), while the contents and section introductions say 300 films per list (900 total). The contents' regional subtotals add to 300 for each list, supporting the 900 framing, but the cover is materially wrong. The extracted list sections also show numbering extending well beyond 100. The separate library-3 collection reports 835, likely a de-duplicated/overlap-adjusted count, but that relationship is not documented. | **Not publication-ready — correct cover and reconcile 900 raw entries against 835 library entries; state duplicate policy.** |
| complete_movie_encyclopedia.pdf | Replaced the stale 2025 “verified” streaming-availability claim with a historical-notes / not-current-availability disclaimer. Pages 2 and 55 were visually inspected. The 647-versus-649 count discrepancy with library-3 remains unresolved. | Withhold pending count reconciliation, source checks and rights review. |
| complete_movie_ratings.pdf | The cover and section labels now report 218 films: 98 Essential, 33 Erotic Art and 87 Anime. The cover and changed section pages were visually inspected. Rating-source URLs and as-of dates remain missing. | Withhold pending rating provenance, date and rights review. |
| complete_movie_ratings_647.pdf | Corrected the 647 ranked category entries / 629 distinct films distinction under the documented title-director-year rule, methodology, page 21 heading, page 36 unique-film statistics and footers. Parser validates ranks 1–647 and 18 repeat groups; pages 1, 2, 21, 36 and 39 were visually inspected and ranking pages 21–35 reviewed as a contact sheet. Rating-source URLs/as-of dates and full row-level fact-check remain missing. | Withhold pending rating provenance, date, full row review and rights clearance. |
| definitive_anime_encyclopedia.pdf | The known misattributed/misquoted Miyazaki line was removed and replaced with an original editorial tagline. The corrected quote page was visually inspected; other quotations and factual claims remain unverified. | Withhold pending quote, factual and rights review. |
| library-3.pdf | A 4,942-item personal film/art library. Its top-level category totals add to 4,942, but subcollection counts conflict with other files (900 vs 835; 647 vs 649). It aggregates overlapping collections and sensitive material. Its 900-slot world-cinema source is represented as 835 in the combined library, and the film encyclopedia appears as 649 there versus 647 in its standalone file. | Withhold; reconcile source-of-truth counts, duplicates and rights. |
| manga_recommendations.pdf | A short recommendation list includes mature romance/manhwa titles. Confirm age suitability and the rights to descriptions. | Withhold; mature-content label and rights review. |
| masters_of_art.pdf | A 25-artist guide with biographical and work descriptions. Verify dates, works, quotes and image/description rights. | Withhold; fact-check and rights review. |
| masters_of_e_art_cinema.pdf | The false claim that Jane Campion was the only woman to win the Palme d'Or was corrected to say she was the first woman to win, for *The Piano* (1993). Corrected page 10 was visually inspected. The 18+ notice, other biographical claims, attribution and rights still need review. | Withhold pending an 18+ notice, remaining fact/rights review. |
| meditation_on_death.pdf | A 100-work death/mortality curriculum. It makes a strong promise that the course will change the reader's remaining years; this is subjective and emotionally intense. Add content notes and remove guaranteed-outcome language. | Withhold; editorial/content-warning and rights review. |
| memento-mori-course.pdf | A 50-work mortality course. It includes emotionally intense material and needs content notes, careful framing and bibliographic verification. | Withhold; content-warning and rights review. |
| sensitive_cinema.pdf | The harmful “love that contains violence is still love” framing was replaced with a family-violence content note stating that violence is not proof of love. Corrected page 24 was visually inspected. The rest of the catalogue still needs content-warning and interpretive review. | Withhold pending full content-warning, factual and rights review. |
| ultimate_anime_guide.pdf | The known misattributed/misquoted Miyazaki line was removed and replaced with an original editorial tagline. The corrected quote page was visually inspected; other quotations and factual claims remain unverified. | Withhold pending quote, factual and rights review. |

## Pine Script review notes

The two `.pine` scripts and legacy `ATH - Pine.txt` were inspected statically; none was compiled or backtested in TradingView.

### ATH - Pine.txt

1. The monthly signal calculations depend on the chart timeframe, so the script must be on a monthly chart; this is not enforced.
2. A weekly exit requested from monthly logic cannot reliably process every weekly close inside the month. The current code can miss an intra-month weekly exit and uses the monthly close for reported P&L.
3. Stored stop-loss and target levels are used for sizing/display, but the code does not actually exit at those levels; the primary exit is the weekly-SMA condition.
4. totalReturnPct, CAGR and drawdown are not valid account-level metrics because per-leg percentage returns are compounded without position-size/capital weighting.
5. The script is an indicator with custom simulated trades, not a TradingView strategy backtest. Do not treat its metrics as a Strategy Tester result.

### Crypto_Trend_Rider_4H.pine

1. Entry, exit, partial and alert conditions are not consistently restricted to confirmed 4-hour bars; intrabar signals can repaint or alert before the bar closes.
2. The Chandelier candidate can move down as the rolling high/ATR changes; a long trailing stop should normally ratchet and never loosen.
3. The initial stop used for sizing is not the same as an enforced stop exit; exits are close-based and may not represent stop-order fills.
4. Partial exits count as separate trade events, so win rate, average R and holding-period statistics are not position-level metrics.
5. Fees, slippage, spread and crypto funding are not modelled. The indicator is not a strategy backtest.

## Required before any source document is published

1. Confirm authorship, licence or written permission for every source file and every substantial third-party description, poem, quote or excerpt.
2. Reconcile counts and duplicates across the film, manga and reading collections.
3. Correct the high-priority factual/editorial problems listed above.
4. Visually inspect the PDFs with table/column extraction problems and the rating glyph issue.
5. Verify all external URLs and time-sensitive streaming claims.
6. Keep all originals withheld until the above checks are complete.


### Official references for the cybersecurity reporting-timeline correction

- GDPR, Article 33: https://eur-lex.europa.eu/eli/reg/2016/679/oj#art_33
- NIS2, Article 23: https://eur-lex.europa.eu/eli/dir/2022/2555/oj#art_23
- DORA, Commission Delegated Regulation (EU) 2025/301, Article 5: https://eur-lex.europa.eu/eli/reg_del/2025/301/oj/eng#art_5


### Official TradingView references for the Pine findings

- Lower-timeframe request.security() returns one intrabar per chart bar; request.security_lower_tf() returns an array of available intrabars: https://www.tradingview.com/pine-script-docs/faq/other-data-and-timeframes/
- barstate.isconfirmed is true on the closing update of a realtime bar, but does not work inside a request.security() call: https://www.tradingview.com/pine-script-docs/concepts/bar-states/


## Pine remediation follow-up — 18 November 2026

### Crypto_Trend_Rider_4H.pine — proposed correction in PR #14

The source revision in [PR #14](https://github.com/piyushimself/files/pull/14) now:

- gates entries, add-ons, partial exits, full exits and alerts on confirmed 4-hour bars;
- ratchets the long Chandelier stop upward and evaluates the prior bar's stop against the current bar, avoiding same-bar look-ahead from a newly raised stop;
- enforces a shared stop using the ratcheted Chandelier and the initial stops of all open legs, with gap-down fills assumed at the bar open;
- uses a high-touch target fill assumption, with stop/EMA exits taking priority when both conditions occur in one bar;
- rolls partial realized P&L into the parent leg so reported trade counts, win rate, R multiple and holding duration are based on completed legs;
- adds configurable fee, slippage and funding-cost estimates; and
- labels drawdown as closed-leg drawdown rather than implying mark-to-market account drawdown.

A CI static-invariant check covers these source properties. PR #20 was rebuilt on current main and merged as `02141201fbe55ef4a1e1306ab91adc8a3f82f1d0`; exact-head workflow #272 passed. It adds per-side spread to entry, partial-exit and final-exit costs, caps partial allocation at 99%, and distinguishes per-side trading costs from 8-hour funding. This remains an indicator-based simulation, not a Strategy Tester strategy. TradingView compilation/backtesting, order sequencing and exchange-specific fee, spread, slippage and funding calibration remain external acceptance steps; do not present displayed results as validated strategy performance.

### ATH weekly replacement — code correction merged; external validation pending

PR #15 replaced the former indicator with `ATH_Weekly_Confirmed_Strategy.pine` and changed `ATH - Pine.txt` into a deprecation notice. The replacement requires a weekly chart, consumes the prior confirmed monthly candle, advances monthly state on the first weekly bar of a new month, and submits Strategy Tester entry/stop/limit orders. It delegates account-level P&L and drawdown to TradingView Strategy Tester rather than compounding per-leg percentages.

Repository CI checks static source invariants only. No TradingView compiler result, Strategy Tester report, symbol-specific historical backtest, Bar Magnifier sequencing review, or broker/exchange cost calibration is available. These are explicit external dependencies. The strategy must not be described as compiled, backtested, profitable, or live-ready until those tests are performed on the intended symbols and venue settings.

## Source-PDF correction pass — corrected files, not publication-cleared

A high-confidence correction pass has been applied to the following source PDFs. The modified pages listed below were visually inspected in rendered output. This is not a complete visual review of every page, a full fact-check of every record, or a rights clearance. **All source files remain withheld from GitHub Pages.**

| Source | Correction applied | Validation and remaining limitation |
|---|---|---|
| `masters_of_e_art_cinema.pdf` | Corrected the false claim that Jane Campion is the only woman to win the Palme d'Or; the text now says she was the first woman to win, for *The Piano* in 1993. | Corrected page 10 visually inspected. Other biographical/interpretive claims still need source checks. |
| `sensitive_cinema.pdf` | Replaced the harmful “love that contains violence is still love” framing with a family-violence content note stating that violence is not proof of love. | Corrected page 24 visually inspected. Full catalogue still needs content-warning and interpretation review. |
| `definitive_anime_encyclopedia.pdf`, `ultimate_anime_guide.pdf` | Removed the known misattributed/misquoted Miyazaki line and substituted original editorial taglines. | Corrected quote pages visually inspected. Other quotations remain unverified. |
| `complete_movie_ratings.pdf` | Corrected cover and section counts to 218 unique films: 98 Essential, 33 Erotic Art and 87 Anime. | Cover and changed section pages visually inspected. Rating provenance and as-of dates remain missing. |
| `complete_movie_ratings_647.pdf` | Corrected 647 “unique titles” to 647 ranked category entries / 629 distinct films under the documented title-director-year rule; corrected methodology, page 36 unique-film metrics, page footers and final tagline. | Pages 1, 2, 36 and 39 visually inspected. Parser validates all ranks 1–647 and identifies 18 repeat groups. Ratings source URLs/as-of dates remain unresolved. |
| `complete_movie_encyclopedia.pdf` | Replaced the stale 2025 “verified” streaming claim with a historical-notes / not-current-availability disclaimer. | Pages 2 and 55 visually inspected. Individual platform availability was not rechecked live; keep entries labelled historical. |
| `Cybersecurity_Stories_For_Your_Teams.pdf` | Corrected GDPR, NIS2 and DORA reporting timelines and removed the generic “72-hour” ransomware countdown. | Pages 15 and 17 visually inspected against the official references above. Incident classification and legal interpretation remain organisation-specific. |
| `Three_Year_Old_Reading_Guide (1).pdf`, `World_Stories_3YearOld_Guide.pdf` | Removed unsupported neural-pathway claims and replaced left-to-right reading advice with script/language-aware guidance. The first guide's headings no longer claim “10 minutes beats 1 hour” or a universal left-to-right habit. | Modified page 15 visually inspected after final typography pass; em-dash glyph issue was corrected to colons. Other developmental claims in both guides still need careful review. |

## Reproducible 647-row ratings audit

- `tools/manifest_movie_ratings_647.py` parses the 647 ranked table rows and validates the full rank sequence and required fields.
- `FILM-RATINGS-647-MANIFEST.csv` contains one row per ranked entry, canonical rank, duplicate group and repeat marker.
- `FILM-RATINGS-647-AUDIT.json` records 647 ranked entries, 629 unique films under the explicit title/director/year rule, 18 duplicate groups and recalculated unique-film statistics (IMDb mean 7.58, RT mean 88%, 26 IMDb 8.5+, 184 IMDb 8.0+, 53 unique 100% RT films; the appendix has 55 ranked rows).
- Parenthetical title suffixes are stripped only when they are a year, a recognized source category, a director-name suffix, or the known alternate-title label “Laputa”. Other parenthetical title text is preserved.
- This rule is reproducible but is not a global film-database identity resolver. Rating sources and as-of dates remain missing.

The corrections and audit are on branch `source-pdf-corrections-final` in PR #19 and remain subject to the limitations documented below. The source PDFs remain excluded from the public Pages site until rights/ownership evidence is established.


## Additional visual QA findings and correction — 19 November 2026

The first direct high-resolution review of the corrected-PDF artifact found layout defects on page 15 of both toddler guides. These have now been corrected in the source PDFs and re-rendered:

- `Three_Year_Old_Reading_Guide (1).pdf`: tip 10 is now centered on one line in its badge; the two unsupported footer glyphs after “Happy reading.” have been removed without leaving a cover-up rectangle.
- `World_Stories_3YearOld_Guide.pdf`: tip 10 is now centered on one line in its badge.

**Validation evidence:** correction workflow [run 44381955172](https://github.com/piyushimself/files/actions/runs/44381955172) completed successfully. Its `toddler-guide-pdf-layout-fixes` artifact (ID `14464436487`) contains fresh 1.5× page-15 renders of both PDFs. Both renders were inspected at full size; the two-digit badges are legible on one line and the first guide's closing panel has no missing-glyph squares or residual patch. The workflow reran the correction script against already-corrected PDFs without error.

The correction script's two page-2 whitespace-normalization expressions were also corrected from a literal backslash-s match to actual whitespace matching. This improves its repeat-run checks.

This closes only the newly discovered page-15 layout findings. Other developmental claims, bibliography/metadata, cultural scope, all remaining page layouts, rating provenance and rights clearance remain open as listed elsewhere in this review. All source PDFs remain withheld from GitHub Pages.


## Inventory reconciliation — 19 November 2026

The repository root contains 49 source artifacts for this review: 43 PDFs, 3 DOCX files, 1 legacy `.txt` file and 2 `.pine` scripts. The two combined-film PDFs are byte-identical, so the inventory represents 48 unique source documents after that one duplicate pair. `top500_manga.html` is a separate byte-identical HTML alias of `top500_adult_manga.html`; it is handled by the generated-site publishing review, not counted as a PDF/DOCX/TXT/Pine source document. The publishing report's 50 withheld items includes this duplicate HTML alias as well as the 49 source artifacts. No source is approved for publication.


### Asian-books curriculum follow-up — 19 November 2026

A fresh extraction of `asian_books_curriculum.pdf` confirmed the placeholder issue is broader than the single example previously recorded: 25 literal “Placeholder” markers and 40 “Not Asian” statements appear in the extracted text. These counts are text-marker counts, not counts of unique invalid books; several are paired replacement instructions and some describe intentionally retained comparative works. Pages with explicit placeholder markers are 3–16, 24 and 27. The content owner/editor must decide whether the intended scope is a comparative Asian/world curriculum or a strict Asian-literature curriculum before a safe rewrite can be made. Until that editorial intent is established, the PDF remains withheld and the issue is actionable but not safely auto-resolvable.


## Crypto Trend Rider cost-accounting follow-up — 19 November 2026

PR [#20](https://github.com/piyushimself/files/pull/20) was merged as `02141201fbe55ef4a1e1306ab91adc8a3f82f1d0` after exact-head workflow [#272](https://github.com/piyushimself/files/actions/runs/44434546875) passed. The source now applies the configurable per-side spread estimate to entry, partial-exit and final-exit notional, caps the partial target at 99% so a nonzero leg remains, and labels per-side trading costs separately from 8-hour funding. Static assertions cover each of the three spread-cost paths. Chromium QA recorded 34 desktop pages, 68 mobile page checks and zero automated issues.

This does not compile the Pine source in TradingView, convert the indicator into a Strategy Tester strategy, validate order sequencing, or calibrate fees/spread/slippage/funding to an exchange. The displayed trade simulation remains unvalidated performance data; external TradingView and venue-specific tests are still required.


## Latest correction and CI checkpoint — 19 November 2026

PR #19 was merged as `0699b3a10090ddb9c018ba37116078597d8b0ccd` after exact-head workflow [#299](https://github.com/piyushimself/files/actions/runs/44436114541) passed. Its corrected-source-PDF validator, build, generated-app checks, Pine static checks and Chromium suite passed. The browser report records 34 desktop pages, 68 mobile checks, 96 iframe loads and zero automated issues. The deploy job was skipped on the PR event.

The corrected-PDF artifact includes the 43-PDF review set. Selected changed pages from the ten corrected PDFs were rendered and visually inspected; this does not constitute page-by-page review of all 43 PDFs or all 3 DOCX files. All 49 source artifacts (48 unique documents after one exact duplicate PDF pair) remain withheld from Pages and are not rights-cleared.

Main workflow [#283](https://github.com/piyushimself/files/actions/runs/44435251703) completed successfully, including Pages deployment, for the preceding main commit `02141201fbe55ef4a1e1306ab91adc8a3f82f1d0`. It predates PR #19's merge; a fresh main run for `0699b3a10090ddb9c018ba37116078597d8b0ccd` is required to confirm deployment of these corrections.

The following remain unresolved: Asian-books scope decision; Cinema 900 and other collection-count reconciliation; resource URL/licence checks; bibliography, quotation and metadata attribution; rating-source URLs/as-of dates; remaining document page/layout/OCR and factual review; ownership/republication evidence; and TradingView/venue-specific Pine validation. See `REMEDIATION-STATUS.md` for the consolidated acceptance ledger.


## Main-branch deployment checkpoint — 19 November 2026

Main workflow [#305](https://github.com/piyushimself/files/actions/runs/44442583472) passed build, generated-app validation, Pine static checks, corrected-source-PDF validation, redacted extraction, Chromium QA and GitHub Pages deployment for main commit `0bbe318ae4341aa16393ff95d9dd24452bed46d7`. The browser report records 34 desktop pages, 68 mobile page checks, 96 iframe loads and zero automated issues. The latest browser and Pages artifacts were downloaded and inspected. The Pages artifact contains no PDF, DOCX or Pine source files; `robots.txt` is the only `.txt` file. This confirms source exclusion from the published artifact, not rights clearance or repository privacy.

The 49 source artifacts (48 unique source documents after the exact duplicate PDF pair) remain withheld. The per-file findings above remain open where stated. In particular, no permission evidence has been supplied; the Asian-books scope decision, Cinema 900 deduplication rule, collection-count reconciliations, resource/licence/attribution checks, rating provenance and remaining factual/layout review are not cleared by this deployment. The TradingView and venue-specific Pine tests remain external. The latest status ledger is `REMEDIATION-STATUS.md`.


## Global Kids Books table-layout correction — 22–23 November 2026

The original source PDF has 30 pages. A page-by-page drawing-bounds audit found table overflow on pages 4–12 and 14–28: x=-73.46 to x=668.74 points on A4 pages only 595.28 points wide. Original page 13 was verified genuinely blank.

PR [#23](https://github.com/piyushimself/files/pull/23) was merged. Its exact-head workflow [#347](https://github.com/piyushimself/files/actions/runs/45028369149) passed, and main workflow [#348](https://github.com/piyushimself/files/actions/runs/45028369149) passed the corrected-PDF validator for main SHA `386618942e54979ecf8cd389153f34e5ef4d3841`.

The separate generated output widens all pages to 743.2 points without scaling or rasterizing, repairs 11 vertically wrapped two-digit row numbers, and removes the genuinely blank original page 13. Validation reports 29 pages, 44,394 extracted characters (from 34,670), zero horizontal-overflow pages and zero remaining stacked-number pairs. The full 29-page contact sheet and full-size renders of all six affected pages were inspected.

The validator generates the corrected PDF in a temporary directory and deletes it after validation; no durable corrected-PDF artifact is retained. The original uploaded source remains unchanged and withheld from GitHub Pages.

**Editorial findings remain open:** the eight age-band counts total 317 rather than the cover's “600+” claim; the guide has roughly 55% token-set overlap with the FINAL guide; and the introduction contains uncited, overgeneralised developmental claims. Age suitability, bibliographic metadata and the canonical version also require review. Layout validation does not close these content findings or establish publication rights.

