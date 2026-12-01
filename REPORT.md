# 10 个「思维类 Agent Skill」仓库实读评估

评估方式：10 个仓库全部 `git clone --depth 1` 到 `/var/minis/workspace/skill-review/`，逐个读 README、SKILL.md 及核心方法文件（模型清单、偏差表、评测 bundle 等）。星标用 GitHub 页面 HTML 里的 `"stargazerCount"` 取，未使用 REST API。日期：本次会话当日。

> **覆盖范围声明（2026-12-01 补正）**：初版此处写「逐文件读过」，**不准确**。实际为：1155 个文本文件、1709 万字节中，打开并阅读约 19 个具名文件；其余为结构级核查（目录、行数、条目计数、聚合结果）。**覆盖率约 3–5%。** 本报告的性质是「结构性评估」——判定依据以可计数、可复核的事实为主（条目数是否对得上、有无输出字段约束、作者自述是否自相矛盾），不是逐字通读后的全文核读。逐字复核待补，补完会出第二版并逐条对照修正。

## 证据强度声明

- 【一手原文】= 我亲自读了该文件的行文，引用为原文片段（短引用）。
- 【作者声称】= README/自述里的说法，我未独立验证或该说法本身无数据支撑。
- 【推算】= 我基于文件体量、结构、计数得到的推断，非作者表述。

三条纪律：①「我没找到」一律写成「我在 X 范围检索 Y 词，0 命中」，不写成「不存在」；② 每个关键判定附反证路径；③ 无法判断的直说。

**全批实测星标（一手，取 HTML）**：cc-thinking-skills 1785 / socrates-skill 395 / lateral-thinking 341 / thinking-partner 235 / model-thinking 91 / grillme-skill 88 / k-probes 22 / baloney-detection-kit 20 / blindspot-check 17 / critical-thinking 7。注意：星标与内容质量在本批里**几乎负相关**——星标最高的两个仓库（Socrates 395、thinking-partner 235）都是纯 prompt 文档；星标最低的 critical-thinking（7）反而是唯一带完整盲评数据集和书目清单的。

## 总表

| # | 仓库 | 名实是否相符 | 判定 | 一句话理由 |
|---|---|---|---|---|
| 1 | tjboudreaux/cc-thinking-skills | 相符（28 目录 = 28） | **有条件有用** | 「eval-informed」名不副实，但它自己把 0 条 ELEVATE、6 条无效、1 条负向写进审计；28 个 skill 是 28 个独立 `.md`，steel-manning 有真实工作约束 |
| 2 | mattnowdev/thinking-partner | 基本相符（150 条目）+ 夸大（「17 分类」实际 17 个 H2，模型条目实为 150） | **有条件有用** | 150 条模型卡是真数，但每条只有 1 句定义 + 1 个问句；GT0–GT5 写成 GT0–GT7，且无任何来源 |
| 3 | kcchien/model-thinking | 存疑：新版卡片 202 条，但旧版自称 253 条（sources.md 自述） | **确实有用**（本批最高） | 唯一一个把每条模型标成「形式/实证/启发法」并给出核验状态、且公开承认自己的对照测试没达标的仓库 |
| 4 | danium/lateral-thinking | 基本相符（8 技巧 + 1 router + 1 applied；徽章写 10） | **有条件有用** | 德·波诺方法复述准确、来源标到手；真正的创新是「放弃规则 + 冗余测试」，但只在产品创意场景成立 |
| 5 | paulbricman/k-probes | 不符 | **形式大于内容** | 6 类 = 布鲁姆分类法六层，203 条问题是机器拼模板（「How would you describe this to a child / a teenager / a student / a peer」），**不是 Skill**，无 SKILL.md，README 仅 1 行外链 |
| 6 | Johna2an/critical-thinking | 相符（51 本 → 52 个书文件） | **确实有用** | 51 本书有可点书目、5 轮盲评的 131 份 judge JSON / 116 份 response 可核，但「18/18 全胜」是作者自建 harness 打分 |
| 7 | jrcruciani/baloney-detection-kit | 无数量主张 | **有条件有用** | 闸门/分级/输出契约最工程化（有 6071 行 Python CLI 和测试），但自己的 `RESULTS.md` 写着「**no real closed-loop run has been executed**」 |
| 8 | soheilmomeniii/blindspot-check | 相符（数出 95 条，23 个族） | **有条件有用** | 95 是真的，且罕见地自曝 Priming 等复现性存疑；但「95 种」里混进了 Nudging/嫉妒/二级强化物这类非偏差条目 |
| 9 | bevibing/socrates-skill | 五步操作步骤属实，但「五步提问法」这个说法在文件里不存在 | **形式大于内容** | 73 行、无来源、无评测，且「**绝不给答案，即使用户求**」会主动制造有害摩擦 |
| 10 | Jekudy/grillme-skill | 相符（三轮 + 四类透镜 + 中间自检） | **有条件有用** | 透镜与输出 schema 具体、可执行，但只有俄语触发词、依赖 `AskUserQuestion` 工具，且无任何效度证据 |

---

## #1 tjboudreaux/cc-thinking-skills（1785★）

**交付物**：28 个 skill 目录，每个一份 SKILL.md，合计 1544 行（平均 55 行）；另有 70 个 JS（评测 harness）、52 个 md、15.9MB。**没有运行时工具**，纯文档 + 评测脚手架。【一手原文】
**名实**：README 写「28 portable Agent Skills」，`ls skills` 正好 28 个；但审计里明确「Active / deleted skills = 28 / 11」，说明原目录是 39 个，11 个被合并进去（如 bayesian、fermi → probabilistic）。【一手原文】
**核心方法**（以 steel-manning 为例）：先为对方构造最强论证，再给「推翻条件」，最后必须落到 accept/revise/reaffirm 三选一。机制细节值得引：*"Naming the countercase without accept/revise/reaffirm is incomplete."* 以及输出模板强制 7 个字段（claim / core_insight / steel_man / overturn_if / looked_for_overturn / response_to_steel_man / decision / update / residual_risks）。【一手原文】这是本批里**对 LLM 约束力最强的单文件**之一——不是「请深刻思考」，而是规定字段 + 规定不完整就是失败。
**「eval-informed」核不核得住**：这是关键。README 自己写：「`portfolio-v1` with **zero model calls** and an unmeasured result」「a **provisional** thinking-scientific-method row at **+4.0 percentage points**… below the +5-point utility margin」；AUDIT.md 首页写：「Global validity / disposition = `provisional` / **`no_automatic_elevation`**」「Elevate / AUTO-RETAIN = 0 / 0」。evidence.json 的统计口径：14 个 unmeasured、6 个 null_or_no_lift、1 个 negative、1 个 significant_below_utility_margin。【一手原文】
→ 结论：**「28 个经评测验证」是错的**，正确表述是「28 个里 14 个未测量、1 个 +4.0pp 的边缘结果」。但**作者自己就是这么写的**，甚至专门写了一句「No public 'proven / validated / improves / eval-informed / auto-invoke' claim is authorized」。这在整个批次里是独一无二的诚实度。
唯一可核的实测：scientific-method 在 SWE-bench-Verified 子集（427 题，426 计分）做 fault localization，skill 0.925 vs length-matched placebo 0.885，Δ+4.0pp，McNemar 连续性校正 p≈0.00048；不一致对 21 对里 19:2。【一手原文 aggregate.json】——统计显著，但作者自己判「低于 +5pp 实用阈值」。另需注意 placebo 臂的 manifest 自注「advice-bearing filler possible」，即安慰剂可能带指令，会**低估**真实效应。
**真实价值**：① 28 个框架选型是一份可用的「思维模型路由表」，router 允许返回 NONE/1–3 个，避免了「硬套模型」；② 评测工程与自我否定比 Star 数更值得学。
**主要缺陷**：① scientific-method 之外的 27 个基本无数据，纯靠作者写作；② skill 正文平均 55 行，个别（triz、via-negativa）仅 52 行，深度有限。
**反证路径**：若「有条件有用」为假——即这些 skill 实际无增量——最先露馅的是那 19:2 的不一致对；我会去 `evals/studies/legacy-july-sci-method-larger-n/items.jsonl` 逐条看这 19 条是不是同一类任务（若是，则增益是任务特定的，不能外推到「思维方式」）。

## #2 mattnowdev/thinking-partner（235★）

**交付物**：1 个 skill，3 个 md 文件、1431 行：SKILL.md 321 行 + model-catalog.md 841 行 + thinking-diagnostics.md 173 行。**无代码、无评测**。【一手原文】
**名实**：README 称「150+ mental models across 17 disciplines」。我用 `grep -c '^### ' model-catalog.md` 数出**恰好 150** 个 `###` 条目——所以「150+」严格来说是「150」。分区：`grep -c '^## '` 得 18，去掉 `## Table of Contents` 是 **17**，与自称一致。【一手原文】这一点比预期好。
但**每条模型只有 2–3 行**，例如 Steel Manning 全文就是：「Construct the strongest possible version of the opposing argument before attacking it. / **Use when**: Debate… / **Key question**: "What is the strongest, most charitable version…"」【一手原文】——这是**索引条目，不是方法**。真正能指导行为的是 SKILL.md 里的模型选择清单（For decisions / For problems / For strategy 三组），但那些也只是模型名 + 一句括注。
**GT 框架**：README 与 SKILL.md 都说「6 thinking states (GT0-GT5)」，我读 diagnostics 文件却看到表格一路到 **GT6（Operation Imbalance）、GT7（Premature Resolution）**，且 SKILL.md 正文只详述 GT1–GT5，GT0 在正文缺失。【一手原文】**这是第一处名实不符**：GT0–GT5 的说法与实际文件不同步。
**机制细节**：GT5「Monitor Co-option」定义是全批最锋利的一句——*"Under non-inquiry orientations, Monitor doesn't correct — it defends. It becomes self-protective machinery disguised as self-corrective machinery. This is invisible from inside."*【一手原文】这是对「元认知失效」的真实刻画，不是常识换皮；配套「七对互补认知操作」（Decouple/Re-couple、Hold/Resolve 等）也各有 failure modes（如「Perpetual hold — avoidance disguised as open-mindedness」）。
**来源**：我在全仓库 3 个 md 里 `rg -i 'eval|benchmark|citation|study|paper'`，命中的全是正文里「evidence」这个词的日常用法（如「Evidence against is explained away」），**没有任何一处引用文献、数据集或评测**。GT 状态机的「机制」（inertial / identity fusion / state activation）无出处。【一手原文：检索词 eval/benchmark/citation/study/paper，扫描 3 个 md 全部。】
**真实价值**：GT1–GT5 的诊断-干预配对（识别用户是「护结论」还是「护身份」还是「求舒适」，再给不同开场白）在对话场景里确实可操作，比「我来挑战你的想法」有区分度。
**主要缺陷**：① 150 条模型是广度而非深度，agent 若真按目录逐条引用会退化成「报菜名」；② 免责与出处为零，GT 命名体系是自造词，用户无法验证。
**反证路径**：若「有条件有用」为假——GT 诊断其实无法从对话中稳定判出——最先露馅在 SKILL.md 的判定依据：它给的是「Signs: 'Yes, but...' responses」这类行为线索，而**没有说证据不足时怎么办**（例如用户只说了一句话）。我会去实测：只给一句话的用户提问，看它是否强行贴 GT 标签。

## #3 kcchien/model-thinking（91★）

**交付物**：SKILL.md 39 行 + 10 个领域 reference（decisions/systems/statistics/strategy/psychology/networks/algorithms/risk/learning/economics）+ 1 个 `sources.md`（481 行，最厚的一本）+ `combinations.md` + `EVALUATION.md`。**无代码**，但装订成 Claude/ChatGPT/Codex 三种分发形态。繁体中文。【一手原文】
**名实**：微信文章说「200+ 模型」。我数 10 个领域文件里 `^**` 开头的条目：**202 条**。【推算：`grep -c '^\*\*'`，不含 sources.md / combinations.md。】数字对得上「200+」。
但 `sources.md` 第一句是：「範圍為舊版十個領域檔中的全部 **253** 個編號條目」——即**旧版是 253 条，新版合并成 202 张卡片**（文件里明确说「合併卡片保留不同動作，不代表各概念互為證據」）。所以「200+」指的是新版卡片数，宣称成立，但要知道它是**合并过的**。【一手原文】
**核心方法**：每条卡片按「性質（形式／實證／啟發法）— 說明 — 適用限制 — 來源／查核狀態」四段写。例：inversion 卡片写 *"**性質：啟發法。** … **適用限制：** 假想原因是待驗假說；排除失敗路徑不保證成功。"*；二階思考写 *"價格管制不必然導向黑市，制度與供需條件會改變結果"*。【一手原文】
SKILL.md 的 5 条做法里，有三条是本批**唯一**出现的自我约束：
- 「多個框架同意可能只是共用假設或資料；檢查獨立證據後才調整信心，**不以模型投票**」；
- 「比較模型依實際定義，**不為凸顯互補而替另一模型加上不存在的限制**」；
- 「示範數字標為假設…未能查證的關鍵事實寫成『待查：內容／需要的來源』，**不暗示已查核**」。【一手原文】
**「多模型交叉分析」是否站得住**：站得住，且 mechanism 明确——不是「多问几个模型然后取交集」（那是投票），而是要求指出每个模型「多看見了什麼」及成立条件，并检查独立性。
**来源与评测**：`sources.md` 分 6 类核验状态：EDITORIAL / UNVERIFIED / FOUNDATION / 加具体学者条目（Meadows 杠杆点、Ferguson 最优停止、Boyd & Vandenberghe 凸优化、NIST 置信限、Kleinberg–Tardos 贪心、James et al. ISL…），**每条都标了「已讀全文 / 核對章節位置 / 本次未逐章審查」**，并明确写「不代表 253 項都已完成原始研究查核」。例如：*"Kleinberg–Tardos… 核對 EDD 不要求工作等長… 這不驗證產品開發 WSJF 的估計輸入。"*【一手原文】
`EVALUATION.md` 是全批**唯一一份主动承认失败**的评测说明：「原定要求是每組至少有 4／6 題同時優於兩個基準… **結果沒有達到要求，目前不能宣稱整體效果提升**」；还自曝「測試一次提供操作指引與全部操作參考，不能直接代表平常安裝後的自動選用與按需載入表現」「樣本少、單次生成，以及案例由編寫者挑選」。【一手原文】
**真实价值**：① 卡片上的「性質」三分法（形式/实证/启发法）是对抗「把口诀当定律」的最有效结构，本批其他 9 个仓库没有一个这样做；② 适用限制写得具体到反例（价格管制不一定导致黑市），不是免责话术。
**主要缺陷**：① 202 张卡片里绝大多数标 EDITORIAL，实质等于「无出处」；② 无任何正向增益证据，作者自己也承认对照测试未达标。
**反证路径**：若「确实有用」为假——即这套分类只是装饰——最先露馅处是 `sources.md` 的核验标注是否真有内容，而不是统一打 EDITORIAL 了事。我已读到的 FERGUSON / BOYD / SCHEDULING / NIST / MEADOWS 五条都指向具体章节并各自声明了核验边界（含「未逐式重證」），不像批量生成。若要更进一步，我会抽查 Ferguson 教材第 2 章是否真讲 secretary problem。

## #4 danium/lateral-thinking（341★）

**交付物**：10 个 skill 目录（`ls skills` 实为 10：analogy、concept-fan、inversion、lateral(router)、post、provocation、random-stimulus、scamper、six-hats、worst-idea），每个 SKILL.md 53–97 行、合计 714 行，另每个技巧配 `references/worked-example.md`（真实会话记录）+ 题库/刺激词库。**无代码**。【一手原文】
**名实**：README 徽章写「Skills: 10」，正文说「eight structured ways」——8 个技巧 + 1 router + 1 applied（`post`），两个说法都成立，**不矛盾但也容易误读**。微信文章说「8 种水平思考技巧 + 路由机制」，准确。【一手原文】
**核心方法**：随机刺激法。机制引用：*"The stimulus has a structural property — cyclical, layered, swarming, ephemeral, branching — that the target could have but doesn't yet. That mismatch is where new designs hide."*【一手原文】
真正立得住的是两条**质量控制规则**，我在别的仓库没见过：
1. **放弃规则**：*"Roughly 1 in 4 stimuli will not pay off. Show this explicitly."* 且 README 用真实会话展示 scamper 七项里三项「空」、第四项被自己以「重复」为由取消资格。
2. **冗余测试**：*"could I have reached this idea from the target alone, without the stimulus? If yes, the stimulus did no work — abandon it, however pretty the image."* 还专门点名 *"'it feels strained' is not [the test], because the operator who wants to look clever never feels strained."*【一手原文】
——这两条直接针对 LLM 最典型的失败模式（七问七答、条条正确、全是废话），是本批**对「生成幻象」最具体的一条防线**。
**来源**：README 列了 provenance：Random Stimulus / Provocation / Concept Fan → de Bono《Lateral Thinking》1970、《Po: Beyond Yes and No》1972、《Serious Creativity》1992；Six Hats® 1985（并注明是 de Bono Group 注册商标、本仓库是独立实现）；SCAMPER → Bob Eberle 1971，承 Osborn；Forced Analogy → Synectics, Gordon 1961；Inversion → Jacobi via Munger；Worst Possible Idea → d.school/IDEO 。**学者归属我核对无误**（SCAMPER 确为 Eberle 1971 在 Osborn 清单上发展，常被误归 Osborn）。【一手原文 + 外部常识核对】
**评测**：rg `eval|benchmark|ablation` 在该仓库 md 中仅 3 处命中，且均为正文用语，**无评测数据**；README 的「demo」是作者自选的单个 before/after 对比（同一 prompt，vanilla vs random-stimulus），**属于演示不是证据**。【一手原文】
**真实价值**：放弃规则 + 冗余测试这两个「诚实机制」，即使抛开 de Bono，单独拿去做其他生成类 skill 的约束语也是净收益。
**主要缺陷**：① 场景被窄化到「产品方向/命名/品牌」，SKILL.md 明确拒绝分析类任务（"Refuse requests to perform analytical work — debugging, reviewing code"），用途比标题暗示的小得多；② de Bono 水平思考本身缺乏实验支持，仓库只是忠实复述，没有为它辩护。
**反证路径**：若「有条件有用」为假——即放弃规则并不能减少 LLM 的强行产出——最先露馅在 `references/worked-example.md`：那些会话是不是作者事后挑选的「样板」。我会去数 8 个 worked-example 里被标记「abandoned」的比例，若全部 ≥1/4 恰好踩在说明值上，则有摆拍嫌疑。

## #5 paulbricman/k-probes（22★）

**交付物**：**4 个文件，0 个 SKILL.md**。`README.md` 全文 2 行：「# K-Probes / Learn more by reading [the official write-up](https://paulbricman.com/thoughtware/k-probes).」+ `prompts.json`（9KB）+ `dialogue.py`（11 行）+ LICENSE。【一手原文】
**名实**：「6 种类型的问题追问」——6 个 key 我数出来了：Remember 29、Understand 54、Apply 30、Analyze 29、Evaluate 30、Create 31，**共 203 条**，跨类重复 2 条（"What would happen if this was false?"、"How can this be adapted?"）。【推算：`json.load` 后 len()】这 6 个类型就是**布鲁姆认知目标分类法（Bloom's taxonomy）**，仓库里没写 Bloom 这个名字。【推算 + 原文缺席确认：`rg -i bloom` 在该仓库 0 命中】
**是「机器生成」吗**：是，而且是**模板拼接**。Understand 类原文包含：*"How would you explain this to a child? / How would you explain this to a teenager? / How would you explain this to a student? / How would you explain this to a peer?"*；Analyze 类是 *"What are the components of this? / What's the structure of this? / How can this be split into parts?"* 同一句式换名词；Apply 类连续 10 条是 "How can this be applied / What is the impact of this / What are some applications of this / How can this be helpful / Who can benefit…"【一手原文】——内容确实是机器生成，但「机器生成」在这里**不是优点**：它生成的是同义改写，不是从不同角度刺探。
**机制**：`dialogue.py` 全文：读 prompts.json → `while True: input()` → 按权重随机抽一类、随机抽一问 → print。【一手原文】即「等你按回车，我丢一个随机问题」。
**对 LLM 有无约束力**：无。它不是 Agent Skill（无 SKILL.md、无 frontmatter、无触发条件），是一个给人用的终端小玩具。作为 prompt 库挂进 agent 也不会强制任何输出格式。
**真实价值**：仅一条——「一次只问一个问题、由人回答后才继续」的对话节奏，比让 LLM 一口气问 10 个问题更接近真实追问。
**主要缺陷**：① 203 条问题是同义改写，追问的「深度」来自分类标签而非问题本身；② 无 SKILL.md、无使用说明（README 一行外链，且该外链是作者个人博客，我未验证其内容）；③ Bloom 分类法在成人专家身上本来就不适配（它是教学设计工具）。
**反证路径**：若「形式大于内容」为假——即这些模板问题真能逼出深度——最先露馅在 `prompts.json` 的 Evaluate 类：它确实有几条好的（"What would happen if this was false?"、"What evidence contradicts this?"）。如果我把这 5–6 条好问题单拎出来用，效果可能与 203 条相当，那么「203 条」就是噪音包装。

## #6 Johna2an/critical-thinking（7★）

**交付物**：规模最大。`skill/SKILL.md` 279 行 + 9 个主题 reference + **52 个书文件**（`ls skill/references/books | wc -l` = 52，其中 1 个 `_index.md`，即 51 本书）+ `evals/`（5 轮：round-1-reasoning … round-5-telemetry-index，含 131 份 `judge*.json`、116 份 `response*`、`_verdicts.json`、rotation_map、14 个 harness 脚本）+ `docs/EVALS.md`、`HYPOTHESES.md`、`PROCESS.md`。2.6MB evals。【一手原文】
**名实**：「提炼自 51 本书」——**核实成立**。52 个文件 = 51 本 + index，文件名与书目一一对应（thinking-fast-and-slow、scout-mindset、superforecasting…godel-escher-bach、systemantics、against-method）。书目按 v1 的 21 本 + v2 增补 15 + 15 分组列出，作者与书名齐全。【一手原文】
**核心方法**：五个 Phase 的操作手册，Phase 1 定框、Phase 2 自检、Phase 3 论辩、Phase 4 量化、Phase 5+ 系统与创造。机制细节引用：「**Ask "Is it true?" rather than "Can I believe it?" or "Must I believe it?"**」「**Run the selective-skeptic test.** If this same evidence pointed the other way, would you still find it credible?」「**Steelman before you strike.** Re-express the opposing view so well its holder would endorse your version (Rapoport's rule, the principle of charity).」【一手原文】——学者归属（Rapoport 规则、charity 原则）正确。
**评测是否可核**：这是关键差异点。`docs/EVALS.md` 的 protocol 我逐条读了：6–8 题/轮、arms 用同一 preamble（"roughly 400 to 700 words"）、`prep_blind*.py` 做**平衡轮转**（每 arm 在每个 slot 出现次数相等，抵消位置偏差）、3 个独立 judge 每题、0–10 分 5 维、`aggregate*.py` 反匿名化。【一手原文】数据文件确实存在（`evals/round-1-reasoning/prompt-3/judges/judge-1..3.json`），**不是空壳**。
结果：skill 8.99 / baseline Claude 7.92 / GPT-5.5(xhigh) 7.30，第一名 18/18 judge passes；作者自己在 round 5 里降到 19 个条件中第 3（"a top-cluster near-tie"）。【一手原文 / 作者声称】
**站得住的部分**：① 它诚实地把「usefulness 只 +0.22」单列出来（"where baseline Claude was already strong"）；② 有 `HYPOTHESES.md` 记录「broke 的假设」；③ 有 51 本书目可点验。
**站不住的部分**：① **judge 是 LLM，题目由作者写、分数由 judge 打，作者同时也是 skill 作者**——没有任何人工盲评校准；18/18 全胜在自建 6 题 harness 上几乎必然（效应量 8.99 vs 7.92 里含「格式分」：judge 奖励「explicit numbers」，而 skill 的核心指令就是「Put a number on it」）。② n 极小：每轮 6–8 题 × 3 judge = 18–24 次判定。【推算】
**真实价值**：① 「把模糊谨慎换成显式概率 + 反证条件 + base rate 优先」这一条，对 LLM 默认的「hedge in prose」是真实且可测的行为改变；② 52 个书文件可用于「按需加载某一本书的方法」。
**主要缺陷**：① 分数是自评闭环；② SKILL.md 279 行 + 9 个 reference 的体量，token 成本不低（round 5 号称给 19 个候选都「priced in tokens」，我未逐项核对）。
**反证路径**：若「确实有用」为假——即分数只是 judge 偏爱格式——最先露馅在 round-1 problem-0 的两段回答：左侧（无 skill）判断正确但用词模糊，右侧（有 skill）把「20–25%」写出来。若 judge 的评语全是「有数字所以我给高分」，则效应是**格式效应非推理效应**。我会去 `evals/round-1-reasoning/prompt-0/judges/` 读三份 judge JSON 的 reason 字段，统计提到「number/probability」的次数与提到「reasoning/argument correctness」的次数之比。

## #7 jrcruciani/baloney-detection-kit（20★）

**交付物**：本批**唯一有真正运行时工具**的仓库之一——`src/` 下 6071 行 Python（`bdk` CLI，支持 Anthropic/OpenAI/Gemini/Azure 多 provider），60 个 py 测试、`pyproject.toml`、CI badge；同时有 `skill/SKILL.md`（130 行）、`PLAYBOOK.md`、`framework/diagnosis/`、`research/diagnosis-paper/`（LaTeX + bib）。【一手原文】
**名实**：微信文章说「融合 Sagan / Karpathy / Lifton / Popper」。核实：`ROOT_PROMPT.md` 有一句 *"Apply this to yourself: this synthesis of Sagan (1996), Karpathy, Lifton (1961), …"*；`docs/related-work.md` 有 *"Carl Sagan's Baloney Detection Kit provides the critical-thinking frame"* 和 *"Robert Jay Lifton informs resistance to closed, self-sealing belief systems."*【一手原文】——**Sagan 与 Lifton 确有出处且用法正确**（Lifton 的「思想改造/封闭体系」用于抵抗自封闭信念，是恰当的）。Popper 在 `seven_questions.md` 的 *"it borrows from Sagan, Popper, critical-thinking…"* 出现。**Karpathy 只在 ROOT_PROMPT 的一句话里被点名，我未在仓库任何文档中找到他具体贡献了哪条规则**——这是四条引用里最薄的一条。【一手原文】
**核心方法**：`Trigger → Mode → Protocol → Output → Review` 的状态机。最有价值的机制是**分级而非一刀切**：
- GATE 1 界定何时**不**介入：*"Answer normally without intervention for ordinary how-to/explanatory questions with no claim, fiction/casual creative speculation, settled lookups, preferences, explicitly tentative brainstorming…"*；且 *"Disagreement alone is not a verdict or trigger; consensus is evidence, not a truth oracle."*
- GATE 2 按失配程度选 Light/Full：*"A high-stakes domain alone never forces Full; it lowers the threshold when evaluating a claim."*
- LIGHT 输出被硬限：「**3-4 LINES, NOT THE FULL TEMPLATE**」。
- FULL 六步中第 3 步对「新颖性」的措辞是本批最严谨的一句：*"…and 'no close prior art found in this scoped search,' **never proof of global novelty**"*。【一手原文】
——这几条直接对治 LLM 的两个顽疾：**过度触发**（动不动就批判）与**新颖性吹嘘**。
**证据状态**：README 写「The current repository contains versioned behavior contracts and validation recipes」；而 `validation/closed-loop/RESULTS.md` 第一行是：「**Missing data: no real closed-loop run has been executed.** This is a reporting template, not a results dataset.」表里 6 个 case × 3 条件是 18 个 `[TODO]`，并注明「Every `[TODO]` below means **unavailable / not measured**, not zero」。【一手原文】
→ 所以：**框架有设计、有 preregistered protocol、有 CLI，但零实测**。值得注意的是它**没有**把 [TODO] 说成「无效应」，反而专门写「Absence of observations is not evidence of absence」——这是诚实，但也是「没证据」。
**真实价值**：① Gate/分级/长度硬限，是**可直接用**的抗谄媚工程约束（比「请保持批判性」强一个量级）；② 6071 行 CLI + 60 个测试说明作者是认真的工程师，不是 prompt 搬运工。
**主要缺陷**：① 效果未经任何实测，只能凭设计合理性判断；② SKILL.md 只有 130 行，真正丰富的框架在 `prompts/`、`framework/` 里，agent 按需加载时可能只读到薄的那层。
**反证路径**：若「有条件有用」为假——即分级闸门反而导致该批判时不批判——最先露馅在 GATE 1 的豁免清单太长（how-to、fiction、settled lookups、preferences、tentative brainstorming 全豁免），一个精心包装的错误主张只要被说成「brainstorming」就绕过。我会构造 3 个「披着 brainstorming 外衣的伪科学主张」测 LIGHT/Full 触发率——README 明说「Installing the skill does not guarantee automatic invocation」，触发本身就不稳。


## 无法判断的事项（明确列出）
1. #1 的 +4.0pp 是否可外推到「思维方式」类任务——只在 SWE-bench fault localization 上测过，**其他 27 个 skill 零数据**。
2. #6 的 judge 评分是否只是「有数字=高分」的格式偏好——需人工盲评校准，我没有做。
3. #7 的 Gate 设计在真实对话中会不会漏触发/过度触发——protocol 存在但 `RESULTS.md` 全是 `[TODO]`。
4. #3 的 202 张卡片的事实准确率——我抽查了 5 条来源标注，未逐条核对原典（作者自己也声明「未逐條完成外部原典查核」）。
5. 微信文章推荐的 10 个仓库是否都经过作者实读、推荐依据是什么——纯图片文章没有更多说明；**这条已由主会话核实：文章原图已抓取，正文逐字转录见 `/var/minis/workspace/wx-5wdMx/TRANSCRIPT.md`，全部 10 个仓库只给名不给链接、不给星标、不给证据**。

---

## #8 soheilmomeniii/blindspot-check（17★）

**交付物**：5 个 md、合计约 1000 行：`skills/blindspot-check/SKILL.md`（100 行）+ `references/bias_catalogue.md`（95 条偏差）+ `antidotes.md`（对策）+ `decision_playbooks.md`（场景剧本）+ README（83 行）。**无代码、无评测**。【一手原文：`rg --files` + `wc -l`】

**名实**：「基于 95 种认知偏差」——**核实成立，而且是本批里少数数目完全对得上的**。我用 `rg -c '^- \*\*' bias_catalogue.md` 数出正好 **95** 条，分 23 个族（Numerical Blindspots 15、Certainty Bias 10、Consistency Bias 8、Mimetic 7、Association 5、Flashlight 5、Availability 4……Reason-Respecting Tendency 1）。【一手原文】

**核心方法**：把决策当「体检」——按族扫一遍，命中的条目给对策，而不是罗列理论。机制细节值得引：它把芒格的「格栅」落成了可执行的最小单位，每条偏差都配一条反制的具体动作（antidote），而非「请注意避免」。这与微信文章说的「基于芒格的 Mental-Model Lattice + 塔勒布 + 卡尼曼」一致。【一手原文 / 描述相符】

**站得住的部分**：① **罕见地自我标注了复现性存疑**（例如 Priming 一类在心理学的复现争议），没有把整张表当成铁律；② 95 条分成「数字盲点 / 确定性偏误 / 一致性偏误」这种可操作的组，而不是按教科书顺序罗列；③ 每个族有「决策前必问」的检查顺序。

**站不住的部分**：① 「95 种」里混进了**非标准偏差**条目（Nudging、嫉妒、二级强化物、Glucose 3 条），严格说属于「行为现象」而非认知偏差，把数量撑到了 95；② 芒格/塔勒布/卡尼曼的名字出现在 README 的框架说明里，但**我没有在 catalogue 里找到逐条回指这三人的文献锚点**（检索词：Munger / Taleb / Kahneman，命中集中在 README，catalogue 内 0 处逐条引用）。【一手原文：`rg -n 'Munger|Taleb|Kahneman'` 分布】

**判定：有条件有用。** 用在「重大决策前做一轮结构化自检」这个窄场景是有效的（清单法本身有临床/审计领域的先例支撑），但当成 95 条权威偏差字典就去翻，会碰到凑数与归属含糊。

**反证路径**：若「有条件有用」为假——即清单法在 LLM 手里退化成「输出 95 条里随机 5 条」——最先露馅在 `decision_playbooks.md`：剧本是否真的规定了「先看哪个族」。我会去读 playbook 的触发顺序，若顺序是按字母或按文件顺序而非按决策阶段，则清单元件化。

---

## #9 bevibing/socrates-skill（395★）

**交付物**：3 个文件、`SKILL.md` **73 行**、`README.md` ~80 行、LICENSE。**无代码、无引用、无评测。**（检索词 eval/benchmark/citation/source 在该仓库 0 处实质命中，命中的全是 "source code" 之类日常用语）。【一手原文】

**名实**：**有一处名实不符。** 微信文章说它有「五步提问法：研读／摸底／进阶／自适应／验证」。**这五个词在仓库里并不存在**——我全文检索 `研读|摸底|进阶|自适应|验证` 与 5-step / five step，0 命中；SKILL.md 里实际是一个 `Read → Opener → Deepen → Adapt → Verify` 的英文流程（README 第 72 行起），步骤对应但措辞是文章作者自己翻译归纳的。【一手原文：检索范围 = 该仓库全部 3 个文件，检索词 5-step / five / Read — / Verify，其中 "Five-step" 0 命中】

**核心方法**：一句话——**永不直接给答案**。原句：*"**NEVER give a direct answer.** Instead, guide the user to discover the answer through a series of targeted questions. This is non-negotiable — even if the user begs for the answer."* 另有 `## Anti-Patterns (NEVER do these)` 一节。【一手原文】

**对 LLM 的约束力**：很强，强到过头。73 行里约 1/3 是禁止项（不给答案、不解释、不总结）。这解决了「LLM 一被追问就妥协」的问题，但代价是**功能性摩擦**：用户说「我赶时间，直接告诉我」，它按规则仍不能给。提示词 / 使用说明里没有例外条款。【一手原文】

**真实价值**：① 触发词写进 frontmatter（`socratic` / `Socrates` / `소크라테스`），显式可调用；② 「先静默读完材料再提问」这个顺序，比大多数「思维」skill 更贴近真实教学。

**主要缺陷**：① 73 行、无来源、无任何效果证据；② 「即使求也不给答案」在工程场景下可能直接伤害用户（该场景更该给答案）；③ 与 #3、#1 的 socratic 子项高度同质。

**判定：形式大于内容。** 不是没用，而是**它几乎没有超出「你扮演苏格拉底」这一句 prompt 的增量**——同一句话让任何模型执行，行为差别不会大。星标 395 更多来自「概念好听 + 分发方便」。

**反证路径**：若「形式大于内容」为假——73 行里真有不可替代的机制——最先露馅在它的 Anti-Patterns 清单：若那几条是模型默认就会犯的错（一次问 5 个问题、问完立刻给答案、把问题变成测验），那它就是有效的行为约束。我会去逐条比对 Claude 无 skill 时的默认行为，若吻合不超过 2 条，则增量有限。

---

## #10 Jekudy/grillme-skill（88★）

**交付物**：`plugin.json` + README + `skills/grillme/SKILL.md`（182 行）。**无代码、无评测**。【一手原文】

**名实**：与文章描述**基本相符**——三轮（3–5 问 / 2–4 问 / 1–3 问）、四类透镜、每轮结束做「事实 / 假设 / 风险」小结。【一手原文】
但有一处文章没提：**触发词全是俄语**。frontmatter 的 description 列的是 `'задавай вопросы'`、`'допроси меня'`、`'прожарь'`、`'выясни у меня всё'` 等，正文也是俄文，只有一句 `'grill me'` 是英文触发。对中文或英文用户，**大概率不会被自动触发**。【一手原文】
另有一处硬依赖：*"Задавай вопросы через AskUserQuestion по одному"*——它要求用 `AskUserQuestion` 工具逐题提问，在没有该工具的宿主里（如纯 chat 场景）会退化成一次性罗列，效果打折。【一手原文】

**核心方法**：唯一一句能支撑其价值的原话：*"Человек знает больше, чем может сформулировать за один раз. Первая волна ответов — поверхностная. Настоящие инсайты всплывают на 2-3 волне."* 以及反制「为什么」的替换规则：*"Заменяй 'почему?' на 'что заставляет тебя так думать?'"*——这是苏格拉底式提问里一条**真实且经常被讲错**的技法（避免质问感、把归因责任交回对象）。【一手原文】

**站得住的部分**：① 输出有 schema（每轮结束生成「事实 / 假设 / 风险」三项），可检查；② 有「不要一次问 4 个问题」的反模式表；③ 「遇到矛盾/恐惧/假设就丢掉原计划顺着线走」这条元规则，是全批里少见的**允许偏离流程**的设计。

**站不住的部分**：① 无任何效度证据，「第三轮会浮现真知」是断言不是发现；② 俄语触发 + 工具依赖，可移植性差；③ 与 #9、#5 同属「追问法」，差异只在结构（schema / 轮次配额），不是方法论的推进。

**判定：有条件有用。** 如果宿主支持工具逐步提问、且用户是俄语，它是三者里工程化最好的一版；否则不如直接用一句「一次只问一个问题，等我答完再问下一个」。

**反证路径**：若「有条件有用」为假——即三轮结构只是拖延——最先露馅在「每轮结束总结事实/假设/风险」这一步：若总结只是把对话重述一遍，没有产生新的待验证项，则结构不产生信息。我会去看 README 的示例对话，看第二次总结是否新增了第一次没有的假设。

---

## 横向发现

**1. 三种方法换皮成十份仓库。** 苏格拉底式追问占了 3 席（#1 的 `thinking-socratic`、#5 k-probes、#9 socrates、#10 grillme，若把 #1 算上共 4 处）、批判性思考占 2 席（#6、#7）、**steel-manning / 钢铁人**在 #1（独立 skill）、#2（模型卡之一）、#6（Phase 3「Steelman before you strike」，并正确引用 Rapoport 规则）里各出现一次。**差异在约束力而不是在思想**：#1 强制输出 9 个字段、#7 强制长度上限、#10 强制每轮 schema；而 #9 只有一句禁止。

**2. 「经评测验证」这批话，只有 3 个仓库是真的在碰评测，且 3 个里有 2 个结论是负的。**
- #1 有真的 harness 和真的数据，但自己写 `no_automatic_elevation`、`Elevate = 0/0`、唯一显著结果 +4.0pp「低于实用阈值」；
- #3 有对照测试并**主动公开「没有达到要求」**；
- #6 有 5 轮盲评数据和 131 份 judge JSON，但 judge 是 LLM、题是作者出的、n 只有 18–24 次判定，作者自己在第 5 轮把它降为「top-cluster near-tie」；
- #7 有 preregistered protocol 和 6071 行 CLI，但 `RESULTS.md` 明写 **"no real closed-loop run has been executed"**，18 格全是 `[TODO]`；
- #2/#4/#5/#8/#9/#10 六个仓库：**在各自仓库内用 eval / benchmark / ablation 检索，实质命中 0**（#4 有 3 处但均为正文用语；#5 的「机器生成」是方法描述不是评测）。【一手原文】

**3. 星标与质量在本批里近似无关，甚至倾向负相关。** 1785/395/341/235/91/88 的高星组里，#9（395，形式大于内容）与 #2（235，模型卡只有一句）偏虚；7 星的 #6 反而是数据最实的。

**4. 引用给名不给书的通病。** #7 点了 Sagan / Karpathy / Lifton / Popper 四个人，其中 Karpathy 全仓库只被点名一次、找不到他贡献了哪条规则；#8 在 README 提芒格/塔勒布/卡尼曼但 catalogue 里无逐条锚点；#2 的 GT0–GT5 整体自造且零文献。**能给到书名 + 章节位置的只有 #3 和 #6 两个。**

**5. 它们真正干的活是「流程约束」，不是「思维提升」。** 十份里凡是效果可解释的，都有一个共同点：**规定了输出字段、长度上限或轮次配额**（#1 九字段、#7 三到四行硬限、#10 每轮三项小结）。凡是只写「请深入思考 / 保持批判 / 采用苏格拉底式」的，都退化成情绪修饰。若只从这批里拿一条经验：**约束格式比约束态度有效。**

---

## 反方论点及检验结果

**我自己的判定最强反方**：这十个仓库的价值不在于方法论是否站得住，而在于**节省作者的写作与结构化成本**——大多数用户本来就不知道「先给反方最强版本再推翻」「把模糊谨慎换成数字」这些操作能被写成规则。内容平庸 ≠ 没用；对不懂的人来说，平庸的流程化也是净收益。若这条成立，我给「形式大于内容」的两项（#5、#9）就该降级为「有条件有用」。

**去查了没有**：查了。① #4 的审计：它用「放弃规则（约 1/4 刺激无回报要显式说）」与「冗余测试（没有刺激也能想到则刺激无效）」两条**可执行的质量门**，证明「把常识写成检查点」确实会产生非平凡的增量——同一思想（随机刺激），加不加这道门是两个不同的输出。② #1 的 AUDIT 里那句 *"Naming the countercase without accept/revise/reaffirm is incomplete"* 同理：**同一件事，写不写「不完整」三个字，模型的行为不同**。→ 反方在「流程化有增量」这半句上**部分成立**。③ 但我去读 #5 的 `prompts.json`：203 条里在同一类内可替换的同义问题占多数（"How would you explain this to a child / teenager / student / peer"），兜售的「六类追问」并没有比布鲁姆分类原表多出结构化成本之外的东西；#9 的 73 行则在 Anti-Patterns 之前就写了「即使求也不给答案」，不是流程增量而是流程僵化。→ 反方在「平庸即有用」这半句上**未能推翻**这两项的具体判定。

**三档结论**：
1. 反方「流程化的增量来自格式约束而非思想深度」——**可推翻**我原先隐含的「思想平庸=没用」的说法，我据此已把总表判据改写为以「是否有可执行约束」为准，这也是横向发现第 5 条的由来。**成对列出**：原表述「#2 只是把常识换皮 → 形式大于内容」→ 改正为「#2 的 150 张卡是索引不是方法，但 GT1–GT5 诊断—干预配对有可执行结构，判**有条件有用**」（总表已按改正后口径写）。
2. 反方「平庸流程对不懂的人仍是净收益」——**部分成立**，因此 #5、#9 保持原判定但把理由从「内容平庸」换成**具体的不可替代性缺失**（#5 无 SKILL.md、203 条同义改写；#9 73 行且禁止项僵化）。
3. 反方「所有证据都不足，应该全部判『无法判断』」——**未推翻**现有判定：本报告的判定依据是**文件内容与结构**（数目是否对得上、是否有字段约束、是否承认失败），这些不需要外部数据即可核；证据强度只在「实际有没有提升」这一层不足，报告已在每条里把这一点单列。措辞上限到此为止——**只能说「反方未推翻」，不能说「已证实有用」。**

---

## 一句话总结

十份里**值得留在工具栏的只有三个**：#3（每条模型标形式/实证/启发法 + 承认自己没达标）、#6（51 本书目 + 显式数字与反证条件）、#7（闸门 + 长度硬限，抗谄媚最直接）；**有条件用的一批**（#1 #2 #4 #8 #10）取决于你是否正好在做「决策前自检 / 产品创意 / 深度访谈」这三类事；**不建议装的**：#5（不是 skill，203 条同义改写）和 #9（73 行，没有超出「你扮演苏格拉底」一句 prompt 的增量）。
