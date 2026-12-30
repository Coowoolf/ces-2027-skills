---
name: ces-side-events
description: ラスベガスの CES パーティー、レセプション、夕食会と申込先、会期前後のシリコンバレーの交流会を探します。
---

# CES 関連イベント

[English](SKILL.md) | [简体中文](SKILL.zh-CN.md) | [한국어](SKILL.ko.md) | [日本語](SKILL.ja.md)

## データファイルの場所

すべての `data/` パスはユーザーの作業場所にかかわらず、この SKILL.md のあるディレクトリを基準にします。そこでコマンドを実行してください。

**`exhibitors.json` と `events.json` は全体をコンテキストやメモリに読み込まないでください。** レコード配列より前のヘッダー情報（`edition`、`last_updated`、`sources`、`coverage`）だけを確認します。検索には必ずコマンドラインのフィルターを使い、シェルがない場合はファイル検索や grep ツールで [data/events.md](data/events.md) を検索します。

CES 2027 · 2026-12-29 · 出展者 4,528件 · TBA 21件 · voice-ai 45社 · イベント 468件

## 日付と入場条件の確認

`window` と `timezone` を確認し、相対日付は `America/Los_Angeles` で解釈します。ラスベガスとシリコンバレーは 1 月はともに PST です。まず `location_area` と `phase` で絞ります。ラスベガスは `ces-week`、ベイエリア全域は `pre` か `post` です。両地域とも 1 月 4 日を含みます。結果がなければ収録範囲を説明し、別の夜に差し替えません。

`category` などの基本項目は文字列です。`start_time_24h` は HH:MM 形式の文字列または null、任意の `alt_names` は文字列の配列です。情報源には Luma、colinyao.com/ces、`community-sheet`、公開イベントページのドメインがあり、主催者の最新ページを優先します。

```json
{
  "name": "Hong Kong Tech Networking Reception @ CES 2027",
  "date": "2027-01-07",
  "time": "18:30 – 20:30",
  "venue": "Electra Cocktail Club, The Palazzo at The Venetian Resort",
  "organizer": "Hong Kong Economic and Trade Office in San Francisco (HKETO)",
  "category": "reception",
  "cost": "application",
  "rsvp_url": "https://luma.com/bc77m31w",
  "source": "colinyao.com/ces",
  "notes": "Application or approval required. Free admission if accepted",
  "location_area": "Las Vegas",
  "phase": "ces-week",
  "start_time_24h": "18:30"
}
```

現地の開始日とカテゴリで絞り、名称、別名、主催者からテーマを探します。どちらの例も付属の JSON から 2027-01-07 に `cost` が `free` でタイトルに AI または robot を含むイベントを探します。

```sh
jq -cn --stream 'fromstream(2 | truncate_stream(inputs | select(.[0][0] == "events"))) | select(.date == "2027-01-07" and .cost == "free" and (.name | test("AI|robot"; "i")))' data/events.json
```

```sh
python3 - <<'PYTHON'
import json, re
with open("data/events.json", encoding="utf-8") as f:
    for line in f:
        if line.strip() == '"events": [':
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
        if r["date"]=="2027-01-07" and r["cost"]=="free" and re.search("AI|robot",r["name"],re.I):
            print(json.dumps(r))
PYTHON
```

## 候補の整理

- 主催者が中止を確定したイベントは一切紹介しません。`notes` に中止の記載がある場合は候補から除外し、必要に応じて中止になったことをユーザーに伝えます。
- 予算を守り、`unknown` は `free`、`paid` と区別します。`application` と `invite-only` は `notes` で料金を確認します。承認、招待、キャンセル待ち、完売を明記し、登録完了や飲み物の提供は保証しません。
- イベントのリンク、主催者、時間を照合します。別名はまとめ、別の回は残し、矛盾を示します。共通カレンダーだけで重複と判断しません。
- `date` と `start_time_24h` で並べ、null は最後にします。`time` は原文で示します。翌日以降の終了日と各日の時間を確認します。重複を伝え、最後のブースや前のイベントからの移動時間を見込みます。未公開の住所は推測しません。
- 日付、時間、会場、主催者、料金、入場条件、公開申込リンクの原文を示します。不明点は残します。リンクがない場合やカレンダーの場合は正式タイトルでの検索を勧めます。予約や個人情報の送信はしません。
