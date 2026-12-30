---
name: ces-exhibitor-guide
description: CES 참가사를 찾고 국가나 주제별로 부스를 필터링해 관람 동선을 계획합니다.
---

# CES 참가사 안내

[English](SKILL.md) | [简体中文](SKILL.zh-CN.md) | [한국어](SKILL.ko.md) | [日本語](SKILL.ja.md)

## 데이터 파일 위치

모든 `data/` 경로는 사용자의 작업 위치와 관계없이 이 SKILL.md가 있는 디렉터리를 기준으로 합니다. 그곳에서 명령을 실행하세요.

**`exhibitors.json` 또는 `events.json` 전체를 컨텍스트나 메모리에 읽어 들이지 마세요.** 레코드 배열 앞의 헤더 메타데이터(`edition`, `last_updated`, `sources`, `coverage`)만 확인하세요. 조회 시 항상 명령줄에서 필터링하세요. 셸이 없으면 파일 검색이나 grep 도구로 [data/exhibitors.md](data/exhibitors.md)를 검색하세요.

CES 2027 · 2026-12-29 · 참가사 4,528건 · TBA 21건 · voice-ai 45개사 · 행사 463건

## 부스 검색

2026-12-29 기준 [공식 디렉터리](https://exhibitors.ces.tech/8_0/explore/exhibitor-gallery.cfm)에 등재된 4,527개사를 모두 수록하고 Kyocera 부스 내의 Engineered Arts를 별도로 추가했습니다.

여러 기업이 참여하는 공동관에는 하나의 부스 번호가 배정되기도 합니다. 예를 들어 50871번 부스에는 15개사가 참여합니다. 부스 번호가 같아도 데이터 오류가 아니므로 행사장과 전시홀을 확인해 원하는 기업을 찾으세요.

**Dreame(追觅)는 어디에 있나요?** CES 공식 공개 명단에는 없습니다. [specslib](https://specslib.com/en/news/dreame-ces-2027-return-meeting-room-jd-funding-2026/) 보도에 따르면 Venetian Expo 3층 Murano 3201A에서 예약제로 비공개 미팅을 진행합니다. 언론 보도이며 공식 명단에서 확인된 정보는 아닙니다.

아래 예에서 `category`는 문자열, `tags`는 문자열 배열, `profile`은 CES 공식 참가사 페이지 URL입니다. 나머지는 문자열이며 `unknown`은 결측값입니다.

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

이름은 대소문자 구분 없이 완전 일치부터 찾고 부분 일치로 넓히세요. 국가(대소문자 무시), 분야 텍스트, 태그 포함 조건을 모두 적용하세요. 아래 두 명령은 제공된 JSON 형식에서 한국 로봇 참가사를 찾습니다.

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

`humanoid`, `robot-dog`, `service-robot`, `robotics`, `voice-ai`, `ai-infrastructure`, `smart-home` 등의 태그는 일부에만 붙습니다. 결과가 적으면 이름이나 분야로 넓히세요.

이름, 장소, 부스, 특징, 위치 관련 주의 사항과 프로필을 제시하고 요청 시 웹사이트를 추가하세요. 다른 프로필은 분리하세요. TBA는 장소만 유지하고 번호를 추측하지 마세요. 프로필이나 결과가 없으면 불참을 단정하지 말고 공식 검색을 안내하세요.

## 동선 계획

`routes` 또는 Markdown 추천 지점에서 피지컬 AI, 스마트 홈, 차량 AI를 선택하세요. 단지와 홀별로 부스를 확인하고 시연을 보장하지 말고 질문을 하나씩 제안하세요. 부스와 프로필이 같은 별칭은 합치고 무관한 회사가 같은 부스를 쓰면 확인을 요청하세요.

홀별로 묶고 [배치도](https://exhibitors.ces.tech/8_0/floorplan/)에서 입구와 통로를 확인하세요. 미확인 순서는 제안으로 표시하세요. 번호만으로 거리나 접근성을 판단할 수 없습니다. 대기와 이동 시간을 두고 TBA를 분리하며 스위트 출입 조건과 일정 충돌을 확인하세요.

저녁 계획이 필요하고 `ces-side-events`가 설치되어 있으면 마지막 방문지와 종료 시각을 전달하세요. 없으면 별도 설치를 안내하세요.
