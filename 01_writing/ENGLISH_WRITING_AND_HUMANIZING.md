# 英文写作规范与去 AI 味指南

适用于任何需要提交或审阅的英文正文。提示词与判断规则独立于具体项目、课程和数据。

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

这七条是把已积累的经验与外部资料交叉后收敛出的交集，出现在两份以上独立来源里的才算进来。

**1. 句长必须有起伏，不能匀速。** burstiness 是各来源一致的第一信号。notgpt 给了具体阈值：若一段里多数句子都落在 15 到 22 词这个窄区间，起伏信号就没了；把短陈述句和长展开句混着写能显著缓解。写完检查相邻句长度，连续三句都在同一区间就改。此前一份合并稿保留了长短交错，比逐句统一长度的修订版风险更低。知识库命中文章里那句"长-短-长-长"的节奏高亮，和这条一致。

**2. 禁用公式化连接词与总结句。** "Furthermore / Additionally / In conclusion / It is important to note" 和中文的"首先其次、综上所述、值得注意的是"在降 AI 率文和 humanizer 指南里都被点名。结论前置，不写末尾复述。

**3. 少被动、多主动。** 一份审阅稿里出现六处连续被动（`are performed/are matched/is checked`），判定风险更高，依据就是这条。只在施动者确实不重要时保留被动。

**4. 不用冒号、分号、破折号串长句。** 这条**唯一**的效力来自既定的英文写作规范，也就是"句子之间用句号、逗号加常用连接词"。**不要以为改标点能降低检测分**：GPTZero 官方明确说他们的模型对标点变化不敏感，增删一个分号或破折号不参与判定。这里保留这条是因为它让文字更清楚、更少模板感，不是为了骗检测器。把它当"降低 AI 率的技巧"是错的。

**5. 用材料里的具体项替代泛称，但不许编。** GPTZero 把 "generic examples"（换个题目也成立的例子）和 "lack of personal touch" 列为核心信号，知识库方法里最强的对应一条是"填骨头"：每段绑一件真实事实。但检测器要的"个人经验"在学术写作里不能靠编经历满足，那是诚信红线。替代方案是用材料里的具体数字、名称、条件来提供独特性：每段至少一个来自材料的具体项。材料没有就留白，绝不虚构。这样既制造了 AI 难有的具体度，又不越过事实。

**6. 保留限定与不确定，不抹平。** 反复强调的"相关非因果""写明去趋势变号""不显著写成零"属于这条。检测器把"全程确定、语气一致"当信号；真实学术写作本就有 hedging。

**7. 过程证据优先于表面文风。** 所有来源里唯一没有分歧的防线是：能逐条解释内容出处、保留草稿和版本记录、数字可回溯。日志溯源、代码导览、git 多作者历史就是这套。文风只能降低误判，过程证据才能在被质疑时自证。

补充：英文正文中的百分比一律用 `%` 符号，不写单词 "percent"，包括 "5 percent" 这类写法。

## 四、踩过的具体坑（按主题通用化）

这些是实际发生过的，比通用规则更有针对性：

- **冒号分号、句句句号**：一次审阅指出 do 注释像 AI 写的，症状就是这个。改写后说明性注释句末句号从满篇降到 0。通用化：说明性文字不要用整齐的句末标点收束每一句。
- **交付记录式内容**：禁止在正文里写"2026-11-18 added XXX"这类改动记录、版本号、来源工具名。通用化：正文只讲内容，不讲生成过程。
- **超纲语法与过度防御**：代码里表现为用了课程没教的写法和从不触发的防御分支。通用化：文字里对应的是超纲术语堆砌和为免责而生的重复限定，都删。
- **命名混用**：变量前后改名不一致会被判为拼接痕迹。通用化：同一概念全文用一个词，不要同义轮换。
- **symmetry 陷阱**：一份审阅稿把两句合并、两处冒号、句长齐整，读起来更像模板。合并稿保留原句长短交错，风险更低。这说明"润色得更好"和"更像人写"常常相反。
- **时态和大小写漂移**：审计经验把"时态漂移、大小写漂移、多数句无句号、机械命名"列为可接受的 human error，允许保留。通用化：不要全篇强行统一到一种时态或一种开头方式，但只限语气格式层面。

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

本轮重新核对了知识库和联网，下面按"实际取到正文"和"仅见标题高亮"分开标注，避免把没读过的东西当成依据。

**一手经验（可信度最高，已验证）**

- `02_audit/AUDIT_METHODOLOGY.md`：第一、三、四节的主要依据（原项目审计标准已抽取为通用版）。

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

## 七、人类审阅者视角的单一出处

检测器视角之外的信号清单——编辑、评审、教师实际注意到的文本、代码与文件习惯，以及模仿人类做法的安全边界——统一放在 `08_human_signals/HUMAN_REVIEW_SIGNALS.md`。本文件只维护写作规范本身。

## 八、讲稿与设计规则的单一出处

口播稿、收尾页、幻灯片文字与参考文件的调研结论统一放在 `06_design/CREATION_RESEARCH.md`，本文件不重复维护。

## 九、去 AI 味研究补充

检测器看的是统计规律性，不是词表：低 perplexity（用词过于可预测）、低 burstiness（句长均匀）、重复表述和泛泛细节。多个独立来源同意这些信号。分数是概率，不是证据。

可靠的编辑顺序是：起草、朗读、有意变化节奏、删公式化连接词、用材料里的事实替换空泛主张、检查文字是否立场清楚。匹配作者本人写作样本，比套抽象风格形容词更有效。用固定清单做第二遍自查能抓到漏网的：圈出套话过渡词最多保留一个，圈出含糊形容词替换或删除，检查每段是否有短句，没有判断的地方补一个判断。

值得模仿的人类行为是形式，不是事实：缩略语、合适处的第一人称立场、轻度 hedging、具体的日期与人名、不均匀的段落长度。绝不为了显得像人而编经历、数字或日期。建议故意写错别字的来源在这里一律拒绝，理由和前面一样：准确与诚信优先。

检测器对人写文字有误报，对改过的 AI 文字有漏报，并且对英语作为附加语言的使用者有偏差。在课程场景里遵守披露规则，不要把检测器分数当成目标。

## 十、正式报告的语气一致（2026-11-27 补）

- 写给某组织董事会的报告先定人称：客户/受益组织一律第三人称，报告作者才用 we/our。最危险的是同一段里 "the organization should" 与 "our mission / our audience" 并存，读者会分不清作者站在哪一边。
- "We are that partner" 这类句子在三方场景（作者、客户、提案对象）里几乎必然指代错误；改成实体名称比加解释更省字。
- 年份口径是事实，不是措辞：上一年百分比与本年数字同篇并列要视为硬错误；同一数字的不同年份版本（如新闻稿的"前一年"与当年影响报告）不能靠"不标年份"糊过去，定稿只留一个年度。
- 被动继承的 Word run 结构容易藏语法错（如 "resources is"）。改之前先看 run 切分，尽量只替换出错的那个 run，避免整段重排覆盖他人改动。

## 十一、协作讲稿：编辑注记一律无人称（2026-11-28 补）

- 多人共享的 speaker script 里，"you / your" 只应出现在成员**对台下说话的演讲正文**中；编辑注记、Length 行、Status 行、Overlap 提示、delivery note 一律无人称（the slide owner / the team / the slot / cue words）。读者是全体组员，第二人称会让每个人觉得是在被单独指派或代写。
- 高代写观感的措辞：'no script has been written for you here'、'Add only your own wording'、'Fill only your own slide block'。改成中性说明（'Only the memorised first and last lines are supplied here; the middle remains cue words'）。版本痕迹 'kept for reference'、'Earlier table wording' 同样从交付物清除。
- 语速口径统一 100 wpm（约一分钟一页），不要对 ESL 团队套用 130-150 wpm；按此重算每段时长，超限段落标'需由该页负责人精简约 N 词'，不代写。
- 生成/修改任何交付物前，先按 README 目录映射读取对应主题文件（写作→01_writing、设计/口播→06_design、审计→02_audit、偏好→00_preferences），并把这条作为强制规则写进用户级 MEMORY.md。经验库若不被读取即形同虚设。

## 十二、演讲稿断句、呼吸与肢体语言（2026-11-30 补）

- **标点铁律**：演讲稿（speaker notes、notecard、full script）只用句号、逗号。**禁用分号、冒号、破折号**——它们迫使说话者在一口气里链接从句，导致气短、语速失控、重音模糊。
- **句长上限**：单句 ≤ 12 词、单一完整意思。目标语速 **100 wpm**（非 130-150）。每句一个意思，中句跟短句、长句跟短句交替。
- **补气标记**：练习版在**意群边界**标 `/`（吸气点），实战便签不带斜线。句号停 2-3 秒、逗号 1 秒、关键句前后 4-5 秒。
- **爆破音 /k t p/**：词尾送气不释放会吞音；连读串（如 wishes were、transport programme）预留微停顿，**不改词、只改发音节奏**。
- **小教室投影布局**：幕布在身后 → 身体 **45° 开立**，肩膀朝观众；眼神比例 **观众 70% : 屏幕 30%**；激光笔点 1-2 秒即收。
- **手势/移动**：开放手势（掌心朝上/外）、列举用指尖计数；**目的性移动**——强调重点向前半步、转换话题侧步半步，**禁踱步、禁原地摇晃**。
- **便签排版**：单面 4×6 英寸，大号字体，仅首末句全拼、中间 cue words；关键词加粗/下划线；不写完整句。
- **练习闭环**：录音/录像 → 回放查连读卡顿点 → 夸张慢速 5 遍 → 恢复 100 wpm → 计时 ≤ 目标秒数 → 定稿。

## 十三、中文母语团队的目标口语水平口径（2026-12-02 补）

- 用户给出"雅思 X 分"这类口径时，先确认它指**团队已经具备的口语水平**还是**个人备考目标**。两者产出的材料不同：前者做快速检索与分工，后者才做基础训练。
- 若全队都是中文母语且已具雅思 6.5 档口语，交付物不要再写 th 咬舌、v/w 区分、词尾送气等初级纠错。保留高风险数字的读法与术语精度，其余篇幅给结构、边界条件、主答/补位与计时练习。
- 6.5 档执行标准：术语准确、短句、复杂限定拆第二句、可理解优先。救场句用学术措辞，例如区分 estimate 与 uncertainty、先报 scope，不用空泛的 "That is a good question"。
- 多人共用笔记按"谁讲的那页谁主答、另一人补位"写，不按成员姓名写代写稿；练习用短时轮转闭环，只纠数字和口径，不纠口音。

## 十四、纯口头 Q&A 备考材料的去展示化（2026-12-02 补）

- 用户确认现场只有问答、不要求电脑演示、重跑脚本或道具展示时，备考笔记按纯口述场景重构：删除"现场打开图""指着表说""把脚本改名后运行"等展示承诺，改为口述形状与结论。
- TA 的预测问法也要去展示化。"Show me X"改成"Was X done?"，回答里删除"幻灯片这句话要收窄成……"这类改稿建议，因为幻灯片已提交不可改。
- 内部实测痕迹不进口头笔记：脚本写法的行数对比、逐字节一致性、审计过程说明都是修订历史，与答题无关，按交付物不带修订历史准则删除。
- 同一套分工、语速、用法规则若在开头、章节引言、分节备注出现三遍，只留详细的一处，其余改为一行指针。删去"答不上来就等于承认作品不是自己写的"这类施压话术，它不提供答题信息。

## 十五、讲稿硬规则的机械审计（2026-12-02 补）

- 第十二节的标点与句长规则要用脚本核对，不能靠目视：逐句数词并扫描破折号、冒号、分号，再输出超限句。长句拆成两三句短句后，总词数通常只偏移个位数，重新逐词计时即可守住原时长预算。专有名词里的冒号可保留，其余 sentences 一律只用句号与逗号。
- 练习稿可在超过 9 词的句子逗号处标 `/` 作为吸气点，实战便签不带斜线；每句 12 词上限本身已把大多数意群切好，不必逐句加标记。
- 高风险数字读法单独做一张小表放在讲稿旁：percentage points 与 percent 之分、精确系数与标准误差、p 值逐位、希腊字母与下标、粗值与精确值的使用场合。团队已具目标口语档位时只保留这张表，不写初级发音纠错。
- 缓冲语用学术措辞，例如先重述 scope 再回答；避免 "That's a good question" 之类空泛句。问答骨架按 40–50 秒准备，短句分段，段间留停顿。
