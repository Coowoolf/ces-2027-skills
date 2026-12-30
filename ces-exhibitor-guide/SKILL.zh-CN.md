---
name: ces-exhibitor-guide
description: 查找 CES 展商，按国家或主题筛选展位并规划参观路线。
---

# CES 展商指南

[English](SKILL.md) | [简体中文](SKILL.zh-CN.md) | [한국어](SKILL.ko.md) | [日本語](SKILL.ja.md)

## 数据文件定位

所有 `data/` 路径均相对于本 SKILL.md 所在目录，与用户当前工作目录无关。请在技能目录执行命令。

**禁止将 `exhibitors.json` 或 `events.json` 整文件读入上下文或内存。** 仅读取记录数组之前的头部元数据（`edition`、`last_updated`、`sources`、`coverage`）。查询一律用命令行过滤。没有 shell 时用文件检索或 grep 工具搜索 [data/exhibitors.md](data/exhibitors.md)。

CES 2027 · 2026-12-29 · 4,528 条展商记录 · 21 条 TBA · 45 家 voice-ai · 462 场活动

## 查找展位

指南收录了 2026-12-29 [官方目录](https://exhibitors.ces.tech/8_0/explore/exhibitor-gallery.cfm)中的全部 4,527 家展商，另人工补录了位于 Kyocera 展位内的 Engineered Arts。

有些展位号对应多家企业共用的联合展区，例如 50871 号展位有 15 家企业参展。多家企业共用展位号并非数据错误，请核对场馆和展厅，找到目标企业。

**追觅（Dreame）在哪里？** CES 官方公开目录未列出追觅。据 [specslib](https://specslib.com/en/news/dreame-ces-2027-return-meeting-room-jd-funding-2026/) 报道，追觅改在 Venetian Expo L3 Murano 3201A 私人会议室预约闭门参展。**媒体报道、非官方目录信息。**

下例中 `category` 为字符串，`tags` 为字符串数组，`profile` 为 CES 官方展商主页 URL。其余字段均为字符串。`unknown` 表示缺失。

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

名称忽略大小写，先精确再部分匹配。国家（忽略大小写）、品类文本与标签成员条件取交集。以下任一命令可按所附 JSON 格式筛选韩国机器人展商。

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

`humanoid`、`robot-dog`、`service-robot`、`robotics`、`voice-ai`、`ai-infrastructure` 和 `smart-home` 等标签仅覆盖部分展商。结果少时按名称或品类扩大搜索。

列出名称、场馆、展位、亮点、位置核验提示及主页。按需附官网。不同主页分列。TBA 保留场馆，不推测编号。缺主页或未命中时建议查官方目录，不断言缺席。

## 规划路线

从 `routes` 或 Markdown 推荐站点中选具身智能、智能家居或车载 AI。按园区和展厅核对展位。每站给一个问题，不保证有演示。同展位同主页的别名合并，无关公司共用展位则提示核实。

按展厅分组，用[平面图](https://exhibitors.ces.tech/8_0/floorplan/)核对入口和通道。未核实的顺序标为建议。仅凭编号无法判断距离和无障碍通行。预留排队和转场时间，单列 TBA，确认套房准入并标出预约冲突。

需要晚间安排时，若已安装 `ces-side-events`，传递最后一站和结束时间。否则提示可另装该技能规划晚间。
