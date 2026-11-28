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

## Directory map and topic routing

| Path | Contents | Route here when |
|---|---|---|
| `00_preferences/` | Global user preferences and working conventions | Preparing any deliverable, or deciding what stays out of a submission |
| `01_writing/` | English and Chinese prose prompts, de-AI rules, self-check list | Drafting or revising body text |
| `02_audit/` | Audit methodology, process-evidence principle, source and web evidence checks | Reviewing code, text, numbers, or online claims |
| `03_pitfalls/` | Mistakes made and corrections learned, kept general | A concrete failure needs to be recorded or avoided |
| `04_stata/` | Stata command whitelist tied to a completed course; skip unless the project uses Stata | Checking whether a Stata command has a course source |
| `05_collaboration/` | GitHub sync, shared-repo rules, credential handling | Pushing, resolving conflicts, or handling tokens |
| `06_design/` | Poster design, slide construction and audit, speaking scripts, single-source reference files | Designing or checking a visual deliverable |
| `07_tools/` | R and Python working conventions for reproducible analysis | Writing or auditing an R/Python analysis chain |
| `08_human_signals/` | Human reviewer signals in text, code and work artifacts; safe habits for mimicking human practice | Reviewing an artifact as a human reader would, or deciding what habit to change |
| `09_travel/` | Travel planning and travel-document production experience, with industry-consensus research | Planning a trip, or producing itinerary / quick-reference / customs-overview documents |

One topic has one home. Before adding a note, check the route above and append to the existing file. Do not create a parallel section in another file; link to it instead.

## How a new session should use this repository

1. Read `00_preferences/PREFERENCES.md` before drafting any deliverable.
2. Read the relevant topic file only when that topic comes up. Do not load everything.
3. `04_stata/` is optional. Skip entirely for projects using R, Python, or other tools.
4. Mandatory: write back every pitfall and every reusable lesson as soon as it is encountered, in the same session and without waiting to be asked. Append to the right file here rather than creating a new document in each project workspace.
5. Keep entries short, factual, and general. Strip project-specific names, numbers, and dates unless the date records when the convention was set.
6. Commit and push the write-back in the same turn. Use the credential pointer in `05_collaboration/GITHUB_AND_COLLABORATION.md`; never write a token value into a file or a command that gets logged. Confirm the remote SHA equals local HEAD with a fresh remote query, and scan the working tree and git log for provenance wording before calling the push clean.

## Language convention

Content language follows the topic and is not normalised by translation. Writing and collaboration rules are in English; audit, tooling, and design notes may be Chinese or English. A new entry follows the language of the file it is appended to. Do not translate an existing entry only to make the repository look uniform.

## Safety boundary

No tokens, passwords, or credentials in plaintext anywhere in this repository. Credential pointers by file path are acceptable; the values are not. This rule overrides convenience.

Maintained by Hansen Lin and AI assistants. Initial population 2026-11-24.
