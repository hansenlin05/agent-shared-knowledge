# Creation Research

For document types that are unfamiliar, check the standard composition, readability limits, and common failure modes on the web before writing. Keep the reusable conclusions here so the next document of the same kind starts from them. Strip project names, figures, and paths. Keep only what applies again to the same document type.

## Speaking scripts for native-English presentations

- A talk is built in five parts: opening, context, main body, summary, close and Q&A.
- Each part needs a signpost phrase so the listener knows where the talk is going.
- Memorise only the first and last sentence of each part. The middle is three to five cue words spoken naturally, not a written-out paragraph.
- Budget about one minute per slide.
- In a Word template, narrow margins (0.5 inch) fit a multi-slide speaking table on one page. Shade the one block that is already filled so placeholders stay obvious.
- Common failure modes: reading the slide aloud, memorising the whole script word for word, and moving between parts with no signpost.

## Closing / call-to-action slide

- One action and one message per slide. Keep the ask short, roughly 8 to 12 words.
- Readability floors: headline at or above 40 pt, body at or above 24 pt.
- Use strong contrast and generous negative space. Put copy over the dark zone of an image, not over the subject.
- A full-bleed background image works well, but check for a generated-image watermark and remove it before cropping to the target ratio.
- Common failure modes: too much text, body type below the floor, text placed over the photo subject.

## Slide text and readability

- Titles, labels, bullet points and standalone short lines carry no terminal full stop, even when the line is a complete sentence. Connected body prose and verbatim quotations keep normal punctuation. Never strip dots from decimals, versions, abbreviations, filenames or URLs.
- Keep one idea per line. A common ceiling is six lines with about six words per line. If a slide needs more than that, split the slide instead of shrinking the type.
- Readability floors in a normal room: body about 24 pt or higher, headline about 40 pt. Larger rooms raise both. Check from the back row; for shared screens, preview at 50% zoom.
- Use a sans-serif body face, one consistent theme, high contrast and white space around text and images. Avoid all caps outside titles, underlined emphasis and decorative faces in body text.
- Slides cue the speaker rather than replace the speaker. Every visual should carry meaning and match the theme; drop decoration that does not support the point.
- Common failure modes: a period at the end of every short line, text walls, shrinking type to fit, mixed fonts or themes, and dense copy over the photo subject.

## Reference files that lock a single source of truth

- When one number appears in several deliverables, lock each figure to its source and year label in one table before using it anywhere. Without this, the same fact drifts apart across documents.
- A submission checklist with explicit dates and one checkbox per requirement catches omissions close to a deadline.

## Slides as the team's only Q&A cue resource

- Generic presentation advice says slides are cues, not manuscripts, and that full explanation belongs in speaker notes. When a group agrees that the submitted deck is the only material members may look at during Q&A, that constraint overrides the usual advice: keep the on-slide text that carries numbers, model statements and limitations instead of trimming it for style. Do not silently apply readability rules that delete content the team needs to retrieve.
- If extra appendix slides are not allowed, convert them into anchors on the existing pages: every likely question should map to a visible slide number, table cell or code line. A single shared question bank with those anchors is more useful than per-person notes because any member can be asked any question.
- Strong Q&A answer shape: restate the question briefly, give the conclusion first, point to one piece of evidence on a named slide, then state the limitation or next step. Keep it to roughly 30 to 45 seconds. "As shown on slide X" is a safe bridge back to prepared material.
- Team logistics: one person should drive the deck during Q&A so nobody scrolls in front of the audience; other members answer in turn rather than piling on after a correct answer. Rehearse being asked by non-specialists, not only by the person who prepared that slide.
- The most useful predicted questions come from gaps between an earlier approved proposal and what was actually implemented, not from generic question lists. Reconcile those gaps before defence so a questioner cannot force an improvised explanation.

## Editing a shared slide deck safely

- Before overwriting a shared file, check for co-authoring lock files and confirm the hash and mtime still match the last known version; recheck immediately before the final write. Keep a local backup of that exact version first.
- When applying bulk text changes, diff the result against the backup by shape ID and geometry. This catches unintended edits that a single-file inspection misses, such as alignment spaces or cover styling collapsed by a blanket double-space cleanup.
- Some text is split across many runs within one paragraph or table cell. Per-run string replacement silently misses patterns that cross run boundaries. For tables and short labels, verify the reconstructed cell text after editing, not just the run you expected to hit.
- Render the edited deck to PDF and view every page before syncing; a wider table or narrowed textbox can reflow lines and create overlap that shape-boundary checks alone will not catch.

## Building and auditing a slide deck

- Fix the canvas ratio and target device before building. A template saved in one ratio and exported in another will crop or letterbox, and no amount of per-slide tweaking fixes the mismatch globally.
- Use fonts available on the presenting machine. A substitution at open time changes line breaks and table widths, so the deck that was audited is not the deck that is shown.
- Keep tables within a readable cell budget: state the font floor and the maximum row and column count in the deck's own brief. When a table must split across slides, repeat the header row and keep the same column order.
- Every number on a slide carries its source label and reporting period in the same view. A number quoted from a different year alongside current figures will be read as a comparison even when it is not one.
- Audit charts against the underlying data, not the rendered image alone: axis origin, tick spacing, legend mapping, and the values behind each series. A visually convincing chart can still plot the wrong column.
- Unicode subscripts inside large text runs can be dropped by PDF text extraction. Verify equation slides by rendering the region to an image and reading the image back, not by searching extracted text.
- Check hidden slides, speaker notes, and external links before delivery. Notes are a separate leak surface from the visible slide, and a hidden page still ships with the file.
- Reset author, last-modified-by, and comments in the file properties of any deck produced by a script.
- Count pages against the time budget: one slide per minute is a useful first pass, then reconcile with the actual limit. Check for both overtime and a segment so short that it loses points.
- Render the final deck to PDF and inspect every page at reading size. Look for clipping, overlap, text over the photo subject, and tables that reflow after a text edit.
- Keep one person driving the deck during Q&A so nobody scrolls in front of the audience. Map each likely question to a visible slide number or table cell before the defence; a shared anchor list is more useful than per-person notes.

## 赞助信递交前调研要点（2026-11-27 补）

- 课程 rubric 已经写全评分口径时，联网调研的重点不是"格式怎么写"，而是 rubric 里要求的具体事实：收件人姓名与现任头衔、官方申请渠道链接、公司使命原句、可引用的同类先例。这些决定内容是否得分，格式调研只作交叉验证。
- 用三件一手来源即可完成一次高性价比核查：公司/基金会官网的 "Who we are" 页（渠道链接＋使命原句）、近期正式任命新闻稿（收件人是否在任）、非营利合作方项目页（项目覆盖数字）。逐字命中后再用。
- 同一机构不同年份/不同项目口径可能出现两个都正确的数字。不要为了统一而删掉其中一个；在档案里标清各自来源与口径，被追问时能说明差异即可。
- 具体请求要落在对方现有机制上（例如已有的积分通道），比泛泛请求更能同时满足 specific ask 与 mutual benefits 两项评分。

## 幻灯片补页与讲故事素材（2026-11-28 补）

- 给已有设计感 deck 补页时，不要用空白版式裸建：从目标 deck 里挑一页风格已获认可的幻灯片，复用其背景图二进制（image blob 原样 add_picture）并沿用其字体/主色（如 Arial + 单一强调色），新页才能通过"干净一致"评分。插入位置用 add_slide 追加后移动 `_sldIdLst` 中的 sldId 实现，比原地改旧页安全。
- 新页选数要避开后页数据页已用的核心数字，只取"先例/资历"类事实（如某合作始于某年、某年服务了多少个家庭），避免同一数字在两张片子重复出现被听众察觉口径混乱。
- 申请信/赞助信的 storytelling 评分项，素材一律取非营利机构官网的正式 wish-story 页：姓名、年龄、病情、引语逐字核对，宁可用"某六岁患儿"化名细节也不编造；故事段插在"机构使命/受益方"段与"具体请求"段之间，呼应 AIDA 的 Desire 位置，控制在 40-60 词。

## 借鉴他人设计稿的三层判断（2026-11-27 补）

- 评估同事用 AI 重做的同主题海报/幻灯片时，把每个差异拆成三层再决定，不要整包合并也不要整包否决：①有内容与代码来源且与既有口径一致 → 可并入；②无来源硬伤（凭空数字、挂靠真实引文的构造公式、过时文献、截断脚注、与论文术语冲突）→ 一律否决，即便设计好看；③纯视觉手法（字号层级、颜色强调、双关标题）→ 查调研 reference 与 rubric，若未被反对且满足可读性下限即可在既有设计语言内重建。
- "字号大小不一致突出强调"本身是正当设计手法（UBC 参考样本标题 64–135pt、正文差异大），被否决的应是低于正文可读下限的非整数字号，而不是层级手法本身。并入时保留整数 pt 与既有主题色，用"编号放大/单点强调色"实现，不动正文。
- 判断某结构是否被调研 reference 反对时，要分别核查参考样本和评分表原文：若评分表该项无描述文字、参考样本只涵盖单页/栏数/字号区间，则创意标题与强调色属于"未被反对"，不是"被反对"。真正的否决理由应写清是来源硬伤还是可读性下限，不可笼统归咎于 reference。
- 双关/问句式创意标题要同时满足"抓注意力"与"术语口径一致"：保留双关 hook，但变量与结果术语逐字沿用论文标题，避免把论文的 gender gap 改成 parental gap 之类不一致表述；改标题前先测候选串在目标字号的渲染宽度，超框的漂亮句式直接淘汰。

## 法律文件重新起草请求函（2026-11-28 补）

- 要求对方重拟合同或免责声明时，正文用中文、待签文本逐字保留原文。翻译会改变 negligence、statutory duty、representations 等术语的边界，也会抹掉原文拼写错误，从而失去要求出具清洁版的依据。
- 正式函件结构：日期、收发双方全称、Re 事由行、称呼、背景、逐条"原文—问题—建议替换条文—理由"、回复期限、权利保留语、签署栏、附件清单。中文公文的"一、（一）1."层次只作结构参照，不对私人合同强制适用。
- 免责条款的逐条重点：不依赖陈述的例外、重大过失与故意行为除外、受豁免主体与法人实体一致、赔偿上限与定损程序、责任起止边界、对方基本义务、适用法律、整体协议条款；另查签署年龄与见证、日期、页码等形式要件。
- 引用判例与法规要标明法域；其他法域判例只作说服力参考，不能写成当地强制规则。
