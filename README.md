# Agent Shared Knowledge

Private repository. Not a course or project submission target. This is a cross-session knowledge base that WorkBuddy, other agents, or AI assistants read at the start of a new project to pick up the user's preferences, working rules, audit habits, and mistakes already paid for once.

## What this repository is for

Store language-independent, reusable material only:

- User preferences and working conventions.
- Writing rules and human-voice guidance.
- Audit methodology and checklists.
- Pitfalls, false starts, and corrections that should not be repeated.
- Collaboration and credential-handling practice.

Do not store course deliverables, project data, grade-specific files, or anything that belongs in a submission. Project-specific material stays in the project's own workspace.

## Why private

The content includes AI-related wording, internal process notes, and records of past errors. None of it needs to be public. A private repository is readable by every session authenticated to the same GitHub account, so secrecy does not reduce cross-session access. The real requirement for discovery is the pointer written in user-level global memory, not public visibility.

Repository visibility was chosen as private on 2026-11-24. If a future session needs to change this, confirm with the user first.

## Directory map

| Path | Contents |
|---|---|
| `00_preferences/` | Global user preferences and working conventions |
| `01_writing/` | English writing rules, human-voice prompts, de-AI guidance |
| `02_audit/` | Code and comment audit methodology, process-evidence principle |
| `03_pitfalls/` | Mistakes made and corrections learned, kept general |
| `04_stata/` | Stata-specific command whitelist; ignore if the project does not use Stata |
| `05_collaboration/` | GitHub sync, shared-repo rules, credential handling |
| `06_design/` | Design research: poster design, visual conventions, and `CREATION_RESEARCH.md` (researched composition and readability rules for speaking scripts, closing slides, and single-source reference files) |

## How a new session should use this repository

1. Read `00_preferences/PREFERENCES.md` before drafting any deliverable.
2. Read the relevant topic file only when that topic comes up. Do not load everything.
3. `04_stata/` is optional. Skip entirely for projects using R, Python, or other tools.
4. Mandatory: write back every pitfall and every reusable lesson as soon as it is encountered, in the same session and without waiting to be asked. Append to the right file here rather than creating a new document in each project workspace.
5. Keep entries short, factual, and general. Strip project-specific names, numbers, and dates unless the date records when the convention was set. Commit and push the write-back in the same turn, then confirm the remote SHA equals local HEAD.

## Safety boundary

No tokens, passwords, or credentials in plaintext anywhere in this repository. Credential pointers by file path are acceptable; the values are not. This rule overrides convenience.

Maintained by Hansen Lin and AI assistants. Initial population 2026-11-24.
