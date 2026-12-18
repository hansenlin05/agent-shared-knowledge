# GitHub Sync and Shared Collaboration

General rules for keeping code and writing in a shared repository with people and AI assistants. Credential values are never stored here; only pointers and method.

## What belongs in a shared repository

Keep raw inputs, the scripts that read them, and the outputs those scripts create. A teammate should be able to clone the repository and rebuild every result from the raw files. That is the test for what belongs.

Use fixed, plain folder names. Scripts in one folder, logs in another, tables and figures separate, raw data apart from cleaned data. Predictable paths matter more than clever names because every script points at them.

Keep text files that carry the result even when a script can rebuild them. Reviewers read output before code.

Keep credentials, caches, temporary scripts, editor settings, and scratch output out of the repository. Keep the project root clean. Do not keep several versions of the same file in working folders; move old versions to an archive.

When splitting scripts into subfolders, check every mirror, not just the one you edited. A sync target can be missing a whole numbered script and its outputs while the other end has them. Propagate the file, its outputs, and the caller's invocation together; then compare all script files across ends byte for byte. Keep historical snapshot sections in handover documents dated to a past state unchanged; update the current entry-point README instead of rewriting history.

## Before pushing

Fetch first and read what the remote gained. Know whether the local copy is ahead, behind, or both. Before starting new work, check for local commits that were never pushed; a session summary may claim they were pushed when they were only committed. Reconcile all outstanding commits with the current change in one push, then confirm the remote SHA matches the local head with a fresh remote query. Do not trust the local remote-tracking ref for this check; update it after pushing so the working tree does not report a false lead.

Rebuild the whole chain from raw inputs when code changes. A change near the start can alter files much later.

Read the logs after a run. Look for error codes, warnings, and commands that did nothing. A run that finishes is not the same as a run that did what you meant.

Check the important numbers against the previous run. If the change was meant to be cosmetic, the numbers must not move.

Scan the text for words that do not belong in a submission: tool names, private references, notes about how a file was produced.

Compare the two copies. Text files byte for byte; Office files by content, because saving twice changes bytes without changing words.

## Conflicts and recovery

Resolve conflicts by reading content, not by trusting a name or timestamp. When a merge goes wrong, restore from a known commit chosen by inspecting its content. Do not assume the main branch side is correct. After any merge, rerun the checks.

## Force push and true erasure

Before considering any rewrite, name the target repository explicitly. A single message can mention a reference repository and a target project in the same breath. Reading lessons from one is not a request to rewrite the other. Confirm the object and the action before either.

Decide which of three goals applies, and do not mix them.

- Correct the visible history, keeping older commits out of the normal view: a force push is enough.
- Make previous commits truly inaccessible: only deleting and recreating the repository works.
- History is clean and both ends already agree: no rewrite is needed, push normally.

Do not treat a force push as a default hygiene step. An incremental history is process evidence. If every commit can be explained and the numbers can be traced, rewriting it destroys the evidence that answers a challenge.

A force push replaces the reachable history but does not erase it. GitHub keeps unreachable objects retrievable by SHA through the API and the web interface, so old commits stay readable to anyone who knows or has logged a SHA. Use a force push to correct the visible history only.

When the goal is to make previous commits truly inaccessible, the only reliable method is to delete the repository and recreate it under the same name. Before deleting, confirm there are no forks, stars, or watchers to preserve, export the repository metadata (description, visibility, feature flags, topics), and confirm every collaborator holds a complete local copy. Recreate with the exported metadata, push the clean history, then verify that old SHAs no longer resolve through the API while the visible commit list contains only the new history.

## Credential handling

Tokens live in a local credential file outside the repository. Read the file at push time; never paste the value into a document, script, log, or commit message. If a token appears in a tracked file, treat it as exposed and replace it.

Keep one canonical token file in the user-level credentials directory with a neutral name that is not tied to a project. When a permanent token replaces earlier repository-scoped ones, keep the old filenames as identical copies only while older sessions may still reference them, and verify the copies are byte-identical before relying on them. Record the canonical pointer in user-level memory, not in the repository, so every session discovers the same path.

On this machine, Git 2.55 does not accept `http.extraHeader` for GitHub pushes; it reports `could not read Username`. The working form is an embedded-credential URL with an empty credential helper:

    TOK=$(cat "<credential file path>")
    GIT_TERMINAL_PROMPT=0 git -c credential.helper= push \
      "https://hansenlin05:$TOK@github.com/<owner>/<repo>.git" main

Never write the token into git config. Repository-scoped tokens may exist, but a permanent account-level token can cover several repositories. Confirm the actual scope from the user instead of assuming one token per repository.

The embedded-credential form is push-time only. Clone and `remote set-url` use the clean URL (`https://github.com/<owner>/<repo>.git`); the token never goes into the remote URL, or it persists as plaintext in `.git/config` indefinitely. `.git/config` counts as a plaintext-credential surface: the sync check must scan it, and a clone whose remote embeds a token must be rewritten to the clean URL before any other work.

A recorded credential path can stop resolving when work moves to a different machine or user profile. Before concluding the token is lost, check whether a connected service still authorises the operation, then check the local session record for a previously used reference. Recover the value at use time into a shell variable. Never copy the value into a repository file, a workspace document, or a logged command, and never treat a recovered reference as a reason to relax the no-plaintext rule.

## Visibility and cross-session access

An authenticated session reaches the repository whether it is private or public. Visibility does not control which chat session can read it. The practical problem for a new session is discovery, so the repository name and purpose must be recorded in user-level global memory. This knowledge base was public from 2026-11-30 by explicit user instruction. Because the tree is readable by anyone, keep project data, personal identifiers, and anything meant for a submission out of it.

When a public repository is populated from a personal record such as a transcript or grade report, publish only the fields the knowledge base needs, for example course codes and titles. Keep names, identification numbers, dates of birth, grades, class statistics, and the source document itself out of the public tree. State that boundary in the README so later contributors preserve it.

Visibility can change by explicit instruction. Verify the current state from the repository metadata or README before calling a repository private or public; a note in memory may lag behind the change. When visibility changes, update the pointer in user-level memory in the same session so later sessions do not repeat a stale claim.

Before the first commit, scan the working tree for identifiers and provenance wording. A broad grep pattern can match ordinary words, for example a short acronym inside common terms, so inspect every hit rather than treating the output as confirmed matches.

## Roles

Give each contributor a clear area. One person can own code while another owns written text. When an assistant produces most of a first draft, a person still reads it and takes responsibility. Commit messages describe the change in plain words and do not name the tools that produced the work.

When a structured team record is filled from version-control history, commit authorship is the evidence for who did a task. Attribute completed work to the recorded author. Do not redistribute ownership across members to make task counts look even, because a balanced count built on invented owners is weaker than an honest imbalance. If a task cannot be tied to a person, leave the field empty rather than guessing. Fields that have no content, such as absence reasons or concerns, may stay blank or read N/A; this satisfies a minimum-record requirement without fabricating events.

An append-only contribution log can fall behind the daily work log, especially after a submission freeze. Before any peer-evaluation write-up, sweep the full daily log from the last recorded section and reconcile it against current Office internal timestamps. Attribute assistant-executed work to the human only when the user explicitly confirms that convention; otherwise leave the author field blank rather than guessing. Keep historical score snapshots unchanged when merely backfilling evidence.

## Reading team chat without being in it

When asked to interpret a conversation you did not take part in, separate three layers before advising. State what is being discussed, then what is factually verifiable, then what should be stopped. Do not merge them.

A proposal to change a locked design element after seeing the results is a process risk, not a technical detail. Check whether the element is in the pre-registered plan, whether the trigger is the observed result rather than a physical or theoretical reason, and whether the statistical model would change at all. If the model is unchanged, the proposal changes the story, not the evidence.

Verify numeric claims by rebuilding the analysis before endorsing or rejecting them. When the numbers reproduce, say so plainly and move the discussion to interpretation. When they do not, locate the dataset or the formula difference before calling it an error.

Advise the team on what can be honestly reported. A null result on a secondary factor is a reportable finding. It is not grounds for redefining the design after the fact.

## Write-back loop for this knowledge base

Every session that hits a pitfall or learns a reusable lesson appends it to the matching file here before the session ends. Route by the table in `README.md`. Do not defer the write and do not wait to be asked.

After editing:

1. Check the working tree and fetch before committing, so no teammate's commit is overwritten.
2. Commit in the same turn with a plain message that describes the change, not the tool that produced it.
3. Push with the canonical token file recorded in user-level memory. The token stays in that file and is read at push time; the repository holds only the method, never the value.
4. Confirm the remote SHA equals local HEAD with a fresh remote query, not with the local remote-tracking ref.
5. Scan the working tree and git log for provenance wording and simulated-data markers. A clean working tree is not enough if the history names the generation process.

The embedded-credential URL form in the credential section above is the working form on this machine; `http.extraHeader` is not.

Register every repository that joins the active workflow in user-level memory with its purpose, write boundary and read path. Route each write by purpose: cross-session agent practice, general reusable methods, web-research evidence, and project data each have a separate home. Unregistered repositories are not write targets. Before editing a shared file, name the repository and the file already read in the conversation as a read record; no read record, no edit.

## ima mirror updates

- Standing behaviour from 2026-12-10. Use `duplicate_name_strategy: DUPLICATE_NAME_STRATEGY_REPLACE` for every mirror update. Same name in the same library is overwritten in place, so a mirror keeps one entry and its title stays stable.
- Between roughly 2026-12-08 and 2026-12-10 the server rejected REPLACE at schema validation and only accepted SAVE. SAVE keeps the old entry and stores the new upload under an auto timestamp suffix, which produced duplicate pairs. Those pairs are a one-time residue: clear them in the ima client. Do not reintroduce SAVE as a workaround without re-testing REPLACE first.
- After every write, list the library and confirm one entry per name with the expected byte count. The media id returned by `add_knowledge` is not reliable evidence: one batch can return the same id several times, and a name can come back with a timestamp suffix even under REPLACE.
- Never edit mirror bodies inside ima. The GitHub file is the only place to change content.
- Always pass `knowledge_base_ids` when searching. Without a library filter, question-and-answer session entries are not returned, which reads as a false empty result.
- The official wiki OpenAPI surface has no delete, rename, move, tag, folder-create or knowledge-base-create endpoint. `check_repeated_names` → `create_media` → COS PUT → `add_knowledge` is the whole write path. So mirror maintenance can be fully automated, but deletion of a stale entry, folder creation and folder placement cannot. Those stay manual in the ima client. Do not hunt for a workaround tool that reaches these operations, and do not claim a cleanup is done before the user has done it.
- Community MCP servers advertising delete or rename reach them through browser cookie authentication, not the official OpenAPI. They carry a session token that expires and must be re-harvested from developer tools, which makes them unsuitable for a standing sync. Prefer the official credential path and accept the manual gaps.
- Byte-diff a mirror against its source after normalising line endings. Windows-written mirrors carry CRLF while the repository blob is LF, and a raw byte diff then reports a drift of roughly one byte per line on a file that is actually identical. Compare character counts on normalised text, or strip CR first. A real stale mirror shows a delta in the hundreds or thousands, not one per line.

## Byte parity across Windows and GitHub

- Set 2026-12-09. A file written by a Windows editor can carry CRLF while the committed blob uses LF, so `cmp` and `sha256sum` report a false drift even when the text is identical. Compare after normalising line endings, for example `tr -d '\r' < file | sha256sum` against the raw URL hash.
- For skill deployment copies, the GitHub blob is the authority. Copy from the repo, normalise to LF on the local machine, then verify. Record a real drift only after normalisation.
- The raw.githubusercontent.com URL is not a reliable parity check right after a push: its CDN can keep serving the previous blob for minutes. Compare against `git show origin/main:<path>` from a freshly fetched clone instead.

## Author profile page

A repository named after the account turns its README into the panel shown at the top of the profile page. It is the first thing a visitor reads, so treat it as a conversion point rather than decoration. Keep it a live storefront and review it each quarter.

Use a five part structure.

1. One line of positioning. Say who the person is and what problem they work on in about ten seconds of reading.
2. Contact links. Keep them few and current. Leave out private identifiers.
3. Featured projects. Pick three to five. Give each a name, one sentence, a small set of technology labels, and a direct link.
4. Now. State what is in progress. An empty section is better than a stale one.
5. Technology stack. Use one consistent icon set.

Keep the body under about 600 words. Put three lines at the top, a project table in the middle, and statistics at the bottom. Overloading the page with detail makes visitors stop reading.

Each dynamic widget is an external request, often an SVG rendered by a third party service. Too many widgets slow the page and break badly on mobile. When a service goes down the page shows broken images. Keep at most two widgets, typically a statistics card and a technology badge set, and choose ones that support the point being made. Favour relative image paths inside the repository or stable services. Download important icons into an images folder so they survive link rot.

Do not put personal identifiers, grades, account credentials, or private repository content on the profile page. Anything there is public.

Review each quarter. Check whether the featured projects still represent the current work, whether language badges match the tools actually in use, whether the positioning line still fits, and whether links still resolve.

Repository descriptions age separately from their READMEs. A visibility or scope change does not touch the one-line description shown in repository lists and search results, so the description can contradict the repository it labels. The shared knowledge base was described as private for days after it became public, and the description survived a full reorganization untouched. Rewrite the description in the same turn as any visibility or scope change, and read every repository description during the quarterly profile review.

Renaming a repository silently breaks every inbound link: profile README tables, other repositories' READMEs, and any ima mirror headers that cite the old path. Treat the rename as unfinished until every sibling repository and the profile page have been searched for the old name and updated in the same turn. The failure surfaces only when a visitor clicks the dead link, so no push-time check catches it.

Trailing metadata lines in a public README (for example a "last extraction" date) are read as facts. A placeholder with a future date undermines every credibility claim in the same file. Derive such dates from the repository's last push, not from a draft note, and reread the tail of the file whenever the top is edited.

Distinction on a profile page comes from the information structure, not from the number of components. Emoji section labels, an icon strip, and a long project table share the same visual language as most templates. A defensible alternative is a positioning line, three works written as question, method and result, and collapsed sections for background and contact. Remove grades and private identifiers from the public page even when an older version carried them. Keep link text descriptive and title levels unskipped so the page stays readable by assistive technology.

Before copying a named reference profile, confirm the exact account name first. A spoken or remembered handle can differ from the real one, and checking the wrong name produces a confident but false conclusion that no public README exists. Ask for the exact profile link, or state the unchecked assumption, before claiming the reference cannot be compared.

A small original wordmark can replace a plain heading without adding a widget or a badge. Build it as two lightweight SVG files in a repository `assets/` folder and select them with `<picture>` plus `prefers-color-scheme`. GitHub rewrites relative paths into the account's raw path and wraps the block in a themed picture element, so verify the live profile HTML after pushing instead of trusting the Markdown source. Keep the mark self-contained with system font stacks and plain shapes because SVG is served through a proxy that strips external fonts and scripts.

When several sessions edit the same profile repository, one session can commit on top of an older structure and silently reverse another session's redesign. Fetch before editing and read every commit the remote gained. Merge by keeping the content the other session added and rebuilding only the structure layer, rather than restoring either version wholesale.

## Retiring material without erasing it

Two different intents get confused: removing something from the front door, and destroying it. A reconstruction or a cleanup is almost always the first. Move the old material into an `archive/` folder inside the same repository with `git mv`, so history stays browsable and the earlier version remains available as process evidence. Delete only genuine residue: editor folders, build output, checkpoint folders, and large binaries that were never part of the argument and can be regenerated.

When the repository is public and the archived material mattered, say why it was retired in the README. A reader who sees a folder named `archive/` cannot tell whether the code failed or the scope changed. One sentence distinguishes a deliberate scope decision from a broken build, and it costs nothing to write.

## Reporting a corrected number

A rebuild that fixes a methodological flaw usually produces a worse number. Never publish the corrected figure alone. State the old figure, the mechanism that produced it, and the corrected figure together: the earlier result was optimistic because the final model was fitted on the rows it was then scored on, and the pipeline now fits on training data only. Without the explanation the change reads as a regression; with it, the change is the evidence that the work was audited. Keep the flawed artefact in `archive/` so the claim can be checked rather than trusted.

Course-named material needs the same treatment when it moves into a portfolio. Scripts and READMEs are the usual leak points, not the commit history: a course code or a worksheet name survives in a comment long after the repository has been renamed.

## Converting a closed project repository into a public demo

When a project ends, a course-named working repository can be reshaped into a portfolio demo. Build a fresh tree instead of editing the old one in place. Keep the reproducible chain: data, scripts, outputs, a short method note, and a collection note. Drop course-only material such as grading rules, reviewer comments, task assignments, decision logs, and source inventories. Rename the repository to a source-neutral, descriptive slug that does not carry a course code.

If the old public history contains words that must not appear in a deliverable, reset to a single clean commit and force-push after explicit user confirmation. Warn that existing clones are invalidated. Verify remotely that the commit count is one, the description and topics are set, and the README renders from the new slug. Fetch the raw README to confirm the public copy, not just the local tree.

The demo README should answer four questions in order: what the project does, what result it found, how to reproduce it, and what limits the conclusion. Use relative links to figures and documents, short paragraphs, and a limitations section. Do not invent a live demo link for a static analysis project; the figures in the repository serve as the demo.

Research note: GitHub states a README tells others why a project is useful, what they can do with it, and how they can use it, and recommends relative links over absolute links for cloned repositories. Official docs: https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes (accessed 2026-12-05). Repository rename uses PATCH on /repos/{owner}/{repo} with the name field: https://docs.github.com/en/rest/repos/repos#update-a-repository (accessed 2026-12-05).

## Adding a mirrored source file

A file that joins the mirror set needs three registrations in the same turn: the coverage table in the repository README, the mirror map in the sync checker, and the distilled structure map. A commit that adds only the source file and the checker map leaves the coverage table and the distilled map stale, and the next session has to repair both. The distilled map is hand maintained and the build script does not regenerate it, so a source change also needs a manual header update and a REPLACE upload.

## Machine scoped inventories

An installed-skill inventory describes one machine at one point in time. Read it as a reinstall checklist, not as proof of what another machine currently runs. Before any alignment, enumerate the local installation and report the difference. Do not install or remove entries just to match the file.

## Cross-machine handoff: carry a decision and constraint register (2026-12-14)

For long tasks that span sessions or machines, the private handoff note should carry three compact tables: active constraints by deliverable variant, decisions already made with the evidence file that supports them, and open questions with the next evidence layer to check. On resume, read the handoff, compare it with the current files, and report any difference before continuing. A question the user asks a second time is a signal to inspect the register for a stale or text-only conclusion, not a reason to repeat the same answer. Keep the register in the private handoff repository, not in the shared knowledge base, and do not write machine-specific paths into shared files.
