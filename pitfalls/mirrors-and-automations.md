# Pitfalls: Mirrors, automations, and skill installs

Split from the repository-root PITFALLS.md on 2026-12-17; that file is now a symptom index only. Append new entries to the matching topic file here, not to the root file. Keep entries short, factual, and general: no project names, no machine paths, no token values.

## Token-saving skills measured on agent work, not chat benchmarks (2026-12-12)
Third-party benchmarks (Code-Compression Bench, 100 SWE-bench tasks, one model and agent throughout) put output-compression skills at high-single-digit to ~19% savings per successful task, not the 65% quoted in chat-Q&A scenarios; one test saw code-heavy output grow 15-19% because the style rules themselves eat input tokens. Agent work burns tokens mainly on the inbound side (tool outputs, files, JSON), so compress inbound first and treat output-style skills as optional garnish. When evaluating any token-saving tool, ask which side of the bill it touches before trusting its headline number.

## Unattended automations must not write to external mirrors (2026-12-13)
A scheduled integrity check was given a repair loop that included uploading rebuilt mirrors to a remote knowledge base. When its duplicate strategy was refused, the run fell back to a save-as path that created timestamp-suffixed entries instead of replacing, leaving residue that only a human could remove because the service exposes no delete API. The suffix decoded to the exact automation window, which is how the source was identified. Rules: scheduled jobs and background checks are detection only, never call create/add/delete on an external store; a refused replace means stop and report, never downgrade to save-as or retry under a new name; and a local consistency script that never reads the remote cannot see remote residue, so remote duplicate scanning must be a separate explicit check. When naming a duplicate strategy in any automation, state the hard constraint in the prompt itself, not only in a shared skill file that the automation may not load.

## Batch-installing marketplace skills: search and install one name at a time (2026-12-14)
A single install call with several skill names can refuse most of them with "not in the marketplace catalog" even though an earlier search returned those exact names. The search result is a candidate list, not a guarantee that the install endpoint will accept every name in the same batch. The reliable sequence is search, then immediately install one name, then repeat search and install for the next name. Names that fail in a batch can succeed when installed individually after a fresh search. Verify the outcome with the installed-skills list instead of trusting the batch status, because a mixed result can show installed and refused entries in one response.

## REPLACE replaces only inside the target folder, not across folders (2026-12-16)

A mirror was uploaded with REPLACE into a library root and then moved into its proper folder. The folder already held an older copy of the same name. The move did not overwrite it. It created a second entry with a timestamp suffix, and the service exposes no delete API, so the residue had to be removed by hand. Root cause: REPLACE match is scoped to the folder you upload into. A same-name entry in another folder counts as a different item, and a later move is not a replace. Fix: upload with REPLACE directly into the final folder id in one step. Never upload to a root and move afterwards. After any upload, list the target folder itself and confirm one entry of the exact name with the expected byte size, not just the library root. When residue already exists, replace the canonical name in place and report the suffixed copy for manual removal instead of renaming or re-uploading it under a new name.

## Knowledge-base search does not search mirror content (2026-12-17)

While verifying that a fresh preferences mirror was recallable, the knowledge-base search tool returned empty for a phrase that was verbatim inside the mirror. Its scope is library names, descriptions, and creator nicknames, not entry content. A correct mirror therefore looks missing and can trigger a false re-upload. Fix: content recall checks use the chunk-level content search with explicit knowledge base ids, and an empty result on a fresh upload is retested against parse state before concluding anything about the library.

## One mirror family must live in exactly one knowledge base (2026-12-18)

The same `AGENTKB_*` mirror set was found both in the designated library folder and at the root of the methods library, so two readable copies could drift independently. Fix: the README mirror table is the only placement authority. Confirm the target knowledge base and folder from that table before uploading, and when a duplicate is suspected, list both libraries instead of only the intended one. Copies in the wrong library need manual deletion in the client, because the connector has no delete call.

## A control separated from its trigger has no execution evidence (2026-12-18)

> 已转化：KB_RITUAL_SKILL.md 将症状检索与日志写入合并为同一前置动作，并在交付前固定调用 `05_agent_evals/run_evals.py`。

A mandatory pre-action lookup kept its logging instruction in a different section, and a later audit found zero hook records. Three delivery-check scripts also had fixture results but no fixed invocation route in the delivery checklist. Fix: keep the trigger, lookup, and log write in one atomic instruction; a control without its required log line is incomplete. Put the checker command at the delivery checkpoint and record PASS/FAIL/SKIP results. Audit controls by execution evidence, not by the existence of a rule or script.
