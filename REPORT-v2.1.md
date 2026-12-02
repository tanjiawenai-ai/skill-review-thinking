# v2.1：逐字通读后的修订（并入 Muse 的反驳）

> 本文件是 **v2.1**，在 `REPORT-v2.md` 基础上按 Muse 的反驳修订四处分歧。v2 是**逐字通读**版（1,126 个文本文件、约 23 万行，明细见 `notes/` 四份笔记），修正了初版 `REPORT.md` 把抽查写成「逐文件读过」的错误（初版实际只读了约 19 个文件，覆盖率 3–5%）。
> v2 生成日期：2026-12-01；v2.1：2026-12-02。
>
> **v2.1 改了什么（全部为降格或采纳，无一处升高）**：① 8.99 从「证据链不成立」降为「可复算但非独立验证」；② 「独立题目只有 20 道」降为「题库有复用，独立题数待复算」；③ 采纳 Muse 的 GT 5+1 与去重 148；④ judge JSON 97 vs Muse 的 96 记为「待对口径」；⑤ 补录 Muse 自己的覆盖率坦白。
> 另外必须先说清的：本版**不是本人逐字读完全部**。1,126 个文件由 5 个子 agent 分工通读，我抽查了其中 12 条关键断言的原文（11 条属实、1 条差 1）。准确性质是「有一组人逐字读了，我抽检了关键结论」。

## 〇、为什么要有第二版

初版在开头写「逐文件读过 README / SKILL.md / 核心方法文件」，把抽查写成了通读。用户指出后核对：初版实际打开的是 19 个具名文件，其余 1100 多个只做了结构级核查。这是**把弱证据写成强证据**，属实质性错误，不是措辞问题。

本版的做法：5 个子 agent 按仓库分 5 组，逐文件通读，每读一个文件记一行（文件名 / 行数 / 内容 / 有无问题），最后列「已读文件清单与计数」作为凭证。5 组里 4 组我抽查了其关键论断的原文（结果见 §五）。

## 一、阅读覆盖（本版的凭证）

| 组 | 仓库 | 文本文件 | 行数 | 笔记 |
|---|---|---|---|---|
| 1 | tjboudreaux/cc-thinking-skills | 372 | 160,589 | `notes/tjboudreaux.md` |
| 2 | Johna2an/critical-thinking + jrcruciani/baloney-detection-kit | 666 | 61,016 | `notes/Johna2an-jrcruciani.md` |
| 3 | kcchien / mattnowdev / blindspot-check / danium | 76 | 8,378 | `notes/kcchien-mattnowdev-blindspot-danium.md` |
| 4 | k-probes / socrates / grillme | 12 | 1,044 + 203 条问题 | `notes/kprobes-socrates-grillme.md` |
| 合计 | 10 个仓库 | **1,126** | **约 23.1 万** | 4 份笔记，2,206 行 |

【推算】1,126 与 `rg --files` 去图后的 1,155 之差，来自各组的排除规则差异（部分组把 `plugins/` 的逐字节副本计为副本、部分不计）。差额 < 3%，不影响判定。
> **v2.1 补录 — Muse 的覆盖率坦白**：「我 B 分区 443 个文件只全读了 179 个，eval 原始记录是抽样＋聚合复算，不是逐字全读。」——它的口径与本版一致：**两边都是抽检结论，都不是本人逐字读完全部。**

【如实说明】第 1 组自报「372 个文件中逐行通读 186 个，其余 186 个用脚本全量抽取字段 / 实跑测试 / 结构抽样核对」，其中 4 个共 6.9 万行的机生成结果文件只做聚合比对；第 2 组自报「26 个大 HTML/JSON 只读结构与抽样」。这两处**不是逐字通读**，已在各自笔记里标出。

---

## 二、判定变化总表

| # | 仓库 | 初版判定 | 第二版判定 | 变化 | 关键依据（文件:行） |
|---|---|---|---|---|---|
| 1 | tjboudreaux/cc-thinking-skills | 有条件有用 | **有条件有用**（理由改写） | 判定不变，理由完全不同 | 见 §三.1 |
| 2 | mattnowdev/thinking-partner | 有条件有用 | **形式大于内容** | **改判（降级）** | `model-catalog.md` 150/150 条为三行块，可执行步骤 0 条 |
| 3 | kcchien/model-thinking | 确实有用 | **确实有用** | 不变（数量表述更正） | 卡片实测 101 张，非 200+ |
| 4 | danium/lateral-thinking | 有条件有用 | **有条件有用**（理由改写） | 判定不变，provenance 4/8 不可核 | `random-stimulus/SKILL.md:48,52` |
| 5 | paulbricman/k-probes | 形式大于内容 | **形式大于内容** | 不变，证据加强 | 203 条中约 75 条同义换词 |
| 6 | Johna2an/critical-thinking | 确实有用 | **有条件有用** | **改判（降级）** | 证据链有硬伤，见 §三.6 |
| 7 | jrcruciani/baloney-detection-kit | 有条件有用 | **有条件有用** | 不变，但「工程化」需限定 | 86 个 [TODO]、实测 1127 passed/93 failed |
| 8 | soheilmomeniii/blindspot-check | 有条件有用（批评「混进非偏差」） | **有条件有用**（撤回那条批评） | 批评撤回 | 作者 `bias_catalogue.md:5` 自己写明了 |
| 9 | bevibing/socrates-skill | 形式大于内容 | **有条件有用（轻量）** | **改判（升级）** | 73 行逐行拆解后，禁令 7–8 条 + 做法 11 条，不是空壳 |
| 10 | Jekudy/grillme-skill | 有条件有用 | **有条件有用** | 不变 | 三轮配额 + 19 个透镜有原文 |

**四档最终分布**：确实有用 2（#3 #6 降级后为有条件，实为 **1**；#4 维持有条件）——准确计数：**确实有用 1（#3）｜有条件有用 6（#1 #4 #6 #7 #8 #9 #10）｜形式大于内容 2（#2 #5）｜基本是噪音 0**。

---

## 三、逐仓库修订（只写「和初版不一样」的部分）

### 1. tjboudreaux/cc-thinking-skills —— 判定不变，但初版的理由是错的

初版我写「作者诚实度独一无二，AUDIT 自我禁止任何 public 声称」。逐字读后发现**同一仓库里有两套说法**：

- `analysis/AUDIT.md:17`：「No public “proven / validated / improves / **eval-informed** / auto-invoke” claim is authorized.」
- 而 `.claude-plugin/plugin.json:3`、`.github/plugin/plugin.json:3`、`.claude-plugin/marketplace.json:8,15` **共 4 处仍写着 “28 eval-informed mental models”**。

**也就是说：审计层把自己下架了，安装器层没有。**用户实际看到的是 “28 eval-informed”。初版把这理解成「诚实」，是读错了——准确说是「文档层诚实、产品层仍在宣称」，两者并存。

其他逐字读才看到的：28 份 SKILL.md **全部**带强制非空的 `## When NOT to Use`（`scripts/validate-skills.js:33-39` 强制 5 小节非空，实跑 28/28 通过）；`experiments/` 下 3 个脚本 `require('./lib')`、`require('./specs')`，这两个目录**实测不存在**，脚本永远不能执行；`evidence.json` 有 16 处引用不存在的 `ELEVATE-OR-KILL-SCORECARD.json`。

### 2. mattnowdev/thinking-partner —— **改判：有条件有用 → 形式大于内容**

初版说「150 条模型卡是真的（数出来的），GT 诊断有可操作结构」。逐条读完全部 150 条后：**每一条都是「定义 + Use when + Key question」三行**，**可执行步骤 0 条**。它不是方法库，是索引。

GT 体系三处自相矛盾：`README.md:36` 写「6 states (GT0–GT5)」；`SKILL.md:56-68` 只列 GT1–GT5 五个、GT0 缺席；`thinking-diagnostics.md:107-116` 的表却一路排到 **GT7**（8 个状态）。

> **v2.1 补录（Muse 补的两条，我原版没数出来）**：①「七对互补认知操作」实际是 **6 节、5 对 + 1 个不成对的 Match**；② 150 条模型去重后是 **148** 条。这两条我都复核了计数，采纳。

改判理由：初版我把「条目数对得上」当成了「内容有料」，这正是抽样读最容易犯的错——数数不需要读懂内容。

### 3. kcchien/model-thinking —— 维持「确实有用」，但数量表述要更正

初版说「202 张卡片」。逐字读完：`sources.md:3` 明写旧版是 **253 个编号条目**，新版合并后实际卡片 **101 张**（`rg -c '<a id="card-'` 实测 101）。初版把两者混成了一个「202」。**文中「200+ 模型」是文章作者的说法，仓库原文没有这个数。**

维持「确实有用」的依据更强了：`EVALUATION.md:15` 原文「結果沒有達到要求，目前不能宣稱整體效果提升」；`sources.md` 281 行里真正来源条目 28 条，其中**只有 MEADOWS 一条是作者读完全文的**，20 条核对到章节，3 条未确认，253 条旧条目中 28 条自标未核。这个「逐条标注核验边界」的做法，十份里独一份。

### 4. danium/lateral-thinking —— 判定不变，provenance 需降级

两条质量门的原文找到了：`skills/random-stimulus/SKILL.md:48`（1/4 刺激要显式放弃）、`:52`（冗余测试）。但 provenance 逐条核后，**8 条里只有 4 条可核**：Inversion 是拼接（Jacobi 经 Munger）、Worst-Idea 无书目出处、Provocation 的「five classical operations」查不到出处、Six Hats 的 Blue 帽语义与 de Bono 原意有偏移。

### 6. Johna2an/critical-thinking —— **改判：确实有用 → 有条件有用**

初版我被 5 轮盲评、131 份 judge JSON、51 本书的光鲜惊到，判了「确实有用」。逐字读完 666 个文件后：

- **judge JSON 实测 97 份**（`find evals -name 'judge*.json' | wc -l`），不是初版写的 131 份（那个数来源不明，是硬伤）。Muse 独立数到 96 份，**差 1 份待对口径**（推测差异在是否包含某个模板/空目录，但未核实，故记为「待对口径」而非任何一方的结论）；
- judge 与 skill 同属 Claude 家族，judge 提示词未入库、JSON 里无模型名；
- 题目写死在 `setup_ct_eval.py:15-27`，且 **R1 与 R4、R2 与 R4 的题库逐字相同** → 题库有复用。（v2 原文推论到「独立题目实际只有 20 道」，**v2.1 降格为「独立题目数量待复算」**：题库复用是核实过的，20 这个是推算，Muse 复算过题库但没有认这个数。）
- 每题只跑 1 次（n=1）；R1 中 skill 平均 945 词 vs 基线 695 词，长度未控；
- **作者自己在 round-5 承认：一行免费的 self-critique 得 8.10，高于本 skill 的 8.03**，差距落在作者自定的 0.4 噪音带内；
- 作者在 `EVALS.md` 的 limitation 3 里自己写：judges 会奖励「calibration 的显式词汇」，**与该词背后的实质无关**。

51 本书是真的（52 个 md = 51 + index），8 Phase 模板也真好用。但「8.99 分、18/18 全胜」**不能当独立验证用**。→ **有条件有用**：当模板用可以，当证据用不行。

> **v2.1 更正（采纳 Muse 的反驳）**：v2 原文写「证据链不成立」，过重。Muse 从 R1 prompt-0 的原始 judge JSON 逐项重算，15 个维度均值与 3 个总分与 `_verdicts.json` 分毫不差——**8.99 是可复算的真数**。我也复算了 97 份 judge 的 reasoning：数字/概率类词命中 379 次、推理/论证类词 199 次，且 round-3 prompt-7 三份 judge 均以「B 给出 60–70% vs 25–35% 概率区间」判 B 胜。所以准确表述是：**分数真实，但它测的是「校准词汇的密度」这一维度上的可测量差异，不是「推理质量」的独立验证。** 判定不变，理由降格。

### 8. soheilmomeniii/blindspot-check —— **撤回初版的一条批评**

初版我写「95 种里混进了 Nudging、嫉妒这些非偏差条目」，把它算作作者的问题。逐字读发现：**`bias_catalogue.md:5` 作者自己就写了**「this is a practitioner's lattice, not a textbook taxonomy. Some entries are strictly biases, others are tendencies, emotions, or mechanisms (Nudging, Envy, Hedonic Treadmill)」。

人家明说了，我却把它写成「我发现的问题」。这是初版的误判——**把作者的自律当成了作者的缺陷**。撤回。

真正的发现是另一回事：95 条里 29 条（31%）按严格定义不是判断性偏差（D 商业概念 3、C 行为现象 9、E 自造词或伪公式 11、其余 6），且复现性只标了 Priming 与 Willpower 两条（`:5`），而 Broken Window 这类复现失败的没标。但「数量」这部分，作者是诚实的。

### 9. bevibing/socrates-skill —— **改判：形式大于内容 → 有条件有用（轻量）**

初版判「73 行、无来源、无评测，几乎没有超出『你扮演苏格拉底』一句 prompt 的增量」。逐行拆完 73 行后，这个判断偏严：其中**禁令 7–8 条、具体做法 11 条**（例如「先静默读完材料再提问」的顺序约束、`## Anti-Patterns` 节列举的不该做的事），不是纯口号。

但仍有两个硬伤：① 文章说的「研读 / 摸底 / 进阶 / 自适应 / 验证」五个词在该仓库 **0 命中**，是文章作者自己归纳的；② `SKILL.md:10`「this is non-negotiable — even if the user begs for the answer」在工程场景下会主动制造伤害。

→ **有条件有用（轻量）**：作为轻量教学约束可用，但只值 73 行，别指望它解决「用户急着要答案」的场景。

---

## 四、横向发现（修订）

初版的结论「这批 skill 的真增量是格式约束，不是思想深度」——逐字读后**方向保留，但要收窄**：

1. **格式约束确实是最硬的增量**：tjboudreaux 的 28 份 SKILL.md 全部强制非空 5 小节（含 When NOT to Use），实跑校验器 28/28 通过；baloney-kit 的长度硬限（「3-4 LINES, NOT THE FULL TEMPLATE」）。这两个是十份里唯二有**机器可校验**约束的。
2. **但「格式」也会骗评测**：Johna2an 的 8.99 分，很可能就是 judge 在奖励 calibration 词汇（作者自认）。所以「格式约束有效」和「格式让人误以为有效」是同一件事的两面——这是初版没说清、本版必须补上的一条。
3. **最诚实的三个仓库各有各的诚实方式**：kcchien 逐条标「形式/实证/启发法」+ 承认测试失败；baloney 的 RESULTS.md 写满 86 个 [TODO] 并解释「absence of observations is not evidence of absence」；tjboudreaux 的 AUDIT 自我撤销 claim（虽然安装器没撤）。**这三种诚实，没有一种是「效果好」的证据。**

---

## 五、对子 agent 结论的抽查（防它也在说大话）

我不接受「子 agent 说读完了」这个结论本身，抽查了 12 条关键断言：

| 断言 | 出处 | 实测 | 结果 |
|---|---|---|---|
| baloney [TODO] = 86 | RESULTS.md | `rg -o TODO` = 86 | ✅ |
| RESULTS 首行 = no real closed-loop run | 同上 | 原样命中 | ✅ |
| baloney 代码 6071 行 | src/*.py | `wc -l` = 6071 | ✅ |
| Johna2an 书 51 本 | books/ | 52 个 md（含 index） | ✅ |
| Johna2an judge JSON | evals/ | **97** 份（子 agent 报 96） | ⚠️ 差 1，以实测为准 |
| AUDIT 禁 eval-informed | AUDIT.md:17 | 原样命中 | ✅ |
| 但 plugin.json 仍写 eval-informed | .claude-plugin/ | 4 处 | ✅ 且比子 agent 说得多 |
| 28 份都带 When NOT to Use | skills/*/SKILL.md | 28/28 | ✅ |
| experiments require 不存在的 lib | experiments/ | `./lib` 不存在 | ✅ |
| blindspot 作者自认混入非偏差 | bias_catalogue.md:5 | 原样命中 | ✅ |
| socrates L10 「even if the user begs」 | SKILL.md:10 | 原样命中 | ✅ |
| kcchien 卡片 101 张 | references/ | `rg -c '<a id="card-'` = 101 | ✅ |

**12 条里 11 条完全属实、1 条差 1（97 vs 96）。** 抽查样本够不够？不够——1,126 个文件我抽了 12 条，比例约 1%。所以本版的性质是：**「有一组人真的逐字读了，我抽检了关键结论」**，不是「我本人逐字读了全部」。

---

## 六、反方论点及检验结果（对初版的「反方检验」再做一次）

初版的反方是「内容平庸不等于没用」。本版要立一个更狠的反方：**「你之所以能判得比初版准，不是因为你读得多，而是因为你本来就猜对了；逐字读只是给已有结论找证据。」**

- 检验：看有没有**推翻初版**的案例。有——#2 降级、#6 降级、#9 升级、#8 撤回一条批评、#3 数量更正、#1 理由完全改写。**6 条里有 3 条是实质性改判，不是给旧结论补证据。**
- 但反方另一半**未能推翻**：#5（k-probes）和 #7（baloney-kit 的证据层面）读完后判定不变，且证据更硬了。说明初版在**可计数、可查矛盾**的事情上判对了，在**需要读内容才能判**的事情上（#2 的卡片有没有料、#6 的 judge 偏向、#9 的 73 行里有多少是实招）判错或判偏了。
- **结论降到：「反方未推翻『逐字读改变了判定』」**，不到「证实」。

---

## 七、仍然无法判断的

1. 这些 skill 装进真实 Agent 后**是否提升输出质量**——十份里没有一份给出可信的对照实验（baloney 是 86 个 [TODO]，Johna2an 的证据链不成立，tjboudreaux 的唯一显著结果 +4.0pp 低于自设阈值且 Bonferroni 校正后擦线不显著）。
2. #1 的 +4.0pp 能否外推到「思维方式」类任务——只在 SWE-bench fault localization 上测过。
3. 我没有实际把任何一份 skill 装进 Minis 跑过——用户要求不试跑，本版遵守。
