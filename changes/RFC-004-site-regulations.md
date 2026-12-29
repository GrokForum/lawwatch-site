# RFC-004: LawWatch SA site, regulations page and register

- **Date:** 29 Dec 2026
- **Environment:** DEV (pull request #2). The matching code-repository change is pull request #3 in `GrokForum/lawwatch-sa`.
- **Status:** SUCCEEDED (merged; see close-out below).
- **Pre-change commit:** `e7ab700bc953851485195653096019930bc6ad64` (`main`, RFC-003 site tidy-up).
- **Request:** owner approval recorded on 29 Dec 2026 (02:12 SAST) to extend LawWatch SA with regulations and monitoring.

## Goal

Put the regulations page and register built in `GrokForum/lawwatch-sa` (RFC-004) into the site repository as a pull request, without publishing.

## Changes

1. The generated site is rebuilt from `GrokForum/lawwatch-sa` pull request #3 at `e779e8f7b727c482ed7e66372a06c526ccc2d62b` and copied in with `pipeline/sync_site.py`, which keeps `.git`, `CNAME`, `LICENSE`, `DATA-LICENSE`, `COMMERCIAL.md`, `README.md`, `_config.yml` and `changes/`.
2. New page `regulations/index.html` (`/regulations/`): 5 regulations and draft regulations with 27 quoted provisions, linked to the recorded Acts, and 1 Constitutional Court record (CCT 86/26). Every page's navigation gains "Regulations".
3. New regulations register `data/regulations.json` (renamed by RFC-005).
4. `data/sources.json` gains 6 reachable primary sources; the home page and sources page now count 144 reachable sources (was 138).
5. `sitemap.xml`, `llms.txt` and `manifest.json` list the new page and dataset.
6. `README.md` names the build source. `changes/RFC-004-site-regulations.md` is added.

## Corrections (29 Dec 2026)

Rebuilt from the forward-only fix round in `GrokForum/lawwatch-sa`: the CCT 86/26 outcome wording is clarified from the Minister's statement, and GN 6912 (Government Gazette No. 53810) is registered and linked from the capacity draft's note. Reachable sources become 145.

## What stays

`CNAME`, `robots.txt` (`Disallow: /`), `_config.yml` (keeps `changes/` and `README.md` off the published site), the licences, `changes/RFC-003-pre-directory-tidy-up.md`, `noindex, nofollow` and the DRAFT banner on every page, the "retracted" footer, the privacy notice and the Rule 4 display text. Nothing is merged or published by this change.

## Success

Every generated file is byte-identical to a fresh build from the named code commit, and the site gate passes on that build. review_kit and gitleaks are clean.

## Close-out

- Pull request #2, bound head `0dd87116e12a515f504fbb251bf91eb63bc30c12`.
- Merged to `main` as `550df7d73d94ee63def7cead97b0d79e0d922d21`, 29 Dec 2026, 03:55 SAST.

## Rollback

Close the draft pull request, or revert the merge commit. Git history is the rollback. No `.bkp` files.
