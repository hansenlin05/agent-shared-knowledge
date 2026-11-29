# Poster design research and visual-audit method

Reusable lessons from researching a departmental honours poster archive and auditing a research poster against it. Keep this general. Course-specific links, student names, and one project's numbers belong in that project's workspace, not here.

## Why research the host institution's own poster archive

When a department publishes past honours posters, that archive is the most direct evidence of what "looks right" in that department. It beats generic poster-design advice because it reflects the local format, sizing, and section conventions that faculty actually see. Treat it as a design reference, not a source of factual claims.

## How to extract evidence from a set of reference posters

1. Download every PDF in the reference list first. A dead link or a paywall changes the denominator of any "X of Y" conclusion.
2. Get objective facts from the PDF text layer in bulk: page count, page size, word count, minimum body font size, maximum title font size, and section-keyword presence. Report the denominator for every generalization ("8 of 12 use this size"), not a bare percentage.
3. Get layout facts from images. Column count, header bars, whitespace, and visual hierarchy cannot be read from the text layer; render a contact sheet of representative posters and inspect it visually.
4. Word counts from a text layer undercount posters whose text is baked into images. Say which counting method was used, and flag outliers rather than including them in a median.
5. Image-block count is not a chart count: vector-heavy posters can show almost no raster blocks. Do not use it as a design metric without checking.

## Findings that generalize across this kind of archive

- Single-page is a near-universal convention for departmental honours posters. Assume one page unless the archive says otherwise.
- There is usually one dominant poster size, with a minority in wider or smaller formats. Match the dominant size when the user has not specified one.
- A short list of sections is effectively mandatory (typically data and results); others (introduction, method, references) appear in only about half of samples. When space is tight, compress the optional sections, not the mandatory ones.
- A column grid with a single accent colour carried through section bars is a common visual system. Reusing it makes a poster read as belonging to that department.
- Absolute font sizes vary widely across accepted posters. Legibility depends on rendered size at viewing distance, not on hitting one canonical pt value. Do not insist on a single "correct" size.
- If a word limit is quoted but cannot be traced to an official rubric, check it against the archive's actual word-count distribution before treating it as binding.

## Auditing a poster against reference conventions

- Separate design conventions from content compliance. A poster can match every visual convention and still fail on numbers or sourcing, and vice versa. Audit both.
- Compare the candidate against the dominant convention item by item: page count, size, grid, section set, word count, figure/table balance. State "matches majority" rather than "correct" where the archive shows variation.
- The conclusion of a design audit is often "no change needed". Record the evidence that supports that conclusion; do not manufacture edits to appear useful.
- When the user says a design was agreed through discussion with teammates, treat the agreed base as authoritative. Reference archives provide context, not a licence to reintroduce an older design the team already set aside.

## Source hierarchy for design claims

- Official department poster guidelines and rubric: highest.
- Published posters from the host department: strong evidence of actual convention.
- The other team's or another AI's design notes: provenance only. Verify any quantity or claim in them against first-party data before repeating it.
- Generic web design advice: lowest for a course submission; use only for general legibility principles.

## Process boundary

Reference lists, archive URLs, and design-discussion notes are research material. They do not belong in the submitted poster, paper, table notes, or captions. Submit research content only. Keep the research record in the local workspace.

## 图内文字的一米可读性测量与评分对照

- 海报评分通常按"评分表逐字原文"逐项对照，先取评分原件原文（每个评分维度与档位分值），再逐项给现状取证；模板残留措辞（如照抄别的课程课题的"long run growth accounting regression"）按等价物理解，不为其辩护也不照抄。
- 图内嵌文字的等效字号测量法：按已知 dpi 导出整页位图，裁剪图内标签区域放大目检，用"1 英寸≈多少像素"换算 cap 高到 pt。阈值参考：正文/表格 ≥24pt，图内轴标签/图例 ≥20pt 有效字号。
- 实测教训：Stata 默认字号导出的图放置在海报上，轴标签有效字号常只有 5-7pt，一米外不可读——图"存在"不等于"强化展示"。修法优先在出图脚本统一放大标签（labsize/scale）后重跑图链，而不是在版式里拉伸位图；舍弃图是最后手段，只舍弃与相邻文字信息完全重复的图。

## 整份海报切换统计口径的改版核对清单

- 口径切换（如弹性→水平值效应）时，海报上每个数字、公式、单位说明、解释性大字、图注、面板标题都要逐项过：公式里的 `ln(...)` 变换、标题栏 "transformations" 类措辞、图注里的假设检验统计量、解释大字的换算依据，全部要在新 log 里重找出处；旧口径数字必须零残留。
- 残留扫描注意 Unicode：正文常用 U+2212（−）而非 ASCII 连字符，用 ASCII '-' 扫 "missing" 与 "stale" 都会漏检，扫描串与被扫文本必须同一字符。
- 图注/表注里的"假设检验统计量"最容易漏改——它不在结果表里，而在说明性文字段（如"趋势联合检验 F(21,276)=8.09"），口径切换时这类隐落数字要单独从新 log 提取替换。
- 图内文字放大的目标定为等效 ≥18pt（一米可读），测量法：按已知 dpi 导出整页位图、裁图放大目检、用画布英寸与摆放英寸之比换算 pt。改完必须整页渲染后按网格逐区目检，溢出/重叠常出现在放大之后而非版式本身。
