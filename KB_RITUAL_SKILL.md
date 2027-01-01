---
name: kb-ritual
display_name: 知识库仪式与规则入口
display_name_en: KB Ritual & Rules Entry
description: Use when a task starts, or when reading or pushing shared GitHub repositories, writing back lessons, generating English deliverables or speeches, saving web research, formatting coursework, or starting a large/new task search. 每会话开工仪式与共享知识库规则入口：执行八步仪式（读 PREFERENCES、按主题读文件、fetch 比对、写回、push 核对、扫描、声明已读、独立回顾），并给出写回路由与关键工作规则速览。
description_zh: 当任务开工、涉及 GitHub 共享仓库读写或推送、写回教训、生成英文交付物或演讲稿、联网调研落盘、作业排版、大/新任务启动检索时调用。每会话开工仪式与共享知识库规则入口：执行八步仪式，并给出写回路由与关键工作规则速览。权威源为 GitHub 仓库，本文件是部署副本。
version: 1.2.0
author: Hansen
---

# 知识库仪式与规则入口

**同步与权威源**：GitHub `hansenlin05/agent-shared-knowledge` 根级 `KB_RITUAL_SKILL.md` 为权威源；本文件（`~/.workbuddy/skills/kb-ritual/SKILL.md`）为部署副本，两份保持字节一致。改动流程：先在 GitHub 权威源修改并 push，再用权威源覆盖本机副本；不得反向同步，把本机路径写回公共库。校验命令见文末。新设备恢复：克隆 agent 库，复制本文件到本机 skill 目录，再写本机 `LOCAL.md`。

权威源仓库：`hansenlin05/agent-shared-knowledge`（协作规范，根级 `PREFERENCES.md` 等）与 `hansenlin05/general-reusable-knowledge`（通用方法 `topics/`）。本文件与权威源冲突时以 GitHub 为准。

本地副本路径：按仓库名在用户工作区定位 canonical clone（agent-shared-knowledge、general-reusable-knowledge、web-research 三库并列；只 pull 不 clone，多会话共享同一份工作树）。机器特定绝对路径只记在本机 `~/.workbuddy/skills/kb-ritual/LOCAL.md`，该文件不进 GitHub。

新设备恢复（5 步，完成前不得写回共享仓库）：① 克隆三库到 canonical 路径（具体路径记在 `LOCAL.md`）；② 建立凭据文件（路径记在 `LOCAL.md`，只存令牌值，`icacls` 限制当前用户，令牌不进仓库/日志/git config）；③ 从权威源复制本文件到本机 skill 目录并 `cmp` 校验；④ 用户级 MEMORY.md 只写设备无关指针，本机状态写进 `LOCAL.md`；⑤ 首次 `git fetch origin main` 核对 SHA，重读 README + PREFERENCES 后再写回。完整约定见 `PREFERENCES.md`「新设备 bootstrap」。

## 每会话仪式（八步，纯查询只执行第 1、2、7 步）

1. **前置读取**：读 agent 库 `README.md` 与根级 `PREFERENCES.md`。
2. **按主题读取**：用到某主题（写作、审计、设计、R/Python、人类审阅信号、旅行等）时再读对应文件；路由主题的权威文件在 general 库 `topics/`，不跳过直接读全库。
3. **远端一致性**：改共享仓库文件前 `git fetch origin main`，比对本地 HEAD 与远端 SHA，并看最近 3 条 git log 识别并发会话的改动。
4. **写回教训**：踩坑或学到可复用教训，当轮追加到既有文件；简短、通用、去专名与路径。同一坑出现两次即升格为 PREFERENCES.md 的预防规则，原条目留指针。
5. **推送核对**：当轮 commit+push（内嵌凭据 URL + `-c credential.helper=`）。推送被拒时：pull --rebase → grep 验证本方编辑存活 → 再推 → fetch 核对远端 SHA=本地 HEAD、工作树干净。克隆与改 remote 一律用干净 URL，token 只活在 push 命令的临时变量里；新克隆先核对 remote 不含 token（`.git/config` 也是明文检查面，同步检查覆盖它）。
6. **扫描**：推送前扫描工作树与 git log，确认无令牌明文、无生成口径残留。
7. **仓库声明**：对话中说明本轮涉及哪个仓库、已读哪个文件；未读不写。
8. **独立回顾**：会话内有对既往产出（上轮交付物、既有机制、共享库内容）的实质改动或审查时，做一次独立查漏：抽查 1–2 项既往成果核对当前真实状态（是否退化、遗漏、有更优解），发现的问题当轮修复或列入「已识别未执行」清单；当日日志必须以「独立回顾：<抽查项>→<证据>→<修复/未执行>」格式留痕，没有该格式行即视为未留痕。回顾独立于当次任务目标——不是检查「这次做没做完」，而是检查「之前做的还成不成立、还能不能更好」。

## 写回路由

- 协作规范/踩坑→agent 库；通用方法→general 库 `topics/`；调研发现→web-research；课程数据→课程仓库（提交物留 OneDrive）。
- 课程内容不进跨会话库；任何仓库不写令牌明文。
- **个人事实**：用户透露稳定个人信息（设备、账户、教育、资质状态、偏好）时，当轮写入 ima 领航者库「个人档案·敏感」的对应条目并更新《个人信息_总索引》（同名 REPLACE + 回查字节）。不写 GitHub、不写交付物、不写用户级 MEMORY.md（该文件只留索引路由行）。后续会话涉及相关主题时先读索引，按需取条目。
- **钩子触发记录**：记录动作与格式统一见「高风险操作前置速查卡」，不得只在收尾时补记。月度按触发率精简长期零命中的症状词组，防止速查卡膨胀成噪音（Anthropic skill 度量同款思路）。
- **执行证据遥测**：周报自动化运行 `05_agent_evals/telemetry_collect.py --logs <工作区 memory 目录>` 统计当月「钩子：」「查重：」「独立回顾：」与 evals 结果行（查重行 `查重：<主题>→命中/未命中→读了 <库>`）；当月钩子 0 条或无独立回顾行即判定对应机制未执行，执行证据以脚本统计为准。
- **规则代谢与月度合并（遗忘机制，OpenAI 两阶段记忆同款）**：每月首个开工任务前，对 pitfalls/ 主题文件与 PREFERENCES 升格节做合并审查，每条规则按四种处置判定：ADD（有证据的净新约束才新增）、NARROW（收窄过宽规则的适用边界）、REPLACE（原子替换旧规则并当轮删旧）、RETIRE（前提已消失的移入该主题文件末尾 Archive 小节，标题加 [retired 日期]）。案例节标题缺省视为 active，处置时才改状态；60 天未触发且已被升格规则覆盖的处置为 RETIRE。工作区会话日志同轮升格：反复出现且已成规则的教训保留原节，未升格但有长期价值的事实蒸馏进工作区 MEMORY.md，超 90 天的日志文件移入同级 archive/ 目录。知识库只进不出会稀释检索，修剪与新增同为维护。

## 任务入口速查（按意图走步骤，规则只在引用的文件里，不在此复述）

| 任务意图 | 入口（按序执行） |
|---|---|
| 英文交付物 / 演讲稿 | general 库 `topics/english-writing-and-humanizing.md` §12–13 → 该文件正文规则 → 正文后另段中文说明生成逻辑 |
| 课程作业排版 | 有官方模版/页数要求时模版优先；否则 agent 库 PREFERENCES.md「作业排版」节 → 清元数据 → URL 逐个实测 → PDF 用户自导 |
| GitHub 推送 | `git fetch` + 看最近 3 条 log → 暂存指定文件 → 工作区 `kb-sync.sh` → 核对远端 SHA=本地 HEAD |
| 需求改哪个文件 / 上传同步 | agent 库 `ROUTING_AND_SYNC.md`：需求→文件→镜像映射 + 上传同步 SOP；改共享文件或传 ima 镜像前先读 |
| 新设备接入 | agent 库 PREFERENCES.md「新设备 bootstrap」5 步 |
| ima 镜像同步 | 见 agent 库 `ROUTING_AND_SYNC.md` 上传同步 SOP；推送当轮 REPLACE 并回查字节，不用日期后缀句柄 |
| 联网调研落盘 | 进成稿前写本地调研记录（逐字原文、URL+访问日期、事实/推断/不确定三级、事实边界）→ 交付物只放结论与引用；结论与来源分级当轮回填 web-research 库对应主题文件，同主题并入并把旧条目压成 superseded 指针，新主题建文件并登记 README |
| 旅行附件/证件 | 移入 Travel 工作区附件/ → 英文 ISO 日期命名 → 当轮更新项目内引用 → 证件数据只留本地 |
| 收到新重要文件 / 命名归类 | agent 库 PREFERENCES.md「File and folder naming」→ 当轮改名存入对应桶 → 更新路引 `PATH_INDEX.md`（task-relay 权威源、相对路径）→ 同轮 push 并 REPLACE ima 镜像（本机路径见 LOCAL.md） |
| 团队共享文档 | 一律 Word 等原生格式，禁 Markdown；Markdown 只留工作记录与 AI 同步 |
| skill 装备巡检 | 每周巡检或用户要求时：读已装 skill 清单 → 检索市场候选 → 有价值的列给用户选定后安装 → 结论一行记 LOCAL.md 检索台账 |
| 文档/表格/演示文稿/脑图任务 | 先过 `workbuddy-office-routing` 定路由：Word→`workbuddy-docx`，PPT→`workbuddy-pptx`，表格→`workbuddy-sheetagent`，PDF→`workbuddy-pdf`，脑图→`tencent-xmind`；本地实时编辑走 `workbuddy-local-office-edit` |
| 去 AI 味润色 | 英文正文交付前用 `humanizer`/`humanizer-zh` 过一遍，再按英文正文规则终检 |
| 网站/小程序后端或发布 | 后端需求（数据、登录、存储）→ `cloud-service`；本地项目上线 → `发布为应用` |
| 资料库/知识库建设 | `library` skill：文档、表格、页面、收集表、汇报页 |
| 金融场景（股票/基金/财报/宏观等） | `workbuddy-finance-skill` 总入口，优先级高于其他金融 skill |
| 外部服务接入（连接器/专家） | 连接器候选 → `recommend-plugins`；专家/专家团 → `recommend-experts`；装 skill → `search_and_install_skills` |
| 会话收尾 | 交付前把产物分三类：可复用经验按写回路由进共享库；有价值原文件按 PARA 归类留本地/云盘；临时产物与会话缓存留本地等待周期清理。不在收尾时删除文件。 |
| 跨机接力 | `task-relay` 私人库 `ACTIVE.md` 是全局活跃索引（每项目 4–6 行：状态/停点/下一步/更新时间/交接单指针）；开工先 pull 并读 `ACTIVE.md`，再读对应 `handoff/<项目-slug>.md`（六节，末节记未验证项与假设风险）并与仓库现状核对，不一致就报差异；收尾刷新索引与交接单并 push，材料快照仍按明示或项目 opt-in。交接单不进共享知识库，clone 路径见本机 LOCAL.md。`ACTIVE.md` 的只读语义镜像为 ima `AGENTKB_TASK_RELAY_ACTIVE.md`，每轮推送后 REPLACE，详见 PREFERENCES.md。 |

## 内置 skill 使用原则

- 路由表是「意图→skill」的入口；skill 加载后以其自身指令为准，仪式不重复其内容。
- 同一任务多 skill 串联时按表序执行（如：docx 创作 → humanizer 润色 → 交付前闸门）。
- 内置 skill 只增不删地按需加载，不为未触发的任务预载。

## 关键工作规则速览（完整版见 agent 库 PREFERENCES.md 与 general 库 topics/）

- **动笔前必读**对应主题文件，不读就写=工作无效。
- **开工检索**：大/新任务先查内部库存量（ima 显式 `knowledge_base_ids` 检索 WEBRES/GENKB 与 web-research 主题目录；命中先读库再定是否联网），再检索 skill（`search_and_install_skills`），后 GitHub 成熟项目；需外部服务时先搜连接器（`recommend-plugins`），需专业判断/多角色时搜专家（`recommend-experts`）并推荐候选，给方案、预计 token 与最优推荐，**等用户选定后才开工重活**。检索结论一行记进 `LOCAL.md` 的「检索台账」，避免下轮重查。首次调研某领域同步做相邻风险头脑风暴：易错点、征兆、前人预案，落进调研记录。
- **方案停止点**：命中大/新任务门槛，或用户要求推荐 skill/专家/GitHub 项目/规划方案/模型时，输出推荐与规划后必须停止——以选项列表收尾，等用户明确选择后才执行实质工作，不得在同一轮「推荐完顺便开工」。唯一例外：用户指令中已含「按推荐最优执行」「直接做」「不用问」类明确授权。模型推荐弹卡后同样停止。
- **缺口与建议闭环**：交付、状态汇报或审查中识别出缺口、风险或退化时，同一条消息内必须给处置：首选方案加至少一个备选或更优方案，各写取舍、预计 token 或工作量、推荐项；属方案选择的按「方案停止点」给选项后停止，可自决修复的当轮修。判定为有意设计而非缺口时，写明理由与触发重估的条件，措辞用「非缺口」。不得标「缺口」又写「无需你操作」，不得只诊断不给处置，不得把可自取的核验步骤写成用户待办。
- **大/新任务判定门槛**（任一命中即触发检索）：要新建文件树或工作区；改动跨 3 个以上文件；需要一个此前没用过的外部数据源、工具链或部署目标；用户明确说「做一个新的」。都不命中就按既有主题文件直接做，不检索。
- **子代理调用**：先榨干单代理，仅当子任务独立可验收、长输出需隔离出主上下文、需新鲜复核视角、或需不同工具/模型档时才派。并行读、单线程写；主代理是唯一审计点，交付前必须核验子代理实际文件改动，其自报 done 不算证据。任务简报六要素=目标/输出格式/工具源/边界/验收命令/禁止项；每子代理设轮次与 token 上限，只回传结论摘要（约 1–2k token），不回传原始输出。并发按复杂度定：简单 1、中等 2–4、并行甜点 3–5，无通用最优。多代理总 token 约为单对话 15 倍，不省总量，只省主上下文与墙钟。细则=agent 库 AGENT_PRECISION.md「Subagents」节。
- **英文正文**：ASCII；百分比用 %；阿拉伯数字；加拿大拼写；短句短段无清单；不用破折号/分号/冒号串句；只答所问；推断须标注；括号仅 APA 引用；正文后另段中文说明生成逻辑；演讲稿先读 general 库 `topics/english-writing-and-humanizing.md` 第十二节。
- **模拟值与 AI 生成痕迹**、元追踪只留本地，不进提交物/仓库/注释/commit/README；交付物不带修订痕迹。
- **团队共享文档**一律 Word 等原生格式，绝不用 Markdown。
- **普通读者口径**：文档先结论，术语即时解释，统计细节放方法段。
- **工作区治理**：不滥建 md；分析直接在对话给；改前查他人更新；共享目录不留备份/checklist。
- **标点**：PPT 标题/要点/独立短句不加句号；小数/版本/网址的点不删；聊天不句句加句号。
- **超压缩模式（合并自 caveman）**：用户说「caveman 模式」「省 token」「少废话」时切换电报体——去冠词、客套、铺垫与对冲，技术术语与代码块原样保留；一次开启持续生效直到用户说恢复；警告、不可逆操作确认、顺序多步易误读处例外，正常展开后即恢复；只压措辞，不改变其他 skill 的工作流程结构。
- **R 代码**只用基础管道 `|>`，禁 `%>%`（题面原文除外）。
- **作业排版**：有模版按要求；否则 Times New Roman 12pt、首行缩进、两端对齐、附 title page；清元数据生成痕迹；URL 逐个实测；PDF 用户自导。
- **联网调研**进成稿前写本地调研记录：逐字原文、URL+访问日期、事实/推断/不确定三级标注、事实边界；本地"已核实"≠交付物有活链接；创作调研结论归档 general 库 `topics/creation-research.md`；结论与来源分级当轮回填 web-research 库对应主题文件（同主题并入并压旧条目为 superseded 指针），逐字证据留本地。
- **旅游附件**移入 Travel 工作区附件/，英文命名，当轮更新引用；新重要文件当轮改名归类并更新路引 `PATH_INDEX.md`（权威源 task-relay，相对路径）。
- **会话收尾**：交付前按「经验/原文件/临时产物」三类分流；经验进共享库、原文件按 PARA 归类、临时产物留本地。删除动作不放在收尾环节，也不在会话内即时删文件，交给周期巡检扫描出清单后确认再删。
- **缓存边界**：应用自管目录（workspace、traces、binaries、app、logs、blobs、vendor、cache、file-history）不动，手动删收益低且有破坏风险；用户可安全处置的只有剪贴板图片缓存、旧会话归档、时间戳残留副本。周期扫描只出报告，不自动删。
- **跨机接力**：见上表「跨机接力」行与 agent 库 PREFERENCES.md。`ACTIVE.md` 的只读语义镜像为 ima `AGENTKB_TASK_RELAY_ACTIVE.md`，每轮推送后 REPLACE；当前精简版用户级记忆另有 `AGENTKB_WORKBUDDY_LOCAL_MEMORY_CURRENT.md`，改动当轮 REPLACE；检索副本一律不写任务状态。Notion 不承担接力权威源。
- **本机**：软件默认 D:\Program Files（R 4.5.2、RStudio）；LibreOffice 在 C:\Program Files；断言未安装前实查 C、D 盘。个人云盘（OneDrive、Google Drive）的本机挂载路径见 `LOCAL.md`，匿名分享首选 Drive 原地覆盖。

## 高风险操作前置速查卡（修过两次的坑，行动前必查）

**触发钩子（强制）**：执行下列任一操作前，先 `grep -rin "<症状词>" <agent库clone>/pitfalls/`，命中节先读再动手，不靠记忆；根级 `PITFALLS.md` 是症状索引，可先按症状词定位文件。命中与否都必须在动手前向当日日志写入「钩子：<症状词>→命中/未命中→读了 <主题>」，没有该行即视为前置检查未完成。症状词：改 XML/DOCX→`xml oMath ElementTree`；动云盘文件→`cloud OneDrive sync`；交付含链接→`url link`；产物验证→`render Word LibreOffice`；镜像操作→`REPLACE SAVE`；表格异常→`table grid border`。

**改 XML / DOCX / 文档结构前**
- 先备份原文件；改后用 ElementTree 全量校验子元素顺序与 pStyle 存在性；不用正则改 XML（不可避免时用相对偏移并断言元素数守恒）。
- LibreOffice 能渲染不等于 Word 能打开；按 Word 校验口径验证交付。
- 表格显示异常先修 grid width 与边框层，不动内容。

**交付前**
- 缺口逐项三选一标注：已修复并附证据、已给首选与备选方案、非缺口并附理由与重估条件；结尾「无需你操作」只在前两项成立或确实无缺口时可写。
- 正文里的 URL 逐个实测打开；本地「已核实」不等于交付物有活链接。
- 产物验证看渲染层（转 PDF / 截图），不看文本层；元素查预期区域归属与两两 bbox 重叠，不止边距。
- 运行 `python "<reusable-scripts clone>/05_agent_evals/run_evals.py" --target "<待交付文件或目录>"`；PASS/FAIL/SKIP 结果写入当日日志，FAIL 未修复不得交付，SKIP 只表示没有对应检查对象。
- 清生成痕迹：文档元数据、修订记录、生成口径词。

**动共享仓库 / 远端前**
- `git fetch` 比对 SHA 并看最近 3 条 log；推送后重新 fetch 核对远端 SHA=本地 HEAD，工作树与令牌扫描干净。
- 改前确认并发会话没在改同一文件。

**动云同步文件前**
- 先复制本机副本；改后按内容哈希验证，不看时间戳与大小。
- 判断文件版本只比内容：同名不同内容是常态。

**ima 镜像**
- 只用 REPLACE，禁 SAVE；入库后回查库根与所属文件夹，确认同名唯一、字节相符。
- 无人值守任务只读。

**写代码 / 跑数据**
- lag 在 merge 前算；验证实际改动数，不信 exit code；重跑会冲掉手工格式的先存副本。
- 重命名后 grep 旧名（含前缀）确认零残留；长改写前先存 last known-good 快照，坏档可回放。

## 推送命令速查（完整版=agent 库 PREFERENCES.md「仓库路径与命令速查」）

```bash
TOK=$(cat "$HOME/.workbuddy/credentials/github_hansenlin05_pat.txt")
GIT_TERMINAL_PROMPT=0 git -C "<repo>" -c credential.helper= push \
  "https://hansenlin05:$TOK@github.com/hansenlin05/<repo>.git" main
```

核对：`git fetch origin main && git rev-parse HEAD origin/main`（勿只信 tracking ref）。扫描：`grep -rniE 'ghp_[A-Za-z0-9]{20,}|github_pat_[A-Za-z0-9_]{20,}' --exclude-dir=.git .`。GitHub 连接器无写入权限（403）；http.extraHeader 不可用。

## 三端契约与一致性校验

- GitHub 是规则、方法与证据的唯一权威源；不写机器绝对路径、令牌值或本机状态。
- ima 是只读语义检索副本；镜像头写同步日期与版本，正文不在 ima 内改写。
- 更新镜像一律用 `duplicate_name_strategy: DUPLICATE_NAME_STRATEGY_REPLACE`，同名同库直接覆盖，不留副本。**SAVE 硬禁令**：任何情况下不得用 SAVE 或默认策略更新镜像，SAVE 会生成带时间戳后缀的新条目而不覆盖旧条目，必然制造残留。REPLACE 被服务端拒绝时立即停止并报告，不得降级到 SAVE，不得换个文件名重试。2026-12-08 至 12-10 窗口的 SAVE 残留是一次性历史遗留，不是可复用的回退路径。
- 入库后必须用 `get_knowledge_list` 回查，确认该名只有一条且字节数与源相符。`add_knowledge` 返回的 media_id 不可信：同批多次调用可能返回同一个 id，条目名也可能被自动加时间戳后缀。回查须同时覆盖库根目录与条目所属文件夹；同一文件名可同时存在于两处而内容不同，以文件夹内条目为准。
- **无人值守任务只读**：定时任务与后台巡检一律不写 ima，不调用 create_media / add_knowledge，不删除条目。发现漂移只报告漂移清单与字节差，上传与删除留给有用户在场的当轮会话执行。自动化的职责是检测，不是修复外部状态。
- 检索 ima 一律显式传 `knowledge_base_ids`。不带库过滤时问答型会话条目检索不到，会误判为「库里没有」。
- 本机只放运行副本 `SKILL.md` 与机器配置 `LOCAL.md`；`LOCAL.md` 不进 GitHub。
- **常驻面预算**：本文件上限 25,600 字节，check_sync 的 budget 项核查超限。新增规则优先改写既有条目（REPLACE 优先于 ADD），触顶时先 RETIRE 或合并同义项再加新；细节下沉到 agent 库 `ROUTING_AND_SYNC.md`，本文件只留一行指针。
- **漂移四态判定**：远端差异先 `ls-remote` 核真实远端，再跑 `check_sync.py` 与 ima `get_knowledge_list` 比对字节，按「本地 clone 落后 / 本地缓存落后 / ima 云端落后 / 全同步」定性，仅云端落后才 REPLACE；用户级 `MEMORY.md` 改动当轮 REPLACE 其镜像。细则见 agent 库 `ROUTING_AND_SYNC.md`「Drift diagnosis」。

### 镜像覆盖表（决定哪些文件进 ima）

镜像覆盖清单以 agent 库 `README.md`「ima mirror coverage」表为准，新增文件时同轮登记。原则：规则与方法必镜像，逐字证据与令牌永不镜像。

### 校验三处触发

不只在开工时校验。以下三个时点各跑一次同一组检查：

1. 会话开工前（仪式第 1 步之后）。
2. 每次 push 完成、核对 SHA 之后。
3. 每周固定一次巡检（可并入知识库维护节奏）：三端一致性检查之外，同轮执行一次 skill 装备巡检（见任务入口速查表），核对已装 skill 有无失效或可替代项，避免为已卸载能力写流程。

四项固定检查：skill 双副本哈希、ima 镜像头同步日期、源文件与镜像字节差（差值与头长度相当即视为同步）、ima 云端重复条目扫描（带时间戳后缀的副本与同名重复项，需 get_knowledge_list 全量拉取，含文件夹）。任一项不符即当轮修复，并把触发原因写回 agent 库。前三项由 check_sync.py 覆盖；第四项脚本无法读取云端，须在当轮会话手动执行。

脚本 `reusable-scripts/03_agent_kb_sync/check_sync.py` 覆盖仓库同步、skill 哈希、镜像字节与凭据扫描，任一不符即非零退出。开机与 push 后优先跑它，手工命令只用于排查单项。

```bash
python "<reusable-scripts clone>/03_agent_kb_sync/check_sync.py" \
  --root "<目录：并列放三个仓库 clone>" \
  --cache "<目录：本地镜像组装副本>" \
  --skill-dir "$HOME/.workbuddy/skills/kb-ritual"
```

脚本按 git remote 识别仓库名，不依赖机器路径；看不到的项目报 SKIP，不报 PASS。

### 校验命令

以 git blob 为准，不用 raw URL（其 CDN 有缓存延迟，推送后短期仍返回旧内容）。agent 库克隆目录见本机 `LOCAL.md`。

```bash
git -C "<agent repo>" fetch origin main
git -C "<agent repo>" show origin/main:KB_RITUAL_SKILL.md | sha256sum
tr -d '\r' < "$HOME/.workbuddy/skills/kb-ritual/SKILL.md" | sha256sum
```

Windows 写入工具可能产出 CRLF，远端 blob 是 LF；先去掉 CR 再比内容哈希，否则几十字节的换行差会被误判为漂移。哈希不一致时从 GitHub 权威源覆盖本机副本，并把本次差异当作 pitfall 写回 agent 库。
