# ECON 490 通用工作指南（英文写作规范 + 共享仓库规则）

合并日期 2026-11-22。两份通用性指南合并，原文逐字保留：
(1) 英文生成内容写作规范与可复制提示词（英文正文通用）；
(2) 共享代码与写作仓库的通用规则（面向人与自动化助手）。

两份均不绑定本项目具体数据或数字，适用于任何课程或项目。

---

## 一、核心提示词（可直接复制，英文正文通用）

```
Write the following text as a careful human author would. Use short, direct
sentences in ordinary words. Each sentence carries one complete idea. Connect
sentences with periods and simple commas, not semicolons, em dashes, or colons
that chain clauses. Vary sentence length on purpose. Follow a medium sentence
with a short one, then a longer one, then a short one again. Prefer active
voice. Keep passives rare and only where the actor is genuinely unknown.

Use only facts present in the material I give you. Do not invent examples,
names, dates, numbers, or personal anecdotes. If a claim has no support in the
material, leave it out. State uncertainty plainly where the material is
uncertain. Do not turn an association into a cause. Do not tidy away a
limitation.

Cut stock transitions and filler. Do not open with "It is important to note",
"Furthermore", "In conclusion", or "Overall". Do not close with a summary
sentence that repeats the paragraph. Put the concrete point first. Use the
specific noun where a generic one would do.

Keep the register steady but not polished to a shine. Contractions are fine.
A sentence fragment is fine for emphasis. Do not end every sentence with a
period where a comma or no mark reads better, but never break grammar to look
casual. Do not add errors, typos, or deliberate awkwardness. Write percentages
with the % sign. Do not spell out the word percent.

After drafting, reread aloud. If two adjacent sentences have the same length
and shape, rewrite one. If a sentence could be pasted into any other topic
without change, rewrite it with a concrete detail from the material. Return
only the revised text.
```

## 二、中文正文版本的核心提示词

```
按真人写作的自然节奏写。用短句和常用词，一句一个完整意思。句间用句号和普通
逗号，不用分号、破折号，不用冒号串起一长串。刻意让句子长短交错，中句后接短句，
再接一两句长的，再收短。多用主动语态，被动只在确实不知道施动者时用。

只用我给的材料里的事实。不编例子、人名、日期、数字，不编个人经历。材料没依据
的就留白，不确定的直说不确定，相关不要写成因果，不要把限制条件抹平。

删掉套话和过渡填充。不要用"值得注意的是""综上所述""总的来说""首先其次再次"
开头，不要用重复上文的总结句收尾。具体的点放在前面，能用具体名词就不用泛称。

语气保持一致但不要打磨到发亮。口语化的缩略说法可以用，短句单独成句强调也可以。
不要为了显得随手而故意写错别字或制造语法毛病。

写完后默读一遍。相邻两句如果字数和结构差不多，改掉其中一句。如果某句换个主题
照样成立，就用材料里的具体细节把它写实。最后只给修改后的正文。
```

## 三、七条硬性限制（任何主题都适用）

这七条是把工作区经验和外部资料交叉后收敛出的交集，出现在两份以上独立来源里的才算进来。

**1. 句长必须有起伏，不能匀速。** burstiness 是各来源一致的第一信号。notgpt 给了具体阈值：若一段里多数句子都落在 15 到 22 词这个窄区间，起伏信号就没了；把短陈述句和长展开句混着写能显著缓解。写完检查相邻句长度，连续三句都在同一区间就改。工作区里 Canvas 评论合并稿之所以比 Neal 版风险低，就是因为长短交错。IMA 命中清单里那篇《我是如何在 5 分钟之内写出 AI 爆文结构化提示词的》高亮也直接写了"长-短-长-长"的节奏模式，和这条一致。

**2. 禁用公式化连接词与总结句。** "Furthermore / Additionally / In conclusion / It is important to note" 和中文的"首先其次、综上所述、值得注意的是"在 IMA 降 AI 率文和 humantext.pro 里都被点名。结论前置，不写末尾复述。

**3. 少被动、多主动。** Neal 版评论里六处连续被动（`are performed/are matched/is checked`），我判定风险更高，依据就是这条。只在施动者确实不重要时保留被动。

**4. 不用冒号、分号、破折号串长句。** 这条**唯一**的效力来自你既定的英文写作规范，也就是"句子之间用句号、逗号加常用连接词"。**不要以为改标点能降低检测分**：GPTZero 官方明确说他们的模型对标点变化不敏感，增删一个分号或破折号不参与判定。这里保留这条是因为它让你自己的文字更清楚、更少模板感，不是为了骗检测器。把它当"降低 AI 率的技巧"是错的。

**5. 用材料里的具体项替代泛称，但不许编。** GPTZero 把 "generic examples"（换个题目也成立的例子）和 "lack of personal touch" 列为核心信号，IMA 五 Skill 对应的最强一条是"填骨头"：每段绑一件真实事实。但检测器要的"个人经验"在学术写作里不能靠编经历满足，那是诚信红线。我们的替代方案是用材料里的具体数字、名称、条件来提供独特性：每段至少一个来自材料的具体项。材料没有就留白，绝不虚构。这样既制造了 AI 难有的具体度，又不越过事实。

**6. 保留限定与不确定，不抹平。** 工作区里反复强调的"相关非因果""写明去趋势变号""不显著写成零"属于这条。检测器把"全程确定、语气一致"当信号；真实学术写作本就有 hedging。

**7. 过程证据优先于表面文风。** 所有来源里唯一没有分歧的防线是：能逐条解释内容出处、保留草稿和版本记录、数字可回溯。工作区的 log 溯源、代码导览、git 多作者历史就是这套。文风只能降低误判，过程证据才能在被质疑时自证。

补充（2026-11-26 用户明确）：英文正文中的百分比一律用 `%` 符号，不写单词 "percent"，包括 "5 percent" 这类写法。

## 四、工作区踩过的具体坑（按主题通用化）

这些是本项目实际发生过的，比通用规则更有针对性：

- **冒号分号、句句句号**：11/17 你指出 do 注释像 AI 写的，症状就是这个。改写后说明性注释句末句号从满篇降到 0。通用化：说明性文字不要用整齐的句末标点收束每一句。
- **交付记录式内容**：禁止在正文里写"2026-11-18 added XXX"这类改动记录、版本号、来源工具名。通用化：正文只讲内容，不讲生成过程。
- **超纲语法与过度防御**：代码里表现为用了课程没教的写法和从不触发的防御分支。通用化：文字里对应的是超纲术语堆砌和为免责而生的重复限定，都删。
- **命名混用**：变量前后改名不一致会被判为拼接痕迹。通用化：同一概念全文用一个词，不要同义轮换。
- \** symmetry 陷阱\*\*：Neal 版把两句合并、两处冒号、句长齐整，读起来更像模板。合并稿保留原句长短交错，风险更低。这说明"润色得更好"和"更像人写"常常相反。
- **时态和大小写漂移**：工作区把"时态漂移、大小写漂移、多数句无句号、机械命名"列为可接受的 human error，允许保留。通用化：不要全篇强行统一到一种时态或一种开头方式，但只限语气格式层面。

## 五、自检清单（交稿前逐条过）

1. 朗读一遍，有没有连续三句字数和节奏接近？
2. 有没有 "Furthermore/Additionally/In conclusion/值得注意的是/综上所述" 这类词？
3. 主动句和被动句的比例，被动是不是明显偏多？
4. 有没有冒号、分号、破折号串起来的长句？
5. 每一段有没有至少一个来自材料的具体事实？有没有我编的？
6. 相关有没有写成因果？限制条件有没有被我抹掉？
7. 有没有一句话换个主题照样成立？
8. 有没有交付记录、版本号、工具名、知识库字眼混进正文？
9. 数字、名称、链接是否和用户给的逐字一致？
10. 如果有人质问这段怎么写出来的，我能否指出每一句的出处？第 10 条答不上来，前 9 条做到也没有意义。

## 六、来源与可信度说明

本轮（11/18 23:08）重新核对了知识库和联网，下面按"实际取到正文"和"仅见标题高亮"分开标注，避免把没读过的东西当成依据。

**工作区一手经验（可信度最高，已验证）**

- 本通用文件夹内 `GENERIC_代码与注释审计方法论.md`：第一、三、四节的主要依据（原项目审计标准已抽取为通用版）。

**IMA 知识库 `AI提示词、编程、Skill、智能体与知识库`（`ima_kb_l5E46jmZ`）**

- 实际取到正文两篇：《体制内用 AI 写材料——去 AI 味的五个 Skill》（去套话、填骨头、说人话、五秒自查、学文风）、《中文和英文降低论文 AI 率的提示词方法》（只采纳换机械连接词、混合句式、结论前置、去泛泛修饰；其"加 1 个缩写、2 个倒装、3 个术语"的定量指令未采纳，为凑数加倒装会制造新的不自然）。
- 仅见标题与检索高亮，未取正文：《提示词-去除 AI 味》note（涉及注入主观感受，不采纳其编造成分）、《我是如何在 5 分钟之内写出 AI 爆文结构化提示词的》（高亮"长-短-长-长"节奏，仅用作第 1 条的旁证）、《降低论文"AI 味"的图尔敏模型》《一段基于"留白"的 AI 写作提示词》《开源活人感写作.skill》。这些只作方向印证，不写入硬性限制。
- 本次检索 100 条命中、去重约 70 篇，绝大多数是提示词写法和 AI 资讯，与本规范主题无关；只有上列几篇涉及"去 AI 味"。

**联网（2026-11-19 检索，一手机制描述可信，产品推广主张不采）**

- GPTZero 官方两篇《Why Does My Writing Get Flagged (When It's Not)》与《How to Lower Your AI Score》：触发信号清单（repetitive patterns、formulaic structure、monotonous tone、lack of personal touch、zero typos、generic examples）、高风险场景四类。**关键校正**：官方明确说模型对标点变化不敏感，增删分号或破折号不影响判定，故第 4 条的理由改为写作规范本身，不再声称是检测器机制。
- notgpt《AI Detection False Positive》：句长窄分布 15 到 22 词的阈值、误报率量化（七平台 2% 到 23%、ESL 16% 到 26% 对母语 3% 到 8%）。
- ehumaneai《8 Ways to Fix False Positives》：缩略语、词汇密度、语义冗余、语法工具过度处理四类补充信号。
- phrasly、paperhumanizer：perplexity 与 burstiness 的机制描述；其 humanizer 产品销售主张不采。
- 立场提醒：联网里 "zero typos" 确实被列为信号，但故意加错别字属诚信红线，本规范明确拒绝，只用句长起伏和具体度来降低"过于工整"的误判。


---

# Shared Repository Guide for Code and Writing

## Purpose

This guide is for small teams that keep code and writing in one shared repository. Contributors can be people or automated assistants. The rules here are general on purpose. They should still make sense when the topic, the course, or the data changes.

## What belongs in the repository

Keep the raw inputs, the scripts that read them, and the outputs those scripts create. A teammate should be able to clone the repository and rebuild every result from the raw files. That is the whole test for what belongs here.

Put files in fixed folders and keep the folder names plain. Scripts sit in one folder, logs in another, tables and figures in their own folders, and raw data apart from cleaned data. Predictable paths matter more than clever names because every script points at them.

Text files are easy to verify. You can compare two copies byte for byte and know at once whether they match. Keep the files that carry the result, such as the finished tables and figures, even when a script can rebuild them. Reviewers often read the output before they read the code.

## What stays out

Do not commit credentials, tokens, or anything that lets a person sign in. A token belongs in a local file that the repository ignores. If you ever paste one into a document or a log, treat it as exposed and replace it.

Do not commit editor settings, caches, temporary scripts, or scratch output. These files make the change harder to read and they hide what actually changed. Add them to an ignore file so they never reach the staging area.

Keep the project root clean. Logs and generated files belong in their own folders. A stray log at the top level is easy to miss and easy to upload by accident.

Do not keep several versions of the same file in the working folders. Move old versions to an archive folder or delete them. A reviewer should never have to guess which copy is current.

## Working across people and assistants

Give each contributor a clear area of responsibility. One person can own the code while another owns the written text. When an assistant produces most of the first draft, a person still reads the result and takes responsibility for it. The repository should show one consistent style across all files.

Use branches for changes that are not ready for the main line. A short-lived branch keeps a half-finished edit away from everyone else. Merge it only after the checks below pass.

Write commit messages that describe the change in plain words. Say what changed and why it matters to the team. Do not name the tools that produced the work, and avoid messages that only make sense to the person who typed them.

## Before you push

Fetch first and look at what the remote gained. A push that is behind the remote either fails or creates a mess that someone else has to fix. Know whether your local copy is ahead, behind, or both before you do anything else.

Rebuild the whole chain from the raw inputs when code changes. A single script rarely stands alone. A change near the start can alter files much later, and only a full run will show it.

Read the logs after a run. Look for error codes, warnings, and commands that did nothing. A run that finishes without stopping is not the same as a run that did what you meant.

Check the important numbers against the previous run. If the code change was meant to be cosmetic, the numbers must not move. If they did move, stop and find out why before you commit.

Scan the text for words that do not belong in a submission. This includes tool names, private references, and any note about how a file was produced. Do not name the helpers behind a draft anywhere in the submitted material. A short search across the working files catches most of these before a reviewer does.

Verify that the two copies of the project still match. Compare the text files byte for byte. For office files and other binaries, compare the content rather than the bytes, because saving the same document twice can change the bytes without changing a single word.

## Resolving conflicts

Resolve a conflict by reading the content, not by trusting a file name or a timestamp. Two copies can have the same name and the same size while holding different text. Look at the difference and decide line by line.

When a merge goes wrong, recover from a known commit instead of guessing. Pick the commit by inspecting its content, then restore the affected files from it. Do not assume that one side of the conflict is correct just because it came from the main branch.

After any merge, run the checks again. A merge can combine two pieces that worked apart and fail together.

## Keeping written work natural

Written output should read as if the team wrote it together. Choose a plain, steady voice and keep it across files. Short sentences with common words are easier to read than long ones built from clauses.

Avoid patterns that look generated. Do not end every sentence with a period. Do not use a colon or a semicolon to hold a long sentence together. Let a few sentences run without a full stop and let a few short ones stand alone. Small differences in rhythm make a draft feel written rather than assembled.

Give different files slightly different habits. One script can favour plain wording while another keeps a few informal asides. The goal is consistency within a file and mild variation across files. Neither should be so neat that every line sounds the same.

Keep a few harmless human touches. A minor tense slip or a lowercase start now and then is fine as long as the facts stay correct. Never let a stylistic change alter a number, a name, or a result.

Cite sources where the discipline expects them and keep those citations formal. References are the one place where strict formatting is right. Do not let the push for a natural voice loosen a citation.

## Mistakes worth remembering

The list below comes from mistakes I have made on shared projects.

A rerun overwrites hand-formatted output. If a teammate has edited a table in a word processor, save a copy before you rerun the script that builds it, and restore it afterwards. Otherwise hours of formatting disappear in a few seconds.

Absolute paths leak into generated files. A log written on one machine can record a temporary folder on that machine. If the path will be read by someone outside the team, run the job from the shared project location so the recorded path makes sense to them.

Line endings differ across operating systems. The same script can produce logs of different lengths on Windows and on a Mac. This is normal. Judge a log by its content and its page count, not by matching a line count from another machine.

A token that works once is not a reason to hardcode it. Put it in a local credential file and call it from there. Never write it into a script, a document, or a commit message.

A missing reply is not a decision. If a teammate does not answer a question about a change, ask again. Do not assume that a missing reply means the change is accepted.

A wrong conclusion that was retired must stay retired. When the team drops a result, remove it from the active documents as well as the code. Keeping the old number in one place invites someone to bring it back by mistake.

## Speaking scripts for native-English presentations

See `06_design/CREATION_RESEARCH.md`. It holds the researched composition and readability rules for speaking scripts, closing slides, and reference files, kept in one place so they are maintained once.

## Humanisation research update

Detectors look at statistical regularity rather than a word blacklist: low perplexity (word choices too predictable), low burstiness (uniform sentence length), repeated phrasing and generic detail. Several independent sources agree on these signals. Scores are probabilities, not proof.

The most reliable editing order is draft, read aloud, vary the rhythm on purpose, cut formulaic connectors, replace vague claims with facts from the material, and check that the text takes a clear position. Matching the author's own writing sample beats abstract style adjectives. A second self-audit pass with a fixed checklist catches leftovers: circle stock transitions and keep at most one, circle vague adjectives and replace or delete, check each paragraph for a short sentence, and add a judgement where none exists.

Human behaviour patterns worth copying are form, not facts: contractions, first-person stance where appropriate, mild hedging, concrete dates and names, uneven paragraph length. Never invent a personal experience, a number or a date to look human. Sources recommending deliberate typos are rejected here for the same reason as before: accuracy and integrity come first.

Detectors produce false positives on human writing and false negatives on edited AI text, and they bias against writers using English as an additional language. In coursework, follow disclosure rules instead of treating a detector score as the target.

## Closing

The habit that prevents most problems is simple. Every change gets a full rebuild, a careful read of the output, and a check that the two copies still agree. Do that before you push and most of the mistakes above never reach the repository.

