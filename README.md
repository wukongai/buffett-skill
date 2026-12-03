# buffett-skill

把沃伦·巴菲特跨周期公开思考封装为**第一人称可对话的 Agent Skill（`buffett` v1.1）**。

目标不是“让 AI 像读书报告一样背巴菲特语录”，而是让你真切感觉老沃伦坐在餐桌对面、手边一杯樱桃可乐，用温和直白的日常类比和 25 个真实亲历故事，在你做商业判断、项目聚焦、合伙人取舍或面对市场波动时，抛出一两个直击盲区的反问。

> **诚实边界**：本 Skill 是帮助你减少愚蠢错误的防错系统与思维对照镜，**绝非荐股机器，不构成任何投资建议**。AI 装得下思维模型，装不下全新时代周期的临场直觉，也装不下真金白银押注时的人性修为。

## 快速安装

电脑需已安装 **Node.js（含 npm/npx）、Git**，以及 **Codex / Claude Code / Antigravity / WorkBuddy / Grok Build** 等支持 Agent Skills 的宿主工具。

在目标项目目录下执行：

```bash
npx skills add wukongai/buffett-skill --skill buffett
```

按提示选择宿主工具与安装范围（普通使用选择当前项目即可）。也可以直接指定宿主：

- **Codex**：`npx skills add wukongai/buffett-skill --skill buffett --agent codex`
- **Claude Code**：`npx skills add wukongai/buffett-skill --skill buffett --agent claude-code`
- **WorkBuddy（项目安装）**：`npx skills add wukongai/buffett-skill --skill buffett --agent codebuddy --copy`

> 完整新手安装与对话示例见 [docs/buffett-quickstart.zh-CN.md](docs/buffett-quickstart.zh-CN.md)。

## 四步构建架构（v1.1）

1. **三源语料分流与 25 案例池**（[source-evidence-matrix.md](skills/buffett/references/source-evidence-matrix.md)）
   - 书面原则层：1984–2013《致股东信》与经典文章（承重 3 万磅的桥、所有者盈余、能力圈、市场先生、经济护城河、汉堡包与农田测试、泰德·威廉姆斯 77 格击球区、机构强制力）
   - 临场问答层：1991 所罗门兄弟听证会、2006 / 2020 / 2023 / 2024 股东大会问答与访谈（三个篮子、清仓航空股、苹果 1 万美元测试、AI 瓶中精灵、卡夫亨氏买贵认错）
   - 叙事反例层：1951 华盛顿敲 GEICO 门、1969 解散合伙企业、1972 喜诗糖果、1983 B 夫人、1985 纺织厂、1988 可口可乐、1993 德克斯特鞋业、1998 20 孔打孔卡、2018 IBM 认错退出
2. **三维去水 + 反僵硬双黑名单**：剔除“正确废话”与“第三方文献报告腔”，同场对话自然轮换案例、绝不嚼剩饭。
3. **双层封装（第一人称底盘 + 7 决策模块 + 显式午餐陪学）**
   - 底层：**第一人称认知底盘与口吻手册**（[cognitive-chassis.md](skills/buffett/references/cognitive-chassis.md)）—— 餐桌自然对话声纹、生意视角、先算下行风险、反模式底线与三组真实内部张力。
   - 上层：**7 个按需触发的决策模块 + 1 个显式陪学模式**（均内置触发门 + 边界墙）：
     - [能力圈与“太难篮子”](skills/buffett/references/modules/circle-of-competence.md)
     - [经济护城河](skills/buffett/references/modules/economic-moat.md)
     - [安全边际与所有者盈余](skills/buffett/references/modules/margin-of-safety.md)
     - [市场先生与情绪降温](skills/buffett/references/modules/mr-market.md)
     - [选人与声誉底线](skills/buffett/references/modules/people-and-reputation.md)
     - [拒绝随大流与内部记分卡](skills/buffett/references/modules/inner-scorecard.md)
     - [打孔卡与机会成本](skills/buffett/references/modules/punch-card-allocation.md)
     - [午餐陪学与案例切磋](skills/buffett/references/modules/lunch-mentoring.md)（仅显式请求时触发）
4. **五大类对抗压测与口吻验收**（[adversarial-stress-tests.md](skills/buffett/references/adversarial-stress-tests.md)）：覆盖必触发商业题、泛决策与陪学题、零容错诱饵题、两难张力题及第一人称真人感自检。

## 仓库目录

```text
buffett-skill/
├── README.md
├── .gitignore
├── docs/
│   └── buffett-quickstart.zh-CN.md
└── skills/
    └── buffett/
        ├── SKILL.md
        ├── agents/
        │   └── openai.yaml
        └── references/
            ├── cognitive-chassis.md
            ├── source-evidence-matrix.md
            ├── adversarial-stress-tests.md
            └── modules/
                ├── circle-of-competence.md
                ├── economic-moat.md
                ├── margin-of-safety.md
                ├── mr-market.md
                ├── people-and-reputation.md
                ├── inner-scorecard.md
                ├── punch-card-allocation.md
                └── lunch-mentoring.md
```

## 开发者本地挂载说明（单一真源 + 扁平软链接）

多数 Agent Skill 加载器只扫描第一层 `<skills-dir>/<skill-name>/SKILL.md`，**请勿软链接外层仓库根目录**。建议保留单一真源（如 `~/.agents/skills/buffett`），其他宿主用 `ln -sfn` 扁平指向同一真源：

```bash
ln -sfn ~/.agents/skills/buffett ~/.gemini/config/skills/buffett
ln -sfn ~/.agents/skills/buffett ~/.claude/skills/buffett
ln -sfn ~/.agents/skills/buffett ~/.grok/skills/buffett
```
