# cet4-coach-kit

英语四级备考工具包 · 一个可移植的 Agent Skill。给任何支持 Skill / 提示词的 AI 助手装上，它就能排四级计划、改作文、带听力精听、讲阅读词汇语法、批翻译、算模考分。

不依赖任何特定平台，只用 Markdown + 一个零依赖的 Python 脚本。

## 包里有什么

```
cet4-coach-kit/
├── SKILL.md                      # 技能主体，模型读这个决定怎么做事
├── README.md                     # 你正在看的这份
├── portable-prompt.md            # 纯提示词版，给不支持 Skill 的平台用
├── references/
│   ├── writing-rubric.md         # 作文 15 分制评分细则与批改模板
│   ├── writing-prompt-archive.md # 2015–2026 作文题库（45 套）与题型演变
│   ├── study-plan-templates.md   # 7/21/45/90 天计划模板
│   ├── listening-reading-playbook.md  # 听力五步精听、阅读题型、错因表
│   ├── paper-patterns.md         # 听力结构变迁、阅读六类题材、选项陷阱统计
│   ├── vocab-grammar-bank.md     # 词根记词、语法考点、翻译词块
│   ├── translation-topics.md     # 翻译题材图谱与词块
│   └── daily-reminder.md         # 提醒文案、打卡表、断卡降档
└── scripts/
    └── plan_table.py             # 计划表生成器（Markdown / CSV）
```

其中三份（作文题库、翻译题材、命题规律）是从 45 套真题（2015.06–2026.06）逐套提取后提炼的，包含题型演变轨迹、题材分布统计和一份 1925 个选择题选项的陷阱统计。如果你自己有一批真题，可以把路径写进 `SKILL.md`，让助手直接引用你的文件。

## 三种装法

### 1. Claude.ai（网页版）

Settings → Capabilities → Skills → Upload skill，选 `cet4-coach-kit.zip`。

注意：zip 解压后应得到 `cet4-coach-kit/` 目录，而 `SKILL.md` 就在这个目录的第一层。如果你的平台要求 `SKILL.md` 直接位于 zip 根目录，进目录重新打包：

```bash
cd cet4-coach-kit && zip -r ../cet4-coach-kit-flat.zip . -x ".*"
```

### 2. Claude Code / 本地 Agent

```bash
# Claude Code
mkdir -p ~/.claude/skills && cp -r cet4-coach-kit ~/.claude/skills/

# WorkBuddy
mkdir -p ~/.workbuddy/skills && cp -r cet4-coach-kit ~/.workbuddy/skills/
```

放好后重启会话，技能会在需要时自动加载。目录名与 `SKILL.md` 里的 `name` 必须一致（都是 `cet4-coach-kit`）。

### 3. 不支持 Skill 的平台（Dify / Coze / 豆包 / 通用大模型）

把 `portable-prompt.md` 全文粘进系统提示词或"人设"输入框。参考资料没法自动加载时，把对应 `references/*.md` 的内容按需追加，或上传成知识库文档。

## 怎么用

装好后直接说人话：

- 我 12 月要考四级，每天能学 1 小时，帮我排个计划
- 帮我批改这篇作文，指出扣分点，再给一篇范文
- 听力总是跟不上，教我真题精听怎么练
- 帮我生成一份 45 天的备考计划表
- 这些单词背了就忘，按词根帮我串一组

## 计划表脚本

```bash
python3 scripts/plan_table.py --days 45 --start 2026-03-01 --hours 1.5 --output plan.md
python3 scripts/plan_table.py --days 21 --start 2026-06-01 --hours 1 --format csv --output plan.csv
```

| 参数 | 说明 |
|---|---|
| `--days` | 距考试天数（必填） |
| `--start` | 起始日期 YYYY-MM-DD，默认今天 |
| `--hours` | 每日可用小时，0.5–4，默认 1 |
| `--format` | `md`（默认）或 `csv` |
| `--output` | 输出路径 |

脚本按三段式分阶段，自动插入周复盘日和冲刺模考日，并给每天配最低完成线。生成的是骨架，交给学生前按他的短板替换同类任务。

## 设计边界

- **不编造真题**：不输出"某年某月听力原文"，需要真题时指向官方真题集、正规出版社真题册、学校资源。
- **不承诺分数**：不说"必过""保 500"。
- **不代写**：作文和翻译只批改、给框架，不产出可直接提交的成篇。
- **提醒可选**：每日提醒由使用者决定开关，技能只负责主动询问，不替人做决定。

## 版本

1.0.0 · 内容可自由复用与改写，保留出处即可。
