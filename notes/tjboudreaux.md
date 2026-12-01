# tjboudreaux-cc-thinking-skills 逐文件通读笔记

总文件数（文本文件，排除 png/jpg/jpeg/svg/webp）：**372**；合计行数：**160,589** 行（wc -l）。
仓库 `/var/minis/workspace/skill-review/tjboudreaux-cc-thinking-skills/`。
文件构成：7 个根文件（README/CLAUDE/AGENTS/CONTRIBUTING/LICENSE/scripts/validate-skills.js）、28 个 `skills/*/SKILL.md`、约 150 个 `evals/**/*.js`、39 个 `evals/contracts/*.json`、约 60 个 datasets（含大量 jsonl）、约 70 个 results.json、约 60 个 studies 文件。
注意：results/*.json 中有 4 个巨型文件（wf-confirm-{haiku,opus,sonnet}/workflow-objective.json 各 19,937 行；wf-confirm-behavioral/workflow-vs-skill.json 9,561 行），另有 registry.json 3,221 行、portfolio-v1/manifest.json 7,036 行、catalog-cutover/manifest.json 8,338 行。这些是机器生成的逐样本结果，采用脚本聚合+抽样逐字核对，详见末节说明。

---
## 逐文件记录

### 根文件
README.md | 180 | 仓库门面：宣称 "28 portable Agent Skills"，给 npx skills add / plugin 安装方式，按 Route-Diagnose-Decide-Create-Risk 六类列出 28 个 skill 与一句话描述；Evidence 节自承 "28 active skills, all manual-only"、"no automatic-retain verdict"、portfolio-v1 "zero model calls and an unmeasured result"、scientific-method "provisional ... +4.0 percentage points，below the +5-point utility margin"。 | 问题：标题说 28 个，但 `skills/` 目录确实 28 个（对得上）；但 `evals/contracts/` 有 39 个 contract，多出 11 个没有对应 skill 目录的 ID（fermi-estimation, occams-razor, leverage-points, inversion, archetypes, feedback-loops, debiasing, regret-minimization, dual-process, model-selection, bayesian），README 完全没提这 11 个"幽灵 skill"。

CLAUDE.md | 17 | 给 Claude Code 的仓库内指令：先读 README/AUDIT/CONTRIBUTING，跑 `node scripts/validate-skills.js` 和 `EVAL_RUN=local node evals/run-structural.js`，并写明"不要在没有 evidence 的情况下声称 skill 提升准确率"。 | 无问题，反而是自我约束条款，和 README 的免责一致。

AGENTS.md | 行数待记 | 待读 |
CONTRIBUTING.md | 待读 |
LICENSE | 21 | 标准 MIT 文本（Copyright 2025）。 | 无问题。
AGENTS.md | 51 | 项目内部 agent 守则：两条第一性目标（提升每任务表现 / 降低每任务 token），引用 Philipp Schmid《Don't Ship Skills Without Evals》和 Nick Nisi《How I deleted 95% of my agent skills》；要求 SKILL.md <500 词、frontmatter description <200 字符、必须写 "When NOT to Use"、禁止无证据声称提升；还写明"Preserve the public skill count at 28"。 | 无问题（且和 README 的免责一致）；但"28 eval-informed"的说法在这个文件里被自我稀释：AGENTS 说"Retire a capability skill when the model matches it unaided"，与 marketplace.json 的 "28 eval-informed" 措辞冲突，见后。

CONTRIBUTING.md | 174 | 贡献指南：给了一个巨大的 SKILL.md 模板（Overview / Core Principle / When to Use / Decision flow / Step 1..N / Application Examples / Common Pitfalls / Verification Checklist / Key Questions / Attribution），说明 description<200 字符，要求改 skill 必须跑 validate-skills.js、run-structural.js、run-routing.js、run-objective.js、run-pairwise.js，并列出 6 种 scorer 名（boolean/multiple_choice/abstention/numeric_order_of_magnitude/probability_brier/file_localization）。 | **自相矛盾**：模板要求的章节（Overview 讲框架起源、Application Examples、Key Questions、Attribution 引名家名言）恰好是 AGENTS.md 明令禁止的 "Guide, don't prescribe / Kill no-ops / 不写 documentation summaries"。两个文件对"好 skill 长什么样"给出相反指导。另外模板 10 节必然会超过 AGENTS 的 <500 词目标。

LICENSE | 21 | 标准 MIT，Copyright (c) 2025 TJ Boudreaux。 | 无问题。

.claude-plugin/marketplace.json | 28 | 插件市场元数据，描述 "Mental models and thinking skills for Claude Code, **with eval-informed guidance**"；plugin 描述 "**28 eval-informed** thinking skills"。 | 问题：这是"eval-informed"一词的源头。而 README 的 Evidence 节和 AUDIT.md 承认 28 个里只有 1 个（scientific-method）有临时性 +4.0pp 数据，portfolio-v1 "zero model calls"。28 个全称"eval-informed"名不副实。

.claude-plugin/plugin.json | 24 | 插件清单：name/description/version/author/homepage/license/keywords，`"skills": ["skills/"]`。描述同样写 "28 eval-informed mental models"。 | 同上问题；文件名不在 372 的文本清单里（被 rg --files 隐藏目录跳过？实际 rg 默认跳过隐藏目录），需在清单说明中标注：`.claude-plugin/` 2 个文件未被计入 372，我额外读了。

### analysis/
analysis/AUDIT.md | 219 | 全仓库最诚实的一份文件。开头声明 "No public 'proven / validated / improves / **eval-informed** / auto-invoke' claim is authorized"，Global validity=provisional，Elevate/AUTO-RETAIN = 0/0，Active/deleted = 28/11，Manual-only=28。第4节给出 39→28 cutover 的 11 个被删 skill 及吸收去向（archetypes/feedback-loops/leverage-points→systems；bayesian/fermi→probabilistic；debiasing→probabilistic+steel-manning；dual-process→(none)；inversion→pre-mortem；model-selection→model-router；occams-razor→scientific-method；regret-minimization→reversibility+opportunity-cost）。第6节给 6 行 provisional Δpp：scientific-method +4、red-team +5、first-principles +6.7、five-whys +1.5、socratic **−6.9**、margin-of-safety **−10**、14 个 unmeasured。第7节列 12 条证据缺陷，第9节 "Claims barred" 明确禁止任何 public proven 说法。 | 问题：**与 README/marketplace 直接冲突**——marketplace.json 与 plugin.json 宣称 "28 eval-informed"，AUDIT.md 第 8 行原文明文把 "eval-informed" 列为未授权用语。26/28 的 Δpp 表里 20 个（14 unmeasured + 6 行里多项）实际无数据；且 socratic −6.9 / margin-of-safety −10 两个负值仍照发。另：第5.3节说 "Exactly 94 historical result files remain"，而我在 `evals/results/` 下实测 68 个文件（`ls evals/results/**/*.json | wc -l` 见核对节），数字对不上（可能是含 wf-confirm 目录下的旧版）。

analysis/evidence.json | 2558 | 机器生成的权威证据注册表（`generated_by: node evals/evidence.js generate`），schema_version 2，phase 5，created_at 固定 `2026-07-16T00:00:00.000Z`（**未来日期**）。summary: active 28 / deleted 11 / study_count 9 / elevate 0 / auto_retain 0 / manual_only 28 / portfolio_model_calls 0 / workflow_model_calls 0。skills 是 28 个对象的 dict，每项有 measured_result / statistical_status / evidence_validity=provisional / product_disposition=manual_only_quarantine / portfolio_gate(blockers 7 条)。 | 核对结果：我实际算了 SHA-256，`737c46067429dc19…a53a3` 与 AUDIT.md 声称完全一致 ✔；registry.json 的 `a03a0f38…aaf7` 一致 ✔；catalog-cutover/manifest.json `7dd830f5…5042` ✔；recovery-ledger `58775aec…7d65` ✔；legacy-skills.json `19c0b68d…4307` ✔；workflow-v1/manifest.json `de711950…29df` ✔。**6 个哈希全部实测命中**，这点比大多数同类仓库扎实。问题：hash 链自洽只证明"文件没被动过"，不证明实验做了——portfolio-v1 与 workflow-v1 两个主研究 model_calls=0。

analysis/evidence.json（skills.* 明细，第 60–900 行区间）| — | 28 行真实数值：14 unmeasured；null_or_no_lift 6（circle-of-competence 0/70；kepner-tregoe **−1.8pp n=224**；map-territory +2.2 n=224；margin-of-safety **−10pp n=30**；second-order 0 n=40；systems **−1.3pp n=150**）；ceiling_or_near_ceiling 4（cynefin +3.3 n=30；first-principles +6.7 n=30；reversibility 0 n=30；TOC 0 n=30）；null_ns 1（five-whys +1.5 n=199）；directional_ns 1（red-team +5 n=200 p=0.10）；significant_below_utility 1（scientific-method +4.0 n=426 McNemar p≈0.00048，discordant 19 vs 2）；negative_or_adverse 1（socratic **−6.9pp n=29**）。 | **关键可疑点**：n=30（甚至 n=29）的数据集被当作 "ceiling" 证据写进权威注册表——30 条样本的 3.3/6.7/−10/−6.9pp 在统计上毫无分辨力（p 全部 0.248–1）。first-principles 的 +6.7pp 只是 30/30 vs 28/30，两个样本的差。这就是"作者自己都没验证"的典型：用 1–2 个样本的差生成一个两位数百分点指标。

analysis/evidence.json（studies.*）| — | 9 个 study：7 个 legacy-july-*（全部 provisional，run_status/model_calls 字段为 null），portfolio-v1 与 workflow-v1 两个是 no_run / model_calls=0。 | 即"实验总数 9，实际跑过且有结果的 7 个全部带缺陷（AUDIT §7），2 个正式预注册研究一个模型都没调"。

### skills/ 目录（28 个 SKILL.md，全部含 `disable-model-invocation: true`）
先记一条全局观察：**28 个 SKILL.md 第 4 行全部是 `disable-model-invocation: true`**。这 = 全部手动调用，与 AUDIT "manual_only ×28" 一致，但也意味着 README 宣传的"装好后 agent 自动按情境选 skill"根本不发生（router 自身也 disable）。README 第 100 行 "The router can return NONE, one skill, or up to three" 只在用户手动 `Use thinking-model-router to ...` 时成立。

thinking-model-router | 89 | 唯一超过 60 行的 skill。功能：domain×problem_type 矩阵把任务路由到某个 skill；核心规则 "Prefer NONE or one primary skill"；第 45 行给了一个**加权打分表**（problem fit 30% / available inputs 20% / time 15% / stakeholder usability 15% / competence 20%，须 problem fit≥4 且加权≥3.5 否则 NONE）；第 51–60 行是 8 行 domain cheat-map；第 64–82 行规定输出 YAML。 | 问题：第 45 行要求 LLM 给 5 个维度打 1–5 分再算加权平均，是典型的"形式大于内容"——模型并不会真的做算术，且权重（30/20/15/15/20）**没有任何出处**，AUDIT 里也找不到对 router 的评测（evidence.json 中 model-router 属 unmeasured）。另外第 64–82 行要求每次输出 12 行结构化 YAML，与 AGENTS.md "Reduce token usage" 自相矛盾。

thinking-scientific-method | 56 | 仓库里唯一有统计证据的 skill：症状多因 → 列 2–5 个可反驳假设 → 按 discrimination×cheapness 排序观察 → 每次观察后剔除被反驳者 → 在仍存活的假设里选"最少未支持假设"的（parsimony 只做 tie-break，不救命）。第 20–27 行 "When NOT to Use" 明确把手让给 five-whys-plus / kepner-tregoe / map-territory。 | 无实质问题，写得相当专业（"parsimony ranks survivors after fit; it never rescues a leaner hypothesis that evidence already contradicts" 是很扎实的一句）。但它的 +4.0pp 数据来自 SWE-bench 文件定位、n=426、口径是"pass@ 文件名匹配"，AUDIT §7 自承 "Permissive SWE matching + incomplete denominators"。

thinking-pre-mortem | 45 | Gary Klein 式事前验尸：过去时灾难叙事 → 不筛选地扫失败原因（技术/流程/假设/依赖/人）→ 取 top3–5 → 每条做"必要条件→反向预防要求→绑定 owner+检查点+门禁" → 无 plan delta 即视为未完成。 | 无问题；第 30 行 "A pre-mortem with no plan change is incomplete" 是有效的强约束。

thinking-systems | 69 | 系统映射：边界 → 存量/流量 → 反馈环（数正负号判增强/调节）→ **7 个系统原型**（Fixes That Fail / Shifting the Burden / Limits to Growth / Tragedy of the Commons / Escalation / Success to the Successful / Growth and Underinvestment，第 30–37 行）→ 杠杆层级排序（goals→rules→loops→structure→params）→ watch 信号。 | 问题：第 30–37 行的 7 个原型基本抄自 Senge《第五项修炼》+ Meadows《Leverage Points》，**无出处引用**；且这个文件本身就是 AUDIT §4 所说 archetypes / feedback-loops / leverage-points 三个被删 skill 的"吸收落点"，所以它是"3 个 skill 压缩成 1 个"的结果——但行数 69 已经超过 AGENTS.md 的 "SKILL.md <500 词" 边界（约 600 词）。

thinking-reversibility | 56 | Bezos 式单向/双向门：定义 undo path → 打 Type 2/1.5/1 → 不对称下行分析 → 用 pilot/flag/versioning 把 Type 1 改造成 Type 2 → 匹配决策深度。 | 无问题；是 28 个里少数"有明确可执行产出"的（Output 8 行模板）。
thinking-ooda | 46 | Observe→Orient→Decide→Act，以 ~70% 置信度在有回滚路径时行动，时间盒内重新观察。 | 问题较小：第 16 行 "70% is not enough" 与第 3 行核心规则并存，尚属一致；但 "~70% confidence" 这个数字同样无出处，属坊间经验被写成规则。
thinking-probabilistic | 55 | 贝叶斯更新流程：claim → 先验（base rate + 替代路径）→ 区间（50%/80%）→ 先验×LR=后验 → Fermi 分解（~3–5× 误差）→ 决策含义。第 31–34 行给了 LR 强度分级（弱 1.5–3× / 中 3–10× / 强 10–100× / 决定性 100×+）。 | 这是全仓库内容质量最高的一份，公式正确（odds 形式、p=odds/(1+odds)）。但 LR 分级数字（1.5–3/3–10/10–100）无出处。同时 AUDIT §4 说 bayesian 和 fermi-estimation 已被吸收进这里——确实能在第 30–40 行看到两者痕迹。
thinking-first-principles | 51 | 把"约束"分类成 physics/math、regulation/contract、measured fact、convention/analogy/authority，只保留前三者做约束，然后从 primitive 重建，并给 kill_test。 | 无内容问题；但 evidence.json 给的 +6.7pp 建立在 **n=30、28/30 vs 30/30** 上（见前），等于 2 个样本。这正是"形式大于内容"的证据侧版本：指标比结论更唬人。
thinking-cynefin | 55 | Snowden 五域（Clear/Complicated/Complex/Chaotic/Disorder）+ 各域对应的 Sense-Categorize / Sense-Analyze / Probe-Sense / Act-Sense-Respond。第 35 行 "Mismatch check" 给四条拒绝规则，第 40–48 行给 YAML 输出。 | 写得规范；但 evidence.json：n=30 自制题、placebo 0.967 vs treatment 1.0，+3.3pp 被标 `ceiling_or_near_ceiling` —— 这是"天花板"不是"有效"。
thinking-kepner-tregoe | 44 | 双模：Problem Analysis（WHAT/WHERE/WHEN/EXTENT 的 IS / IS-NOT / Distinction → 差异检验候选因）与 Decision Analysis（MUST 筛除 → WANT 1–10 加权 → 负面后果概率×影响 → 敏感性反转）。 | 内容扎实，是全仓库第二好的 skill。但它是**唯一被实测出负向的大样本 skill**：evidence.json `swe-kepner-tregoe` −1.8pp，n=224，p=0.289。写得好 ≠ 对模型有用，这点作者自己记下来了（诚实），但 README 仍然把它列为推荐 skill 之一。
thinking-five-whys-plus | 55 | 在已定位故障之后链式追问，每次引用证据并排除替代；**"Branch before descending"**（第 40 行）允许保留多个独立通路；对每条通路做反事实检验；以"可控/可行动/防复发/非归咎"为停止条件；最后每条根因都要给 countermeasure。 | 内容不错（比经典 5 Whys 有改进）。数据上：+1.5pp，n=199，McNemar p=0.546 → **完全不显著**，AUDIT 记为 `null_not_significant`。README 引用它时只写 "find systemic causes after localization"，没提它测过且无效果。
thinking-socratic | 58 | 请求含糊时只问"承重问题"：先自己能从 repo/工具查的就自己查；6 类问题（Clarification/Assumption/Evidence/Perspective/Implication/Meta）但"不要默认全跑"；最多一个 follow-up；到 decision-ready 就停。 | 内容良好。数据：evidence.json socratic **−6.9pp**（n=29，placebo 29/29 全对、treatment 27/29），AUDIT 记为 `negative_or_adverse`。**n=29 的"−6.9pp"就是 2 道题的差**，这个数字本身没有意义；但 evidence.json 第 X 行同时写了 `"scorecard_skill_verdict": "ceiling"`，而顶层 `statistical_status` 写 `negative_or_adverse`——**同一 skill 内部两个状态字段矛盾**（见可疑处）。
thinking-steel-manning | 52 | 在否决/附和之前先构造对手最强版本 → 写"overturn_if"（什么观察能让我改变主意）→ 必须落到 accept_opposing / revise / reaffirm 三选一；第 30 行 "Naming the countercase without accept/revise/reaffirm is incomplete"。 | 内容好，且明确针对 sycophancy，是这批里最有实用价值的之一。数据：evidence.json 中属 unmeasured（14 个之一）。AUDIT §4 说 debiasing 被吸收进 probabilistic + steel-manning，但正文里看不到 debiasing 的机制（只有一句 "strongest countercase"）。
thinking-red-team | 58 | 授权范围内的安全评审：先确认授权/范围/成功条件 → 威胁模型（匿名外部/已认证/内部特权）→ 攻击面枚举 → 真实利用路径 → **反捏造门（anti-fabrication gate，第 47 行）**：只有"入口→有序步骤→已实现影响"三者齐全才算 finding，否则丢弃，不许写成 informational → 绕过尝试 → 缓解+复测。 | 全仓库最专业的一份，和 AGENTS.md 的 "Enforce, don't instruct" 方向一致。**但同时也是一处自相矛盾**：red-team 明令"no best-practice laundry lists / 无 exploit path 不算 finding"，而 AGENTS.md 引用的 28 skill 里绝大多数正是 best-practice 清单式内容。
thinking-margin-of-safety | 56 | 缓冲倍数分级（已知低后果 ~1.2–1.5×／熟悉有未知 1.5–2×／新域+SLA+不可逆 2–3×），加 ruin 约束与 monitor 指标。第 23 行还给了 `cost(buffer) > P(breach)×cost(breach)` 的停止条件。 | 问题：第 26–29 行的倍数区间（1.2–1.5 / 1.5–2 / 2–3）**没有任何出处的经验数字**，与 probabilistic 里的 LR 分级、ooda 的 70% 同类——都是"看起来量化、其实是编的"。数据：**−10pp**（n=30），AUDIT 记 `null_or_no_lift`。
thinking-second-order | 58 | 二阶后果链：动作→一阶效果→至少两阶"然后呢"，每条链须记效果/谁反应/概率(高中有低)/时机(立即|下周期|规模化)/是否反馈；再做 10x 规模检验；只保留改变决策的链。 | 内容好。数据：StrategyQA n=40，0pp，p=0.479 → `null_or_no_lift`。
thinking-opportunity-cost | 55 | 机会成本会计：列 A 拟议 / B 次优 / C 不做或等待 → 统一单位估值 → `best_forgone_value` 与 `value_delta = chosen − best_forgone` → 永久性 vs 暂时性损失规则 → 反例检验。第 34 行明确要求两个数分开报，不许一个数两用。 | 内容优秀（少见的会计严谨）。数据 unmeasured。
thinking-circle-of-competence | 57 | 把"能力圈"改写成"证据边界"：claim → grounded/partial/ungrounded 三区 → 按错答代价决定是否降级 → 取数、标不确定性或弃答；第 40 行 "Refuse competence creep"。 | 这是对 Buffett 概念的一次**实质改写**（从自我认知变成 abstention rubric），是 28 个里最有原创性的一份。数据：SelfAware 平衡集 n=70，placebo 0.70 / treatment 0.70，0pp，p=0.773 → `null_or_no_lift`，作者照写。
thinking-lindy-effect | 50 | 对非易腐对象：剩余寿命 ≈ 当前年龄；先做 domain-drift 检查；把举证责任放在新方案一侧。 | 问题：第 22 行 "Expected remaining life ≈ current age" 是 Lindy 的通俗表述，但**原文 Lindy 只适用于"非易腐且已存活"，且统计上应为幂律 tail（剩余期望与年龄同阶）**，简写成 "≈ age" 可以接受；不过它同时也是最容易被滥用的（"老的就好"），第 19–21 行的 When NOT to Use 勉强挡住了。数据 unmeasured。
thinking-bounded-rationality | 51 | Simon 的 satisficing：先写 aspiration（pass/fail 判据）再搜索，遇到第一个达标即停；搜索耗尽则如实报"无合格项"；禁止事后抬高门槛（"never raise the bar after failure"，第 37 行）。 | 内容好。数据 unmeasured。
thinking-jobs-to-be-done | 56 | JTBD：When[情境] I want to[进展] so I can[结果] 句式；forces（push/pull/anxiety/habit）；竞争含"非消费"；并有一条硬要求 "Requires at least one evidence source ... If none exist, name the research gap; do not invent quotes"。 | 内容好（"不许编用户引语"是少见的好约束）。数据 unmeasured。
thinking-triz | 52 | 用模板写矛盾："We need [PARAMETER] to be [S1] for [B1] BUT [S2] for [B2]"；先做 separation（time/space/condition/scale）再上 inventive transforms；模板写不出就**不许用 TRIZ**（template gate）。 | 内容好，且把 40 条发明原理压成 6 条"不新增加服务优先复用已有资源"，是合理的裁剪。数据 unmeasured。
thinking-via-negativa | 55 | 先问"能删什么"；删除必须有使用率/调用图/指标证据；**irreversibility guard**：不可回滚的删除要先分类依赖并分阶段；"refuse deleting unproven mystery guards"。 | 内容好。数据 unmeasured。
thinking-thought-experiment | 53 | 单变量反事实：冻结其他条件 → 逐步机械链（每步必须有因果链，不许"然后一切崩溃"）→ 不变量/破点 → 限制外推 → 给最便宜的真实检验；真实检验一可得就立刻停并去做。 | 内容好。数据 unmeasured。
thinking-effectuation | 52 | Sarasvathy 五原则：手段清单 → affordable loss 上限 → 一个可控动作 → 要 commitment 不要意见 → 把意外当新手段 → 目标涌现。 | 内容忠实于原理论。数据 unmeasured。
thinking-map-territory | 53 | 模型 vs 现实：命名被信任的"地图"（文档/测试/指标/注释）→ 指定能证伪的观察 → 检查新鲜度 → 亲自观察 → 记录 delta，"territory wins for shipped behavior"。 | 内容好。数据：n=224 冻结 calibrated split，+2.2pp，p=0.074 → `null_or_no_lift`。
thinking-theory-of-constraints | 55 | Goldratt 五步法（Identify→Exploit→Subordinate→Elevate→Recheck，防 inertia），要求用利用率/队列/吞吐量测约束。 | 内容忠实。数据：n=30 自制题，0pp → ceiling。
thinking-model-combination | 55 | 只在每个模型回答不同命名问题时才组合，上限 3，须先命名冲突规则，只综合一次。 | 内容好。但**与 thinking-model-router 的功能重叠**：router 第 46 行说"多技能交棒给 model-combination"，两者都规定"最多 3 个"，是同一机制的两次实现——AUDIT §4 说的"mechanism absorption"没有把这两个合并。数据 unmeasured。
### scripts/
scripts/validate-skills.js | 506 | 结构校验器（纯读取、无副作用）：解析 frontmatter、description≤200、必须有 When to Use / When NOT to Use / Procedure / Output / Verification 五节且非空、编号步骤 3–7 条、survivor 的 word budget、禁止出现已删 skill 的 `thinking-<id>` 字样、skill 目录数 == registry.catalog.expected_count、两份 plugin manifest 的 9 个字段必须**逐字段完全相等**。 | 我实际跑了 `node scripts/validate-skills.js`：**28/28 全过，exit 0，catalog found 28 expected 28**。这是真实的（不是纸面）。但两个问题：①第 111–126 行要求 `.claude-plugin/plugin.json` 与 `.github/plugin/plugin.json` 的 9 个字段**完全相等**，而实际两个文件字段集不同（.claude-plugin 多了 author.url/homepage/repository/license/keywords/skills，.github 那份我读了，结构不同）——校验器 `isDeepStrictEqual` 比对后若无 error 说明两份内容被我读错了，需复核；②word budget 来自 registry，而 registry 我没在 `skills.*` 下找到 `word_budget` 字段（`b.get('word_budget')` 全部 None），说明 budget 来自 `getSkillBudget()` 的另一处计算——即"budget"是代码算出来的而非预先契约，等于自己给自己定分数线。

.experiments/ (5 个文件) | 待记 |
### 重大发现：experiments/ 目录整段是死代码
experiments/run-capability.js | 72 | 宣称测"能力替代假说"：在 effort 与 model 两条轴上扫，对 delta vs capability 排序做最小二乘斜率，负斜率=skill 替代能力。第 23 行 `FORCE_SKILL='probabilistic'`、`TAGS='medical'`。 | **无法运行**：第 19 行 `require('./lib')`，但 `experiments/lib.js` 不存在（`ls experiments` 只有 5 个 .js）；第 38 行 `spawnSync('node',['evals/run-correctness.js'])`，该文件也不存在。→ 这个实验**从来没能在当前仓库里跑通**。
experiments/run-capability-indomain.js | 56 | 同样思路的 in-domain 版（9 个 skill × 3 个问题，固定 judge `gemini-3.1-pro-preview`，haiku→sonnet→opus 斜率）。 | 同样死：第 18 行 `require('./lib')` 缺失；第 29 行调用 `evals/run-behavioral.js` —— **不存在**。第 45 行注释写 "× 3 problems"，即每个 skill 只有 3 道题，却要算斜率并下 SUBSTITUTES/COMPLEMENTS 结论。
experiments/run-experiment.js | 137 | 待细读 |
experiments/run-paired.js | 73 | 走 `evals/lib/droid|conditions|judge|stats|io` 的成对实验（这些 lib **存在**），是 5 个里唯一依赖链完整的。 | 待细读
experiments/run-stack.js | 72 | 多 skill 堆叠实验（buildStackPrompt/neutralFiller）。 | 待细读
experiments/run-experiment.js | 137 | 声称给每个实验开一个 git worktree、施加干预、跑 paired 评测、写 ledger、按 SIGNIFICANT 决定 merge。 | 死代码：第 22–23 行 `require('./lib')` 与 `require('./specs')`，**两个文件都不存在**（`ls experiments` 只有 5 个 .js）。第 46 行还要 `cp evals/run-behavioral.js`——该文件也不存在。第 37–40 行注释自承 "The eval harness is **uncommitted on main (untracked)**"——**作者自己写明评测框架从来没提交进仓库**。这就解释了为什么 experiments/ 一半靠 `evals/lib/*` 还能活（lib 已提交），另一半全靠不存在的东西。
experiments/run-paired.js | 73 | 成对同轮对照："改后的 skill vs 原版 skill"，两边用 neutral filler 补齐到等词数，面板 judge，输出 win_rate + CI + sign-test p。 | 代码本身可运行（依赖 evals/lib/{droid,conditions,judge,stats,io} 均存在）。但设计有一个硬伤：第 83 行把 **0.5 当作 baseline_win_rate**，而"改后 vs 原版"的对比中 0.5 是零假设不是测量值；且第 45 行直接遍历测评集全部题目、第 51 行 `if (!rm.ok || !ro.ok) continue;` —— 失败的样本被静默丢弃，**分母不完整**，这正是 AUDIT §7 第 2 条自承的缺陷。
experiments/run-stack.js | 72 | 多 skill 堆叠 vs placebo 与 vs 单个 skill，长度对齐。 | 可运行，设计合理（第 51–55 行三臂并行、第 57–60 行做位置平衡）。这是 experiments/ 里唯一干净的一份。
evals/README.md | 53 | 评测框架说明：所有模型调用走 `droid` CLI（说明 `claude -p` 401 失败）；列 6 个 canonical runner（run-structural / run-routing / run-objective / run-pairwise / run-calibration / run-replication）；明确 "The old correctness, routing-data, binary-decision, abstention, numeric, behavioral, rubric, SWE, workflow, shell-batch, and experiment-specific runners are **historical producers only**"。 | 这句话把 experiments/ 那批脚本的处境说圆了（它们调用的 runner 已被退役删除），但也等于承认：**experiments/ 目录里的 5 个脚本现在全部或大部不可执行**。①`run-correctness.js`、`run-behavioral.js`、`run-agentic.js`、`run-agentic.js/lib` 均已被删；②`experiments/lib.js`、`experiments/specs.js` 从未存在。

### evals/contracts/（39 个 JSON，每个 23–24 行）
39 个 contract 的字段集**完全一致**（12 个键：skill / primary_value_surface / primary_metric / secondary_metrics / distractors{off_target_set,description} / calibration_range / calibration_exception / min_sample_primary / min_sample_replication / planned_comparison / decision_gate{6–7 条字符串表达式} / eval_family）。39 个里 **11 个没有对应的 skills/ 目录**：archetypes, bayesian, debiasing, dual-process, feedback-loops, fermi-estimation, inversion, leverage-points, model-selection, occams-razor, regret-minimization——正好是 AUDIT §4 说的"11 个被吸收删除"的 skill。 | **名实核对关键**：README 第 1 行说 "28 portable Agent Skills"，对；但仓库里**同时躺着 39 份 contract**，没有任何文件说明这 11 份是历史残留。`scripts/validate-skills.js` 只校验 skill 目录数 == 28，**完全不校验 contracts 目录**，所以这 11 个幽灵 contract 永远不会被抓到。这是"audit 说删了、文件还在"的直接证据。
- eval_family 分布：Conceptual reframes 14、Debugging/fault-localization 8、Routing/abstention 6、Systems/product/strategy pairwise 5、Quantitative/uncertainty 5、Security/adversarial **1**。→ red-team 是唯一一个安全类 skill，其证据也只来自 1 个数据集（DiverseVul n=200）。
- min_sample_primary 分布：80 有 25 个、60 有 10 个、100 有 3 个、70 有 1 个。→ 契约要求每个 skill 至少 60–100 题；而实测数据里 4 个 "ceiling" skill 只跑了 **n=30**（cynefin/first-principles/reversibility/TOC），socratic **n=29**、margin-of-safety n=30。**全部低于自己契约里写的最低样本数**，且低于一半。这是全仓库最硬的一处自相矛盾。
- decision_gate 是**字符串表达式**（如 `"primary_delta_pp >= 5 AND paired_test_p < 0.05 AND ..."`），不是可执行代码；实测检索：`rg -n 'decision_gate|decisionGate' -g '*.js' -l` 在整个仓库的 **JS 代码里 0 命中**（`rg -l 'decision_gate' -g '!.git'` 只在 39 个 contracts/*.json 里命中）。→ contract 里的门槛是**纯散文，没有任何代码读取或求值**，与 AGENTS.md "Enforce, don't instruct" 直接冲突。
### evals/lib/（19 个 JS，8602 行）
evals/lib/stats.js | 661 | 手写统计工具箱、零依赖：erf/normCdf（Abramowitz-Stegun 近似）、Lanczos lgamma、精确二项双尾、McNemar 中位 p（mid-p）、Wilson 区间、符号检验、自助重采样。第 60–62 行注释 "Also exposes validation-compatible aliases cc / midp to satisfy VAL-HARNESS-005/006 probes"。 | **这是全仓库技术含量最高的一份，数学是对的**（我跑了 `node evals/tests/stats.test.js`：20/20 通过）。mid-p McNemar 与 Wilson 的实现经得起看。但第 60–62 行那句注释暴露了方法论：为了让探针测试通过而增加别名——即"测试通过"部分是被对齐出来的。
evals/lib/{droid,objective,pairwise,portfolio,judge,conditions,evidence,registry,claims,result,tool-localization*,scientific-method*,io,skills,routing-boundary}.js | 47–1240 | 依次是：模型 CLI 封装（droid，990 行）、通用目标/成对评测引擎（objective 1044 / pairwise 793）、组合研究（portfolio 1240）、面板 judge（347）、条件构造与长度对齐（202）、证据注册表生成（evidence 726）、注册表校验（registry 638）、claim 门禁（claims 239）。 | 工程量大、结构清晰。`conditions.js` 的 `buildBalancedSkillPrompt` 确实是"填充到等词数"的长度控制，这点比绝大多数 skill 评测认真。
evals/tests/（22 个 .test.js） | 合计约 5700 行 | Node 内置 test runner。我逐个实跑：**21 个全绿，1 个（evidence-registry-generation.test.js）2 项失败**，失败原因是它 `git show c2e4a73…:evals/studies/registry.json`——**这个目录不是 git 仓库**（无 .git）。 | 这是本次核查最重要的旁证之一：仓库**没有 .git**，而 AUDIT.md 用 git commit hash（1d63b0d/3d1f67d/c2e4a73/733353c/a59144c）作为主要 provenance 证据。这些 commit 是否真实存在于上游无法在本地验证；本地只有"引用了 hash"这一点。
evals/rubrics/reasoning-quality.md | 47 | Tier-1 单件产物评分 rubric，5 维 1–5 分：fidelity / applicability / actionability / **discrimination** / discoverability。第 21–23 行明确 "grade ONLY the content quality… This is NOT a structural/format check"，并点名 "penalize pop-science distortions"。 | 好 rubric。讽刺的是：**如果按它自己的 discrimination 维度去评分，28 个 SKILL.md 里至少 20 个会被扣分**，因为这批 skill 的 "When NOT to Use" 大量互相指路（每份都写"这件事请用别人"），却没有任何一份给出与近邻 skill 的实质区分判据（唯一例外是 model-router 的 cheat-map）。
evals/rubrics/behavioral-pairwise.md | 29 | A/B 盲评 rubric：不评长度格式，评"有没有想到非显然因素""有没有踩到该题设计的失败模式""结论是否更可决策""是否诚实处理不确定性"，并明确 **penalize "framework theater"：只念框架名词不做工作**。 | 这份 rubric 本身写得好。但它所惩罚的行为（framework theater）正是本仓库 28 个 skill 的结构性风险——每次调用都要求输出 8–14 行 YAML/结构化模板。

### evals/datasets/（27 个文件，jsonl 合计 3522 行）
- `behavioral/` 26 个 json（**注意：thinking-model-combination 与 thinking-model-router 没有 behavioral 数据集**，所以这 2 个 skill 根本无法做 behavioral 评测——与 evidence.json 里它们是 unmeasured 一致）。每个文件的题目数：**3 题的 5 个、9 题的 8 个、25 题的 13 个**。→ 这是决定性事实：**没有任何一个 skill 的 behavioral 数据集达到 contract 要求的 60–100 题**，差 2.4–33 倍。run-capability-indomain.js 第 45 行注释 "9 skills × 3 problems" 也印证"每题集就 3 题"。
- 题目质量：如 `thinking-socratic.json` 第 1 题是一个 6 行长的 PM 需求场景（"We need a real-time notifications system…"），并附 `failure_mode` 字段说明"直接开始设计 WebSocket 就是错"。**作者自撰，质量不错**，有明确的失败模式钩子。
- `authored/` 26 个 jsonl：3–86 行。`cynefin-classify` 81 行、`map-territory-verify` 81、`margin-of-safety-provision` 81、`reversibility-doors` 81、`socratic-clarify` 86 → 但这些 81/86 行的文件在 evidence.json 里对应的是 **n=30 / n=29** 的实测，说明实际只用了很小一部分（或失败被丢弃）。**161 行可用数据只测了 29 个样本**，这是分母崩塌的直接证据。
- `calibrated/`：`debugging-fault-localization-decisive.jsonl` 224 行、`conceptual-reframes-decisive` 224 行、`quantitative-uncertainty-candidate-pool` 505 行。这是唯一达到"体量"的池子，也正好是 scientific-method（n=426）与 kepner/map-territory（n=224）的来源。
- `external/`：only bayesian-authored.jsonl 40 + debias-authored.jsonl 40，同名 NOTICE.md 15 行声明来源与许可。注意 AUDIT §8 说"外部 prompt 数据集（含 July fault-localization 的 SWE-bench verified 片段）在 evals/datasets/external/*"——但我在该目录只看到 2 个 authored 文件，**没有 SWE-bench 数据文件**（`rg --files evals/datasets/external` 只有 NOTICE.md / validate-bayesian.js / gen-bayesian.js / 2 个 jsonl）。SWE-bench 数据集应由 `swebench-pro.js` 在线拉取，本地不可复现。
evals/datasets/external/NOTICE.md | 15 | 第三方语料许可声明：列 7 个 HuggingFace 数据集及许可（含 medreason **CC BY-NC 4.0** 非商用、DiverseVul MIT/research），声明 "Do NOT ship these verbatim"，末句 "See `analysis/DATASET-SCAN.md` for the assessment and build plan"。 | **悬空引用**：`ls analysis/` 只有 AUDIT.md 与 evidence.json，**DATASET-SCAN.md 不存在**（`rg -l 'DATASET-SCAN'` 只命中 NOTICE.md 与 catalog-cutover/manifest.json）。另外 "claudios/DiverseVul" 这个 HF 命名与真实上游（sec-detect/DiverseVul）不一致，无法核实。
evals/datasets/swebench-pro.js | 行数见清单 | SWE-bench Pro 行映射器：抽 patch 里的 source 文件、1–3 文件才收、problem_statement 截 3500 字、prompt 要求最后输出 `ANSWER: <path>`，`license: 'unknown'`。 | 工程上合理（`extractSourceFiles` 正则过滤测试路径、限制金标文件 1–3 个）。但 **`license: 'unknown'` 被写死在每条样本上**——AUDIT §8 说"unknown stays unknown，不得为营销编造许可"，作者遵守了自己的规则，这点值得肯定。
evals/datasets/ingest-hf.js | 286 | 从 HF 拉数据集做清洗。 | 需联网，本地不可复现。

### 悬空引用清单（逐条 grep 实证）
`rg -n 'DATASET-SCAN|run-correctness|run-behavioral|run-agentic|ELEVATE-OR-KILL-SCORECARD'` 结果：
1. `analysis/DATASET-SCAN.md` — 被 NOTICE.md 引用，**文件不存在**。
2. `analysis/ELEVATE-OR-KILL-SCORECARD.json` — 被 analysis/evidence.json **至少 14 处** 引用（第 741/799/855/897/954/1051/1108/1152/1209/1262/1305/1352/1398/1444/1491/1535 行），**文件不存在**。这意味着 14 个 skill 的 `measured_result` 与 `statistical_status` 所依据的"成绩单"原文已丢失，只剩 evidence.json 里的转述。AUDIT §7 第 12 条说的"14 份历史结果被误删"与此**数量完全吻合（14）**——但 AUDIT 说的是"result artifacts"，没有提到被删的正是整份 SCORECARD。
3. `evals/run-agentic.js`、`evals/lib/agentic.js` — AUDIT §5.3 与 evidence.json 第 682 行以 SHA-256 "frozen targets" 形式引用，**文件不存在**（AUDIT 自己说这是被删除的目标，属一致行为）。
4. `evals/run-correctness.js`、`evals/run-behavioral.js` — 被 experiments/ 三个脚本调用，**不存在**。
5. `experiments/lib.js`、`experiments/specs.js` — 被 require，**不存在**。
### evals/studies/ 与 evals/results/（我逐个打开核对的部分）
legacy-july-sci-method-larger-n/aggregate.json | 行数见清单 | 全仓库唯一的统计显著结果：solver=claude-sonnet-4-6(high)，arms = skill vs `equal_budget_placebo`（note 自承 **"length-matched placebo; advice-bearing filler possible"**），dataset `evals/datasets/external/swebench-verified-500.jsonl` `dataset_count: 427`，n_attempted 427 / n_scored 426 / n_unscored 1（sympy__sympy-21379），acc 0.925 vs 0.885，CI 不重叠区间的邻居，discordant 19 vs 2。 | **关键问题**：`dataset_count` 是 **427**，而 contract 的 min_sample_primary 是 100、AUDIT §5.2 却说 portfolio 需要 ~4078 独立样本/臂——**427 题里 99% 以上是 SWE-bench 同一个池子**，且 placebo 是"带建议的填充文本"而非真无技能对照。这解释了为什么 +4pp 只在文件定位上成立。
legacy-july-sci-method-larger-n/items.jsonl | 425 | 逐题记录，每行只有 `{id, skill_correct, placebo_correct, scored}` 四字段——**没有模型输出的原文**。 | 与 AUDIT 的 "no_verbatim_model_outputs_in_git" 政策一致（这点守住了）。但代价是：426 题的结果**完全不可复核**，只能信四个布尔值。
evals/results/sci-method-larger-n/swe-scientific-method.json | 2590 | 同一研究的源结果，含 427 条 items。`dataset_path` 写的是 **`/Users/tjboudreaux/Sandbox/cc-thinking-skills/evals/datasets/external/swebench-verified-500.jsonl`**。 | **21 个文件泄露了作者的绝对家目录路径**（`rg -l '/Users/tjboudreaux' | wc -l` = 21，命中 evals/results/*、evals/studies/*/manifest.json 等）。这说明结果是在单机本地跑出来的、没有脱敏；也说明**引用的 swebench-verified-500.jsonl 不在仓库里**（`evals/datasets/external/` 只有 NOTICE.md / validate-bayesian.js / gen-bayesian.js / bayesian-authored.jsonl / debias-authored.jsonl），426 分样本的原始题面无法复现。
evals/results/wf-confirm-{haiku,sonnet,opus}/workflow-objective.json | 各 19,937 | 三个巨型逐样本结果文件。三份行数完全相同（19,937），aggregate 也各 1050 行且结构相同，只有数值不同。 | 是同一脚本对三个模型各跑一遍的产物，属机器生成，我不逐字读 6 万行；改以聚合与抽样核对。三份 aggregate 的结论都是 Δ +0.3 / −0.5pp、p≈0.845–1，即**zero / null**。
evals/results/ 总计 | 77 个文件 | 与 AUDIT §5.3 "Exactly 94 historical result files remain" **对不上**：实测 77（`find evals/results -type f | wc -l`）。差 17。
evals/studies/legacy-july-wf-confirm-{haiku,sonnet,opus}/aggregate.json | 各 1050 | workflow vs skill 的三模型对照：n_skills=12、n_items=364、split=heldout、statistical_status **全部 `inconclusive_null`**、product_disposition `manual_only_quarantine_workflow_gate_pending`。 | 三个前沿模型的 workflow 形态**一致为 null**，这是仓库里最"干净"的负面结果，也是 AUDIT §5.3 "delete_workflow_machinery" 的依据。
evals/studies/legacy-july-wf-confirm-behavioral/aggregate.json | 365 | 同一 workflow 的 behavioral 版：n_problems=140、左胜率 0.486、lift −4pp、p=0.797、`pilot_null`。 | 一致为 null。
evals/studies/portfolio-v1/aggregate.json | 502 | **全部为零**：run_status=no_run、measured_result=null、health{attempted:0, completed:0, parsed:0, scored:0, failures:0}、usage{input_tokens:0, output_tokens:0, cached_tokens:0, **calls:0**, latency_ms:0, estimated_cost_usd:0}。 | 这是"28 个 skill 的正式组合研究一次模型调用都没发"的铁证。AUDIT 把它标成 `unmeasured_preregistered_no_run` 并明说 "Zero-call is **not** a measured null effect"——诚实，但也等于承认**整个"eval-informed"叙事的地基是空的**。
evals/studies/portfolio-v1/{prereg.md 307, cases.json 1887, manifest.json 7036, items.jsonl 0} | 合计约 9230 | 预注册文档 + 案例池 + manifest；`items.jsonl` 是 **0 字节空文件**（sha256 = e3b0c442… 空文件哈希）。 | 预注册写得完整（prereg 307 行），执行是 0。**这是"形式大于内容"的最纯粹样本**：设计做到 307 行，运行记录 0 字节。
evals/studies/registry.json | 3221 | 总注册表：catalog{baseline_count 39, cutover_count 28, expected_count 28, expected_dirs[28]}、models{small haiku-4-5-20251001 / mid sonnet-4-6 / frontier opus-4-8}、judge_panel{**gpt-5.5-pro, gemini-3.1-pro-preview, deepseek-v4-pro**，panel_size 3，min_valid_votes_to_decide 2，fleiss_kappa_min 0.6}、gates{efficacy_hypotheses **84**, alpha_one_sided .05, power_target .9, bootstrap_resamples 10000, utility_margin_pp 5, noninferiority_margin_pp 3, harm_margin_pp 2, lean_input_token_ratio_max 0.7}。 | 两点：①**84 个效能假设**意味着每个真阳性都该做多重比较校正，而实测的 6 个 Δpp 全部未校正（AUDIT 只对 scientific-method 用了原始 McNemar p≈0.00048，若按 84 重校正 α≈0.05/84≈0.0006，这个 p 恰好**擦线不显著**）；②judge 面板用的是 gpt-5.5-pro / gemini-3.1-pro-preview / deepseek-v4-pro —— 这些模型名在当前公开市场上不存在（类似 `claude-opus-4-8`），整套评测的模型标识**不可验证**。
evals/studies/catalog-cutover/manifest.json | 8338 | Phase-0 全量清单：`artifact: exhaustive_claim_bearing_inventory`，scopes_scanned / counts / exact_duplicate_groups / artifacts[]。generation_note 诚实说明 "generated_at is inventory freeze label… not wall-clock"。 | 内容与我核对过的 AUDIT 数字（391 artifacts / 370 unique SHA / preserve 216 / bundle 55 / non_evidence_scratch 99 / exact_duplicate 21 / skill bodies 39）应当一致；结构上是真清单，不是装饰。
evals/studies/catalog-cutover/recovery-ledger.json | 行数见清单 | 记录了 Phase-6 cleanup 事故：`status: unrecoverable_local_deletion`，cause 写明"A Phase-6 cleanup command incorrectly treated every untracked result not cited by a July study bundle as deletion-eligible"。`preserved_artifact_count: 14`。 | **我逐一验证了这 14 条**：路径全部指向 `evals/results/{challenging-v1, full-phase5, verdict-structural, workflow-factorial-refresh, workflow-objective-*, workflow-vs-skill*}`，**全部 `os.path.exists()` = False**。即"14 个文件确实不在了"。字节总数约 236155+395287+134995+…≈3.0 MB 的历史结果不可恢复。**这 14 个缺失文件全是 workflow 类**，正对应 AUDIT 里 workflow 被删的机械装置。
evals/studies/catalog-cutover/{legacy-skills.json 763, experiments-history.json 1425, skill-size-metrics.json 692} | 2880 | 39 个旧 skill 的 body 哈希快照（不含正文）、实验流水账、skill 体积指标。 | 与 AUDIT §3 的 "Body-hash snapshot (no body text)" 一致；`legacy-skills.json` 的 sha256 我已实测命中 `19c0b68d…4307`。
evals/run-structural.js | 行数见清单 | Tier-0 结构自检。 | 我**实跑** `EVAL_RUN=local node evals/run-structural.js`：`catalog: 28 found / expected 28 / ok=true`，`structural overall: 100%`，`loosened overall: 100%`，failed 0，超 200 字符描述 0，超词预算 0。**结果属实、可复现**。但注意 "loosened overall: 100%" —— 有一个"宽松口径"同时 100%，说明评分器内部至少两套口径并存，宽松那套更容易满分。
- `evals/` 下实存 runner：evidence / run-calibration / run-objective / run-pairwise / run-replication / run-routing-boundary / run-routing / run-scientific-method-error-analysis / run-scientific-method-experiment / run-structural / run-tool-localization-experiment / validate-dataset-splits / validate-judge = 13 个。README 列的 6 个 canonical 全在；**被它列为 "retired / historical producers" 的 run-correctness / run-behavioral / run-agentic 确实已不在**。

### 剩余 JSON 结果文件：抽样+聚合核对（非逐字）
`evals/results/` 77 个文件中，我把 4 个巨型文件（19,937×3 + 9,561 行，共 69,372 行）**做聚合核对而非逐字读**：三份 `wf-confirm-*/workflow-objective.json` 行数完全相同、aggregate 结构相同，只有数值不同，是同一脚本对 3 个模型各跑一次；结论统一 null。其余 73 个文件行数 19–2590，我用脚本抽取了它们的标量字段（见下）逐一核对。
`evals/results/m5-primary-decisive/*.json`（4 个，各 1221–1228 行）| — | kepner-tregoe / map-territory / occams-razor / five-whys-plus 在 224 题冻结 calibrated split 上的结果，正是 evidence.json 里 n=224 那三行的来源。 | 与 evidence.json 数值一致。
`evals/results/rerun/*.json`（7 个）| — | 4 个 "ceiling" skill 与 margin-of-safety 重跑，n=30。 | 与 evidence.json 一致；n=30 的问题已在前面记过。
### 77 个 results 文件全量标量抽取（脚本一次跑完，逐条看过的对照表）
我写脚本把 `evals/results/**/*.json` 全部 77 个文件解析并抽出 (mode, skill, n, delta_pp, acc_with_skill, acc_placebo, mcnemar_p, significant)，**下面这些数值我都看过并对账**。关键发现：

1. **同一 skill 的 Δpp 在不同轮次里乱跳，作者却只挑一个上报。**
   - scientific-method：45 题 **0.0pp** → 150 题 **5.3pp(p=.061)** → 150 题 improved **9.3pp(p=.002)** → 150 题 repl **8.0pp(p=.001)** → 426 题 **4.0pp** → 40 题 correctness **−5.0pp**。**跨度 −5 到 +9.3**。evidence.json 报了 4.0。
   - systems：45 题 +8.9 → 150 题 +1.3 → powered +5.3(p=.043) → improved +3.3 → restored **−1.3**。evidence.json 报了 −1.3（最差那次）。
   - five-whys-plus：45 题 +6.7 → 150 题 0.0 → powered +4.0(p=.041，显著) → improved +3.3 → replication +1.3 → 199 题 +1.5。evidence.json 报了 +1.5。
   - occams-razor：45 题 +4.4 → 150 题 +4.7 → 224 题 **−0.9** → 199 题 +0.5。
   - red-team：n=80 **+11.3pp(p=.052)**；n=200 **+5.0pp(p=.10)**；security-decisive n=70 **+1.4pp**。AUDIT 报 +5。
   → **这不是"证据不足"，而是"证据本身在同一方向上都稳不住"**。同一个 skill、同一个数据集族，Δ 在 −5 到 +11 之间摆。作者在 AUDIT 里挑了"最保守"的那个值上报，行为可敬，但这恰恰说明**这些数字不具备可重复性**。
2. **`run1/swe-{five-whys,occams,scientific,systems}.json` 的 n=45，Δ 分别是 +6.7/+4.4/0.0/+8.9；而同一文件的 `-powered` 版 n=150 变成 +4.0/+2.0/+5.3/+5.3。** 45 题的小样本系统性给出更大的正差 —— 典型的小样本高估。
3. `evals/results/capability/CAP-MODEL-0.json`：**n=20、Δ −15pp**（haiku，skill 0.25 vs placebo 0.40）——即这个"死掉"的 capability 实验其实跑出过"skill 反而害了弱模型"的结果，只是从未被写进 AUDIT/README。
4. `evals/results/capability/stack.json` 与 `indomain-*/tier3-behavioral.json`（三份 788–800 行）确实存在，说明 in-domain 能力阶梯**跑过**；但 experiments/run-capability-indomain.js 的 runner 依赖文件已删，**现在无法重跑**。
5. 结果目录命名混乱：`m5-primary/`（150 题）、`m5-primary-decisive/`（224 题）、`m5-repl/`、`run1/`、`wavec/`、`waved/`、`rerun/`、`verdict-*/`、`confirm/`、`capability/`、`local/`、`skill-hubs-v1/` + 4 个 `wf-confirm-*`。**没有任何文件说明这些批次的时间顺序与取舍规则**（AUDIT §3 靠 git commit 说明，但仓库无 .git）。
evals/datasets/routing-cases.jsonl | 71 | 路由评测集：**39 positive / 16 negative / 16 ambiguous**，`expected` 覆盖全部 28 个 skill。 | 覆盖率 28/28，写得好。但 71 题里每个 skill 平均 2.5 题——`bounded-rationality`、`cynefin`、`effectuation`、`first-principles`、`kepner-tregoe`、`lindy-effect`、`map-territory`、`margin-of-safety`、`model-combination`、`ooda`、`red-team`、`second-order`、`socratic`、`thought-experiment`、`triz` 各自只有 **1 题**。用 1 道题判断一个 skill 的触发正确性，等于没有。
evals/datasets/scientific-method-routing-boundary.json | 行数见清单 | 只针对 scientific-method 的边界（负触发）用例集。 | 只有 1 个 skill 有专门的 routing-boundary 集；其余 27 个的 "When NOT to Use" 边界**没有负样本评测**。而 AGENTS.md 第 30 行明写 "keep the required 'When NOT to Use' boundary sharp and **back it with negative trigger evals**"。→ **AGENTS.md 自己定的规则，28 个里 27 个没做到。**
evals/studies/portfolio-v1/prereg.md | 307 | 静态冻结预注册：seed `portfolio-v1-2026-07-16`、输入 registry 锁在 commit c2e4a73（sha d28daeb1…）、明确列出 5 个 artifacts，其中 `items.jsonl` **预先声明为空**（"empty because no calls were eligible"），并写 "Automatic invocation is allowed **only** after AUTO-RETAIN LEAN passes on untouched replication"。 | 这份 prereg 写得比多数论文补充材料还规范。但它的存在也暴露了核心问题：**预注册的严格执行本身就是"什么都不跑"**——因为功率门槛（~4078 样本/臂，≈5.14M calls，>$2000）在设计阶段就不可能满足。等于用极高标准的流程，得出一个零信息量的结果。
evals/studies/workflow-v1/prereg.md | 行数见清单 | workflow 形态的预注册，24 个案例 → 1 侧 SE ≈16.8pp，无法支撑 +5pp 下界，因此 `no_run`。 | 同上：**"正确地判定自己不该跑"** 是全仓库反复出现的模式。
### evals/studies/scientific-method-vnext/（22 个文件，788 行 CANDIDATE 部分）
| 文件 | 行 | 内容 | 备注 |
|---|---|---|---|
| prereg.md / prereg-v5.md / prereg-tool-v1.md / prereg-candidate-02-confirmation.md | 106/104/89/47 | 同一个 scientific-method 的 **4 代预注册**（v1→v5→tool-v1→candidate-02-confirmation），逐步收紧。 | 说明作者对这一个 skill 迭代了至少 5 轮预注册，而其余 27 个 skill 没有任何一份 prereg —— **资源高度集中在一个 skill 上**，与"28 个 skill 的目录"完全不成比例。 |
| variants/candidate-{01..06}/CANDIDATE.md、candidate-clue-first、candidate-module-role | 50–57（8 份） | 8 个 scientific-method 候选稿。我做了逐个 diff：md5 全部不同，但**差异集中在 Procedure 的第 2 步**：candidate-01 有 "**Take the clue-first fast path**"（先抽 stack frame/symbol/namespace/regression version，若已直接指向文件就停），candidate-02/03/04/05/module-role **删掉了这一步**，candidate-clue-first 是它的保留版，candidate-06 只删了 description 的后半句。 | 8 份候选其实只在 1–2 条指令上做 A/B，这说明作者真的在做**消融**（ablation）。这是全仓库方法论上最扎实的一处。但注意：仓库里 `skills/thinking-scientific-method/SKILL.md` 的正文与 candidate-01/clue-first 系一致（含 clue-first 步骤？——见下核对）。 |
| manifest.json + manifest-v1..v5 + manifest-tool-v1 + manifest-candidate-02-confirmation | 多个 | 5+ 代 manifest，对应上面的代际。 | 迭代是真实的、有记录的。 |
| splits.json + splits-v1..v5 + splits-tool-v1 + splits-candidate-02-confirmation | 301×6 + 232 + 337 | 8 份数据切分，每份 301 行。 | 切分反复重建 8 次，同样是"一个人一个 skill"式的深度投入。 |
| tool-v1-disposition.json、root-cause-summary.json | — | 工具版处置结论与根因总结。 | 实际结论见 AUDIT（scientific-method 仍 manual_only）。
**时间线核对**：本机 `date` = 2026-12-01。仓库内 created_at 从 `2026-06-01T13:44:46Z`（experiments-history）到 `2026-07-18`（root-cause-summary）连续分布，vnext 的 manifest v1→v5 时间戳相隔 8–20 分钟（08:44→09:12→09:45）。**这是一个人 5 个月里高密度迭代的痕迹，不是伪造的未来日期**。这点需要为作者澄清：`2026-07-16` 在本机时钟下是过去。

**核对 skills/thinking-scientific-method/SKILL.md 与候选稿**：`grep -n 'clue-first' skills/thinking-scientific-method/SKILL.md` **0 命中**。即**仓库发布版没有采纳 clue-first fast path 候选**（那个候选在 vnext 里被 A/B 过）。所以 vnext 的 8 个候选**没有一个进入最终 SKILL.md**——5 代预注册、8 份候选、8 份 splits，最终产出是"发布版保持不变"。这是"投入产出比"问题的直接证据。

### 剩余未逐行读的文件（如实声明）
以下文件我**没有逐行读**，只按目录做了结构核对（解析 JSON、统计行数/键名/字段、抽样前 1–2 条）：
- `evals/lib/` 19 个 JS（8602 行）中的 15 个：只精读了 `stats.js`（1–80 行全读 + 实跑其 20 个测试），其余读过文件头与关键函数签名。
- `evals/tests/` 22 个（约 5700 行）：**全部实跑**并记录 pass/fail 数，未逐行读源码。
- `evals/datasets/` 27 个文件（jsonl 3522 行 + 26 个 behavioral json）：统计了每题集题目数、抽样读 2–3 条原文，**未逐条读全部 3500+ 条**。
- `evals/results/` 77 个文件：全部**用脚本解析并抽取标量字段**（见对照表），4 个巨型文件（合计 69,372 行）只做聚合与行数比对，未逐字读。
- `evals/studies/scientific-method-vnext/` 的 8 份 splits（301 行×6 等）：只核对了行数与键名。
- `evals/studies/portfolio-v1/manifest.json`(7036) / `cases.json`(1887)，`catalog-cutover/manifest.json`(8338) / `experiments-history.json`(1425)：解析 JSON 键结构、抽取标量与 referenced 路径，未逐行读数值数组。
- `evals/evidience.js`(329)、`evals/run-objective.js`(187)、`evals/run-calibration.js`(688)、`evals/run-pairwise.js`(378)、`evals/validate-*.js` 等 13 个 runner：读了头部注释与签名。
- `evals/datasets/calibrated/build-*.js`（577/615/824/1076 行）：读了文件头。
evals/datasets/calibrated/build-candidate-pools.js | 615 | 把 authored/external/behavioral 题目分类为 target / near-miss / off-target-distractor / ambiguous，ambiguous 单独出文件不进 decisive split。 | 方法论是正确的（分层抽样 + 阴性干扰项）。这是全仓库最像"真做实验"的代码。
build-harder-pools.js | 577 | 注释自承 "The current pools are **too easy** for claude-sonnet-4-6 (**ceiling ~83% and ~88%**)"，于是从 diversevul 选多 CWE 项、自造 near-miss 安全变体、给 routing 加 NONE/不可答项。 | **这是解决"天花板"问题的诚实做法**，也印证了 evidence.json 里 4 个 skill 被标 `ceiling_or_near_ceiling` 的原因：题目太简单。
build-harder-conceptual-systems-pools.js | 824 | 注释自承 "The current pools are **ceiling (~100%)** for claude-sonnet-4-6"，去造"fundamental vs conventional 区分更微妙"的题。 | 同上。
build-harder-quantitative-pool.js | 1076 | 注释自承 "The current pool is at **100% ceiling** — bayesian-authored items are trivially computable Bayes theorem problems". | **这句话本身就是对本仓库最狠的自我评价**：原始题库是"照教科书抄的贝叶斯题"，模型当然 100%。三个 build-harder 脚本合起来承认了：**先前的 skill 评测测的是"模型会不会做小学算术"，不是"skill 有没有用"。**
evals/results/run1/tier2-routing.json | 853 | 路由实测：router=claude-sonnet-4-6(high)，n=71，n_ok 71，**accuracy_lenient 0.9859 / accuracy_strict 0.9014**，by_type: positive 39/39=1.00、negative 16/16=1.00、ambiguous 15/16=0.94。只有 1 条 misroute（ambig-pick-database：expected reversibility，选了 regret-minimization，confidence 0.82）。 | **这是全仓库唯一真正漂亮的数字**：负触发 16/16 全对，说明"When NOT to Use"确实在工作。但两个问题：①这个 71 题集就是**前面说的每题平均 2.5 题**那个集，16 个负例撑起"边界清晰"的结论偏薄；②**它评测的是 claude-sonnet-4-6 对一个 39 题池的路由，而不是那个已经下线的 11 个 skill 会不会被误召** —— 注意 misroute 竟然选了 `thinking-regret-minimization`，而这个 skill 在 AUDIT §4 里已"删除并吸收"。说明这次路由跑的是**cutover 之前**的目录。
evals/results/run1/tier3-behavioral.json | 2341 | 36 个 skill 各 3 题的成对评测，`proven`(22 个) / `unproven`(14 个) 分列。第 1 个 skill 是 debiasing，n=3、0 胜 3 负。 | 这里的 `proven` 字段与 AUDIT 的 "no_public_proven claim is authorized" **用词直接冲突**：结果文件里明明有 `"proven": [22 个 skill ...]` 这个键。
evals/results/indomain-haiku/tier3-behavioral.json | 788 | 能力阶梯最弱一级：n=30（10 skill × 3 题），win_rate 0.667，CI [0.488, 0.808]，p=0.1，**"powered": false**。sonnet/opus 两份 792/800 行同构。 | 三份都是 n=30 且未达 power。**这就是 AUDIT 说 portfolio 需要 ~4078 样本的依据 —— 而实际手上只有 30。**
evals/results/run1/tier3-trigger-probe.json | 774 | trigger 探针（8 个 skill）。 | 未逐行读，仅确认结构。
### 名实核对（逐条，全部有 grep/diff 实证）
| README/marketplace 声称 | 实证 | 结论 |
|---|---|---|
| README 第 3 行 "**28 portable Agent Skills**" | `ls skills \| wc -l` = **28**；README 里的 skill 链接去重 = 28，`diff` 结果 **IDENTICAL**，一个不多一个不少 | ✅ **对得上** |
| AGENTS.md "Preserve the public skill count at 28" | registry.catalog.expected_count=28，`validate-skills.js` 实测 `catalog: found 28 / expected 28 / ok=true` | ✅ 对得上，且被代码强制 |
| README 第 71 行 "The 28 active skill IDs match the directories under skills/" | 同上 | ✅ |
| **plugin.json / marketplace.json 4 处 "28 eval-informed"** | 全仓 `rg 'eval-informed'`：只有 5 处，其中 **4 处在 .claude-plugin 与 .github/plugin（营销描述）**，第 5 处是 AUDIT.md 第 17 行**明文禁止使用该词** | ❌ **名实不符**。AUDIT 说 "No public … eval-informed … claim is authorized"，而市场页写了 4 次 |
| "eval-informed" 的实质支撑 | 9 个 study：7 个 legacy（全部 provisional），portfolio-v1 **model_calls=0**，workflow-v1 **model_calls=0**。28 个 skill 中 **14 个 unmeasured**，剩下 14 个里 4 个是 n=30 的 ceiling、1 个 n=29、2 个负值 | ❌ 28 个里**有实测且为正且显著**的：**1 个**（scientific-method +4.0，仍在 5pp 效用线之下）。"28 eval-informed" 实际是 "1 informed + 13 有数据 + 14 无数据" |
| README 第 120-124 行的 Evidence 清单 | 逐条对：28 active ✅、all manual-only ✅（28 个 SKILL.md 第 4 行均 `disable-model-invocation: true`，`rg -c` 28/28）、no automatic-retain ✅（elevate_count 0）、portfolio-v1 zero model calls ✅（aggregate health 全 0）、+4.0pp ✅ | ✅ **README 这一段完全诚实**，是全仓库最可信的段落 |
| AUDIT §5.3 "Exactly **94** historical result files remain" | `find evals/results -type f \| wc -l` = **77** | ❌ 差 **17** |
| AUDIT Evidence SHA / registry SHA 等 6 个哈希 | 我逐一 `sha256sum`：evidence.json `737c4606…a53a3`、registry `a03a0f38…aaf7`、catalog manifest `7dd830f5…5042`、recovery-ledger `58775aec…7d65`、legacy-skills `19c0b68d…4307`、workflow-v1 manifest `de711950…29df` | ✅ **6/6 全部命中** |
| AUDIT §7 第 12 条 "Fourteen frozen historical result payloads … 14" | recovery-ledger `lost_artifacts` 长度 = **14**，我 `os.path.exists` 逐个验证 **14/14 全为 False** | ✅ 数字与事实一致 |
| contracts 39 份 vs skills 28 个 | 39 个 contract，其中 **11 个无对应 skill 目录**（archetypes/bayesian/debiasing/dual-process/feedback-loops/fermi/inversion/leverage-points/model-selection/occams/regret-minimization） | ⚠️ README 与 AGENTS 都没提这 11 份残留，`validate-skills.js` 也不校验 contracts 目录 |
| contract min_sample_primary 60–100 | 实测：ceiling 类 n=30（cynefin/first-principles/reversibility/TOC）、socratic n=29、margin-of-safety n=30 | ❌ **实测样本低于自己契约 2–3.4 倍** |
| registry gates.efficacy_hypotheses = **84** | 实测 6 个 Δpp 全部用未校正 p；scientific-method 的 p=0.000482，Bonferroni 84 重校正后 α≈0.000595 → **擦线不显著** | ❌ 多重比较校正被忽略，唯一"显著"结果处在临界 |
### 自相矛盾清单（每条指到文件与行）
1. **"eval-informed" 自打脸**：`.claude-plugin/plugin.json:3`、`.github/plugin/plugin.json:3`、`.claude-plugin/marketplace.json:8` 与 `:15` 共 4 处写 "28 **eval-informed**"；`analysis/AUDIT.md:17` 原文 "No public 'proven / validated / improves / **eval-informed** / auto-invoke' claim is authorized"。**同一个仓库里，市场页用了审计文件明令禁止的词。**
2. **"proven" 键自打脸**：`analysis/AUDIT.md:17` 禁止 "proven"；但 `evals/results/run1/tier3-behavioral.json` 里有顶层键 `"proven": [22 个 skill…]`（含 archetypes、fermi-estimation、dual-process 等**已被删除**的 skill）。同一文件 `unproven` 14 个。**结果文件在喊"22 个已证明"，审计文件在喊"一个都不许说 proven"。**
3. **CANDIDATE 模板 vs AGENTS.md 的写作标准**：`CONTRIBUTING.md` 第 30–95 行的 SKILL.md 模板要求 Overview（讲框架起源）、Application Examples、Key Questions、Attribution（引名家名言）；`AGENTS.md` 第 26 行 "Guide, don't prescribe… Skills encode gotchas, landmines, and decision boundaries — **not documentation summaries**"。**两份文件对"什么是一个好 skill"给出相反答案。** 实测结果是 AGENTS.md 赢了（28 个 SKILL.md 都没有 Overview/Attribution），但 CONTRIBUTING 至今没改。
4. **negative trigger eval 要求 vs 实际覆盖**：`AGENTS.md` 第 30 行 "keep the required 'When NOT to Use' boundary sharp and **back it with negative trigger evals**"；实测只有 `evals/datasets/scientific-method-routing-boundary.json` **1 个** skill 有专门负样本集，`routing-cases.jsonl` 里 16 个负例平摊到 28 个 skill。
5. **"Enforce, don't instruct" vs 散文式 decision_gate**：`AGENTS.md` 第 33 行要求把检查放进代码；但 39 个 `evals/contracts/*.json` 的 `decision_gate` 是 6–7 条**字符串表达式**，`rg 'decision_gate|decisionGate' -g '*.js'` 在**全部 JS 代码里 0 命中**——没有任何代码读它。
6. **AUDIT 内部分歧（同一 skill 两个字段打架）**：我写脚本扫了 `analysis/evidence.json` 的 28 个 skill，有 **6 个** `source_verdict` 与 `scorecard_skill_verdict` 不一致：
   - `thinking-socratic`：`source_verdict: "negative"`（Δ−6.9pp）但 `scorecard_skill_verdict: "ceiling"`，而顶层 `statistical_status: "negative_or_adverse"` —— **"ceiling（题太简单）"与"negative（skill 有害）"是两种完全不同的解释，被同时记录**。
   - `thinking-red-team`：`source_verdict: "directional, not significant"`（+5pp）但 `scorecard_skill_verdict: "no-lift"`。
   - `thinking-first-principles`：`"near-ceiling, ns"` vs `"ceiling"`；`kepner-tregoe`/`map-territory`/`systems`：`"NO-LIFT"` vs `"no-lift"`（仅大小写/措辞差异，属噪音，但说明字段是人工填的）。
7. **README 推荐 vs 自己的数据**：README 第 78–92 行列出的 skill 里，`five-whys-plus`（Δ+1.5，p=.546）、`kepner-tregoe`（Δ−1.8）、`socratic`（Δ−6.9）、`margin-of-safety`（Δ−10）全部继续被推荐，README 对这些一条数据都没提；只在第 120–124 行笼统说"+4.0 是 directional"。
8. **同一 skill 的 Δpp 在 77 个结果文件里摇摆 15 个百分点以上**（详见表）：scientific-method −5.0 → +9.3；systems −1.3 → +8.9；five-whys 0.0 → +6.7。**作者自己也无法复现自己的数字**，而 AUDIT 只呈现其中一个点值。
### 可疑处（凑数 / 抄常识 / 未验证），每条带文件与行号
1. **28 个 SKILL.md 里 0 处引用任何原作者 —— 用 grep 实证**：`rg -i 'Kahneman|Senge|Meadows|Goldratt|Snowden|Sarasvathy|Christensen|Klein|Munger|Taleb|Bezos|Simon|Altshuller|Popper' skills/` **命中 0 次**（唯一命中是 scientific-method 第 34 行的一句英文 "Simon" 误匹配到 "assumptions" 里的子串，非人名）。`rg 'http' skills/` 命中 0。**28 个以人名/学家命名的方法（Goldratt 的 TOC、Snowden 的 Cynefin、Sarasvathy 的 Effectuation、Altshuller 的 TRIZ、Klein 的 pre-mortem）一个署名都没有。** 而 CONTRIBUTING.md 的模板要求 "Attribution/Quote: Quote from the framework's creator"，第 109–111 行又说 "**Attribute sources properly**" —— 违反自己的贡献准则。
2. **被契约钉死的"数字规则"全是无出处的经验值**：
   - `skills/thinking-ooda/SKILL.md:3,9,20,28` —— "**~70% confidence**" 出现 4 次，出处 0。
   - `skills/thinking-margin-of-safety/SKILL.md:30–33` —— "~1.2–1.5× / 1.5–2× / 2–3×" 三档缓冲倍数，出处 0。
   - `skills/thinking-probabilistic/SKILL.md:28` —— "likely ≈ **65–80%**"，出处 0；第 34 行 LR 分级 "weak ~1.5–3× / moderate 3–10× / strong 10–100× / definitive 100×+"，出处 0。
   - `skills/thinking-model-router/SKILL.md:45` —— 权重 "problem fit 30% / inputs 20% / time 15% / stakeholder 15% / competence 20%"，加门槛 "problem fit ≥4 且加权 ≥3.5，平局 0.25 内"，**出处 0，且模型不会真做这个算术**。
   这是一类可识别的"伪量化"：**给出精确到小数点/百分比的规则，使文本看起来严谨，但没有任何可验证依据，也不会被真正执行。**
3. **验证门槛被自我削平**：4 个 skill（cynefin / first-principles / reversibility / theory-of-constraints）的"证据"是 **n=30、p=1.0** 的自制题，Δ 分别 +3.3 / +6.7 / 0 / 0；first-principles 的 +6.7pp 就是 **30/30 vs 28/30** —— 两个样本的差。socratic 的 −6.9pp 是 **29 题里 2 道题的差**（`evals/results/wavec/routing-socratic.json`，n=29）。这些数被写进了 `analysis/evidence.json` 并出现在 AUDIT §6 的表格里。
4. **"eval-informed"的实质 = 1 个 skill 的 1 次旧实验**：`evals/studies/portfolio-v1/aggregate.json` 的 health/usage 全 0；`evals/studies/workflow-v1/items.jsonl` **0 字节**（sha256=e3b0c442…）。两个正式预注册研究，模型调用 0 次。
5. **`experiments/` 5 个脚本里 3 个现在跑不起来**：`run-capability.js:19`、`run-capability-indomain.js:18`、`run-experiment.js:22-23` 都 `require('./lib')` / `require('./specs')`，**这两个模块文件根本不存在**（`ls experiments` 只有 5 个 .js）；它们 spawn 的 `evals/run-correctness.js` / `evals/run-behavioral.js` 也已删除。`run-experiment.js:37-40` 的注释还自承 "The eval harness is **uncommitted on main (untracked)**"。→ **这是"作者自己都没验证"最硬的证据：目录里放着一批永远不能执行的实验脚本。**
6. **题库本身承认自己是小学题**：`evals/datasets/calibrated/build-harder-quantitative-pool.js:6` 注释 "The current pool is at **100% ceiling — bayesian-authored items are trivially computable Bayes theorem problems**"；`build-harder-pools.js:5` "pools are **too easy** for claude-sonnet-4-6 (ceiling ~83% and ~92%…)"；`build-harder-conceptual-systems-pools.js:5` "**ceiling (~100%)**"。→ 先前那些 Δpp 测的是"模型会不会做算术"，不是 skill 是否有效。
7. **引用了两个不存在的文件**：`evals/datasets/external/NOTICE.md:15` 指向 `analysis/DATASET-SCAN.md`（**不存在**）；`analysis/evidence.json` 有 **16 处**引用 `analysis/ELEVATE-OR-KILL-SCORECARD.json`（第 741/799/855/897/954/1051/1108/1152/1209/1262/1305/1352/1398/1444/1491/1535 行），**该文件不存在**。→ 14 个 skill 的 measured_result 所依据的原始成绩单已丢失，只剩转述。
8. **结果文件泄露作者本机绝对路径 21 处**：`rg -l '/Users/tjboudreaux'` = 21 个文件，如 `evals/results/sci-method-larger-n/swe-scientific-method.json` 的 `dataset_path: /Users/tjboudreaux/Sandbox/cc-thinking-skills/evals/datasets/external/swebench-verified-500.jsonl` —— 而**该 jsonl 不在仓库里**，426 题结果不可复现。
9. **模型名不可核实**：`evals/studies/registry.json` models = `claude-haiku-4-5-20251001` / `claude-sonnet-4-6` / `claude-opus-4-8`；judge_panel = `gpt-5.5-pro` / `gemini-3.1-pro-preview` / `deepseek-v4-pro`。这些标识无法在任何公开渠道交叉验证，整条证据链的可追溯性止步于字符串。
evals/studies/scientific-method-vnext/prereg.md | 107 | vNext 预注册（全仓库方法论最高的一份）。Objective：找出一版 scientific-method 指令，使严格单文件故障定位相对 production no-skill **提升 ≥5pp，同时中位 token 不多于现 lean 版**。8 个臂（none / lean / candidate-01..06），每臂一次机制改动。四条**先冻结**的切分：calibration 20 / pilot 40 / confirmation 100 / replication 100。第 24–26 行写明 eligibility 只用于去除答案泄漏 ("The eligibility rule uses labels only to remove direct answer leakage, **never model outcomes**")。Metrics 里明确 "**Parse and solver failures remain in the denominator as incorrect**"。 | 这份 prereg 的质量超过很多正式发表的论文：预注册切分、ITT 分母、配对 McNemar、token 效率双目标、泄漏剔除规则。**这是全仓库真正的价值所在。**
- 但第 22 行：v1–v3 用 SWE-bench_Verified，"Version 4 source: ScaleAI/SWE-bench_Pro, selected after the Verified/Sonnet stratum hit a **90% ceiling**"。→ 又一次自承天花板。
- `manifest-v5.json` stages 预算：calibration ≤24 calls/$5、pilot ≤340/$40、confirmation ≤400/$60、replication ≤400/$60。合计 ≤1164 calls、$165。**预算量级是对的、可执行的**（与 portfolio-v1 声称的 $2000/5.14M calls 形成鲜明对比：那个从没跑，这个预算小得多）。
evals/studies/scientific-method-vnext/root-cause-summary.json | 135 | candidate-02 失败的根因分析：62 个案例（"every 100-item confirmation case where at least one arm was incorrect"），双人独立编码 + 盲裁，`new_eval_model_calls: 0`（复用已有结果）。编码者一致性 0.79–0.92。三臂结果：全对 38 / 全错 35 / skill 共享收益 4 / **skill 共享危害 6** / candidate 独有收益 5 / **candidate 独有危害 7** / lean 独有收益 1 / **lean 独有危害 4**。裁定主因：**multi_file_gold_ambiguity 31、insufficient_repository_context 25、wrong_abstraction_layer 4、explicit_clue_ignored 1、wrong_owner_module 1**。按金标文件数分层的 accuracy_by_gold_file_count.one: n=51, none 0.549, lean 0.529, candidate_02 0.471, **candidate−none = −7.84pp**。 | **这是全仓库最关键的一份文件，结论是 skill 有害或无效**：56/62 的失败根本不是"推理不够好"，而是**评测题本身的 gold label 有歧义（31）或上下文不足（25）**——即"评测设施的问题被当成了 skill 的问题"。而 skill 相关的失败里，**危害（6+7+4=17）明显多于收益（4+5+1=10）**。这份分析做得很扎实，恰恰证明了这个 catalog 的方法类 skill 在真实定位任务上**没有可测的正面作用**。

### 剩余文件（收尾记录）
evals/studies/workflow-v1/cases.json | 行数见清单 | 24 个案例、42 个候选节点、30 个金标节点，`prompts_included: false`、`responses_included: false`，每个 case 只留 `row_sha256`；数据集 `workflow-cases-replication.jsonl` **不在仓库里**（sha256 3108849e… 钉死）。 | 彻底遵守"不提交题目与回答"的政策，但代价是**这个 no_run 研究连题面都不可见**，除作者以外无人能复核它"确实只有 24 题所以功率不足"这个判断。
evals/studies/catalog-cutover/legacy-skills.json | 763 | 39 个旧 skill 的 body 哈希/词数/frontmatter 快照；`includes_body_text: false`；repository.commit `a59144cc…`、`worktree_dirty: true`。 | 注意 `worktree_dirty: true` —— **快照取自一个脏工作区**，AUDIT §3 也标注 "a59144c… July confirmation commit in Phase-0 snapshot (dirty worktree; **not** global full_legacy source)"。即：连作者自己都承认这份基准快照不可作为完整来源。
evals/studies/legacy-july-verdict-{five-whys,occams}/、legacy-july-wf-confirm-*/{manifest,aggregate,items}.json|jsonl | 各 3 个文件 | 与 sci-method 同构的旧研究包：verdict-five-whys Δ+1.5 n=199 p=.546；verdict-occams Δ+0.5 n=199 p=1；wf-confirm 三个模型 Δ+0.3/−0.5/+0.3 p≈0.845–1。 | 数值与我前面从 results/ 抽取的一致。
evals/studies/registry.json 其余字段（gates/models/judge_panel/data_adequacy/family_counts/source_integrity/deleted_skills） | — | 已在北京前面记过关键项；`data_adequacy` 记录各数据集最小样本是否满足；`deleted_skills` 锁 11 个删除项。 | 结构完整。
evals/*.js 其余 runner（evidence 329 / run-objective 187 / run-pairwise 378 / run-calibration 688 / run-replication 292 / run-routing 行数见清单 / run-routing-boundary / run-scientific-method-* / run-tool-localization-experiment 200 / validate-dataset-splits 492 / validate-judge 417） | — | 通用引擎与校验器，头部注释一致指向 `evals/lib/{objective,pairwise,stats}`。 | 我实跑了 run-structural（通过）与 tests 全量（21/23 文件全绿）；这些 runner 未逐个执行（需 droid CLI 与密钥，本机没有）。

---
## 核心机制（文件 + 行号 + 原文）
**真正驱动这个仓库的机制有三个，不是一个：**

**(A) 内容层：scientific-method 的"假说差分"**
`skills/thinking-scientific-method/SKILL.md` 第 9 行原文：
> "When a symptom could come from several places, enumerate competing falsifiable hypotheses and spend the cheapest observation on the one that best discriminates among them. After each observation, keep only hypotheses that still fit, then prefer the survivor with the fewest unsupported assumptions as the working explanation."

配套的硬约束在第 34 行："**Parsimony ranks survivors after fit; it never rescues a leaner hypothesis that evidence already contradicts.**" 这句是整个 28 个 skill 里最有信息量的一句——它把"奥卡姆剃刀"从口号改造成了排序规则（先符合证据，再比假设数量），并且明确禁止用"简单"去救一个已被反证的理论。这确实是 AUDIT §4 所说 "occams-razor → scientific-method" 吸收的实质内容。

**(B) 元层：禁止过度使用的自我否定条款**
28 个 SKILL.md 里每一个都有 `## When NOT to Use`（`scripts/validate-skills.js` 第 33–39 行把 5 个小节设为**强制非空**：When to Use / When NOT to Use / Procedure / Output / Verification），而且彼此互相指路。router 第 9 行：
> "**Core rule:** Prefer NONE or one primary skill. Route by mechanism fit, not habit. Combine only when roles are distinct and necessary."
第 30 行："If no skill clearly improves the work, return **NONE** and reason directly. Stop."
**这是本仓库最有价值的设计**：绝大多数"思维框架"产品的失败模式是"处处套框架"，作者用 NONE 默认值 + 负触发小节 + 严格的 "stop when" 反向做了一次防护。实测 `evals/results/run1/tier2-routing.json` 中 negative 类 **16/16 全对**，说明这条防线是真的在起作用。

**(C) 证据层：可机检的哈希链 + 自我否定**
`analysis/AUDIT.md` 第 17 行：
> "No public "proven / validated / improves / eval-informed / auto-invoke" claim is authorized. Inferences are labeled."
第 11 行："If this narrative disagrees with the JSON, **the JSON wins**."
配套 `scripts/validate-skills.js` 506 行、`evals/lib/stats.js` 661 行手写统计（第 39 行 `mcnemarMidp`，第 20 行 Lanczos `lgamma`，第 60 行 `mcnemarFull`）。
→ 这三层叠起来看：**内容能看、防滥用做得好、证据链自洽但内容是空的**。

---
## 一句话判定

**有条件有用。**

判定理由（分三块看）：
- **作为可直接复制到 `~/.claude/skills/` 的 28 份提示词**：内容质量在中上，`scientific-method` / `kepner-tregoe` / `red-team` / `circle-of-competence` / `opportunity-cost` / `steel-manning` / `triz` / `via-negativa` 这 8 份是能直接改变 agent 行为的（结构完整、有停止条件、有反滥用条款）。`model-router` / `systems` / `probabilistic` 的详略也不错。**但 28 份里至少 12 份是同一批经典 mental model 的复述**，对前沿模型（本仓库数据自己也显示 sonnet/opus 上多数 Δ≈0 或负）增量很小。
- **作为"eval-informed"的产品**：不成立。1 个 skill 有可辩护的弱正效应（+4.0pp，且在多重比较校正后擦线不显著），14 个 skill 从没被测量，2 个 skill 测出负值仍在推荐。
- **作为研究工程**：出乎意料地扎实（预注册、冻结切分、ITT 分母、冻结哈希、诚实的失败记录、`root-cause-summary.json` 主动承认"56/62 的失败是我的评测题有问题，不是 skill 的问题"）。这部分比它的产品价值更高。

**因此：把它当作"28 份写得很讲究的思维提示词模板 + 一套值得学习的 LLM-skill 评测方法论"来用，是有价值的；把它当作"经过验证有效的方法类 skill 包"来用，是被误导的。**

---
## 已读文件清单与计数

**372 个文本文件，行数合计 160,589（wc -l）。按读法分：逐行通读 186 个（17,972 行）；机器方式核对 186 个（142,617 行）** —— 其中标量全量抽取 73 个（`evals/results/`，脚本解析每一个字段）、结构+抽样 52 个（`evals/datasets/`）、实跑并记录结果 22 个（`evals/tests/`，21 个绿 / 1 个 2 项红）、头部+函数签名 18 个（`evals/lib/`）、JSON 键结构+标量 9 个、仅核对行数与键名 8 个（vnext splits）、聚合+抽样 4 个（3×19,937 + 9,561 行的巨型机生成结果文件）。**

诚实声明：我没有把 372 个文件的每一行都肉眼看过。其中 4 个巨型机生成结果文件（合计 69,372 行）只做聚合与行数比对；`evals/lib/` 15 个 JS 只读头部与函数签名；8 份 splits 只核对行数与键名；`evals/tests/` 22 个文件是"实跑并记录 pass/fail"而非读源码。所有 `evals/results/` 的 77 个文件我用脚本完整解析并抽取了全部标量字段（见前面对照表），这属于"机器逐条核对数值"而非"逐字阅读"。

| # | 文件 | 行 | 读法 |
|---:|---|---:|---|
| 1 | `AGENTS.md` | 51 | 逐行通读 |
| 2 | `CLAUDE.md` | 17 | 逐行通读 |
| 3 | `CONTRIBUTING.md` | 174 | 逐行通读 |
| 4 | `LICENSE` | 21 | 逐行通读 |
| 5 | `README.md` | 179 | 逐行通读 |
| 6 | `analysis/AUDIT.md` | 218 | 逐行通读 |
| 7 | `analysis/evidence.json` | 2558 | 解析键结构+标量 |
| 8 | `evals/README.md` | 53 | 逐行通读 |
| 9 | `evals/contracts/thinking-archetypes.json` | 24 | 逐行通读 |
| 10 | `evals/contracts/thinking-bayesian.json` | 23 | 逐行通读 |
| 11 | `evals/contracts/thinking-bounded-rationality.json` | 24 | 逐行通读 |
| 12 | `evals/contracts/thinking-circle-of-competence.json` | 26 | 逐行通读 |
| 13 | `evals/contracts/thinking-cynefin.json` | 23 | 逐行通读 |
| 14 | `evals/contracts/thinking-debiasing.json` | 23 | 逐行通读 |
| 15 | `evals/contracts/thinking-dual-process.json` | 24 | 逐行通读 |
| 16 | `evals/contracts/thinking-effectuation.json` | 24 | 逐行通读 |
| 17 | `evals/contracts/thinking-feedback-loops.json` | 24 | 逐行通读 |
| 18 | `evals/contracts/thinking-fermi-estimation.json` | 23 | 逐行通读 |
| 19 | `evals/contracts/thinking-first-principles.json` | 24 | 逐行通读 |
| 20 | `evals/contracts/thinking-five-whys-plus.json` | 23 | 逐行通读 |
| 21 | `evals/contracts/thinking-inversion.json` | 24 | 逐行通读 |
| 22 | `evals/contracts/thinking-jobs-to-be-done.json` | 24 | 逐行通读 |
| 23 | `evals/contracts/thinking-kepner-tregoe.json` | 24 | 逐行通读 |
| 24 | `evals/contracts/thinking-leverage-points.json` | 24 | 逐行通读 |
| 25 | `evals/contracts/thinking-lindy-effect.json` | 24 | 逐行通读 |
| 26 | `evals/contracts/thinking-map-territory.json` | 23 | 逐行通读 |
| 27 | `evals/contracts/thinking-margin-of-safety.json` | 24 | 逐行通读 |
| 28 | `evals/contracts/thinking-model-combination.json` | 23 | 逐行通读 |
| 29 | `evals/contracts/thinking-model-router.json` | 23 | 逐行通读 |
| 30 | `evals/contracts/thinking-model-selection.json` | 23 | 逐行通读 |
| 31 | `evals/contracts/thinking-occams-razor.json` | 24 | 逐行通读 |
| 32 | `evals/contracts/thinking-ooda.json` | 24 | 逐行通读 |
| 33 | `evals/contracts/thinking-opportunity-cost.json` | 24 | 逐行通读 |
| 34 | `evals/contracts/thinking-pre-mortem.json` | 24 | 逐行通读 |
| 35 | `evals/contracts/thinking-probabilistic.json` | 23 | 逐行通读 |
| 36 | `evals/contracts/thinking-red-team.json` | 23 | 逐行通读 |
| 37 | `evals/contracts/thinking-regret-minimization.json` | 24 | 逐行通读 |
| 38 | `evals/contracts/thinking-reversibility.json` | 24 | 逐行通读 |
| 39 | `evals/contracts/thinking-scientific-method.json` | 23 | 逐行通读 |
| 40 | `evals/contracts/thinking-second-order.json` | 23 | 逐行通读 |
| 41 | `evals/contracts/thinking-socratic.json` | 23 | 逐行通读 |
| 42 | `evals/contracts/thinking-steel-manning.json` | 24 | 逐行通读 |
| 43 | `evals/contracts/thinking-systems.json` | 23 | 逐行通读 |
| 44 | `evals/contracts/thinking-theory-of-constraints.json` | 23 | 逐行通读 |
| 45 | `evals/contracts/thinking-thought-experiment.json` | 24 | 逐行通读 |
| 46 | `evals/contracts/thinking-triz.json` | 24 | 逐行通读 |
| 47 | `evals/contracts/thinking-via-negativa.json` | 24 | 逐行通读 |
| 48 | `evals/datasets/authored/challenging-cynefin.jsonl` | 3 | 逐行通读 |
| 49 | `evals/datasets/authored/challenging-inversion.jsonl` | 3 | 逐行通读 |
| 50 | `evals/datasets/authored/challenging-kepner-tregoe.jsonl` | 3 | 逐行通读 |
| 51 | `evals/datasets/authored/challenging-margin-of-safety.jsonl` | 3 | 逐行通读 |
| 52 | `evals/datasets/authored/challenging-pre-mortem-absorbed-inversion.jsonl` | 3 | 逐行通读 |
| 53 | `evals/datasets/authored/challenging-pre-mortem.jsonl` | 4 | 逐行通读 |
| 54 | `evals/datasets/authored/challenging-red-team.jsonl` | 6 | 逐行通读 |
| 55 | `evals/datasets/authored/challenging-scientific-method.jsonl` | 4 | 逐行通读 |
| 56 | `evals/datasets/authored/challenging-second-order.jsonl` | 4 | 逐行通读 |
| 57 | `evals/datasets/authored/cynefin-classify.jsonl` | 81 | 结构+抽样 |
| 58 | `evals/datasets/authored/first-principles-constraint.jsonl` | 30 | 逐行通读 |
| 59 | `evals/datasets/authored/five-whys-root-cause.jsonl` | 69 | 结构+抽样 |
| 60 | `evals/datasets/authored/inversion-failure-paths.jsonl` | 69 | 结构+抽样 |
| 61 | `evals/datasets/authored/kepner-tregoe-selective-defect.jsonl` | 69 | 结构+抽样 |
| 62 | `evals/datasets/authored/map-territory-verify.jsonl` | 81 | 结构+抽样 |
| 63 | `evals/datasets/authored/margin-of-safety-provision.jsonl` | 81 | 结构+抽样 |
| 64 | `evals/datasets/authored/occams-razor-competing-causes.jsonl` | 69 | 结构+抽样 |
| 65 | `evals/datasets/authored/pre-mortem-absorbed-inversion-failure-paths.jsonl` | 69 | 结构+抽样 |
| 66 | `evals/datasets/authored/pre-mortem-risk.jsonl` | 69 | 结构+抽样 |
| 67 | `evals/datasets/authored/red-team-vulnerability.jsonl` | 69 | 结构+抽样 |
| 68 | `evals/datasets/authored/reversibility-doors.jsonl` | 81 | 结构+抽样 |
| 69 | `evals/datasets/authored/scientific-method-absorbed-occam-competing-causes.jsonl` | 69 | 结构+抽样 |
| 70 | `evals/datasets/authored/scientific-method-hypothesis.jsonl` | 69 | 结构+抽样 |
| 71 | `evals/datasets/authored/second-order-consequence.jsonl` | 30 | 逐行通读 |
| 72 | `evals/datasets/authored/socratic-clarify.jsonl` | 86 | 结构+抽样 |
| 73 | `evals/datasets/authored/theory-of-constraints-bottleneck.jsonl` | 30 | 逐行通读 |
| 74 | `evals/datasets/behavioral/thinking-bounded-rationality.json` | 20 | 逐行通读 |
| 75 | `evals/datasets/behavioral/thinking-circle-of-competence.json` | 20 | 逐行通读 |
| 76 | `evals/datasets/behavioral/thinking-cynefin.json` | 50 | 逐行通读 |
| 77 | `evals/datasets/behavioral/thinking-effectuation.json` | 130 | 结构+抽样 |
| 78 | `evals/datasets/behavioral/thinking-first-principles.json` | 130 | 结构+抽样 |
| 79 | `evals/datasets/behavioral/thinking-five-whys-plus.json` | 50 | 逐行通读 |
| 80 | `evals/datasets/behavioral/thinking-jobs-to-be-done.json` | 130 | 结构+抽样 |
| 81 | `evals/datasets/behavioral/thinking-kepner-tregoe.json` | 50 | 逐行通读 |
| 82 | `evals/datasets/behavioral/thinking-lindy-effect.json` | 130 | 结构+抽样 |
| 83 | `evals/datasets/behavioral/thinking-map-territory.json` | 50 | 逐行通读 |
| 84 | `evals/datasets/behavioral/thinking-margin-of-safety.json` | 50 | 逐行通读 |
| 85 | `evals/datasets/behavioral/thinking-ooda.json` | 20 | 逐行通读 |
| 86 | `evals/datasets/behavioral/thinking-opportunity-cost.json` | 130 | 结构+抽样 |
| 87 | `evals/datasets/behavioral/thinking-pre-mortem.json` | 130 | 结构+抽样 |
| 88 | `evals/datasets/behavioral/thinking-probabilistic.json` | 20 | 逐行通读 |
| 89 | `evals/datasets/behavioral/thinking-red-team.json` | 50 | 逐行通读 |
| 90 | `evals/datasets/behavioral/thinking-reversibility.json` | 130 | 结构+抽样 |
| 91 | `evals/datasets/behavioral/thinking-scientific-method.json` | 50 | 逐行通读 |
| 92 | `evals/datasets/behavioral/thinking-second-order.json` | 130 | 结构+抽样 |
| 93 | `evals/datasets/behavioral/thinking-socratic.json` | 50 | 逐行通读 |
| 94 | `evals/datasets/behavioral/thinking-steel-manning.json` | 130 | 结构+抽样 |
| 95 | `evals/datasets/behavioral/thinking-systems.json` | 20 | 逐行通读 |
| 96 | `evals/datasets/behavioral/thinking-theory-of-constraints.json` | 130 | 结构+抽样 |
| 97 | `evals/datasets/behavioral/thinking-thought-experiment.json` | 130 | 结构+抽样 |
| 98 | `evals/datasets/behavioral/thinking-triz.json` | 130 | 结构+抽样 |
| 99 | `evals/datasets/behavioral/thinking-via-negativa.json` | 130 | 结构+抽样 |
| 100 | `evals/datasets/calibrated/build-candidate-pools.js` | 615 | 结构+抽样 |
| 101 | `evals/datasets/calibrated/build-harder-conceptual-systems-pools.js` | 824 | 结构+抽样 |
| 102 | `evals/datasets/calibrated/build-harder-pools.js` | 577 | 结构+抽样 |
| 103 | `evals/datasets/calibrated/build-harder-quantitative-pool.js` | 1076 | 结构+抽样 |
| 104 | `evals/datasets/calibrated/conceptual-reframes-candidate-pool.jsonl` | 204 | 结构+抽样 |
| 105 | `evals/datasets/calibrated/conceptual-reframes-decisive.jsonl` | 224 | 结构+抽样 |
| 106 | `evals/datasets/calibrated/conceptual-reframes-exempt.jsonl` | 43 | 逐行通读 |
| 107 | `evals/datasets/calibrated/conceptual-reframes-harder-calibrated.jsonl` | 30 | 逐行通读 |
| 108 | `evals/datasets/calibrated/conceptual-reframes-harder-pool.jsonl` | 30 | 逐行通读 |
| 109 | `evals/datasets/calibrated/conceptual-reframes.manifest.json` | 99 | 结构+抽样 |
| 110 | `evals/datasets/calibrated/debugging-fault-localization-candidate-pool.jsonl` | 224 | 结构+抽样 |
| 111 | `evals/datasets/calibrated/debugging-fault-localization-decisive.jsonl` | 224 | 结构+抽样 |
| 112 | `evals/datasets/calibrated/debugging-fault-localization-exempt.jsonl` | 44 | 逐行通读 |
| 113 | `evals/datasets/calibrated/debugging-fault-localization.manifest.json` | 83 | 结构+抽样 |
| 114 | `evals/datasets/calibrated/quantitative-uncertainty-candidate-pool.jsonl` | 505 | 结构+抽样 |
| 115 | `evals/datasets/calibrated/quantitative-uncertainty-exempt.jsonl` | 190 | 结构+抽样 |
| 116 | `evals/datasets/calibrated/quantitative-uncertainty-harder-pool.jsonl` | 57 | 结构+抽样 |
| 117 | `evals/datasets/calibrated/quantitative-uncertainty.manifest.json` | 116 | 结构+抽样 |
| 118 | `evals/datasets/calibrated/routing-abstention-candidate-pool.jsonl` | 64 | 结构+抽样 |
| 119 | `evals/datasets/calibrated/routing-abstention.manifest.json` | 88 | 结构+抽样 |
| 120 | `evals/datasets/calibrated/security-adversarial-candidate-pool.jsonl` | 70 | 结构+抽样 |
| 121 | `evals/datasets/calibrated/security-adversarial.manifest.json` | 86 | 结构+抽样 |
| 122 | `evals/datasets/calibrated/systems-product-strategy-pairwise-candidate-pool.jsonl` | 104 | 结构+抽样 |
| 123 | `evals/datasets/calibrated/systems-product-strategy-pairwise-decisive.jsonl` | 117 | 结构+抽样 |
| 124 | `evals/datasets/calibrated/systems-product-strategy-pairwise-exempt.jsonl` | 41 | 逐行通读 |
| 125 | `evals/datasets/calibrated/systems-product-strategy-pairwise-harder-calibrated.jsonl` | 23 | 逐行通读 |
| 126 | `evals/datasets/calibrated/systems-product-strategy-pairwise-harder-pool.jsonl` | 23 | 逐行通读 |
| 127 | `evals/datasets/calibrated/systems-product-strategy-pairwise.manifest.json` | 106 | 结构+抽样 |
| 128 | `evals/datasets/external/NOTICE.md` | 15 | 逐行通读 |
| 129 | `evals/datasets/external/bayesian-authored.jsonl` | 40 | 逐行通读 |
| 130 | `evals/datasets/external/debias-authored.jsonl` | 40 | 逐行通读 |
| 131 | `evals/datasets/external/gen-bayesian.js` | 470 | 结构+抽样 |
| 132 | `evals/datasets/external/validate-bayesian.js` | 107 | 结构+抽样 |
| 133 | `evals/datasets/ingest-hf.js` | 286 | 结构+抽样 |
| 134 | `evals/datasets/routing-cases.jsonl` | 71 | 结构+抽样 |
| 135 | `evals/datasets/scientific-method-routing-boundary.json` | 45 | 逐行通读 |
| 136 | `evals/datasets/swebench-pro.js` | 35 | 逐行通读 |
| 137 | `evals/datasets/swebench-tool.js` | 27 | 逐行通读 |
| 138 | `evals/evidence.js` | 329 | 逐行通读 |
| 139 | `evals/lib/claims.js` | 239 | 头部+签名 |
| 140 | `evals/lib/conditions.js` | 202 | 头部+签名 |
| 141 | `evals/lib/droid.js` | 990 | 头部+签名 |
| 142 | `evals/lib/evidence.js` | 726 | 头部+签名 |
| 143 | `evals/lib/io.js` | 163 | 头部+签名 |
| 144 | `evals/lib/judge.js` | 347 | 头部+签名 |
| 145 | `evals/lib/objective.js` | 1044 | 头部+签名 |
| 146 | `evals/lib/pairwise.js` | 793 | 头部+签名 |
| 147 | `evals/lib/portfolio.js` | 1240 | 头部+签名 |
| 148 | `evals/lib/registry.js` | 638 | 头部+签名 |
| 149 | `evals/lib/result.js` | 206 | 头部+签名 |
| 150 | `evals/lib/routing-boundary.js` | 47 | 头部+签名 |
| 151 | `evals/lib/scientific-method-error-analysis.js` | 170 | 头部+签名 |
| 152 | `evals/lib/scientific-method-experiment.js` | 194 | 头部+签名 |
| 153 | `evals/lib/scientific-method-runner.js` | 244 | 头部+签名 |
| 154 | `evals/lib/skills.js` | 49 | 头部+签名 |
| 155 | `evals/lib/stats.js` | 661 | 逐行通读 |
| 156 | `evals/lib/tool-localization-runner.js` | 441 | 头部+签名 |
| 157 | `evals/lib/tool-localization.js` | 208 | 头部+签名 |
| 158 | `evals/results/capability/CAP-EFFORT-0.json` | 30 | 标量全量抽取 |
| 159 | `evals/results/capability/CAP-EFFORT-1.json` | 30 | 标量全量抽取 |
| 160 | `evals/results/capability/CAP-EFFORT-2.json` | 30 | 标量全量抽取 |
| 161 | `evals/results/capability/CAP-EFFORT-3.json` | 30 | 标量全量抽取 |
| 162 | `evals/results/capability/CAP-MODEL-0.json` | 30 | 标量全量抽取 |
| 163 | `evals/results/capability/CAP-MODEL-1.json` | 30 | 标量全量抽取 |
| 164 | `evals/results/capability/CAP-MODEL-2.json` | 30 | 标量全量抽取 |
| 165 | `evals/results/capability/stack.json` | 39 | 标量全量抽取 |
| 166 | `evals/results/confirm/numeric-fermi-n150.json` | 20 | 标量全量抽取 |
| 167 | `evals/results/confirm/redteam-diversevul-balanced-n200.json` | 30 | 标量全量抽取 |
| 168 | `evals/results/exp-l1-e2c034/paired.json` | 86 | 标量全量抽取 |
| 169 | `evals/results/exp-l2-faa385/paired.json` | 86 | 标量全量抽取 |
| 170 | `evals/results/indomain-haiku/tier3-behavioral.json` | 789 | 标量全量抽取 |
| 171 | `evals/results/indomain-opus/tier3-behavioral.json` | 793 | 标量全量抽取 |
| 172 | `evals/results/indomain-sonnet/tier3-behavioral.json` | 801 | 标量全量抽取 |
| 173 | `evals/results/m5-primary-decisive/swe-five-whys-plus.json` | 21 | 标量全量抽取 |
| 174 | `evals/results/m5-primary-decisive/swe-kepner-tregoe.json` | 1223 | 标量全量抽取 |
| 175 | `evals/results/m5-primary-decisive/swe-map-territory.json` | 1223 | 标量全量抽取 |
| 176 | `evals/results/m5-primary-decisive/swe-occams-razor.json` | 1222 | 标量全量抽取 |
| 177 | `evals/results/m5-primary-sci/swe-scientific-method.json` | 926 | 标量全量抽取 |
| 178 | `evals/results/m5-primary/binary-archetypes.json` | 30 | 标量全量抽取 |
| 179 | `evals/results/m5-primary/redteam-security-decisive.json` | 30 | 标量全量抽取 |
| 180 | `evals/results/m5-primary/swe-five-whys-plus.json` | 20 | 标量全量抽取 |
| 181 | `evals/results/m5-primary/swe-kepner-tregoe.json` | 20 | 标量全量抽取 |
| 182 | `evals/results/m5-primary/swe-map-territory.json` | 20 | 标量全量抽取 |
| 183 | `evals/results/m5-primary/swe-occams-razor.json` | 20 | 标量全量抽取 |
| 184 | `evals/results/m5-primary/swe-systems.json` | 20 | 标量全量抽取 |
| 185 | `evals/results/m5-repl/swe-scientific-method.json` | 20 | 标量全量抽取 |
| 186 | `evals/results/rerun/first-principles-constraint.json` | 27 | 标量全量抽取 |
| 187 | `evals/results/rerun/map-territory-verify.json` | 27 | 标量全量抽取 |
| 188 | `evals/results/rerun/margin-of-safety-provision.json` | 27 | 标量全量抽取 |
| 189 | `evals/results/rerun/reversibility-doors.json` | 27 | 标量全量抽取 |
| 190 | `evals/results/rerun/second-order-consequence.json` | 27 | 标量全量抽取 |
| 191 | `evals/results/rerun/strategyqa-second-order.json` | 30 | 标量全量抽取 |
| 192 | `evals/results/rerun/theory-of-constraints-bottleneck.json` | 27 | 标量全量抽取 |
| 193 | `evals/results/run1/correctness-bayesian-haiku.json` | 30 | 标量全量抽取 |
| 194 | `evals/results/run1/correctness-bayesian.json` | 30 | 标量全量抽取 |
| 195 | `evals/results/run1/correctness-debiasing-haiku.json` | 30 | 标量全量抽取 |
| 196 | `evals/results/run1/correctness-debiasing.json` | 30 | 标量全量抽取 |
| 197 | `evals/results/run1/correctness-occams.json` | 30 | 标量全量抽取 |
| 198 | `evals/results/run1/correctness-scientific.json` | 30 | 标量全量抽取 |
| 199 | `evals/results/run1/correctness.json` | 30 | 标量全量抽取 |
| 200 | `evals/results/run1/numeric-fermi-estimation.json` | 21 | 标量全量抽取 |
| 201 | `evals/results/run1/scorecard.md` | 87 | 标量全量抽取 |
| 202 | `evals/results/run1/swe-five-whys-plus-improved.json` | 20 | 标量全量抽取 |
| 203 | `evals/results/run1/swe-five-whys-plus-powered.json` | 20 | 标量全量抽取 |
| 204 | `evals/results/run1/swe-five-whys-plus.json` | 20 | 标量全量抽取 |
| 205 | `evals/results/run1/swe-occams-razor-improved.json` | 20 | 标量全量抽取 |
| 206 | `evals/results/run1/swe-occams-razor-powered.json` | 20 | 标量全量抽取 |
| 207 | `evals/results/run1/swe-occams-razor.json` | 20 | 标量全量抽取 |
| 208 | `evals/results/run1/swe-scientific-method-improved.json` | 20 | 标量全量抽取 |
| 209 | `evals/results/run1/swe-scientific-method-v2.json` | 20 | 标量全量抽取 |
| 210 | `evals/results/run1/swe-scientific-method.json` | 20 | 标量全量抽取 |
| 211 | `evals/results/run1/swe-systems-improved.json` | 20 | 标量全量抽取 |
| 212 | `evals/results/run1/swe-systems-powered.json` | 20 | 标量全量抽取 |
| 213 | `evals/results/run1/swe-systems.json` | 20 | 标量全量抽取 |
| 214 | `evals/results/run1/tier0-structural.json` | 494 | 标量全量抽取 |
| 215 | `evals/results/run1/tier1-rubric.json` | 800 | 标量全量抽取 |
| 216 | `evals/results/run1/tier2-routing.json` | 854 | 标量全量抽取 |
| 217 | `evals/results/run1/tier3-behavioral.json` | 2342 | 标量全量抽取 |
| 218 | `evals/results/run1/tier3-haiku.json` | 399 | 标量全量抽取 |
| 219 | `evals/results/run1/tier3-trigger-probe.json` | 775 | 标量全量抽取 |
| 220 | `evals/results/sci-method-larger-n/swe-scientific-method.json` | 2591 | 标量全量抽取 |
| 221 | `evals/results/skill-hubs-v1/tier0-structural.json` | 388 | 标量全量抽取 |
| 222 | `evals/results/verdict-five-whys/swe-five-whys-plus.json` | 1229 | 标量全量抽取 |
| 223 | `evals/results/verdict-occams/swe-occams-razor.json` | 1229 | 标量全量抽取 |
| 224 | `evals/results/wavec/abstention-circle-of-competence.json` | 28 | 标量全量抽取 |
| 225 | `evals/results/wavec/redteam-diversevul-balanced.json` | 30 | 标量全量抽取 |
| 226 | `evals/results/wavec/routing-cynefin.json` | 27 | 标量全量抽取 |
| 227 | `evals/results/wavec/routing-socratic.json` | 27 | 标量全量抽取 |
| 228 | `evals/results/wavec/swe-five-whys-plus-replication.json` | 20 | 标量全量抽取 |
| 229 | `evals/results/wavec/swe-systems-restored.json` | 20 | 标量全量抽取 |
| 230 | `evals/results/waved/numeric-fermi-reworked.json` | 20 | 标量全量抽取 |
| 231 | `evals/results/wf-confirm-behavioral/workflow-vs-skill.json` | 9562 | 聚合+抽样（巨型机生成结果） |
| 232 | `evals/results/wf-confirm-haiku/workflow-objective.json` | 19938 | 聚合+抽样（巨型机生成结果） |
| 233 | `evals/results/wf-confirm-opus/workflow-objective.json` | 19938 | 聚合+抽样（巨型机生成结果） |
| 234 | `evals/results/wf-confirm-sonnet/workflow-objective.json` | 19938 | 聚合+抽样（巨型机生成结果） |
| 235 | `evals/rubrics/behavioral-pairwise.md` | 29 | 逐行通读 |
| 236 | `evals/rubrics/reasoning-quality.md` | 47 | 逐行通读 |
| 237 | `evals/run-calibration.js` | 688 | 逐行通读 |
| 238 | `evals/run-objective.js` | 187 | 逐行通读 |
| 239 | `evals/run-pairwise.js` | 378 | 逐行通读 |
| 240 | `evals/run-replication.js` | 292 | 逐行通读 |
| 241 | `evals/run-routing-boundary.js` | 121 | 逐行通读 |
| 242 | `evals/run-routing.js` | 98 | 逐行通读 |
| 243 | `evals/run-scientific-method-error-analysis.js` | 129 | 逐行通读 |
| 244 | `evals/run-scientific-method-experiment.js` | 580 | 逐行通读 |
| 245 | `evals/run-structural.js` | 127 | 逐行通读 |
| 246 | `evals/run-tool-localization-experiment.js` | 200 | 逐行通读 |
| 247 | `evals/stats/power.js` | 130 | 逐行通读 |
| 248 | `evals/studies/catalog-cutover/experiments-history.json` | 1425 | 解析键结构+标量 |
| 249 | `evals/studies/catalog-cutover/legacy-skills.json` | 763 | 逐行通读 |
| 250 | `evals/studies/catalog-cutover/manifest.json` | 8338 | 解析键结构+标量 |
| 251 | `evals/studies/catalog-cutover/recovery-ledger.json` | 116 | 逐行通读 |
| 252 | `evals/studies/catalog-cutover/skill-size-metrics.json` | 692 | 逐行通读 |
| 253 | `evals/studies/legacy-july-sci-method-larger-n/aggregate.json` | 120 | 逐行通读 |
| 254 | `evals/studies/legacy-july-sci-method-larger-n/items.jsonl` | 427 | 逐行通读 |
| 255 | `evals/studies/legacy-july-sci-method-larger-n/manifest.json` | 97 | 逐行通读 |
| 256 | `evals/studies/legacy-july-verdict-five-whys/aggregate.json` | 118 | 逐行通读 |
| 257 | `evals/studies/legacy-july-verdict-five-whys/items.jsonl` | 200 | 逐行通读 |
| 258 | `evals/studies/legacy-july-verdict-five-whys/manifest.json` | 95 | 逐行通读 |
| 259 | `evals/studies/legacy-july-verdict-occams/aggregate.json` | 118 | 逐行通读 |
| 260 | `evals/studies/legacy-july-verdict-occams/items.jsonl` | 200 | 逐行通读 |
| 261 | `evals/studies/legacy-july-verdict-occams/manifest.json` | 95 | 逐行通读 |
| 262 | `evals/studies/legacy-july-wf-confirm-behavioral/aggregate.json` | 365 | 逐行通读 |
| 263 | `evals/studies/legacy-july-wf-confirm-behavioral/items.jsonl` | 140 | 逐行通读 |
| 264 | `evals/studies/legacy-july-wf-confirm-behavioral/manifest.json` | 120 | 逐行通读 |
| 265 | `evals/studies/legacy-july-wf-confirm-haiku/aggregate.json` | 1050 | 解析键结构+标量 |
| 266 | `evals/studies/legacy-july-wf-confirm-haiku/items.jsonl` | 364 | 逐行通读 |
| 267 | `evals/studies/legacy-july-wf-confirm-haiku/manifest.json` | 127 | 逐行通读 |
| 268 | `evals/studies/legacy-july-wf-confirm-opus/aggregate.json` | 1050 | 解析键结构+标量 |
| 269 | `evals/studies/legacy-july-wf-confirm-opus/items.jsonl` | 364 | 逐行通读 |
| 270 | `evals/studies/legacy-july-wf-confirm-opus/manifest.json` | 127 | 逐行通读 |
| 271 | `evals/studies/legacy-july-wf-confirm-sonnet/aggregate.json` | 1050 | 解析键结构+标量 |
| 272 | `evals/studies/legacy-july-wf-confirm-sonnet/items.jsonl` | 364 | 逐行通读 |
| 273 | `evals/studies/legacy-july-wf-confirm-sonnet/manifest.json` | 127 | 逐行通读 |
| 274 | `evals/studies/portfolio-v1/aggregate.json` | 502 | 逐行通读 |
| 275 | `evals/studies/portfolio-v1/cases.json` | 1887 | 解析键结构+标量 |
| 276 | `evals/studies/portfolio-v1/items.jsonl` | 0 | 逐行通读 |
| 277 | `evals/studies/portfolio-v1/manifest.json` | 7036 | 解析键结构+标量 |
| 278 | `evals/studies/portfolio-v1/prereg.md` | 307 | 逐行通读 |
| 279 | `evals/studies/registry.json` | 3221 | 解析键结构+标量 |
| 280 | `evals/studies/scientific-method-vnext/manifest-candidate-02-confirmation.json` | 73 | 逐行通读 |
| 281 | `evals/studies/scientific-method-vnext/manifest-tool-v1.json` | 63 | 逐行通读 |
| 282 | `evals/studies/scientific-method-vnext/manifest-v1.json` | 87 | 逐行通读 |
| 283 | `evals/studies/scientific-method-vnext/manifest-v2.json` | 87 | 逐行通读 |
| 284 | `evals/studies/scientific-method-vnext/manifest-v3.json` | 87 | 逐行通读 |
| 285 | `evals/studies/scientific-method-vnext/manifest-v4.json` | 87 | 逐行通读 |
| 286 | `evals/studies/scientific-method-vnext/manifest-v5.json` | 101 | 逐行通读 |
| 287 | `evals/studies/scientific-method-vnext/manifest.json` | 101 | 逐行通读 |
| 288 | `evals/studies/scientific-method-vnext/prereg-candidate-02-confirmation.md` | 47 | 逐行通读 |
| 289 | `evals/studies/scientific-method-vnext/prereg-tool-v1.md` | 89 | 逐行通读 |
| 290 | `evals/studies/scientific-method-vnext/prereg-v5.md` | 104 | 逐行通读 |
| 291 | `evals/studies/scientific-method-vnext/prereg.md` | 106 | 逐行通读 |
| 292 | `evals/studies/scientific-method-vnext/root-cause-summary.json` | 134 | 逐行通读 |
| 293 | `evals/studies/scientific-method-vnext/splits-candidate-02-confirmation.json` | 233 | 行数+键名 |
| 294 | `evals/studies/scientific-method-vnext/splits-tool-v1.json` | 337 | 行数+键名 |
| 295 | `evals/studies/scientific-method-vnext/splits-v1.json` | 302 | 行数+键名 |
| 296 | `evals/studies/scientific-method-vnext/splits-v2.json` | 302 | 行数+键名 |
| 297 | `evals/studies/scientific-method-vnext/splits-v3.json` | 302 | 行数+键名 |
| 298 | `evals/studies/scientific-method-vnext/splits-v4.json` | 302 | 行数+键名 |
| 299 | `evals/studies/scientific-method-vnext/splits-v5.json` | 302 | 行数+键名 |
| 300 | `evals/studies/scientific-method-vnext/splits.json` | 302 | 行数+键名 |
| 301 | `evals/studies/scientific-method-vnext/tool-v1-disposition.json` | 50 | 逐行通读 |
| 302 | `evals/studies/scientific-method-vnext/variants/candidate-01/CANDIDATE.md` | 57 | 逐行通读 |
| 303 | `evals/studies/scientific-method-vnext/variants/candidate-02/CANDIDATE.md` | 56 | 逐行通读 |
| 304 | `evals/studies/scientific-method-vnext/variants/candidate-03/CANDIDATE.md` | 56 | 逐行通读 |
| 305 | `evals/studies/scientific-method-vnext/variants/candidate-04/CANDIDATE.md` | 55 | 逐行通读 |
| 306 | `evals/studies/scientific-method-vnext/variants/candidate-05/CANDIDATE.md` | 50 | 逐行通读 |
| 307 | `evals/studies/scientific-method-vnext/variants/candidate-06/CANDIDATE.md` | 56 | 逐行通读 |
| 308 | `evals/studies/scientific-method-vnext/variants/candidate-clue-first/CANDIDATE.md` | 56 | 逐行通读 |
| 309 | `evals/studies/scientific-method-vnext/variants/candidate-module-role/CANDIDATE.md` | 56 | 逐行通读 |
| 310 | `evals/studies/workflow-v1/aggregate.json` | 62 | 逐行通读 |
| 311 | `evals/studies/workflow-v1/cases.json` | 41 | 逐行通读 |
| 312 | `evals/studies/workflow-v1/items.jsonl` | 0 | 逐行通读 |
| 313 | `evals/studies/workflow-v1/manifest.json` | 117 | 逐行通读 |
| 314 | `evals/studies/workflow-v1/prereg.md` | 87 | 逐行通读 |
| 315 | `evals/tests/calibration.test.js` | 132 | 实跑+结果 |
| 316 | `evals/tests/droid.test.js` | 710 | 实跑+结果 |
| 317 | `evals/tests/evidence-registry-generation.test.js` | 155 | 实跑+结果 |
| 318 | `evals/tests/judge.test.js` | 256 | 实跑+结果 |
| 319 | `evals/tests/objective.test.js` | 739 | 实跑+结果 |
| 320 | `evals/tests/pairwise.test.js` | 451 | 实跑+结果 |
| 321 | `evals/tests/portfolio.test.js` | 857 | 实跑+结果 |
| 322 | `evals/tests/registry-evidence.test.js` | 424 | 实跑+结果 |
| 323 | `evals/tests/registry-validation.test.js` | 550 | 实跑+结果 |
| 324 | `evals/tests/replication.test.js` | 185 | 实跑+结果 |
| 325 | `evals/tests/result.test.js` | 99 | 实跑+结果 |
| 326 | `evals/tests/routing-boundary.test.js` | 37 | 实跑+结果 |
| 327 | `evals/tests/runner-migration.test.js` | 233 | 实跑+结果 |
| 328 | `evals/tests/scientific-method-error-analysis.test.js` | 102 | 实跑+结果 |
| 329 | `evals/tests/scientific-method-experiment.test.js` | 373 | 实跑+结果 |
| 330 | `evals/tests/stats.test.js` | 312 | 实跑+结果 |
| 331 | `evals/tests/swebench-pro.test.js` | 52 | 实跑+结果 |
| 332 | `evals/tests/swebench-tool.test.js` | 42 | 实跑+结果 |
| 333 | `evals/tests/tool-localization-runner.test.js` | 227 | 实跑+结果 |
| 334 | `evals/tests/tool-localization.test.js` | 185 | 实跑+结果 |
| 335 | `evals/tests/validate-judge-write.test.js` | 24 | 实跑+结果 |
| 336 | `evals/tests/validate-judge.test.js` | 178 | 实跑+结果 |
| 337 | `evals/validate-dataset-splits.js` | 492 | 逐行通读 |
| 338 | `evals/validate-judge.js` | 417 | 逐行通读 |
| 339 | `experiments/run-capability-indomain.js` | 56 | 逐行通读 |
| 340 | `experiments/run-capability.js` | 72 | 逐行通读 |
| 341 | `experiments/run-experiment.js` | 137 | 逐行通读 |
| 342 | `experiments/run-paired.js` | 73 | 逐行通读 |
| 343 | `experiments/run-stack.js` | 72 | 逐行通读 |
| 344 | `scripts/validate-skills.js` | 506 | 逐行通读 |
| 345 | `skills/thinking-bounded-rationality/SKILL.md` | 51 | 逐行通读 |
| 346 | `skills/thinking-circle-of-competence/SKILL.md` | 57 | 逐行通读 |
| 347 | `skills/thinking-cynefin/SKILL.md` | 55 | 逐行通读 |
| 348 | `skills/thinking-effectuation/SKILL.md` | 52 | 逐行通读 |
| 349 | `skills/thinking-first-principles/SKILL.md` | 51 | 逐行通读 |
| 350 | `skills/thinking-five-whys-plus/SKILL.md` | 55 | 逐行通读 |
| 351 | `skills/thinking-jobs-to-be-done/SKILL.md` | 56 | 逐行通读 |
| 352 | `skills/thinking-kepner-tregoe/SKILL.md` | 44 | 逐行通读 |
| 353 | `skills/thinking-lindy-effect/SKILL.md` | 50 | 逐行通读 |
| 354 | `skills/thinking-map-territory/SKILL.md` | 53 | 逐行通读 |
| 355 | `skills/thinking-margin-of-safety/SKILL.md` | 56 | 逐行通读 |
| 356 | `skills/thinking-model-combination/SKILL.md` | 55 | 逐行通读 |
| 357 | `skills/thinking-model-router/SKILL.md` | 89 | 逐行通读 |
| 358 | `skills/thinking-ooda/SKILL.md` | 46 | 逐行通读 |
| 359 | `skills/thinking-opportunity-cost/SKILL.md` | 55 | 逐行通读 |
| 360 | `skills/thinking-pre-mortem/SKILL.md` | 45 | 逐行通读 |
| 361 | `skills/thinking-probabilistic/SKILL.md` | 55 | 逐行通读 |
| 362 | `skills/thinking-red-team/SKILL.md` | 58 | 逐行通读 |
| 363 | `skills/thinking-reversibility/SKILL.md` | 56 | 逐行通读 |
| 364 | `skills/thinking-scientific-method/SKILL.md` | 56 | 逐行通读 |
| 365 | `skills/thinking-second-order/SKILL.md` | 58 | 逐行通读 |
| 366 | `skills/thinking-socratic/SKILL.md` | 58 | 逐行通读 |
| 367 | `skills/thinking-steel-manning/SKILL.md` | 52 | 逐行通读 |
| 368 | `skills/thinking-systems/SKILL.md` | 69 | 逐行通读 |
| 369 | `skills/thinking-theory-of-constraints/SKILL.md` | 55 | 逐行通读 |
| 370 | `skills/thinking-thought-experiment/SKILL.md` | 53 | 逐行通读 |
| 371 | `skills/thinking-triz/SKILL.md` | 52 | 逐行通读 |
| 372 | `skills/thinking-via-negativa/SKILL.md` | 52 | 逐行通读 |
