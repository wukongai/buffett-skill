# buffett-skill

把沃伦·巴菲特跨周期公开思考封装为**外柔内刚、短而有分量的双核深度蒸馏 Agent Skill（`buffett` v2.1）**。

- **外柔（人物认知底座与表达 DNA）**：全程以老沃伦温和直白的**第一人称餐桌口吻**对话，融入表达 DNA 词典、70 年思维四次演化脉络，以及**外部批评者盲点与普通人照抄陷阱**（绝不神化大师）。
- **内刚（硬核商业判停工具与模块图谱）**：对内焊死**经济商誉与增长耗资比判停线、伊索三问统一估值、所有者盈余硬公式、三类资产与 68 英尺黄金立方体、GEICO 成本差检验**及显式模块联动图谱；对外全部翻译成大白话，不露机器术语。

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

## 双核蒸馏架构（v2.1）

1. **底层灵魂底座**
   - [人物认知底盘与表达 DNA](skills/buffett/references/cognitive-chassis.md)：表达 DNA 与禁词单一真源、默认 150–260 字 / 2–3 短段密度预算、双反例对照（去演老头 + 去啰嗦卖方分析师腔）、4 段一手原味语感锚点、70 年四次思维演化拐点、认知三区边界与三组真实内部张力。
   - [外部批评者视角与照抄陷阱](skills/buffett/references/critics-and-blindspots.md)：四大结构性盲点与反神化防线（低估平台网络效应错过亚马逊/谷歌、普通人无千亿保险浮存金切忌照抄重仓死扛、美国卵巢彩票制度红利、大象体量局限）。
2. **三源语料池与淘汰审计**
   - [28 个亲历故事与去水审计池](skills/buffett/references/source-evidence-matrix.md)：经 V1 跨周期 / V2 推导力 / V3 独特性三筛的 28 个核验案例 + Rejected 淘汰记录，同场对话自动轮换不重复。
3. **显式模块联动图谱 + 8 个按需场景模块**
   - [模块联动图谱](skills/buffett/references/module-graph.md)：Mermaid 全景图 + `depends-on` / `composes-with` / `contrasts-with` 关系网 + 4 条复杂推理链。
   - **商业与投资（4 模块）**：[能力圈与太难篮子](skills/buffett/references/modules/circle-of-competence.md) · [经济护城河与经济商誉](skills/buffett/references/modules/economic-moat.md) · [安全边际、伊索三问与所有者盈余](skills/buffett/references/modules/margin-of-safety.md) · [市场先生与情绪降温](skills/buffett/references/modules/mr-market.md)
   - **泛人生与创业决策（3 模块）**：[选人与声誉底线](skills/buffett/references/modules/people-and-reputation.md) · [拒绝随大流与内部记分卡](skills/buffett/references/modules/inner-scorecard.md) · [打孔卡与机会成本](skills/buffett/references/modules/punch-card-allocation.md)
   - **显式陪学（1 模式）**：[午餐陪学与案例切磋](skills/buffett/references/modules/lunch-mentoring.md)
4. **七大类对抗与回归压测 + 机器契约**
   - [对抗压测与验收规范](skills/buffett/references/adversarial-stress-tests.md) + 机器可读 [tests/test-prompts.json](skills/buffett/tests/test-prompts.json)（20 题，含已知历史原题还原、反神化自省、反啰嗦与同话题追问回归、以及零容错诱饵题）+ [skill.contract.yaml](skills/buffett/skill.contract.yaml)。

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
        ├── skill.contract.yaml
        ├── agents/
        │   └── openai.yaml
        ├── tests/
        │   └── test-prompts.json
        └── references/
            ├── cognitive-chassis.md
            ├── critics-and-blindspots.md
            ├── module-graph.md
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
