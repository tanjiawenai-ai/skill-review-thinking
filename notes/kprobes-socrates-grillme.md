# 第4组逐字通读笔记：k-probes / socrates / grillme

总文件数 N=12（非目录型文本文件全计，含隐藏文件），实读 M=12，合计行数 **1044 行**（`wc -l` 实测三仓库求和）。

## 0. 文件清单与计数（实测，`find -type f | wc -l`）
| # | 文件 | 行数 | 说明 |
|---|------|------|------|
| 1 | paulbricman-k-probes/README.md | 2 | 只有标题+一个链接 |
| 2 | paulbricman-k-probes/LICENSE | 373 | MPL-2.0 |
| 3 | paulbricman-k-probes/prompts.json | 203 条 | 六类 JSON |
| 4 | paulbricman-k-probes/dialogue.py | 21 | 随机出题脚本 |
| 5 | paulbricman-k-probes/.github/FUNDING.yml | 1 | `github: paulbricman` |
| 6 | bevibing-socrates-skill/SKILL.md | 73 | 有 frontmatter |
| 7 | bevibing-socrates-skill/README.md | 88 | MIT，三种装法 |
| 8 | bevibing-socrates-skill/LICENSE | 21 | MIT，RoundTable02 |
| 9 | Jekudy-grillme-skill/plugin.json | 9 | Claude Code plugin 清单 |
| 10 | Jekudy-grillme-skill/.claude-plugin/marketplace.json | 14 | marketplace 定义 |
| 11 | Jekudy-grillme-skill/README.md | 44 | 俄/英触发词、Wave 概述 |
| 12 | Jekudy-grillme-skill/skills/grillme/SKILL.md | 182 | 有 frontmatter，俄语 |

任务描述说 k-probes 4 个文件、grillme 3 个文件——实测多出两个隐藏文件（`FUNDING.yml`、`.claude-plugin/marketplace.json`）。按「不许把部分说成全部」，此处以实测 12 为准。
另：grillme **仓库内无 LICENSE 文件**（`ls Jekudy-grillme-skill/LICENSE` → No such file），尽管 README L44 写 MIT。

## 1. k-probes（paulbricman-k-probes）

### 1.1 README.md 全文只有 2 行，无安装说明
```
1 # K-Probes
2 Learn more by reading [the official write-up](https://paulbricman.com/thoughtware/k-probes).
```
没有安装步骤、没有用法示例、没有 frontmatter。仓库本身不含任何 Agent Skill 清单。

### 1.2 prompts.json 六类计数（实测）
Remember 29 / Understand 54 / Apply 30 / Analyze 29 / Evaluate 30 / Create 31 = **203**。
注意：`dialogue.py` 第 6-13 行把六类权重硬写成每类 10，与真实条数（29/54/30/29/30/31）不符。

### 1.3 完全重复（逐字相同）实测 2 组
- Evaluate：`What would happen if this was false?` 出现 2 次（第 11 条、第 16 条）
- Create：`How can this be adapted?` 出现 2 次（第 11 条、第 16 条）
全库唯一字符串 = 201。

### 1.4 类内同义句逐类统计（人工逐条比对 203 条后手工聚类，非脚本）
统计口径：同一类内「只换了宾语／名词／视角词，问的是同一个认知动作」，算同义。给出原文。

**Remember（29 条）→ 合并后 21 个不同问题，同义冗余 8 条**
- 簇1「给例子」2 条：#10 `What's an example of this?` = #14 `What's an instance of this?` → 冗余 1
- 簇2「下定义」2 条：#21 `How would you define this?` = #25 `What is the definition of this?` = #23 `How would you characterize this?` → 实为 3 条换词，冗余 2
- 簇3「隶属领域/框架」2 条：#3 `What field is this part of?` ≈ #4 `What conceptual framework is this part of?` → 冗余 1
- 簇4「来源/提议者」3 条：#2 `Who suggested this?` / #5 `When was this suggested?` / #9 `In what context was this suggested?` 句式同源，但问的是人/时/境，保留 → 冗余 0（仅记模板化）
- 簇5「事实」2 条：#15 `What are some facts related to this?` ≈ #24 `What are the basic facts of this?` → 冗余 1
- 簇6「相关概念」2 条：#17 `What other concepts are related to this?` ≈ #18 `How does this relate to other topics?` → 冗余 1
- 簇7「时间演化」2 条：#7 `How does the history of this look like?` ≈ #8 `How did this develop over time?` → 冗余 1
- 簇8「可观察/可图示」2 条：#11 `How can this be illustrated?` ≈ #12 `Where can this be observed?` → 冗余 1（近似，算 1）
- 小结：29 条中约 8 条是同义换词。

**Understand（54 条）→ 同义冗余约 17 条**
- 簇1 四级受众 4 条：#4 `...to a child?` / #5 `...to a teenager?` / #6 `...to a student?` / #7 `...to a peer?` → 冗余 3（这正是任务举例的那组）
- 簇2「重要性」4 条：#35 `Why is this important?` / #36 `Why is this meaningful?` / #37 `Why is this relevant?` / #39 `Why is this studied?` → 冗余 3
- 簇3「归类」2 条：#8 `What category does this fall under?` ≈ #9 `How can you classify this?` → 冗余 1
- 簇4「与相关概念比较」6 条：#24 `How does this compare to related notions?` / #25 `...different to...` / #26 `...similar to...` / #27 `...relate to...` / #28 `...interact with...` / #29 `...fit with other notions?` → 同一模板换介词，冗余 5
- 簇5「本质/要点」4 条：#16 `What's the essence of this?` / #17 `What are the key ideas behind this?` / #18 `What are the key takeaways of this?` / #21 `What are the main points of this?` → 冗余 3
- 簇6「复述」2 条：#1 `How would you rephrase this?` ≈ #3 `How would you summarize this?` → 冗余 1
- 簇7「类比」2 条：#30 `What would be an analogy for this?` ≈ #31 `What is this analogous to?` → 冗余 1
- 簇8「因果/来源」7 条（#48 `Why does this occur?`、#49 `What is the cause of this?`、#50 `What is the source of this?`、#51 `What is this a consequence of?`、#52 `Why is this the case?`、#53 `Why does this exist?`、#54 `Why is this a thing?`）→ 近似同义，冗余约 4（保守）
- 簇9「蕴含/推论」2 条：#41 `What does this imply?` ≈ #42 `What follows from this?` → 冗余 1
- 小结：54 条中约 22 条落在上述簇内，同义冗余约 17～19 条（保守取 17）。

**Apply（30 条）→ 同义冗余约 17 条（冗余率最高的一类）**
- 簇1「怎么用」12 条：#1 `How can this be applied?` / #3 `What are some applications of this?` / #6 `How could this be put into practice?` / #7 `How can this be leveraged?` / #8 `How can this be harnessed?` / #9 `How can this be made practical?` / #10 `How can you make the most of this?` / #11 `How can you take advantage of this?` / #12 `How can you best use this?` / #13 `...in a professional setting?` / #14 `...in a personal setting?` / #28 `How can this be applied in a new domain?` → 只有 #13/#14 的设置替换有区分度，其余 10 条同义 → 冗余 10
- 簇2「对谁有用」4 条：#4 `How can this be helpful?` / #5 `Who can benefit from this?` / #15 `How can this help people?` / #16 `How could this be of use to others?` → 冗余 3
- 簇3「能解决什么问题」2 条：#25 `What problems can this solve?` ≈ #26 `What issues can this help with?` → 冗余 1
- 簇4「新领域」6 条：#19 `How could this be applied to other domains?` / #17 `What are some unexpected application domains for this?` / #20 `What are some unique areas where this can be applied?` / #21 `How might this be used in new areas?` / #23 `How might this apply to new domains?` / #27 `What can this do in other domains?` → 冗余 5
- 簇5「未来」2 条：#18 `What's next?` ≈ #22 `What is the future of this?` → 冗余 1（近似）
- 有独立区分度的仅约 8-9 条：#2 影响、#13/#14 场景、#17/#20 意外领域、#24、#29 全球格局、#30 前置条件、#25。
- 小结：同义冗余 17 条（保守），30 条 → 剩约 13 个不同认知动作。

**Analyze（29 条）→ 同义冗余约 13 条**
- 簇「构件」9 条：#1 `What are the components of this?` / #2 `What's the structure of this?` / #3 `How can this be split into parts?` / #9 `How can this be deconstructed?` / #4 `How do the components of this relate to each other?` / #6 `...interact?` / #7 `What role do the components...play?` / #8 `...interconnected?` / #11 `...integrated?` / #5 `...different?` → #1/#2/#3/#9 四条近义（冗余 3）；#4/#6/#7/#8/#11 五条同模板只换末尾谓语（冗余 4）→ 合计 7
- 簇「动态变化」6 条：#13 `How does this emerge?` / #14 `...evolve?` / #15 `...change?` / #16 `...become coherent?` / #17 `How does this work as a whole?` / #12 `How could this be analyzed in more depth?` → #14≈#15（冗余 1），#13/#16 近似（冗余 1），#12 是元问题（空转）→ 约 3
- 簇「换学科视角」6 条：#24 physics / #25 economics / #26 philosophy / #27 mathematics / #28 biology / #29 psychology → 这是真正有区分度的参数化（换学科确实换答案），但同属「视角」直方；算模板化 5、不当冗余扣分
- 簇「当成 X 来看」6 条：#18 process / #19 system / #20 ecosystem / #21 organism / #22 experience / #23 space → 同模板换名词，冗余 5
- 小结：保守同义冗余约 13 条。

**Evaluate（30 条）→ 同义冗余约 9 条**
- 逐字重复 1 组：#11 = #16 `What would happen if this was false?` → 冗余 1
- 簇「证据」3 条：#7 `What evidence supports this?` / #9 `What evidence contradicts this?` / #20 `How could you verify this?` → #9 与 #7 是正反两问（保留），#20 与 #2 test、#3 measured 近义 → 冗余 2
- 簇「测量/检验」4 条：#2 `How can you test this?` / #3 `How can this be measured?` / #18 `How would you assess this?` / #1 `How can you evaluate this?` → 冗余 3
- 簇「别的视角」3 条：#10 `How would different people view this?` / #13 `What are some different perspectives on this?` / #15 `What's another way to look at this?` → 冗余 2
- 簇「论证/推理来源」2 条：#12 `How do you know this?` ≈ #25 `What's the train of thought behind this?` → 冗余 1
- 有区分度的：#5 假设、#6 偏见、#8 反方论证、#17 反驳、#28 替代方案、#29 常识、#21、#23 `When does this hold?`、#24、#26/#27、#30
- 小结：同义冗余约 9 条。

**Create（31 条）→ 同义冗余约 11 条**
- 逐字重复 1 组：#11 = #16 `How can this be adapted?` → 冗余 1
- 簇「可视化/表达」6 条：#1 `How would you communicate this visually?` / #2 `How would you visualize this?` / #3 `How would you represent this?` / #4 `How can this be conveyed effectively?` / #24 `How could you best express this?` / #7 `...more tangible?` → 冗余 5
- 簇「改造动作」5 条：#12 `How can this be modified?` / #13 `How can this be expanded?` / #14 `...translated?` / #15 `...formalized?` / #17 `...manipulated?` → 同模板换动词，冗余 4
- 簇「基于此造东西」2 条：#8 `design` ≈ #9 `construct` → 冗余 1
- 有区分度的：#5 体验、#6 叙事、#10 换路径取得、#18 改进点、#19 灵感源、#20 怎么教、#22 引出的新问题、#25 缺失、#26 未探索维度、#27/#28 元层面、#31 剧情转折
- 小结：同义冗余约 11 条。

### 1.5 203 条 → 去重后可剩多少
冗余合计（保守）：Remember 8 + Understand 17 + Apply 17 + Analyze 13 + Evaluate 9 + Create 11 = **75 条**。
203 − 75 = **约 128 条不同问题**（区间 120–132，取决于把「换学科视角」「换受众」算不算区分度）。
若再按「同一个认知动作只留一条最优表达」从严压缩，六类合计可压到 **60-70 条**仍不丢信息；即约 1/3 条目是同义换词的水分。

### 1.6 六类 == 布鲁姆六层？逐名比对
布鲁姆（修订版，Anderson & Krathwohl 2001）六层：Remember（记忆）→ Understand（理解）→ Apply（应用）→ Analyze（分析）→ Evaluate（评价）→ Create（创造）。
`prompts.json` 的 6 个 key 实测为：`Remember, Understand, Apply, Analyze, Evaluate, Create` —— **六名逐一相同、顺序也相同**，是布鲁姆修订版的逐字照搬（非旧版知识/领会/运用）。
佐证：`dialogue.py` 第 6-13 行字典顺序同上；文件里检索 `Bloom` / `bloom` / `taxonomy` 三个词，全部文件 0 命中（README 只有 2 行）。所以是「结构上就是布鲁姆」，但作者从未在仓库里写下 "Bloom" 一词。
但内容并非严格按层分配：如 Understand 类里混入 `What can you conclude from this?`（#32，实为推断）、`What does this all mean?`（#34），Analyze 类里混入 `How could this be analyzed in more depth?`（#12，元问题空转）。分层是标签，不是校验过的边界。

### 1.7 dialogue.py 全文逻辑（21 行，逐行）
- L1-2 `import json` / `import random`：仅两个标准库。
- L4 `prompts = json.load(open('prompts.json'))`：**相对路径硬编码**，必须在仓库目录下运行，否则 FileNotFoundError。
- L6-13 `configuration = {"Remember":10,"Understand":10,"Apply":10,"Analyze":10,"Evaluate":10,"Create":10}`：权重字典，六类各 10 → 实际等价于均匀抽样。**与真实条数 29/54/30/29/30/31 不符**，即权重字段是摆设；同时也意味着 Understand（54 条）被抽中的概率远低于 Apply（30 条），抽样分布是内容加权的，不是类别加权。
- L15 `while True:`：无限循环。
- L16 `input()`：阻塞等回车（无提示文本），回车一次出一题。
- L18 `random.choices(keys, weights=values)[0]`：按权重抽一个类。
- L19 `random.choice(prompts[cat])`：该类内再均匀抽一条。
- L21 `print('\n' + sample_prompt)`：打印，**无去重、无记忆**，同一题可连续重复出现。
- 全部 21 行，无函数、无 CLI 参数、无 `if __name__`、无输出格式、无状态。
功能实质 = 一个 21 行的「回车换一道随机问题」小玩具；没有任何提示词模板拼接（不把用户材料塞进问题），所以问题里的 "this" 无指代对象，必须靠人自己脑补。

### 1.8 k-probes 能否作为 Agent Skill 安装
- 检查 `ls -a`：目录下只有 `.github/ LICENSE README.md dialogue.py prompts.json`，**没有 SKILL.md**（`ls SKILL.md | wc -l` = 0）。
- 因此 **没有 frontmatter**（无 name/description），不满足 Agent Skills 结构要求。
## 2. bevibing-socrates-skill（SKILL.md 73 行 + README 88 行 + LICENSE 21 行）

### 2.1 SKILL.md 73 行逐行作用
| 行 | 原文要点 | 作用 |
|---|---|---|
| 1 | `---` | YAML frontmatter 开始 |
| 2 | `name: socrates` | 技能标识名 |
| 3 | `description: "Socratic method teaching skill... TRIGGER when: ... 'socratic','Socrates','소크라테스'... Respond in the user's language."` | 触发条件+能力声明，**单行极长**，同时承担路由与语言规则 |
| 4 | `---` | frontmatter 结束 |
| 5 | 空行 | — |
| 6 | `# Socratic Method Teaching` | 标题 |
| 7 | 空行 | — |
| 8 | `## Core Rule (ABSOLUTE)` | 最高优先规则小节 |
| 9 | 空行 | — |
| 10 | `**NEVER give a direct answer.** ... non-negotiable — even if the user begs for the answer.` | **核心禁令**，即「即使求也不给答案」的原文位置 |
| 11 | 空行 | — |
| 12 | `## Workflow` | 流程总节 |
| 13 | 空行 | — |
| 14 | `### 1. Understand the subject` | 步骤1 标题 |
| 15 | 空行 | — |
| 16 | `- Read the relevant files, code, documents, or resources the user is asking about.` | 具体做法：先读材料 |
| 17 | `- Build internal understanding of the topic, but do NOT share it directly.` | 做法+禁令：不许直接说出理解 |
| 18 | 空行 | — |
| 19 | `### 2. Assess the user's current understanding` | 步骤2 标题 |
| 20 | 空行 | — |
| 21 | `Ask an opening question to gauge where the user stands:` | 做法说明 |
| 22 | 空行 | — |
| 23-26 | 代码块 2 条示例问句（`fetchData` / `core argument`） | 示例：开场问题模板 |
| 27 | 空行 | — |
| 28 | `### 3. Guide through progressive questioning` | 步骤3 标题 |
| 29 | 空行 | — |
| 30 | `Use these question types, escalating from simple to complex:` | 做法说明 |
| 31 | 空行 | — |
| 32-33 | 表头 `Type / Purpose / Example` | 表格结构 |
| 34 | Clarifying — 表层假设 — "what reasoning led you…" | 提问类型1+示例 |
| 35 | Probing — 深挖 — "if Y didn't exist?" | 类型2 |
| 36 | Connecting — 连接概念 — "relates to Z?" | 类型3 |
| 37 | Counter — 挑战 — "what if it's B instead of A?" | 类型4 |
| 38 | Hypothetical — 推演 — "went to production…" | 类型5 |
| 39 | 空行 | — |
| 40 | `### 4. Respond to user answers` | 步骤4 标题 |
| 41 | 空行 | — |
| 42 | 对方向+肯定后加深："Good perspective. Now let's take it one step further..." | 分支1 做法 |
| 43 | 方向错 → **Do NOT correct**，用问题暴露矛盾 | 分支2 做法（含禁令） |
| 44 | 说"我不知道" → 拆分小问题 | 分支3 做法 |
| 45 | 直接要答案 → 坚定转向 | 分支4 做法，与 L10 呼应 |
| 46 | 空行 | — |
| 47 | `### 5. Confirm understanding` | 步骤5 标题 |
| 48 | 空行 | — |
| 49 | `When the user arrives at the answer, ask them to summarize:` | 做法说明 |
| 50 | 空行 | — |
| 51-53 | 代码块 "Could you summarize what we've discussed so far?" | 收尾模板句 |
| 54 | 空行 | — |
| 55 | `## Language Rule` | 语言小节 |
| 56 | 空行 | — |
| 57 | `Detect and match the user's language. Always mirror the language the user writes in.` | 语言规则 |
| 58 | 空行 | — |
| 59 | `## Anti-Patterns (NEVER do these)` | 反模式小节 |
| 60 | 空行 | — |
| 61 | `- Stating the answer then asking "do you understand?"` | 禁止项1 |
| 62 | `- Giving hints so obvious they are effectively answers` | 禁止项2 |
| 63 | `- Explaining a concept then asking a rhetorical question` | 禁止项3 |
| 64 | `- Saying "the answer is X, but let me ask you why"` | 禁止项4 |
| 65 | `- Giving up and providing the answer after a few failed attempts` | 禁止项5 |
| 66 | 空行 | — |
| 67 | `## Ending the Session` | 结束小节 |
| 68 | 空行 | — |
| 69 | `When the user demonstrates clear understanding:` | 触发条件 |
| 70 | `1. Congratulate briefly` | 结束动作1 |
| 71 | `2. Suggest one follow-up question they could explore on their own` | 结束动作2 |
| 72 | `3. Offer to continue the Socratic dialogue on a related topic` | 结束动作3 |
| 73 | 空行（文件末尾） | — |

### 2.2 统计：禁止 vs 具体做法
- 「禁止做什么」：L10 核心禁令 1 条 + L17 半条（do NOT share）+ L43（Do NOT correct）+ L59-65 反模式 5 条 = **约 7-8 条禁令**，其中反模式段（L59-65）独立成块 6 行。
- 「具体怎么做」：L16、L21、L23-26 示例、L34-38 五类提问+5 个例句、L42-45 四个分支、L49-53 收尾、L57 语言、L70-72 结束动作 = **约 11-12 条可执行做法**（`grep -c '^- '` = 11 个 bullet）。
- 比例约 1:1.5，做法略多于禁令。判定：不是纯禁令清单，但 73 行里真正可操作的「问句生成规则」只有 5 类提问 + 4 个分支，其余是包装。

### 2.3 「五步提问法」的五个步骤名：研读/摸底/进阶/自适应/验证 —— 逐词检索结果
在 SKILL.md 检索：`研读` 0 命中、`摸底` 0 命中、`进阶` 0 命中、`自适应` 0 命中、`验证` 0 命中、`五步` 0 命中。
在 README.md 检索：同样 `研读/摸底/进阶/自适应/验证` **全部 0 命中**。
结论：这五个中文步骤名**不来自这两个文件**，是外部（二手介绍/评分表）的转写。
文件里实际的五步是 `### 1. Understand the subject`(L14) / `2. Assess...`(L19) / `3. Guide through progressive questioning`(L28) / `4. Respond to user answers`(L40) / `5. Confirm understanding`(L47) —— 注意第 5 步是 **Confirm（确认）**，不是「验证」；第 4 步是 **Respond（回应）**，不是「自适应」。
另：README.md L70-76 里作者自己写了一个「5-step」列表，措辞也不同：`Read / Assess / Guide / Adapt / Confirm`（README L72-76）。逐词检索 `Adapt`：SKILL.md **0 命中**、README.md 1 命中（L75）。即「自适应/Adapt」只存在于 README 的二手概述里，SKILL.md 正文并无 Adapt 步骤。
「即使求也不给答案」原文：**SKILL.md 第 10 行** `This is non-negotiable — even if the user begs for the answer.`；README L80 有对应中文意译本 `The agent **never** gives a direct answer — even if you ask for one.`

### 2.4 socrates README.md（88 行）要点
L11 `npx skills add RoundTable02/socrates-skill`；L20 `claude install-skill ...`；L26 手动 git clone 到 `~/.claude/skills/socrates` —— 三种安装方式齐全，符合 Agent Skills 惯例。
L48-52 触发词表：`Socrates` / `socratic` / `소크라테스`（韩语），与 SKILL.md L3 一致。
L70-76 「5-step questioning workflow」= Read/Assess/Guide/Adapt/Confirm，与 SKILL.md 的 Understand/Assess/Guide/Respond/Confirm 不同名。
L86-88 License: MIT。

## 3. Jekudy-grillme-skill（plugin.json 9 行 + marketplace.json 14 行 + README 44 行 + SKILL.md 182 行）

### 3.1 结构
- `plugin.json`：name `grillme`、version 1.0.0、description「Socratic deep interview skill — structured questioning waves…」、author Jekudy。**无 license 字段**（但 README L44 写 MIT，仓库内无 LICENSE 文件——`find` 实测 4 个文件里没有 LICENSE）。
- `.claude-plugin/marketplace.json`：marketplace 名 `grillme-marketplace`，含 1 个 plugin 条目，`source: "./"`。
- 判定：这是 **Claude Code plugin** 形态（plugin.json + marketplace），不是裸 Agent Skill；SKILL.md 在 `skills/grillme/` 下，**有 frontmatter**（L1-4）。

### 3.2 三轮配额（SKILL.md 原文 L54-58）
```
### Правила волн
- **Волна 1** (3-5 вопросов): базовые — цели, контекст, ограничения
- **Волна 2** (2-4 вопроса): уточнения — edge cases, конфликты, зависимости
- **Волна 3+** (1-3 вопроса): глубокие — противоречия, непокрытые сценарии, implicit assumptions
```
第 3 轮是 `Волна 3+`（可继续），且 L133 `10-15 вопросов — нормально. 20 — тоже`。

### 3.3 四类透镜（L73-112，原文表头）
- `### Стратегические`（L75）：Негативное пространство / Стейкхолдеры / Альтернативы отвергнутые / Opportunity cost / Уровень уверенности —— **5 个**
- `### Системные`（L85）：Зависимости / Каскадные эффекты / Конфликт горизонтов / Петли обратной связи —— **4 个**
- `### Психологические`（L94）：Чьё желание / Избегание / Вторичная выгода / Фантазия vs план / Исторический паттерн —— **5 个**
- `### Челленджи (Devil's Advocate)`（L104）：Pre-mortem / Инверсия / Kill criterion / Минимальная версия / Laddering (зачем?) —— **5 个**
合计 **19 个透镜**，四类。每行三列：`Линза | Что ищет | Как становится вопросом`（都有例句）。

### 3.4 每轮小结 schema（L60-71 + L144-166 原文）
中间小结（L62-71）：
```
**Обязательные секции (всегда):**
- **Что понял** — 3-5 bullet points ключевых фактов
- **Допущения** — что принято за истину, но не проверено (помечай: проверено / предположение)
- **Риски → Вопросы** — каждый риск превращается в конкретный вопрос следующей волны
```
最终小结（L146-166）：
```
## Собранная картина: [тема]
### Ключевые факты
### Решения и предпочтения
### Допущения (проверено / не проверено)
### Риски и митигация
  - Риск: [описание] → Митигация: [что делать]
### Открытые вопросы
### Следующий шаг
```

### 3.5 触发词完整列表（SKILL.md L3，全俄语+英语）
`'grillme'`, `'задавай вопросы'`, `'задай вопросы'`, `'допроси меня'`, `'хочу проработать тему'`, `'помоги разобраться через вопросы'`, `'вопросы?'`, `'нужна полная картина'`, `'выясни у меня всё'`, `'интервью'`, `'расспроси меня'`, `'grill me'`, `'вытащи из меня'`, `'прожарь'` —— 共 **14 个**，其中 2 个英文（grillme、grill me），**12 个俄语**，**0 个中文**。
README L28-30 另列 5 个（`/grillme`、`задавай вопросы`/`grill me`/`допроси меня`、`интервью`/`расспроси меня`/`вопросы?`）。两处列表不完全一致（README 有 `/grillme` 斜杠命令，SKILL.md 无）。

### 3.6 是否硬依赖 AskUserQuestion —— 是
`grep -n AskUserQuestion` 命中 **3 行**：L44 `Задавай вопросы через AskUserQuestion по одному`（每问必须走 AskUserQuestion）、L137 覆盖检查「спроси через AskUserQuestion」、L173 反模式表「4 вопроса за раз в одном AskUserQuestion → По одному вопросу за вызов」。
并且 L45-47 规定每个问题必须有 `2-4 个 options + Other`、`header ≤12 字符` —— 这是 AskUserQuestion 的工具签名。**在无 AskUserQuestion 的宿主（如多数非 Claude Code 环境）里，SKILL.md 的主流程无法按原文执行**，属于硬依赖。

### 3.7 grillme 其他值得记的点
- L8-10 明确「Структура — инструмент, не цель」（结构是工具不是目标），是本仓库少见的反教条条款。
- L20-22 三条 Socratic 原则：把「почему?」换成「что заставляет тебя так думать?」；找例外；不给答案。
- L114-124 五条「域→推荐透镜」映射；L126-133 停止条件；L168-182 「Типичные ошибки」11 行反模式表，每条都有「错误→正确做法」两列，是三个仓库里唯一带系统化反模式表的。
- README L36-38 的 Wave 配额与 SKILL.md L56-58 一致（3-5 / 2-4 / 1-3），但 README 的 Wave 3 只写 `contradictions, implicit assumptions, blind spots`，SKILL.md 写 `противоречия, непокрытые сценарии, implicit assumptions` —— 第二项是「未覆盖场景」vs「盲点」，两处措辞不一致。

## 4. 三个仓库各一句话判定

**k-probes：形式大于内容。**
203 条里约 75 条是同义换词（Apply 类 30 条只剩 13 个不同认知动作），README 仅 2 行、无 SKILL.md 无 frontmatter，`dialogue.py` 21 行且权重 10/10 与真实条数不符；唯一价值是「六类=布鲁姆修订版六层」这个骨架可直接借用。

**socrates-skill：确实有用（轻量）。**
73 行 SKILL.md 结构合规（frontmatter L1-4、触发词 L3、5 步流程、4 个应答分支 L42-45、5 条反模式 L61-65），三种安装方式齐全；但「研读/摸底/进阶/自适应/验证」五个步骤名在 SKILL.md 与 README 里全部 0 命中，是外部转写，「自适应(Adapt)」只在 README L75 出现一次，正文没有。

**grillme-skill：有条件有用。**
182 行是三者中最工程的（19 个透镜分 4 类、每轮小结 schema、11 行反模式表、覆盖检查回路），但**硬依赖 AskUserQuestion**（L44/L137/L173），且触发词 14 个里 12 个是俄语、0 个中文，非 Claude Code 宿主或中文用户基本触发不到。

## 5. 已读文件清单与计数
- 总文件数 N = 12
- 实读 M = 12（全部 `cat -n` 或 `file_read` 全文读完，prompts.json 203 条逐条导出到 /tmp/prompts_dump.txt 后逐条阅读并人工聚类）
- 合计行数 = 1044 行 + 203 条 JSON 条目
- 逐条：paulbricman-k-probes/{README.md 2, LICENSE 373, prompts.json 203条, dialogue.py 21, .github/FUNDING.yml 1}；bevibing-socrates-skill/{SKILL.md 73, README.md 88, LICENSE 21}；Jekudy-grillme-skill/{plugin.json 9, .claude-plugin/marketplace.json 14, README.md 44, skills/grillme/SKILL.md 182}
- 未读：0。抽查而非通读：0。






