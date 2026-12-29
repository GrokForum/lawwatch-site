# RFC-006: LawWatch SA site, school case title

- **Date:** 29 Dec 2026
- **Environment:** DEV (branch `rfc/006-site-school-case-title`). The matching code-repository branch is `rfc/006-school-case-title` in `GrokForum/lawwatch-sa`.
- **Status:** PENDING REVIEW. Merging and publishing need two independent reviews and owner confirmation.
- **Pre-change commit:** `9fbde40d23bb4713a866cc79820c90f9e66f96ba` (`main`, RFC-005 site merge).

## Goal

Show the official title of High Court case 2026-015857, North West Division, with the school named as an institutional party.

## Privacy rule 4

Owner interpretation of privacy rule 4 (29 Dec 2026): an institutional litigant named in a published judgment may be named when no child is identified.

## Changes

1. The generated site is rebuilt from RFC-006 in `GrokForum/lawwatch-sa` and copied in with the publishing sync script, which keeps `.git`, `CNAME`, `LICENSE`, `DATA-LICENSE`, `LICENSE-DATA`, `COMMERCIAL.md`, `README.md`, `_config.yml` and `changes/`.
2. Court record `c2` and source register entry `swart-sheria` show "Swartruggens Gekombineerde Skool and Another v Head of Department for Education in the North West Province and Others", quoted from the opening caption of the judgment, as reproduced on the unpaginated SheriaHub page linked by `swart-sheria`. The caption names "Swartruggens Gekombineerde Skool" as first applicant and "THE HEAD OF DEPARTMENT FOR EDUCATION IN THE NORTH WEST PROVINCE" as first respondent. The notes about describing the school are removed.
3. The changed generated files are `courts/index.html`, `instruments/bela-act-2024/index.html`, `sources/index.html`, `data/instruments/bela-act-2024.json`, `data/sources.json` and `manifest.json` (file hashes).

INC-001 in `GrokForum/lawwatch-sa` (`changes/INCIDENTS.md`) is closed because RFC-005 is live and verified. The earlier `changes/RFC-003-pre-directory-tidy-up.md` remains a historical record.

## What stays

The learner count, every source link, all quotations, the ten privacy rules on `/privacy/`, `CNAME`, `robots.txt`, `_config.yml`, the licences, `noindex, nofollow`, the DRAFT banner and the footer. No child is named. Nothing is merged or published by this change.

## Success

Every generated file is byte-identical to a fresh build, and the site gate, including the public-wording check, passes.

## Rollback

Revert the RFC-006 commits. The pre-change commit is `9fbde40d23bb4713a866cc79820c90f9e66f96ba`. Git history is the rollback.
