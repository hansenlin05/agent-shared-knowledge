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

## Directory map and topic routing

| Path | Contents | Route here when |
|---|---|---|
| `00_preferences/` | Global user preferences and working conventions | Preparing any deliverable, or deciding what stays out of a submission |
| `01_writing/` | English and Chinese prose prompts, de-AI rules, self-check list | Drafting or revising body text |
| `02_audit/` | Core audit methodology, process-evidence principle, master checklist; `APA_AND_CITATION.md` for reference-list and in-text citation audits; `TEAM_DELIVERABLE_AUDIT.md` for team document, peer-review and merge decisions | Reviewing code, text, numbers, claims, citations or a team deliverable |
| `03_pitfalls/` | Mistakes made and corrections learned, kept general | A concrete failure needs to be recorded or avoided |
| `05_collaboration/` | GitHub sync, shared-repo rules, credential handling, agent precision practices, author profile page | Pushing, resolving conflicts, handling tokens, tuning how an agent works, or building a profile README |
| `06_design/` | `CREATION_RESEARCH.md` for creation research and readability evidence; `POSTER_PRODUCTION_EXPERIENCE.md` for design system and production experience; `POSTER_LAYOUT_AUDIT.md` for geometry, overflow and render checks | Designing or checking a visual deliverable |
| `07_tools/` | R and Python working conventions for reproducible analysis | Writing or auditing an R/Python analysis chain |
| `08_human_signals/` | Human reviewer signals in text, code and work artifacts; safe habits for mimicking human practice | Reviewing an artifact as a human reader would, or deciding what habit to change |
| `09_travel/` | Travel planning and travel-document production experience, with industry-consensus research | Planning a trip, or producing itinerary / quick-reference / customs-overview documents |

The `04_` slot is retired. The former Stata command whitelist was removed because it was course-specific; the number is not reused, so the sequence jumps from 03 to 05.

One topic has one home. Before adding a note, check the route above and append to the existing file. Do not create a parallel section in another file; link to it instead.

## How a new session should use this repository

1. Read `00_preferences/PREFERENCES.md` before drafting any deliverable.
2. Read the relevant topic file only when that topic comes up. Do not load everything.
3. Mandatory: write back every pitfall and every reusable lesson as soon as it is encountered, in the same session and without waiting to be asked. Append to the right file here rather than creating a new document in each project workspace.
4. Keep entries short, factual, and general. Strip project-specific names, numbers, and dates unless the date records when the convention was set.
5. Commit and push the write-back in the same turn. Use the credential pointer in `05_collaboration/GITHUB_AND_COLLABORATION.md`; never write a token value into a file or a command that gets logged. Confirm the remote SHA equals local HEAD with a fresh remote query, and scan the working tree and git log for provenance wording before calling the push clean.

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
