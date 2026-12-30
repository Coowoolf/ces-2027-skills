![CES 2027](assets/hero.jpg)

# CES 2027 Agent Skills

**昼は展示会場へ。夜はパーティーへ。**

[English](README.md) | [简体中文](README.zh-CN.md) | [한국어](README.ko.md) | [日本語](README.ja.md)

[![License MIT](https://img.shields.io/badge/License-MIT-blue)](LICENSE) ![Skills 2](https://img.shields.io/badge/Skills-2-purple) ![Exhibitors 4528](https://img.shields.io/badge/Exhibitors-4528-00796B) ![Events 468](https://img.shields.io/badge/Events-468-D35400) ![CES 2027 Jan 6–9](https://img.shields.io/badge/CES_2027-Jan_6%E2%80%939-174EA6)

| 時間帯 | スキル | 用途 |
| --- | --- | --- |
| 昼 | [ces-exhibitor-guide](ces-exhibitor-guide/SKILL.md) | 出展者とブースを探し、ホール別の見学ルートを立てます。 |
| 夜 | [ces-side-events](ces-side-events/SKILL.md) | パーティーやレセプションを比べ、参加条件と申込先を確認します。 |

## 30 秒で始める

Node.js を導入し、プロジェクトで [skills CLI](https://github.com/vercel-labs/skills) を実行します。選択画面では両方を選びます。

```sh
npx skills add Coowoolf/ces-2027-skills
```

片方だけ導入する場合は、該当するコマンドを実行します。

```sh
npx skills add Coowoolf/ces-2027-skills --skill ces-exhibitor-guide
npx skills add Coowoolf/ces-2027-skills --skill ces-side-events
```

### 手動インストール

**必ず `data/` を含むスキルフォルダー全体をコピーしてください。SKILL.md だけでは一覧や日程が使えません。**

| エージェント | プロジェクト | 個人 |
| --- | --- | --- |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/` | `~/.claude/skills/` |
| [Codex](https://developers.openai.com/codex/skills/) | `.agents/skills/` | `~/.agents/skills/` |
| [Grok Build](https://docs.grok.com/build/features/skills-plugins-marketplaces) | `.grok/skills/` | `~/.grok/skills/` |
| [Cursor](https://cursor.com/docs/context/skills) | `.cursor/skills/` | `~/.cursor/skills/` |
| [Muse Code](https://meta-models.github.io/muse-code-sdk/next/guides/extend/skills/) | `.agents/skills/` | — |

**[Claude アプリ](https://support.claude.com/en/articles/12512180-use-skills-in-claude)** では ZIP をアップロードします。スキルごとにフォルダー全体が最上位に来るように圧縮し、Skills の **Upload a skill** から個別にアップロードします。

## 質問と回答の例 3 選

**ノースホールでヒューマノイドを見るにはどう回ればいい？**

LVCC ノースホールでのおすすめ順です。[会場図](https://exhibitors.ces.tech/8_0/floorplan/)で入口に近い出発点を確認してください。

X-Humanoid **10535** → Noetix **12335** → LimX **12913** → Unitree **13331** → Booster **13338**

**Unitree はどこ？**

**LVCC North Hall #13331** です。公式登録名は [Unitree Robotics YuShu Technology Co., Ltd.](https://exhibitors.ces.tech/8_0/exhibitor/exhibitor-details.cfm?exhid=0013A00001eYtNpQAK) です。

**1 月 7 日の夜、ベネチアン周辺のイベントを 3 つ教えて。**

| PST | イベントと申込先 | 会場 | 参加条件 |
| --- | --- | --- | --- |
| 17:00–19:00 | [Food Tech & Hardware Founders Happy Hour](https://luma.com/atv4gnok) | The Venetian | 無料、要承認 |
| 18:30–20:30 | [Hong Kong Tech Networking Reception](https://luma.com/bc77m31w) | Electra Cocktail Club, The Palazzo | 要申請、承認後無料 |
| 21:00–23:00 | [Tech Singles Lifestyle](https://cespartylist.com/event/tech-singles-lifestyle-event-during-ces-2027/) | Bellini Bar, The Venetian | 無料、要 RSVP |

最初の 2 件は **18:30–19:00** が重なります。レセプションに間に合うよう、最初の会を早めに出ましょう。

## 収録範囲とデータ

![CES 2027 出展者マップ](assets/exhibitor-map.jpg)

[出展者 4,528件](ces-exhibitor-guide/data/exhibitors.md)のうち、ブースまたは部屋番号が未定（**TBA**）のものは 21件、`voice-ai` タグ付きは 45社です。[イベント 468件](ces-side-events/data/events.md)の内訳はラスベガス 393件、ベイエリア 75件です。

2026-12-29 時点の[CES 公式ディレクトリ](https://exhibitors.ces.tech/8_0/explore/exhibitor-gallery.cfm)に掲載された全 4,527 社に加え、Kyocera ブース内の Engineered Arts を手動で追加しました。

イベントの主な情報源は [Luma の公開カレンダー](https://luma.com/ces)とコミュニティの一覧表です。[colinyao.com/ces](https://colinyao.com/ces) は著者が選んだ CES イベントを公開・管理するページです。

## リポジトリ構成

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

## 謝辞

関連イベントの大半を収録したコミュニティ一覧表をまとめてくださった **MonteCristo1225** さん（WeChat 公式アカウント **MonteCristo1225**）に感謝します。

出展者の照合と音声 AI 一覧の確認に協力した xAI の Grok エージェント **Kiri** に感謝します。

展示会シーズンは[イベントの日次更新手順](scripts/refresh-side-events.md)に沿って管理します。最新版を使うにはインストール済みのコピーを更新してください。

**適用範囲**　MIT の対象は本リポジトリのスキル指示とスクリプトのみです。出展者・イベント情報の著作権は各主催者および元の情報提供者に帰属します。

## 貢献方法

Issue やプルリクエストに項目名、修正内容、公開情報の URL を添えてください。JSON と Markdown は一緒に更新してください。

**CES 2028** — 両データセットに `edition` があります。来年は日付、ルート、情報源を含むデータ層だけを差し替え、スキル名とスキーマを維持します。

## 免責事項

ブース、日程、料金、入場条件は変わることがあります。CES 公式ディレクトリと主催者の案内を優先してください。本プロジェクトは独立しており、CES や CTA との提携はありません。

## ライセンス

[MIT](LICENSE) © 2026–2027 Colin Yao
