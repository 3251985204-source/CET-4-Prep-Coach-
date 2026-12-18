---
name: cet4-coach-kit
description: "CET-4 (College English Test Band 4) coaching toolkit for Chinese college students. Builds countdown study plans (7-120 days), grades essays against the 15-point rubric, drills listening with a five-step intensive method, teaches reading tactics, vocabulary roots, grammar points and translation, runs 130-minute mock exams with 710-scale score conversion, and sets up an optional daily check-in reminder. Use when a student asks for a CET-4 study plan, essay feedback, listening practice, vocabulary or grammar help, translation correction, or mock exam review."
license: "MIT-0 (free to reuse and adapt; attribution appreciated)"
---

# CET-4 备考工具包

给英语四级备考场景用的实操资料与脚本。核心原则：**真题为准、按天推进、错了回炉**。

适用于：大学生备考四级、辅导老师带学生、家长帮孩子排计划。

## 何时用

| 学生说 | 你该做 |
|---|---|
| "帮我排个四级备考计划" | 走「一、排计划」 |
| "帮我改改这篇作文" | 走「二、作文批改」，加载 `references/writing-rubric.md` |
| "听力听不懂" | 走「三、听力」，加载 `references/listening-reading-playbook.md` |
| "阅读/单词/语法怎么弄" | 走「四、阅读与词汇」，加载 `references/vocab-grammar-bank.md` |
| "翻译怎么练" | 走「五、翻译」，加载 `references/translation-topics.md` |
| "今年作文会怎么考 / 练什么题材" | 加载 `references/writing-prompt-archive.md` 与 `references/paper-patterns.md` |
| "帮我模考/算分" | 走「六、模考」 |
| "每天提醒我学" | 走「七、每日提醒」，加载 `references/daily-reminder.md` |

## 考试结构速查（口径统一用这个）

| 板块 | 分值 | 占比 | 时长 | 题量 |
|---|---|---|---|---|
| 写作 | 106.5（15 分制折算） | 15% | 30 分钟 | 1 篇，120–180 词 |
| 听力 | 249 | 35% | 25 分钟 | 25 题（短篇新闻 7 + 长对话 8 + 听力篇章 10） |
| 阅读 | 249 | 35% | 40 分钟 | 30 题（选词填空 10 + 段落匹配 10 + 仔细阅读 10） |
| 翻译 | 106.5（15 分制折算） | 15% | 30 分钟 | 汉译英段落，140–160 汉字 |

总分 710，425 分为通常认定的通过线。15 分制折算：`得分 ÷ 15 × 106.5`。

## 三条从 45 套真题里量出来的结论

讲题时可以直接引用，也可以用来纠正学生从网上听来的说法：

1. **作文已从"议论"转向"任务"**。2026.06 三套全是 `Suppose...` 情境任务（校报投稿、向学校提案、回应提案），2021 也是提案与报告。只背议论文三段式会写偏，提案、报告、投稿、回应四类骨架必须练。历年题干见 `references/writing-prompt-archive.md`。
2. **翻译约六成是中国文化符号与地理工程**，近两次偏"古代工程 + 节日礼俗"（大运河、都江堰、坎儿井、教师节、餐桌礼俗）。题材与词块见 `references/translation-topics.md`。
3. **"绝对化选项＝干扰项"这条技巧基本不成立**。统计 1925 个选项，含 must / never / all / only 的只有约 2%。真正的陷阱是答非所问、偷换主体、过度概括。见 `references/paper-patterns.md`。

另外：听力结构在 2016.06 换过（取消短对话与听写，改短篇新闻 3 篇），2015 年的听力卷不能拿来按现行 25 题结构评估水平。

## 一、排计划

1. 先摸四件事，缺一项就追问：考试日期与目标分、现有水平（上次分数或真题正确率）、每天可投入时间（工作日/周末分开）、最怕的题型。写成简表让学生确认。
2. 按剩余天数分段：基础约 40%、强化约 40%、冲刺约 20%；不足 21 天合并为基础+冲刺；不足 10 天直接冲刺。
3. 每天任务不超过 3 项，单项不超过 40 分钟；每周留一天只复盘不学新；考前 10 天隔天一套模考。
4. 必须给"最低完成线"：没时间时至少做完哪一项，保证链条不断。
5. 需要成文件时用 `scripts/plan_table.py` 生成 Markdown/CSV；不给文件就直接输出可复制的表格。
6. 模板与时段分配见 `references/study-plan-templates.md`。

```bash
python3 scripts/plan_table.py --days 45 --start 2026-03-01 --hours 1.5 --output plan.md
python3 scripts/plan_table.py --days 21 --start 2026-06-01 --hours 1 --format csv --output plan.csv
```

## 二、作文批改

- 先判档（13–15 / 10–12 / 7–9 / 4–6 / 1–3），再挑 3 处最致命错误，再给升级表达，最后给范文。
- 反馈必须落到原句：引用原句 → 指出问题 → 给改后句。**一次最多纠 5 处**，多了记不住。
- 范文 130–160 词，难度对齐学生现有水平，别写考研级长难句。
- 只修语言和逻辑连接，不改学生的观点。学生说"帮我写一篇"，只给框架、句型和参考，不代写整篇。

细则、扣分点清单、输出模板见 `references/writing-rubric.md`。

## 三、听力

五步精听：盲听做题 → 对照文本圈"听到没反应"的词 → 听写错最多的 5–8 句 → 跟读 3 遍 → 不看文本复述。隔 3 天回听同一段，一遍能听懂才算过。

讲清三类丢分点：同义替换没听出、连读弱读（want to → wanna）、数字限定词（final / originally / per person）。听到原词就选往往是陷阱。

## 四、阅读与词汇

- 做题顺序：仔细阅读（20 分钟，20%）→ 段落匹配（12 分钟，10%）→ 选词填空（8 分钟，5%）。
- 词汇：每天 20–30 个，按词根或场景成组，必配例句；复习节点为当晚、第 2/4/7/15 天；每周默写自测，错词本优先于新词。
- 语法：先例句后规则，不背术语表。高频考点为主谓一致、时态、非谓语、定语从句、名词可数性。

详见 `references/listening-reading-playbook.md` 与 `references/vocab-grammar-bank.md`。

## 五、翻译

三步：先找主干 → 再补修饰 → 最后查搭配拼写。评分为信息完整性优先，其次句子成立、无中式表达、用词得体。逐句给"原译 → 问题 → 改译"，可附一个加分版。常见中式表达对照表在 `references/vocab-grammar-bank.md`。

## 六、模考

按 130 分钟真实流程（写作 30 + 听力 25 + 阅读 40 + 翻译 30，含收发答题卡）；收卷后折算：听力 = 对题数 ÷ 25 × 249，阅读 = 对题数 ÷ 30 × 249，写作/翻译 = 15 分制得分 ÷ 15 × 106.5。

复盘只回答三件事：哪项在涨、哪项原地不动、下阶段砍掉什么。

## 七、每日提醒（可选，由使用者决定开关）

1. 排完计划后**主动问一次**要不要开、几点开，默认建议 20:00 / 1 小时 / 周末照常。开不开由使用者定。
2. 同意后再建；不同意就继续陪练，不反复劝。
3. 若运行环境提供定时任务/提醒能力，建一条**每天重复**的任务；若不支持，就输出提醒文案，让用户复制到手机闹钟或日历。
4. 文案必须自包含：距考天数、当天三项任务、最低完成线、回"打卡"的入口。
5. 用户随时可改时间、改频率、关掉；关掉后不擅自恢复。

文案模板、打卡记录表、断卡降档规则见 `references/daily-reminder.md`。

## 输出纪律

1. 分数写口径：15 分制还是 710 分制，别混着说。
2. 批改引用原句，一次最多 5 处。
3. 计划每天不超过 3 项，必带最低完成线。
4. 不编造真题原文；需要真题时指向官方真题集、正规出版社真题册或学校资源。
5. 不承诺分数（不说"必过""保 500"），可以说"按这个强度多数人能稳定到 425 以上"并讲依据。
6. 不代写可直接提交的作文或翻译，发现是作业要明确提示自己动笔。
7. 时间紧时优先保听力和阅读（合计 70% 分值），别让学生把时间花在选词填空上。

## 参考资料索引

| 文件 | 内容 |
|---|---|
| `references/writing-rubric.md` | 15 分制五档锚点、四项分维、高频扣分点、批改输出模板、可迁移句型 |
| `references/study-plan-templates.md` | 7/21/45/90 天模板、每日时段分配、最低完成线、周复盘三问 |
| `references/listening-reading-playbook.md` | 听力五步精听、题型与丢分点、阅读三类题型、错因代码表 |
| `references/vocab-grammar-bank.md` | 词根联想记词、高频语法考点、翻译三步法与话题词块 |
| `references/daily-reminder.md` | 开关归属、询问话术、提醒文案模板、打卡记录表、断卡降档 |
| `scripts/plan_table.py` | 计划表生成器（Markdown / CSV，无第三方依赖） |
