---
name: ces-side-events
description: 라스베이거스의 CES 파티, 리셉션, 만찬과 신청 링크 및 전시 전후 실리콘밸리 모임을 찾습니다.
---

# CES 부대 행사

[English](SKILL.md) | [简体中文](SKILL.zh-CN.md) | [한국어](SKILL.ko.md) | [日本語](SKILL.ja.md)

## 데이터 파일 위치

모든 `data/` 경로는 사용자의 작업 위치와 관계없이 이 SKILL.md가 있는 디렉터리를 기준으로 합니다. 그곳에서 명령을 실행하세요.

**`exhibitors.json` 또는 `events.json` 전체를 컨텍스트나 메모리에 읽어 들이지 마세요.** 레코드 배열 앞의 헤더 메타데이터(`edition`, `last_updated`, `sources`, `coverage`)만 확인하세요. 조회 시 항상 명령줄에서 필터링하세요. 셸이 없으면 파일 검색이나 grep 도구로 [data/events.md](data/events.md)를 검색하세요.

CES 2027 · 2026-12-29 · 참가사 4,528건 · TBA 21건 · voice-ai 45개사 · 행사 468건

## 날짜와 입장 조건 확인

`window`와 `timezone`을 확인하고 상대 날짜는 `America/Los_Angeles` 기준으로 해석하세요. 라스베이거스와 실리콘밸리는 1월에 모두 PST입니다. 먼저 `location_area`와 `phase`로 필터링하세요. 라스베이거스는 `ces-week`, 베이 지역은 `pre` 또는 `post`입니다. 양쪽 모두 1월 4일을 포함합니다. 결과가 없으면 범위를 설명하고 다른 날로 바꾸지 마세요.

`category` 등 기본 필드는 문자열입니다. `start_time_24h`는 HH:MM 문자열 또는 null이며 선택 필드 `alt_names`는 문자열 배열입니다. 출처에는 Luma, colinyao.com/ces, `community-sheet`, 공개 행사 페이지 도메인이 있습니다. 주최 측 최신 페이지를 우선하세요.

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

현지 시작일과 분류로 거르고 이름, 별칭, 주최자에서 주제를 검색하세요. 두 예제 모두 제공된 JSON에서 2027-01-07에 `cost`가 `free`이고 제목에 AI 또는 robot이 들어간 행사를 찾습니다.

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

## 후보 목록 작성

- 주최 측이 취소를 확정한 행사는 절대 추천하지 마세요. `notes`에 취소되었다고 적힌 행사는 제외하고 필요한 경우 사용자에게 취소 사실을 알려 주세요.
- 예산을 지키세요. `unknown`은 `free`, `paid`와 구분하세요. `application`과 `invite-only`는 `notes`에서 가격을 확인하세요. 승인, 초대, 대기, 매진 여부를 표시하세요. 등록이나 음료 제공을 보장하지 마세요.
- 행사 링크, 주최자, 시간을 비교하세요. 별칭은 묶고 다른 회차는 구분하며 불일치를 표시하세요. 공유 캘린더만으로 중복을 판단할 수 없습니다.
- `date`와 `start_time_24h`로 정렬하고 null은 뒤로 보내세요. 원문 `time`을 표시하세요. 자정을 넘기는 종료일과 일별 시간을 확인하세요. 겹치는 일정과 마지막 부스 또는 직전 행사에서의 이동 시간을 고려하세요. 미공개 주소를 추측하지 마세요.
- 날짜, 시간, 장소, 주최자, 비용, 입장 조건과 공개 신청 링크 원문을 제공하세요. 미확인 정보는 그대로 두세요. 링크가 없거나 캘린더면 정확한 제목 검색을 권하세요. 예약하거나 개인 정보를 제출하지 마세요.
