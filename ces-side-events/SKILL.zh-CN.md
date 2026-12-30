---
name: ces-side-events
description: 查找拉斯维加斯 CES 派对、酒会、晚宴与报名链接，以及展前展后的硅谷聚会。
---

# CES 周边活动

[English](SKILL.md) | [简体中文](SKILL.zh-CN.md) | [한국어](SKILL.ko.md) | [日本語](SKILL.ja.md)

## 数据文件定位

所有 `data/` 路径均相对于本 SKILL.md 所在目录，与用户当前工作目录无关。请在技能目录执行命令。

**禁止将 `exhibitors.json` 或 `events.json` 整文件读入上下文或内存。** 仅读取记录数组之前的头部元数据（`edition`、`last_updated`、`sources`、`coverage`）。查询一律用命令行过滤。没有 shell 时用文件检索或 grep 工具搜索 [data/events.md](data/events.md)。

CES 2027 · 2026-12-29 · 4,528 条展商记录 · 21 条 TBA · 45 家 voice-ai · 468 场活动

## 核对日期与入场条件

查看 `window` 和 `timezone`，按 `America/Los_Angeles` 解析相对日期。拉斯维加斯与硅谷 1 月均为 PST。先筛选 `location_area` 和 `phase`。拉斯维加斯用 `ces-week`，硅谷及湾区用 `pre` 或 `post`。两地均含 1 月 4 日。无结果时说明覆盖缺口，不擅自替换日期。

`category` 等基础字段均为字符串。`start_time_24h` 是 HH:MM 字符串或 null。可选的 `alt_names` 是字符串数组。来源包括 Luma、colinyao.com/ces、`community-sheet` 及公开活动页域名。以主办方最新页面为准。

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

按当地开始日期和类别筛选，再按名称、别名与主办方查主题。以下两例按所附 JSON 格式查找 2027-01-07 标题含 AI 或 robot 且 `cost` 为 `free` 的活动。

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

## 生成候选清单

- 主办方已确认取消的活动一律不推荐。如果 `notes` 注明活动已取消，务必将其排除，并在相关时告知用户活动已取消。
- 遵守预算。`unknown` 与 `free`、`paid` 分开处理。`application` 和 `invite-only` 需查 `notes` 确认费用。标注审批、邀请、候补与售罄情况。不保证报名成功或提供酒水。
- 对照活动链接、主办方和时间。合并别名，保留独立场次，标出冲突。不能仅凭共用日历判重。
- 按 `date` 和 `start_time_24h` 排序，null 置后。展示 `time` 原文。核对跨夜结束日期和每日时段。提示重叠，预留从末站展位或上一场出发的交通时间。不猜测未公布地址。
- 提供日期、时间、场地、主办方、费用、入场要求及公开报名原链接。保留未知项。链接缺失或指向日历时建议按完整标题搜索。不代订或提交个人信息。
