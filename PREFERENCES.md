# Global Preferences and Working Conventions

Extracted from user-level long-term memory. These apply across projects unless the user says otherwise in the current conversation.

## Tables in generated content (2026-12-27)

- Default to no tables in any generated file, reply, or document. Use a table only when it is the best space-saving layout for the current display surface, or when the user explicitly asks for one.
- Reason: the user often reads on a phone, where tables clip or require horizontal scrolling.
- For new writing and edited sections, use lists or short paragraphs. Existing tables do not need retroactive conversion unless the file is being revised or audited, in which case convert redundant or clipping tables.

## 联网调研落盘（每次联网调研必须执行）

- 只要本轮做了联网调研，在进入成稿或引用前，必须同步写入一份本地调研记录。这是证据层，只存本地工作区，不进提交物或共享交付物。
- 记录四要素：逐字原文（英文引用块，不翻译不改写）、来源编号加 URL 加访问日期、三级标注（事实 / 推断 / 不确定）、事实边界与未决项。否定性断言要双向核实，来源到断言要有映射。
- 本地标"已核实"不等于交付物里有链接。成稿后逐条检查交付物本身是否含可点击 URL 且 HTTP 可访问；合并成员草稿时标记每条参考的来源层，标记只留本地。
- Search result summaries are leads only. Open the source page before asserting a claim, and never invent provider facts, dates, identifiers, or sources from memory. Keep unrelated entities and time windows separate; report empty or partial results by exact query scope and provider status. Separate returned facts from model interpretation, and do not call one page or sample complete unless the provider confirms it.
- 完整标准与执行入口：`general-reusable-knowledge` 仓库 `topics/audit-methodology.md` 第二十一节（2026-12-05 迁入）。本节与其互为入口，一处更新须同步另一处。
- 回填义务（2026-12-29 设）：本地记录只留逐字证据；结论、来源与分级在调研当轮回填 `web-research` 库对应主题文件，同主题并入既有文件并把被替换条目压成一行 superseded 指针，新主题建文件并同轮登记 README 目录。跨会话开工检索按「开工前先检索可复用资源」节先查内部库，避免同主题二次联网调研。

## 开工前先检索可复用资源（崭新或大工程任务必读）

- Set by the user on 2026-12-08. Before starting a genuinely new task or a large piece of work (a new tool, site, app, pipeline, or any multi-step build), search for existing solutions first instead of building from scratch.
- Check three layers in order: first the internal research stock — search ima with explicit `knowledge_base_ids` for WEBRES/GENKB entries on the topic and scan the web-research repo topic directory; on a hit, read the stored conclusions before any external search and only research the delta. Then installable or available skills in the current assistant environment (load the matching skill before doing the work), then mature GitHub projects that already solve the core problem (prefer maintained ones with recent commits and usable docs).
- Adopt an existing solution after a quick fit check on license, maintenance status, and match with the user's conventions; adapt rather than reinvent. Building from scratch is the fallback when nothing suitable exists, and that conclusion is stated in one line so the search is not repeated next session.
- Set by the user on 2026-12-08. If a large or brand-new task also needs professional judgment, deep research, or multi-role collaboration, search the assistant's expert and expert-team catalogue and present matching candidates for the user to pick from.
- Check the preset subagents available in the session as well. Propose an execution plan that names the chosen experts or subagents, states the expected token cost of each option, and gives one recommended best option with reasons. Wait for the user's choice before starting heavy external work.

## 演讲稿交付规则（每次生成/修改 speaker notes 必读）

- 标点、句长、补气、爆破音、肢体语言、便签排版、练习闭环的铁律见 `general-reusable-knowledge` 仓库 `topics/english-writing-and-humanizing.md` 第十二节；中文母语团队已具目标口语水平时的口径与分工见第十三节（2026-12-05 迁入）。
- 任何 speaker script、notecard、full script、delivery note 或口头 Q&A 备考笔记产出前，必须先读取这两节；口头演讲与书面报告的标点/句法规则不通用。

## Write back every lesson and every pitfall (mandatory)

- Whenever a pitfall is hit or a reusable lesson is learned during a task, write it into the matching file in this repository in the same session. Do not defer it, and do not wait for the user to ask. This applies to every session, not only audit work.
- Route by topic: naming/process markers and false-positive scans go to this repository's `pitfalls/` topic files (root `PITFALLS.md` is only the symptom index); sync and multi-mirror operations go to `GITHUB_AND_COLLABORATION.md`; tool quirks go to `pitfalls/tooling-and-environment.md`. General methods (writing, audit, design, R/Python, human signals, travel) go to `hansenlin05/general-reusable-knowledge` under `topics/`; the README routing table lists their homes. Append to an existing file rather than opening a new one. `04_stata/` 已删除；课程特定的 Stata 命令白名单不保留在此库，避免携带特定科目口径。
- Keep each entry short, factual, and general: strip project names, file paths, and dates unless the date fixes when a convention was established. If a lesson is project-specific, keep it in that project's own memory instead.
- Personal facts (devices, accounts, education, qualification status, stable preferences) are not shared-repository material. Store them in the private ima profile under `个人档案·敏感`, update the matching entry and its index in the same turn, and keep the injected user-level MEMORY.md to the index route only. Deliverables and GitHub clones never receive personal facts.
- After editing, commit and push in the same turn, then verify the remote SHA matches local HEAD and the working tree is clean.

## Delivery pre-check: four questions before handing over (2026-12-17)

Root cause of repeated user follow-up requests in long sessions: the delivered scope was narrower than the actual problem scope. Before writing the final delivery message, answer these four in the message itself (one line each); a question that cannot be answered means the check was not done, so do the check first:

1. **同类问题全量了吗** — the problem just fixed: do sibling files, sibling sections, or sibling repositories carry the same pattern? If yes, list them as fixed or as findings; do not leave them for the user to discover one by one.
2. **相邻面查过了吗** — every surface this change touches: routing tables, mirror mappings, cross-references, the sync check script, deployed copies. Name what was checked.
3. **已识别未执行清单给了吗** — findings made but deliberately not executed in this round, listed explicitly with a one-line reason, so the user can authorize them in one turn instead of asking for them across several.
4. **下一步路线给了吗** — the next improvement with an observable success criterion, so the user does not have to invent the direction.

When presenting options, pair the recommended incremental scope with an explicit "one-shot full scope" alternative and its cost, instead of leaving the deeper fix labelled as mid-term for the user to request separately.

## Workspace file governance

- Do not create a new markdown file for every small note. Prefer completing, changing, filling in, or trimming an existing file. Create a standalone file only when it is genuinely necessary.
- Present analysis and short copy-paste outputs directly in the conversation. Write to disk only when the content is long.
- Put the response to a user's task need in the conversation, not in a markdown file: requirement interpretation, reasoning, generation notes, situation notes, and meta commentary. Write it into a file only when the user explicitly asks for the deliverable to be a markdown file. On 2026-11-25 the user removed such passages from a guide and restated this rule.
- Before modifying any workspace file, check whether another member has contributed updates. Confirm before editing, so nobody's work is overwritten.
- Do not leave backup copies or checklist files in a shared workspace unless the user asks for them. The user removes these as unnecessary. Keep any safety copy in a local hidden backup folder instead, and do not recreate the shared files after deletion.

## Knowledge base classification

- A repository meant to hold reusable knowledge is classified by the use an entry serves and the content it contains, not by its source such as a course code or document type. A method belongs to the problem it solves.
- Names for general-purpose knowledge bases stay source-neutral. Do not put an institution, course, or other source prefix in the repository name.
- When the intended structure is not explicit, confirm source-based versus use-based grouping before building a large skeleton. A source-based first draft can require full reclassification.

## Simulated data stays out of deliverables

- If a project's data include randomly generated or simulated values, keep that fact only in local WorkBuddy archives: a dedicated note under WorkbuddyWorkplace and the `.workbuddy/memory` log. Never write it into submissions, deliverables, or a GitHub repository.
- Treat all data as real data in anything external. Load values as recorded with no generated flag, and avoid "synthetic", "simulated", or "generated value" wording in documents. Do not point out which rows are simulated.
- In English progress or method notes, avoid "synthetic data", "generated value", and "simulated". A code check is just "ran end to end under R".
- Scan the repository for these terms before pushing and confirm a clean result.

## AI provenance stays out of deliverables

- Keep any statement that a file, section, code, or text was AI-generated only in local WorkBuddy records. Do not write it into submissions, deliverables, or a GitHub repository.
- Do not name the tool, model, or generation step in deliverables, code comments, commit messages, README files, or slides. Commit messages describe the change in plain words.
- Scan both the working tree and git log for provenance markers before pushing. A clean working tree is not enough if the history names the generation process.

## Team-facing document format

Team-shared documents must never be Markdown. Markdown is only for WorkBuddy work records, `.workbuddy/memory`, and AI synchronization. Anything a human teammate will edit, read, or share should be Word (.docx) or another native human-friendly format. Do not rebuild markdown skeletons for team sharing. This rule overrides any older habit of drafting an md skeleton first.

## Plain language for analysis records and repository docs

- Set by the user on 2026-12-08. Analysis results and repository documentation are written for a non-specialist reader by default.
- Lead with the conclusion, then the evidence, then the limits. Explain each technical term at first use in words a general reader can follow. Keep formulas and test names in a separate method section.
- Apply the same standard to public repository descriptions, README files, method notes, and command output labels. Plain labels such as chance, hit rate, and gain replace jargon where the simple words say the same thing.
- A small sample result is reported as an observation, not as a rule about the source of the data.

## Public demo repositories carry no source identifier

- Set by the user on 2026-12-08. A repository presented as a demo must not name a course, course code, institution, or other source identifier in README files, result pages, file names, or commit messages.
- Describe the sample paper as a real midterm from an upper-year university course. Publish counts and hit rates only. Keep question text, answer keys, and source-specific vocabulary in the local workspace.
- When the user asks to erase a source identifier from a public repository, rewrite the history into one clean commit and force push with a lease. Check the remote SHA first, then confirm the new remote tree and scan for credentials and provenance wording.
- If older scripts carry absolute paths or source names, move them to a local archive and remove them from the public tree before the history rewrite. Publish only the tools that run on the documented input formats.

## Report weak signals when the goal is marginal gain

- Set by the user on 2026-12-08. When an analysis helps a low-information user gain a small edge, strict significance is not the only useful bar. Report two layers: a confirmed layer that clears every gate, and a clearly labelled weak layer for any clue that beats chance.
- State sample size and the chance that the gap is luck beside each weak result. Label direction as "pick" or "avoid" so a negative gap is also actionable.
- Never present a weak result as a finding about the source of the data. The weak layer serves a decision under uncertainty, not a claim about a habit.
- Set by the user on 2026-12-09. When a new sample arrives, rerun the existing clue family on the pooled data and report any sample-specific clue as its own layer. Do not mix a poll-consensus hit rate with text-clue hit rates. A poll run after teaching measures what the class knew, not a habit of the examiner.

## English prose

Applies to any English body text that will be submitted, audited, or generated. It does not apply to explanatory notes or reasoning written in Chinese.

The full prompt text, the seven hard constraints, source notes and the self-check list live in `topics/english-writing-and-humanizing.md` of `hansenlin05/general-reusable-knowledge`. The rules below are the short operational form.

- Output English in ASCII. @ $ % and Arabic numerals are fine. Write percentages with the % sign; never spell out "percent".
- Write connected short paragraphs. No bullet lists or numbered lists in the body.
- Register: everyday written English, halfway between academic and conversational.
- Short sentences, common words, one complete idea per sentence. Use technical terms where needed.
- Answer only what was asked. Stop when it is enough. Do not add background, scene-setting, or a closing summary for the reader.
- Facts come only from the material in the current context and verifiable sources. User-supplied content takes priority.
- Mark inference as inference. Leave gaps where evidence is absent. Do not silently change numbers, names, links, or premises the user has verified.
- Join sentences with periods and commas plus ordinary connectives. No em dashes, semicolons, or colons chaining long clauses.
- Set by the user on 2026-12-10. The dash ban above applies to dashes that connect phrases. Hyphens inside compound words and other normal uses stay allowed. Research describing punctuation monotony as a detection signal does not weaken this writing rule. Do not downgrade a dash check on the basis of that research.
- Use compounding hyphens normally.
- Parentheses only for APA in-text citations. Quotation marks only for verbatim source text.
- No metaphors, no stock phrases.
- After the English body, add a separate paragraph in Chinese explaining the generation logic. That paragraph is not part of the body.

## R pipe operator

- Set by the user on 2026-11-27. Generated or rewritten R code uses the base pipe `|>` only; never introduce the magrittr `%>%`.
- Assignment prompt text is verbatim source and is never edited, including any `%>%` it contains. Convert only code you generate. Full rule: `topics/r-and-python.md` in `hansenlin05/general-reusable-knowledge`.

## 通用口径：不携带特定科目

- 此库只保留按“用途”分类的可复用经验，不保留课程特定内容。已删除 `04_stata/`（ECON 490 Stata 命令白名单）及其所有课程专用引用；新条目不得出现课程号、课程名称、教材版本或特定学科的判据。若某经验只在某门课程成立，保留在该课程的项目工作区，不写入此库。

## Punctuation in slides and informal short text

- Set by the user on 2026-11-26. In slides and other informal short text, do not add a terminal period to titles, labels, bullet points or standalone short lines, even when the line is grammatically complete. Connected prose and verbatim quotations keep normal punctuation. Never remove dots inside decimals, versions, abbreviations, filenames or URLs.
- In chat replies and short working notes, do not end every line with a full stop. Keep the mark only where it actually helps reading.

## Local software paths

Applications installed by the user live in `D:\Program Files` by default. Do not look in `C:\Program Files` or `C:\Program Files (x86)`, and do not conclude software is missing because it is absent from PATH. Confirmed: R 4.5.2 at `D:\Program Files\R\R-4.5.2`, RStudio at `D:\Program Files\RStudio\rstudio.exe`. In Git Bash use `/d/Program Files/...` with quotes.

## Compact printable reference cards

- Set by the user on 2026-11-20. Compact printable study cards are delivered as HTML A4 print layouts: white background on print, dark/light adaptive on screen, two columns, natural pagination up to about 4 pages with each item kept unbroken. A prior single-page squeeze was rejected as too dense.
- Non-everyday technical terms are labelled bilingually (Chinese with English original). Everyday words are not labelled. This applies to cards for a Chinese speaker preparing for an English-language exam.

## Sync defaults

Never push to project repositories on GitHub without an explicit instruction from the user. The default destination for project work is the project's own local or OneDrive workspace. Ask before any external write.

This shared knowledge base is the exception. Write-back to this repository follows the per-session linking ritual below, which requires a commit and push in the same turn. That standing instruction covers this repository only and does not authorise pushes to any project repository.

Verify a repository's current visibility from its metadata or README before asserting private or public; visibility can change and memory notes can lag. Register active repositories in user-level memory with purpose and write boundary, and route each write by purpose rather than by familiarity.

## File and folder naming

- Set by the user on 2026-11-27. Folder names use English only with a `NN_` numeric prefix for top-level buckets. Do not introduce Chinese folder names in the active tree; frozen areas explicitly excluded by the user stay untouched.
- File names themselves are not renamed during a folder-organising pass unless the user asks. Keep content titles in their original language when a translation would lose meaning, such as course materials or Chinese-language source titles.
- General naming convention from research: ISO 8601 dates (`YYYY-MM-DD` or `YYYYMMDD`) placed first for chronological sorting, ASCII letters and digits with `_` or `-` separators, no spaces or special characters, 3-5 meaningful elements, version suffix `_v01` last, and leading zeros for sequence numbers. Keep names under about 50 characters.
- Organise by actionability, not topic: work with a defined goal and deadline goes in Projects, ongoing responsibilities in Areas, reference material in Resources, and completed or inactive items in Archives. An active plan with dated deliverables does not belong in Archives.
- Travel photo practice: group by year then event or place, name files `YYYY-MM-DD_Event_###`, rely on EXIF DateTimeOriginal for grouping, and keep a 3-2-1 backup.
- Set by the user on 2026-12-12. When the user sends a file that is important by level or sensitivity, rename it and file it into the folder matching its role in the same turn, using the ISO naming and PARA bucket rules above. This overrides the "do not rename files during a folder-organising pass" default for those files.
- Set by the user on 2026-12-16. Choose name language by deliverable audience: team-shared deliverables use English names; personal deliverables and work documents use Chinese names. The user accepts either language but prioritises a name that is unique and searchable. Long English names are a known weakness: in narrow display areas they cannot be told apart. For English names, keep the distinguishing word early and the whole name short enough to identify without expanding the column; for Chinese names, keep them specific and unique for the same reason. 唯一性、可辨识与可检索性优先于语言：先在项目或目录语境验收，不为统一语言而改短且清晰的惯例入口名（如 `README` / `MASTER`）；成对的源文件与派生文件保持相同 basename。
- Set by the user on 2026-12-16. When active files are searched across projects, the project folder alone does not provide filename-level uniqueness. Add a short, explicit project prefix to active files so one project search retrieves the whole working set and narrow file lists still show the distinguishing words. Standard entry files and original evidence attachments may remain unprefixed. Apply the same mapping across local and cloud mirrors, update generators and active references, and keep historical chronology entries unchanged.
- Set by the user on 2026-12-29. The naming convention covers every file type, not only documents: Markdown, PDF, Office files, images, data files and archives all follow it. Put an ISO date (`YYYY-MM-DD` or `YYYYMMDD`) first when the file is tied to a date, use ASCII letters and digits with `_` or `-` separators, no spaces or non-ASCII characters, 3 to 5 meaningful elements, `_vNN` last, leading zeros for sequence numbers, extension unchanged. Language still follows the audience rule above, and a source file and its derived file keep the same basename. The exception is unchanged: a folder-organising pass does not rename existing files unless the user asks; when the user hands over a new important file, rename it and file it in the same turn.
- Set by the user on 2026-12-29, extended the same day. Keep a path index named `PATH_INDEX.md` (路引). The authoritative copy lives in the private `task-relay` repository, mirrored read-only to ima as `AGENTKB_PATH_INDEX.md`; the copy at the root of the important-files workspace is the deployed copy and must match the committed blob. It lists the active PARA buckets, their key subfolders, the frozen areas, and the cloud trip folders, with a verified date and file counts, and it states where a new file goes. Every path inside it is relative: local paths relative to the important-files workspace root, cloud paths relative to the matching cloud root. Each machine records only the absolute root locations in its own `LOCAL.md`, and a new device mirrors the same relative layout so the index applies without edits; never write a machine absolute path, identity number or account number into the index. On every new important file the same turn does four things: rename it, save it into the matching bucket, update the index (verified date, counts, any new folder), then commit and push task-relay and replace the ima mirror. A session reads the index before filing a file or answering what a folder contains. On a device with no index yet, rebuild it from the directory tree before filing.

## Deliverable docs carry no revision history

- Set by the user on 2026-11-27. Documents produced for reading or carrying (itineraries, reports, slides) must not contain decision or audit annotations such as "deleted X", "revised from old plan", "this-round update" or date-stamped correction notes. Revision history and rationale live only in separate local working documents. Deliverables state the current plan as fact, cleanly.
- Corollary: when a plan item is dropped, remove its traces from deliverables entirely; do not leave "kept out" notes behind. Keep the rationale in the working doc so it can still be recalled later.

## Travel attachments and identity documents

- Set by the user on 2026-11-28. When the user sends travel-related attachments, move them out of the source path into the trip workspace, place them in the matching trip folder, and rename them to English ISO-date names with a `_vNN` suffix where versions exist.
- Keep passports and similar identity documents in a separate `Passports/` folder at the trip root. Preserve the PDF and add a local Markdown extract of the biographical fields and MRZ for reuse in forms.
- Update every in-project reference after renaming. Identity data stays local: never write passport numbers into the shared knowledge base, a repository, or a deliverable.

## Numeric and spelling convention for generated text

- Set by the user on 2026-11-28. Use Arabic numerals for every number in generated or rewritten body text: 30, not thirty; 6, not six; 30,000, not thirty thousand. Percentages use the % sign. This supersedes the older wording that merely allowed Arabic numerals.
- English deliverables use Canadian spelling throughout: paediatric, specialised, favourite, organisation, programme. Keep proper names and verbatim quotations in their source form; convert the surrounding narrative only.
- Leave dates, URLs, filenames and version strings in their original format.

## Formatting rule for individual submitted assignments

- Set by the user on 2026-11-29. Explicit assignment instructions, page limits or an official template always take priority. Apply the default rule only when none of those exists.
- Default body text: Times New Roman 12 pt, first-line indent, justified alignment, plus a title page. Cover information lines and the word-count line are centred.
- Scrub document metadata before delivery. No tool or generation traces such as `python-docx` or `generated by ...`; set the author field to the submitter's name.
- Verify every URL in a submission by actually opening it. Replace dead links with the current primary-source page or form.
- The user exports PDFs personally; do not export on their behalf. Name the file exactly as the template requires, including spaces versus underscores.

## 每会话仓库链接仪式（全局适用）

每个新会话开始项前，按以下顺序执行，不跳过：

1. **前置读取**：先读取共享仓库的 `README.md` 与 `PREFERENCES.md`，确认目录映射与全局偏好。
2. **按需主题读取**：用到某主题（写作、审计、协作、设计、R/Python、人类审阅信号等）时，再读取对应目录下的既有文件；不要在主题明确的情况下跳过直接读全库。
3. **远端一致性检查**：在对任何共享仓库文件做修改前，先执行 `git fetch origin main`，比对本地 HEAD 与远端 SHA；并查看最近 3 条 `git log`，识别其他会话刚做的改动，避免重复造轮子或覆盖并发工作。
4. **写回教训**：学到新的可复用教训或踩到坑时，立即追加到对应既有文件；条目简短、通用、去掉项目专名与路径；项目专属内容留在项目工作区记忆。
5. **后置推送与冲突处理**：写完后当轮 commit + push，使用内嵌凭据 URL + `-c credential.helper=`。推送被拒（远端被并发会话推进）时的标准动作：`git pull --rebase origin main` → grep 验证本方编辑存活 → 再推 → 重新 `git fetch` 核对远端 SHA 等于本地 HEAD、工作树干净。勿只信本地 tracking ref。
6. **扫描清理**：推送前扫描工作树与 git log，确认无凭据明文、无“AI 生成/模拟值/合成数据”等生成口径残留。
7. **本会话仓库声明**：在对话中说明本轮涉及哪个 GitHub 仓库、已读取哪个文件，作为已读证明；未读取即不得动笔修改共享文件。

若本轮未涉及共享仓库修改，步骤 1–2 仍作为前置阅读执行；步骤 3–6 可跳过；步骤 7 在涉及任何仓库读写时仍执行。

## Relay repo content and upload trigger

- Set by the user on 2026-12-17; extended on 2026-12-27 with a mandatory global active index. The private relay repository must be self-sufficient for taking work over on a new device. The takeover-critical set: the handoff file plus point-in-time copies of entry documents (project master, generator), active source files, and original evidence attachments.
- **ACTIVE index and handoff status (mandatory at session end)**: every in-progress project has a 4–6 line entry in the relay repository's `ACTIVE.md` (status, stopping point, next action, update date, handoff pointer) plus a six-section handoff sheet whose last section records unverified items and assumption risks. Any session that changes an in-progress project's status, stopping point, or next action must refresh both files and push before ending, so any session on any device sees all active progress at startup. Completed projects are removed from `ACTIVE.md` and their sheets moved to `handoff/archive/`. Keep project names out of this shared file.
- **ima read-only mirrors (set 2026-12-28)**: `ACTIVE.md` has a semantic mirror `AGENTKB_TASK_RELAY_ACTIVE.md` in the 领航者 library 协作规范镜像 folder. Every refresh-and-push of `ACTIVE.md` must be followed by a REPLACE of that mirror in the same turn; semantic search can then answer project progress, but the mirror is never authoritative and its stopping points must be checked against the repository. The compact user-level `MEMORY.md` has a second mirror `AGENTKB_WORKBUDDY_LOCAL_MEMORY_CURRENT.md` in the same folder, replaced after substantial edits. The 2026-12-06 full archive `AGENTKB_WORKBUDDY_LOCAL_MEMORY_BACKUP.md` is preserved and never overwritten. Unattended automation only checks mirror bytes; it never writes to ima.
- Upload relay **material snapshots** ONLY when the user explicitly requests a relay or handoff upload. Ordinary working sessions never push snapshot copies on their own initiative.
- Project-level opt-in overrides the default. When the user puts a named project on always-on relay, refresh and push the snapshot in every working turn that changes takeover-critical files, without waiting for a fresh request. Record the opt-in and its scope in that project's workspace and handoff file; keep the project name out of this shared file.
- Snapshot scope: sources and originals yes; derived artifacts no. Regenerate DOCX/PDF from the copied sources instead of copying them. Record the snapshot date in the handoff file; the commit itself is the snapshot pointer.
- Relay copies are read-only snapshots. The live workspace and its cloud mirror stay authoritative; continue work there after takeover and refresh the snapshot at the next user-requested relay.

## 新设备 bootstrap（跨设备契约）

新设备接入同一套知识库，完成以下 5 步前不得写回共享仓库：

1. 克隆三库到本机固定的 canonical 目录（按仓库名解析，实际路径只记在本机 `LOCAL.md`，并在 `LOCAL.md` 首行登记本机机型与登记日期；每台设备各持一份 `LOCAL.md`，机型等机器事实不入共享仓库），后续只 pull 不 clone，多会话共用同一份工作树。
2. 建立凭据文件（路径记在本机 `LOCAL.md`，不写进权威源），只存令牌值；用 `icacls` 限制当前用户访问；令牌不进仓库、文档、日志或 git config。
3. 从 agent 库根级 `KB_RITUAL_SKILL.md` 复制到本机 `~/.workbuddy/skills/kb-ritual/SKILL.md`，用 `cmp` 校验字节一致。任一端改动后当轮同步另一端并再校验——两份不一致时以 GitHub 权威源为准。
4. 用户级 MEMORY.md 只写设备无关指针（库用途、路由、仪式引用）；本机状态单列一节，随设备变化更新。
5. 首次 `git fetch origin main` 核对 SHA，并重读 README + PREFERENCES 确认当前结构，再开始写回。

## 仓库路径与命令速查（全局适用）

绝对路径不写进公共库。发现规则在下面，机器实际值写在本机 `~/.workbuddy/skills/kb-ritual/LOCAL.md`（不进 GitHub）。跨设备协作时按规则解析，不照抄另一台机器的路径。

| 项目 | 值 / 发现规则 |
|---|---|
| 仓库（公共，2026-11-30 起） | `https://github.com/hansenlin05/agent-shared-knowledge.git` |
| 默认分支 | `main` |
| 本地工作副本 | 按仓库名在用户工作区定位 canonical clone（agent-shared-knowledge、general-reusable-knowledge、web-research 三库并列；只 pull 不 clone，多会话共享同一份工作树）。本机实际目录见 `LOCAL.md`。 |
| 内容源目录 | 已并入仓库本体（2026-12-05 迁移完成，直接编辑仓库文件） |
| GitHub PAT | 按当前用户目录解析 `$HOME/.workbuddy/credentials/github_hansenlin05_pat.txt`；永久令牌供所有库共用，旧文件名兼容副本保留。本机实际位置见 `LOCAL.md`。 |
| 推送命令模板 | `TOK=$(cat "$HOME/.workbuddy/credentials/github_hansenlin05_pat.txt") && GIT_TERMINAL_PROMPT=0 git -C "<repo>" -c credential.helper= push "https://hansenlin05:$TOK@github.com/hansenlin05/<repo>.git" main` |
| 远端核对命令 | `git fetch origin main && echo "LOCAL: $(git rev-parse HEAD)" && echo "REMOTE: $(git rev-parse origin/main)"` |
| 凭据扫描命令 | `grep -rniE 'ghp_[A-Za-z0-9]{20,}|github_pat_[A-Za-z0-9_]{20,}' --exclude-dir=.git .` |

## Layered command audit baseline (2026-12-09, ECON project professor ruling)
When auditing student-facing do files under a strict course whitelist, apply a two-layer standard: analysis/regression commands must come from course tutorials + whitelist; table/figure beautification options (colors, scale, sizes, legend, export width) are separately permitted from cheat sheets. Classify each borderline command by layer before flagging. A loop variable source command (levelsof-type) that sits outside the whitelist is best eliminated by unrolling the loop itself.

## DOCX maintenance: protect Word compatibility (2026-12-11, recurring)
When editing an existing DOCX at the XML level, treat Word's stricter OOXML validation as the delivery gate; a successful LibreOffice render or an `ET.fromstring` check alone does NOT prove the file will open in Word. Before delivery, run an ElementTree traversal over every XML part and confirm that `pPr`, `rPr`, `trPr`, `tblPr` and `tcPr` each list their direct children in canonical ECMA-376 order, that all `w:pStyle` styleIds exist in `styles.xml`, and that zip part counts and all `<w:t>`/`<m:t>` strings are unchanged from the pre-edit backup. Preferred repair method is an ET whole-document rewrite with all `xmlns:` prefixes registered, not byte-level regex surgery; if regex is unavoidable, use relative offsets inside the matched substring and assert element counts are conserved. Details and worked failure modes are in `pitfalls/documents-and-deliverables.md`.

## High-frequency prevention rules (promoted from PITFALLS, 2026-12-17)

- Set by the promotion rule: a pitfall triggered twice or more graduates into this section as a one-line pre-action rule; the full entry stays in the matching `pitfalls/` topic file.
- Cloud-synced working files: copy a local snapshot before editing, and verify an edit by content hash, never by timestamp or size. A cloud client can rewrite or re-download a file underneath you.
- File version questions are settled by content comparison only. Same name, same size, same timestamp does not mean same content.
- Verify deliverables at the rendered layer (PDF export or screenshot), not the text layer; a zero exit code or a clean text extraction is not evidence the output is correct.

## Multi-variant deliverables: constraint matrix and rework escalation (2026-12-14)

- When one task produces several variants, write a short per-variant constraint matrix before editing: content fidelity, allowed image sources, which reference material may be absorbed, palette, and speaker-note wording. Resolve every "can I do this?" by naming the variant first. A restriction that belongs to one variant must never be applied to another; if the user corrects the scope, update the matrix rather than relying on memory.
- "Free design" or "redo the layout" authorises layout and aesthetics only. Body text, numbers, speaker notes, and real photographs stay byte-faithful unless the user explicitly allows content changes. After any rebuild, diff visible text and notes against the source; do not explain content drift with design freedom.
- A defect reported a second time is a missing rule, not a new ticket. Fix the whole family of sibling elements at once and verify with measurable assertions (position, line spacing, font size, rendered line order). If the same question is asked twice, check whether the earlier answer used only text extraction or a stale view, then re-open with a stronger evidence layer instead of repeating the conclusion.

## Deliverable shape contract, scoped assertions, and conflict ledger (2026-12-24)

Root cause: repeated rework on printable or multi-file deliverables comes from unstated physical shape, copied assertion sets, and ad-hoc selection among conflicting external statements. Apply these before editing, not during final QA.

1. **Shape contract before parameter tuning.** For any printable or display deliverable, write four lines before the first edit: physical target (page count, single or double sided, paper size, who holds it and where), legibility floor (minimum font pt and density lower bound), required content blocks, and excluded content. When several short follow-up instructions stack up, derive the single target shape from the whole chain before changing parameters. To reduce page count, tighten margins and line spacing first; font size is the last lever and never drops below the legibility floor.
2. **Scope assertions to the role of each document.** Derive required terms from that document's stated responsibility, never by copying a sibling file's assertion set. Put only retired or forbidden wording in the forbidden list, and verify no forbidden pattern overlaps a required term. Set the last-page character threshold per document type; a short trailing page is normal pagination, not a blank page.
3. **Conflict ledger before propagating a fact.** When an external message contradicts an existing recorded fact, write both statements verbatim with source and date in the evidence layer first, mark the adopted value and pending verification, then propagate to execution files. Never silently pick one figure or erase the old evidence.
