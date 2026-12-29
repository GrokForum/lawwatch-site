# RFC-003: LawWatch SA pre-directory tidy-up

- **Date:** 28 Dec 2026
- **Environment:** DEV (branch `rfc/003-pre-directory-tidy-up`, draft pull request). The matching site-repository branch is `rfc/003-site-tidy-up` in `GrokForum/lawwatch-site`.
- **Status:** SUCCEEDED (merged; see close-out below).
- **Pre-change commit:** `8b52f0bffb25d991af69375053116b9ec143e381` (`main`, RFC-002 squash merge).
- **Request:** owner direction of 28 Dec 2026 to continue with the planned work, following the independent pre-directory inspection of 28 Dec 2026 (verdict NEEDS_TIDY_UP).

## Goal

Clear the tidy-up items found by the pre-directory inspection before LawWatch SA is listed on `watch.grokforum.site`.

## Changes

1. **Footer notice.** `pipeline/build_site.py`: the footer now reads "E&OE. Findings are subject to the source data. Our methodology is published on the Method page. Report errors to privacy@grokforum.site; confirmed errors will be retracted." (was "E&OE. Records are subject to the source data. Report errors to privacy@grokforum.site; confirmed errors will be corrected."), matching the footer wording shared by the watch sites (RFC-WD-006). E&OE is wrapped in `<abbr title="Errors and omissions excepted">`.
2. **Watch-network backlink and licence line.** The footer gains "Part of the Watch network — watch.grokforum.site" (linked to https://watch.grokforum.site/) and "Software: AGPL-3.0. Data and text: CC BY-SA 4.0."
3. **Site gate.** `pipeline/site_gate.py` fails if any HTML page, including `404.html`, lacks the standard notice, the Watch-network backlink or the licence line, or still says "confirmed errors will be corrected"; if a page lacks a meta description or a canonical link to its own address; if `404.html` is missing or does not link back to `/`; if `manifest.json` lacks `cadence_days` (or gives it as anything but `null` or a positive whole number), `site_id` "lawwatch" or `commercial_terms` "COMMERCIAL.md"; or if `llms.txt` lacks the "Data as of" line. Canonical links to this site's own pages are accepted as internal addresses.
4. **Manifest.** `manifest.json` gains `"cadence_days": null` (no refresh routine is scheduled yet; it becomes a positive whole number once a routine is live) and `"commercial_terms": "COMMERCIAL.md"`, and `site_id` changes from `lawwatch-sa` to `lawwatch`, the short-id pattern used by the directory catalogue.
5. **Custom 404 page.** The builder writes `404.html` with the same head (`noindex, nofollow`, CSP, meta description, canonical), DRAFT banner, navigation and footer as every other page, and a "Back to the home page" link to `/`. It is not added to `sitemap.xml` or the manifest `pages` list.
6. **Head metadata.** Every page gains a meta description and a canonical `<link>`.
7. **`llms.txt`.** Gains "Data as of: 2026-12-28" from the source register.
8. **Read-only CI.** `.github/workflows/ci.yml` runs on pull requests and pushes to `main`: data gate, site build, site gate and pytest. Actions are pinned to full commit SHAs, `permissions: contents: read`, checkout with `persist-credentials: false`, no secrets, no publish and no push.
9. **Publish sync keeps repository files.** New `pipeline/sync_site.py` copies a built site into the site repository checkout and never deletes or overwrites `.git`, `CNAME`, `LICENSE`, `DATA-LICENSE`, `COMMERCIAL.md`, `README.md`, `_config.yml` or `changes/`. It refuses a source that is not a built site and a destination that is not a git checkout. The earlier sync script outside the repository kept only `.git`, `CNAME`, `LICENSE`, `DATA-LICENSE` and `COMMERCIAL.md`, so it would have deleted `changes/`, `README.md` and `_config.yml` once they were added to the site repository; that script was updated with the same keep-list.
10. **Dead source link.** `data/sources.json` entry `ee-labour` (Department of Employment and Labour statement of 15 April 2025, cited by Employment Equity assurance a6 and linked on `/assurances/`, the Employment Equity instrument page and `/sources/`):
    - Before: URL `https://www.labour.gov.za/publication-of-the-two-sets-of-employment-equity-regulations-following-the-commencement-of-the-ee-amendment-act-no-4-of-2`, publisher "Department of Employment and Labour", kind primary, status ok, HTTP 200.
    - After: URL `https://www.polity.org.za/article/publication-of-the-two-sets-of-employment-equity-regulations-following-the-commencement-of-the-ee-amendment-act-no-4-of-2022-2025-04-16`, publisher "Polity (republishing the Department of Employment and Labour statement)", kind secondary, status ok, HTTP 200, checked 28 Dec 2026.
    - On 28 Dec 2026 the department address returned HTTP 404 "File Not Found" on most requests and HTTP 200 on others. The Polity page republishes the statement, marked "Issued by the Department of Labour", returned HTTP 200 on every request, and contains the quoted words of assurance a6 verbatim. The notes field records the original department address, so the source is not dropped. Source counts stay 138 reachable and 10 unavailable.
11. **Quotation.** `data/instruments/public-procurement-act-2024.json`, clause `pppfa-2-1`: "(a) A preference point system must be followed;" becomes "(a) A Preference point system must be followed;", matching Government Gazette No. 20854 of 3 February 2000, page image checked.
12. **Privacy rule 4, conservative reading (for owner confirmation).** The applicant school named in a published High Court case title is described instead of named in our display text. The verbatim source link is kept.
    - Court record c2 `parties`, before: "Swartruggens Gekombineerde Skool and Another v Head of Department for Education in North West Province and Others"
    - Court record c2 `parties`, after: "A school in Swartruggens and Another v Head of Department for Education in North West Province and Others"
    - Source register `swart-sheria` `name` (link text on `/sources/`), before: "Swartruggens Gekombineerde Skool and Another v Head of Department for Education in North West Province and Others, case 2026-015857"
    - Source register `swart-sheria` `name`, after: "A school in Swartruggens and Another v Head of Department for Education in North West Province and Others, case 2026-015857"
    - A note on each record says the case title is shown with the applicant school described rather than named. The owner can confirm or revert this.
13. **Records.** `STATUS.md` and `changes/RFC-002-baseline.md` now record the RFC-002 close-out (below). This record and a `STATUS.md` row are added.
14. **Tests.** `tests/test_site.py` adds checks for the footer notice, backlink and licence line on all 16 HTML files, the custom 404 page, meta description and canonical links, the manifest fields, the `llms.txt` date, negative cases for each new gate rule, the PPPFA capitalisation, the rule 4 display text, the replacement source, and the sync keep-list.

## RFC-002 close-out facts recorded

- Pull request #1, bound head `da6ef84d7ac102d2022f64c10bcc7f264ef3961c`.
- Base commit: `25c94bd4aad775cc819842ecea31a8dbed3698c5`.
- Two independent reviews passed on that head.
- Owner approval recorded: 28 Dec 2026, 15:37 SAST.
- Squash-merge commit on `main`: `8b52f0bffb25d991af69375053116b9ec143e381`, 28 Dec 2026, 15:38 SAST.
- Site publish: `GrokForum/lawwatch-site` `d010f15a732d7c7bb397cd6d932bcf26d51e2e7a`, 28 Dec 2026, 15:39 SAST, Pages build `52306884702`, HTTPS enforced, certificate through 2027-03-28.

## Site repository

`GrokForum/lawwatch-site` branch `rfc/003-site-tidy-up` receives the rebuilt output and adds `README.md`, `changes/` (this record) and `_config.yml`. `_config.yml` excludes `changes/` and `README.md` from the published site, following the CrimeWatch SA site repository, so `/changes/` stays 404 on the live site. `CNAME`, `robots.txt`, `LICENSE`, `DATA-LICENSE` and `COMMERCIAL.md` are unchanged. The data and text licence file in both LawWatch repositories is named `DATA-LICENSE` (CC BY-SA 4.0); it is kept under that name.

## What stays

The ten privacy rules on the privacy page, `noindex, nofollow` on every page, `robots.txt` `Disallow: /`, the DRAFT banner, the CSP, `changes/` in the repository, the licences, and every source link. Nothing is merged or published by this change.

## Success

`python pipeline/popia_gate.py data`, `python pipeline/build_site.py build/site`, `python pipeline/site_gate.py build/site` and `python -m pytest -q` pass; negative tests show the site gate fails when the footer notice, backlink, licence line, 404 page, head metadata, manifest fields or `llms.txt` date is broken; review_kit and gitleaks are clean.

## Close-out

- Pull request #2, bound head `9c3cf17304663f4db0f54353a37baddeeef7baeb`.
- Squash-merged to `main` as `ef1e9fe08c3a60dae9b618fe92172dfdc23717d0`, 28 Dec 2026, 23:27 SAST.
- Site repository `GrokForum/lawwatch-site` pull request #1, merged as `e7ab700bc953851485195653096019930bc6ad64`, 28 Dec 2026, 23:27 SAST.

## Rollback

Close the draft pull requests, or revert the merge commits. Git history is the rollback. No `.bkp` files.

## Seen, not touched

- Court record c3 ("Swartruggens school governing body contempt application against the North West education department") and the FEDSAS source title name the town of Swartruggens, not the school. Places at town level are allowed, so they are unchanged.
- The 39 `power_granted` summaries carry no `source_id` of their own; they summarise the paired clauses, which are sourced. Left for a later change.
- Branch protection on `main` is a repository setting, not a code change.
