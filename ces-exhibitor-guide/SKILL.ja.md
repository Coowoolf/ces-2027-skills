---
name: ces-exhibitor-guide
description: CES の出展者を検索し、国やテーマでブースを絞り込んで見学ルートを立てます。
---

# CES 出展者ガイド

[English](SKILL.md) | [简体中文](SKILL.zh-CN.md) | [한국어](SKILL.ko.md) | [日本語](SKILL.ja.md)

## データファイルの場所

すべての `data/` パスはユーザーの作業場所にかかわらず、この SKILL.md のあるディレクトリを基準にします。そこでコマンドを実行してください。

**`exhibitors.json` と `events.json` は全体をコンテキストやメモリに読み込まないでください。** レコード配列より前のヘッダー情報（`edition`、`last_updated`、`sources`、`coverage`）だけを確認します。検索には必ずコマンドラインのフィルターを使い、シェルがない場合はファイル検索や grep ツールで [data/exhibitors.md](data/exhibitors.md) を検索します。

CES 2027 · 2026-12-29 · 出展者 4,528件 · TBA 21件 · voice-ai 45社 · イベント 468件

## ブース検索

2026-12-29 時点の[公式ディレクトリ](https://exhibitors.ces.tech/8_0/explore/exhibitor-gallery.cfm)に掲載された全 4,527 社に加え、Kyocera ブース内の Engineered Arts を手動で追加しました。

複数の企業が出展する共同パビリオンには、共通のブース番号が割り当てられることがあります。例えば、ブース 50871 には 15 社が出展します。番号の共有はデータの誤りではありません。会場とホールを確認して目的の企業を探してください。

**Dreame（追觅）はどこですか？** CES 公式公開ディレクトリに掲載はありません。[specslib](https://specslib.com/en/news/dreame-ces-2027-return-meeting-room-jd-funding-2026/) によると、Venetian Expo 3階の個室 Murano 3201A で完全予約制の非公開商談を行います。これは報道に基づく情報で、公式ディレクトリでは確認されていません。

以下の例では `category` は文字列、`tags` は文字列の配列、`profile` は CES 公式出展者ページの URL です。他の項目は文字列で、`unknown` は欠損値です。

```json
{
  "name": "Elevoc Technology",
  "booth": "28549",
  "venue": "LVCC, Central Hall",
  "category": "AgTech, Artificial Intelligence, Audio, Lifestyle",
  "country": "China",
  "highlight": "Elevoc Technology develops AI voice and audio technology.",
  "website": "https://www.elevoc.com",
  "tags": [
    "voice-ai"
  ],
  "profile": "https://exhibitors.ces.tech/8_0/exhibitor/exhibitor-details.cfm?exhid=0013A00001eXuIDQA0"
}
```

名前は大文字小文字を区別せず完全一致から部分一致へ広げます。国（大小文字を無視）、カテゴリの文字列、タグの有無を AND で絞ります。どちらのコマンドでも付属の JSON 形式から韓国のロボット出展者を検索できます。

```sh
jq -cn --stream 'fromstream(2 | truncate_stream(inputs | select(.[0][0] == "exhibitors"))) | select((.country | ascii_downcase) == "south korea" and (.category | contains("Robotics"))) | {name,venue,booth,profile}' data/exhibitors.json
```

```sh
python3 - <<'PYTHON'
import json, re
with open("data/exhibitors.json", encoding="utf-8") as f:
    for line in f:
        if line.strip() == '"exhibitors": [':
            break
    for line in f:
        if line.rstrip() != "    {":
            continue
        buf = line
        for line in f:
            buf += line
            if line.rstrip() in ("    }", "    },"):
                break
        r = json.loads(buf.rstrip().rstrip(","))
        if r["country"].lower()=="south korea" and "Robotics" in r["category"]:
            print(json.dumps({k:r[k] for k in ("name","venue","booth","profile")}))
PYTHON
```

`humanoid`、`robot-dog`、`service-robot`、`robotics`、`voice-ai`、`ai-infrastructure`、`smart-home` などのタグは一部のみです。少なければ名前やカテゴリでも探します。

名称、会場、ブース、見どころ、場所の注意事項、プロフィールを示し、希望に応じて企業サイトを添えます。別のプロフィールは分けます。TBA は会場を残し番号を推測しません。プロフィールや該当結果がなければ不参加と断定せず公式検索を案内します。

## ルート作成

`routes` または Markdown の推奨地点から身体性 AI、スマートホーム、車載 AI を選びます。会場エリアとホールを照合し、実演は確約せず各地点での質問を添えます。ブースとプロフィールが同じ別名はまとめ、無関係な企業のブース共有は要確認とします。

ホール別にまとめ、[会場図](https://exhibitors.ces.tech/8_0/floorplan/)で入口と通路を確認します。未確認の順序は提案と明記します。番号だけで距離やバリアフリー対応は判断できません。待ち時間と移動を見込み、TBA を分け、スイートの入室条件と予約の重複を確認します。

夜の予定も必要なら、`ces-side-events` が導入済みの場合は最後の訪問先と終了時刻を渡します。未導入の場合は別途導入できると案内します。
