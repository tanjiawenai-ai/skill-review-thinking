# 10 个「思维类 Agent Skill」实读评估

对一篇微信公众号纯图文章《如何无痛借用大神思维！10 个 skill 推荐！》（东头-AI一人工坊，https://mp.weixin.qq.com/s/5wdMx1RTGASD_Yx8RtMlKQ）所推荐的 10 个 GitHub Agent Skill 仓库的**实读评估**。

> **⚠️ 覆盖范围更正（2026-12-01）**：初版 README 写「逐文件读过」，**这是不准确的**。实际情况是：10 个仓库共 1155 个文本文件、1709 万字节，本报告实际打开并阅读的是约 19 个具名文件（各仓库的 README / SKILL.md / 审计 / 评测协议 / 偏差表 / 核心源码），其余 1100 多个文件只做了结构级核查（目录、行数、条目计数、聚合结果），**覆盖率约 3–5%**。因此本报告应读作「结构性评估」，而非「全文核读」。判定依据主要是可计数、可复核的事实（条目数是否对得上、是否存在输出字段约束、作者自述是否自相矛盾），但**逐字通读的复核尚未完成**，待补。

每个仓库都 `git clone --depth 1` 到本地，阅读其主干文件（README、SKILL.md、以及撑起该仓库主张的核心文件），不依赖 README 自述，也不依赖星标。

## 结论速览

| # | 仓库 | 判定 |
|---|---|---|
| 1 | tjboudreaux/cc-thinking-skills | 有条件有用 |
| 2 | mattnowdev/thinking-partner | 有条件有用 |
| 3 | kcchien/model-thinking | **确实有用** |
| 4 | danium/lateral-thinking | 有条件有用 |
| 5 | paulbricman/k-probes | 形式大于内容 |
| 6 | Johna2an/critical-thinking | **确实有用** |
| 7 | jrcruciani/baloney-detection-kit | 有条件有用 |
| 8 | soheilmomeniii/blindspot-check | 有条件有用 |
| 9 | bevibing/socrates-skill | 形式大于内容 |
| 10 | Jekudy/grillme-skill | 有条件有用 |

## 三点主要发现

1. **「经评测验证」这句话站不住，但站不住的方式是诚实的。** #1 自称 eval-informed，自审计却写着 `no_automatic_elevation`、`Elevate = 0/0`、唯一显著结果 +4.0pp「低于 +5pp 阈值」；#7 的 `RESULTS.md` 第一行是 "no real closed-loop run has been executed"；#3 主动写「结果没有达到要求」。
2. **星标与质量近似负相关。** 395★ 的 socrates 和 235★ 的 thinking-partner 都是纯 prompt 文档；7★ 的 critical-thinking 是这批里数据最实的。
3. **这批 skill 的真正增量是「格式约束」而不是「思想深度」。** 凡是能说得通效果的，都规定了输出字段、长度上限或轮次配额；只写「请深入思考」的都退化成情绪修饰。

## 目录

```
REPORT.md          第一版（结构性评估：只读了约 19 个文件，覆盖率 3-5%，仅供参考）
REPORT-v2.md       第二版（逐字通读 1126 个文件 / 约 23 万行后的修订，含新旧判定对照表）
REPORT-v2.1.md     第二版修订（按另一台机器上的 agent「Muse」的反驳，把 4 处结论降格或采纳，见文首）
notes/             五组逐字通读笔记（2206 行，每个文件一行记录 + 已读清单）
repos/             10 个仓库的快照（clone 自各自 GitHub，已删除二进制图片以控制体积）
```

## 两版之间发生了什么

第一版是抽查，却写成了「逐文件读过」——被指出后核对：1155 个文本文件里只打开了 19 个。第二版补做了真正的逐字通读（5 组并行，每读一个文件记一行），结果**6 个仓库的判定有变化**：

| 仓库 | 第一版 | 第二版 | 原因 |
|---|---|---|---|
| mattnowdev/thinking-partner | 有条件有用 | **形式大于内容** | 150 条卡片全部是三行块，可执行步骤 0 条 |
| Johna2an/critical-thinking | 确实有用 | **有条件有用** | judge 97 份非 131，题目重复、n=1，作者自承一行 free self-critique 得分更高 |
| bevibing/socrates-skill | 形式大于内容 | **有条件有用（轻量）** | 73 行里禁令 7-8 条、实招 11 条 |
| blindspot-check | 批评「混进非偏差」 | **撤回该批评** | 作者自己在文中写明了 |
| kcchien/model-thinking | 202 张卡片 | 101 张 | 把旧版 253 条与新卡片混为一谈 |
| tjboudreaux | 「作者很诚实」 | 理由改写 | 审计层禁用 eval-informed，安装器层仍写 4 处 |

## 方法约定

- 结论标注【一手原文】/【作者声称】/【推算】。
- 「我没找到」一律写成「在 X 范围检索 Y 词，0 命中」，不写成「不存在」。
- 每个关键判定附反证路径；无法判断的单独列节。
- 对总判定做过一次「先立最强反方、再去找材料检验」的对称检验，结果见 REPORT.md 末节。

## 许可

评估文本（REPORT.md）按 CC BY 4.0 发布。`repos/` 目录下各仓库的代码与文档版权归各自作者，按各自 LICENSE 使用。
