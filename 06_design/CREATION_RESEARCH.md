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

## 行程类文档的结构与排程口径（2026-11-28 补）

- 一套行程按四层维护：决策与依据档（唯一口径，记录最终决定、关键依据、被排除方案及理由）、详细版（逐日时间轴＋来源索引）、速查版（订单、硬截止、每日主线、地址电话）、调研存档（逐条原文、冲突裁定、缺证清单）。交付件只写当前方案；被删项目不得在交付件留痕，理由只留决策档。
- 排程先列硬截止链：官方最低到站要求、关闸时刻、末班可用交通、营业窗口。"推荐"与"最后可用"分列，最后可用只作兜底，不写进计划时间。
- 每个项目标注动作类型：必须预订／仅现场候位／须本人提前登记／免费无需票／视天气当日决定。"可订"与"必须订"是两种执行含义，不能混写。
- 时间效应分三类：唯一窗口不可放弃、无唯一窗口可放弃、可缩短不可删。"当日闭馆"属不可用而非可放弃。给不可放弃项预留排队与入场缓冲，并显式指定一个可跳过项作弹性。
- 天气依赖项不预设成行：写明晴好／阴雨两条执行分支和预算占位，当日再决定购票。
- 路线审计单列带行李时的寄存依赖：寄存未获官方确认前，不能安排中途放行李；改为随身并直送下一站，避免为了取行李折返。
- 面向特定外部受众的简版（例如只展示部分行程的证件查验版）要把排除规则写进决策档，后续每次同步按规则复核，防止被其他版本的内容带回。
- 页码口径先确认"页"指纸张还是面：双面打印 N 张纸等于 2N 面。成对维护 Markdown 与 DOCX 时，以 Markdown 为单一源，改完同步渲染并复核页数与溢出。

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
