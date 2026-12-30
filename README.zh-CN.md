![CES 2027](assets/hero.jpg)

# CES 2027 Agent Skills

**白天逛展，晚上赴约。**

[English](README.md) | [简体中文](README.zh-CN.md) | [한국어](README.ko.md) | [日本語](README.ja.md)

[![License MIT](https://img.shields.io/badge/License-MIT-blue)](LICENSE) ![Skills 2](https://img.shields.io/badge/Skills-2-purple) ![Exhibitors 4528](https://img.shields.io/badge/Exhibitors-4528-00796B) ![Events 462](https://img.shields.io/badge/Events-462-D35400) ![CES 2027 Jan 6–9](https://img.shields.io/badge/CES_2027-Jan_6%E2%80%939-174EA6)

| 时段 | 技能 | 用途 |
| --- | --- | --- |
| 白天 | [ces-exhibitor-guide](ces-exhibitor-guide/SKILL.md) | 查展商和展位，按展厅规划逛展路线。 |
| 晚上 | [ces-side-events](ces-side-events/SKILL.md) | 挑选派对和酒会，了解入场条件与报名方式。 |

## 30 秒上手

安装 Node.js 后，在项目目录运行 [skills CLI](https://github.com/vercel-labs/skills)，如有提示就勾选两个技能。

```sh
npx skills add Coowoolf/ces-2027-skills
```

只安装一个时，运行对应的命令。

```sh
npx skills add Coowoolf/ces-2027-skills --skill ces-exhibitor-guide
npx skills add Coowoolf/ces-2027-skills --skill ces-side-events
```

### 手动安装

**必须复制整个技能文件夹（含 `data/` 数据文件），不能只复制 SKILL.md。**

| 智能体 | 项目目录 | 个人目录 |
| --- | --- | --- |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/` | `~/.claude/skills/` |
| [Codex](https://developers.openai.com/codex/skills/) | `.agents/skills/` | `~/.agents/skills/` |
| [Grok Build](https://docs.grok.com/build/features/skills-plugins-marketplaces) | `.grok/skills/` | `~/.grok/skills/` |
| [Cursor](https://cursor.com/docs/context/skills) | `.cursor/skills/` | `~/.cursor/skills/` |
| [Muse Code](https://meta-models.github.io/muse-code-sdk/next/guides/extend/skills/) | `.agents/skills/` | — |

**[Claude 应用](https://support.claude.com/en/articles/12512180-use-skills-in-claude)** 需上传 ZIP。每个技能单独打包，压缩包根目录保留完整技能文件夹。在 Skills 中选择 **Upload a skill** 逐个上传。

## 三个真实问答

**北厅的人形机器人展位怎么逛？**

以下是 LVCC 北厅的建议顺序。可对照[平面图](https://exhibitors.ces.tech/8_0/floorplan/)从靠近入口的展位开始。

X-Humanoid **10535** → Noetix **12335** → LimX **12913** → Unitree **13331** → Booster **13338**

**Unitree 在哪？**

**LVCC North Hall #13331**。官方登记名为 [Unitree Robotics YuShu Technology Co., Ltd.](https://exhibitors.ces.tech/8_0/exhibitor/exhibitor-details.cfm?exhid=0013A00001eYtNpQAK)。

**1 月 7 日晚 Venetian 附近有哪些局？推荐三个。**

| PST | 活动与报名链接 | 地点 | 入场条件 |
| --- | --- | --- | --- |
| 17:00–19:00 | [Food Tech & Hardware Founders Happy Hour](https://luma.com/atv4gnok) | The Venetian | 免费，需审批 |
| 18:30–20:30 | [Hong Kong Tech Networking Reception](https://luma.com/bc77m31w) | Electra Cocktail Club, The Palazzo | 免费，需申请并获批 |
| 21:00–23:00 | [Tech Singles Lifestyle](https://cespartylist.com/event/tech-singles-lifestyle-event-during-ces-2027/) | Bellini Bar, The Venetian | 免费，需 RSVP |

前两场在 **18:30–19:00** 重叠。想准时到酒会，需提前离开第一场。

## 覆盖与数据

![CES 2027 展商地图](assets/exhibitor-map.jpg)

[4,528 条展商记录](ces-exhibitor-guide/data/exhibitors.md)中，21 条展位或房间号待定（**TBA**），45 家带有 `voice-ai` 标签。[462 场活动](ces-side-events/data/events.md)覆盖拉斯维加斯（388 场）与湾区（74 场）。

指南收录了 2026-12-29 [CES 官方目录](https://exhibitors.ces.tech/8_0/explore/exhibitor-gallery.cfm)中的全部 4,527 家展商，另人工补录了位于 Kyocera 展位内的 Engineered Arts。

活动主要来自 [Luma 公开日历](https://luma.com/ces)与社区整理表。[colinyao.com/ces](https://colinyao.com/ces) 是作者维护的公开 CES 活动精选页。

## 仓库结构

```text
ces-2027-skills/
├── assets/
│   ├── hero.jpg
│   └── exhibitor-map.jpg
├── ces-exhibitor-guide/
│   ├── SKILL{,.zh-CN,.ko,.ja}.md
│   └── data/exhibitors.{json,md}
├── ces-side-events/
│   ├── SKILL{,.zh-CN,.ko,.ja}.md
│   └── data/events.{json,md}
├── scripts/refresh-side-events.md
├── README{,.zh-CN,.ko,.ja}.md
└── LICENSE
```

## 致谢

感谢 **MonteCristo1225**（微信公众号 **MonteCristo1225**）整理社区活动表，提供了大部分周边活动数据。

感谢 xAI 的 Grok 智能体 **Kiri** 交叉核验展商并核实语音 AI 名单。

展会季可按[活动每日刷新指南](scripts/refresh-side-events.md)维护数据。更新本地安装副本即可获取新版数据。

**许可范围**　MIT 仅覆盖本仓库的技能指令与脚本。展商与活动信息版权归各主办方及原始来源所有。

## 参与贡献

欢迎通过 issue 或 PR 提供条目名称、更正内容和公开来源链接。请保持 JSON 与 Markdown 同步。

**CES 2028** — 两份数据均有 `edition` 字段。明年只需替换数据层，包括日期、路线和来源。技能名称与数据结构保持不变。

## 免责声明

展位、时间、价格和入场规则可能变动，以 CES 官方目录及主办方页面为准。本项目独立维护，与 CES 或 CTA 无隶属关系。

## 许可证

[MIT](LICENSE) © 2026–2027 Colin Yao
