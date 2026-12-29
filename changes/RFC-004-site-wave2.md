# RFC-004: LawWatch SA site, Wave 2 first slice

- **Date:** 29 Dec 2026
- **Environment:** DEV (branch `rfc/004-site-wave2`, draft pull request). The matching code-repository branch is `rfc/004-wave2-regulations` in `GrokForum/lawwatch-sa`.
- **Status:** DRAFT, pending review. Merging and publishing need review and a separate owner GO.
- **Pre-change commit:** `e7ab700bc953851485195653096019930bc6ad64` (`main`, RFC-003 site tidy-up).
- **Request:** owner build GO of 29 Dec 2026 (02:12 SAST) for Wave 2 of LawWatch SA.

## Goal

Put the Wave 2 first slice built in `GrokForum/lawwatch-sa` (RFC-004) into the site repository as a draft pull request, without publishing.

## Changes

1. The generated site is rebuilt from `GrokForum/lawwatch-sa` branch `rfc/004-wave2-regulations` at `e779e8f7b727c482ed7e66372a06c526ccc2d62b` and copied in with `pipeline/sync_site.py`, which keeps `.git`, `CNAME`, `LICENSE`, `DATA-LICENSE`, `COMMERCIAL.md`, `README.md`, `_config.yml` and `changes/`.
2. New page `regulations/index.html` (`/regulations/`): 5 regulations and draft regulations with 27 quoted provisions, linked to the recorded Acts, and 1 Constitutional Court record (CCT 86/26). Every page's navigation gains "Regulations".
3. New `data/wave2.json`, the Wave 2 register.
4. `data/sources.json` gains 6 reachable primary sources; the home page and sources page now count 144 reachable sources (was 138).
5. `sitemap.xml`, `llms.txt` and `manifest.json` list the new page and dataset.
6. `README.md` names the build source. `changes/RFC-004-site-wave2.md` is added.

## Fix round after review (29 Dec 2026)

Rebuilt from the forward-only fix round in `GrokForum/lawwatch-sa`: the CCT 86/26 outcome wording is clarified from the Minister's statement, and GN 6912 (Government Gazette No. 53810) is registered and linked from the capacity draft's note. Reachable sources become 145.

## What stays

`CNAME`, `robots.txt` (`Disallow: /`), `_config.yml` (keeps `changes/` and `README.md` off the published site), the licences, `changes/RFC-003-pre-directory-tidy-up.md`, `noindex, nofollow` and the DRAFT banner on every page, the "retracted" footer, the privacy notice and the Rule 4 display text. Nothing is merged or published by this change.

## Success

Every generated file is byte-identical to a fresh build from the named code commit, and the site gate passes on that build. review_kit and gitleaks are clean.

## Rollback

Close the draft pull request, or revert the merge commit. Git history is the rollback. No `.bkp` files.
