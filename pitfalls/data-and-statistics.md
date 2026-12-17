# Pitfalls: Data, code, and statistics

Split from the repository-root PITFALLS.md on 2026-12-17; that file is now a symptom index only. Append new entries to the matching topic file here, not to the root file. Keep entries short, factual, and general: no project names, no machine paths, no token values.

## Data and code

- A rename that relies on word boundaries can miss variables with a prefix. After renaming, grep the old name with the prefix included to confirm zero residue.
- Lags must be computed before merging datasets. Computing them after a merge lets a missing outcome in one year erase the next year's lag.
- Rebuilding a script that produces a hand-formatted table will erase the manual formatting. Save a copy before rerun, then restore it.
- A rerun can silently leave every winsorization replacement at zero real changes. Verify actual changes were made, not just that the code ran.
- A command that prints "already numeric; no replace" is doing nothing. Delete it rather than leaving it in the log.
- A verification flag that is logically identical to an existing missingness check is dead code. Prove the identity, then remove it.
- Do not judge file versions by name or timestamp. Compare content; two copies with the same name can differ.
- Appending rows to a shared table one entry at a time once left duplicate rows and a missing row in the same file. The verification rule is in AUDIT checklist item 10.
- A zero hit in the master log once led to a false "untraceable" verdict; the number was in an auxiliary checking script's output. Source-tier rule is in AUDIT checklist item 23.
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
- When a results table uses a denominator larger than the number of items actually analysed, name the extra items. Otherwise counts that should sum to the analysed set look impossible.
- A reporting tier defined in prose with one threshold but implemented with another mislabels results. Keep the code constant, the README, the method note and the sample results on one value.

## Duplicate summarize before locals (2026-12-09)
A loud `summarize, detail` followed immediately by a quiet twin `summarize, detail` before reading r() into locals is redundant: r() persists across both calls, so the second run only burns log lines. Pick one: loud (auditable output) then locals, or quiet only. Found via per-line audit of a figure histogram block; the same file's other winsor blocks used the correct single-quiet pattern, so it was an isolated defensive-writing leftover.

## Counter-based loops cannot be unrolled into copy-paste style (2026-12-09)
When deciding whether a foreach can become naive repeated blocks, check for cross-iteration state. A pure loop body (regress + store + display) unrolls cleanly into N copy-paste segments when the downstream table already lists N explicit names. A counter loop (add to local if condition, nested guards) cannot: unrolling means either 23 guarded counter increments (harder to read than the loop) or replacing code counting with manual log reading, which weakens provenance. Counters are essential complexity, not style flourish.

## Stata omission notes can contradict the printed coefficient table (2026-12-10)
In `xtpcse` with AR1 and panel gaps, the log printed `note: X omitted because of collinearity` for two trend interactions while the same block's coefficient table dropped a year indicator and only one of those trends (the other carried a printed z-statistic), and the header coefficient count matched the table, not the notes. When notes and table conflict, trust the table — an omitted term cannot have a printed standard error — and settle the true omission set numerically: rebuild the design matrix from the data, compute rank and the null-space basis, and match each null vector to a structural story (e.g. a single-observation unit whose slope equals its own dummy; a year-dummy set whose linear-in-year component equals the sum of unit trends plus the constant). The estimator's choice of which redundant indicator to drop is a pivot choice, not evidence about that specific year — do not write prose that invents a local mechanism (such as "other units' effects span that year") for a drop that is really a global redundancy. A direct reproduction isolates the source: the same-specification OLS prints both trend omissions, while `xtpcse`'s final table and `e(b)` retain the second trend. `xtpcse.ado` runs an initial `_regress` with `noheader notable` before rho estimation and the Prais-Winsten transformation; the posted estimates come from a later regression. The header notes therefore belong to the initialization parameterization, not the posted model. Check `e(b)` column names and the estimated coefficient count before treating the note as a model error.

## Extended macro functions in figure code (2026-12-11)
`local xt : variable label var` and graph `name()` options read variable labels into axis titles and register graphs for combine. They sit outside a strict analysis whitelist but belong to the presentation layer; when a layered ruling exists (analysis from course sources, display from cheat sheets), document them in the conventions file's exception table instead of deleting or refactoring. Same for hardcoding a fixed entity list as a local when a figure needs that exact set: it is more student-readable than levelsof plus a loop and removes a magic count constant.

## Rollback logs need sequence integrity, not just column checks (2026-12-17)

A cleanup rollback CSV passed a column-count check and was reported as fully valid. Independent review found a gap in the sequence numbers, a repeated number, and rows whose numeric fields were blank or filled with stray spaces. Fix: validate three separate properties, field count per row, sequence uniqueness, and sequence continuity. A row count plus column count proves nothing about ordering.
