English | [中文版](CHANGELOG.md)

# Changelog

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); newest first.
This file records **this fork's maintenance history** only (from 2026-09-04). The product
history of upstream [`addyosmani/agent-skills`](https://github.com/addyosmani/agent-skills)
lives in its own history and in the review ledger at
[`docs/UPSTREAM.md`](docs/UPSTREAM.md). Per-commit adopt/skip reasoning is recorded in
[`docs/DECISIONS.md`](docs/DECISIONS.md).

---

## [Unreleased] - 2026-12-25

### Sync and decisions

- Merged upstream `8c99fa3..702dac3` (158 commits, manifests 0.6.21): each skill ships the shared checklists it uses, the hook cache only contacts public `https` hosts, plus validator and example fixes. PR/issue watermarks advance to 933/932.

### Version

- Back to keeping only the latest tag and release: removed `0.6.9` and `0.6.15`, kept `0.6.17`. Reasoning in [`docs/DECISIONS.md`](docs/DECISIONS.md), 2026-12-25.

## [Unreleased] - 2026-11-21

### Sync and decisions

- Reviewed upstream `301b02b..8c99fa3` commit by commit (59 commits) and synced 66 product files: the new `accessibility-engineering` skill, `accessibility-auditor` persona and `/a11y` command (26 skills, 10 commands), spec evolution with delta specs, Documentation Drift, OWASP 2025 numbering, failing at startup without `SESSION_SECRET`, and checking for a clean checkout before review tests.
- Redid the upstream code-span slug fix in `scripts/validate-reference-links.js` on top of this fork's HTML-stripping fix, with a failing test first.
- All five plugin manifests follow upstream to 0.6.17; PR/issue watermarks advance to 810/808. Reasoning in [`docs/DECISIONS.md`](docs/DECISIONS.md), 2026-11-21.

## [Unreleased] - 2026-11-08

### Version

- Bumped all five plugin manifests from 0.6.9 to 0.6.15, matching the manifests on `upstream/main`. The product files were already synced; leaving the version number at 0.6.9 meant Claude Code, which caches plugins by version, never delivered them.
- Dropped the single tag/release policy: old tags and releases (including 0.6.9) are kept, and each version bump adds a new tag and release. Reasoning and evidence are in [`docs/DECISIONS.md`](docs/DECISIONS.md), 2026-11-08.

## [Unreleased] - 2026-11-05

### Maintenance

- Bump CodeQL Action to 4.39.3.

## [Unreleased] - 2026-11-02

### Synced and decided

- Reviewed all 21 commits in `eb07f19..7947664` individually and synchronized 30 product files, including filename-only staged-secret scans, React children typing, contrast thresholds, settled resize checks, and eval diagnostics; version remains 0.6.9. Also reviewed closed-unmerged PR #768 and did not adopt it.
- Retained `hooks/hooks.json` for compatibility and reversibility, recording duplicate-routing costs and reconsideration conditions; deletion requires separate maintainer authorization.
- Tested pytest 9.2.0 in the repo-local environment while retaining the 9.1 compatibility floor, with a release-specific deferral rationale. Added example regression tests and the staged-secret local gate; evidence is in [`docs/DECISIONS.md`](docs/DECISIONS.md).

## [Unreleased] - 2026-10-24

### Synced

- **Self-scan follows SkillSpector 2.12.0.** 2.12.0 refuses `--output` on Windows, so the gate now writes reports by stdout redirection (needs PowerShell 7.4+, which the gate checks). Fingerprints are carried over by hashing each finding with the old and new version and swapping matches in place, reasons kept; 7 stale entries removed. See [`docs/DECISIONS.md`](docs/DECISIONS.md).

- **Upstream batch synced through `aeac41d` (0.6.13; PR #718, issue #717).** The 112 commits touch 61 files; the only ones this fork owns are the 5 plugin manifests and the Traditional Chinese `README.md`. The other 55 (9 of them new upstream files) now match upstream; the manifests take upstream's content but, per the standing decision, stay at version 0.6.9 (the 0.6.12/0.6.13 release bumps are not adopted). `README.en.md` is rebuilt from upstream's current README; the Chinese `README.md` gains three translated passages: the plugin-command namespace (`/agent-skills:review`), that both `.cursor/` directories live in the user's project, and the `docs/other-hosts.md` pointer. On the PR axis, the 28 merged items came in with this sync, 14 closed-unmerged ones need nothing, and the rest wait for merge. The 8 new self-scan findings are all self-referential false positives from the new upstream text, each reviewed and recorded. See [`docs/DECISIONS.md`](docs/DECISIONS.md).

## [Unreleased] - 2026-09-17

### Synced

- **Self-scan follows SkillSpector `82bbe8b`.** The per-artifact time budget now uses upstream's `SKILLSPECTOR_MAX_STATIC_ANALYSIS_SECONDS_PER_ARTIFACT` (the old fork variable is ignored by the new build). The new finding identity rehashed 4 fingerprints; `floor-guard.md`, referenced by `constraint-driven-development`, hits a bounded-parser span limit, so its content was reviewed by hand and the two resulting AE1 findings are recorded with a specific reason. See [`docs/DECISIONS.md`](docs/DECISIONS.md).


- **Upstream batch review through `be4e44a` (PR #578, issue #572).** Adopted Restartable Session Boundaries in context-engineering, the adapter table (in the English README mirror), external artifact ownership for specs, no-migration setup for existing projects, avoiding double routing on native hosts, the stable browser skill name and the tutorial links; the docs now count 9 commands and list `/constraints`. Every upstream-changed file in this batch except the Traditional Chinese README matches upstream.

### Fixed

- **Restore reachable release tag and align plugin manifests to 0.6.9 after squash.** Synchronized all 5 plugin manifests to 0.6.9; retagged the unique latest release tag `0.6.9` on `main` to fix CI `Test Plugin Installation / Validate skill content` failure in `validate-versions.js` (`git describe --tags --abbrev=0`).

- **The reference-link validator printed backslash paths on Windows.** Locally `validate-reference-links-test.js` failed 1 of 7; adopted unmerged upstream PR #573, which reports paths with `/`, and all 7 pass.

## [Unreleased] - 2026-09-11

### Synced

- **Upstream batch review through `6ca0cd7` (PR #567, issue #565).** Adopted the observability runbook-writing subsection, the context-engineering Context Budget Management section (with both review follow-ups), the incomplete-plan overwrite guard mirrored into `commands/planning.toml` and `.gemini/commands/planning.toml`, and the description vocabulary for 11 skills with the eval rank-1 floor raised from 80 to 95. From unmerged #563, took the fix for `scripts/run-evals.js` throwing `TypeError` on a `null` grader expectation, a defect this fork has too. #564, #566 and #567 are deferred until merged; reasons in [`docs/DECISIONS.md`](docs/DECISIONS.md).

### Changed

- **Repinned the CodeQL action from v4.37.9 to v4.38.0** (commit SHA `b96794f`, resolved from the annotated tag `v4.38.0`). Dependency freshness reported `REVIEW UPDATE` on the fork-owned `codeql.yml`, which would fail the next scheduled run.

### Fixed

- **The local self-scan had been red since the scanner upgrade.** The baseline recorded `scanner_version: 2.11.0` while the installed `skillspector` is 2.11.2; exact fingerprints are bound to the scanner version, so all 46 were invalid and every gate run reported the baselined findings as new. CI installs no scanner, so only the local gate saw it. Regenerated against 2.11.2 as 26 entries (16 RP1/PE3 ones are already covered by the existing rules, 4 were duplicates of the same finding), with every reason kept verbatim and the owning skill now recorded on each entry. Details in [`docs/DECISIONS.md`](docs/DECISIONS.md).

## [Unreleased] - 2026-09-09

### Fixed

- **The Action lookups now send a token.** Anonymous `api.github.com` allows 60 requests an hour and hosted runners share one address; past the limit every Action row's `latest` reads `unknown` and the whole Actions half of the report goes quiet without failing. `_github_json` now sends `Authorization: Bearer` when `GITHUB_TOKEN`/`GH_TOKEN` is present, and the workflow's check step sets `GH_TOKEN: ${{ github.token }}`. It still works without a token, just against the anonymous limit. (Defect first spotted on the `SanHsien/commerce-agents` line.)


- **Dependency freshness was blind to every CodeQL pin.** `_USES_RE` matched only `owner/repo@`, so the three-segment `github/codeql-action/init` and `/analyze` in `codeql.yml` never reached the report. The path now allows subdirectories and the release lookup trims back to the repository that owns the tags.
- **An uncomparable "latest" no longer reads as OK.** `github/codeql-action` tags its latest release `codeql-bundle-v2.26.4`, which shares no numbering with the pinned `v4.37.4`, so the comparison silently returned "not newer" forever. The lookup now falls back to the tag list and takes the newest parseable version; when nothing is comparable the row is `CHECK FAILED` — a check that cannot fail is not a check.
- **Repinned the CodeQL action from v4.37.4 to v4.37.9** (SHA `cdf488f`) — real drift, caught on the first run after the fix.

Both defects were found while porting this checker into `SanHsien/dashi-ppt-skill`; the same fix landed in both repositories.

---

## [Unreleased] - 2026-09-04

### Added

- **Windows-first maintenance overlay.** Appended a "fork maintenance rules" section to the
  end of `AGENTS.md` and `CLAUDE.md` (existing upstream content untouched), plus `FORK.md`,
  `NOTICE.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md`, `docs/DEVELOPMENT.md`, `docs/UPSTREAM.md`,
  `docs/DECISIONS.md`, maintenance scripts under `tools/` (`dev_check.ps1`,
  `check_upstream_updates.py`, `check_dependency_freshness.py`, `check_links.py`,
  `upstream_baseline.json`), the matching `tests/`, and GitHub workflows for CI, CodeQL,
  Dependabot, upstream review, and dependency freshness. CI runs Ubuntu Python 3.14 + Node 24
  (pytest, ruff E9+F, `node scripts/validate-skills.js`, `node scripts/validate-commands.js`,
  relative-link checks) plus a Windows job running the same `tools/dev_check.ps1`; the existing
  `.github/workflows/test-plugin-install.yml` (full skill/command validation, evals, plugin
  install smoke test) is left untouched and not duplicated.
- **Public entry in Traditional Chinese and English only.** `README.md` is now the Chinese
  primary file; `README.en.md` is a verbatim mirror of the upstream English README with a
  language-switcher header added. Source and license credit are preserved.

### Notes

- Product `skills/`, `commands/`, `.claude/commands/`, `.gemini/commands/`, `agents/`,
  `hooks/`, `references/`, `evals/`, `scripts/`, existing `docs/*.md` files,
  `.claude-plugin/`, `.codex-plugin/`, `.agents/`, `.gemini/`, `.opencode/`, `plugin.json`,
  `LICENSE`, `CONTRIBUTING.md`, `.gitignore`, and `.gitattributes` follow upstream as-is; this
  overlay does not touch them.
