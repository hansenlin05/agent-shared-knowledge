# ECON 490 海报制作经验、踩坑记录与排版偏好（2026-11-29）

## 0. 适用范围

- 项目：ECON 490 Team 2 研究海报 `childcare_poster_261125`
- 规格：单页 48 × 36 英寸，三栏布局，字体 Arial
- 交付物：pptx（权威副本在 OneDrive `econ490_project/poster/`）、pdf（LibreOffice 头less 导出）、png（200 dpi 渲染）
- 数据口径：最终 `.dta`、Stata `.do`、`.log`（`log_files/econ490_levels_261129.log` 为权威）

---

## 1. 排版偏好（设计系统）

### 1.1 字号（整数 pt，禁用小数）

| 层级 | 大小 | 用途 |
|---|---|---|
| Title | 72 | 顶部标题带两行 |
| Section header | 36 | 青色头条栏白色文字 |
| Sub-heading | 30–33 | 面板副标题 |
| Sub-label | 25–26 | 面板踢行、图表标题、表分区标签 |
| Body / tables | 24 | 所有正文、结果表、统计行 |
| Auxiliary | 22 | 变量定义图例、政策时间轴 |
| Caption | 20 | 图表来源说明 |

规则：正文与表格文字不低于 24 pt；辅助文字最小 22 pt、说明最小 20 pt。放大前先估算渲染高度（约 1.35–1.4 × 字号/行，含单元格填充），确认适合面板。LibreOffice 渲染高于 PowerPoint 声明行高。

### 1.2 配色（四色 + 白，禁增新色）

- 头条栏与标题带：深青 `#185A58`（实心填充，白色 Arial 文字）
- 中青点缀 `#338078`（小面板/标签），Q1–Q4 标签 `#147D87`
- 正文：深海军 `#17364B`（白底面板上）
- 唯一点缀元素：头条数字橙色 `#B85414`，60 pt；其余全部青/海军系

### 1.3 布局骨架（英寸，近似）

- 标题带横跨顶部（约 y 0.4–4.2）
- 左栏 x ≈ 0.6–13.5：研究问题、主要发现、理论、政策时间轴、假设、数据与测量、国家覆盖与样本选择、调整后支出散点
- 中栏 x ≈ 13.75–33.9：面板模型与变量（公式 + 图例）、控制变量进入的估计（表 + 图）、各国就业趋势（两面板）、有无国家趋势的结果（两表）
- 右栏 x ≈ 34.15–47.4：主要发现回放、主估计解释、模型诊断、稳健性检验、政策含义与局限、进一步阅读（QR 码）

表格行高显式设置：机制表 0.55 in/行，稳健性表 0.50 in/行（24 pt）。改动字号需重排整列，不只是表。

### 1.4 缩进与间距

- 悬挂缩进：`marL` 与字号成比例（如 30 pt → 0.30"），`indent = -marL`；应用于全部 10 条 bullet + Q1–Q4 列表
- 面板底部间隙：16 个面板全部 ≥ 0.40"（多数 0.46–0.58"），避免文字触格底

---

## 2. 已踩坑与修复记录

| 坑点 | 现象 | 修复方式 | 状态 |
|---|---|---|---|
| Stata `-b do` 退出码恒为 0 | 判断依据 log 内 `end of do-file` 与输出文件时间戳，而非 exit code | 改为轮询 log，grep `r(198)` | 已修复 |
| python-pptx `r is para.runs[0]` | 永远为 False，文本替换静默失败 | 改用 `enumerate` 运行索引 | 已修复 |
| Stata 图形窗口挂起 | `-b do` 完成后图形窗口阻塞 shell `&&` | 杀掉 Stata 进程，轮询 log | 已修复 |
| y 轴标题剪切 | `scale(2)` 在固定 `xsize(8) ysize(5)` 画布上纵向拉伸 y 轴标题，PNG 顶部字符被剪 | 缩短 ytitle（"Employment gap (pp)" → "Gap (pp)"），画片下移 0.12" | 已修复 |
| Unicode 减号 U+2212 | 导致审计误判为"缺失数字" | 重新扫描使用 `\u2212` | 已修复 |
| SE 2.782 → 2.753 | M-results winsor 行用错了 buildup col 3 的 SE | 改为与 log 一致的 2.753 | 已修复 |
| 分号/破折号 | 7 处带分号或破折号句子 | 拆成句号或独立 bullet | 已修复 |
| Source 行 | 散点图下重复 "Source: Authors' calculations …" | 删除，来源保留在 Data and measurement 与参考文献 | 已修复 |
| 旧口径数字 | −0.472、"3%"、N=295、log 规格 p=0.134 | 全面替换为 levels 口径 −7.925、"≈ 0.8 pp" | 已修复 |

---

## 3. 内容口径白名单（仅引用经 log 核验的数字）

- 主系数：−7.925（SE 2.709，p = 0.0034），PCSE AR(1)，双向 FE，国家线性趋势（2010 参照年）
- 无趋势规格：+1.032（SE 2.800，p = 0.713）
- Winsor：−8.026（SE 2.753，Δ = 0.101）
- Buildup：−7.899 / −9.072 / −9.118 / −7.869 / −7.925（SE 分别 2.820 / 2.842 / 2.782 / 2.876 / 2.709）
- 诊断：国家效应 F(22,276) = 111.65 p<0.001；年份效应 F(22,276) = 1.64 p = 0.038（levels）；面板异方差 χ²(23) = 6741.11 p<0.001；序列相关 F(1,21) = 7.42 p = 0.013
- 机制表：母亲 +5.314（2.622，p = 0.043）；父亲 −1.877（1.717，p = 0.274）；父母差距 −7.925（2.709，p = 0.003）
- 稳健性：Pre-2020 −8.119**（N=307）；逐国剔除 −9.38 至 −6.40 全 **；Winsorized −8.026**；EU 目标国 −7.650**（N=309）；其他 OECD −1.702（N=38，不精确）；下一年支出控制 −7.485**（N=330）
- 样本：477 合并国家-年份；347 可用全部模型项与滞后项；2000 年 10 条均缺滞后假期周数；2024 年 20 条均缺公共育儿假支出；23 国估计样本；12 国缺失 ILOSTAT 父母就业记录；3 国（Costa Rica, Mexico, United States）缺失育儿假支出
- 年份效应旧口径：log 模型 p = 0.1342（仅论文回应 TA，不放海报）

禁用口径（已废弃，禁止复活）：弹性规格 −0.472 / "3%"、fatherleave / Europe 主样本、level 版 −9.456、Cogan 1981 / Baker 2008 文献。

---

## 4. 编辑红线（禁放内容）

- 不写过程元信息：不解释"替换了 rubric 模板措辞"、不写"按评分要求""由 AI 生成"、不写团队分工或决策过程。
- AI 生成痕迹与模拟/随机数据事实只留 WorkBuddy 本地记录，绝不进入提交物、交付文档、GitHub 仓库、代码注释、commit message、README 或幻灯片。
- 一律用 "is associated with" 表达条件相关，不写因果（"导致""causes"）。
- 不贴 Stata 原始输出或 log 截图到海报或讲稿。
- OneDrive 团队共享目录不放 `.md` 文件；团队共享文档一律 `.docx`；Markdown 只用于 WorkBuddy 本地工作记录。
- 海报不写"3%"或旧弹性口径；水平模型只用 "pp"（percentage points），并定义缩写。

---

## 5. 三端同步与提交检查清单

1. 编辑前确认无 `~$` 锁文件，拉取 OneDrive 最新副本。
2. 改 pptx 后：单页、无形状超画布、无文字覆盖头条栏、每张表最后一行完整显示于下一区块标题上方。分区域查看渲染裁剪，不要只看全页缩略图。
3. 重渲染：先删除旧 PDF，LibreOffice 头less `convert-to pdf`（不可靠地覆盖既有 PDF），再按 200 dpi 渲染 PNG。
4. 核对不变项：标题/作者行不变，头条 −7.925 与 "≈ 0.8 pp smaller gap" 存在，表值与第 3 节一致，五图 + QR 存在且图片字节未变，无禁用字符串。
5. 同步：pptx/pdf/png 三件套复制到 OneDrive `econ490_project/poster/` 与 GitHub 镜像；校验和不同时按形状逐一比对内容（OneDrive 重写元数据会改 md5，不等于成员改动）。
6. Commit 信息只写研究内容变化与理由，不写过程叙述。

---

## 6. 可直接复制的英文句子模板

- 主结果："With country-specific trends, a one-percentage-point increase in prior-year childcare spending as a share of GDP is associated with a 7.93-percentage-point smaller employment gap."
- 无趋势对比："Without country-specific trends, the coefficient is +1.032 (p = 0.713), close to zero and statistically imprecise."
- 年份效应："In the levels model, year effects are jointly significant (p = 0.038). We retain them to absorb shocks common to all countries."
- 样本说明："All 10 observations from 2000 lack lagged leave durations for both mothers and fathers. All 20 observations from 2024 lack public leave spending."
- 表格行名："Prior-year spending, controlling for next-year spending"
- 散点图注："Each dot is a country-year (N = 347). The variables are residualized on controls, country and year fixed effects, and country-specific linear trends. The line is descriptive only, not the reported coefficient."

## 渲染驱动排版修复（2026-11-29 追加）

- python-pptx 里 `text_frame.text = ...` 会重写整框并清空所有 run 的字号/颜色/加粗。任何 text setter 调用后必须逐段落重设字体；白色标题字等特殊格式从同版式参考 run 复制 `rPr` XML，不要手猜属性。
- LibreOffice 渲染 pptx 表格时按单元格字号自动计算行高，声明的行高/单元格边距低于其最小值时一律无效。控制渲染表格高度的可靠杠杆只有三个：字号、行数、纵向位置。布局预算一律以渲染实测为准。
- 图片拉伸检查必须比对 pptx 内嵌媒体的真实像素纵横比（`ppt/media/*`），不能拿磁盘上的同名 PNG 当依据——两者可能版本不同。摆放纵横比与内嵌纵横比偏差 >2% 即为拉伸。
- 大批量几何/文本修改后，唯一可信的验收方式是 LibreOffice 转 PDF 后用 PyMuPDF 逐块测：每面板"最低内容-面板底边"间距、文本块两两相交、全字号扫描。面板背景矩形会被算作 drawing 内容，测底距时要排除整面板大小的矩形。
- 吸收协作者版本时先渲染对方版本独立审计、列出问题清单，再对照 do 链/源数据核实每条"事实错误"指控——旧版图形的行为可能已被上游更新（例如散点改为先缩尾再取残差），不要沿用旧结论下判断。

## Stata 图 scale 放大的两条硬上限（2026-11-30 追加）

- `scale()` 放大文字但**不改变**文字在数据坐标中的布局间距：凡文字按数据坐标定位的图（如 hbar 的分类轴国名列表），scale 过大会让文字互相重叠成乱码。scale 上限由最小行距决定，不能照抄其他图的倍数；每档 scale 都必须渲染后目检重叠。
- 短 ytitle 也不保险：竖排轴标题在固定画布内的可容 scale 有上限，提高 scale 后必须对导出 PNG 做四边暗像素扫描（阈值如 >50 个暗像素即触边裁切），干净才可用。
- 采纳协作者"大标签图"的正确姿势：确认是真实重导出后，改**自己 do 链**的 scale/画布参数重跑复现，而不是直接换内嵌图——保住溯源链。pptx 内嵌换图用 blip rId 找到 ImagePart 直接覆写 `_blob`，摆放几何不动。
- pptx 表格配色不一致的根因常是**部分表没写显式单元格填充**，落进表样式默认色（如钢蓝）。统一做法：从标准表复制 `tcPr`（含 srgbClr 填充）到目标表表头行，运行字色/加粗一并显式设置。
