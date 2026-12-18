# Pitfalls: Files, cloud sync, and versioning

Split from the repository-root PITFALLS.md on 2026-12-17; that file is now a symptom index only. Append new entries to the matching topic file here, not to the root file. Keep entries short, factual, and general: no project names, no machine paths, no token values.

## Cloud-synced working files

> 已升格：PREFERENCES.md「High-frequency prevention rules」（2026-12-17）——改前先存本机快照，改后按内容哈希验证。回归脚本：reusable-scripts `05_agent_evals/snapshot_guard.py`。

- A deliverable can acquire a footnote or legend that leaks internal data provenance after a teammate edits it. Scan the rendered text of every submission artifact (slides, Word, PDF), not just the CSV, repository, and markdown files, for provenance terms before declaring a submission ready.
- When asked to delete a cloud-synced file, the recycle-bin APIs may be blocked by the tool sandbox. Moving the file out of the shared folder to a local backup directory achieves the same visible result and is reversible; state clearly that it was moved, not destroyed.
- Before editing a shared speaking script, check every teammate-authored document's modification time and content snapshot. Merge new material by appending and verify the original sections byte-for-byte afterwards, so the other author's sections stay untouched.

- A cloud client can pull an older server copy over a freshly rebuilt local file. Rebuild from the single source of truth, then verify the synced copy by comparing content field by field, not by trusting the timestamp. An older file can carry a newer modification time after a rollback.
- A single post-write check is not proof of sync. Poll the file at intervals and compare both content and modification time across several reads. Stop only when both stay constant.
- The sync client diagnostics expose pending upload and download counts and a conflict-handled count. Zero pending changes means the client has accepted the local write. A nonzero conflict count points to another device or version fighting the same file. Tell the user to check other signed-in devices rather than assuming the local write is safe.
- A file attribute that changes from a cloud placeholder to a full local file means the local copy is no longer on-demand. That change lowers rollback risk and is worth recording when diagnosing repeated rollbacks.
- A file shared by link must be edited in place, at the same path, so the link survives. Before concluding that a cloud view overwrote the local file, read the local bytes first. A stale web view is usually cache, not an overwrite.
- A cloud client can transparently rewrite Office files after a copy: the md5 is correct immediately, then changes a few seconds later while the content stays identical. When two mirrors disagree only on Office-file md5, re-read the content fields (text, shape count, table values) instead of assuming corruption. Verify at two time points to distinguish a background rewrite from a real overwrite.
- For Office files that a cloud drive rewrites, md5 is not a usable equality test between mirrors. Compare the OOXML package part by part instead: open each file as a zip, hash every part, and diff the part-name sets and per-part hashes. A rewrite typically adds `customXml/*` items and changes only `[Content_Types].xml`, `_rels/.rels`, and `ppt/_rels/presentation.xml.rels`, while `ppt/slides/*`, media, and themes stay byte-identical. Declare the copies content-identical when all slide/media/theme parts match, and report the metadata-only differences rather than quoting a mismatched md5 as if it proved corruption.
- A synced `.gdoc`/`.gslides` shortcut can be a tiny local placeholder (e.g. 187 bytes) whose bytes cannot be read by normal file APIs ("function incorrect" / "invalid request"), even though Explorer lists a recent modification time. Treat it as a cloud pointer, not a readable local copy; a timestamp change proves only sync metadata changed, not that a teammate changed the document content. Do not claim to have checked the document updates from the placeholder alone.
- Keep the authoritative long log in one designated folder and delete scratch run logs from the working root. Duplicated logs with generic names are ambiguous about which one is current and are safe to remove once the canonical log is confirmed.

## File organisation moves

- When a rollback CSV is written after the moves rather than during them, the source paths no longer exist and every "before" snapshot is empty. Emit the log in the same pass as each operation, or reconstruct the before values from the verified after values.
- A Windows directory move can fail with access denied even when ACLs are correct and no user process holds a file handle. Retry by moving child entries one batch at a time to isolate the occupied subtree instead of abandoning the whole move.
- If a whole-directory rename fails, moving the children can still succeed. Record the partial result explicitly in the rollback log so a later cleanup does not assume the move never happened.
- On Windows, even an empty placeholder directory can hold a handle and reject a rename with sharing violation. To restore data to that path, move the contents in child by child without touching the locked directory itself; leave the empty source stub if it cannot be removed.
- After a child-by-child rollback, a destination file count higher than the recorded source count does not imply corruption. Check modification times and backup folders for concurrent writers before flagging the operation as failed.
- When renaming a whole tree of nested directories, a rollback log that computes each target by replaying the original path through the mapping gets the wrong path whenever a parent was also renamed. Rebuild every target by mapping each path component independently through a global basename dictionary, then verify against the filesystem.
- A rename batch that aborts midway can still leave most operations applied. Before retrying, re-scan the filesystem to see which source paths are gone and which targets exist; mark the completed items from verified state instead of re-running them.

- "Regenerate, do not edit in place" still requires reading the source line by line. Generate new files under new names, diff every source line against the new one (expect only planned edits), compare generated docx units to their markdown source, and only then move originals into a hidden backup; a visual check alone cannot prove no omission.

## In-place overwrite for cloud-synced on-demand files (2026-12-10)
A cloud-sync folder using on-demand placeholders (e.g. ReparsePoint stubs) binds per-file share links to the cloud item ID, not the path. Rewriting such a file with a temp-file-then-`os.replace` (or delete-then-copy) destroys the original entry: the client re-hydrates a brand-new item, the old share link still points at the deleted item, and collaborators with file-level access get "no access". Folder-level sharing survives, so the failure looks intermittent. The fix is to write bytes in place — `open(target, "wb").write(data)` keeps the item ID, the placeholder, and the share link intact. Apply the same rule to derived outputs (e.g. converting a docx to pdf into the same folder): write to the target path in place instead of copying over it after deleting. Local-only files outside the sync root are unaffected.
- A local skill copy made with `cp` from the working tree right after an edit can hash differently from the authoritative blob even after CR stripping: the working-tree file still carries the pre-commit line endings while the committed blob is normalised. The reliable sequence is commit and push first, then overwrite the local copy with `git show origin/main:<file>` and compare; do not compare a cp-made copy against the blob. Verified 2026-12-10: cp copy afac5bdc vs blob 3595c6aa, overwritten copy matches.

## Re-fetch immediately before final sync verification (2026-12-13)
During a multi-device deployment, another session can push new commits while the local clones, skill copy, and ima mirrors are being rebuilt. A check that passed earlier in the same turn then fails because the remote advanced; rebuilding from the stale local HEAD silently deploys old rules. Pull or fetch again after the last upload, compare HEAD with origin/main, redeploy the skill copy and rebuild mirrors if the remote moved, then run the full check again. Only the final check counts. If a REPLACE upload used the wrong folder, verify with a folder-scoped listing, not just the library root: the same file name can exist in both places with different content. Treat the folder copy as the one users browse.

## Empty-shell deletion needs a later re-check (2026-12-17)

A directory recorded as an empty shell and successfully removed reappeared hours later with new files written by a different work session. The removal was correct at the time; the later claim that only the expected directories remained was wrong. Fix: re-verify the path after a session boundary, and report directory inventory as observed at a timestamp rather than as a permanent state.

## Explain file-count growth from measured sources (2026-12-17)

A rise in file counts inside an inactive area was attributed to browser cache growth without inspection. Sampling by modification time and grouping by parent directory showed the new files were work artifacts from other sessions. Fix: before attributing growth, sample the newest files by timestamp and group them by parent directory. State the evidence with the claim, or label the cause unknown.

## Coverage by path and size is not proof of identical content (2026-12-17)

A duplicate scan marked one directory tree as a complete subset of another by comparing relative paths and byte sizes. Full hash comparison before deletion found several files with matching paths but different content, including files absent from the supposed master. Fix: treat path-and-size overlap as a screening signal only. Hash every file before deleting a directory as redundant, and rescue files that exist only in the copy.

> 已升格：PREFERENCES.md「High-frequency prevention rules」（2026-12-17）——版本与重复判断只比内容，不比名称、大小或时间戳。
