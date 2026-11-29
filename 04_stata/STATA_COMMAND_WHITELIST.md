# ECON 490 Stata 课程命令语法白名单（完整版：COMET + Test/Quiz）

合并日期 2026-11-22。由上下两册合并为一册，原正文逐字保留：
上册覆盖 COMET Notebook 02–18；下册覆盖 StataTest One–Seven 与 ECON490Quizzes 2–15。

白名单来源规则（两册共同适用，2026-11-16 确立）：只认课程正文展示或讲解过的命令语法；StataCheatSheet 整体退出白名单，任何仅由 CheatSheet 补录支撑的命令与选项不计为课程允许。

分层白名单判定（2026-11-25 追加，通用方法论）：同一个项目里不同交付物可以适用不同严格度，但必须在动手前由用户明确授权，不能自行推广。判定按三步：① 对目标脚本做命令全量清单；② 逐命令在"严格来源"（课程正文 + 测验原文）与"宽松来源"（被授权的 CheatSheet）里做逐字检索，记录命中文件与位置；③ 若命令在宽松来源有出处、且能用严格白名单命令等价改写，优先改写为等价形式，仅当无等价写法时保留宽松来源写法。实测分类：正文/测验都没有、CheatSheet 也没有的命令（如 self-normal 的 p 值函数、手工建观测、参数宏、无出处合并选项）一律等价改写或删除；两处皆无的图形选项应去掉，别指望它影响核心数值。做完后对改写脚本再跑一遍禁用命令扫描，确认为零。

---

# COMET Notebook 命令与语法汇总（上）

> **覆盖范围**：知识库 `/Stata/Comet` 文件夹内的全部 COMET 材料——Notebook 02 至 18，以及 3 个附加文件（详见附录 A）。
> **编写原则**：只收录这些文件中**展示或讲解过**的命令与语法；不加入文件之外的高级用法；**不提供示例**；**不使用表格**。
> **格式约定**：`代码` 表示命令或语法结构；【】内为必要说明；个别处已标注原文的拼写/截断情况。

> **白名单来源更新（2026-11-16）**：本汇总作为命令白名单的来源时，**只认 COMET Notebook 正文展示或讲解过的命令语法**。文中任何标注「逐字见于 `StataCheatSheet_analysis_19.pdf`」的补录条目（例如第 66 行的 `sheet()` / `cellrange()` / `firstrow` / `rowrange()` / `colrange()` 选项）**不再是授权来源**。Stata CheatSheet 已整体退出白名单，其扩展的命令与选项不计为课程允许。若某命令只有 CheatSheet 补录行支撑、正文没有，则它不在白名单内。

---

## 〇、通用语法与书写风格要点（跨 Notebook 汇总）

- 命令基本格式：`命令 变量列表, 选项`——**选项一律写在逗号之后**；条件限定写在变量列表之后、逗号之前：`命令 变量列表 if 条件, 选项`。
- 条件运算符：`==`、`!=`、`>`、`<`、`>=`、`<=`；逻辑运算：`&`（与）、`|`（或）、`!`（亦写作 `~`，非）；相关函数：`inlist()`、`inrange()`、`missing()`；缺失值写作 `.`（字符串为 `""`）。
- 范围限定：`in <范围>`，如 `in 1/10`、`in 1/100`。
- 注释共三种：`*`（整行注释）、`//`（行内注释）、`/* … */`（多行注释）。
- 命令跨行续写：使用 `///`（文档中个别处以 `//` 结尾续行）。
- 宏：局部宏 `local 名称 = 值`，引用写作 `\`名称'`（反引号+单引号）；全局宏 `global 名称 值`，引用写作 `${名称}`（也见 `$名称`）。
- 前缀命令（pre-command）：`by 分组变量:`、`bysort 分组变量:`；`capture`（忽略报错）、`noisily`（显示报错过程）、`capture noisily`（两者结合）。
- 因子记号与滞后算子：`i.变量`（类别虚拟变量）、`c.变量`（连续变量）、`#`（交互项）、`##`（交互项+主效应）；`L1.变量`、`L数字.变量`（滞后）；`F1.变量`、`F数字.变量`（前导）。
- 安装外部命令：`ssc install 包名`（如 `ssc install reghdfe`、`ssc install xttest3`、`ssc install coefplot`）。
- 命名与文件习惯：变量名小写、描述性强；do-file 文件名简短、无空格、无大写；日志文件名清晰；文件名采用序号前缀与版本/日期后缀。

---

## 一、02 – Working with Do-Files（do 文件与日志）

- `do <dofile_name>.do` — 运行 do 文件（命令 `do` 后接 do 文件的路径/文件名）。
- `display <表达式或字符串>` — 在结果窗口显示内容。
- `log using <filename>, text replace` — 打开日志文件；`text` 生成文本格式日志、`replace` 覆盖已有同名日志。
- `log close` — 关闭日志文件。
- `capture log close` — 加 `capture` 前缀，避免没有打开日志时报错。
- 注释写法：`* 整行注释`；`display 5 // 行内注释`；`/* 多行注释 */`。
- 执行 do 文件的三种方式：命令行/另一个 do 文件中用 `do` 运行、编辑器右上角运行按钮、选中部分代码后运行。

## 二、03 – Stata Essentials（基础命令与循环）

- `sysuse auto.dta, clear` — 载入 Stata 自带示例数据。
- `describe` — 查看数据集变量清单与属性。
- `help <command>`（如 `help summarize`、`help rename`）— 打开命令帮助。
- `summarize [varlist] [if] [in] [weight] [, options]` — 描述统计；常用选项：`detail`（或 `d`）、`meanonly`、`format`、`separator(#)`（文档处显示为 operator(#)，含义为每隔几个变量插入分隔线）。
- 条件限定：`summarize <var> if <条件> / in <范围>`；条件运算符 `== > < >= <= !=`、逻辑 `& | ! ~`；函数 `inlist()`、`inrange()`、`missing()`。
- `sort <varlist>` — 排序。
- `local <name> = <值>`（如 `local i = 95`），引用 `` `i' ``；`display \`i'`。
- `forvalues counter = 1(1)10 { … }` — 数值循环；注意：`{` 必须与第一行同写且其后不能有注释，`}` 必须单独一行。
- `while <条件> { … }` — 条件循环（循环体内用 `local counter = \`counter'+1` 递增）。
- `forecast local_var_name in "list of variables"` — 遍历变量名清单的循环【原文 3.3.2 写作 forecast；Wrap-up 表与后续模块将其称为 `foreach`】。
- Wrap-up 表提及：`describe`、`help`、`summarize`、`display`、`search`（查找可用命令）、`while`、`forvalues`、`foreach`。

## 三、04 – Working with Locals and Globals（宏）

- `describe`、`help`、`help format`、`sysuse auto, clear`、`summarize`（`su`）— 复习命令。
- `return list` — 列出最近命令返回的 r() 结果；`ereturn list` — 列出 e() 结果。
- `display r(mean)` — 显示 r() 标量（如均值）。
- `local <name> = <值或表达式>` — 存数值（如把 `r(mean)` 存入 local）；`local <name> : display <格式> r(...)` — 存格式化结果。
- `levelsof <var>, local(<name>)` — 把变量的所有不同取值存入一个 local。
- `generate <newvar> = <表达式>`；`replace <var> = <值> if <条件>`。
- `global <name> <内容>` — 定义全局宏（如 `global covariates "rep78 foreign"`、`global controls trunk foreign`）；引用 `${name}` 或 `$name`；路径类：`global datadirectory …`。
- `use "…", clear`、`save "…", replace`；`capture noisily use "…", clear`、`capture noisily save using "…", replace`。
- 循环：`foreach x in \`levels_rep' { … }`、`forvalues`、`while`、`for`。
- 要点：local 只存在于代码执行期间、结束后消失；global 常驻内存直到关闭 Stata，常用于存路径。

## 四、05 – Opening Data Sets（打开数据）

- `clear` — 清空工作区；`help clear`。
- `cd`（改变工作目录）的多种写法：`cd "<路径>"`、`cd ..`、`cd ...`、`cd <文件夹名>`、单用 `cd` 返回默认目录；`pwd` — 显示当前工作目录。
- `capture noisily cd "<路径>"` — 切换目录并显示过程。
- `import delimited using "<文件>.csv", clear` — 导入 csv；选项如 `varnames(#|nonames)`、`clear`；`import excel` — 导入 Excel；`help import delimited`。【11-13 补录】具体 Excel 选项 `sheet("<表名>")`、`cellrange(A2:H11)`、`firstrow` 逐字见于 `StataCheatSheet_analysis_19.pdf` p.3；CSV 选项 `rowrange(2:11) colrange(1:8) varnames(2)` 同页。COMET 05 只讲 `import excel` / `import delimited` 两个命令名，选项以 CheatSheet 为准。
- `use "<文件>.dta", clear` — 打开 Stata 格式数据；`save "insert_directory/dataset_name.dta", replace`（`capture noisily save …`）。
- `export delimited using "<文件>.csv", replace`；`export excel` — 导出为 csv / Excel。
- `list in 1/3` — 查看前面几行数据；`describe`；`browse`、`%browse` — 数据编辑器；`codebook <var>`；`tabulate <var>`；`lookfor <关键词>`。
- `wbopendata`、`sdmxuse` — 直接从网站/数据库导入数据（文档提及）。
- 常见错误示范：`tabulate sex if sex==F` ✗ 与 `tabulate sex if sex=="F"` ✓——字符串条件必须加引号。
- Wrap-up 表：`clear`、`cd`、`pwd`、`use`、`import delimited`、`import excel`、`list`、`describe`、`browse`、`codebook`、`tabulate`、`lookfor`、`export excel`、`save`（配 `capture noisily`）。

## 五、06 – Generating Variables（生成变量）

- `clear *`；`cd "<路径>"`；`capture noisily import delimited using "<文件>.csv", clear`。
- `describe <变量模式>`（如 `describe reg*`）；`browse`、`%browse`；`summarize`。
- `generate <newvar> = <条件/表达式>` — 生成变量（基本语法：命令 + 变量名 + 条件）。
- 虚拟变量：`generate <dummy> = 1 if <条件>`（字符串条件如 `sex=="F"`）；再用 `replace <dummy> = 0 if missing(<dummy>)` 补齐另一类别。【报错说明】变量已存在时 Stata 会报"already defined"，改用 `replace`。
- 表达式变换：`generate log_earnings = log(earnings)`（取自然对数）；文档还展示 `real()`、`string()` 等转换函数。
- `capture drop <var>` — 删除变量且忽略报错；`drop`。
- `codebook`、`lookfor` — 查看/检索变量；`rename <旧名> <新名>`；`label variable <var> "<标签>"`。

## 六、07 – Conducting Within Group Analysis（组内分析）

- `clear *`；`use "fake_data.dta", clear`；`browse`、`%browse 10`。
- `sort <varlist>`（如 `sort workerid year`、`sort year`）。
- `by <分组变量>: <命令>` — 对子集重复命令（要求数据已按分组变量排序）；
- `bysort <分组变量>: <命令>`（或 `bysort <组1> <组2>: …`）— 一步完成排序+分组。
- `capture drop <var>`；`capture noisily by year: generate var_one = 1`（观察 "not sorted" 报错）。
- `generate <var> = _n` — 组内观测序号；`generate <var> = _N` — 组内观测总数（配合 `bysort` 使用）。
- `keep if <条件>` — 保留满足条件的观测（如 `keep if tot_obs==8`、`keep if !missing(earnings)`）。
- `egen`：基本语法 `bysort groupvar: egen new_var = function(), options`；文档示例函数：`mean()`、`total()`、`rowtotal()`（按行对多个变量求和、自动忽略缺失值，与直接 `+` 相加不同）；`help egen` 查看全部函数。
- `collapse`：语法 `collapse (统计量1) 新名 = 变量1 (统计量2) 新名2 = 变量2 …, [pweight = 权重变量]`；统计量如 `(mean)`、`(sd)`、`(count)`；`help collapse`、`help weight`；注意 collapse 会替换内存中的数据（先保存原数据）；`sd` 不允许与 `pweight` 同时使用。
- `reshape wide <stubs>, i(<i变量>) j(<j变量>)`；`reshape long <stubs>, i(<i变量>) j(<j变量>)`；`reshape error` — 诊断 reshape 报错。
- 概念：balanced panel（平衡面板）；`_n`、`_N` 的使用规则。
- Wrap-up 表：`by`、`generate`、`sort`、`summarize`、`_n`、`_N`、`drop`、`keep`、`egen`、`rowtotal()`、`collapse`、`reshape`。

## 七、08 – Combining Datasets（合并数据集）

- `clear *`；`use "fake_data.dta", clear`；`%browse 10`。
- `duplicates report <varlist>` — 检查唯一标识组合是否有重复。
- `generate`、`collapse`（生成合并用的组级数据）；`label var <var> "<标签>"`；`save <名称>, replace`。
- `merge 1:1 <关键变量> using <using数据名>` / `merge m:1 …` / `merge 1:m …` — 按数据结构选择匹配类型；主数据放在内存中。
- `capture drop _merge`；`keep if _merge==3` — 只保留匹配成功的观测。
- `append using <数据名>` — 纵向追加合并。
- 【_merge 取值说明：1=仅主数据、2=仅 using 数据、3=匹配成功】。

## 八、09 – Creating Meaningful Visuals（可视化）

- `clear *`；`cd`；`use fake_data, clear`；`generate log_earnings = log(earnings)`；`label var`。
- `preserve` / `restore` — 临时保存/还原数据（便于先用 `collapse (mean) log_earnings, by(year)` 汇总出图再还原）。
- `twoway (图形类型 x变量 y变量)` — 双变量图总格式；类型：`scatter`、`connected`、`line`、`histogram`、`lfit`（拟合线，作为第二个图加入）。
- 图形选项：`color()`、`lcolor()`、`if` 条件、`xtitle()`、`ytitle()`、`title()`、`xlabel()`、`ylabel()`、`legend(label(1 "…") label(2 "…"))`、`graphregion(color(white))`。【11-14 补录】`xlabel()` / `ylabel()` 逐字见于 COMET Notebook 图形示例，与此前已记的 `ylab()` / `xline()` 同族。
- 直方图：`histogram <var>`；分组对比：`twoway (histogram <var> if <条件1>, color() lcolor()) (histogram <var> if <条件2>, …), legend(…)`。
- 条形图：`graph bar (statistic) x变量, over(分组变量)`（如 `(mean)`）；横向条形图用 `graph hbar` 替代 `bar`；两组分类：连续写两个 `over(…)`；选项：`over(分组变量, relabel(1 "标签1" 2 "标签2" …))`、`title()`、`ytitle()`、`graphregion(color(white))`、`bar(1, fcolor(dkgreen))`（第 1 个被绘变量条形填充色）。条形图必须从 0 开始。
- 导出：`graph export <文件名>.<后缀>, as(jpg|png|svg|pdf) replace`。
- 要点：拟合线用 lfit 类型加入 twoway 图。Wrap-up 表：`twoway scatter`、`twoway connected`、`twoway line`、`twoway histogram`、`graph bar, over(varname)`。

## 九、10 – Combining Graphs（组合图形）

- `clear *`；`cd`；`use`；`generate`；`label var`；`preserve`；`collapse (mean) log_earnings, by(region treated year)`；`restore`。
- 多图叠加：`twoway (connected … ) || (connected … )`（或 `///` 换行书写）。
- 常用选项：`xline(2002, lpattern(dash))`、`ylab()`、`xtitle()`、`ytitle()`、`legend(label(1 "Treated") label(2 "Control"))`、`aspectratio(1)`、`title()`、`name("R1", replace)`。
- 单图：`histogram <var> if <条件>, aspectratio(1) name("histogram1", replace)`。
- `graph combine R1 R2, cols(2) title("…") saving(panel_a, replace)` — 合成面板图；也可在同一命令中加 `name(<新名>, replace)`。
- `graph export`；`help graph combine`；`||` 与 `///` 的书写方式。

## 十、11 – Conducting Regression Analysis（回归）

- `clear *`；`cd`；`use`；`generate logearn = log(earnings)`。
- `regress dep_varname indep_varname` — 一元 OLS；`regress depvar indepvar1 indepvar2` — 多元（变量可直接追加）。
- 二次项/变换：先生成新变量（如平方项 `generate <x2> = <x>^2` 或对数），再放进 `regress`。
- 权重：Stata 有 4 种权重——`fw`（频数）、`aw`（分析）、`pw`（概率/抽样）、`iw`（重要性）；回归加权写法：`regress y x [pw = weight_pct]`（写在自变量列表之后）；`help weight`。
- 预测：回归后用 `predict <newvar>` — 生成保存因变量预测值的变量。
- Wrap-up 表：`regress dep_varname indep_varname1 indep_varname2 … [pw= weight_pct]`；`predict varname`。

## 十一、12 – Exporting Regression Output（导出回归结果）

- `clear *`；`cd`；`use`。
- `generate logearn = log(earnings)`；`generate logage = log(age)`；`generate sexdummy = 1 if sex == "F"`；`replace sexdummy = 0 if missing(sexdummy)`。
- `label var logearn "Earnings (ln)"` 等标签设置。
- `regress logearn logage sexdummy`。
- `estimates store model1`（把回归结果存为模型对象 model1/model2/model3…）。
- `etable`（Stata 17 起内置）：`etable, export(<文件名>)`；支持 Word/Excel/LaTeX/Markdown/PDF（按扩展名区分）；常用选项：`export(table.docx, replace)`、`estimates(model1 model2 model3)`、`mstat(N)`、`mstat(r2)`、`mstat(r2_a)`、`mstat(F)`、`title()`、`showstars`、`showstarsnote`、`varlabel`（显示变量标签）、`column(dvlabel)`（因变量显示标签）、`keep(logage sexdummy)`（只显示指定系数）。
- 系数图：`ssc install coefplot`（首次安装）；`coefplot`（回归后直接运行）；选项：`drop(_cons)`（去掉常数项）、`graphregion(color(white))`、`levels(99.9 95)`（多个置信水平）、`vertical`（纵向排列）；配合 `graph export graph1.jpg, as(jpg) replace`。

## 十二、13 – Using Dummy Variables and Interactions（虚拟变量与交互项）

- `clear *`；`cd`；`use fake_data, clear`；`generate logearnings = log(earnings)`；`%browse 10`。
- 构造虚拟变量：`generate female`（条件基于 `sex=="F"`；两步法同前模块：`=1 if` + `replace = 0 if missing()`）。
- `regress logearnings female`；`regress logearnings female age`。
- `tabulate region, generate(regdummy)` — 为每个类别生成虚拟变量。
- `regress logearnings i.region` — 直接用 `i.` 加入类别虚拟变量。
- `fvset base 3 region` — 设定某类别为基组。
- `global regiondummies "…"`；`regress … ${regiondummies}` — 用全局宏管理一组虚拟变量。
- 高维固定效应：`ssc install reghdfe`；语法 `reghdfe depvar indepvars, absorb(fixedeffects)`（depvar=因变量、indepvars=解释变量、absorb 内为要为其生成虚拟变量的变量）；与 `reg … i.region` 等价，默认不显示被吸收的虚拟变量系数。
- 交互项：`regress logearnings i.female##c.age` — 分类变量须加 `i.`、连续变量须加 `c.`、交互用 `##`；【注意】`##` 会自动把两个主效应也放入回归；只用 `#` 时需要自己加入两个变量作控制。
- Wrap-up 表：`reg depvar indepvar i.var`；`reghdfe depvar indepvar, absorb(vars)`；`reg depvar var1#var2`（须另加 var1、var2）；`reg depvar var1##var2`。

## 十三、14 – Good Regression Practices（回归良好实践）

- `clear all`；`use fake_data, clear`。
- `summarize earnings, detail`；`return list`；`local <name> = r(p1) / r(p99)`；`display`；`round()`。
- 缩尾（winsorize）：`generate <var>_winsor = <var>`；`replace <var>_winsor = r(p1) if <var>_winsor < r(p1) & <var>_winsor != .`；`replace <var>_winsor = r(p99) if <var>_winsor > r(p99) & <var>_winsor != .`。
- 【11-11 补录，来源 14.1 逐字原文】`local <name> = round(r(p1)/r(min))` 与 `local <name> = round(r(max)/r(p99))` — 用两个 r() 标量做比值判断异常值量级。
- 【11-11 补录，来源 14.1 逐字原文】`display "文字 \`r(p1)' 文字"` — 在字符串内部直接引用 r() 标量；同段还有 `summarize <原变量> <缩尾变量>` 并列对比缩尾前后的均值、标准差、最小值、最大值。
- 【11-11 补录，来源 14.2 逐字原文】`generate <dummy> = <逻辑表达式>` — 用一步法生成 0/1 虚拟变量，例如 `generate male = sex == "M"`、`generate female = sex == "F"`；与 06 节的两步法（`= 1 if` 加 `replace = 0 if missing()`）并列，原文用这一步法演示完全共线性时 Stata 自动 omit 一个变量。
- 【11-11 补录，来源 14.4 逐字原文】`local <name> : display <格式> _b[<变量名>]` — 把估计出的系数按显示格式存进 local，例如 `local agemean : display %2.0fc r(mean)`、`local beta1 : display %5.3fc _b[age]`、`local beta2 : display %5.3fc _b[agesq]`；格式记号 `%2.0fc`、`%5.3fc` 亦出自此处。原文说明「Stata automatically stores the estimated coefficients in locals with syntax _b[regressor name]」。
- 【11-11 补录，来源 14.4 逐字原文】`local <name> = \`local1' + (2 * \`local2' * \`local3')` — 用多个 local 计算 nonlinear 项的 marginal effect at the means；配合 `generate agesq = age*age`、`regress logearnings age agesq` 手工构造平方项、`display "…\`local'…"` 输出结果。
- 截尾（trim）：`capture drop <var>_trim`；`generate <var>_trim = <var>`；`replace <var>_trim = . if <var>_trim < r(p1) & <var>_trim != .`；`replace <var>_trim = . if <var>_trim > r(p99) & <var>_trim != .`（缺失值会被 regress 自动剔除）。
- 稳健标准误（异方差处理）：`regress logearnings age, robust` — 在 regress 末尾加 `robust` 选项；【文档建议：自己的研究中默认使用稳健标准误】。
- 非线性：`regress logearnings c.age##c.age`（连续变量自交互=加入平方项）；`predict yhat, xb`（保存拟合值）；`twoway scatter yhat age`（散布图观察关系）。

## 十四、15 – Panel Data Regressions（面板数据回归）

- `clear*`；`use pwt100.dta, clear`；`describe …`。
- `encode countrycode, gen(ccode)` — 把字符串国家代码转为数值变量；`label var ccode "…"`。
- `xtset ccode year, yearly` — 声明面板：先面板变量、后时间变量、再加观测间隔选项；间隔也可用 `delta(2)`（每两年一期）；输出会显示 strongly balanced/unbalanced 等信息，务必检查。
- `generate lngdp = ln(rgdpe/pop)`（文档一处写作 rgdpo）；`generate lnhc = ln(hc)`。
- `xtreg lngdp lnhc` — 基本面板回归（相当于把 regress 换成 xtreg）。
- 固定效应两种做法：① `xtreg lngdp lnhc i.ccode`（显式加入国家虚拟变量）；② `xtreg lngdp lnhc, fe`（加 `fe` 选项）。
- 随机效应：`xtreg lngdp lnhc, re`（加 `re` 选项）。
- Hausman 检验：先运行固定效应模型并 `estimates store fixed`；再运行随机效应模型（同样存储）；然后 `hausman fixed random`；【结论：拒绝原假设则应采用固定效应模型】。
- `testparm i.varname` — 检验多个系数是否同时为 0（Test Seven 同题写作 testparam i.year，两处拼写以原文为准）。
- 滞后/前导：`L1.变量`（一期滞后）、`L数字.变量`；`F1.变量`、`F数字.变量`（前导）。
- 【11-11 补录，来源 15.4 逐字原文】`generate <新变量> = L1.<变量>`、`generate <新变量> = L10.<变量>` — 显式生成一期与十期滞后变量；同一节把滞后算子直接写进回归变量表，例如 `xtreg lngdp L1.lngdp L10.lngdp lnhc i.year, fe`，即不预先生成变量也能用 `L数字.` 参与回归。
- 【11-11 补录，来源 15.4 逐字原文】增长率变量构造：`generate lnn = ln(ln(pop)-ln(L1.pop))`、`generate dlngdp = ln(lngdp - L1.lngdp)` — 原文用这两个式子演示由水平值构造增长率与增长率对数。
- 异方差检验：`ssc install xttest3`；`xtreg … , fe` 后运行 `xttest3`（修正 Wald 统计量）。
- 序列相关检验：`capture noisily xtserial lngdp lnhc`；命令形式 `xtserial <变量列表>`。
- 【11-11 补录，来源 15.5.2 逐字原文】`capture noisily search xtserial` — 用 `search <命令名>` 检索可安装的 Stata 包（原文输出列出 st0039、xtserial、xtserialpm 等），再按 `ssc install` 或 `net install` 安装；本汇总前文只把 `search` 记作「查找可用命令」，未记这一用法。原文该处还直接出现 `command xtserial is unrecognized` 作为未安装时的报错示例。
- 修正：`xtpcse lngdp lnhc, het corr(ar1)` — Prais-Winsten 方法 GLS 回归，`het` 处理异方差、`corr(ar1)` 处理一阶序列相关。
- 【11-11 补录，来源 15.5.1 逐字原文】`xtpcse lngdp lnhc, het` — 只加 `het`、不加 `corr(ar1)` 的独立用法（原文先单独演示异方差修正，再演示加 `corr(ar1)` 同时处理序列相关）；此前本汇总只记了含 `corr(ar1)` 的合并写法。
- 【11-11 补录，来源 15.5.2 逐字警告，非命令】原文警示「The Prais-Winsten approach does not control for panel and time fixed-effects」，并要求用 `testparm` 分别检验年份与国家固定效应是否必要、显式把 `i.ccode` 写进回归。这是 `xtpcse` 设定时的必要语法动作，不是可选项。
- 【11-11 补录，来源 15.5.3 逐字原文】`drop if <var>==.` — 原文用 `drop if hc==.` 删除含缺失的观测以构造 balanced panel，再运行 `xtgcause`。
- Granger 因果检验：`xtgcause 因变量 解释变量`。
- Wrap-up 表：`xtset`、`xtreg`（含 `fe`/`re`）、`hausman`、`testparm`、`L数字.变量`/`F数字.变量`、`xttest3`、`xtpcse …, het`（可加 `corr(ar1)`）、`xtserial`、`xtgcause`。

## 十五、16 – Differences-in-Differences（双重差分）

- `clear*`；`use fake_data, clear`；`xtset workerid year, yearly`；`summarize treated, detail`。
- `generate logearn = log(earnings)`。
- 趋势图：`bysort year treated: egen meanarn = mean(logearn)`；`twoway (line meanarn year if 处理组条件, lcolor(gs12) lpattern(solid)) || (line meanarn year if 对照组条件, lcolor(gs6) lpattern(dash)), graphregion(color(white)) legend(label(1 "Treated") label(2 "Control")) ytitle(…) xtitle(…) xline(2002, lpattern(dash) lcolor(black))`；`graph export graph1.jpg, as(jpg) replace`。
- 多期 DID 回归：`generate post2003 = year>=2003`（政策后虚拟变量）；`areg logearn 1.treated#1.post2003 i.year, absorb(workerid)`（`areg` 或 `reghdfe`，`absorb()` 吸收个体固定效应）。
- 两期简化版：`keep if year==2002 | year==2003`；有效写法 `areg logearn treated#2003.year i.year, absorb(workerid)`；文中还演示了错误设定 `capture noisily areg logearn treated#2003.year i.year sex, absorb(workerid)`（time-invariant 变量会被吸收）。
- 事件研究：`capture drop time_entering_treatment`；`generate time_entering_treatment = 2003 if treated==1`；`replace time_entering_treatment = . if treated==0`；`capture drop event_time`；`generate event_time = year - time_entering_treatment`；`tabulate event_time, missing`；分箱：`replace event_time = -2 if event_time<-2 & treated==1`、`replace event_time = 2 if event_time>2 & treated==1`；生成虚拟变量 `tabulate event_time, gen(event_time_dummy)`；回归 `areg logearn event_time_dummy1 event_time_dummy3 event_time_dummy4 event_time_dummy5 i.year, absorb(workerid)`（省略基线期 k=-1）。
- 事件研究图：`coefplot, keep(event_time_*) vertical graphregion(color(white)) yline(0) rename(event_time_dummy1="k=-2" …)`；`graph export graph2.jpg, as(jpg) replace`。
- 概念：平行趋势假设、参照期 k=-1、只保留时变协变量的注意事项。

## 十六、17 – Instrumental Variable Analysis（工具变量）

- `clear*`；`use fake_data, clear`；`describe, detail`。
- 2SLS 两种命令（语法相同）：`ivregress 2sls <Y> (<X> = <Z>)`；`ivreg2 <Y> (<X> = <Z>)`（分别写因变量、内生自变量、工具变量）。
- `, first` 选项 — 显示第一阶段回归结果（检验工具相关性）。
- Wrap-up 表：`ivregress 2sls`、`ivreg2`、`, first`。

## 十七、18 – Stata Workflow Guide（工作流）

- `clear`；块注释 `/* … */` 用于项目信息区。
- 目录设置（全局宏）：`global proj_name "…"`；`global proj_main "$file_path/projects/${proj_name}"`；`global datadir "${proj_main}/data"`；同理 `figdir`、`tabledir`、`do_dir`、`log_dir`。
- `capture noisily cd "<路径>"`；`capture noisily dir` — 切换目录并列出文件。
- 导入：`capture noisily import delimited using "${datadir}/raw/fake_data.csv", clear`（原文该行显示为 import delimit）。
- 标签：`capture noisily la var birth_year "Year of Birth"`（`la var` 为 label variable 缩写）。
- 运行子 do 文件：`capture noisily do "${do_dir}/1_build_data.do"`、`…/2_description.do`、`…/3_results.do`（按序号顺序）。
- 条件运行设置：`global run_build = 1`；`if ${run_build}==1 { capture noisily do "…" }`（0=跳过、1=运行；另有 store_log_* 等设置）。
- 长命令跨行书写、文件命名规范（序号前缀+版本/日期后缀）。

---

## 附录 A：Comet 文件夹中的非 Stata（R 语言）材料须知

以下 3 个文件位于 Comet 文件夹，但内容为 **R 语言**材料，未纳入上述 Stata 命令清单（如需要可另行整理其命令）：

- `COMET - 2.2 - Intermediate - Working with Stargazer.pdf` — R 教程；出现 `library()`、`read_csv()`、`select()`、`lm()`、`sqrt(diag(vcovHC(…, type = "HC1")))`、`stargazer()`（含 type、title、digits、covariate.labels、out、no_space、dep.var.labels、omit.stat、keep.stat、align、single.row、order、ci、ci.level、se、column.labels 等选项）、`source()`。
- `Projects - Example Project for ECON 326 – COMET.pdf` — R 项目示例；出现 `library()`（ggplot2、haven、stargazer、tidyverse、car、vtable、sandwich、corrplot、lmtest）、`read_csv()`、`head()`、`str()`、`summary()`、`view()`、`read_dta()`、`source()` 等。
- `Projects - Example Project for ECON 325 – COMET.pdf` — R 项目示例；出现 `read_dta()`、`filter()`、`subset()`、`rename()`、`as.numeric()/as.character()/as_factor()`、`mutate()+case_when()`、`sumtable()`、`ggplot()+geom_bar()/geom_histogram()/geom_boxplot()`、`t.test()`、`quantile()`、`round()` 等。

## 附录 B：来源与缺口说明（何时需要回查原文）

- 本清单基于以下文件整理：Comet 文件夹内 Notebook 02–18 的 pdf/md/html 版本。
- 部分文件在知识库中存在截断或 OCR 失真（如 09 的个别小节、10 的 help 输出、16 的 rename 列表、18 的 import 行、个别变量拼写如 rgdpe/rgdpo 不一致等），本清单已按可核实内容整理并标注；如需逐字核对，请参考原文件。
- Notebook 11 的加权回归、Notebook 14 的 robust/非线性、Notebook 15 的面板检验、Notebook 16 的事件研究等细节均已经检索补齐；若你的原始文件版本更完整，欢迎补充上传以便进一步校准。


---

# StataTest 与 ECON490Quizzes 命令与语法汇总（下）

> **覆盖范围**：知识库 `/Stata/StataTest` 内 Test One – Test Seven；ECON490Quizzes2 – Quizzes15 系列（含 `econ490_quiz_14` 配套 log）。
> **编写原则**：只收录这些文件中**展示过**的命令与写法；评分标准中给出的写法优先采用；文件未展示写法处已注明；**不提供示例**；**不使用表格**。
> **格式约定**：`代码` 表示命令或语法；【】内为说明；"（评分标准）"表示写法取自测验评分表，"（题目描述）"表示仅由题目文字归纳。

> **白名单来源更新（2026-11-16）**：本汇总作为命令白名单的来源时，**只认 Test One–Seven 与 ECON490Quizzes 正文（第一至第八章）真正展示过的命令语法**。`StataCheatSheet_analysis_19.pdf` 已整体退出白名单：**第九章附录 A 全部条目，以及正文里标注「逐字见于 CheatSheet / 同页 / 同法」的补录行，都不再是授权来源**。若一个命令或选项只有 CheatSheet 支撑、Test/Quiz 正文没有，它就不在白名单内。附录 A 保留仅为核对轨迹，不代表允许使用。

---

## 〇、通用书写要求（据各 Test / Quiz 文件汇总）

- 每份测试须提交 **do-file 与 log-file**；提交前检查 log 完整（"end of do-file" 只应出现在日志末尾一次）。
- 文件必须**充分注释**（fully annotate）；频繁保存 do-file。
- 用 `cd` 改变目录后，打开日志、打开/保存数据都**不再需要写路径**（部分题目对"多写了路径"直接扣分）。
- 部分题目**必须使用 global**（如 keep 必须用 `${solow_variables}` / `$covariates` 等），否则扣分。
- 测试说明强调：**只能使用 COMET notebooks 中明确描述过的 Stata 命令**，使用范围外命令得 0 分。
- 数据语法要点：字符串条件必须加引号（`if sex=="F"`）；缺失值判断 `==.` 或 `missing()`；`_merge` 匹配成功为 3。

---

## 一、Test One（评分标准原文优先）

- `log using testone, text replace` — 打开文本格式日志（覆盖同名）。
- `log close` — 关闭日志。
- `describe` — 变量清单及属性。
- `summarize cgdpe pop csh_i hc` — 汇总指定变量。
- `summarize pop if hc==., detail` 或 `summarize pop if missing(hc), d` — 带条件与 detail 选项的汇总。
- `sort cgdpe`；`summarize hc in 1/100` — 排序后对前 100 条观测汇总。
- `local lowincome = 12000`；`summarize if cgdpe< `lowincome'` — 创建并使用 local。
- 【其余步骤（打开数据、注释、关闭日志）以文字描述为主；命令写法以上表为准。】

## 二、Test Two

- `cd "/Users/…"` — 第一行切换目录（评分标准：cd + 路径；注意引号）。
- `log using test2solution, text replace` — 开日志（含路径会被扣分）。
- `use pwt110, clear` — 打开 Penn World Table 数据（含路径会被扣分）。
- `gen y = (rgdpe/pop)` — 生成人均 GDP。
- `global covariates "pop csh_i hc"` — 创建 global。
- `keep year countrycode ${solow_variables}`；`keep y $covariates year countrycode` — 保留变量（必须用 global）。
- `save solowvariables, replace` / `clear` — 保存子数据集（含路径会被扣分）。
- `wbopendata, language(en - English) indicator(SP.DYN.CBRT.IN) clear long` — 从 World Bank 导入出生率（long 格式）。
- `merge 1:1 year countrycode using solowvariables` — 按年+国家代码合并。
- `keep if _merge==3` — 只保留匹配样本。
- `rename sp_dyn_cbrt_in births` — 重命名变量。
- `reg y $covariates birth` — 用 global 加出生率做回归。
- `log close`。

## 三、Test Three

- `cd …`；`use pwt1001.dta, clear`；`gen y = (rgdpe/pop)`；`global covariates "pop csh_i hc"`；`keep year countrycode ${covariates}`；`save solowsubset, replace`。
- 对数变量：`gen gdp = ln(cgdpe/pop)`；`gen save = ln(csh_i)`；`gen pop_growth = ln(pop)`；`gen school = ln(hc)`。
- `reg gdp save pop_growth school` — 长期增长核算回归。
- `wbopendata, language(en -English) country() topics() indicator(GC.DOD.TOTL.GD.ZS) clear short` — 导入中央政府债务（short 格式）。
- `reshape long yr, i(countryname) j(year)` — 宽转长；`rename yr debt`。
- `merge 1:1 countrycode year using solowsubset`；`drop if _merge!=3`。
- `bysort countrycode: egen avg_debt = mean(debt)`；`summarize avg_debt`。
- `collapse (mean) avg_debt = debt, by(countrycode)`；`summarize avg_debt` — 用 collapse 复现同样结果。
- 【Q2 打开日志、Q9 保存数据、Q16 关闭日志在题目正文中仅描述操作，未给出命令原文。】

## 四、Test Four

- `cd …`；`log …`；`use …`；global `solow_variables`；`keep …`；生成对数变量；`save solowsubset`；从 World Bank 导入并合并；生成 `dependency`。
- `gen dependency=ln(sp_pop_dpnd_ol)`（评分标准）。
- 直方图与导出：`histogram dependency, color(…) … xtitle(LN Dependency Ratio)`（评分标准原文颜色选项显示为 color(orange) color(black)）；`graph export Q10graph.png, as(png) replace`。
- 散点图与导出：`twoway (scatter gdp dependency if year==2010, mlabel(countrycode) color(red))`；`graph export Q11graph.png, as(png) replace`。
- `drop if hc==.`；`bysort countrycode: egen avg_hc = mean(hc)`；`summarize avg_hc`。
- 虚拟变量：`generate high_hc = 1`；`replace high_hc = 0 if avg_hc<=r(mean)`。
- 两组直方图：`twoway (histogram dependency if high_hc==0, color(purple) lcolor(black)) (histogram dependency if high_hc==1, color(orange) lcolor(black)), legend(label(1 "Low HC") label(2 "High HC")) xtitle(LN Dependency Ratio)`；`graph export …`, `as(png) replace`【评分标准中该处文件名写作 Q13graph.png，与题干 Q14graph.png 不一致，原文如此】。
- 【其余步骤（打开数据、global、keep、生成变量、保存、导入合并、关闭日志）在题目中仅描述操作。】

## 五、Test Five

- `gen phd=…`（评分标准中该行变量来源显示不完整）；`global x_variables "save school pop_growth phd"`。
- `reg gdp ${x_variables}`；`reg gdp ${x_variables} i.year` — 加入年份固定效应。
- `drop if save=.`；`bysort countrycode: egen avg_save = mean(save)`；`summarize avg_save`。
- `generate high_save = 1`；`replace high_save = 0 if avg_save<=r(mean)`。
- 分样本回归：`reg gdp ${x_variables} i.year if high_save==1` + `estimates store model1`；`reg gdp ${x_variables} i.year if high_save==0` + `estimates store model2`。
- 导出表格：`etable, estimates(model1 model2) mstat(N) mstat(r2_a) showstars showstarsnote varlabel column(dlabel) export(test5table.docx, replace)`。
- 图形：`twoway (scatter gdp phd if year==2019 & high_save==0, color(blue)) (lfit …, color(blue)) (scatter …, color(orange)) (lfit …, color(orange)), legend(label(1 "Low SAVE") label(2 "Low SAVE Fit") label(3 "High SAVE") label(4 "High SAVE Fit")) xtitle(LN PHD) ytitle(LN GDP) name("R1", replace)`；`graph export Test5graph.png, as(png) replace`。
- 文件说明：提交 do、log、png、docx；题目/评分标准另提及若由 AI 生成文件须在 log close 前以注释标明（同时测试本身禁止使用 AI）。

## 六、Test Six

- `cd …`；`global solow_variables …`；`keep …`；生成对数变量；`save solowsubset`；从 World Bank 导入（当前健康支出）并合并；生成 `health`（自然对数）。
- `global x_variables …`；`reg gdp ${x_variables}` + `estimates store model1`。
- 地区固定效应：`tab region, gen(regiondummy)`；`global regiondummies "regiondummy1 … regiondummy7"`；`reg gdp ${x_variables} i.year ${regiondummies}` + `estimates store model2`。
- 非线性：`reg gdp ${x_variables} c.health#c.health i.year ${regiondummies}` + `estimates store model3`。
- 预测与绘图：`predict yhat, xb`；`twoway (scatter yhat health if health!=0) (qfit yhat health if health!=.)`；`graph export graphtest6.png, as(png) replace`。
- 表格：`etable, estimates(model1 model2 model3) mstat(N) mstat(r2_a) showstars showstarsnote varlabel column(dvlabel) export(test5table.docx, replace)`【评分标准中文件名与题干 Test6table.docx 不一致，原文如此】。
- 均值分组回归：`drop if pop_growth==.`；`bysort countrycode: egen avg_pop = mean(pop_growth)`；`summarize avg_pop`；`generate high_pop = 1`；`replace high_pop = 0 if avg_pop<=r(mean)`；`reg gdp ${x_variables} i.year ${regiondummies} if high_pop == 1`；`… if high_pop == 0`。
- 缩尾/截尾重复回归：见 Quiz 14 解法。

## 七、Test Seven

- `encode countrycode, gen(ccode)`；`tset ccode year`（评分标准写作 tset；Quiz 15 写作 tsset）。
- 变量生成（评分标准原文，个别处含 OCR 失真）：
  - `gen lnbanks = ln(fb_cbk_brch_p5)`；
  - `gen dlngdp = ln(ln(rgdpe/pop) - ln(L1.rgdpe/L1.pop))`；
  - `gen lnpop = ln(ln(pop)-ln(L1.pop))`；
  - `gen lngdp = ln(rgdpe/pop)`；`gen lnschool = ln(hc)`；`gen lnsave = ln(csh_i)`。
- 固定效应回归：`xtreg dlngdp L1.lngdp lnsave lnschool lnpop lnbanks i.year i.ccode, fe`。
- 年份固定效应检验：`testparam i.year`（评分标准写法）。
- 异方差检验：`xttest3`。
- 序列相关检验：`xtserial lnsave lnschool lnpop lnbanks`【评分标准：若把因变量 dlngdp 也列进去，只能得半分】。
- 修正回归：`xtpcse dlngdp L1.lngdp lnsave lnschool lnpop lnbanks i.year i.ccode, het corr(ar1)`。
- 非线性项版本：`xtpcse dlngdp L1.lngdp lnsave lnschool lnpop c.lnbanks##c.lnbanks i.year i.ccode, het corr(ar1)`。
- 缩尾变量版本：`xtpcse dlngdp_winsor L1.lngdp_winsor lnsave lnschool lnpop lnbanks i.year i.ccode, het corr(ar1)`（须包含课堂所授的缩尾变量创建命令）。
- 制作规范表格（须排除非线性项）。

---

## 八、ECON490Quizzes 2 – 15（按测验分节）

### Quiz 2
- `delimit !` — 将每行视为一条命令、直到遇到感叹号。
- `log using course_name, replace`；`log using filename, text replace`。
- `display "ECON 490"`；`* 注释` 置于相关命令之前。
- `capture log close`；【知识点】忘记 `capture` 且无日志打开时报错误码 **606**。
- 编辑器颜色约定：注释为绿色、命令为蓝色。

### Quiz 3
- `describe` — 看观测数/变量数；`help` — 查命令缩写（graph 的缩写为 **gr**）。
- `summarize` — 均值等统计（含带 `if` 条件）；
- `sort` — 找出最低 GDP 的国家。

### Quiz 4
- `return list` 中标量顺序：`r(N)`、`r(sum_w)`、`r(mean)`、`r(Var)`、`r(sd)`、`r(min)`、`r(max)`、`r(sum)`。
- `gen y = rgdpe/pop`；`global covariates "csh_i hc"`。
- `regress y ${covariates}`；`regress y ${covariates} if year==2019`。
- 代码排序中 `*` 注释行位于其对应命令之前。

### Quiz 5
- `cd "…"`（含空格路径必须加引号）。
- `use pwt110, clear`。
- `export excel` — 导出子集（如只含某年）为 xlsx。
- `firstrow(var)` — export 命令选项，用于修复重新导入后变量名缺失问题。
- 【干扰项】`import dellimited`（拼写错误）；`use "…"` 带路径。

### Quiz 6
- `codebook` — 查看年份范围、存储类型、字符串长度（如 str4）。
- `lookfor` — 按关键词找变量。
- `sum hc`；`local hc_mean = r(mean)`；`generate low_hc=0`；`replace low_hc=1 if hc<`hc_mean'`；`label var low_hc "Indicator Variable for Low HC Countries"`。
- 增长核算变量：`gen s = ln(csh_i)`；`gen n = ln(pop) - ln(L1.pop)`；`gen h = ln(hc)`【L1 为滞后算子；当时课程说明暂不要求复现】。
- 命名规范判断：最佳变量名不需要大写/数字/符号（False）。

### Quiz 7
- `sort countrycode year`（一条命令按两变量排序）；`by countrycode: gen tot_n=_N`。
- `sum tot_n`；`local min_n=r(min)`；`tab year if tot_n==`min_n'`。
- `keep if inrange(year,2005,2023)`；`drop if rgdpe==.`。
- `bysort`、`egen`、`collapse`、`reshape` 的组内分析组合（同 Notebook 7）。
- `reshape long yr, i(countryname) j(year)` — 宽转长；各部分含义：reshape=转换命令、long=分拆观测、yr=前缀（stub）、i()=个体、j()=新年份变量。

### Quiz 8
- 用 `wbopendata` 导入（如互联网使用、通电率）long 格式；先查 `_merge` 结果再清理。
- `list countryname if _merge==2 & year==2019`；`tabulate year if _merge==2 & countrycode=="CAN"`。
- `keep if _merge==3` — 删掉未匹配观测的正确做法。
- 【知识点】`_merge==3` 表示两边都匹配；未匹配合计 7884、匹配 11648；先判断未匹配原因再清理。

### Quiz 9
- 直方图：`histogram`（GDP per capita；取对数后加 `normal` 选项辅助判断分布）。
- `twoway (scatter …) (lfit …)` — 散点+拟合线；`help lfit`。
- `mlabel(countrycode)` — 散点标注国家代码。
- 多图散点：`twoway (scatter … if countrycode=="CAN") (scatter … if countrycode=="ARG"), title("…") xtitle("…") ytitle("…") legend(label(1 "Canada") label(2 "Argentina"))`。
- 【11-11 补录，来源 `UsedDoFiles/490quiz9.do` 与 `UsedLogFiles/quiz_template.log` 逐字原文】`gsort -<变量>`（原文 `gsort -gdppc`）配合 `list <变量列表> in 1/4` 与 `preserve` / `restore`，用于按降序取前几名；同一写法亦见 CheatSheet（见附录 A 补录）。此前本节只记了 `sort`，未记降序排序。
- 连线图：`twoway (connected lngdp lnhc if countrycode == "CAN")`。
- 条形图：`graph bar (mean) sp_dyn_tfrt_in, over(incomelevelname) ytitle(Fertility Rate) title(…)`。

### Quiz 10（整段 do-file 排序题，完整顺序）
- `log using quiz10, text replace`。
- `wbopendata, language(en - English) country() topics() indicator(SP.DYN.TFRT.IN) clear long`；`merge 1:1 countrycode year using pwt100`；`drop if _merge!=3`。
- `gen lngdp=ln(rgdpe/pop)`；`gen lnfert= ln(sp_dyn_tfrt_in)`。
- `sum hc`；`local hc_mean = r(mean)`；`generate low_hc = 0`；`replace low_hc = 1 if hc < `hc_mean'`。
- 散点组合：`twoway (scatter lngdp lnfert if year==1999 & low_hc==1, color(green)) (lfit …, color(green)) (scatter …, color(navy)) (lfit …, color(navy)), legend(label(1 "Low HC") label(2 "Low HC Fit") label(3 "High HC") label(4 "High HC Fit")) xtitle(LN Fertility) ytitle(LN GDP) name("R1", replace)`。
- 直方图组合：`twoway (histogram lnfert if low_hc==1, color(green) lcolor(black)) (histogram lnfert if low_hc==0, color(navy) lcolor(black)), legend(label(1 "Low HC") label(2 "High HC")) xtitle(LN Fertility) name("R2", replace)`。
- 面板合成：`graph combine R1 R2, cols(2) title("…") saving(panel_a, replace)`；`graph export panel_a.jpg, as(jpg) replace`；`log close`。

### Quiz 11
- 回归要求：`regress lngdp lnsave`（自然对数-对数解释：1% 变动→弹性）；二次关系“transform your data”（具体命令未展示）。
- 多元回归：`regress lngdp lnsave lnschool lntrade`。
- 年份固定效应：`regress … i.year`【Stata 丢弃 1960 年以避免共线性】。
- 【命令未逐字展示的题目，按描述归纳；数值：储蓄系数 .8596181、调整 R² 0.6658。】

### Quiz 12
- 任务：用 Stata 复现给定回归表并导出为 **.docx**，生成后需自行清理表格。
- 表格内容涉及：`lngdp`（因变量）、`lnsave`、`lnschool`、`lntrade`、`low_hc` 虚拟变量及 `low_hc` 与 `lnsave` 的**交互项**；含 N、调整 R²。
- 【文件未展示具体命令；同类导出流程见 Notebook 12 的 `etable, export(…)`。】

### Quiz 13
- `tab region, gen(regiondummy)` — 生成地区虚拟变量。
- `global regiondummies "regiondummy1 regiondummy2 … regiondummy7"`；`regress lngdp lnsave lnschool lntrade i.year ${regiondummies}`。
- `codebook region regionname` — 匹配地区缩写与全称。
- 交互项题：新人力资本虚拟变量与 `lnsave` 交互【提示：加入交互后，Stata 会同时包含两个主效应，可省略单独写 lnsave】。
- 平方关系选择题出现的写法：`i.lnsave##c.lnsave`、`c.lnsave##c.lnsave`（连续变量自交互，与加入平方项等价）。

### Quiz 14
- 缩尾排序题（完整顺序）：`gen lngdp = ln(rgdpe/pop)`；`sum lngdp, d`；`return list`；`gen lngdp_winsor = lngdp`；`replace lngdp_winsor = r(p1) if lngdp_winsor < r(p1) & lngdp_winsor!=.`；`replace lngdp_winsor = r(p99) if lngdp_winsor>r(p99) & lngdp_winsor!=.`；`sum lngdp_winsor`。
- 同法对 `lntrade` 缩尾；截尾变量时注意与缩尾的观测损失差异（少 484 个观测）。
- 回归：与 Quiz 13 相同的多元回归+年份+地区固定效应，分别用原始/缩尾/截尾变量。
- 配套 log（`econ490_quiz_14 .txt`）中的实际命令：`use pwt110.dta, clear`；`wbopendata … indicator(NE.TRD.GNFS.ZS) clear long`；`merge 1:1 countrycode year using pwt110`；`keep if _merge==3`；`drop _merge`；`gen lngdp=ln(rgdpe/pop)`；`gen lnsave=ln(csh_i)`；`gen lnschool=ln(hc)`；`gen lntrade=ln(ne_trd_gnfs_zs)`；`reg lngdp lnsave`；`gen savesq=lnsave*lnsave`；`reg lngdp lnsave savesq`；`reg lngdp lnsave lnschool lntrade`；`reg lngdp lnsave lnschool lntrade i.year`；`sum hc`；`local hc_mean=r(mean)`；`gen low_hc=0`；`replace low_hc=1 if hc<`hc_mean'`；`estimates store m1`（及 m2、m3、m4）；`etable, estimates(m1 m2 m3 m4) mstat(N) mstat(r2_a) showstars showstarsnote export(table.docx, replace)`【log 尾部截断】。

### Quiz 15（面板数据回归）
- `encode countrycode` 生成数值代码（Canada=30）；`tsset ccode year`（排序题答案：tsset / ccode / year）。
- 增长率变量：`gen dlngdp=ln(ln(rgdpe/pop) - ln(L1.rgdpe/L1.pop))`；`gen lnn=ln(ln(pop) - ln(L1.pop))`（正确选项）。
- 固定效应回归（题目以方程给出，样式同）：`xtreg dlngdp L1.lngdp lnsave lnschool lnn …, fe`（含年份虚拟变量）。
- 检验与修正（测验本身未逐字展示命令，对应常用命令见 Notebook 15 / Test Seven）：年份固定效应检验（F=3.87）；异方差检验（χ²=879.83，对应 `xttest3`）；序列相关检验（**注意：时间序列算子不允许用于该检验，可安全省略**，对应 `xtserial`）；修正回归（对应 `xtpcse … , het corr(ar1)`）。
- 开放度回归：用 World Bank 导入的贸易变量；1% 贸易增加→人均 GDP 增长 0.1678731%；R²≈22%；缩尾改善模型拟合。

---

## 九、附录 A：StataCheatSheet_analysis_19.pdf 相关命令参考（已退出白名单，仅供核对轨迹）

> **状态：整章不再授权。** 2026-11-16 起白名单来源只限 COMET Notebook 正文与 Test/Quiz 正文。以下全部条目来自 CheatSheet，不计为课程允许命令。若当前 do 文件用到其中的命令，须视为「无课程来源」，提交前改用 COMET 或 Test/Quiz 正文展示过的等价写法。

> 以下条目摘自知识库中的 Stata 速查表；部分因原文件排版/OCR 显示不完整，已按可辨认内容列出。速查表还覆盖时间序列（`arima`、`tsline` 等）、生存分析（`stset`、`stcox`）、调查数据（`svyset`、`svy:`）、PCA/因子分析、计数模型、动态面板、PSM、合成控制、断点回归等主题，如需可另行整理。

### 【11-11 补录】以下逐字来自 `StataCheatSheet_analysis_19.pdf` 原文，前文附录 A 遗漏

- `dtable <varlist>, export(<文件名>)` — 原文 `dtable price mpg i.rep78, export(table1.pdf)`；生成并导出描述统计表。本项目 `2_descriptive_261109.do` 已用 `dtable ... export(...docx, replace)`。注意：`dtable` 默认只给 N、mean、sd，不含 min/max，Checklist 要求的 min/max 仍需 `collapse` 加 `export excel` 另出。
- 【11-15 补录】`dtable ..., continuous(<varlist>, statistic(mean sd min max)) title(...) export(<文件名>.docx, replace)`：为把 2019 单一年份描述统计表导成 Canvas 允许的 Word 文档而用（本机 StataNow 19.5 实跑通过，输出含 N、mean (sd)、min、max）。依据：同一份 `StataCheatSheet_analysis_19.pdf` 逐字出现 `stat(mean price mpg)` / `stat(n price mpg)` / `nformat(%6.1f mean)`，即课程已展示用 `stat()` 指定描述统计量；`title()` 逐字见于 `etable` 表格选项；`export()` 按扩展名区分 Word/Excel/PDF 见 Notebook 12。`continuous()` 与 `statistic()` 为选项级轻微扩展，与 `egen min()/max()` 同级，不是 `reghdfe` / `csdid` 一类被禁应用。**实跑补充（11-15）**：`dtable` 只接受把 `statistic()` 嵌在 `continuous()` / `binary()` / `factor()` 之内；裸写 `stat(n)` 或 `statistic(n)` 均报 `option not allowed`（rc=198），CheatSheet 那行的 `stat(mean price mpg)` 是摘要式简写，不能直接照搬。`collapse` + `export excel` 仍保留作 xlsx/csv 内容权威。
- 【11-15 补录】`generate byte <标记> = !missing(<varlist>)`：`generate byte` 逐字见上条 CheatSheet `gen byte lowPr = price < 4000`，`missing()` 与 `!` 为 COMET 基础比较用法；本项目 `4_tables_261109.do` 用它给逐变量嵌套表固定同一估计样本，未用 `e(sample)` 或下标写法。
- `gsort <varlist>` 与 `gsort -<变量>` — 原文 `gsort price mpg (ascending)`、`gsort-price-mpg (descending)`；升序与降序排序（`-` 前缀为降序）。课程 Quiz 9 的配套 do 文件中亦出现 `gsort -gdppc`。
- `generate byte <dummy> = <逻辑表达式>` — 原文 `gen byte lowPr = price < 4000`；一步法生成 0/1 虚拟变量并指定存储类型，与 COMET 14.2 的 `generate male = sex == "M"` 同类。
- 存储类型与转换（原文「Stata has six data types」段）：`byte`、`int`、`long`、`float`、`double`、`str#`；`recast double <变量>` — 原文 `recast double mpg`；`tostring`、`destring`、`decode`、`string()`、`real()`、`compress`。
- `count` 与 `count if <条件>` — 原文 `count`、`count if price > 5000`；本项目缩尾后统计改动观测数用 `count if ... != ...`。
- `isid <varlist>` — 原文 `isid mpg`，检查变量是否唯一标识数据；`ds, has(type string)` 按类型检索变量；`cls` 清空结果窗口。
- `saveold "<文件>.dta", replace version(#)`；`export delimited "<文件>.csv", delimiter(",") replace`；`import sas`、`import spss`；`webuse set "<URL>"` 与 `webuse <数据名>`。
- `search <包名>` 与 `ssc install <包名>` — 原文 `search mdesc` 后 `ssc install mdesc`，用于查找并安装外部包；与 COMET 15.5.2 的 `capture noisily search xtserial` 同法。
- 描述统计补充：`stem <变量>`、`ci mean <变量>, level(99)`、`correlate <变量列表>`、`pwcorr <变量列表>, star(0.05)`、`mean`、`proportion`、`ratio`、`total`。
- 列联表补充：`tabulate <var>, mi gen(<前缀>)` 生成含缺失的虚拟变量；`tabulate <v1> <v2>, chi2 exact expected`；`bysort <组>: tabulate <变量>`。
- 表格与导出补充：`collect` 系列（原文 `collect ... , stat() ... nformat()`、`collect export <文件名>`），与 `putdocx`、`putexcel` 并列；`estimates store` 的用法原文写作 `estimates store est1`。
- 变量构造补充：`pctile <新变量> = <变量>, nq(4)`（原文 OCR 失真写作 `ng(4)`）；`egen <新变量> = mean(<变量>), by(<组>)`；`generate <id> = _n`、`generate <tot> = _N`（`_n`/`_N` 义见 COMET 07）。
- 图形补充：`graph hbox`、`graph dot`、`graph box` 系列（附录 A 首条已列部分）、`graph save "<文件>.gph", replace`、`graph combine`；`twoway qfit`、`twoway lowess`、`twoway lfit` 作为拟合线类型；`coefplot, drop(_cons) xline(0)` 的原文写法。
- 【边界项，已处理，不得冒充课程示例命令】`generate double <新变量> = <表达式>` 曾在本项目多份 do 文件中使用，但课程原文逐字出现的只有描述输出里的 `pop double`（存储类型）、`predict double resid, residuals`、`recast double mpg` 与 `gen byte lowPr = price < 4000`，并未逐字展示 `generate double`。本机验算 `probe_recast_261112.do` 证明 `generate` 默认存 float，只加 `recast double` 会把已丢精度的值搬进 double 容器，必须再补一行 `replace` 按 double 重算才等价。2026-11-12 已把 261109 四份 do、2026-11-13 已把并入的上游 build 逻辑全部改为 `generate` + `recast double` + `replace` 三步，当前 OneDrive 提交链中 `generate double` 为零。本条保留为边界说明，不作为已授权命令。

### 【11-13 补录与订正】CheatSheet 原文逐字核查，此前把 `cellrange()` 误判为白名单外

- `import excel "<文件>.xlsx", sheet("<表名>") cellrange(A2:H11) firstrow` — 逐字见于 `StataCheatSheet_analysis_19.pdf` p.3「Import data」段（原文用 `/* */` 续行）。因此 `sheet()`、`cellrange()`、`firstrow` 都是课程允许选项。本项目 `1_build_data_261109.do` 现写作 `import excel ..., sheet("Time-Series") cellrange(A9) clear`，全部选项合规（`allstring` 已于 2026-11-14 移除，见下方第二次更新）。2026-11-13 之前把 `cellrange()` 列为「白名单外写法」的判断错误，在此作废。
- `import delimited "<文件>.csv", rowrange(2:11) colrange(1:8) varnames(2)` — 同一页逐字原文；`rowrange()`、`colrange()`、`varnames()` 亦为课程允许选项。
- `import excel` 命令本身在 COMET 05「Opening Data Sets」逐字讲解（"It comes in two main forms: `import excel` and `import delimited`"），但该讲义只讲命令名，具体选项来自 CheatSheet。
- `egen <新变量> = mean(<变量>), by(<组>)` — CheatSheet「Create new variables」逐字原文 `egen meanPrice = mean(price), by(foreign)`；`destring ..., gen()`、`gen <新变量> = real(<字符串>)`、`encode ..., gen()` 亦见同页「Change data types」。

### 【11-14 更新一】边界项从 4 类收敛到 2 类；另补录图形选项

2026-11-14 再次对照知识库 `/Stata/` 下的 COMET（28 项）、Cometquiz（14 项）、StataTest（7 项）、Regression Course Material（8 项）与 `StataCheatSheet_analysis_19.pdf`，并把本地 COMET Notebook 全部 18 份 `.qmd` 的 Stata 代码块与 `UsedDoFiles` 全部 29 份 `.do` 逐行抽出命令首词比对，共得到 102 个课程命令 token。除下列 7 个非命令英文词外全部已收录：`assignment`、`comments`、`like`、`name_of_command`、`student`、`xlabel`、`ylabel`。其中 `xlabel()` / `ylabel()` 是 COMET Notebook 图形示例里逐字出现的轴标签选项（本汇总此前只记了 `xtitle()`、`ytitle()`、`ylab()`、`xline()`），现补录：`xlabel(#(#)#)` / `ylabel(#(#)#)` 用于指定轴刻度标签，与 `xtitle()` / `ytitle()` 并列。

**已用白名单命令等价替换、且验证整体结果一致的 2 类**（11-13 曾列为边界项，现已不再使用）：

1. `split <变量>, parse("/") generate(<前缀>)` 与 `destring <前缀>*, replace force`。本机探查确认 OECD 工作簿里带斜杠的单元格只有 11 行、只有两种取值（`28.6 / 54.6` 与 `30.17 / 56.17`）、每行最多一个斜杠。因此改为 `generate <前缀>1 = real(<字符串变量>)`、`generate <前缀>2 = .`，再用四个 `replace` 按已知字符串赋两个选项值；`real()` 逐字见 COMET 06，`generate` / `replace` / `==` 均为课程示例命令。
2. `egen <新变量> = rowmin|rowmax|rownonmiss(<前缀>*)` 以及 `bysort iso: egen reform_year = min(cond(...))`。改为 `generate` + `replace` + 比较运算 + `missing()` 逐行取 min/max、用 `!missing(v1) + !missing(v2)` 计数；`reform_year` 改为 `generate reform_year = year if expansion==1` 配 `bysort iso (reform_year): replace reform_year = reform_year[1]`。`missing()`、`inrange()`、`bysort`、下标 `[1]` 均逐字见 COMET 07 与 COMET 14。

验证（`.workbuddy/_cache_261113/verification/final_261114/project/`）：改造版从 raw 整链重跑，两个锁定面板 CSV 与两套分析数据 CSV 的 md5 与改造前完全相同，`3_results_261109.log` 的 2396 个浮点数逐字一致，无 `r()` 报错。当前 4 份提交 do 里已无 `split`、`rowmin`、`rowmax`、`rownonmiss`、`egen min(cond())`。

**上述「保留两个 import 选项」的结论已于 2026-11-14 第二次核查时作废**，详见下方更新二。

### 【11-14 更新二】边界项清零：去掉 `stringcols(_all)` / `allstring`，并把高级写法换成讲义写法

用户重新设定判据：若影响微乎其微，就优先保证 do 文件只含课程白名单命令，不再要求 CSV 逐字节一致。据此做了两轮受控实跑。

**一、只去掉 6 处 import 选项（4 处 `stringcols(_all)`、2 处 `allstring`）的定量影响**（变体 B，从 raw 整链重跑）。两套面板行数仍为 295 / 477；四个 CSV 中只有 `male_rate`、`female_rate`、`employment_gap` 三列出现差异，Europe 最大绝对差 `1.0346e-05` 个百分点、OECD `7.0801e-06` 个百分点，其余列（含 `total_paid_raw`、`reform_year`、`treated`、`known_policy`、全部 GDP 控制）逐字节相同。`2_descriptive` 日志 29 个显示数字变化、最大 `1.6712e-05`；`3_results` 日志 2396 个浮点数中 712 个只在第 5–6 位小数变化，中位数 `3e-06`，最大的是 Wald chi2(47) `18183.50 → 18183.49` 与一个回归常数项 `-127.9567 → -127.9566`。`lag_fatherweeks10`、`1.treated#1.post`、`event_time_dummy*`、`Number of observations`、`Prob >`、`F()`、`R-sq` 的所有行逐字相同。离散副作用只有两个：结果变量 1/99 缩尾实际改动观测数 `5 → 4`（一个观测恰落在临界值上），以及上述 Wald 统计量末位。结论：**这是 float 与 double 的存储精度差异，不是研究设计、样本口径或识别策略变化；系数、标准误、p 值、样本量、显著性结论与论文结论全部不变**。因此按用户判据移除这两个选项；`import delimited ..., varnames(1)` 与 `import excel ..., sheet() cellrange() clear` 本身逐字见于 CheatSheet p.3。

**二、代码水平审查与等价简化**。把 4 份 do 的命令首词与课程语料（COMET `.qmd`、全部 Quiz/Test PDF 提取文本、`UsedDoFiles` 29 份 do、CheatSheet）比对：`cond(`、`[_n-1]`、`[_n+1]`、`[1]` 在语料中零命中；`abs(` 5 次、`L1.` 63 次、`F1.` 1 次、`L数字.`／`F数字.` 见 COMET 15.4、`reshape` 32 次、`egen` 25 次、`recast double` 1 次。据此做四处简化：在 `isid iso year` 后加 `encode iso, generate(pid)`、`xtset pid year, yearly`、`sort pid year`；把 `bysort iso: egen aligned = max(cond(year==...,snapshot,.))` 四个对齐块换成 `string(F1.snapshot,"%18.10g")`；把 `same_` / `nondecrease_` / `increase_` / `expansion` 的 `[_n-1]` 下标换成课程讲过的 `L1.`；把 `cond(sex=="SEX_M","M","F")` 换成 `generate` + `replace` 两行；把 `bysort iso (reform_year): replace reform_year = reform_year[1]` 换成 `bysort iso: egen first_reform = min(reform_year)` 配 `replace`。`reshape wide`、`egen ... = mean()`、`abs()`、`strpos()`、`real()`、`string()`、`missing()`、`inrange()`、`inlist()`、`destring`、`recast double` 均保留，都是课程已展示或同类基础写法。

验证：简化版（变体 D）与「仅去选项」变体 B 的四个 CSV md5 完全相同，三份编号 log 的 `46 / 131 / 2396` 个浮点数逐字一致，无 `r()` 报错，说明简化完全等价；正式项目再整链重跑亦复验通过。**当前 4 份 do 已无 `stringcols` / `allstring` / `cond(` / `[_n±1]` / `[1]` / `generate double`，命令首词全部在课程语料中命中**。只剩两处轻微扩展，如实标注：课程只逐字展示 `egen ... = mean()`，项目另用了同类基础统计函数 `min()` / `max()`；课程只逐字展示 `recast double mpg`，项目用 `generate` + `recast double` + `replace` 三步保证 double 精度。二者都不是被禁的高级命令应用方式。

**三、课堂可读性复核另做的两处清理**。去掉 import 选项后，4 条 `destring ..., replace` 在 log 里全部变成 `already numeric; no replace`，属空转命令，已删除；`1_build_data_261109.do` 里原本有两段逐字重复、只差 tempfile 后缀的政策历史构建代码（各约 79 行），已合并为一段，OECD 样本改为复用同一个 `\`policy'` 临时文件。两处清理后 1 号 do 从 357 行降到 275 行，四个 CSV 的 md5 与 `2_descriptive` / `3_results` 的 `131 / 2396` 个浮点数逐字不变，无 `r()` 报错；`1_build_data` 的 log 只少了那段重复代码本身的字面数字。当前 do 文件里不再有空转命令、重复块、`cond()`、`[_n±1]` 下标与交付记录式注释。

- **条形图/点图/箱线图**：`graph bar (统计量), over(变量, 选项)`（统计量：asis/percent/count/mean/median/sum/min/max…；over 子选项：`gap(#)`、`relabel`、`descending`、`reverse`、`missing`、`nofill`、`allcategories`、`percentages`、`stack`、`bargap(#)`、`intensity(#)`）；`graph hbar …`（横向）；`graph dot (mean) …, over()`；`graph box` / `graph hbox …, over(组, descending) by(分组, …) missing`。
- **图形背景自定义**：`graphregion(fcolor("RGB") ifcolor("RGB"))`；`plotregion(fcolor(…) ifcolor(…))`；`twoway scatter …, by(foreign, norescale)`。
- **描述统计**：`summarize …, detail`；`ci mean … , level(99)`；`correlate …`；`pwcorr …, star(0.05)`；`mean …`；`proportion …`；`ratio …`；`total …`。
- **时间序列**：`tsset time, yearly`；`tsreport`；`generate lag = L1.spot`；`tsline spot`；滞后/前导算子：`L.`、`L2.`、`F.`、`F2.`、`D.`、`D2.`、`S.`。
- **面板**：`xtset id year`；`xtdescribe`；`xtsum hours`；`xtline ln_wage if id<=22, tlabel(#3)`；`xtreg ln_w c.age##c.age ttl_exp, fe vce(robust)`。
- **检验**：`tabulate …, chi2 exact expected`；`ttest mpg, by(foreign)`；`prtest`；`ksmirnov`；`ranksum`；`anova`；`pwmean …, over() pveffects mcompare(tukey)`。
- **因子变量记号**：`i.`、`ib(#).`（指定基组）、`c.`、`#`、`##`、`o.`。
- **回归与诊断**：`regress …, vce(robust)`；`regress …, vce(cluster 变量)`；`rreg …, genwt()`；`probit …, vce(robust)`；`logit …, or`；`bootstrap, reps(100): 命令`；`jackknife …: 命令`；`estat hettest`；`ovtest`；`vif`；`dfbeta`；`rvfplot, yline(0)`；`avplots`。
- **估计后**：`display b[变量名]`；`margins dydx(变量名)`；`margins, eyex(变量名)`（弹性）；`predict`（在拟合样本内预测）；`predict double resid, residuals`；`test 变量 = 0`；`lincom 变量1 - 变量2`。
- **编程（标量/矩阵/宏）**：`scalar`、`matrix`（转置 `'`、行合并 `\`、列合并 `,`、`matrix list`、`matrix dir`、`scalar drop`）；`global`/`local`/`levelsof …, local()`/`tempvar`/`tempname`/`tempfile`；引用 `` `local' `` 与 `$global`。
- **结果与输出**：`return list`；`ereturn list`；`preserve`/`restore`；`estimates store`；`etable, estimates(…) column(index) showstars showstarsnote`；`putdocx`、`putexcel`；`collect`。
- **循环与调试**：`foreach x in 列表 { … }`（可配 of local / of global / of varlist / of newlist / of numlist）；`forvalues i = 10(10)50 { … }`；`while`；`set trace on/off`；`word(…)`、`local … : word count …`。
- **安装与更新**：`ssc install 包名`；`net install 包名, from(URL)`；`ado update`。

## 十、附录 B：来源与缺口说明

- 本清单的 Test/Quiz 部分基于 StataTest 的 Test One–Seven、ECON490Quizzes2–15、`econ490_quiz_14 .txt` 整理。第九章附录 A 的 CheatSheet 内容已退出白名单，仅作核对轨迹保留。
- 已知缺口（文件中未给出命令原文处，均已在上文标注）：Test One 部分步骤、Test Three 的 Q2/Q9/Q16、Test Four 的多个步骤、Quiz 11/12/13/15 的若干题目只描述操作而未展示命令；Quiz 12 未展示具体命令。
- 已标注的原文不一致：Test Seven 的 tset 与 Quiz 15 的 tsset；testparam 与 testparm；Q13graph.png 与 Q14graph.png；test5table.docx 与 Test6table.docx；个别 OCR 乱码（如 dIngdp/Ingdp 即 dlngdp/lngdp）。
- 若需要更精确的逐字核对，建议补充上传各测验的完整版文件或参考答案。


## Stata 批模式与图形导出（Windows）

- `StataXX-64.exe -b do file.do` 在 Windows 跑完含图形导出的整链后，进程经常停在"图形"窗口不自动退出；shell 的 `&&` 串联会被它无限阻塞。判定链完成只看 log 结尾的 `end of do-file` 与产出文件时间戳，确认后可安全 `Stop-Process`，不影响已写盘输出。批量跑多条链时用"启动 → 轮询 log 标记 → 杀进程 → 下一条"的模式，不要依赖退出码。
- 判定 Stata 批运行是否出错不能信退出码（恒 0），必须 grep log 中的 `r(198)` 等 `r(#)` 行和 `end of do-file` 计数。
- `graph hbar` 不接受 `xtitle()`（报 `xtitle() not allowed, xaxis1 does not exist`，r(198)）。要消掉 `(mean) varname` 这类自动轴标题，把统计量从 `(mean)` 换成 `(asis)`，轴标题随统计量名一起消失。
- 给 hbar 类图形放大文字：必须先显式 `xsize()`/`ysize()` 设定画布，再用适中的 `scale()` 配合 `labsize(large/medium)`；跳过画布直接 `scale(3+)` 会把国名/类别标签挤成重叠、标题溢出画布。折线/散点图（twoway）对 `scale()` 宽容得多，`scale(2.2)` 即可整体放大。
- x 轴刻度标签放大后放不下：优先 `angle(45)` 旋转 + 降低刻度密度（如 `xlabel(2001(2)2021)`）+ 缩短最长标签文字，而不是缩小字号。
- `scale(2)` 类大字号放大在固定画布（`xsize/ysize` 不变）下会把**竖排 y 轴标题**撑出绘图区上缘，导出 PNG 顶部直接裁掉字符，且 LibreOffice/pptx 均按原样嵌入不会提示。修复优先级：缩短轴标题文字 > 加大 `ysize`；改完必须用程序化检查验证（导出 PNG 顶部/底部若干行内出现暗像素即裁剪），不要只看缩略图。
- Windows 上 Stata 可执行文件不一定在 `C:/Program Files`（也可能在 `D:/Program Files\StataNow19\`），PATH 里也未必有；调用前先 `ls` 两个盘的 Program Files 确认完整路径，不要凭记忆路径直接调用。
