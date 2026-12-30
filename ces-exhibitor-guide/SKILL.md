---
name: ces-exhibitor-guide
description: Find CES exhibitors, filter booths by country or topic and plan walking routes.
---

# CES exhibitor guide

[English](SKILL.md) | [简体中文](SKILL.zh-CN.md) | [한국어](SKILL.ko.md) | [日本語](SKILL.ja.md)

## Locate the data

Resolve every `data/` path from the directory containing this SKILL.md, regardless of the user's working directory. Run commands there.

**Never read all of `exhibitors.json` or `events.json` into context or memory.** Inspect only header metadata before the record array (`edition`, `last_updated`, `sources`, `coverage`). Always filter records on the command line. Without a shell, use file search or a grep tool on [data/exhibitors.md](data/exhibitors.md).

CES 2027 · 2026-12-29 · 4,528 exhibitors · 21 TBA · 45 voice-ai · 462 events

## Find a booth

The guide includes all 4,527 exhibitors in the [official directory](https://exhibitors.ces.tech/8_0/explore/exhibitor-gallery.cfm) as of 2026-12-29 and one manual entry for Engineered Arts inside Kyocera’s booth.

Some booth numbers are shared pavilions that host many companies — for example, booth 50871 hosts 15 companies. A shared booth number is not a data error; check the venue and hall to find the right company.

**Where is Dreame?** Dreame is absent from the public CES directory. [specslib](https://specslib.com/en/news/dreame-ces-2027-return-meeting-room-jd-funding-2026/) reports private, appointment-only meetings in Murano 3201A, Venetian Expo Level 3. This is a media report. The official directory does not confirm the room.

In this record, `category` is a string, `tags` an array of strings and `profile` the official CES profile URL. Other fields are strings. Treat `unknown` as missing.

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

Match names case-insensitively, exact first, then partial. Combine country (ignore case), category text and tag membership with AND. Either command finds South Korean robotics exhibitors in the supplied JSON format.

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

Tags such as `humanoid`, `robot-dog`, `service-robot`, `robotics`, `voice-ai`, `ai-infrastructure` and `smart-home` are selective. Expand sparse results by name or category.

Give the name, venue, booth, highlight, location warnings and profile. Add the website on request. Keep distinct profiles separate. For TBA, keep the venue and never guess a number. For missing profiles or matches, offer the directory search without assuming absence.

## Plan a route

Choose embodied AI, connected home or in-car AI from `routes` or the Markdown stops. Match each booth to campus and hall. Include a question per stop without promising demos. Combine aliases sharing a booth and profile. Flag unrelated booth sharers for review.

Group by hall. Check entrances and access on the [floor plan](https://exhibitors.ces.tech/8_0/floorplan/). Label unverified order as suggested. Numbers alone cannot establish distance or accessibility. Allow for queues and transfers, separate TBA stops, check suite access and flag appointment conflicts.

For evening plans, pass the last stop and finish time to `ces-side-events` if installed. Otherwise suggest installing it separately.
