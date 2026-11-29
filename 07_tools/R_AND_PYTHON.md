# R and Python Working Conventions

Reusable workflow rules for analysis scripts that must be reproduced, audited, or explained by a person. Concrete failure cases live in `03_pitfalls/PITFALLS.md`; this file states the workflow around them. Stata-specific material stays in `04_stata/`.

## Layout and paths

- Keep raw inputs, scripts, logs, tables, and figures in fixed plain-named folders. A teammate should be able to clone the repository and rebuild every result from the raw files.
- A submission copy reads its data by relative filename from the same folder. It must not depend on the repository's internal directory layout or an absolute path from the machine that built it.
- Run from the shared project location so any path recorded in a log makes sense to the reader. A path that only exists on one machine turns a log into a private note.
- Keep one master log for the whole chain. Per-file logs create page-count problems and inconsistent numbers.

## Reproducibility

- Fix the random seed and the call order before comparing two runs. Unrolling a loop into repeated blocks changes neither when the seed and call order stay the same, so prove the outputs match before keeping a style-only rewrite.
- Rebuild the whole chain from raw inputs when any script changes. A change near the start can alter files much later, and only a full run shows it.
- A clean exit code is not success. Scan the log for error codes, warnings, commands that did nothing, and the expected output files.
- Validate against the authoritative data dictionary, not a hand-made test copy. A fixture with old variable names can let a stale script pass while the real chain fails.
- Report two invariant sets after an audit-driven change: statistics such as coefficients, p-values, intervals, and key columns such as identifiers and treatment labels. If only a display label moved, say that explicitly instead of claiming everything is identical.
- Judge a number's provenance by source tier: the master log is strong evidence, an independent check script's output is medium, and a one-off recalculation recorded in an audit note is weak but acceptable. Zero hits in the master log alone do not prove a number has no source.

## Data handling

- Compute lags before merging datasets. Computing them after a merge lets a missing outcome in one period erase the next period's lag.
- Convert a logical response to a factor before fitting a classification model, or the call silently fits regression and returns no error rate or confusion matrix.
- Keep missingness definitions consistent across the chain. A value that is dropped in one step and imputed in another will not survive a denominator check.
- Keep data-provenance notes about artificially created rows out of deliverables; see `00_preferences/PREFERENCES.md`. If a conclusion depends on such rows, remove them and rerun before presenting it as a finding.

## Output and audit

- Render Office and PDF deliverables and inspect them. Text extraction alone misses layout, clipping, and overlap.
- Reset author, last-modified-by, and comments in the file properties of anything produced by a script.
- Diff a revised document by shape ID or cell, not by file hash alone. A cloud client can rewrite metadata without changing a word, and a single hash cannot tell which case it is.
- Scan for process metadata with word-boundary matching and case sensitivity, and include table text. Case-insensitive two-letter matches hit ordinary words and waste an audit cycle.
- When a deliverable is rebuilt from another version, state which parts are inherited and which are overwritten before editing.

## Pipe operator in R

- When generating or rewriting R code, use the base pipe `|>` only. Do not introduce the magrittr `%>%`, even when source code nearby uses it.
- Supplied assignment prompt text is verbatim source. Do not edit it, including any `%>%` it already contains. Apply the rule only to code you generate yourself.

## Tool notes

- R: a bare `====` divider is parsed as chained comparison and halts the script. Prefix every divider with the comment marker before joining source files.
- R: an interpreter can crash in inline mode and run the same code from a script file. Change the execution mode before deciding the code is broken.
- R: a command that prints "already numeric; no replace" is doing nothing. Delete it rather than leaving it in the log.
- Python: openpyxl leaves formula caches empty after writing a formula. Excel recomputes on open; this is not data loss.
- Python: python-docx cannot see an automatic table of contents through `paragraphs` or `tables`. Unpack `word/document.xml` and look for `w:sdt` and the TOC field code.
- Python: when editing a paragraph's text, write the new text into the first run and blank the rest, or the paragraph splits across runs and formatting breaks.
- Python: a new run needs an explicit font name and size, otherwise it inherits the document default and silently changes the layout.
- Python: to replace an embedded image, get the relationship id from the shape and set the related part's blob. Assigning to the image blob property does not work.
- Cross-shell: a file written under a POSIX `/tmp` may be invisible to a native Windows tool. Use the working directory or another path both programs resolve.

## python-pptx 代理对象身份比较陷阱

- `paragraph.runs` 每次访问都返回新建的 `_Run` 代理列表，`r is para.runs[0]` 恒为 False。按身份比较判断"是否第一个 run"会让文字替换静默失效——脚本正常退出、不保存报错，只有重新 dump 单元格文本才能发现没改成功。
- 正确写法：`for i, r in enumerate(para.runs): if i == 0: r.text = ...`。凡对 python-pptx（及同类 ORM/代理封装）做"改第一个元素"操作，一律用索引，不用身份比较。
- 批量替换表格单元格文字后，必须重新打开文件 dump 全部目标单元格文本做回读验证，不能只信脚本退出码。
- 同一段落要"用新句替换旧句"时，若代码是追加新 run 而不是改第一个 run，旧句不会消失，最终整段读起来是旧句+新句拼在一起。改写一律走"第一个 run 写新文本、其余 run 从 XML 删除"，改完 dump 段落全文确认只出现一次；不能只在末尾加 run 了事。
- 表格单元格同样可能含多个 run（排版过的文档常见）。覆盖单元格文字要清掉多余 run，否则旧内容残留。回读时逐格 dump `cell.text`，不要用文件哈希或脚本退出码判断是否改对。
