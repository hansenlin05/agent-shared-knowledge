# Routing and Sync Master

Purpose: one entry point for two questions. Which file do I change for this need, and how do I publish that change to the ima mirror. This is an index, not a second rule set. The linked files are authoritative; if this file conflicts with one of them, the linked file wins and this file is corrected in the same turn.

## Need to file to mirror

Use the first matching row. Edit the source file first, then the listed mirror in the same turn. `AGENTKB_*` mirrors live in the 领航者 library, `GENKB_*`, `WEBRES_*`, and `AGENT_SHARED_KNOWLEDGE_MAP.md` live in the reusable library. Verbatim evidence, tokens, and local logs are never mirrored.

- Deliverable conventions, format, language, provenance, naming, and the path-index rule: edit `agent-shared-knowledge/PREFERENCES.md`; mirror `AGENTKB_00_preferences.md`.
- Pitfall lookup before a risky action, or a new lesson after a failure: edit `agent-shared-knowledge/PITFALLS.md` for the symptom index and `agent-shared-knowledge/pitfalls/<topic>.md` for the case; mirrors `AGENTKB_03_pitfalls.md` and the matching `AGENTKB_03a` through `AGENTKB_03f`.
- Agent working style, context budget, subagent cost, skill quality gate: edit `agent-shared-knowledge/AGENT_PRECISION.md`; mirror `AGENTKB_05_agent_precision.md`.
- GitHub push, concurrent edits, credential boundaries, profile page: edit `agent-shared-knowledge/GITHUB_AND_COLLABORATION.md`; mirror `AGENTKB_04_github_collaboration.md`.
- Session ritual, new device bootstrap, high-risk quick card, gap-and-recommendation rule, this router: edit `agent-shared-knowledge/KB_RITUAL_SKILL.md`; mirror `AGENTKB_KB_RITUAL.md`. Keep the source under the 25,600 byte budget and redeploy the local `SKILL.md` from the remote blob in the same turn. When the budget is tight, move detail into this router and leave a one-line pointer in the ritual; retire or merge old rules before adding.
- Installed skill list and machine alignment: edit `agent-shared-knowledge/SKILL_INVENTORY.md`; mirror `AGENTKB_SKILL_INVENTORY.md`.
- Repository structure or mirror coverage: edit `agent-shared-knowledge/README.md`; update the hand-maintained distilled mirror `AGENT_SHARED_KNOWLEDGE_MAP.md` in the same turn and replace it in the reusable library.
- This routing index or the sync procedure: edit `agent-shared-knowledge/ROUTING_AND_SYNC.md`; mirror `AGENTKB_ROUTING_AND_SYNC.md`.
- General method topics such as writing, audit, slides, travel, exams: edit `general-reusable-knowledge/topics/<slug>.md`; mirror `GENKB_topics_<slug>.md`. One topic has one home and the general repository is authoritative.
- General quick reference or the three-layer contract: edit `general-reusable-knowledge/quick-reference.md` or `LAYERING.md`; mirrors `GENKB_01_quick_reference.md` and `GENKB_LAYERING.md`.
- Research conclusions and source grading: edit `web-research/<slug>.md`; mirror `WEBRES_<slug>.md`. Verbatim evidence stays local. Backfill is same-turn: merge into the existing topic file when one exists (compress a superseded entry to a one-line pointer), create and register a new topic file otherwise (2026-12-29 rule, PREFERENCES "联网调研落盘").
- Task progress, stopping point, decisions, blockers: edit `task-relay/ACTIVE.md` and `handoff/<project-slug>.md`; mirror `AGENTKB_TASK_RELAY_ACTIVE.md` only. Handoff sheets are never mirrored, and task-relay is the sole authority for task state. The portable path index `task-relay/PATH_INDEX.md` is versioned there too; mirror `AGENTKB_PATH_INDEX.md`, and the workspace-root copy is its deployed copy verified by `check_sync.py --path-index`.
- Compact user-level memory index: edit the user-level `MEMORY.md`; rebuild and REPLACE `AGENTKB_WORKBUDDY_LOCAL_MEMORY_CURRENT.md` in the same turn on any edit. The 2026-12-06 full archive `AGENTKB_WORKBUDDY_LOCAL_MEMORY_BACKUP.md` is never overwritten.
- WorkBuddy built-in prompt, custom instruction, or cloud profile: no file in these repositories. These are changed in the WorkBuddy settings or memory UI by the user; report the exact text to paste instead of writing it into a shared repository.
- Machine paths, credentials, credentials file, and workspace daily logs: local `LOCAL.md`, the credentials directory, and workspace memory only. Never mirrored, never committed.

## Upload and sync procedure

The script builds and checks the local cache. It never uploads. Upload is a separate explicit step so the rebuilt files can be inspected first.

1. Identify the source file and target mirror from the list above. If the change adds a new source file, register it in the README mirror coverage table in the same turn; a missing coverage row is a defect, not a choice.
2. Edit the authoritative source. If it is `KB_RITUAL_SKILL.md`, check the byte budget and redeploy the local copy after pushing.
3. Before editing a shared repository, run `git fetch origin main`, compare local HEAD with origin/main, and read the last three commits. Do not overwrite a concurrent edit.
4. Commit only the files in scope and push with the credential embedded in a temporary command variable. Fetch again and confirm remote SHA equals local HEAD, the working tree is clean, and a token scan finds nothing.
5. Rebuild the mirror cache with `build_mirrors.py --root <repo parent> --out <cache> --local-memory <user MEMORY.md>`. Use `--only` when inspecting a single new mirror. Confirm the expected byte size with `wc -c`.
6. Run `check_sync.py` with the same arguments plus `--path-index <workspace-root PATH_INDEX.md>`. All checks must pass, including the budget item and the full mirror count. A FAIL blocks the upload.
7. For each changed or new mirror, request an upload handle with `create_media` using `apply_upload_mode=1`, the exact file name and the exact byte size. A presigned URL is single purpose; if the PUT returns a signature error, request a fresh URL and retry once, then stop and report if it still fails.
8. PUT the cached bytes with the returned headers and an exact `Content-Length`. Confirm HTTP 200.
9. Add the entry with `add_knowledge` and `duplicate_name_strategy: DUPLICATE_NAME_STRATEGY_REPLACE`, uploading directly into the final folder id. Never use SAVE or the default strategy. Never upload to a library root and then move the entry, because REPLACE is scoped to one folder and a move creates a timestamp-suffixed duplicate that the connector cannot delete.
10. Resolve the target folder id by listing the target library when starting on a new device. Keep machine-specific paths and any local configuration in `LOCAL.md`, not in this public repository.
11. Verify with `get_knowledge_list` on both the target folder and the library root. Confirm exactly one entry with the exact name and the expected byte count, and no timestamp-suffixed copy. Report a suspected wrong-library copy for manual deletion; the connector has no delete call.
12. Unattended automations never call `create_media`, `add_knowledge`, or delete. They report byte differences and stale dates only. Uploads happen in a session with the user present.
13. Record in the daily log the hook line, the mirror names and byte counts, the check results, and an independent review line. Add one row to the `LOCAL.md` lookup ledger.

## Drift diagnosis (four states)

A remote difference alone does not mean the ima mirror is stale. Before listing any REPLACE, reconcile three surfaces: the local clone HEAD (verified against `git ls-remote <remote> refs/heads/main` so a stale remote-tracking ref is never mistaken for drift), the local mirror cache built by `build_mirrors.py`, and the ima entry byte count from `get_knowledge_list`. Classify each affected mirror into exactly one state:

- `clone behind`: local HEAD differs from the real remote while the cache and ima already match the remote. No REPLACE is needed. Pull with `--ff-only` in a session with the user present.
- `cache behind`: source equals the real remote but the cached mirror body differs from the source. Rebuild the cache with `build_mirrors.py --only <mirror>`; no upload if ima already matches.
- `ima behind`: the cache matches the source but the ima entry byte count differs. REPLACE that entry in its final folder and verify with `get_knowledge_list` on both the folder and the library root.
- `in sync`: clone, cache, and ima all agree. Report no action.

Use `check_sync.py` for the cache/source comparison and `get_knowledge_list` for cloud bytes. Unattended automations are read-only and only report the state and byte differences; they never call `create_media`, `add_knowledge`, or delete. Any `MEMORY.md` edit is incomplete until its mirror is rebuilt and REPLACEd in the same turn.

Maintained by the agent knowledge base. Last structural review: 2027-01-01.
