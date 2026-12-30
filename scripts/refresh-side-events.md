# Daily CES side-event refresh

Run once a day during show season from the repository root. Use the Pacific calendar date. This is a maintainer procedure for an agent with web, repository write and Git access.

## Gather public listings

1. Read `ces-side-events/data/events.json`. Take the inclusive local start-date window from `window` and use `America/Los_Angeles` for timestamp conversion before filtering. For this edition use December 27–January 4 for Bay Area pre-CES, January 4–9 for Las Vegas and January 10–15 for Bay Area post-CES. Include both areas on January 4. Check the Bay Area calendars and search for San Francisco, San Jose and Silicon Valley alongside the Las Vegas searches below.
2. Refresh the CES 2027 After Party & Side Events community sheet curated by MonteCristo1225. It supplies about 70% of listings. Diff it against the current data for additions, changes and removals before checking Luma.
3. Browse [Las Vegas](https://luma.com/las-vegas), [CES](https://luma.com/ces), [unofficials](https://luma.com/unofficials), [Agentics](https://luma.com/agentics) and [Synexis](https://luma.com/synexisvc). Follow public pagination through the window. Search lu.ma and luma.com by edition, each date, Las Vegas, party, dinner, mixer, breakfast, demo, meetup and coffee. Check linked calendars and revisit existing RSVP pages for changes. Include the Strip and adjoining convention venues. Exclude unrelated, online-only, canceled and private events.
4. Read the public event page, including public structured event data. Verify names, host, start and end, venue, admission and ticket tiers. Strip tracking parameters. Never infer an address from a map pin. Respect access limits. Record any missing pages or rate limits in coverage. Preserve earlier verified rows when a fetch fails.
5. Check [colinyao.com/ces](https://colinyao.com/ces), the author's public selection of CES events. Record only public listing details and admission rules.

## Merge and validate

- Strip trailing path slashes and utm_* parameters before comparing links. Match canonical public event URLs first (exclude shared calendars, organizer pages and `unknown`) to detect reschedules and title changes. For the primary duplicate key use normalized name plus local start date. Decode HTML entities, normalize Unicode with NFKC, case-fold, replace punctuation with spaces and collapse whitespace. Treat joined and spaced edition strings such as `CES2027` and `CES 2027` as equivalent. Review alternate titles against host, venue and time before merging. Check the public page for conflicting times or admission rules. Keep unresolved pairs separate and report them. Preserve recurring nights. Manually review collisions before merging, especially when date, time, venue or cost conflict.
- When two listings for the same event conflict, the organizer's own Luma page wins over the community spreadsheet and other secondary sources. Merge into the Luma record and keep the other title in `alt_names`.
- Prefer verified Luma facts. Use `luma` for new Luma rows and preserve the original source on matches. Fill gaps from verified supplemental facts only if publicly disclosed. At refresh time, remove any event the organizer confirms is canceled. Never keep canceled events as flagged listings. Remove newly private listings too. Retain an earlier source when no new facts can be verified.
- Keep the twelve original string fields nonempty. Add the following derived fields. Use `unknown` for missing values, except that name, date, source, category, location_area and phase must be known. Use English, preserving proper names.

| Field | Validation |
| --- | --- |
| name, organizer, venue | Public text only. A city alone is insufficient for venue. |
| date, time | ISO date in range. Local 24-hour HH:MM, optionally followed by an en dash and end time. Include the end date before the end time when it changes. End must follow start. |
| start_time_24h | Parse the start from time as HH:MM or use JSON null. Preserve the display text. |
| alt_names | Optional array of distinct alternate titles from merged listings. |
| category | Choose the closest existing category or document a new one. |
| cost | free, paid, invite-only, application or unknown. Explain mixed tiers in notes. |
| rsvp_url | Public HTTPS event or calendar link without credentials, personal tokens or referrals, or unknown. |
| source | Verified values in use are `community-sheet`, `luma`, `colinyao.com/ces`, `partiful.com`, `jixiao361.com`, `orbbec.com`, `svtr.ai`, `confs.ai` and `caifuhao.eastmoney.com`. Add new public organizer, ticketing or listing domains only after verification. Preserve existing attribution on matches. |
| location_area, phase | Las Vegas with ces-week, or Silicon Valley with pre or post. |
| notes | Public admission, schedule, location and registration details only, otherwise unknown. |

## Publish the snapshot locally

Sort by date and start_time_24h with unknown times last. Preserve the existing order for ties. Update count, sources, coverage and last_updated in JSON and mirror all top-level fields except `events` in the YAML header of `ces-side-events/data/events.md`. Repeat coverage below the title. Rebuild the Markdown tables grouped by date, escaping pipes and HTML. Parse JSON again, verify unique keys, compare every table row and review the diff for private content. Report additions, changes, removals, total and gaps. If all sources failed, leave the previous snapshot date intact.

## Release checklist

After any data change, complete these steps in order.

1. Rebuild the Markdown mirror and compare every field in order between `events.json` and `events.md`. Require zero mismatches. If exhibitor data changed, verify the exhibitor files the same way.
2. Update all counts in the eight SKILL files (four per skill) and four READMEs, including shields.io badge values.
3. Re-run the jq and Python example queries in both skills’ `SKILL.md` files to confirm the JSON formatting still parses and the results agree.
4. Only after these checks pass, stage the updated data and documentation, commit and push. For a changed snapshot use the commit format `Refresh CES side events YYYY-MM-DD (+N added, M updated, K removed)`.
