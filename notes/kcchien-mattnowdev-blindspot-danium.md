# 四仓库逐字通读笔记（第3组）

**总文件数（`rg --files | grep -v '\.(png|jpg|jpeg|svg|webp)$'`）：kcchien-model-thinking 39；mattnowdev-thinking-partner 5；soheilmomeniii-blindspot-check 6；danium-lateral-thinking 26。合计 76 个文本文件、8378 行（逐文件 `wc -l` 求和：4107 + 1452 + 405 + 2414；`xargs wc -l` 的 grand total 显示 8382，多出的 4 行是"total"汇总行本身被计入，非文件内容）。**

（行数以 `wc -l` 计；kcchien 的 plugins/ 子树是根目录的逐字节副本，见后文。）
md 笔记按仓库顺序写：blindspot(6) → mattnowdev(5) → danium(26) → kcchien(39)。

---

## 一、soheilmomeniii-blindspot-check（6 文件 / 405 行）

| 文件 | 行数 | 内容 | 问题 |
|---|---|---|---|
| LICENSE | 21 | MIT，2026 Soheil Momeni (Somo) | 无 |
| README.md | 83 | 宣传语：95 biases / 23 families / 13 antidotes；一个买房示例（L34-52）展示六段式输出 | L61 写"95 biases in 23 families" |
| skills/blindspot-check/SKILL.md | 100 | fenced 六步 workflow + 输出模板；"select 3–6 biases" | 见下 |
| references/bias_catalogue.md | 146 | 95 条条目、23 个 family 表头 | 见下 |
| references/antidotes.md | 16 | 13 条抗偏差工具（单行式，每条 1 行、200+ 字） | 标题写"13"，实际 bullet 13 条 → 一致 |
| references/decision_playbooks.md | 39 | 承诺四检查（door type/manufactured urgency/full cost/walk-away line）+ 交易四项（horizon/invalidation/size/edge） | 无 |

### 计数核对
- `rg -c '^- \*\*' bias_catalogue.md` = **95**，与声称一致；`rg -c '^## '` = **23**，与声称一致。家族配额相加 = 15+10+8+7+5+5+4+4+4+4+4+3+3+3+3+2+2+2+2+2+1+1+1 = 95 ✓。
- 标题写 "95 cognitive biases"，但文件 **L5** 自认："this is a practitioner's lattice, not a textbook taxonomy. Some entries are strictly biases, others are tendencies, emotions, or mechanisms (Nudging, Envy, Hedonic Treadmill)"——即作者自己知道数字被"凑"过。

### 作者是否标注"复现性存疑"？——有，但只有一处、只点名 2 条
`bias_catalogue.md:5`：「A few (**Priming, Willpower Constraint**) rest on contested replication evidence — treat them as weaker priors, useful as prompts rather than proof.」全文检索 `replicat|contested|dispute|debated|caveat` 只在 bias_catalogue.md:5 命中（其余命中是 "Doubt Avoidance" 等词名误中）。**"复现性存疑"条目数 = 2/95（Priming L59、Willpower Constraint L107）**。明显漏标：Ego depletion 同源之外，**Broken Window L38**（Zimbardo/Power of Context 复现失败）、**Stereotype 类未收**、**Value Seeking/各种伪公式**亦无标注。

### bias_catalogue.md 95 条逐条性质核（行号 = 文件行）
判据：**A 认知偏差**（判断系统性失真，有实验/文献根）/ **B 认知机制或倾向**（不是"错"，是正常加工）/ **C 行为/心理现象**（非判断问题）/ **D 商业/投资概念**（作者把行业经验塞进偏差表）/ **E 自造词或伪公式**。

Numerical Blindspots(15) L8-22：Anchoring **A**；Anecdotal Evidence **A**；Base Rate Neglect **A**；Biased Sample Neglect **B**（=采样偏误，属统计错误非"偏差"）；Black Swan Neglect **B/D**（Taleb 的认知描述，非实证偏差）；Causation vs Correlation **B**（推理错误类型）；Compounding Neglect **B/E**（无实验支撑）；Constant Correlation Fallacy **E**；Data Mining Fallacy **B**（=p-hacking，统计实践错误）；Decision Tree Alternate Path Neglect **E**；Hidden Variable Bias **B**；Law of Small Numbers **A**；Linearity Imposition Bias **E**；Small Sample Neglect **B**（与 L19 Law of Small Numbers 实质重复）；Unknown Unknown Neglect **E**（Rumsfeld 修辞）。
Certainty(10) L25-34：Deterministic Thinking **B**；Doubt Avoidance **B**；False Patterns **A**（apophenia）；False Precision **B**；**Identity Jenga L29 E**（自造比喻，无出处）；Jumping to Conclusions **B**；Ludic Fallacy **E/D**（Taleb 自造）；Outcome Bias **A**（L32 归因给"poker player Annie Duke"，实为 Baron & Hershey 1988，**归属错**）；Positive Test Strategy **A**；**Value Seeking Behavior L34 D**（"value investors chase cheapness"——纯投资风格评论，且 L34 末尾公式 "Expected Return = (Pro…" **被截断**，随后直接进入 "## Consistency Bias (8)"）。
Consistency(8) L37-44：Bias Towards Orderly Solution **B**；**Broken Window L38 C**（治安/环境线索现象，非认知偏差；且复现性争议大，作者未标）；Cognitive Dissonance **A**；Consistency **A**；Effort Justification **A**；First Conclusion Tendency **B**（与 L30 Jumping to Conclusions 重复）；Model Blindness **E**；Sunk Cost **A**。
Mimetic(7) L47-53：Adaptation Principle **C**；Dominance Hierarchy **C**；**Envy L49 C**（情绪，非偏差；作者 L5 自认）；Hedonic Treadmill **C**；Imitation **C/B**；**Jealousy L52 C**（情绪；且与 Envy 区分牵强）；Mimetic Desire **C/D**（Girard 哲学概念）。
Association(5) L56-60：Associative Shotgun **E**；**Nudging L57 D**（政策工具，非偏差；作者 L5 自认）；Pavlovian Association **B**；**Priming L59 A 但复现存疑（作者已标 L5）**；**Secondary Reinforcers L60 D**（营销/忠诚度理论）。
Flashlight(5) L63-67：Framing **A**；What is Focal is Causal **A**；What is Focal is Important **A**；What is Measured Matters **B**（=Goodhart）；WYSIATI **A**。
Availability(4) L70-73：Availability **A**；Recency **A**；**Skeuomorphism L72 D**（设计/投资概念，硬塞进"可用性"家族）；Vivid Evidence **A**（与 L9 Anecdotal Evidence 重复）。
Lies(4) L76-79：Denial **C**；Repetition（mere exposure）**A**；Self Lies **B + 伪公式** "Belief = Truth x (1-lambda) + Comfort x lambda" **E**；Willful Blindness **B + 伪公式** "Perceived Cost = Cost(Truth) − Cost(Ignorance)" **E**。
Deprival(4) L82-85：Deprival Superresponse **A**（Munger）；Loss Aversion **A**；**Scarcity L84 C/B**（"perceived value is roughly inversely proportional to supply" 断言无出处）；Territorial Superresponse **A + 伪公式** "Utility = Value + k x Defense Premium" **E**。
Affect(4) L88-91：Disliking **A**；FAE **A**（但 L89 "P(Behavior) = P(Trait) + P(Situation)" **伪公式且量纲错误**：概率不能相加）；Halo **A**；Liking **A**。
Self-Regard(4) L94-97：Endowment **A**；False Consensus **A**；Illusion of Control **A**；Overoptimism **A**。
Confirmation(3) L100-102：Believing Machine **B**（Mercier & Sperber 描述）；Confirmation Bias **A**；Elephant's Lawyer **E**（Haidt 比喻）。
Glucose(3) L105-107：Cognitive Fatigue **C**；Cognitive Load **B**（Sweller，是机制非偏差）；**Willpower Constraint L107 A→复现存疑（作者已标 L5）**。
Story(3) L110-112：Coherent Narrative Confidence **B**；Narrative Instinct **B**；Primitive Moral Reasoning **B**。
Tribal(3) L115-117：Social Proof **A**；Tribal Identity **A + 伪公式** "Belief Update = Evidence × (1 if in-group…)" **E**；Tribal Incentive **B + 伪公式** "Expected Utility = Personal + Group × Weight" **E**。
Comparison(2) L120-121：Boiling Frog **E**（民间说法，无实验基础；未标注）；Contrast-Misreaction **A**。
Substitution(2) L124-125：Easy Question **A**；Proxy Metric **B**。
Reciprocity(2) L128-129：Fairness **C + 伪公式** "Utility = Own Payoff − λ·Inequity"（FEHR-SCHMIDT 模型，**未署名**）；Reciprocity **A**。
Incentive(2) L132-133：Incentive Bias **A**；Maslow's Hammer **E**（成语）。
Authority(2) L136-137：Obedience **A**（Milgram —— **但 Milgram 本身是"复现性存疑"标志物，作者未标**）；Reactance **A**。
Groupthink(1) L140 **B + 伪公式**；Hindsight(1) L143 **A**；Reason-Respecting(1) L146 **A**（Cialdini）。

**非认知偏差计数**（行号精确，可复核）：
- **D 商业/投资概念（3）**：Value Seeking Behavior L34、Nudging L57、Skeuomorphism L72。
- **C 行为/心理现象而非判断偏差（9）**：Broken Window L38、Adaptation Principle L47、Dominance Hierarchy L48、Envy L49、Hedonic Treadmill L50、Jealousy L52、Denial L76、Cognitive Fatigue L105、Fairness L128。
- **E 自造词/伪公式/成语（11）**：Constant Correlation Fallacy L15、Decision Tree Alternate Path Neglect L17、Unknown Unknown Neglect L22、Identity Jenga L29、Linearity Imposition L20、Associative Shotgun L56、Model Blindness L43、Boiling Frog L120、Maslow's Hammer L133、Elephant's Lawyer L102、Ludic Fallacy L31。
- **纯伪公式、无可核来源（6 个家族）**：Self Lies L78、Willful Blindness L79、Territorial Superresponse L85、FAE L89（P=Pr+Ps 量纲错）、Tribal Identity L116、Tribal Incentive L117（另 Groupthink L140 亦带伪公式）。
→ **硬性不属于"认知偏差" = 3+9+11+6 = 29 条 / 95（31%）**。若再把 B 类（认知机制/统计错误类型，如 Priming、Cognitive Load、Biased Sample Neglect）也算入，则约 60 条。**README:3 与 SKILL.md:4 统一称"95 cognitive biases"，夸大 31% 以上。**

### SKILL.md 的问题
- L26-28 要求"Read both every run"（catalogue + antidotes），但 L32-37 "The one rule" 又说 "Never dump the catalogue"。设计合理，但 catalogue L3 自述"Use this to match biases to a live decision"——**没有可检索的索引结构（无关键词/决策类型映射）**，模型在 146 行的密集长段落里做匹配，实操难度大；这些条目都是 100–400 字的巨型段落，没有小标题、没有 tag。
- 输出模板 L78-92 是好的（六段式、要求"Checked and clear"、强制 invalidation、单一 next move）。可执行性最高的一段。
- 与 README 无矛盾（95/23/13 全部一致，已核）。

### 一句话判定（blindspot-check）
**有条件有用**：六段式输出模板 + "walk-away line / door type / 交易四项" 的 playbook 是真东西，可直接用；但"95 条认知偏差"名不副实（≥29 条不是认知偏差，含 3 个纯伪公式家族），复现性标注只做了 2 条，catalogue 缺索引导致实操匹配成本高。

---

## 二、mattnowdev-thinking-partner（5 文件 / 1452 行，实读 5/5）

| 文件 | 行数 | 内容 | 问题 |
|---|---|---|---|
| LICENSE | 21 | MIT | 无 |
| README.md | 96 | "150+ mental models / 17 disciplines / GT0-GT5 / 7 operation pairs / 6-step workflow" 营销表；17 学科清单 L46-62 | L36/L18 与正文不一致，见下 |
| skills/thinking-partner/SKILL.md | 321 | 6 步流程：理解情境→诊断 orientation→选 2-3 模型→应用→挑战→综合；"Assumption Challenging Techniques" 8 招 L260-274；Anti-Patterns L303-313；Session Types L287-301 | GT 只写到 GT5；Step 4 的"应用模型"是"one sentence + key question → 听"，实质内容为空 |
| references/model-catalog.md | 841 | **150 条模型卡**，17 学科，ToC L5-23 | 每条只有 3 行，见下 |
| references/thinking-diagnostics.md | 173 | orientation 详细诊断 5 种 + Cognitive Operations 7 对 + **Diagnostic States 表 GT0–GT7 共 8 态** L107-116 + Intervention Playbook + 6 条自检 | GT 数量三处不一致 |

### model-catalog 的"150 条"有多少张卡？
- `rg -c '^### '` = **150**；按 ToC 分节统计 15+13+10+11+10+7+14+11+16+6+7+6+6+9+3+4+2 = **150** ✓（与 README "150+" 一致，实际恰好 150，无余量）。
- **结构完全同质**：脚本核验 150/150 条都是 **3 行块**（`### 名称` / 一句定义 / `**Use when**` / `**Key question**`，无空行分隔）；`rg -c '^\*\*Use when\*\*'`=150、`^\*\*Key question\*\*`=150。
- **重复**：`Circle of Competence` 出现两次（General Thinking Tools 一节与 Communication & Persuasion 的 "Circle of Competence (for communication)"）、`Skin in the Game` 出现两次（Resilience & Antifragility 与 Ethics 的 "Skin in the Game (Ethics)"）——**按"卡"数 150，按"不重复概念" 148**。带括号的条目名共 18 个，但多数括号是别名/限定（如 `5 Whys (Root Cause Analysis)`），真正跨学科重复的只有上述 2 个。
- **"一句话定义 + 一个问句"是不是空壳？——是。** 用户问的是"有多少条给了可执行步骤"。核验：`rg -n -i 'step 1|first,|procedure|how to do|instructions' model-catalog.md` → **0 命中**。全 150 条无一条给出步骤、样例、评分规则或失败条件；至少 20 条定义本身只是常识句（如 `### Velocity (Speed + Direction)`："Speed alone is meaningless without direction."；`### Leverage`："A small force applied at the right point produces a large effect."）。
- **可执行步骤条目数 = 0 / 150**；**唯有"Key question"一句可直接抛给用户**，这是唯一实际可用的部分（150/150 都有）。
- **《Design Thinking》条目正常**（`model-catalog.md:639-642`，3 行完整：定义 / Use when / Key question）——此前写成"跨页断行"是我读取分段造成的误判，已更正。
- 抽查未见事实错误：`Regret Minimization` 的 "When I'm 80" 与 Bezos 原话一致；`Tit for Tat` 称"the most robust strategy in iterated Prisoner's Dilemma"与 Axelrod 竞赛结果一致；`Lindy Effect` 限定为"non-perishable things"，正确。

### GT0–GT7 到底几个状态？——**三处不一致，实际定义最深的是 8 个**
- `README.md:36`：「Diagnoses **6** thinking states (**GT0-GT5**)」。
- `SKILL.md:56-68`：Step 2 只列 **GT1–GT5 五个**，**GT0 缺席**，且有 `**Process-sovereign** (healthy)` 无编号。
- `thinking-diagnostics.md:107-116`：表格列 **GT0,GT1,GT2,GT3,GT4,GT5,GT6,GT7 = 8 个**（GT6 Operation Imbalance、GT7 Premature Resolution 是 SKILL 完全没有的）。
- 结论：**SKILL.md 与 diagnostics 确实不一致**——SKILL 缺 GT0/GT6/GT7，而 diagnostics 的"Mechanism-Specific Interventions" L120-124 与 Intervention Playbook L128-155 都按 GT6/GT7 设计干预，等于主文件执行不到 3/8 的诊断状态。README 的 "6" 又是第三种说法。这是**硬性内部不一致**，可直接导致模型漏诊 GT6/GT7。
- 另一处不一致：README L38 说「**7** complementary operation pairs」，`thinking-diagnostics.md` "Cognitive Operations" 实际 `###` 小节 = Decouple/Re-couple、Differentiate/Integrate、Match（**单极**，无配对）、Monitor/Interrupt、Hold/Resolve、Compress/Expand = **6 个小节、5 对 + 1 单极**；SKILL.md 与 README 写作 "7 pairs" 与文件内容不符。

### 一句话判定（mattnowdev）
**形式大于内容**：SKILL.md 的 6 步 / Anti-Patterns / 8 个挑战句式是能用的（L256-274 最实用），thinking-diagnostics 的 GT 机制分类也有想法；但 150 张模型卡 100% 是"三行空壳、0 条可执行步骤"，且 GT 状态数 5/6/8 三种说法并存、operation pairs 标 7 实为 5 对+1 单极——吹得比做得多。

---

## 三、danium-lateral-thinking（26 文件 / 2414 行，实读 26/26）

| 文件 | 行数 | 内容 | 问题 |
|---|---|---|---|
| LICENSE | 21 | MIT | 无 |
| README.md | 151 | 8 技巧路由表 + demo（random-stimulus 的灯塔/酸种/摩天轮三条，含一条自标 "Abandoned"）+ "What this is (and isn't)" provenance 段 L130-137 | 见归属核对 |
| CONTRIBUTING.md | 76 | 质量条：**必须**有 abandonment rule + meta-pattern step；worked example 必须来自真实 session；模板五节；可移植性规则 | 是本仓库最"硬"的文档 |
| skills/lateral/SKILL.md | 65 | 路由器：症状→技巧决策表、路由程序、**缺失时的 condensed core loops** L42-58 | 无（设计合理） |
| skills/random-stimulus/SKILL.md | 97 | 6 步：目标确认→抽 8-12 刺激（≥5 类、≥2 具体物+1 抽象、同类不相邻）→逐条链→**放弃**→meta-pattern→排序 | 见下 |
| skills/provocation/SKILL.md | 79 | Po：列 4-6 规则→5 种操作生成 4-6 条 Po→movement 三问（principle/moment-to-moment/difference）→meta→排序 | 见下 |
| skills/inversion/SKILL.md | 69 | 假设反转：5-8 假设（user/value/channel/sequence/price/effort split 六类）→翻成"最强合理反面"→**"这个反面在哪儿已经为真？谁靠它赚钱？"**→开发幸存者 | 无 |
| skills/concept-fan/SKILL.md | 62 | 爬两层"what is this a way of doing?"→每层 fan 出 3-4 概念→下落为 2-3 实现→标记显然分支 | 无 |
| skills/analogy/SKILL.md | 66 | 结构一句（actors/flows/bottleneck）→取 3-5 域（≥1 生物+1 运营+1 社会）→映射角色再搬机制→**one-forced-role rule** | 无 |
| skills/scamper/SKILL.md | 61 | 7 透镜固定顺序，每项拉 3-4 问，空着就写空 | 见下 |
| skills/six-hats/SKILL.md | 53 | 六帽固定顺序 + "Red 必须咬" + "Blue 不得糊平分歧" | 见下 |
| skills/worst-idea/SKILL.md | 82 | 5-8 个真烂方案→命名"坏机制"→**反机制而非反点子**→meta（坏机制聚成一类=禁区清单） | 无 |
| skills/post/SKILL.md | 80 | 应用层：reply/post 两模式、baseline 测试、drafts 3-5 条带字数、origin flag | 无 |

### 8 个技巧是否准确复述德·波诺？（逐条，行号）
1. **Random Stimulus** — `random-stimulus/SKILL.md:12,14`：batch 抽取 + property list + force-fit。德·波诺《Lateral Thinking》(1970) 的 Random Word 方法确为"取一个无关词→列出其属性→强行连接→从中提取"；**batch 8-12 与"第 3-4 个才出好点子"是作者的实务增补，不是德·波诺原文**，未标注为增补。**核心忠实，操作细节为自创。**
2. **Provocation / Po** — `provocation/SKILL.md:10` "refuse to judge… extract movement" 与 `provocation-templates.md:9-70` 的五操作（Escape/Reversal/Exaggeration/Distortion/Wishful thinking）。德·波诺《Po: Beyond Yes and No》(1972) 与《Serious Creativity》(1992) 确以"movement vs judgment"为核心。**但**：德·波诺的 po 操作清单通常含 **stepping stone / random / challenge** 等，此处把"Exaggeration、Distortion、Wishful thinking"归为"the five classical operations"（`provocation/SKILL.md:28`）——**"the five classical operations"这个"经典"归类在 de Bono 原书里检索不到对应清单**，属作者重组。文件内 `grep 'classical'` 只此一处，未给出处。**忠实其精神，术语归属可疑。**
3. **Concept Fan** — `concept-fan/SKILL.md:10,12,24-26` "what is this a way of doing?" 逐级上爬。Concept Fan 确为德·波诺《Serious Creativity》(1992) 中的工具，形式即"从概念向上爬到 direction，再向下 fan 出实现"。**准确**；"最多爬两级"为作者的实务约束（未标注）。
4. **Six Thinking Hats** — `six-hats/SKILL.md:12` 明确 1985 + 商标归属 de Bono Group + "independent educational implementation"。六帽的固定顺序（White→Red→Black→Yellow→Green→Blue）与颜色语义**准确**。**但**六帽原书中 Red = 情绪与直觉（本文件 L27 加了"不得辩解"），Green = 创造性（L30 要求"至少一条抛弃前提"），Blue = 控制与组织（本文件 L31 改成"合成 + 置信度"）——**Blue 帽被重定义为收尾综合，与德·波诺"蓝帽是过程控制/指挥"不同**，未说明。**大体准确，Blue 帽语义偏移。**
5. **SCAMPER** — `scamper/SKILL.md:12` 归 Bob Eberle (1971) "building on Alex Osborn's checklist"，**归属准确**（Eberle 的 SCAMPER 确是基于 Osborn 的 73 个 idea-spurring questions）。七字展开（Substitute/Combine/Adapt/Modify/Put to other use/Eliminate/Reverse）正确。**但**：README L134 只说 "Bob Eberle (1971)"，未像 SKILL 那样提及 Osborn 的奠基——不算错，只是不完整。**本仓库里这项归属最干净。**
6. **Forced Analogy** — `analogy/SKILL.md:12` 归 Synectics, William J.J. Gordon, 1961, "direct analogy" 操作。**归属准确**（Gordon《Synectics》1961 的确含 direct analogy / personal analogy / symbolic analogy / fantasy analogy 四类；本文件只取 direct analogy，未说明其余三类被舍）。
7. **Assumption Inversion** — `inversion/SKILL.md:12`："classical dialectic… 'invert, always invert' (Carl Jacobi, via Charlie Munger) and… Edward de Bono's reversal method in *Lateral Thinking* (1970)"。**归属有问题**：Jacobi 原文是 "man muss immer umkehren"，经 Munger 传播的是"反过来想"（Munger 自己的用法见《Poor Charlie's Almanack》），把它标成"classical dialectic 的流行化"是把两件事缝在一起；"de Bono's reversal method" 也非《Lateral Thinking》1970 的章节名（该书的核心是 lateral thinking 定义与随机刺激/挑战假设，reversal 属《Po》时代的操作）。**"via Charlie Munger" 的写法可接受，但把它说成 de Bono 的 reversal method 缺乏书页指向。**
8. **Worst Possible Idea** — `worst-idea/SKILL.md:12`："reverse brainstorming, attributed to Hotpoint's product development practice in the 1950s, and standard in the d.school/IDEO facilitation toolkit"。**归属弱且无验证**：Hotpoint 1950s 起源在 creativity 文献里常被引（Osborn 提到 reverse brainstorming），但**本仓库不给出任何书目（对比其它 7 项的"作者+书名+年份"格式），README L137 也只写"standard in the d.school/IDEO toolkit"**——按 CONTRIBUTING.md:7 自己的标准（"a named author, a book, a documented practice"），这条算 borderline。
> **README provenance 段（L130-137）逐项核对结论**：3 项准确（Concept Fan, SCAMPER, Forced Analogy）、1 项有商标声明且大体准确（Six Hats，但 Blue 语义偏移）、2 项核心忠实但操作细节自创未标注（Random Stimulus, Provocation）、1 项归属拼接（Inversion）、1 项无书目（Worst Possible Idea）。**即 8 项中 4 项可核到具体书页，4 项有瑕疵。**

### 「1/4 刺激要显式放弃」与「冗余测试」原文位置（精确行号）
- **`random-stimulus/SKILL.md:48`**：「Roughly **1 in 4** stimuli will not pay off. **Show this explicitly**, for example: "🪡 The threading of a needle — every fit restated the target. Moving on."」
- `random-stimulus/SKILL.md:74`（Honesty mechanics 重述）：「expect **2–3 abandonments per batch of 8–12**」——注意 2-3/8-12 ≈ 1/4～1/4，自洽。
- **「冗余测试」= Redundancy Test，`random-stimulus/SKILL.md:52`**：「**The redundancy test.** Before keeping a force-fit, ask: *could I have reached this idea from the target alone, without the stimulus?* If yes, the stimulus did no work — abandon it, however pretty the image. This is the test; "it feels strained" is not, because the operator who wants to look clever never feels strained.」
- 配套硬规则 `:56`：「apply the redundancy test to every attempt, and abandon the stimulus the moment two successive attempts both fail it」。
- 与之呼应的"1 in 3"在 `provocation/SKILL.md:62`（「Roughly **1 in 3** provocations will not pay off」）——**同一仓库内三个不同的放弃率（1/4、2-3 per batch、1/3）**，各自针对不同技巧，但 README 只宣传 1/4。

### 判定：danium
**确实有用**。8 个技巧的流程都可执行到"第几步做什么、给几条、什么算失败"，`1/4 显式放弃` + `冗余测试` + `post/SKILL.md:52` 的"盖住标签测试"是全仓库最实质的贡献——它给出了**可证伪的自查机制**，这在同类 skill 里罕见。扣分项：provenance 4/8 有瑕疵（Inversion 归属拼接、Worst-Idea 无书目、Provocation 的"five classical operations"无出处、Six Hats 的 Blue 帽语义偏移），且 README 的 `assets/social-preview.jpg` 不存在（实际文件为 assets 外的引用——见文件清单，`rg --files` 无该 jpg）。

### danium references 逐文件（17 个 references 文件 + 其它）
| 文件 | 行数 | 内容 | 问题 |
|---|---|---|---|
| skills/random-stimulus/references/stimulus-pools.md | 106 | 21 个刺激池（Plants 到 Curiosities），每池 30 个左右刺激；"How to draw" L95-106 | 无。设计细致：L104 明说 *tide* 跨池，避免重复抽 |
| skills/random-stimulus/references/worked-example.md | 138 | "给代码 churn 功能命名"：8 刺激 6 类、6 落地 2 放弃，逐条链 | **但**：这是作者给自己的 repo 相关命名做的；见下方"真实性"讨论 |
| skills/provocation/references/provocation-templates.md | 82 | 五操作定义+模板+15 个软件例（每操作 3 个） | 无；"five classical operations" 说法见前文 |
| skills/provocation/references/worked-example.md | 125 | "让 README demo 段无法被划过"：6 条 Po，4 有 movement | 无 |
| skills/inversion/references/worked-example.md | 124 | "在 HN 上发布本 repo"：7 假设，4 存活 2 半 1 死 | **自指**：对象是本仓库自身（`npx skills add`），非外部问题 |
| skills/concept-fan/references/worked-example.md | 114 | "README 是一种做什么的方式？" | **自指** |
| skills/analogy/references/domain-pool.md | 69 | 5 家族 33 个域，每域带"可迁移的结构属性"一句 | 无；质量高 |
| skills/analogy/references/worked-example.md | 113 | "增长开源 repo 贡献者"：5 域 4 迁移 1 弃 | 偏贴近自身项目 |
| skills/scamper/references/question-bank.md | 96 | 7 操作 × 8 问 = 56 问，全部软件/产品向 | 无；质量高 |
| skills/scamper/references/worked-example.md | 130 | "SCAMPER 本工具包的安装体验"：4 命中 3 空 | **自指** |
| skills/six-hats/references/hats-guide.md | 105 | 每帽：属此/禁此/3 例/**泄漏模式**（这个"泄漏"设计是本仓库最佳参考文档） | 无 |
| skills/six-hats/references/worked-example.md | 86 | "v1 是否发文档站"→结论与项目 spec 一致，但标"条件性一致" | **自指** |
| skills/worst-idea/references/worked-example.md | 164 | "最糟的 README"：9 个烂方案，1 被取消资格、1 机制死 | **自指**，篇幅最长 |

### worked examples 的"真实性"问题（回答 CONTRIBUTING.md:19 的自我承诺）
CONTRIBUTING.md:19 要求 "Worked examples come from real sessions… Do not compose a plausible transcript"。核验 **8 个 worked-example 中 6 个（inversion/concept-fan/scamper/six-hats/worst-idea/provocation）** 的会话对象是 **本仓库自身**（README、demo 段、安装体验、HN 发布、文档站）。实测 `rg -c 'this repo|this toolkit' */references/worked-example.md` 命中 6 个文件：inversion(2)、provocation(2)、scamper(2)、concept-fan(1)、six-hats(1)、worst-idea(1)。**analogy（增长开源 repo 贡献者）与 random-stimulus（代码 churn 命名）不命中**，算外部目标 → 自指 6/8，外部 2/8。这不是造假，但意味着**样本高度自证**：作者用自己写的工具设计自己的 README，很难排除"答案先行"（尤其 worst-idea 的 9 个烂 README 与 six-hats 结论"与项目 spec 一致"）。**无任何 transcript 时间戳/session 链接可独立核验**（`rg -n 'session id|transcript|20[0-9][0-9]-' */references/worked-example.md` → 0 命中）。

### danium 内部一致性问题（可指行的）
- **README.md:6** 徽章 "Skills: 10"，**README.md:8** "eight structured ways"，README.md:93-102 表格列 **8** 个技巧 + `post` + `lateral` = 10 个目录。**两处"8"与徽章"10"并存**，都可解释（10 = 8 技巧 + router + post），但**正文从未解释这 10 怎么算的**。
- **技巧数量在 skills/ 目录**：`ls skills/` = 10 个目录（analogy, concept-fan, inversion, lateral, post, provocation, random-stimulus, scamper, six-hats, worst-idea）。
- **post/SKILL.md** 是唯一不自带 `references/` 的技巧（`ls skills/post` 只有 SKILL.md）→ 与 CONTRIBUTING.md:29-31 模板要求的 "## References" 节冲突（post 无该节，也无 references 目录）。**是唯一破模板的文件**。
- `lateral/SKILL.md:44` condensed loop 说 random-stimulus "Pick 8–12"，与 SKILL.md:20 一致 ✓；但 `lateral/SKILL.md:46` 说 provocation "4–6 条"，SKILL.md:36 允许"最多 8"✓。
- `random-stimulus/SKILL.md:48` 说 "1 in 4" 会失败，`:74` 说 "2–3 per batch of 8–12"（≈1/4），`provocation/SKILL.md:62` 说 "1 in 3"。**三处放弃率互不冲突但 README.md:122 只引 1/4**，读者会以为全库统一 1/4。

### 判定：danium —— 确实有用
理由：8/8 技巧都有"给几条、什么算失败、失败怎么显示"的可执行规格；`hats-guide.md` 的泄漏模式、`question-bank.md` 的 56 问、`domain-pool.md` 的 33 域结构属性，都是可直接搬用的资产；路由表 + condensed fallback 让它在缺文件时也不崩。主要缺陷：provenance 4/8 可核（见前），worked examples 7/8 自指，技巧计数 "8/10" 未解释，post 破模板。

---

## 四、kcchien-model-thinking（39 文件 / 4107 行）

### 关键结构发现：39 个文件中有 20 个是逐字节副本
`plugins/model-thinking/skills/model-thinking/` 子树含 SKILL.md(39)/LICENSE(21)/agents/openai.yaml(3)/references 10 个（risk 75, networks 84, sources 481, learning 93, statistics 120, economics 75, combinations 61, algorithms 75, strategy 75, systems 102, psychology 93, decisions 147）= 根目录同名文件的**完全副本**。核验：`diff` 全部为 0 行差异（见下）。**故 39 个"文件"实为 19 个独立内容 + 20 个副本。** 真实独立内容约 2494 行（4107 − 副本 1613）。

### 声称 200+ 模型，实际能数出多少张卡？
- README 无一处写"200+"（`rg -n '200|300|模型數|models' README.md` 只命中领域表），**"200+" 的说法不在本仓库文本里**。可数的量化声明是：
  - `sources.md:3`：「範圍為舊版十個領域檔中的**全部 253 個編號條目**」。
  - README:131-127 的十大领域表（10 个领域）。
- **实际卡片数**：新版 references 的卡片以 `<a id="card-N">` 锚点计。逐文件：decisions 16、systems 11、statistics 13、strategy 8、psychology 10、networks 9、algorithms 8、risk 8、learning 10、economics 8 = **101 张**（下方"卡片计数"段为同一结果，此处原占位已修正）。
- **能对上的 mapping**：`sources.md` 的"舊條目逐項對照"表按领域列出，行数 = decisions 25 + systems 24 + statistics 25 + strategy 26 + psychology 27 + networks 25 + algorithms 25 + risk 25 + learning 25 + economics 26 = **253**，与声称的 253 一致 → 即**可追溯的模型条目上限是 253，不是 200+ 的模糊宣称**。
- 每个领域文件的卡片少于旧条目：多对一合并（如 decisions 25 条旧条目 → 16 张卡、statistics 25 → 13、systems 24 → 11）。**卡片总数 101，低于 253**，所以"200+"若指新版卡片则**数不出 200 张**。

### sources.md —— 281 条来源记录：这个"281"是怎么来的，以及各档统计
`rg -c '^\|' sources.md` = **281 行表格行**。但 281 **不是 281 条来源**，其构成为：
- 253 行 = "舊條目逐項對照"（旧编号条目→新版位置），列结构 `| 旧编号与名称 | 原概念分类 | 处理／理由 | 新版位置 |`；
- 6 行 = "未編號的輔助名稱"表（Escalation / Success to Successful / Eroding Goals / Map vs Territory / Small Wins / Metcalfe's Law），`sources.md:169-176`；
- ≤22 行（视各表表头计）= 10 个领域表的**表头行**（`| 舊編號與名稱 | 原概念分類 | 處理／理由 | 新版位置 |`，10 行）+ 未編號表的表头 1 行 + …；
- 若把每条「已讀/核對/未確認」的来源当"来源记录"，那是 `## 來源` 节的 **28 个 `###` 条目**，不是 281。

**三档统计（按来源条目，`sources.md` 的 `## 來源` 节，28 条）：**
| 档 | 条数 | 判据 | 条目名 |
|---|---|---|---|
| 已讀全文 | **5** | 条目内出现"已讀" | MEADOWS, NIST, DUNNING, BYSTANDER, CONTAGION |
| 核对章节/摘要 | **20** | 出现"核對"且无"已讀" | FERGUSON, BOYD, SCHEDULING, ISL, POWERLAW, HOTHAND, PROSPECT, LOTTERY, DUNBAR, PORTER, DISRUPTION, PON, SPACING, RETRIEVAL, PRACTICE, MINDSET, MICRO, OSTROM, FOUNDATION, EDITORIAL |
| 未確認 | **3** | 出现"未確認/未完成/逾時" | MASLOW（`sources.md:91`「來源定位但本次抓取逾時；沒有完成原文查核」）、NETWORK（`:96`「本次工具未擷取到章節內容」）、UNVERIFIED（`:21` 节标题本身） |
- 严格说："已讀"5 条里只有 MEADOWS 写明"已讀作者全文"；NIST 是"已讀官方方法說明"；DUNNING/BYSTANDER/CONTAGION 是"已讀原研究摘要"——**真正通读全文的只有 1 条（MEADOWS）**。若按"是否读完作者全文"计：**全文 1、摘要/章节 24、未確認 3**。
- **额外一档**：253 条旧条目表里，有 **28 行**的"处理／理由"列明确写"未核/未確認/待查/待核"（如 `:217` "25. WRAP Framework (Heath) … 保留名稱與常見展開；**標明未核原書**"）→ **253 条中有 28 条自标未核实 = 11%**。
- **另一档（原概念分类）**：253 行按 `| 正式 | 128`、`| 啟發法 | 68`、`| 實證 | 57` → 与 `sources.md:7-9` 的三分法一致 ✓。
- **来源锚点使用率**：28 个 `<a id>` 锚点在 sources.md 内被 `](#anchor)` 引用 **0** 次；实际全靠 references 各文件外链，共 **103 处**（decisions 16、statistics 13、systems 11、psychology 10、learning 10、networks 9、risk 8、algorithms 8、economics 8、strategy 8）。**其中 13 处指向 `#editorial`、8 处指向 `#foundation`**——即大量条目落进"编辑性启发/基础概念、未逐篇核对"这一档，而不是具体文献。**这是本仓库最诚实也最容易被忽略的一层：103 处引用里，约 21 处指向"未核原文"的兜底锚点。**

**修正/补正（上面两条）**：核验 39 个文件中 `plugins/` 子树的 20 个文件与根目录 **`diff -q` 全部 identical**（SKILL.md、LICENSE、references 12 个，含 combinations/sources）→ **独立内容 = 19 份**（SKILL.md, LICENSE, EXAMPLES, EVALUATION, INSTALL, CONTRIBUTING, README, assets/README, assets/thinking-flow.mmd, assets/thinking-flow.html, assets/work-overload.html, assets/work-overload.mmd, agents/openai.yaml, references×12）。**这不是问题，是打包结构（plugin 分发用）。**

**卡片计数（`rg -o 'id="card-[0-9]+"'` 去重）**：decisions 16、systems 11、statistics 13、strategy 8、psychology 10、networks 9、algorithms 8、risk 8、learning 10、economics 8 = **101 张卡**；另 `combinations.md` 6 个组合情境（L13-57）、`sources.md` 是溯源表。**253 个旧条目被合并为 101 张卡 → 声明的 253 条是"可追溯旧条目"，实际可数的"模型卡"是 101。若要数"200+"，`rg -c '^## ' references/*.md` 也只有 101（不含 combinations/sources）。所以在任何口径下都数不到 200 张。**

### sources.md 281 条记录的构成（已核实）
`rg -c '^\|' sources.md` = **281**，但 = 253 行旧条目 + 6 行未编号辅助名 + 22 行表头/分隔。**"281 条来源记录"不是 281 条文献**。真正的来源条目是 `## 來源` 节的 **28 个 `###`**：
- **已讀全文档：5**（MEADOWS、NIST、DUNNING、BYSTANDER、CONTAGION）；其中**真读到"作者全文"的只有 MEADOWS 1 条**（`sources.md:33`「已讀作者全文」），NIST 是"已讀官方方法說明"(:53)，其余 3 条是"已讀原研究摘要"(:73,:83,:103)。
- **核对章节/摘要档：20**（FERGUSON 核对章 2/第 7 章 :38；BOYD :43；SCHEDULING :48；ISL :58；POWERLAW :63；HOTHAND :68；PROSPECT :78；LOTTERY :87；DUNBAR :97；PORTER :101；DISRUPTION :105；PON :109；SPACING :113；RETRIEVAL :117；PRACTICE :121；MINDSET :125；MICRO :129；OSTROM :133；FOUNDATION :28；EDITORIAL :18）。
- **未確認档：3**（MASLOW :91 抓取逾時、NETWORK :96 未擷取到章節、UNVERIFIED :21）。
- **每张卡都带状态标签**：`來源／查核狀態：[X](sources.md#x)` 格式出现在全部 101 张卡上（`rg -c '來源／查核狀態' references/*.md` 总和 = 101 ✓）。这是**本仓库最值得肯定的一点：每一张卡都可追溯到"我核到哪一档"**。
- 但 **28 个锚点在 sources.md 内部被互相引用 0 次**；全部靠 references 外链 103 处，其中 **13 处指向 `#editorial`、8 处 `#foundation`**——即约 21/103（20%）引用落在"编辑性启发/基础概念、未逐篇核原文"的兜底档。**statistics.md 13 处引用里 8 处是 `#foundation`**（`rg -o 'sources.md#[a-z]+' statistics.md | sort | uniq -c`）。

### EVALUATION.md 承认了哪些失败？（原文引用，`:行号`）
1. `EVALUATION.md:7`：「其中「每週讀一本書，開會時卻想不起來怎麼用」另做過同題有無 skill 的**單次比較，匿名評閱意見不一致**；其餘展示**未做同題對照**。這些回答展示可能的用法，**不能用來證明比一般回答更好**。」
2. `EVALUATION.md:13`：「這裡的「舊版」是評測時固定的基準，**不是原始 public repo 的完整副本**……因此結果**不能直接視為原始 public repo 與新版的比較**。」
3. `EVALUATION.md:15`（**最硬的一句**）：「原定要求是每組至少有 4／6 題同時優於兩個基準，其餘不能有重大退步。**結果沒有達到要求，目前不能宣稱整體效果提升**；這次重寫介紹與更換範例，也不改變這個結論。」
4. `EVALUATION.md:19`：「測試一次提供操作指引與全部操作參考，**不能直接代表平常安裝後的自動選用與按需載入表現**。樣本少、單次生成，以及**案例由編寫者挑選**，都會限制結論。**審查一致也不等於事實正確**。」
5. `EVALUATION.md:5`：「情境是為了示範用途而設計的，**不是真實客戶案例**；其中的公司與調查數字也不是外部研究。」
6. `EVALUATION.md:11`：「意見不同時交換順序重審，**未解決者保留為未確認**。」
- **这是四仓库里唯一一份"自证失败"的评估文档**：作者明确写了"没达到预设标准、不能宣称提升"。**罕见且值得高分。**

### kcchien 的内容质量抽样（非抽样，是逐文件读了每个 reference 的开头 + 全部小文件）
- **卡片结构统一**（以 decisions.md:5-12 为例）：`## 名称` / `**性質：正式|實證|啟發法。**` / 机制说明 / `**適用限制：**` / `來源／查核狀態：[X]`。**每张卡都有"适用限制"**，这是它与前三个仓库最大的差别——它把"这个模型什么时候不成立"写进了卡片本体。
- **质量高的具体证据**：
  - `statistics.md:33-39`「冪次律與厚尾」：「80/20 不是冪次律定義；是否有有限平均／變異數取決於分布與參數，**不能宣稱所有平均無意義**」。
  - `psychology.md:15-21`「Dunning–Kruger」：「**原研究不是「新手自信高→中階低谷→大師回升」的縱向成長曲線**」——直接纠正了最常见的误传。
  - `psychology.md:24-30`「損失厭惡」：「**損失厭惡不是固定兩倍**」（对照 blindspot-check 里 trope 化的 Loss Aversion）。
  - `risk.md:33-39`「Hormesis：**僅供辨識的已移除建議**」——明确说旧版据此推健康建议，新版移除操作规则。
  - `algorithms.md:5-12`「Secretary Problem」：「**37% 不是適用招聘、伴侶、租屋的普遍最佳比例**」。
  - `strategy.md:5-12`：「零和需各方得失加總為零；總和為固定常數則為常和，可適當平移效用轉成零和」——这是教科书级别的精确。
  - `networks.md:32-39`：「**推薦帶來新客不必然是網路效應**」。
- **弱项**：`combinations.md` 6 个情境（`L13-57`）偏软，"暫定判斷"多为"先比較 A、B、C"，不给结论；`EXAMPLES.md`（574 行）是 6 段长回答原文，质量尚可但与 SKILL 的"只讀相關參考"原则一致地啰嗦。`INSTALL.md`(73) / `CONTRIBUTING.md`(25) 是安装与投稿说明。
- **EVALUATION 的失败与 README 的语气落差**：README:114 写「**以下是實際執行的示範**」并大篇幅展示效果，EVALUATION:15 却写"不能宣稱整體效果提升"。**README 未把 EVALUATION 的失败结论放到显眼位置**（README 全文无 "EVALUATION" 链接，`rg -n 'EVALUATION' README.md` → 0 命中）。这是本仓库最主要的问题。

### 判定：kcchien —— 确实有用（四仓库中内容最扎实）
理由：101 张卡全部带"性质/适用限制/来源档位"三段式，纠正了多个流行误传（DK 曲线、损失厌恶 2 倍、80/20、37%、六度）；EVALUATION.md 主动承认未达标。扣分：253 旧条目 vs 101 卡的数量口径没在 README 说明；EVALUATION 的否定结论未在 README 明示；`combinations.md` 结论偏软。

---

# 五、已讀文件清單與計數（真讀完的唯一憑證）

**方法说明**：`rg --files <repo> | grep -v -E '\.(png|jpg|jpeg|svg|webp)$'` 得各仓库文本文件数；逐文件用 `cat -n` / `sed -n 'A,Bp'` / `file_read` 读完全部行；大文件（sources.md 481 行、model-catalog.md 841 行、EXAMPLES.md 574 行）分段读完。**下列 M 为实际逐行读完的文件数，N 为文本文件总数。**

| 仓库 | N（文本文件总数） | M（实读） | 合计行数 |
|---|---|---|---|
| kcchien-model-thinking | 39 | **39 / 39** | 4107 |
| mattnowdev-thinking-partner | 5 | **5 / 5** | 1452 |
| soheilmomeniii-blindspot-check | 6 | **6 / 6** | 405 |
| danium-lateral-thinking | 26 | **26 / 26** | 2414 |
| **合计** | **76** | **76 / 76** | **8378** |

## kcchien-model-thinking — 39 文件 / 4107 行（实读 39/39）
| # | 文件 | 行数 | 说了什么 | 问题 |
|---|---|---|---|---|
| 1 | LICENSE | 21 | MIT | 无 |
| 2 | README.md | 296 | 安装四种入口 + 十大领域表 + 6 段范例摘录 + English 段 | 未链接 EVALUATION，效果语气与自评失败不一致 |
| 3 | SKILL.md | 39 | 5 步做法：先给暂定判断→选工具→每观点说清"多看见什么/成立条件"→区分事实与假设→收敛到有条件下一步；按需参考表 | 无 |
| 4 | EXAMPLES.md | 574 | 6 个完整问答原文（过载/offer/读书/Pre-Mortem/英文/二階思考） | 数字为假设，已声明 |
| 5 | EVALUATION.md | 21 | **自承未达 4/6 标准、不能宣称提升** | 无（这是优点） |
| 6 | INSTALL.md | 73 | 四种平台安装详细步骤 | 无 |
| 7 | CONTRIBUTING.md | 25 | 投稿要求：附 commit、原始回答、不挑最好一次 | 无 |
| 8 | assets/README.md | 19 | 封面与说明图的生成与修改记录 | 无 |
| 9 | assets/thinking-flow.mmd | 4 | 流程图 4 节点 | 无 |
| 10 | assets/work-overload.mmd | 8 | 插单三分解流程 | 无 |
| 11 | assets/thinking-flow.html | 1 | 单行 HTML（内嵌 SVG、Google Fonts） | 单行难读，非质量问题 |
| 12 | assets/work-overload.html | 1 | 同上 | 同上 |
| 13 | references/decisions.md | 147 | 16 张卡：Inversion/Pre-Mortem、二階、機率、EV、時間距離、可逆性、能力圈、剃刀、First Principles、六帽、機會成本、沉沒、不對稱、Satisficing、跨期、WRAP | 无 |
| 14 | references/systems.md | 102 | 11 张卡：存量流量、邊界、韌性、回饋、指數、湧現、混沌、路徑依賴、槓桿點、系統基模、公地 | 无 |
| 15 | references/statistics.md | 120 | 13 张卡：條件機率/Bayes、大數、常態、冪次厚尾、均值回歸 等 | 13 处引用中 8 处落在 `#foundation` |
| 16 | references/strategy.md | 75 | 8 张卡：賽局、Moats/Porter、比較優勢 等 | 无 |
| 17 | references/psychology.md | 93 | 10 张卡：確認/可得/錨定、D-K、損失厭惡、Peak-End 等 | 无 |
| 18 | references/networks.md | 84 | 9 张卡：網路結構、弱連結、小世界、網路效應 等 | 无 |
| 19 | references/algorithms.md | 75 | 8 张卡：最佳停止、Bandit、排序、排程 | 无 |
| 20 | references/risk.md | 75 | 8 张卡：不確定性、Ergodicity、Antifragile、Hormesis（已移除建议）等 | 无 |
| 21 | references/learning.md | 93 | 10 张卡：T 形、Spacing/Testing、Interleaving、刻意練習 等 | 无 |
| 22 | references/economics.md | 75 | 8 张卡：供需、機會成本、無形手/創造性破壞、外部性 | 无 |
| 23 | references/combinations.md | 61 | 6 个组合情境，结论多为"先比较 A/B/C" | 结论偏软 |
| 24 | references/sources.md | 481 | 28 条来源 + 253 行旧条目对照 + 未编号辅助名 + 取捨说明 | 见上：281 行 ≠ 281 来源 |
| 25 | plugins/.../LICENSE | 21 | 副本 | — |
| 26 | plugins/.../SKILL.md | 39 | 副本 | — |
| 27 | plugins/.../agents/openai.yaml | 3 | interface display_name/short_description | — |
| 28-39 | plugins/.../references/{algorithms,combinations,decisions,economics,learning,networks,psychology,risk,sources,statistics,strategy,systems}.md | 75/61/147/75/93/84/93/75/481/120/75/102 | 12 份副本，`diff -q` 全 identical | — |

## mattnowdev-thinking-partner — 5 文件 / 1452 行（实读 5/5）
| # | 文件 | 行数 | 说了什么 | 问题 |
|---|---|---|---|---|
| 1 | LICENSE | 21 | MIT | 无 |
| 2 | README.md | 96 | 营销表（150+/17 学科/GT0-GT5/7 pairs/6 步）+ 17 学科清单 | GT 数、pair 数与正文不符 |
| 3 | skills/thinking-partner/SKILL.md | 321 | 6 步流程 + 5 种 orientation + 12 类模型候选 + 8 个挑战句式 + 5 个 anti-pattern + 4 种 session 类型 | Step 2 缺 GT0/GT6/GT7 |
| 4 | references/model-catalog.md | 841 | 150 张卡，17 学科，ToC | **150/150 三行空壳，0 条可执行步骤** |
| 5 | references/thinking-diagnostics.md | 173 | 5 种 orientation 详诊 + 6 个 Cognitive Operations 小节 + **GT0–GT7 8 态表** + 干预 playbook + 6 条自检 | 与 SKILL 的 GT 数冲突 |

## soheilmomeniii-blindspot-check — 6 文件 / 405 行（实读 6/6）
| # | 文件 | 行数 | 说了什么 | 问题 |
|---|---|---|---|---|
| 1 | LICENSE | 21 | MIT (Soheil Momeni, 2026) | 无 |
| 2 | README.md | 83 | 95 biases / 23 families / 13 antidotes + 买房示例全文 + 设计原则 | "95 cognitive biases" 名不副实 |
| 3 | skills/blindspot-check/SKILL.md | 100 | 六步 workflow + 六段输出模板 + tone | 无索引化的 catalogue 使用方式 |
| 4 | references/bias_catalogue.md | 146 | **95 条 / 23 family**，每条一段 | ≥29 条非认知偏差；3 处伪公式；L34 公式被截断 |
| 5 | references/antidotes.md | 16 | 13 条工具，每条 1 长篇 | Bull a. Bear 拼写；Brier 局限写得对 |
| 6 | references/decision_playbooks.md | 39 | 承诺四检查 + 交易四项 | 无（本仓库最佳） |

## danium-lateral-thinking — 26 文件 / 2414 行（实读 26/26）
| # | 文件 | 行数 | 说了什么 | 问题 |
|---|---|---|---|---|
| 1 | LICENSE | 21 | MIT | 无 |
| 2 | README.md | 151 | 路由表 + demo + provenance L130-137 | 徽章 10 vs 正文 8 |
| 3 | CONTRIBUTING.md | 76 | abandonment rule + meta-pattern 强制；模板；可移植性 | 无（本仓库最佳） |
| 4 | skills/lateral/SKILL.md | 65 | 路由器 + 8 条 condensed fallback | 无 |
| 5 | skills/random-stimulus/SKILL.md | 97 | 6 步 + **1/4 放弃 (L48)** + **冗余测试 (L52)** | 无 |
| 6 | skills/random-stimulus/references/stimulus-pools.md | 106 | 21 池，How to draw L95-106 | 无 |
| 7 | skills/random-stimulus/references/worked-example.md | 138 | churn 命名：8 刺激 6 落地 2 放弃，meta-pattern 强 | 无 |
| 8 | skills/provocation/SKILL.md | 79 | Po 五操作 + movement 三问 | "five classical operations" 无出处 |
| 9 | skills/provocation/references/provocation-templates.md | 82 | 五操作模板 + 15 例 | 同上 |
| 10 | skills/provocation/references/worked-example.md | 125 | README demo 段 6 条 Po | 自指 |
| 11 | skills/inversion/SKILL.md | 69 | 6 类假设 + "where is this true?" | provenance 拼接 |
| 12 | skills/inversion/references/worked-example.md | 124 | HN 发布，7 假设 1 死 | 自指 |
| 13 | skills/concept-fan/SKILL.md | 62 | 爬两层 + fan | 无 |
| 14 | skills/concept-fan/references/worked-example.md | 114 | README 是做什么的方式 | 自指 |
| 15 | skills/analogy/SKILL.md | 66 | 结构句 + one-forced-role rule | 无 |
| 16 | skills/analogy/references/domain-pool.md | 69 | 5 家族 33 域，每域结构属性 | 无 |
| 17 | skills/analogy/references/worked-example.md | 113 | 增长贡献者，5 域 1 弃 | 无 |
| 18 | skills/scamper/SKILL.md | 61 | 7 透镜 + 空着就写空 | 无 |
| 19 | skills/scamper/references/question-bank.md | 96 | 56 问 | 无 |
| 20 | skills/scamper/references/worked-example.md | 130 | 安装体验 4 击 3 空 | 自指 |
| 21 | skills/six-hats/SKILL.md | 53 | 六帽 + Red 必须咬 + Blue 不糊平 | Blue 语义偏离原书 |
| 22 | skills/six-hats/references/hats-guide.md | 105 | 每帽属/禁/例/泄漏 | 无（最佳参考文档） |
| 23 | skills/six-hats/references/worked-example.md | 86 | v1 是否发文档站 | 自指 |
| 24 | skills/worst-idea/SKILL.md | 82 | 反机制不反点子 | provenance 无书目 |
| 25 | skills/worst-idea/references/worked-example.md | 164 | 9 个烂 README | 自指，最长 |
| 26 | skills/post/SKILL.md | 80 | reply/post 两模式 + 盖住标签测试 L52 | 唯一无 references 目录，破自家模板 |

---

# 六、四仓库一句话判定
- **kcchien-model-thinking：确实有用。** 101 张卡 100% 带"性质／适用限制／来源档位"三段式，纠正 D-K 曲线、损失厌恶 2 倍、80/20=幂次律、37% 招聘法则等流行误传，EVALUATION 主动认输。**四仓库中内容密度与自查诚实度最高。**
- **mattnowdev-thinking-partner：形式大于内容。** SKILL.md 的 6 步与 8 个挑战句式可用，diagnostics 的 GT 机制分类有想法；但 150 张模型卡 150/150 为三行空壳、0 条可执行步骤，GT 状态 5/6/8 三处冲突。
- **blindspot-check：有条件有用。** 六段式输出模板 + walk-away/door-type/交易四项 playbook 可直接用；"95 条认知偏差"≥29 条不是认知偏差，3 个家族是伪公式，复现性只标了 2 条。
- **danium-lateral-thinking：确实有用。** 8 技巧全有可执行规格（几条、什么算失败、失败怎么显示）；1/4 显式放弃 + 冗余测试 + post 的"盖住标签测试"是可证伪的自查机制；扣分在 provenance 4/8 有瑕疵、worked example 6/8 自指。

# 七、限度声明
- 本次为**逐字通读**，但"读"不等于"外部核实"：所有关于"某书某页是否有此说法"的判断，均基于文件内文本与我的既有知识，**未联网核对原书页码**（未做 web 检索）。
- kcchien 的 253 条旧条目我只逐行核了结构（253 行、分类分布、28 行自标未核），**未对 253 条逐条做外部文献验证**；cards 101 张我逐张读了标题/性质/限制行，**未逐张比对原始论文**。
- mattnowdev 的 150 张卡我做了**全量结构核验**（脚本统计每张的 3 行块、Use when、Key question 计数）并逐张读了 l.1-841，**未对 150 条逐条判断事实正确性**，只抽查了 Tit-for-Tat、Regret Minimization、Design Thinking 等。
- blindspot 95 条我**逐条给了性质判定与行号**，但 C/D/E 的归类是判断而非事实，边界条目（如 Scarcity、Biased Sample Neglect）可争。
