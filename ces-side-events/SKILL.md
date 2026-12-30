---
name: ces-side-events
description: Find CES parties, receptions, dinners and RSVP links in Las Vegas and meetups in Silicon Valley before and after CES.
---

# CES side events

[English](SKILL.md) | [简体中文](SKILL.zh-CN.md) | [한국어](SKILL.ko.md) | [日本語](SKILL.ja.md)

## Locate the data

Resolve every `data/` path from the directory containing this SKILL.md, regardless of the user's working directory. Run commands there.

**Never read all of `exhibitors.json` or `events.json` into context or memory.** Inspect only header metadata before the record array (`edition`, `last_updated`, `sources`, `coverage`). Always filter records on the command line. Without a shell, use file search or a grep tool on [data/events.md](data/events.md).

CES 2027 · 2026-12-29 · 4,528 exhibitors · 21 TBA · 45 voice-ai · 463 events

## Check dates and admission

Check `window` and `timezone`. Resolve relative dates in `America/Los_Angeles`. Las Vegas and Silicon Valley both use PST in January. Filter by `location_area` and `phase` first. Las Vegas uses `ces-week`, the wider Bay Area uses `pre` or `post`. Both include January 4. Explain gaps without substituting a different night.

`category` and other base fields are strings. `start_time_24h` is an HH:MM string or null. Optional `alt_names` is an array of strings. Sources include Luma, colinyao.com/ces, `community-sheet` and public listing domains. The organizer's current page takes precedence.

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

Filter by local start date and category. Search names, aliases and organizers for topics. Both examples find titles matching AI or robot with `cost` set to `free` on 2027-01-07 in the supplied JSON format.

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

## Build a shortlist

- Never surface events that are confirmed canceled by the organizer. If a record's notes say it was canceled, exclude it and, when relevant, tell the user it was canceled.
- Respect the budget. Keep `unknown` separate from `free` and `paid`. For `application` and `invite-only`, check `notes` for prices. Flag approvals, invitations, waitlists and sellouts. Never assume registration or drinks are guaranteed.
- Compare event links, hosts and times. Group aliases, preserve distinct sessions and flag conflicts. Shared calendars alone cannot identify duplicates.
- Sort by `date` and `start_time_24h`, nulls last. Display original `time`. Check overnight end dates and daily hours. Flag overlaps and allow travel from the last booth or prior event. Never infer undisclosed addresses.
- Give date, time, venue, organizer, price, entry rules and the exact public RSVP link. Preserve unknowns. For missing or calendar links, suggest searching the exact title. Never book or submit personal details.
