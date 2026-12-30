![CES 2027](assets/hero.jpg)

# CES 2027 Agent Skills

**Work the floor by day. Work the parties by night.**

[English](README.md) | [简体中文](README.zh-CN.md) | [한국어](README.ko.md) | [日本語](README.ja.md)

[![License MIT](https://img.shields.io/badge/License-MIT-blue)](LICENSE) ![Skills 2](https://img.shields.io/badge/Skills-2-purple) ![Exhibitors 4528](https://img.shields.io/badge/Exhibitors-4528-00796B) ![Events 462](https://img.shields.io/badge/Events-462-D35400) ![CES 2027 Jan 6–9](https://img.shields.io/badge/CES_2027-Jan_6%E2%80%939-174EA6)

| When | Skill | What it does |
| --- | --- | --- |
| Day | [ces-exhibitor-guide](ces-exhibitor-guide/SKILL.md) | Find exhibitors and booths, then plan a walking route by hall. |
| Night | [ces-side-events](ces-side-events/SKILL.md) | Compare parties and receptions, check entry rules and find RSVP links. |

## Quick start in 30 seconds

With Node.js installed, run the [skills CLI](https://github.com/vercel-labs/skills) in your project and select both skills when prompted.

```sh
npx skills add Coowoolf/ces-2027-skills
```

For just one, run the corresponding command.

```sh
npx skills add Coowoolf/ces-2027-skills --skill ces-exhibitor-guide
npx skills add Coowoolf/ces-2027-skills --skill ces-side-events
```

### Manual installation

**Copy each entire skill folder, including `data/`. Copying only SKILL.md leaves the directory and schedules behind.**

| Agent | Project | Personal |
| --- | --- | --- |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/` | `~/.claude/skills/` |
| [Codex](https://developers.openai.com/codex/skills/) | `.agents/skills/` | `~/.agents/skills/` |
| [Grok Build](https://docs.grok.com/build/features/skills-plugins-marketplaces) | `.grok/skills/` | `~/.grok/skills/` |
| [Cursor](https://cursor.com/docs/context/skills) | `.cursor/skills/` | `~/.cursor/skills/` |
| [Muse Code](https://meta-models.github.io/muse-code-sdk/next/guides/extend/skills/) | `.agents/skills/` | — |

**[Claude app](https://support.claude.com/en/articles/12512180-use-skills-in-claude)** uses ZIP uploads. Make one ZIP per skill with the whole skill folder at the archive root. In Skills, choose **Upload a skill** for each ZIP.

## Three questions to try

**Which humanoid booths should I visit in North Hall?**

Suggested order in LVCC North Hall. Check the [floor plan](https://exhibitors.ces.tech/8_0/floorplan/) for the best starting point near your entrance.

X-Humanoid **10535** → Noetix **12335** → LimX **12913** → Unitree **13331** → Booster **13338**

**Where is Unitree?**

**LVCC North Hall #13331**. The official listing is under [Unitree Robotics YuShu Technology Co., Ltd.](https://exhibitors.ces.tech/8_0/exhibitor/exhibitor-details.cfm?exhid=0013A00001eYtNpQAK).

**What are three options near The Venetian on January 7?**

| PST | Event and RSVP | Venue | Admission |
| --- | --- | --- | --- |
| 17:00–19:00 | [Food Tech & Hardware Founders Happy Hour](https://luma.com/atv4gnok) | The Venetian | Free with approval |
| 18:30–20:30 | [Hong Kong Tech Networking Reception](https://luma.com/bc77m31w) | Electra Cocktail Club, The Palazzo | Free if accepted, apply first |
| 21:00–23:00 | [Tech Singles Lifestyle](https://cespartylist.com/event/tech-singles-lifestyle-event-during-ces-2027/) | Bellini Bar, The Venetian | Free, RSVP required |

The first two overlap from **18:30 to 19:00**. Leave the happy hour early if you want to make the reception on time.

## Coverage and data

![CES 2027 exhibitor map](assets/exhibitor-map.jpg)

[4,528 exhibitor listings](ces-exhibitor-guide/data/exhibitors.md) include 21 with booth or room numbers **TBA** and 45 tagged `voice-ai`. The [462 events](ces-side-events/data/events.md) cover Las Vegas (388) and the Bay Area (74).

The guide includes all 4,527 exhibitors in the [official CES directory](https://exhibitors.ces.tech/8_0/explore/exhibitor-gallery.cfm) as of 2026-12-29 and one manual entry for Engineered Arts inside Kyocera’s booth.

Events come mainly from public [Luma calendars](https://luma.com/ces) and a community spreadsheet. [colinyao.com/ces](https://colinyao.com/ces) is the author's public selection of CES events.

## Repository layout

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

## Credits

Thank you to **MonteCristo1225** (WeChat Official Account **MonteCristo1225**) for curating the community spreadsheet that supplied most of the side events.

Thank you to **Kiri**, xAI's Grok agent, for cross-checking exhibitors and verifying the voice AI list.

During show season, maintainers can follow the [daily event refresh guide](scripts/refresh-side-events.md). Update installed copies to get the latest snapshot.

**License scope.** MIT covers only the skill instructions and scripts in this repository. Exhibitor and event information remains copyrighted by the respective organizers and original sources.

## Contributing

Open an issue or pull request with the listing name, correction and public source URL. Keep JSON and Markdown in sync.

**CES 2028** — Both datasets carry an `edition` field. Replace just the data layer next year, including dates, routes and sources. Keep skill names and schemas stable.

## Disclaimer

Booths, schedules, prices and admission rules can change. Check the official CES directory and organizer pages before you go. This independent project is unaffiliated with CES or CTA.

## License

[MIT](LICENSE) © 2026–2027 Colin Yao
