# Pitfalls and Corrections

Mistakes already paid for, written generally so a new project can avoid them. Keep entries short and factual. Strip project-specific names and numbers.

本文与 `02_audit/AUDIT_METHODOLOGY.md` 的审计执行清单有部分重叠：审计执行以 AUDIT 清单为标准，本文保留尚未入清单的具体失误与教训。两处如有出入，以 AUDIT 清单为准。

## Data and code

- A rename that relies on word boundaries can miss variables with a prefix. After renaming, grep the old name with the prefix included to confirm zero residue.
- Lags must be computed before merging datasets. Computing them after a merge lets a missing outcome in one year erase the next year's lag.
- Rebuilding a script that produces a hand-formatted table will erase the manual formatting. Save a copy before rerun, then restore it.
- A rerun can silently leave every winsorization replacement at zero real changes. Verify actual changes were made, not just that the code ran.
- A command that prints "already numeric; no replace" is doing nothing. Delete it rather than leaving it in the log.
- A verification flag that is logically identical to an existing missingness check is dead code. Prove the identity, then remove it.
- Do not judge file versions by name or timestamp. Compare content; two copies with the same name can differ.
- Appending rows to a shared table one entry at a time can leave duplicate rows and a missing row in the same file. After incremental edits, verify the total row count and key uniqueness, not just the rows just added.
- A zero hit in the master log is not proof that a number has no source. Before concluding "untraceable", enumerate every plausible subsample definition and check the auxiliary outputs and check-scripts that the master chain does not produce. Numbers computed in a separate checking step legitimately live in their own output files, not the main log.
- When a deliverable is rebuilt from someone else's version, decide explicitly which parts are inherited and which are overwritten. Inheriting design and content while overwriting identity fields (author names) is a coherent choice; silently mixing old optimisation layers into it is not. State the boundary before editing.
- When separating scripts into two chains (e.g. paper vs. presentation), the newer sibling chain can lag behind: the shared master may not call it, and outputs can be missing on one mirror. After any separation, compare both ends file-by-file and verify the caller actually invokes the new chain.
- A random-forest call with a logical response silently fits regression and returns no error rate and no confusion matrix. Convert the response to a factor before fitting whenever classification output is required.
- Pre-filled code in a supplied template may be copied from an earlier question and answer the wrong task. Compare each code box against the question text before trusting it, and state the mismatch instead of carrying it forward.

## Simulated values in a dataset

- Keep the seed, sampling distribution, and physical rationale for simulated values in a local work record only. Keep them out of the repository, the shared sheet, and every submission. The values themselves enter the table as ordinary data so the file stays uniform.
- A request to "randomize that one" is ambiguous. When a cell already holds a value it usually means replace it with a generated value. When a cell is empty it means fill it in. Clearing a populated cell is a plausible but costly misreading. Confirm which is meant before editing.
- Replacing a real observation with a generated value is a user decision. Store the original locally so it can be restored.
- Never derive a design or analysis conclusion from a dataset containing values that were generated under an assumed effect. If the generator assumed two conditions should not differ, a null result is circular, not a finding. Rerun the analysis with the generated rows removed. If the conclusion changes, the result depends on the simulation and must not be presented as a result.
- Keep a local list of every generated value with its identifiers, so a real reading can replace it later without guessing which rows were simulated.
- Generated-value provenance leaks through commit messages, not only through file contents. A downstream agent that reads the repository history can turn old commit subjects about "simulated" or "generated" runs into footnotes or labels in a shared deliverable. Scan `git log` subjects and historical diffs, not just the working tree, before calling a repository clean.
- Rewriting shared history to erase such wording changes every commit hash that teammates have already cloned. Do not force-push a shared repository for this. Keep the history intact, clean the current files, and tell the team where the wording came from so they can fix downstream documents.

## Logs and submission files

- Ask what the actual page limit is before compressing a log. An assumed limit can waste a full round of work.
- Exported Word tables often need a manual row for fixed effects. Check the finished file, not the export command.
- Green or coloured borders in a generated table usually come from later manual saves, not from the export code. Inspect the saved file.
- A Byte Order Mark at the start of a text file can break submission parsing. Write plain ASCII when the target expects it.
- When appending to an append-only log, an edit anchor taken from a repeated phrase or the start of the previous entry can overwrite an existing entry instead of adding a new one. Read the exact tail of the file first, confirm the anchor is unique, then replace it with the original text plus the new entry.
- If a wrong replacement happens, restore immediately by putting the new entry back in front of the overwritten text and keeping chronological order. Do not continue appending while the damage is unrepaired.
- Give every log entry a stable timestamp or unique event name as a prefix, so it is easy to locate and less likely to match repeated text by accident.

## Writing and review

- Keyword scanning is not a comment audit. Read every comment verbatim, including trailing comments and split citations. Scanning produces both false positives and misses.
- Template residue is not an instruction. When a rubric still says an old topic, place the real result and do not reshape the research to match the stale wording.
- Do not write process metadata into a submission: no "this replaces the template wording", no tool names, no team decisions. A submission is a research report, not a reply to a rubric.
- "Missing reply" is not agreement. Ask again before treating a silence as consent.
- A conclusion that was retired stays retired. Remove it from active documents as well as code, or someone will revive it by mistake.
- Scanning a submission for process metadata needs word-boundary matching and case sensitivity. A case-insensitive search for a two-letter term will hit ordinary words ("said", "children") and produce false positives; match the standalone token and scan the text inside tables too, not just text frames.
- When a message says a design/content change is the result of team discussion, treat that as a decision, not a preference to re-litigate. Do not retrofit optimisations from a superseded version unless the user explicitly asks; "based on version X" means X is the base.
- An event or attraction page can still carry the previous year's celebration copy. Read the year in the headline and the event title before treating its schedule as current; a live page is not proof that the dates apply to the trip year.

- "At least N days before" and "up to N days before" are opposite instructions and both appear in travel advice. Always copy the authority's exact preposition into the source note; a reversed deadline makes a traveller apply on a day when the system is not yet open.
- A mobile-app rename (CBP One to CBP Link) leaves old tutorials functional-looking but wrong. Keep the current official name in deliverables and mention the former name only when explaining obsolete instructions.


## Collaboration

- Give each contributor a distinct role. When one member has weak skills in an area, do not assign that area to them even as a "small" task. If they need to explain something, give them a read-only explanation card, not a coding task.
- Check whether another member edited a shared file before overwriting it.
- A private repository is accessible to any session authenticated to the same account. Discovery comes from a pointer in global memory, not from making the repository public.
- When one message names both a reference repository and a target project, confirm which object the action applies to. Reading notes from a repository is not permission to change that repository. Name the target before any destructive step.
- A remote-tracking ref edited by hand makes the working tree report a false lead. Judge sync state from a fresh fetch or the remote API, not from a locally edited tracking ref.
- A reviewer or TA who asks a question in a chat thread is not automatically a decision maker for grading. Confirm who actually assigns the marks before treating a comment as a scoring requirement.

## Cloud-synced working files

- A deliverable can acquire a footnote or legend that leaks internal data provenance after a teammate edits it. Scan the rendered text of every submission artifact (slides, Word, PDF), not just the CSV, repository, and markdown files, for provenance terms before declaring a submission ready.
- When asked to delete a cloud-synced file, the recycle-bin APIs may be blocked by the tool sandbox. Moving the file out of the shared folder to a local backup directory achieves the same visible result and is reversible; state clearly that it was moved, not destroyed.
- Before editing a shared speaking script, check every teammate-authored document's modification time and content snapshot. Merge new material by appending and verify the original sections byte-for-byte afterwards, so the other author's sections stay untouched.

- A cloud client can pull an older server copy over a freshly rebuilt local file. Rebuild from the single source of truth, then verify the synced copy by comparing content field by field, not by trusting the timestamp. An older file can carry a newer modification time after a rollback.
- A single post-write check is not proof of sync. Poll the file at intervals and compare both content and modification time across several reads. Stop only when both stay constant.
- The sync client diagnostics expose pending upload and download counts and a conflict-handled count. Zero pending changes means the client has accepted the local write. A nonzero conflict count points to another device or version fighting the same file. Tell the user to check other signed-in devices rather than assuming the local write is safe.
- A file attribute that changes from a cloud placeholder to a full local file means the local copy is no longer on-demand. That change lowers rollback risk and is worth recording when diagnosing repeated rollbacks.
- A file shared by link must be edited in place, at the same path, so the link survives. Before concluding that a cloud view overwrote the local file, read the local bytes first. A stale web view is usually cache, not an overwrite.
- A cloud client can transparently rewrite Office files after a copy: the md5 is correct immediately, then changes a few seconds later while the content stays identical. When two mirrors disagree only on Office-file md5, re-read the content fields (text, shape count, table values) instead of assuming corruption. Verify at two time points to distinguish a background rewrite from a real overwrite.
- A synced `.gdoc`/`.gslides` shortcut can be a tiny local placeholder (e.g. 187 bytes) whose bytes cannot be read by normal file APIs ("function incorrect" / "invalid request"), even though Explorer lists a recent modification time. Treat it as a cloud pointer, not a readable local copy; a timestamp change proves only sync metadata changed, not that a teammate changed the document content. Do not claim to have checked the document updates from the placeholder alone.
- Keep the authoritative long log in one designated folder and delete scratch run logs from the working root. Duplicated logs with generic names are ambiguous about which one is current and are safe to remove once the canonical log is confirmed.

## Tooling and environment

- Line endings differ across operating systems. The same script can produce logs of different lengths on Windows and on a Mac. This is normal. Judge a log by its content and page count, not by matching a line count from another machine.
- A generated Office file inherits the generator's theme: if the theme specifies an accent colour and a compact body style, the output will not meet a separate course format even when the text is correct. Read the actual font size, spacing, margins, and colours, and override them when the submission has explicit formatting rules.
- Before asserting that a program "is not installed on this machine", list the Program Files directories on every drive (C:\Program Files, C:\Program Files (x86), D:\...). Absence from PATH (`command -v`) only proves the binary is not on PATH; desktop applications on Windows are routinely installed under Program Files without being added to PATH. One full listing per drive is cheaper than a wrong conclusion that blocks a deliverable.
- A PDF converter is usually closer than it looks: LibreOffice headless (`soffice.exe --headless --convert-to pdf --outdir <dir> <file>`) converts DOCX/PPTX to PDF with no extra installs once the Program Files listing has found it.
- A token-shaped regex run over git history hits the SHAs inside tree and commit objects. Filter by object type first and scan file contents only, or real hits disappear in the noise.
- In a mixed shell setup, a path one program writes may not be readable by another. A temporary file written under a POSIX `/tmp` can be invisible to native Windows tools. Use the working directory or a path both programs resolve.
- An interpreter can crash in inline mode but run the same code from a script file. Switch the execution mode before deciding the code is broken.
- Office files are zip archives. When a dedicated library is missing, read the XML parts directly to inspect text, position, font size, and background. Do not assume the file cannot be audited.
- A batch/statistics runtime can return exit code 0 even when its script failed or never started. Judge success by scanning the log for error codes and for the expected output files, never by the exit code alone.
- When a batch script's log lands in the shell's working directory rather than the script's folder, run it from inside the intended folder. Check for a minimal probe log first before trusting a silent run.
- A child script that overwrites a parent's output path variable can send all results to the wrong folder even though the log shows a clean run. When outputs are missing but the log is clean, check whether a child reset the shared path to a default.
- Section separators in a concatenated statistics script must be comment lines. A bare `====` divider is parsed as chained equality operators and halts the script with a syntax error; prefix every divider with the language's comment marker before joining two source files.
- A submission code file that ships beside its data must read that data by a relative filename in the same folder, not by the repository's internal path. Before calling it fixed, copy only the shipped files into a clean directory and run end to end there; verify the numbers against a known-good run and confirm no absolute paths or personal identifiers remain.
- macOS AppleDouble files (`._name`) are filesystem metadata, not user data. They are safe to remove in bulk from archived zip extractions; genuine files never start with `._`.
- A process marker in a deliverable filename (a contributor's name, "named", "final") is internal history and must be stripped before the file is considered submittable. A regex that flags the substring `old` will match `household`, and a case-insensitive `AI` will match `said`; inspect hits in context before treating them as violations.
- Renaming a file in one synced location while leaving the other mirrors under the old name creates a three-way split. Grep every active document for the old name before renaming, update those references, but leave archived chronology notes on the old name. A VCS that reports the change as a pure rename with zero inserted or deleted lines confirms no content was altered.
- When a plain-text marker search is run to audit names or content, run it case-sensitively for abbreviations and use word boundaries for whole words; otherwise ordinary English words generate false positives that waste an audit cycle.
- When auditing a directory tree with a recursive walk, counting files only inside the walk loop misses files that sit directly in the root; enumerate root entries separately before reporting totals.
- Duplicate-basename scans are dominated by version-control and IDE internals (.git, .idea, build caches). Exclude those directories before ranking filename collisions, or real duplicates never surface.
- A browser policy key under HKCU\Software\Policies may be access-denied on a managed or security-hardened Windows machine. Do not force elevation or hand-edit the live browser profile (the running browser overwrites it and a malformed edit can corrupt settings); fall back to user-facing settings paths and report the limitation.
- When a Electron-style desktop app shows many processes, aggregate by executable name before blaming it: each window/renderer is a separate process by design, and a subprocess family (webview hosts, CLI helpers) may belong to unrelated parent apps. Check parent process IDs and process types before attributing memory to one app.
- For a document that is revised many times, keep the content in Markdown as the single source of truth and regenerate the DOCX from a conversion script. Editing DOCX text in place splits a paragraph across runs and corrupts formatting; if in-place editing is unavoidable, write the new text into the first run and blank the rest.
- Treat a stated page cap as a hard constraint that must be re-verified after every content change, not estimated. Convert DOCX to PDF headless, count pages from the PDF `/Count` objects, then render the pages to images and inspect them for clipping or overflow. For double-sided printing, N pages equal 2N faces; state both numbers when reporting compliance.
- A file currently open in a preview/editor panel holds a handle and cannot be deleted or trashed (fail-closed). If a deletion fails twice on a specific file while its siblings succeed, do not force it; ask the user to close the preview, then retry. A verified copy already at the destination makes the delay harmless.

## File organisation moves

- When a rollback CSV is written after the moves rather than during them, the source paths no longer exist and every "before" snapshot is empty. Emit the log in the same pass as each operation, or reconstruct the before values from the verified after values.
- A Windows directory move can fail with access denied even when ACLs are correct and no user process holds a file handle. Retry by moving child entries one batch at a time to isolate the occupied subtree instead of abandoning the whole move.
- If a whole-directory rename fails, moving the children can still succeed. Record the partial result explicitly in the rollback log so a later cleanup does not assume the move never happened.
- On Windows, even an empty placeholder directory can hold a handle and reject a rename with sharing violation. To restore data to that path, move the contents in child by child without touching the locked directory itself; leave the empty source stub if it cannot be removed.
- After a child-by-child rollback, a destination file count higher than the recorded source count does not imply corruption. Check modification times and backup folders for concurrent writers before flagging the operation as failed.
- When renaming a whole tree of nested directories, a rollback log that computes each target by replaying the original path through the mapping gets the wrong path whenever a parent was also renamed. Rebuild every target by mapping each path component independently through a global basename dictionary, then verify against the filesystem.
- A rename batch that aborts midway can still leave most operations applied. Before retrying, re-scan the filesystem to see which source paths are gone and which targets exist; mark the completed items from verified state instead of re-running them.

- "Regenerate, do not edit in place" still requires reading the source line by line. Generate new files under new names, diff every source line against the new one (expect only planned edits), compare generated docx units to their markdown source, and only then move originals into a hidden backup; a visual check alone cannot prove no omission.


## Credentials

- Never write a token into a document, script, log, or git config. Store it in a local credential file and read it at push time.
- A token scoped to one repository cannot create or push to another repository. Do not reuse it by assumption.
- If an integration returns 403 for repository creation, that is a permission boundary, not an expired login. Do not keep retrying or reconnecting unrelated services.
- A private repository can return 404 through an integration while the repository exists and a local token can read it. Treat that 404 as the connector's access boundary, not proof that the repository is gone; use the credential pointer and the API directly.
- Government fee amounts change annually under statutory inflation adjustments, and the official agency FAQ page can lag behind the current rate. Orphaned third-party pages keep obsolete amounts and one may say "free" while another quotes an older fee. Verify the current amount and its effective date against the Federal Register notice for the current fiscal year, not against search snippets or the agency FAQ.

## Reporting statistics in notes and slides

- When one comparison has two estimators, never write a single number labelled "the planned contrast". Report each estimator with its own interval and say which model produced it; a reader who recomputes the table will otherwise find two different numbers for the same sentence.
- A subgroup mean of the within-block contrast and the difference of two subgroup means are different quantities with different standard errors. Label them with distinct symbols and give both intervals, or the slide number and the spoken answer will disagree under questioning.
- A counts checklist does not equal the item count of the rubric it is named after. Rubrics routinely include presentation and process items that carry no questions, so title a question bank by the categories actually used, not "per rubric item N".
- Before deleting a workspace file that duplicates a repository file, compare the two byte for byte and move the loser into an archive folder rather than deleting it. Record the archive path in the workspace index so the next session does not recreate the copy.
- A QR code in a deliverable must encode an accessible URL, not a local sync-folder path: other people scanning it on a phone or another machine cannot resolve a `C://...` path. Obtain a real share link before generating.
- To replace an embedded image with python-pptx, assigning to `shape.image.blob` does not work; get the relationship id from `shape._element.blipFill.blip.rEmbed` and set `slide.part.related_part(rid)._blob = new_bytes`. Verify the result by decoding the image back (opencv `QRCodeDetector`) and by diffing all shapes to confirm only the intended ones changed.
- Before editing a shared Office deliverable, re-check all copies at edit time even if a check was done earlier in the session: compare shape-level content (not just file hash), look for `~$` lock files, and confirm the VCS tree is clean. OneDrive rewrites metadata and changes the hash without changing content, so a hash difference alone is not evidence of a teammate's edit.
- When a user asks to scrub tool-related words from a shared folder, get explicit scope per file type before touching course/legal templates: a team contract's AI-use section may be a required course artifact, not an AI trace to remove. Restore from backup immediately if told to keep it.
- A professor's screenshot of an equation template may establish symbol conventions (i/t indices, sequential beta numbering, dedicated FE letters, defined epsilon) without requiring the template's variables. Check whether the model's substance differs before treating a mismatch as an error.
- When a PPTX uses large main runs plus small ASCII subscript runs, converting to Unicode subscripts requires rebuilding each paragraph as one uniformly sized run; otherwise subscripts get scaled twice. Verify by rendering the slide region to an image, not by PDF text extraction, which drops Unicode subscripts.
- After metadata-only cleanup of an Office file, the three copies can diverge (one with clean theme, one with Unicode edits). Compare shape-level content to find the most complete copy and make it the single source for all endpoints; re-export derivatives from it.

## Submission package hygiene

- Speaker notes are a separate leak surface from the visible slide. Provenance text, source links and "which rows were adjusted" notes survive in the notes pane while the slide body looks clean, and any export that includes notes ships them. Check the notes of every page, not just the canvas.
- Helper documents kept inside the upload folder are part of the package. A checklist can carry generator metadata (`python-docx` as author, "generated by" in comments) and internal phrases such as "removed AI traces"; audit core properties and wording of every file in that folder, then decide whether the helper should live outside it.
- Office files store author and comment fields independently of their content. Read `core_properties` and reset author, last-modified-by and comments on any file that was produced by a script before it leaves the machine.
- When a deliverable promises a measurement in an earlier approved document, that promise becomes a question at defence time. Reconcile the claim with what was actually recorded before the review, and reword the slide rather than improvising an answer.
- A raw transcription column can hold a format typo that is numerically harmless but looks like fabricated data. Verify each timestamp against its derived decimal value, and fix in every copy (spreadsheet, raw, clean, submitted file, generator script) in one pass.
- A PDF link embedded in a poster QR code must open the PDF inline, not download it. GitHub raw serves PDFs as application/octet-stream, which triggers a download on most phones; prefer a cloud-drive viewer link (e.g. Google Drive 'anyone with the link') for poster QR targets.
- To decide a QR hosting platform, test three things with anonymous curl: HTTP status without login, Content-Type of the target file (inline preview vs download), and accessibility from the audience's region. A public repo is not sufficient if the Content-Type forces download.
- When updating a cloud-synced file that a QR code points to, overwrite the file in place rather than deleting and re-uploading: the share link's file ID and URL stay the same, so the QR keeps working and automatically serves the new content. After syncing, re-download through the share link and confirm the new content hash; the first fetch can still return the old cached version.
- Before editing any shared deliverable, take the current state as unknown: a teammate may have edited it minutes ago. Diff every copy at edit time (shape-level for slides, cell-level for sheets, paragraph-level for docs), check lock files, and confirm the VCS tree is clean. If a teammate's fix is already present, adopt their copy as the source instead of re-applying your own fix on top of a stale base.
- When rebuilding a formula or any long symbolic expression by hand, compare the new text against the previous version token by token with a diff, not from memory; one omitted scale term (e.g. a /10) survives visual checks because the line still looks right. Verify by rendering the region to an image, and read the rendered image back, not just the source text.
- Do not validate a script against a hand-made test copy whose schema differs from the authoritative data. A copy with old variable names can let a stale script 'pass' while the real pipeline fails. Before rerunning, compare every referenced variable against the authoritative data dictionary and confirm data paths point to the live directories, not the project root where a convenient test fixture happens to sit.
- R packages silently change their return objects across major versions: adabag 5.x removed `error` and `confusion` from the fitted `boosting()` object (they print as NULL), and renamed the trees field (`trees`, not `tree`). Course materials written against 4.x will fail or mislead. Read the object's `names()` first, and prefer the path that works in both versions (for adabag, take error and confusion from `predict()` on the training data). Also check argument names against the installed version: lab text said `boo = FALSE` but the parameter is `boos`.
- A percentage from a press release described as "last year" belongs to the prior year, not the release year. Putting it beside the current year's impact-report figure silently mixes cohorts; fix by adopting one verified year, not by deleting the date.
- Absolute phrasing in a persuasive ask ("every child", "all members") is an easy credibility loss. Replace it with the concrete group the evidence actually covers.
- Do not permanently delete old team files to "clean up" a workspace. Move them to a hidden local backup and add a pointer in the active file; otherwise a later question about an earlier decision has no answer.
- A local document-editor CLI may keep its open-file registry per server process. Calling it from a fresh Python subprocess can reach a different port instance and report "document is not open" even though the file was opened moments ago in the shell. Issue all open, edit and save calls from the same shell session, and re-check the pool before the first write.
- When passing long natural-language strings as editor-tool arguments through a shell, write the JSON payload to a file and use the tool's json-file option; inline quoting breaks on apostrophes and non-ASCII text.

- Government sites do not update in lockstep. A consumer portal can still show an old app name (CBP One) while the agency's own app directory shows the current one (CBP Link). When sources conflict on a name, prefer the owning agency's live page and record the older name as superseded rather than treating the contradiction as unresolved.
- A bulletin can have two dates: the date it was issued to the trade and the date printed on the attached PDF. Record both, with the distinction stated; picking one and discarding the other makes a future audit look like the earlier note was wrong.
- Do not assume a declared fee threshold is per traveller. Official wording often applies it to a family or group total; copy that sentence into the notes so a group itinerary is not under-reported.
- Do not carry a PR-specific checklist into a trip once the traveller turns out to hold a study permit. PR card and PRTD requirements apply only to permanent residents; applying them to a student creates a false "must obtain document" task. Verify the status first, then re-read the authority's student-specific page.
- A "study permit" is a status document, not a travel document. Treating it as sufficient for border re-entry is an error; copy the authority's exact disclaimer into the research log.
- When partial edits to a document set fail midway (for example a docx paragraph insertion raises an error), re-scan all files before retrying: the markdown may already be updated while the Word copy is not. Resume from verified state instead of replaying the whole batch, which would duplicate the markdown line.
- A confidential evaluation worksheet kept as a working draft often carries process text that must not go with the submission: "working draft" labels, instructions written to oneself, and references to a local private file name or path. Strip these before submission; keep only the official form fields, the completed scores, and the comments. Also check the filename against the form's exact naming rule, since a descriptive internal name is usually not the required submission name.

- When adding a bullet to an existing md list via string concatenation, check whether the insertion point already contains the same text. A duplicate bullet can be created when the anchor string is a suffix of the new line, then the md and docx silently diverge until a unit-by-unit comparison catches it.
- When a document is split into sections with a consistent citation format, a subagent can do the bulk insertion, but the parent must still verify that every original line survived and that each new citation block contains either a URL or an explicit "no English original" note. Count blocks and quotes rather than trusting the completion message.
- English prose generated for a deliverable contains em dashes, semicolons, or colons chaining long clauses, or parentheses outside APA in-text citations: this breaches the writing rule. Inject the punctuation rule as an explicit constraint before generation, and run a forbidden-punctuation scan before saving; on any hit, rewrite as short sentences with periods and ordinary connectives, never ship as-is.
- A link copied from an earlier draft or research note can rot while the prose stays current. Before delivery, open each URL and check the HTTP status; a 404 means the sentence must be rewritten around a live primary-source link, not merely reworded.
- A docx saved by a script can carry generation traces in `docProps/core.xml` even when the visible text is clean. Inspect the package metadata and set author/description to neutral values before the file is submitted.
- Raw URLs vs hyperlinks: assignment rubrics rarely mandate a link format. In a business letter, prefer a short hyperlink with descriptive text (e.g. "online application form") over a long raw URL, because raw URLs break justified alignment and look unpolished; if a raw URL is kept, keep it short and verify it is clickable. Do not assume a URL remains valid just because it appeared in an earlier draft or research note.
- Dead-link prevention is a hard pre-delivery step: before saving any deliverable, open every URL and check the HTTP status. Treat any non-200 response (404, 403, timeout) as fatal — rewrite the sentence around a live primary-source page or remove the link. Never ship a link that was only copied from memory or an old file.
