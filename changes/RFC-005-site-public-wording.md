# RFC-005: LawWatch SA site, public wording

- **Date:** 29 Dec 2026
- **Environment:** DEV (pull request). The matching code-repository change is the RFC-005 pull request in `GrokForum/lawwatch-sa`.
- **Status:** SUCCEEDED (merged and published; see close-out below).
- **Pre-change commit:** `550df7d73d94ee63def7cead97b0d79e0d922d21` (`main`, RFC-004 site merge).
- **Incident:** INC-001 in `GrokForum/lawwatch-sa` (`changes/INCIDENTS.md`): internal build-stage wording published on `/regulations/`, reported by the site owner on 29 Dec 2026 at 11:38 SAST.

## Goal

Remove internal build and process wording from the published site and from this repository's README and change records.

## Changes

1. The generated site is rebuilt from the RFC-005 change in `GrokForum/lawwatch-sa` and copied in with `pipeline/sync_site.py`, which keeps `.git`, `CNAME`, `LICENSE`, `DATA-LICENSE`, `COMMERCIAL.md`, `README.md`, `_config.yml` and `changes/`.
2. `/regulations/`: the introduction, table caption, register link and two notes are rewritten in reader terms.
3. The regulations register is renamed to `data/regulations.json`; `llms.txt` and `manifest.json` list the new name, and the manifest SHA-256 is computed by the builder.
4. `README.md` names the build source in neutral terms and no longer describes the published version as unpublished.
5. Change records: `changes/RFC-003-pre-directory-tidy-up.md` matches the neutral record in the code repository; the RFC-004 site record is renamed to `changes/RFC-004-site-regulations.md`, rewritten in neutral terms and given its close-out.

## What stays

`CNAME`, `robots.txt` (`Disallow: /`), `_config.yml`, the licences, `noindex, nofollow` and the DRAFT banner on every page, the footer, the privacy notice and every source link. Nothing is merged or published by this change.

## Success

Every generated file is byte-identical to a fresh build from the named code commit, and the site gate, including the public-wording check, passes on that build.

## Close-out

- `GrokForum/lawwatch-sa`: squash-merged to `main` as `61bf7fc8cca6c03b5e68d7687709040dcb41dedd`, 29 Dec 2026, 12:23 SAST.
- `GrokForum/lawwatch-site`: squash-merged to `main` as `9fbde40d23bb4713a866cc79820c90f9e66f96ba`, 29 Dec 2026, 12:25 SAST.
- Published and verified live on 29 Dec 2026, 12:26–12:27 SAST; INC-001 is closed.

## Rollback

Close the pull request, or revert the merge commit. Git history is the rollback.
