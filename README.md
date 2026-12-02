# buffett-skill

把沃伦·巴菲特跨周期公开思考封装为可对话的 **Agent Skill（`buffett` v1.0）**。

目标不是“让 AI 像巴菲特一样背金句”，而是当你评估一门生意、追逐一个新风口，或在市场剧烈波动手痒想操作时，桌对面坐着一个冷静、重下行风险、懂边界的思考对照镜，通过关键反问帮你照见盲区。

> **诚实边界**：本 Skill 是帮助你减少愚蠢错误的防错系统与思维对照镜，**绝非荐股机器，不构成任何投资建议**。AI 装得下思维模型，装不下全新时代周期的临场直觉，也装不下真金白银押注时的人性修为。

## 快速安装

电脑需已安装 **Node.js（含 npm/npx）、Git**，以及 **Codex / Claude Code / WorkBuddy** 等支持 Agent Skills 的宿主工具。

在目标项目目录下执行：

```bash
npx skills add wukongai/buffett-skill --skill buffett
```

按提示选择宿主工具与安装范围（普通使用选择当前项目即可）。也可以直接指定宿主：

- **Codex**：`npx skills add wukongai/buffett-skill --skill buffett --agent codex`
- **Claude Code**：`npx skills add wukongai/buffett-skill --skill buffett --agent claude-code`
- **WorkBuddy（项目安装）**：`npx skills add wukongai/buffett-skill --skill buffett --agent codebuddy --copy`

> 完整新手安装与对话示例见 [docs/buffett-quickstart.zh-CN.md](docs/buffett-quickstart.zh-CN.md)。

## 四步构建架构

1. **三源语料分流**（[source-evidence-matrix.md](skills/buffett/references/source-evidence-matrix.md)）
   - 书面原则层：1984–2013《致股东信》及经典文章（安全边际桥梁、所有者盈余、能力圈、市场先生、经济护城河、农田与汉堡包测试）
   - 临场问答层：2006 / 2020 / 2023 / 2024 伯克希尔股东大会问答与访谈（太难篮子、清仓航空股、iPhone 1 万美元测试、AI 瓶中精灵）
   - 叙事反例层：1998 佛罗里达大学 20 孔打孔卡演讲、1985 纺织教训、1993 德克斯特鞋业惨败复盘
2. **三维去水筛滤**：每条规则必须同时通过“跨周期佐证 + 新场景推导力 + 不可替代性”，彻底剔除“正确废话”。
3. **双层封装**
   - 底层：**人物认知底盘**（[cognitive-chassis.md](skills/buffett/references/cognitive-chassis.md)）—— 表达类比、生意视角、先算下行风险、反模式底线与三组真实内部张力。
   - 上层：**四个按需触发的原子决策模块**（均内置触发门 + 边界墙）：
     - [能力圈与“太难篮子”](skills/buffett/references/modules/circle-of-competence.md)
     - [经济护城河](skills/buffett/references/modules/economic-moat.md)
     - [安全边际与所有者盈余](skills/buffett/references/modules/margin-of-safety.md)
     - [市场先生与情绪降温](skills/buffett/references/modules/mr-market.md)
4. **三类对抗压测与扁平挂载**（[adversarial-stress-tests.md](skills/buffett/references/adversarial-stress-tests.md)）：覆盖必触发题、零容错诱饵题与两难张力题。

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
                └── mr-market.md
```

## 开发者本地挂载说明（扁平挂载避坑）

多数 Agent Skill 加载器只扫描第一层 `<skills-dir>/<skill-name>/SKILL.md`，**请勿软链接外层仓库根目录**，应直接软链接包含 `SKILL.md` 的 `skills/buffett` 目录，并使用 `ln -sfn` 防止同名嵌套：

```bash
ln -sfn "<你的本地路径>/buffett-skill/skills/buffett" ~/.claude/skills/buffett
```

挂载前建议先查看目标目录是否已有同名 Skill 避免冲突。
