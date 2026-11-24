# Pitfalls and Corrections

Mistakes already paid for, written generally so a new project can avoid them. Keep entries short and factual. Strip project-specific names and numbers.

## Data and code

- A rename that relies on word boundaries can miss variables with a prefix. After renaming, grep the old name with the prefix included to confirm zero residue.
- Lags must be computed before merging datasets. Computing them after a merge lets a missing outcome in one year erase the next year's lag.
- Rebuilding a script that produces a hand-formatted table will erase the manual formatting. Save a copy before rerun, then restore it.
- A rerun can silently leave every winsorization replacement at zero real changes. Verify actual changes were made, not just that the code ran.
- A command that prints "already numeric; no replace" is doing nothing. Delete it rather than leaving it in the log.
- A verification flag that is logically identical to an existing missingness check is dead code. Prove the identity, then remove it.
- Do not judge file versions by name or timestamp. Compare content; two copies with the same name can differ.
- Appending rows to a shared table one entry at a time can leave duplicate rows and a missing row in the same file. After incremental edits, verify the total row count and key uniqueness, not just the rows just added.

## Logs and submission files

- A master script should open one log for the whole chain. Per-file logs create a page-count problem and inconsistent numbers.
- Ask what the actual page limit is before compressing a log. An assumed limit can waste a full round of work.
- Exported Word tables often need a manual row for fixed effects. Check the finished file, not the export command.
- Green or coloured borders in a generated table usually come from later manual saves, not from the export code. Inspect the saved file.
- A Byte Order Mark at the start of a text file can break submission parsing. Write plain ASCII when the target expects it.

## Writing and review

- Keyword scanning is not a comment audit. Read every comment verbatim, including trailing comments and split citations. Scanning produces both false positives and misses.
- Template residue is not an instruction. When a rubric still says an old topic, place the real result and do not reshape the research to match the stale wording.
- Do not write process metadata into a submission: no "this replaces the template wording", no tool names, no team decisions. A submission is a research report, not a reply to a rubric.
- "Missing reply" is not agreement. Ask again before treating a silence as consent.
- A conclusion that was retired stays retired. Remove it from active documents as well as code, or someone will revive it by mistake.

## Collaboration

- Give each contributor a distinct role. When one member has weak skills in an area, do not assign that area to them even as a "small" task. If they need to explain something, give them a read-only explanation card, not a coding task.
- Check whether another member edited a shared file before overwriting it.
- A private repository is accessible to any session authenticated to the same account. Discovery comes from a pointer in global memory, not from making the repository public.
- When one message names both a reference repository and a target project, confirm which object the action applies to. Reading notes from a repository is not permission to change that repository. Name the target before any destructive step.
- A remote-tracking ref edited by hand makes the working tree report a false lead. Judge sync state from a fresh fetch or the remote API, not from a locally edited tracking ref.

## Tooling and environment

- A token-shaped regex run over git history hits the SHAs inside tree and commit objects. Filter by object type first and scan file contents only, or real hits disappear in the noise.
- In a mixed shell setup, a path one program writes may not be readable by another. A temporary file written under a POSIX `/tmp` can be invisible to native Windows tools. Use the working directory or a path both programs resolve.
- An interpreter can crash in inline mode but run the same code from a script file. Switch the execution mode before deciding the code is broken.
- Office files are zip archives. When a dedicated library is missing, read the XML parts directly to inspect text, position, font size, and background. Do not assume the file cannot be audited.

## Credentials

- Never write a token into a document, script, log, or git config. Store it in a local credential file and read it at push time.
- A token scoped to one repository cannot create or push to another repository. Do not reuse it by assumption.
- If an integration returns 403 for repository creation, that is a permission boundary, not an expired login. Do not keep retrying or reconnecting unrelated services.
