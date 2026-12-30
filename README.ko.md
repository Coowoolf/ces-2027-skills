![CES 2027](assets/hero.jpg)

# CES 2027 Agent Skills

**낮에는 전시장을, 밤에는 파티를 누비세요.**

[English](README.md) | [简体中文](README.zh-CN.md) | [한국어](README.ko.md) | [日本語](README.ja.md)

[![License MIT](https://img.shields.io/badge/License-MIT-blue)](LICENSE) ![Skills 2](https://img.shields.io/badge/Skills-2-purple) ![Exhibitors 4528](https://img.shields.io/badge/Exhibitors-4528-00796B) ![Events 462](https://img.shields.io/badge/Events-462-D35400) ![CES 2027 Jan 6–9](https://img.shields.io/badge/CES_2027-Jan_6%E2%80%939-174EA6)

| 시간대 | 스킬 | 기능 |
| --- | --- | --- |
| 낮 | [ces-exhibitor-guide](ces-exhibitor-guide/SKILL.md) | 참가사와 부스를 찾고 홀별 관람 동선을 짭니다. |
| 밤 | [ces-side-events](ces-side-events/SKILL.md) | 파티와 리셉션을 비교하고 입장 조건과 신청 링크를 확인합니다. |

## 30초 만에 시작하기

Node.js 설치 후 프로젝트에서 [skills CLI](https://github.com/vercel-labs/skills)를 실행하고 선택 화면에서 두 스킬을 모두 고르세요.

```sh
npx skills add Coowoolf/ces-2027-skills
```

하나만 설치하려면 해당 명령을 실행하세요.

```sh
npx skills add Coowoolf/ces-2027-skills --skill ces-exhibitor-guide
npx skills add Coowoolf/ces-2027-skills --skill ces-side-events
```

### 수동 설치

**`data/`를 포함한 스킬 폴더 전체를 복사하세요. SKILL.md만 복사하면 명단과 일정이 빠집니다.**

| 에이전트 | 프로젝트 | 개인 |
| --- | --- | --- |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/` | `~/.claude/skills/` |
| [Codex](https://developers.openai.com/codex/skills/) | `.agents/skills/` | `~/.agents/skills/` |
| [Grok Build](https://docs.grok.com/build/features/skills-plugins-marketplaces) | `.grok/skills/` | `~/.grok/skills/` |
| [Cursor](https://cursor.com/docs/context/skills) | `.cursor/skills/` | `~/.cursor/skills/` |
| [Muse Code](https://meta-models.github.io/muse-code-sdk/next/guides/extend/skills/) | `.agents/skills/` | — |

**[Claude 앱](https://support.claude.com/en/articles/12512180-use-skills-in-claude)** 에서는 ZIP을 업로드합니다. 스킬별로 전체 폴더가 압축 파일 최상위에 오도록 따로 압축하세요. Skills에서 **Upload a skill**을 선택해 각각 올리세요.

## 질문과 답변 예시 세 가지

**노스홀에서 휴머노이드 부스를 어떤 순서로 볼까요?**

LVCC 노스홀 추천 순서입니다. [배치도](https://exhibitors.ces.tech/8_0/floorplan/)를 보고 입구에서 가까운 곳부터 시작하세요.

X-Humanoid **10535** → Noetix **12335** → LimX **12913** → Unitree **13331** → Booster **13338**

**Unitree는 어디에 있나요?**

**LVCC North Hall #13331**입니다. 공식 등록명은 [Unitree Robotics YuShu Technology Co., Ltd.](https://exhibitors.ces.tech/8_0/exhibitor/exhibitor-details.cfm?exhid=0013A00001eYtNpQAK)입니다.

**1월 7일 저녁 베네시안 근처 행사 세 곳을 추천해 주세요.**

| PST | 행사 및 신청 | 장소 | 입장 조건 |
| --- | --- | --- | --- |
| 17:00–19:00 | [Food Tech & Hardware Founders Happy Hour](https://luma.com/atv4gnok) | The Venetian | 무료, 승인 필요 |
| 18:30–20:30 | [Hong Kong Tech Networking Reception](https://luma.com/bc77m31w) | Electra Cocktail Club, The Palazzo | 신청 후 승인 시 무료 |
| 21:00–23:00 | [Tech Singles Lifestyle](https://cespartylist.com/event/tech-singles-lifestyle-event-during-ces-2027/) | Bellini Bar, The Venetian | 무료, RSVP 필수 |

첫 두 행사는 **18:30–19:00**에 겹칩니다. 리셉션에 제시간에 가려면 첫 행사에서 일찍 나오세요.

## 수록 범위와 데이터

![CES 2027 참가사 지도](assets/exhibitor-map.jpg)

[참가사 4,528건](ces-exhibitor-guide/data/exhibitors.md) 중 부스나 방 번호가 미정(**TBA**)인 항목은 21건이며 `voice-ai` 태그가 붙은 곳은 45개사입니다. [행사 462건](ces-side-events/data/events.md)은 라스베이거스 388건과 베이 지역 74건입니다.

2026-12-29 기준 [CES 공식 디렉터리](https://exhibitors.ces.tech/8_0/explore/exhibitor-gallery.cfm)에 등재된 4,527개사를 모두 수록하고 Kyocera 부스 내의 Engineered Arts를 별도로 추가했습니다.

행사는 주로 [Luma 공개 캘린더](https://luma.com/ces)와 커뮤니티 정리표에서 수집했습니다. [colinyao.com/ces](https://colinyao.com/ces)는 작성자가 선별해 관리하는 공개 CES 행사 페이지입니다.

## 저장소 구조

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

## 감사의 글

부대 행사 데이터 대부분을 제공한 커뮤니티 표를 정리해 주신 **MonteCristo1225** 님(위챗 공식 계정 **MonteCristo1225**)께 감사드립니다.

참가사 정보를 대조하고 음성 AI 명단을 검증해 준 xAI의 Grok 에이전트 **Kiri**에게 감사드립니다.

전시 시즌에는 [행사 데이터 일일 갱신 안내](scripts/refresh-side-events.md)를 따르세요. 최신 데이터를 받으려면 설치한 사본을 업데이트하세요.

**라이선스 범위**　MIT는 이 저장소의 스킬 지침과 스크립트에만 적용됩니다. 참가사 및 행사 정보의 저작권은 각 주최자와 원출처에 있습니다.

## 기여 방법

이슈나 풀 리퀘스트에 항목명, 수정 내용, 공개 출처 URL을 적어 주세요. JSON과 Markdown을 함께 갱신해 주세요.

**CES 2028** — 두 데이터셋에 모두 `edition` 필드가 있습니다. 내년에는 날짜, 동선, 출처를 포함한 데이터 계층만 교체하고 스킬 이름과 스키마를 유지하세요.

## 유의 사항

부스, 일정, 가격, 입장 조건은 바뀔 수 있습니다. 방문 전에 CES 공식 디렉터리와 주최 측 페이지를 확인하세요. 이 독립 프로젝트는 CES 또는 CTA와 제휴 관계가 없습니다.

## 라이선스

[MIT](LICENSE) © 2026–2027 Colin Yao
