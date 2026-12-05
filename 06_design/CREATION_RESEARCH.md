# Creation Research

For document types that are unfamiliar, check the standard composition, readability limits, and common failure modes on the web before writing. Keep the reusable conclusions here so the next document of the same kind starts from them. Strip project names, figures, and paths. Keep only what applies again to the same document type.

## Speaking scripts for native-English presentations

- A talk is built in five parts: opening, context, main body, summary, close and Q&A.
- Each part needs a signpost phrase so the listener knows where the talk is going.
- Memorise only the first and last sentence of each part. The middle is three to five cue words spoken naturally, not a written-out paragraph.
- Budget about one minute per slide.
- In a Word template, narrow margins (0.5 inch) fit a multi-slide speaking table on one page. Shade the one block that is already filled so placeholders stay obvious.
- Common failure modes: reading the slide aloud, memorising the whole script word for word, and moving between parts with no signpost.

## Speaking scripts for non-native speakers (e.g. Chinese mother tongue)

- Verify the current figures against the latest visual/poster source before drafting; handoff or planning notes often still carry superseded numbers. State explicitly which values are banned from speech.
- A no-notes talk needs the visual itself as the cue: give every timed segment a "board action" (point to the exact panel while saying it) and a one-word memory hook. Rehearse segment by segment with a timer, then three full runs, dropping the script from the second run.
- Budget by word count. Research sources disagree on the ideal rate (GWU and British Council/Michigan/Twente say about 100 wpm, others 120-160); default to about 100 wpm for technical material or an explicit request, which gives roughly 700 words in seven minutes. Read the actual script with a word-count script instead of estimating: manual estimates drifted by 80 words in one script. 100 wpm is an average, not a monotone rate — pause at transitions, slow for numbers and definitions, and cut a detail rather than overrun.
- Include mother-tongue-specific pronunciation notes: how to read percentage points versus percent, Greek letters and subscripts, coarse versus precise number reading, word-final consonants, and stress placement. Give the exact English recovery phrases for "repeat the question", "let me think", "I don't have the exact figure", and closing down an answer.
- For a timed Q&A, prepare one 40-50 second skeleton per likely generic question, plus a short list of project-specific points that will not appear on a printed universal question sheet and should only be used if probed verbally.
- Split oral-Q&A preparation into two labelled pools: universal questions any audience member could ask any project, and genuine follow-ups raised by someone who actually listened to this talk. The second pool should include honest concessions of real weaknesses, answered with only numbers visible on the poster; never explain an answer by recounting internal decisions, method switches or feedback history — the audience does not know that history and did not ask about it.
- For a no-notes poster talk, add a recovery table: for each likely point of blanking, name the exact panel to point at and one sentence to read straight off it. Reading your own visual aloud is never a mistake and buys time to recall the next line. Give a single walkthrough route (which panel at which timed segment) that matches the talk order, so the speaker moves only a hand and not the body.
- Non-native rehearsal method that works: memorise only the signpost sentences and one cue word per section, not the full text; record each section alone and change exactly one problem per take (filler words this round, pace next round); rehearse the opening and closing lines to automaticity because nervousness peaks at the start. Native-like signalling matters more than advanced vocabulary — short active sentences and fixed transitions survive pressure better than written-style prose.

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

## 幻灯片切换特效的克制原则（2026-12-01 补）

- 正式提案/董事会汇报：切换特效默认答案就是"不加"或"全片统一一种 Fade"。多源一致认为"全局统一"比具体选哪种更重要，宁可让人忘记转场存在，也不要每页不同。
- 要加就用 Fade（淡入淡出）应用到全部页，时长 0.5–1.2 s，单击换页，无音效。禁用 3D 翻转、立方体、旋转、随机切换、带声响切换；推入/擦除仅用于同一逻辑的相邻两页且方向一致。
- 完整转场验证必须在 PowerPoint 内做：LibreOffice headless 导出 PDF 会丢弃切换特效，渲染 PDF 看不到切换；旧设备或导出视频时复杂特效会退化为硬切。
- python-pptx 无公开 transition API，但可向每页 slide XML 注入 `<p:transition>` 实现批量切换；注入前先确认原文件无 transition 节点，避免重复。

## 渲染审计要量化文字越界（2026-12-01 补）

- 逐页肉眼目检会漏掉贴底被裁切的文字。量化方法：把最终 deck 转 PDF，用 `page.get_text("dict")` 逐行取 `bbox`，与页高比较；任何一行 `y1` 超过页高（如 810 pt 页面出现 y1=820）即为被裁切，必须修文本框高度或字号。
- 文本框本身在页内不等于文字在页内：字号太大导致自动换行并把末行顶出页底时，形状边界检查不会报警，只有渲染后的行 bbox 能发现。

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

行程类文档的结构与排程口径已按主题归入 `09_travel/TRAVEL_PLANNING.md`，本节不再重复维护。

## 幻灯片可读性下限与字号审计（2026-11-28 补）

- 可读性硬下限（多份 2025 指南一致）：标题 36-44pt 起步、正文 24-32pt、任何文字包括脚注与来源行不低于 20pt；屏幕演示用无衬线正文字体，全片最多两种字体。低于下限的典型来源是"给整合页补的小字注释"，写的时候顺手就设成 12-15pt，交付前必须整体过一遍。
- python-pptx 字号审计方法：遍历所有 shape（含 group 递归）的 run，`round(r.font.size/12700)` 换算 pt，输出每页字号集合；font.size 为 None 表示继承样式表，要单独确认继承值。空 run 可能残留旧字号，会造成误报，以实际可见文本为准。
- 页序以讲稿槽位为准，不以"谁先交页"为准：成员交页顺序常与演讲顺序不同，合稿时按讲稿的 Slide N 重排 `_sldIdLst`，并在回复里写明最终页序让讲的人核对。
- 成员自做页的微观错误（全角冒号、中英文标点混用）属基础修正可直接改；但改动前必须重查该页全部 run 字号与 mtime，避免按上轮记忆覆盖他人新改动。

## Canva 重导出 PPTX 的坑（2026-11-28 补）

- 让队友把 Canva 页面重导出为可编辑 PPTX 后，背景层常会丢失（装饰形状保留、底色消失），深底白字的页面会在白底上整页不可见。收到重导出文件后第一步是渲染截图，确认背景、对比度、断行三件事，而不是直接改文字。
- 补背景用全幅矩形（主品牌色）插到 spTree 第 2 个子节点置底即可，不要试图复制别页的背景 group——矢量 group 里常含该页专属构图，跨页复制会出现形状错位。
- Canva 96pt 大标题在导出后文本框变窄时会出现词中断行（STATEMEN/T）；修复方式是文本框拉满页宽 + 居中 + 降字号（72pt 足够），不要只改字号不改框宽。

## 主题色裁定的依据链（2026-11-28 补）

- 判断 deck 主题色是否合适，先查"发言方"（提案是谁做的）的官方品牌色板（brandfetch/官网 guidelines），再查"受众方"色板：主色跟发言方品牌走，强调色优先用其官方辅色，而不是因为"某成员先用了这个颜色"就否定或锁定——路径依赖和品牌依据是两回事，说理时要分开。
- 红色慎作提案主色：红=警示/紧迫，与慈善愿望叙事冲突；且蓝底红字对比度差。即使受众方品牌是红（如航司），也只在其 logo/一句致意出现，不进色板。
- 给照片页统一色调用"半透明品牌色叠层"（45% alpha，插到全幅照片之上、文字之下），比换图或加渐变保守且可逆；XML 写法是 srgbClr 下挂 `<a:alpha val="45000"/>`。
- 批量按"shape_type==1 且无文字"移动形状会误伤满幅背景矩形：操作前先按几何特征（width==页宽）把背景排除；一旦误伤，恢复依据就是同一几何特征。

## 字体统一工程与回归陷阱（2026-11-28 补）

- 多人协作 deck 的字体收敛：逐 run 把 8 种字体归并到 2 种（无衬线正文 + 衬线标题）时，font 名自带 "Bold" 的（Open Sans Bold、Lato Bold、Droid Serif Bold）换成通用字体后必须补 `r.font.bold=True`，否则粗细全丢；其余照原样。
- **换字体后必须整片重渲染回归**：不同字体字宽不同，原本单行的短标签会在固定宽度的窄框里换行，溢出压到下方文本框（本次 "Wishes waiting" 32pt 在 2.4" 框内换行）。修复组合：框宽放大到同卡最大宽 + `word_wrap=False`（单条短语安全）。
- 装饰角圆若是 Canva 导出的 PNG 图片，改成原生形状更可控：删 picture 元素 → `add_shape(MSO_SHAPE.OVAL)` 同几何 → spTree.insert 靠前置底（放在背景 group 之后）。角部装饰圆要按"右/下边缘坐标 < 最近文本框起点"校核，白字压在亮色圆（琥珀）上对比度差，缩圆挪角即可，不必动文本。
- 对齐统一的取舍：统计卡片的说明文字统一左对齐（多行可读性），整页大标题与收尾句保留居中——"每页一种对齐逻辑"指的是卡片区，不是全页。

## 36×48 英寸学术海报可读性调研结论（2026-11-29 补）

多来源交叉（大学图书馆指南、医学会模板、会议硬性规范、Purrington 指南、经验公式）：

- **经验公式**：正文字号 pt ≈ 观看距离英寸 ÷ 4（20/40 视力下限）。6 英尺（1.8m）→ 18pt 下限、30-36pt 舒适；1m → 10pt 下限、24pt 舒适。
- **正文共识下限 24pt**（ADEA/UCCS/WMU/StudyCalcHub 一致；理想 28-36pt，会议硬性规范有要求 ≥30pt 的案例）。
- **标题**：70-120pt（36×48 常见建议 80-100pt）。
- **图注/辅助层**：18-22pt（WMU 18、ICEdge 18-22）；参考文献层 12-14pt 可接受（Purrington）。
- **图内文字不豁免**（Purrington 原话 + StudyCalcHub）：轴标签、图例、刻度数字必须与正文同级或 ≥18pt，"看海报的人其实主要在读图"；从期刊图 8-12pt 字号直接搬上海报是最常见错误。
- **阅读距离口径分歧**：3-6 英尺（图表）到 6-10 英尺（标题/要点），设计取上限即可兼容。
- **实测校准**：Stata 默认字号导出的图放上 48×36 海报，轴标签等效字号通常只有 5-7pt——任何口径下都不达标；修法是出图时统一放大标签约 3-4 倍，不是弃图（无任何来源支持用弃图解决可读性）。

---

## 学术海报设计与视觉审计

本节内容来自一个已删除的旧海报设计文件，源文件不再保留。排版几何与溢出审计见 `06_design/POSTER_LAYOUT_AUDIT.md`，设计系统与制作经验见 `06_design/POSTER_PRODUCTION_EXPERIENCE.md`。以下调研结论适用于任何学术海报的设计与审计，不绑定具体课程或项目。

### 为何调研接收院校自身的海报档案

当一个系所公开过往优秀海报时，该档案就是“看起来正确”的最直接证据。它胜过通用海报设计建议，因为它反映的是教师实际看到的本地版式、尺寸和章节惯例。把它当作设计参考，而不是事实主张的来源。

### 从一组参考海报中提取证据的方法

1. 先把参考清单里的全部 PDF 下载下来。链接失效或付费墙会改变“X 中有 Y 个”这类结论的分母。
2. 从 PDF 文本层批量取客观事实：页数、页面尺寸、词数、正文最小字号、标题最大字号、章节关键词是否出现。每个概括都要报告分母（“12 个中有 8 个采用此尺寸”），不要只给裸百分比。
3. 从图片取布局事实：栏数、头部条、留白、视觉层级无法从文本层读出；渲染一份代表性海报的联系单并目视检查。
4. 文本层的词数会低估把文字烤进图片的海报。要说明使用的计数方法，将离群值标记出来，而不是把它们并入中位数。
5. 图块数不等于图表数：矢量量大的海报可能几乎没有栅格图块。在未核实前，不要把它当作设计指标使用。

### 可泛化到此类档案的结论

- 单页是系所荣誉论文海报的近乎普遍惯例。除非档案另有说明，默认按一页制作。
- 通常有一种主导尺寸，少数海报为更宽或更小的格式。用户未指定时，匹配主导尺寸。
- 一小段章节实际上是强制性的（通常是数据与结果）；其余章节（引言、方法、参考文献）只在约一半样本中出现。空间紧张时，压缩可选章节，不压缩强制章节。
- 一种主色贯穿栏条的栏网是常见的视觉体系。复用它能让海报读起来属于那个系所。
- 绝对字号在可接受的海报之间差异很大。可读性取决于观看距离处的渲染尺寸，而非命中某个标准 pt 值。不要坚持某个“正确”的单一文字号。
- 若引用了字数限制但找不到官方评分表作为出处，要先用档案里的实际词数分布核查，再把它当作硬性要求。

### 对照参考惯例审计海报

- 将设计惯例与内容合规分开。一张海报可以完全符合视觉惯例，却在数字或来源上不合格，反之亦然。两者都要审计。
- 逐项对照主导惯例：页数、尺寸、栏网、章节集合、词数、图表比例。档案中存在差异时，表述为“符合大多数”，而不是“正确”。
- 设计审计的结论常是“无需改动”。要记录支持该结论的证据，不要为了显得有用而制造修改。
- 当用户说设计是经过团队讨论商定时，把已商定的基底当作权威。参考档案提供背景，不是重新引入团队已搁置旧设计的许可。

### 设计主张的来源层级

- 院校官方海报指南和评分表：最高。
- 院系公开的往届海报：对实际惯例的有力证据。
- 其他团队或其他 AI 的设计笔记：仅作来源。在重复之前，要用第一手数据核实其中的数量与主张。
- 通用网页设计建议：对课程提交来说最低；只用于一般可读性原则。

### 过程边界

参考清单、档案 URL 和设计讨论笔记属于研究素材。它们不属于提交的海报、论文、表格注释或图注。只提交研究内容。把研究记录保存在本地工作区。

### 图内文字的一米可读性测量与评分对照

- 海报评分通常按评分表逐字原文逐项对照：先取评分原件原文（每个维度与档位分值），再逐项给现状取证；模板残留措辞（如照抄别的课程课题的“长期增长核算回归”）按等价物理解，不为其辩护也不照抄。
- 图内嵌文字的等效字号测量法：按已知 dpi 导出整页位图，裁剪图内标签区域放大目检，用“1 英寸约等于多少像素”换算 cap 高到 pt。阈值参考：正文/表格 ≥24pt，图内轴标签/图例 ≥20pt 有效字号。
- 实测教训：Stata 默认字号导出的图放置在海报上，轴标签有效字号常只有 5-7pt，一米外不可读——图“存在”不等于“强化展示”。修法优先在出图脚本统一放大标签（labsize/scale）后重跑图链，而不是在版式里拉伸位图；舍弃图是最后手段，只舍弃与相邻文字信息完全重复的图。

### 切换统计口径的海报改版核对清单

- 口径切换（如弹性改为水平值效应）时，海报上每个数字、公式、单位说明、解释性大字、图注、面板标题都要逐项过：公式里的 `ln(...)` 变换、标题栏 "transformations" 类措辞、图注里的假设检验统计量、解释性大字的换算依据，全部要在新日志里重找出处；旧口径数字必须零残留。
- 残留扫描注意 Unicode：正文常用 U+2212（−）而非 ASCII 连字符，用 ASCII '-' 扫 "missing" 与 "stale" 都会漏检，扫描串与被扫文本必须同一字符。
- 图注/表注里的“假设检验统计量”最容易漏改——它不在结果表里，而在说明性文字段（如“趋势联合检验 F(21,276)=8.09"），口径切换时这类隐落数字要单独从新日志提取替换。
- 图内文字放大的目标定为等效 ≥18pt（一米可读），测量法：按已知 dpi 导出整页位图、裁图放大目检、用画布英寸与摆放英寸之比换算 pt。改完必须整页渲染后按网格逐区目检，溢出/重叠常出现在放大之后而非版式本身。

### 上台演讲着装与幻灯片配色的协同

- 演讲者服装不是独立审美问题：先看幻灯片主背景色，再看品牌色，最后看当日天气与室内外温差。服装与背景同色相会让演讲者在画面里消失，白衬衫之类的高明度领口能把脸从深色背景中分离出来。
- 正式提案场合按"比听众整洁一档"选：深色套装 + 浅色衬衫 + 素色领带 + 深色亮面鞋。西装颜色优先取与幻灯片背景有色相差异的中性色；背景为深蓝时，炭灰比重叠的深蓝更稳。
- 点缀色只留一个，且只做小面积。品牌标志色饱和度高，直接整套穿戴会与幻灯片装饰色争注意力；降饱和后用于领带或口袋巾即可。幻灯片已限定装饰色不上正文时，服装不跟装饰色做同色呼应。
- 冷湿天气的防水外套、保暖层与防泼水鞋属于"到场层"，上台前脱下收好；雨渍与湿袖口会进入观众视野。核对当日官方短时预报和气候常值，前者决定当天动作，后者决定备选。
- 舞台建议来源层级：院校职业中心与官方演讲指南转引最高；男装零售商配色表只作辅助；第三方品牌取色站的 hex 互相冲突时不作为依据。

### 高领或针织上衣作为备用替换装

- 针织上衣在着装分类里属商务休闲，不等于衬衫加领带的正装。备选形态应是"细针织 + 结构感单西 + 熨烫长裤 + 皮鞋"，让外套承担正式度；单穿一件针织出现在提案场合，正式度会低于同场同学的平均值。
- 取消衬衫领口后，脸与深色背景的分离全部由上衣明度承担：暗背景前避开全黑上衣，黑色会塌成没有轮廓与质感的平面；中灰或略浅的中等明度在暗背景前对比更好。针织颜色比一般上衣更影响面部观感，因为它紧贴面部下方。
- 粗麻花或粗针织配西装会撑坏肩线与袖窿，只适合配宽松外套；先确认针距与厚度再决定是否单穿。领口翻折约半高并藏在西装领内，领内不再叠穿衬衫领。
- 同一颜色在鞋或包上重复一次，避免上衣成为孤立色块。

### 二语演讲者（中文母语）提示卡设计层

- 4×6 英寸（101.6×152.4 mm）是大学演讲中心口径下最通用的手卡尺寸：单手持握、单面阅读、每卡编号、交接口头句写全、数字必须精确、触发词字号最大、交付提示用第二颜色。打印字号下限参考 16 pt，信息密度高的 4×6 卡可用颜色分层替代字号膨胀。
- 中文母语者（雅思 6.5 量级）的提示卡在"触发词层"之上叠加三层，全部用颜色/加粗而非字号区分，不与"关键词最大"冲突：①重音层——多音节词重读音节加粗（com-MIT-ment 式），重音错位是中式发音第一大坑；②口语数字层——红色精确数字旁附口语读法（four hundred and seventy-three），避免现场换算；③自救层——灰色"卡壳恢复句"，用稿中最万能的一句过渡句。
- 背面排练面配置：全稿逐句 / 换气标记 + 难词发音备忘表（词、读法、中文提醒三列，/v/≠/w/、词尾 /s/ 吞音、元音前 the 读 /ði/ 这类汉语音系缺失项单独列出）+ 数字口语读法表 + 紧缩版计时-动作映射。
- 卡片提示卡允许出现中文（私有道具不上台展示面），发音提醒用中文母语解释比英文术语传递更快；字体需在 LaTeX 里显式声明 CJK 回退族。
- 尺寸/规则来源交叉验证：三个独立英文演讲教学来源与一个中文 MOOC 来源一致给到 4×6 in；"全部大写正文更难读"是实验结论，全大写只允许出现在个别强调词。
- 手卡横版优于竖版（专用工具实测口径）：行长更长、段落换行更少、视线纵向移动更少；两种方向文字容量相同；竖版仅适合另一手持麦克风者。全组卡片必须统一方向，中途切换会打乱节奏。同一来源补充：纸张 200–300 gsm 哑光卡（80 gsm 薄纸弯折、麦克风旁沙沙响、透背）；行距 1.5–1.8 倍字号；左对齐不两端对齐；拇指区留白 25–30 mm。

### 双品牌 logo 上封面页（co-branding）落地规则

- 位置优先选"语义等价位"：若封面已有一行文字并列写双方机构名（如 "Org A and Org B"），把它替换为两个官方字标，比新辟区域更省空间、构图更稳，且不需要删装饰。
- 官方 logo 获取优先级：机构官网主题目录里的 SVG（如 `/themes/<theme>/assets/img/*logo*.svg`）> Wikimedia Commons 的机构官方 SVG > simple-icons（通常只有图标、无字标、需手动上色，仅作兜底）。下载后按 viewBox 原比例转透明 PNG，绝不重绘或改色；机构明确要求"不得改动 logo、四周留 clear space（常见 = logotype 高度或图标 rondelle 宽度）、不得小于某最小尺寸"。
- CO-branding 排版四件套：两标等高、同基线、等间距、中间 1pt 分隔线（机构品牌色或黑）；保护留白 ≥ logo 高度。副标题位字标高度取 0.4–0.6 英寸（20 英寸宽屏），90 dpi 渲染后确认可读即可；比正文副标题略高但不压主标题。
- 落地流程：先在副本上删旧副标题文字 → 加两图 + 1pt 分隔矩形 → LibreOffice 转 PDF → 渲染目检（等高、基线、与上下文本无重叠、不越文字区）→ 再写回共享文件；写回前后都核对 Office 内部 UTC 时间戳，确认无他人新改。
- 品牌合规提示：官方授权页通常写"商业使用需先获授权"；课堂模拟 pitch 属教育用途，但交付说明里应提示"若对外发布需取得品牌方授权"。

### 二语者口头问答骨架：短句的官方依据（2026-12-01 补）

- IELTS 官方 band descriptors 对 Band 6 的原话是 "Produces a mix of short and complex sentence forms"，并写明复杂结构里的错误 "rarely impede communication"，词汇不当但 "meaning is clear"，整体 "generally be understood throughout without much effort"。官方教学文章进一步写 "far more important to be intelligible than to sound intelligent"。因此给二语者的口头答题骨架，短句加常用词不是降级，而是与目标档位一致；术语保留，动词与连接词换成熟词。
- 官方对 "spoken sentence" 的定义以停顿和句末语调为界，并强调把话语切成有意义的 chunk。答题骨架因此按"结论句 / 依据句 / 局限句"三段写，段间留停顿，不写成一整段书面语。标点只用句号与逗号，去掉冒号、分号、破折号，因为它们迫使一口气串起从句。
- 改写执行与校验：按句子拆分后数词，目标每句 12 词以内、14 词为上限；改写前后抽取英文数字 token 逐题比对，确认数值未被措辞调整带走。措辞变化造成的 token 差异要逐条复核语义，例如把 "subtract three" 改写为 "subtract three treatment effects" 属安全，把 "minus" 改成 "and" 则危险。
- 备考材料里若保留"幻灯片现文 versus 建议改为"的对照表，一旦对方明确已提交且不可改，整节必须删除，不能留着让组员去改已定稿页面。相应信息改写成"被问到时如何如实回答"，并把出处换成定稿版本上真实存在的文字。逐题扫描旧句残留，确认归零。

### 双面 A4 考试 cheatsheet 的模板选型与排版（2026-12-02 补）

- 选 GitHub 模板时按三要素同时命中优先：双面 A4、目标学科、考试用途。星标最高的通用 ML 公式合集通常是书级体量，不适合 2 张纸的容量；明确写着"2-sided A4 exam cheatsheet"的小项目才是可用底座。
- 给中文母语者参加英文考试的速查件，采用三段式词条：英文关键词作检索锚点（最醒目）、中文一句话释义帮助理解、英文结论或公式逐字保真供作答。索引按 module 分组并标页码。中文只承担理解，不承担作答。
- 容量估算：4 个 A4 landscape 版面、4-5 栏、\\scriptsize，可容纳约 4-6 万英文字符；超出时必须按命中概率删减，不能靠缩字号硬塞。允许留白供临场手写补充。
- 中文渲染：精简 TeX 发行版常缺 ctex/xeCJK 且镜像可能无该包；直接用 fontspec 加载系统现成中文字体可行，但需实测字形，某些 Noto 字体在 xdvipdfmx 阶段会报 Invalid font，换 Microsoft YaHei 可解。
- 模板源码若依赖 minted，在无 Python pygments 的环境下会卡编译；无代码需求的 cheatsheet 应直接删掉该依赖。

### 纯公式英文考试 cheatsheet 的合规与版式决策（2026-12-02 补）

- 先读官方 exam-aid 规范再定内容边界：这类速查件通常只允许公式、符号与软件命令，禁止解释性文字、非公式数字、例题和算法步骤；姓名栏留白由考生手写。风险来自"顺手补一句说明"，不是漏公式。
- 表格只承载对照型内容（二水平因子效应、别名链、符号对照）；线性推导和单个公式用行内公式序列呈现，把推导强行表格化只会挤占空间并引入表头文字。符号定义集中到少数几张符号表，用表格替代正文解释，因为解释文字本身不合规。
- 版式选择靠实测：先用目标字号渲染估算页数；横版压到 9.5 pt 仍溢出到 3 页时，改竖版 11 pt 通常页数更少、留白更少。"一页横一页竖"的混合方向即使软件能做到，在双面打印装订下也不实用，应按物理约束否决。
- 留白与字号分布以渲染后的 PDF 为准，不要凭"感觉太挤"反复缩字号；先量每页实际占用，再决定是否重排。
- 查漏补缺走两条证据链：课程知识库材料与本地往年真卷交叉核对公式覆盖，再用命题风格预测决定是否补入往期模块。若考卷声明会提供某张标准表，该表不必抄，但表给不出的符号判据必须保留为纯符号形式。
- 同一学科内不同记号体系对同一量可能差一个常数因子（如效应与回归系数），公式表须全程按授课记号统一，不能混用两套记号。

### 二语考生速查件的语言与填充率实测（2026-12-02 补）

- 为英文考试、中文母语者做速查件时，"英文关键词检索 + 中文解释 + 英文结论"三段式在视觉上费劲；改为"英文术语与结论为主，中文只在直译同义且更直观处（如使用说明、口诀）保留一行"更易现场扫读。答案与公式始终用英文，与授课口径一致。
- 填充率靠实测而非估算：同一内容在竖版两栏下，10.6 pt 只填约 55%，13 pt/17 pt 行距 + 2.2 pt 段距填到约 88–90%；若要求留白约 1/8，以后者为准。竖版两栏在中等内容量下比横版三栏小字号更饱满、更易读。
- LaTeX 坑：自定义 `\FALSE`/`\TRUE` 这类带冒号的判定宏，若宏内不留间距，后面紧跟括号文本会粘成 "F:(...)"，宏定义末尾应加 `\,`。

### 速查件的表格化与双方向输出（2026-12-03 补）

- 对照型内容（若干方法在"降 bias / 降 variance / 随机源 / 有无 OOB"上的差别）放进表格，并列考点用短条目，比整段叙述清爽得多；"乱"通常来自长段落而非信息量。
- 一整段不可拆的长文本块会让多栏环境无法均分，表现为某栏只填到三分之二、其余栏已满，视觉上"参差"；把该块移走或改成可断的短条目即可恢复平衡。
- 密集速查件改用左对齐（ragged right）：两端对齐会把术语与公式行的词间距拉得很大，视觉上像"空洞"；左对齐后间距均匀，且实测填充率反而升高（77–85% → 85–89%）。
- 窄栏里的多列表格，英文单词（bootstrap、feature）放不下会产生 2–4 pt 的 Overfull；把列头与单元格改成极简缩写（var / boot / fs / yes-no），并把缩写解释放到表注，比加宽列更有效。
- 行内长公式在较大字号下会超出栏宽且无法断行；把公式拆成独立一行、或简化记号，比缩字号更稳。含斜杠的路径/文件名长串同样不可断，是隐藏的 Overfull 来源。
- 双方向输出：单文件内切换纸张方向不可靠且双面装订会拒绝；但**两个独立文件各自方向统一**完全可行，二者共用同一内容源（用列数宏区分），各自 4 页、各自双面打印都正常。给用户两版让他选一份打印即可。

### 把电子文档转成手写风格的工具（2026-12-02 补）

- 存在成熟的开源项目可把文本或 LaTeX 数学转成手写风格 PDF，不必自己实现。选型看三点：是否支持 LaTeX 数学、是否支持中文字体、是否本地运行。
- 成熟项目用 KaTeX 排版数学再叠加手绘抖动，保证分式、矩阵、根号结构正确；另有项目底层走 XeLaTeX 并用 mathastext 替换公式字母，结构由真 TeX 引擎保真。多数还支持把本人笔迹做成 TTF 再喂回生成器。
- 若考试规则明确只允许手写笔记，这类工具生成的"仿真手写"存在合规争议，是否使用应由使用者自行判断，不在交付件里替其决定。
- 对**已精密排版好的密排件**（固定页数、多栏、密排字号），选型要看工具是否保留原版式。三候选实测：`Echo-Denia/InkWrite`（XeLaTeX + mathastext，`.tex` 输入公式 100% 保真，唯一保住复杂数学，但走 `IR → ctexart 重建`，丢掉原版式且默认 22pt 大字）＞`Bigyan1313/handwriting`（KaTeX + 横线纸，明确拒绝完整 LaTeX 文档与 PDF）＞`YuvrajSingh-16/Text-To-Handwritten-Notes`（纯文本，无数学）。
- 结论：这类工具都**不是**"保留现版式、只换字形"的即插即用方案。若原稿已有 LaTeX 源码且版式满意，更稳的是借其思路（`mathastext` + 手写 TTF）直接在原 `.tex` 上换字体，不动分页与栏结构；走生成器重建等于放弃既有排版成果。
- 手写字体管线坑：字体必须含空格字形 U+0020，否则 XeLaTeX 整篇缺字；仓库通常不附 TTF（个人笔迹不入库），需自备或用系统楷体临时试用；数学符号（∫∑√≤∈）来自专业数学字体而非手写体，这反而接近真实手写作业。

### 二语者问答池的两级过滤（2026-12-02 补）

- 复考或展示前的问答池常把上一轮已逐字问过的问题和讲稿里已展开的内容混在一起，练习时间全花在低概率题上。收敛顺序：先按"上一轮已问过"降级，再按"讲稿已明确解释"降级；一级只留"现场材料上看得到、讲稿没展开、上一轮没问"的题。
- 降级题不删除，压成"指哪里 + 一句收住"的兜底表，15 秒内结束。重复提问并非不可能，保留兜底比清空更稳。
- 展示材料改版后先做文本层差集再定问答：新增标签、解释行、来源注、图形数字往往就是新一级盲区，旧问答却仍围绕旧版字段。讲稿增删后重新逐词核对，回到原时长预算。
- 英文回答仍按"结论 / 依据 / 局限"三段短句；中文关键词只写逻辑锚点，不写逐字翻译。

### 多栏速查件的分页机理与实测口径（2026-12-03 补）

- 均衡分栏（multicols 默认的平衡模式）在"内容比一页多出一两行"时不会提示分页，而是把列高算成超过版心，列被按底边对齐向上顶，表现为文字被画到纸面之外（包围盒 yMin 为负）、而底部反而出现大片空白。固定 4 页的速查件应改用不均衡分栏（multicols*）+ 每页显式分页，逐栏填满为止。
- 回归检测不能只看肉眼和日志：`pdftotext -bbox` 取每页 yMin，必须为正（页眉文字除外）；日志没有 Overfull 也不代表没丢内容。改版后固定跑"页数 / Overfull / yMin"三项。
- 用像素算"每栏填充率"时必须先切掉页眉与页码带，否则最上最下两行会把结果抬到 96% 以上，掩盖真实的半空栏；按栏 x 区间取暗像素纵向极值才是可用口径。
- 纸张方向不改变容量：同一内容竖版 2 栏 × 60 行与横版 3 栏 × 41 行装出来页数、填充率几乎相同，栏宽也都落在 90–95 mm（每行 45–50 字符）。选方向应看装订与桌面占用，不要指望换方向能多装内容。
- 同一份内容做"部分竖、部分横"会在双面装订上失败：A4 长边在竖版竖直、在横版水平，同一"长边翻转"设置必有一张背面倒置；收益为零，不要做。两个各自方向统一、共用内容源的文件才是可交付形态。
- 行内 `\frac` 按 display 尺寸渲染，会把个别行撑高、行距忽松忽紧；速查件正文统一 `\tfrac`，只给两三个招牌公式保留 `\dfrac`。
- 字号与页数是跳变关系，不是线性：从 14.5 pt 降到 10.4 pt 后页数从 4 页一度变 6 页再回到 4 页，原因是分页点整体位移。一次只调一档（0.2–0.3 pt），每次重测，不要连调两档。
- 接近 97% 填充时再加两三行会把整页挤到下一页（不均衡分栏的溢出是整页级，不是行级），所以"再加一点内容"必须留 3% 余量，或者同步删掉等量低价值条目。
- 速查件的字号下限定在"能连续读 40 行不累"：A4 上 10–11 pt、每栏 90 mm 左右是可读性与密度的平衡点；7–8 pt 虽然装得多，但只适合查公式、不适合读结论句。

### 词汇级中英混排省空间的执行口径（2026-12-03 补）

- 中英混排速查件的取舍线：术语、公式、检索锚（关键词）保持目标语言（考试语言），
  生活功能词（because/so/only/about/per/if/not 等）换成语义更密的中文。每处替换
  省 15–25pt 宽度，全文 200+ 处可腾出 3–5 行版面，用来补回此前被挤掉的条目。
- 机械化替换必须"先挖洞、后翻译、再回填"：先把受保护的命令参数（关键词锚、
  代码、图例、表格骨架）整体换成占位符，再挖掉行内公式，对剩余纯文本做词级
  替换，最后按序回填。切勿在逐字符扫描循环里调用翻译函数——它每次只会收到
  一个字符，永远匹配不到任何词，且不报错、结果看似正常。
- 替换词表要分层：短语级（does not depend→不依赖）先于词级（not→非），
  引号内的引用串（如 T/F 陷阱词 always/never/guaranteed）先挖掉不译——那是
  考试原词，译了反而断开题面联系。
- 加回内容时看的是"每页末栏余量"而不是全文总余量：固定分页的分栏不跨页流动，
  总余量 5% 不代表每页都装得下 11 行新增；超页时优先压缩新增条目到每条
  ≤2 行，再用微调段距兜底，不要删旧内容。

### 课程论文 title page 与期刊首页的层级区分（2026-12-03 补）

- 学术作业的封面要求看课程一手评分表，不要照搬期刊网页。实测某应用经济课程把
  Title Page 单列为 2/N 分，硬性三要素：好标题、作者姓名、200–250 词摘要；摘要另需
  首行缩进、单倍行距、两端对齐——即使正文被要求 1.5 倍行距，摘要仍是唯一单倍例外。
- AER/AEA 已发表论文的首页是标题、作者、摘要、Citation、JEL 全部排在正文第一页顶部，
  没有独立封面页；这与课程要求的独立 title page 是两套结构，不可互相替换。
- 多份经济学期刊首页规范共享同一层级：标题居中、作者居中、摘要 150–250 词、随后分页。
  可吸收的是这个结构顺序；不可吸收的是它们的字号（常见 10/14/16pt）和关键词/JEL/
  单位/通讯邮箱等附加项，除非课程评分表明确列出。
- 遇到"课程硬约束 + 期刊推荐排版"并存时，分三层处理：课程一手明文（行距、字号、
  页边距、词数、引用样式）不可动；期刊推荐只用于印证一致部分或填补课程未规定的空白
  （标题层级、粗斜体、三线表、表题在上表注在下、图表配色与编号、页眉页脚）；灰区
  （图表内行距、是否加页码）按可辩护的稳妥做法处理，并在本地证据层写明判断依据。
- 判断前先核实文档是否已有目标结构再动手：实测某论文已存在合规 title page，
  "是否需要"的正确答案是用现有结构满足评分项，而不是新建一页造成重复。

### 密集多栏件的三处结构性坑（2026-12-03 补）

- **宏里不要内建标点。** 把 `\FALSE` 定义成"红粗 F 加冒号"后，调用点再写 `;` `.` `:`
  就会叠成 `F:;` `F:.` `F::`，而这类瑕疵只在文本层明显、肉眼容易漏。正确做法是宏只
  输出标记本身，标点由调用点负责；改一处定义即可消掉全部叠标点，不必逐点修。
- **段落级余量 ≠ 行级余量。** 不均衡分栏下最后一栏显示还剩两三行，但下面那段是两行
  且禁止孤行，于是整段被推走、多出一页。判断"还能不能加"要按**最小可移动单元的
  行数**算，而不是按剩余空行算；实测加一行就换页是常态。
- **腾空间优先删"与同页正文重复的清单项"。** 汇总型清单（陷阱库、数值速记）里常有
  几条与同页正文几乎逐字重复，删掉不损失信息（读者在同一页仍能看到），却实打实省出
  一行到两行；跨页独有内容不要动。
- 同一主题在同一文件里必须只有一个口径：本次出现"仅降方差"与"偏差略升"并存的矛盾，
  是分阶段改写留下的。定稿前按主题做一次全文并读，比逐页校对更有效。

## 词汇级压缩的真实上限：中英替换与符号缩写能省多少（2026-12-03 补，实测）

**结论先行**：已做过多轮中文替换的密排双面速查表，再做"英文换符号 / 日常词换中文"，全文档净收益通常 **<1%**。判断是否值得投入，先按下面公式估算，不要凭直觉。

### 一、可复用判据（宽度换算）
- 1 个汉字 = 1em（全形方框）；1 个拉丁字符平均 = 0.5em。两条来源交叉一致：W3C WCAG 把 CJK 行宽上限设为西文一半；Bringhurst《The Elements of Typographic Style》66 字符行宽换算同结论。
- 推论 1：**英文词 ≥3 字母换 1 个汉字才净赚**；2 字母词（of / is / on / to / in）换汉字打平甚至倒亏（汉字 1em vs 2 字母 1em）。
- 推论 2：英文词后带 ~0.33em 空格，中文词间无空格 → **真正的收益在"多词短语"，不在单词**。例：`with respect to`（3 词 ≈8.2em）→ `w.r.t.`（≈2.5em）或 `对`（1em）；`if and only if` → `iff` 或 `⟺`。
- 诊断顺序：先数多词短语，再数字符级重复，最后才考虑单词替换。若多词短语已枯竭，词汇压缩基本到头。

### 二、缩写/符号的合规边界
- 数学写作规范（UNSW、U. Washington、CMU 三份讲义口径一致）：`s.t.` `w.r.t.` `WLOG` `iff`「indispensable for blackboard and notes」，**正式论文不应使用**。
- 反过来用：**速查表、笔记、考试 cheat sheet 正是被明确许可的场景**，可放心用；但不要把同样缩写带进要交的正式报告。
- 符号替换清单（省字且不失精度）：≈ > < ⇒ ∴ ⟺ ∝ ↑ ↓ # ≠ ∀ ∃ ≡。

### 三、排版机理会吃掉收益（最关键的一条）
- 在 `multicols*` 填满式 + `raggedright` 的版式里，**删字只增大行内右侧留白，不跨过行边界就不减少高度**。
- 实测：某密排稿删 4.1% 字符（仅冠词与系动词），4 页 → 4 页，填充率均值 96.8% → 95.1%（-1.7pp）；三页墨迹底部位置一点未动，只有原本最空的那页矮了 4.2 行。**文本→高度的转化率约 22%**。
- 因此：压缩语言只在"临近换行阈值"时兑现收益；要可靠腾空间，顺序应是 ①删整条低价值内容 ②调字号/行距 ③改结构（段落→表格）④最后才是词汇替换。

### 四、中文占比的可读性下限
- 汉字笔画复杂度要求最小字号高于西文（CJK 排版实践中低于 12px/9pt 开始糊），固定字号下"汉字更省空间"成立，但不能靠继续缩小字号兑现。
- 混排时中文只用于**功能词**（因/故/但/仅/若/每/约/非/与/或），术语、公式、结论保持英文——术语中文化会破坏与考题措辞的对应。

- 补检索（2026-12-04）：`SXP-Simon/Panache`（Flutter/Rust 桌面端，AGPL-3.0，公式/表格/流程图 + 照片纸样 + 本地 MCP）功能最全但仍走重建路线，且第三方实测生僻数学符号缺字回退或丢失；`Nemoyuzx/handwritten-pdf-tool` 是把答案覆盖到已有 PDF 指定坐标，非整篇转换；`lyc07/MarkdownToHandwrite` 仅 Markdown 输入。都不改变"密排 LaTeX 件宜原稿换字体"的结论。
- 原 `.tex` 换字体的实测量级：印刷体 10.4pt 的密排件换手写体后，同字号编译会从 4 页涨到 8 页（手写体字宽更大）。降到 9.0pt / 行距 11.25pt 才回到 4 页。**换字体后必须重新定字号，不能沿用印刷版的字号**。
- 中英分字体写法： XeLaTeX 下 `\setmainfont{LatinHand.ttf}` + `\setCJKmainfont{KaiTi.ttf}` + `mathastext[italic]` 可让英文手写、中文楷体、公式字母手写而符号仍专业。`\textcolor` 类宏不切字体；特殊符号（①②③）若拉丁字体缺字，需单独 `\newfontfamily` + 显式包裹切到中文字体。

- 手写体选型的辨认度分级（实测六款排同一段密集英文）：`Patrick Hand` > `Kalam` > `Indie Flower` > `Architects Daughter` > `Gochi Hand` > `LHANDW`（Windows 自带）。`LHANDW` 连笔严重、密集排版几乎不可读；`Patrick Hand` 字母独立、x-height 大、不连笔，是密集速查表的首选。Google Fonts 的 ofl/ 目录可直接 curl 下载 TTF。
- 手写体"手写感"与"辨认度"常反向：Kalam 手写感强但字偏大行挤；Architects Daughter 笔画太淡；Indie Flower 偏细。密集件优先辨认度，其次才看笔迹味。

- **换字体后必须重新扫描字号**：为字体 A 调好的字号换成字体 B 后不能沿用。实测 Patrick Hand 比 LHANDW 横向更省，沿用 9.0pt 使内容高度缩水约 30%，右栏从满版掉到 30–45%；重新扫描到 11.5pt 才恢复 91–100%。扫描方法：按 0.2pt 步进编译，记录页数与逐栏填充，取仍保持目标页数且填充最高的字号。
- **多栏排版的填充率必须逐栏测**：`multicols*` 先填满第一栏再填第二栏。若只取整页最深墨迹 y，左栏恒为 100%，会掩盖右栏空一半的缺陷。正确做法：按栏的 x 区间分别取最深墨迹行。填充率报告必须给出每栏数字，不能只给整页均值。

- 中文手写体选型（密集速查表，实测）：`ZCOOL KuaiLe`（站酷快乐体）最佳——清晰、不连笔、手写感自然；`STXINGKA`（行楷）、`FZSTK`（舒体）连笔/变形，小字号难辨；`SIMYOU`（幼圆）是印刷圆体非手写。判据与英文一致：密集件优先辨认度，其次笔迹味。
- XeLaTeX 中英分手写字体写法：`\setmainfont{LatinHand.ttf}[Path=./fonts/]` + `\setCJKmainfont{CJKHand.ttf}[Path=./fonts/]` **且** `\setCJKsansfont` 也要带同样的 Path。正文若 `\renewcommand{\familydefault}{\sfdefault}`，只设 main 不设 sans 会导致中文回退到拉丁字体、大量缺字。系统已安装字体直接写文件名，不要加 `[Path=]`。
- Google Fonts 中文字体常缺间隔号 `·`（U+00B7）等拉丁标点；用 `\newfontfamily` 切到含该字形的系统字体并显式包裹即可。
