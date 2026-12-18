# Pitfalls and Corrections — Symptom Index

Since 2026-12-17 the pitfall entries live in topic files under `pitfalls/`. This file is the entry index only: find the symptom before acting, then read the matching topic file. Do not append entries here; append to the matching topic file. If no topic fits, create `pitfalls/<topic>.md` and add one row to the index below.

本文与 `hansenlin05/general-reusable-knowledge` 的 `topics/audit-methodology.md` 的审计执行清单有部分重叠：审计执行以 AUDIT 清单为标准，pitfalls/ 保留尚未入清单的具体失误与教训。两处如有出入，以 AUDIT 清单为准。

## How to use

1. Before a high-risk action, grep this index or the topic file for symptom keywords. The per-session ritual's quick card lists the standard triggers.
2. Read the matched topic file section, then act.
3. After hitting a new pitfall, write it into the matching topic file in the same session (see PREFERENCES.md "Write back every lesson"). A pitfall that recurs twice is promoted into PREFERENCES.md as a pre-action rule.
4. Failures group into five recurring mechanisms: silent failure (an operation reports success but the artifact is wrong), wrong verification layer (text vs rendered, local vs remote, single point vs multi-point), tool or platform quirk, scope misjudgement, and missing external anchor. When filing, state which mechanism applies.
5. Section titles carry a status tag from the monthly rule-metabolism review: `[retired YYYY-MM-DD]` means the underlying condition no longer applies and the section has moved to the Archive section at the end of its topic file. No tag means active. Retired sections are not grep targets for pre-action checks.

## Symptom index

| Symptom / trigger | Grep keywords | Topic file |
|---|---|---|
| Numbers, lags, merges, estimates, Stata output look wrong | `lag`, `merge`, `winsor`, `stata`, `coefficient`, `omitted`, `baseline`, `estimator` | [pitfalls/data-and-statistics.md](pitfalls/data-and-statistics.md) |
| DOCX, OOXML, XML, LaTeX, tables, rendering, PDF, styles, captions break | `xml`, `ooxml`, `docx`, `latex`, `omath`, `table`, `grid`, `border`, `render`, `caption`, `style`, `hyperlink` | [pitfalls/documents-and-deliverables.md](pitfalls/documents-and-deliverables.md) |
| Tool hangs, silent no-ops, Windows paths, COM, SDK quirks, PDF download blocks | `exit code`, `hang`, `path`, `COM`, `SDK`, `indent`, `403`, `WAF` | [pitfalls/tooling-and-environment.md](pitfalls/tooling-and-environment.md) |
| Cloud-synced files rewritten, version or duplicate doubts, timestamps vs content | `cloud`, `OneDrive`, `sync`, `timestamp`, `hash`, `version`, `re-fetch`, `coverage` | [pitfalls/files-cloud-and-sync.md](pitfalls/files-cloud-and-sync.md) |
| Git push, conflicts, tracking refs, credentials, tokens, provenance | `push`, `fetch`, `conflict`, `credential`, `token`, `403`, `provenance` | [pitfalls/collaboration-and-credentials.md](pitfalls/collaboration-and-credentials.md) |
| ima mirrors, REPLACE/SAVE, unattended jobs, marketplace skill installs, KB search scope | `REPLACE`, `SAVE`, `mirror`, `unattended`, `batch install`, `search scope` | [pitfalls/mirrors-and-automations.md](pitfalls/mirrors-and-automations.md) |

## Topic files

| File | Sections | Typical content |
|---|---|---|
| `pitfalls/data-and-statistics.md` | 8 | Renames and residue, lags before merges, winsorization checks, simulated values, reporting statistics, Stata notes vs tables, loop unrolling, rollback log integrity |
| `pitfalls/documents-and-deliverables.md` | 15 | Writing and review, submission package hygiene, OOXML byte-level repair, child-element order, Word vs LibreOffice validation, tables and booktabs, OMML, requirement coverage, variant constraints, migration dates |
| `pitfalls/tooling-and-environment.md` | 3 | Tool quirks and environment traps, Word COM late binding, wrapped recursive delete hangs |
| `pitfalls/files-cloud-and-sync.md` | 7 | Cloud-synced working files, file organisation moves, in-place overwrite for on-demand files, re-fetch before final verification, empty-shell deletion, file-count attribution, path-and-size coverage limits |
| `pitfalls/collaboration-and-credentials.md` | 4 | Logs and submission files, collaboration scope and roles, credential boundaries, tracking-ref freshness |
| `pitfalls/mirrors-and-automations.md` | 7 | Token-saving skill evaluation, unattended automation write bans, batch skill installs, REPLACE folder scoping, knowledge-base search scope, mirror-library placement, control telemetry |
