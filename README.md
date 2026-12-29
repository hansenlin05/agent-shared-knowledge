# Agent Shared Knowledge

Public repository. Not a course or project submission target. This is a cross-session knowledge base that WorkBuddy, other agents, or AI assistants read at the start of a new project to pick up the user's preferences, working rules, audit habits, and mistakes already paid for once.

## What this repository is for

Store language-independent, reusable material only:

- User preferences and working conventions.
- Writing rules and human-voice guidance.
- Audit methodology and checklists.
- Pitfalls, false starts, and corrections that should not be repeated.
- Collaboration and credential-handling practice.

Do not store course deliverables, project data, grade-specific files, or anything that belongs in a submission. Project-specific material stays in the project's own workspace.

## Visibility

Public since 2026-11-30 by explicit user instruction. The repository was private from 2026-11-24 to 2026-11-30. Visibility does not control which chat session can reach it; authenticated sessions reach it either way. The practical requirement for discovery is the pointer written in user-level global memory.

The content is general working practice, writing and audit rules, and corrections learned from past mistakes. Nothing here is a submission, a project dataset, or a personal identifier. Keep that boundary when adding entries, because the tree is now readable by anyone.

## Scope: this repository is for AI collaboration conventions only

This repository holds what an agent must follow to work reliably: user preferences and working conventions, the per-session linking ritual, pitfalls already paid for, GitHub and credential practice, and agent precision. General working methods that a human can use without an agent live in `hansenlin05/general-reusable-knowledge`. Research findings with evidence trails live in `hansenlin05/web-research`. Scripts that verify this sync chain live in `hansenlin05/reusable-scripts` (`03_agent_kb_sync/`). Unfinished-work handoff sheets between machines live in the private `hansenlin05/task-relay`. The contract between the three knowledge layers is defined once in [`general-reusable-knowledge/LAYERING.md`](https://github.com/hansenlin05/general-reusable-knowledge/blob/main/LAYERING.md). On 2026-12-05, ten method files moved to the methods repository; on 2026-12-08 the leftover pointer stubs were removed and this repository was flattened to root-level files. One topic has one home, so do not restore the moved text in this repository.

## Three-end contract (GitHub / ima / local machine)

- GitHub is the single source of truth for rules, methods, and evidence. Never write a machine-specific absolute path, a credential value, or local-only state here. Discovery rules replace absolute paths: resolve the credential under the current user's home directory and locate a clone by repository name.
- ima is a read-only semantic retrieval mirror. Its header carries a sync date and version marker; the body is never edited in ima. Updates use `DUPLICATE_NAME_STRATEGY_REPLACE` so a mirror keeps exactly one entry per name. Timestamp-suffixed duplicates left over from the 2026-12-08 to 2026-12-10 window when only SAVE was accepted are a one-time residue and are cleared in the ima client.
- The local machine holds the running skill copy and `LOCAL.md` with machine-specific paths. `LOCAL.md` never enters GitHub. A new device restores by cloning this repository, copying `KB_RITUAL_SKILL.md` into the skill directory, and writing its own `LOCAL.md`.

### ima mirror coverage

Coverage is decided here, not case by case. A file added to either repository is registered in this table in the same turn.

| Repository file | Library | Mirror to ima | Entry name | Note |
|---|---|---|---|---|
| `agent-shared-knowledge/PREFERENCES.md` | 领航者 | Yes | `AGENTKB_00_preferences.md` | Full text |
| `agent-shared-knowledge/PITFALLS.md` | 领航者 | Yes | `AGENTKB_03_pitfalls.md` | Symptom index only (root file) |
| `agent-shared-knowledge/pitfalls/*.md` | 领航者 | Yes | `AGENTKB_03a_data_statistics.md`, `03b_documents_deliverables.md`, `03c_tooling_environment.md`, `03d_files_cloud_sync.md`, `03e_collab_credentials.md`, `03f_mirrors_automations.md` | Full text, one entry per topic file |
| `agent-shared-knowledge/AGENT_PRECISION.md` | 领航者 | Yes | `AGENTKB_05_agent_precision.md` | Full text |
| `agent-shared-knowledge/GITHUB_AND_COLLABORATION.md` | 领航者 | Yes | `AGENTKB_04_github_collaboration.md` | Full text |
| `agent-shared-knowledge/KB_RITUAL_SKILL.md` | 领航者 | Yes | `AGENTKB_KB_RITUAL.md` | Full text, so another device can recover the ritual |
| `agent-shared-knowledge/ROUTING_AND_SYNC.md` | 领航者 | Yes | `AGENTKB_ROUTING_AND_SYNC.md` | Full text; need-to-file routing plus the upload sync procedure |
| `agent-shared-knowledge/SKILL_INVENTORY.md` | 领航者 | Yes | `AGENTKB_SKILL_INVENTORY.md` | Full text; installed-skill checklist for machine alignment |
| `task-relay/ACTIVE.md` | 领航者 | Yes | `AGENTKB_TASK_RELAY_ACTIVE.md` | Read-only semantic copy of the private relay index; task-relay stays authoritative, REPLACE after every refresh-and-push |
| `task-relay/PATH_INDEX.md` | 领航者 | Yes | `AGENTKB_PATH_INDEX.md` | Portable path index of the important-files workspace, all paths workspace-relative or cloud-root-relative; task-relay stays authoritative, REPLACE after every update-and-push; the workspace-root copy is the deployed copy checked by `check_sync.py --path-index` |
| WorkBuddy user-level `MEMORY.md` (compact current version) | 领航者 | Yes | `AGENTKB_WORKBUDDY_LOCAL_MEMORY_CURRENT.md` | Read-only copy of the current compact index; REPLACE after substantial edits; never overwrite the 2026-12-06 full archive `AGENTKB_WORKBUDDY_LOCAL_MEMORY_BACKUP.md` |
| `agent-shared-knowledge/README.md` | reusable | Yes | `AGENT_SHARED_KNOWLEDGE_MAP.md` | Distilled map is acceptable |
| `general-reusable-knowledge/topics/*.md` | reusable | Yes | `GENKB_topics_<slug>.md` | One entry per topic |
| `general-reusable-knowledge/README.md`, `LAYERING.md`, `quick-reference.md` | reusable | Yes | `GENKB_00_readme.md`, `GENKB_LAYERING.md`, `GENKB_01_quick_reference.md` | Contract text and the short lookup card |
| `web-research/*.md` | reusable | Yes | `WEBRES_<slug>.md` | Consolidated findings only |
| Verbatim evidence files, credentials, tokens, local logs | — | Never | — | Stays local |

A missing mirror is a defect, not a choice. A mirror whose header still names a pre-flattening directory path is stale and must be rebuilt.

## File map and topic routing

| File | Contents | Route here when |
|---|---|---|
| `PREFERENCES.md` | Global user preferences, working conventions, per-session ritual, store paths | Preparing any deliverable, deciding conventions, or starting a session |
| `PITFALLS.md` + `pitfalls/*.md` | Symptom index plus topic files of mistakes made and corrections learned | Before a high-risk action, locate the symptom in the index and read the matched topic file; after a concrete failure, record it in the matching topic file |
| `AGENT_PRECISION.md` | Context-engineering evidence, context file sizing, prompt habits, rework-rate verification | Tuning how an agent works |
| `GITHUB_AND_COLLABORATION.md` | GitHub sync, shared-repo rules, credential handling, author profile page | Pushing, resolving conflicts, handling tokens, or building a profile README |
| `KB_RITUAL_SKILL.md` | Authoritative copy of the kb-ritual skill (per-session ritual, routing, rule digest); deployed copy lives at the machine's `~/.workbuddy/skills/kb-ritual/SKILL.md` and must stay byte-identical | Setting up a new device, editing the skill, or syncing the two copies |
| `ROUTING_AND_SYNC.md` | Single index: which need edits which file and which mirror, plus the upload sync procedure | Before changing any shared file, or before uploading any ima mirror |

Topics that live in `general-reusable-knowledge/topics/` (authoritative homes; do not copy here):

| Authoritative path | Subject |
|---|---|
| `topics/english-writing-and-humanizing.md` | English prose prompts, de-AI rules, speaking scripts |
| `topics/apa-and-citation.md` | Reference-list and in-text citation audits |
| `topics/audit-methodology.md` | Process-evidence audit, master checklist, research logging |
| `topics/team-deliverable-audit.md` | Team documents, peer review and merge decisions |
| `topics/creation-research.md` | Creation research, slides, posters, readability evidence |
| `topics/poster-layout-audit.md` | Geometry, overflow and render checks |
| `topics/poster-production-experience.md` | Design system and production experience |
| `topics/r-and-python.md` | R and Python working conventions |
| `topics/human-review-signals.md` | Human reviewer signals and safe imitation habits |
| `topics/travel-planning.md` | Travel planning and travel-document production |
| `topics/writing.md` | Clear, credible, action-driving writing |
| `topics/reporting.md` | Long-form reports for mixed audiences |
| `topics/presentations.md` | Live delivery and visual aids |
| `topics/storytelling.md` | Making data memorable through narrative |
| `topics/listening.md` | Listening and observation for unstated content |
| `topics/exam-strategy.md` | Multiple-choice exam tactics and clue testing |
| `topics/audience-and-psychology.md` | Audience needs and bias analysis |
| `topics/persuasion-and-ethics.md` | Influence techniques and their ethical bounds |
| `topics/career-communication.md` | Profiles, résumés, and cold outreach |
| `topics/error-prevention-and-incident-handling.md` | Checklists, runbooks, and postmortems |

One topic has one home. Before adding a note, check the route above and append to the existing file. Do not create a parallel section in another file; link to it instead.

## How a new session should use this repository

1. Read `PREFERENCES.md` before drafting any deliverable.
2. Read the relevant topic file only when that topic comes up. Do not load everything. If the topic is one of the routed subjects above, open the authoritative file in `general-reusable-knowledge` instead.
3. Mandatory: write back every pitfall and every reusable lesson as soon as it is encountered, in the same session and without waiting to be asked. Append to the right file here rather than creating a new document in each project workspace.
4. Keep entries short, factual, and general. Strip project-specific names, numbers, and dates unless the date records when the convention was set.
5. Commit and push the write-back in the same turn. Use the credential pointer in `GITHUB_AND_COLLABORATION.md`; never write a token value into a file or a command that gets logged. Confirm the remote SHA equals local HEAD with a fresh remote query, and scan the working tree and git log for provenance wording before calling the push clean.

## Language convention

Content language follows the topic and is not normalised by translation. Writing and collaboration rules are in English; audit, tooling, and design notes may be Chinese or English. A new entry follows the language of the file it is appended to. Do not translate an existing entry only to make the repository look uniform. Keep one file in one principal language; do not mix languages within a single file when a topic moves between files.

## Safety boundary

No tokens, passwords, or credentials in plaintext anywhere in this repository. Credential pointers by file path are acceptable; the values are not. This rule overrides convenience.

Maintained by Hansen Lin and AI assistants. Initial population 2026-11-24.

## Maintenance and growth cadence

A reusable knowledge base decays without upkeep. The following rhythm keeps it searchable and current without turning maintenance into a separate project.

**Daily (about 10 minutes):** File new notes and links into a single inbox, then process the day's most important items into the matching topic file and record action items. Do not redesign the directory structure.

**Weekly (about 30 minutes):** Clear the inbox — file each note into a topic file or delete it, leaving no open cases. Find up to three orphan notes with no incoming links and either link them into a topic note or archive them. Update one topic note with the week's conclusions so the overview stays current. Archive completed projects.

**Monthly (about 45 minutes):** Delete duplicate and expired content, mark outdated conclusions, and check for conflicting versions. Apply expiration rules: any content without an update date, a source, or a stated scope of applicability should not be used as a decision basis. A mature knowledge base knows when to delete content as well as when to add it.

**Rules that keep the base usable:**

- Maximum four directory levels. Classify by use, not by subject. Deeper nesting makes filing decisions expensive and notes get misfiled.
- File names are searchable sentences: write "use + keyword" so a name is understandable on its own; avoid date-prefixed names except for logs and diaries.
- One topic, one entry point. Avoid scattering the same content across files; merge short items into the topic note instead of creating fragment pages.
- Link only where there is a semantic relationship; link to topic notes, not fragments. Do not mix tags and links into two filing systems. A small fixed tag set (status, type, scenario) is enough; keep it to two or three tags per note.
- Effectiveness check: can you find an old item within three minutes? Is at least one item reused each week? Does similar work avoid repeated groping? If two weeks pass without any item being reused, check whether notes are too abstract before changing tools.

### Sources used

The maintenance cadence above was checked against the following sources; full text was retrieved for each, so they are treated as first-hand evidence rather than title-only hints:

- Ruan Ji, "Build a personal knowledge base with Markdown: directory structure, bidirectional links, and review mechanism" — four-level directory cap, classify by use not subject, file-name-as-sentence rule, link discipline, weekly 30-minute review (clear inbox, link orphans, update topic note, archive projects).
- People Also Ask, "How to organize notes so they are easy to find" — one main retrieval path, one topic one entry point, use-first keywords in titles, small fixed tag set, weekly ten-minute re-filing beats one big cleanup.
- iWeaver, "How to build a personal knowledge base you will actually use" — weekly review to process new entries, remove duplicates, and move completed items out of the active set; replace outdated notes while keeping a marked status history.
- Worktile, "How to build a personal knowledge base" — three-tier rhythm (daily 10 minutes, weekly 30 minutes, monthly 45 minutes); three effectiveness indicators (three-minute retrieval, weekly reuse, no repeated groping); expiration rules for processes, prices, policies, and product data.
