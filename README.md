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

This repository holds what an agent must follow to work reliably: user preferences and working conventions, the per-session linking ritual, pitfalls already paid for, GitHub and credential practice, and agent precision. General working methods that a human can use without an agent live in `hansenlin05/general-reusable-knowledge`. On 2026-12-05, ten method files moved there; their old paths here are short pointers, not copies of the text. One topic has one home, so do not restore the moved text in this repository.

## Directory map and topic routing

| Path | Contents | Route here when |
|---|---|---|
| `00_preferences/` | Global user preferences, working conventions, per-session ritual, store paths | Preparing any deliverable, deciding conventions, or starting a session |
| `03_pitfalls/` | Mistakes made and corrections learned, kept general | A concrete failure needs to be recorded or avoided |
| `05_collaboration/` | GitHub sync, shared-repo rules, credential handling, agent precision practices, author profile page | Pushing, resolving conflicts, handling tokens, tuning how an agent works, or building a profile README |

Moved out on 2026-12-05. Each old path below is now a pointer to the authoritative file in `general-reusable-knowledge`:

| Old path here | Authoritative path now | Subject |
|---|---|---|
| `01_writing/ENGLISH_WRITING_AND_HUMANIZING.md` | `topics/english-writing-and-humanizing.md` | English prose prompts, de-AI rules, speaking scripts |
| `02_audit/APA_AND_CITATION.md` | `topics/apa-and-citation.md` | Reference-list and in-text citation audits |
| `02_audit/AUDIT_METHODOLOGY.md` | `topics/audit-methodology.md` | Process-evidence audit, master checklist, research logging |
| `02_audit/TEAM_DELIVERABLE_AUDIT.md` | `topics/team-deliverable-audit.md` | Team documents, peer review and merge decisions |
| `06_design/CREATION_RESEARCH.md` | `topics/creation-research.md` | Creation research, slides, posters, readability evidence |
| `06_design/POSTER_LAYOUT_AUDIT.md` | `topics/poster-layout-audit.md` | Geometry, overflow and render checks |
| `06_design/POSTER_PRODUCTION_EXPERIENCE.md` | `topics/poster-production-experience.md` | Design system and production experience |
| `07_tools/R_AND_PYTHON.md` | `topics/r-and-python.md` | R and Python working conventions |
| `08_human_signals/HUMAN_REVIEW_SIGNALS.md` | `topics/human-review-signals.md` | Human reviewer signals and safe imitation habits |
| `09_travel/TRAVEL_PLANNING.md` | `topics/travel-planning.md` | Travel planning and travel-document production |

The `04_` slot is retired. The former Stata command whitelist was removed because it was course-specific; the number is not reused, so the sequence jumps from 03 to 05.

One topic has one home. Before adding a note, check the route above and append to the existing file. Do not create a parallel section in another file; link to it instead.

## How a new session should use this repository

1. Read `00_preferences/PREFERENCES.md` before drafting any deliverable.
2. Read the relevant topic file only when that topic comes up. Do not load everything. If the path is one of the moved pointers above, open the authoritative file in `general-reusable-knowledge` instead.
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
