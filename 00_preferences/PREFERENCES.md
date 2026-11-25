# Global Preferences and Working Conventions

Extracted from user-level long-term memory. These apply across projects unless the user says otherwise in the current conversation.

## Workspace file governance

- Do not create a new markdown file for every small note. Prefer completing, changing, filling in, or trimming an existing file. Create a standalone file only when it is genuinely necessary.
- Present analysis and short copy-paste outputs directly in the conversation. Write to disk only when the content is long.
- Put the response to a user's task need in the conversation, not in a markdown file: requirement interpretation, reasoning, generation notes, situation notes, and meta commentary. Write it into a file only when the user explicitly asks for the deliverable to be a markdown file. On 2026-11-25 the user removed such passages from a guide and restated this rule.
- Before modifying any workspace file, check whether another member has contributed updates. Confirm before editing, so nobody's work is overwritten.

## Simulated data stays out of deliverables

- If a project's data include randomly generated or simulated values, keep that fact only in local WorkBuddy archives: a dedicated note under WorkbuddyWorkplace and the `.workbuddy/memory` log. Never write it into submissions, deliverables, or a GitHub repository.
- Treat all data as real data in anything external. Load values as recorded with no generated flag, and avoid "synthetic", "simulated", or "generated value" wording in documents. Do not point out which rows are simulated.
- In English progress or method notes, avoid "synthetic data", "generated value", and "simulated". A code check is just "ran end to end under R".
- Scan the repository for these terms before pushing and confirm a clean result.

## Team-facing document format

Team-shared documents must never be Markdown. Markdown is only for WorkBuddy work records, `.workbuddy/memory`, and AI synchronization. Anything a human teammate will edit, read, or share should be Word (.docx) or another native human-friendly format. Do not rebuild markdown skeletons for team sharing. This rule overrides any older habit of drafting an md skeleton first.

## English prose

Applies to any English body text that will be submitted, audited, or generated. It does not apply to explanatory notes or reasoning written in Chinese.

- Output English in ASCII. @ $ % and Arabic numerals are fine.
- Write connected short paragraphs. No bullet lists or numbered lists in the body.
- Register: everyday written English, halfway between academic and conversational.
- Short sentences, common words, one complete idea per sentence. Use technical terms where needed.
- Answer only what was asked. Stop when it is enough. Do not add background, scene-setting, or a closing summary for the reader.
- Facts come only from the material in the current context and verifiable sources. User-supplied content takes priority.
- Mark inference as inference. Leave gaps where evidence is absent. Do not silently change numbers, names, links, or premises the user has verified.
- Join sentences with periods and commas plus ordinary connectives. No em dashes, semicolons, or colons chaining long clauses.
- Use compounding hyphens normally.
- Parentheses only for APA in-text citations. Quotation marks only for verbatim source text.
- No metaphors, no stock phrases.
- After the English body, add a separate paragraph in Chinese explaining the generation logic. That paragraph is not part of the body.

## Local software paths

Applications installed by the user live in `D:\Program Files` by default. Do not look in `C:\Program Files` or `C:\Program Files (x86)`, and do not conclude software is missing because it is absent from PATH. Confirmed: R 4.5.2 at `D:\Program Files\R\R-4.5.2`, RStudio at `D:\Program Files\RStudio\rstudio.exe`. In Git Bash use `/d/Program Files/...` with quotes.

## Sync defaults

Never push to GitHub without an explicit instruction from the user. The default destination is the project's own local or OneDrive workspace. Ask before any external write.
