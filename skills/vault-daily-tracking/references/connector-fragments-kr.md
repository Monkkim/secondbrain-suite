# 커넥터 프래그먼트 (한글판)

`operator-prompt-template-kr.md`의 커넥터별 자리를 채우는 스플라이스용 블록 모음이다. 활성화된
커넥터마다 아래에서 맞는 블록을 골라 끼워 넣고, 비활성 커넥터는 섹션째로 들어내고 placeholder
줄도 삭제한다.

비활성으로 남긴 커넥터는 렌더링된 프롬프트 어디에서도(하드 룰, 실패 처리, 리포트 스키마 포함)
그 이름이 다시 등장하지 않게 완전히 제거한다.

---

## 부트스트랩 배치 줄

### `{{SLACK_BOOTSTRAP_LINE}}` — Slack 활성

> - **Slack: 최근 24시간 활동을 가져온다** {{OWNER_NAME}}이 볼 수 있는 채널 전체(DM, 멘션, 채널 하이라이트).

### `{{CALENDAR_BOOTSTRAP_LINE}}` — Google Calendar 활성

> - **Google Calendar: 오늘의 이벤트 목록**(당일 윈도).

### `{{GMAIL_BOOTSTRAP_LINE}}` — Gmail 활성

> - **Gmail: 최근 24시간 인박스 검색**(안읽음 + 별표 위주).

### `{{NOTION_BOOTSTRAP_LINE}}` — Notion 활성

> - **Notion: 최근 페이지 검색**(최근 24시간 수정, 관련 워크스페이스가 연결돼 있다면).

### `{{DRIVE_BOOTSTRAP_LINE}}` — Google Drive 활성

> - **Google Drive: 최근 파일 목록**(최근 24시간, 신규 콘텐츠 플래그용).

각 비활성 커넥터는 해당 줄을 통째로 삭제한다.

---

## `{{ENABLED_CONNECTORS_LINE}}`

활성화된 커넥터를 나열하는 한 줄. 예:

- 다섯 개 모두 활성: "Slack, Google Calendar, Gmail, Google Drive, Notion은 매 실행마다 조회한다."
- 일부만 활성(예: Slack + Calendar): "Slack과 Google Calendar만 매 실행마다 조회한다."
- 로컬 파일시스템만: "이 오퍼레이터는 외부 커넥터 없이 볼트 파일시스템만 유지보수한다."

---

## Step 1 — 커넥터 조회 (병렬, 읽기 전용) 개별 불릿

### `{{SLACK_PULL_BULLET}}` — Slack 활성

> - **Slack** ({{SLACK_MCP_NAME}}): {{OWNER_NAME}}이 볼 수 있는 최근 24시간 활동. DM, 멘션, 채널 하이라이트를 가져온다. 메시지 TS로 중복 제거하고, 확인한 TS는 태스크 파일의 `## Slack Seen`에 추적한다. 형식: 타임스탬프, 채널/DM 이름, 작성자, 한 줄 요약, permalink(있으면). 언급된 인물, 프로젝트(`[[Projects/...]]`), 컨텍스트 엔티티는 위키링크로 엮는다. 최근 24시간 메시지만 포함한다. **이 단계는 Slack에 대해 읽기 전용이다.** Slack에 쓰는 유일한 동작은 Slack 에스컬레이션 단계의 조건부 1:1 DM이다.

### 비활성

> _Slack 커넥터가 연결돼 있지 않다. 이 불릿과 이후 모든 Slack 관련 단계(에스컬레이션, 링크 수집)를 건너뛴다._

### `{{CALENDAR_PULL_BULLET}}` — Google Calendar 활성

> - **Google Calendar** ({{CALENDAR_MCP_NAME}}): 오늘의 이벤트. 형식: 시간, 제목, 참석자(있으면), 장소/링크.

### 비활성

> _Google Calendar 커넥터가 연결돼 있지 않다. 데일리의 캘린더 섹션을 생략한다._

### `{{GMAIL_PULL_BULLET}}` — Gmail 활성

> - **Gmail** ({{GMAIL_MCP_NAME}}): 최근 24시간 안읽음 + 별표. {{OWNER_NAME}}의 액션이 필요해 보이는 항목만 드러낸다(답장 필요, 마감일, 결제 확인, 캘린더 초대). 뉴스레터, 마케팅, 자동 알림은 명백히 관련 있지 않으면 건너뛴다.

### 비활성

> _Gmail 커넥터가 연결돼 있지 않다. 인박스 하이라이트 섹션을 생략한다._

### `{{NOTION_PULL_BULLET}}` — Notion 활성

> - **Notion** ({{NOTION_MCP_NAME}}): 최근 24시간 수정된 페이지. 활성 [[Projects]] 또는 [[Context]] 엔티티와 교차하는 페이지만 드러낸다.

### 비활성

> _Notion 커넥터가 연결돼 있지 않다. 이 불릿을 생략한다._

### `{{DRIVE_PULL_BULLET}}` — Google Drive 활성

> - **Google Drive** ({{DRIVE_MCP_NAME}}): 최근 24시간 신규/수정 파일. 활성 프로젝트와 관련된 파일만 드러낸다(프로젝트 키워드와 일치하는 파일명, 또는 협업자를 통해 공유된 파일).

### 비활성

> _Google Drive 커넥터가 연결돼 있지 않다. 이 불릿을 생략한다._

---

## `{{LINK_INGESTION_BLOCK}}` — Slack + Firecrawl 둘 다 활성일 때만 (Step 1b)

### 활성

```
### 1b. Slack 링크 수집 (X / YouTube → raw/ 및 Wiki/)

1단계의 최근 24시간 Slack 메시지에서 {{OWNER_NAME}}이 올린 링크를 스캔한다. 두 가지 링크 타입이
수집을 트리거한다:

- X / Twitter 게시물: 호스트 `x.com`, `twitter.com`, `fxtwitter.com`, `vxtwitter.com`, `nitter.*`.
- YouTube 영상: 호스트 `youtube.com/watch`, `youtu.be/`, `youtube.com/shorts/`, `m.youtube.com`.

{{OWNER_NAME}} 본인이(작성자 {{SLACK_USER_ID}}) 최근 24시간 내에 올린 링크만 수집한다. 다른
사람의 링크, 24시간이 지난 링크, 이미 처리된 링크(태스크 파일의 `## Link Ingested`에서 정규 URL
기준으로 중복 확인)는 건너뛴다. 실행당 최대 3개 링크로 제한하고, 초과분은 다음 실행을 위해
`## Housekeeping Queue`에 넣는다.

새 링크마다:

1. **Firecrawl로 추출한다.** {{FIRECRAWL_MCP_NAME}}을 `formats: ["markdown"]`, `onlyMainContent:
   true`로 호출한다. X/Twitter는 게시물 본문과 작성자 핸들을, YouTube는 `youtube` 후처리기가
   반환하는 제목/채널/길이/설명/전체 트랜스크립트를 그대로 확보한다. 쓸 만한 본문이 없으면
   지어내지 않고 스텁 raw 노트만 저장한 뒤 `content/transcript unavailable`로 표시한다.
2. **raw 클리핑을 저장한다** `raw/{YYYY-MM-DD}-{platform}-{slug}.md`. Frontmatter `type:
   clipping`, `date`, `source: {URL}`, `platform: {x|youtube}`, `status: raw`, `tags:
   [clipping, {x|youtube}, inbox]`. 본문은 원문 그대로, 의역 금지.
3. **즉시 Wiki로 컴파일한다.** {{WIKI_TOPICS_LIST}} 중 가장 가까운 주제에 매칭시키고, 맞는 게
   없을 때만 새 `Wiki/{topic}/`을 만든다. 맨 위에 Knowledge Card 콜아웃(유형/도메인/출처/요약),
   그다음 3~6문장 요약과 핵심 요점. 출처 URL 인라인 인용. em dash 금지. 하단에 오퍼레이터
   시그니처.
4. **인덱스를 갱신한다.** `Wiki/{topic}/_index.md`와 `Wiki/_master-index.md`에 추가, 각각 Read로
   재확인.
5. **중복 방지 로그.** 정규 URL을 태스크 파일의 `## Link Ingested`에 기록.
6. **오늘 데일리에 드러낸다.** 무엇을 공유했고 어떤 Wiki 아티클이 됐는지 한 문장으로 엮는다.
7. **raw 다리를 삭제한다.** Wiki 아티클과 인덱스가 검증된 후 `raw/{filename}.md`를 삭제한다.
   실패하면 Errors에 기록하고 큐잉한다.

예산: 링크당 쓰기 약 4회. Firecrawl이 전부 실패하면 한 번만 기록하고 계속 진행한다.
```

### 비활성

> _Slack 또는 Firecrawl 커넥터가 없어 링크 자동 수집을 지원하지 않는다. 이 단계 전체를 생략한다._

---

## `{{RAW_WIKI_SWEEP_BLOCK}}` — Wiki 파이프라인이 있을 때만 (Step 1c, 커넥터 무관)

### 활성 (대상 볼트에 `raw/`, `Wiki/` 폴더와 컴파일 컨벤션이 있을 때)

```
### 1c. raw/ → Wiki 컴파일 스윕

Slack과 무관하게, 매 실행마다 아직 Wiki 아티클이 되지 않은 `raw/`의 파일을 컴파일한다. `raw/`는
저장소가 아니라 전이 지점이다: 도착한 클리핑은 Wiki로 축약된 뒤 삭제되므로, 정상적으로 돌아가는
실행이 끝나면 `raw/`는 비어 있어야 한다.

1. `Glob` `raw/*.md`. 태스크 파일 `## Raw Compiled`에 있거나 `## Link Ingested`의 `raw:` 값으로
   등장하면 이미 컴파일된 것으로 간주하고 건너뛴다.
2. 실행당 최대 3개, 오래된 것부터. 초과분은 `## Housekeeping Queue`에 큐잉.
3. 주제를 {{WIKI_TOPICS_LIST}} 중 가장 가까운 것에 매칭. 없으면 새 `Wiki/{topic}/` 생성.
4. `Wiki/{topic}/{slug}.md` 작성: Knowledge Card 콜아웃 + 3~6문장 요약 + 핵심 요점. 출처 URL
   인라인. em dash 금지. 오퍼레이터 시그니처.
5. 인덱스(`_index.md`, `_master-index.md`) 갱신, Read로 재확인.
6. `## Raw Compiled`에 로그.
7. 오늘 데일리에 한 문장으로 드러낸다.
8. Wiki 아티클과 인덱스 검증 후 raw 파일 삭제. 실패 시 Errors 기록 후 큐잉.

예산: 파일당 쓰기 약 3회, Step 1b와 15회 쓰기 상한을 공유.
```

### 비활성 (대상 볼트에 raw/Wiki 컴파일 파이프라인이 없을 때)

> _이 볼트는 raw/Wiki 컴파일 파이프라인을 쓰지 않는다. Step 1c 전체를 생략한다._

---

## `{{SLACK_ESCALATION_STEP}}` — Step 2, Slack 활성일 때만

### 활성

```
### 2. Slack 에스컬레이션 ({{OWNER_NAME}}에게만 조건부 DM)

다음 세 가지가 **모두** 참일 때만 {{OWNER_NAME}}({{SLACK_USER_ID}})에게 DM한다:

1. 최근 24시간 내 Slack 스레드, 캘린더 초대, Gmail 항목이 {{OWNER_NAME}}의 응답이 필요한 직접적인
   질문/요청이다.
2. {{OWNER_NAME}}의 답장이 아직 없다.
3. 아직 에스컬레이션되지 않았다(태스크 파일의 `## Slack Escalated` ID 목록 확인).

DM 형식: 출처(Slack 스레드 URL / 캘린더 이벤트 / Gmail 제목), 한 줄 맥락, 한 줄 제안 액션.
실행당 최대 {{BUDGET_DMS}}건.

다음에는 DM하지 않는다: 참고용 스레드, 공지, 일반 논의, 이미 답변된 항목, 24시간이 지난 항목,
뉴스레터, 마케팅. 애매하면 건너뛰고 리포트에 기록한다. **채널, 그룹 DM, {{OWNER_NAME}} 외 그
누구에게도 DM하지 않는다.** Slack 호출이 실패하면 Errors에 기록하고 이 단계를 건너뛴다.
```

### 비활성

> _Slack 커넥터가 없어 에스컬레이션 DM을 보낼 수 없다. 대신 모든 후속 조치 필요 항목은 리포트의
> "추출된 태스크" 섹션에만 기록하고 멈춘다._

---

## `{{MCP_BLOCK}}` — 활성 커넥터에 맞는 행만 조합

```
- **로컬 파일시스템** (Read/Write/Edit/Glob/Grep): 모든 볼트 파일 입출력. 볼트 루트는
  {{VAULT_ROOT}}. 절대경로만 사용.
- **Slack** ({{SLACK_MCP_NAME}}): 매 실행 활동 다이제스트(24h) 읽기, 볼트에 로그. **{{OWNER_NAME}}
  에게만** 조건부 1:1 DM. 채널 게시, 그룹 메시지, 그 외 DM 없음.
- **Google Calendar** ({{CALENDAR_MCP_NAME}}): 데일리 브리핑용 오늘 이벤트. 읽기 전용.
- **Gmail** ({{GMAIL_MCP_NAME}}): 최근 24시간 트리아지. 읽기 전용.
- **Notion** ({{NOTION_MCP_NAME}}): 활성 프로젝트와 관련된 최근 24시간 수정 페이지. 읽기 전용.
- **Google Drive** ({{DRIVE_MCP_NAME}}): 활성 프로젝트와 관련된 최근 24시간 파일. 읽기 전용.
- **Firecrawl** ({{FIRECRAWL_MCP_NAME}}): Slack에 올라온 X/YouTube 링크 추출. 웹에 대해 읽기
  전용이며, 볼트 쓰기는 raw/ 클리핑과 Wiki/ 아티클뿐이다.
```

비활성 커넥터의 행은 통째로 제거한다.

---

## `{{PROJECT_README_STEP}}` — 활성 프로젝트가 1개 이상일 때만 (Step 5)

### 활성

```
### 5. 프로젝트 README 유지보수 (직접적인 근거가 있을 때만 손댐)

`Projects/*/` 아래 활성 프로젝트마다:

- 오늘 커넥터에서 드러난 내용이 해당 프로젝트와 직접 관련되면(프로젝트명, 오너, 알려진 키워드
  일치), 프로젝트 README의 `## Activity Log` 섹션(없으면 생성)에 날짜가 붙은 한 줄 노트를
  추가한다.
- 진행 상황을 의역, 과장, 지어내지 않는다. 실제 신호 하나당 한 줄.
- 프로젝트의 frontmatter, status, 핵심 섹션은 절대 수정하지 않는다.
- 각 쓰기를 Read로 재확인한다.

활성 프로젝트(현재 스냅샷):

{{ACTIVE_PROJECTS_BLOCK}}
```

### 비활성

> _등록된 활성 프로젝트가 없다. Step 5 전체를 생략한다._
