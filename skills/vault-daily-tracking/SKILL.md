---
name: vault-daily-tracking
description: 세컨드브레인(Obsidian 스타일 마크다운 볼트)을 실시간으로 유지보수하는 "볼트 오퍼레이터"를 그 사람의 볼트·Slack ID·Google Calendar·Gmail·Notion·Google Drive에 맞춰 자동으로 세팅하고 스케줄까지 걸어주는 한글 빌더 스킬. 사용자 본인이 아니라 다른 사람(팀원, 고객, 다른 세컨드브레인 소유자)에게 이 자동화를 나눠줄 때 사용한다. 대상자의 볼트에서 CLAUDE.md/Context를 읽어 이름·브랜드·프로젝트를 자동 추론하고, 연결된 커넥터를 라이브로 프로브해 활성/비활성을 판단한 뒤, 캐던스·DM수신자·예산 같은 나머지 정보만 물어보고, 개인화된 오퍼레이터 프롬프트를 그 사람의 볼트에 저장하고 schedule 스킬로 자동 실행을 건다. "실시간 수집 스킬 설치해줘", "볼트 오퍼레이터 세팅해줘", "이 스킬 다른 사람 볼트에 맞게 설정해줘", "vault-daily-tracking 셋업", "데일리 트래킹 세팅해줘" 같은 요청에서 반드시 이 스킬을 사용한다.
---

# Vault Operator 빌더 (한글판)

이 스킬 자신은 매 실행마다 세컨드브레인을 관리하는 오퍼레이터가 **아니다**. 이 스킬은 오퍼레이터를
**만들어주는 빌더**다. 실행하면 대상자의 볼트와 커넥터에 맞춰 개인화된 오퍼레이터 프롬프트를
그 사람의 볼트 안에 생성하고, 자동 실행 스케줄까지 걸어준다.

렌더된 오퍼레이터는 데일리·프로젝트 노트뿐 아니라 **폴더 인덱스 파일을 weekly-lint F9 형식으로
매 실행 순환 유지**한다. 덕분에 대상자가 weekly-lint를 따로 돌리지 않아도 볼트가 상시 감사 통과
상태(발견가능성 체인 유지, frontmatter·em dash·시그니처 정합)로 유지된다. 코호트 배포처럼 여러
볼트에 같은 품질을 보장해야 할 때 특히 유효하다.

한 명(Michael)만을 위해 하드코딩된 예시가 `references/example-filled-michael.md`에 있다. 이 스킬을
실행하면 그 예시와 같은 구조지만, **대상자 본인의** 이름·Slack ID·볼트 경로·활성 프로젝트가 들어간
새 파일을 생성한다.

이 스킬은 **네 단계**를 순서대로 수행한다:

1. **발견(Discover)** — 대상자 볼트가 이미 알고 있는 것을 조용히 읽는다. `Context/`와
   `CLAUDE.md`에서 이름, 브랜드, 볼트 폴더 구조를 뽑아낸다.
2. **부족한 것만 질문(Ask only the gaps)** — 캐던스, 커넥터(라이브 프로브 결과 확인), DM 수신자,
   예산, 시그니처 색. 1단계에서 이미 알아낸 것은 다시 묻지 않는다.
3. **렌더링 후 저장(Render and save)** — 개인화된 프롬프트를 대상자 볼트에 저장한다.
4. **스케줄링(Schedule)** — `schedule` 스킬로 넘겨 자동 실행 트리거를 건다. 사용자가 직접
   `/schedule create`를 실행할 필요가 없게 한다.

## 참조 파일

- `references/operator-prompt-template-kr.md` — 파라미터화된 오퍼레이터 프롬프트 (`{{PLACEHOLDER}}`
  포함, 약 350줄).
- `references/connector-fragments-kr.md` — 커넥터별 스플라이스 블록(Slack/Calendar/Gmail/Notion/
  Drive/Firecrawl, Wiki 파이프라인, 프로젝트 README 단계).
- `references/weekly-lint-alignment-kr.md` — 오퍼레이터 노트를 weekly-lint 감사에 상시 통과시키기
  위한 형식 계약(frontmatter 스키마, 폴더 인덱스 형식, 조율 포인트). 대상자 `CLAUDE.md` 시드 기준.
- `references/example-filled-michael.md` — 참고용 완성 예시(그대로 쓰지 않음, 위 안내 참고).

Phase 2(렌더링)를 시작하기 전에 위 두 참조 파일(템플릿 + 프래그먼트)을 모두 읽는다.

---

## Phase 0 — 조용한 발견 (질문 없음, 쓰기 없음)

이 스킬은 **대상자의 볼트 폴더가 연결된 상태**(Cowork에서 그 폴더를 선택했거나, 로컬에서 그 볼트
안에 있을 때)에서 실행한다. 전부 파일시스템 읽기 전용 작업이다.

1. **cwd/연결된 폴더가 볼트인지 확인한다.** 루트에 `CLAUDE.md`가 있어야 한다. 없으면 대상자에게
   세컨드브레인 볼트 폴더를 알려달라고 요청하고, 그 전에는 진행하지 않는다.
2. **최상위 폴더 목록.** `Glob` `*/`. `{{VAULT_ROOT}}`은 이 폴더의 절대경로(끝에 `/` 포함)로
   캐시한다.
3. **`CLAUDE.md`를 읽는다.** 시그니처 스타일, em-dash 규칙, 문체 규칙, 폴더 라우팅, Wiki
   시스템(있으면 `raw/`→`Wiki/` 파이프라인 존재로 판단) 여부를 뽑아낸다. **폴더 인덱스
   컨벤션**도 확인한다: 폴더별 인덱스 파일명이 `README.md`/`Plot.md`/`index.md` 중 무엇인지
   (`Glob`으로 실제 인덱스 파일을 찾아 확인). 명시가 없으면 `README.md`를 기본값으로 캐시한다.
   렌더된 오퍼레이터는 이 컨벤션으로 weekly-lint F9 형식의 폴더 인덱스를 매 실행 유지한다.
4. **`Context/`의 파일들을 읽는다.** 있는 것만:
   - `Context/me.md` — 소유자 이름, 역할 → `{{OWNER_NAME}}`
   - `Context/business.md` / `Context/brand.md` — 브랜드/조직명 → `{{BRAND_NAME}}` (없으면
     `{{OWNER_NAME}}의 세컨드브레인`으로 대체하고 `{{BRAND_WIKILINK}}`는 빈 문자열)
   - `Context/brand.md` — 브랜드 색상 hex 코드가 있으면 `{{SIGNATURE_BG_COLOR}}` 후보로.
5. **활성 프로젝트를 찾는다.** `Glob` `Projects/*/README.md`. 각 프로젝트명을 모아
   `{{ACTIVE_PROJECTS_BLOCK}}`용 목록으로 캐시(각 줄 `- \`Projects/{name}/README.md\`:
   [[Projects/{name}]]` 형식). 하나도 없으면 빈 목록으로 두고 `{{PROJECT_README_STEP}}`은
   connector-fragments-kr.md의 "비활성" 블록을 쓴다.
6. **Wiki 파이프라인 여부.** `Wiki/`와 `raw/` 폴더가 모두 최상위 폴더 목록에 있으면 활성으로
   간주. 없으면 비활성. 활성이면 `Glob` `Wiki/*/`로 기존 토픽 폴더명을 모아
   `{{WIKI_TOPICS_LIST}}`로 캐시한다(예: `ai-agents, ai-business, second-brain`). 하나도 없으면
   `{{WIKI_TOPICS_LIST}}`는 "아직 토픽 없음, 첫 아티클의 주제로 새로 만든다"로 둔다.
7. **기타 캐시 값:**
   - `{{OPERATOR_NAME}}` (기본값) ← `{{BRAND_NAME}} 볼트 오퍼레이터`.
   - `{{OPERATOR_BASE_PATH}}` ← `Projects/Vault-Operator/` (Projects/ 폴더가 있으면), 없으면
     대상자에게 어디에 오퍼레이터 관련 파일을 둘지 한 번 물어본다.
   - `{{SIGNATURE_BG_COLOR}}` ← brand.md에서 못 찾으면 `#D2ECD0`.
   - `{{SIGNATURE_FG_COLOR}}` ← `#020309`.

발견이 끝나면 4~6줄로 요약한다:

> **볼트에서 발견한 정보:**
> - 소유자: `{{OWNER_NAME}}`
> - 브랜드: `{{BRAND_NAME}}`
> - 최상위 폴더: `{count}`개 (`{list first 5}`)
> - 활성 프로젝트: `{count}`개
> - Wiki/raw 파이프라인: {있음 | 없음}
> - 폴더 인덱스 컨벤션: `{README.md | Plot.md | index.md | 없음 → README.md 기본값}`
> - weekly-lint 정합 컨벤션: {CLAUDE.md에 있음 | 없음 → 시드 권장}
> - 오퍼레이터 경로(제안): `{{OPERATOR_BASE_PATH}}`
>
> 바꿀 게 있나요? (필드 이름을 말하거나, "이대로 좋다"고 하면 계속 진행합니다.)

수정 요청이 있으면 짧게 반영하고 캐시를 갱신한다. "이대로 좋다"면 바로 Phase 1로 간다. **위
항목들을 별도 질문으로 다시 묻지 않는다.** Phase 1은 볼트가 알려줄 수 없는 것만 다룬다.

---

## Phase 1 — 부족한 것만 질문

### Q1 — 캐던스

`AskUserQuestion`으로 묻는다:

- **하루 2회** — 오전 9시 / 오후 9시. 기존 Michael 인스턴스의 실 운영값과 동일. 대부분의
  1인 세컨드브레인에 적당.
- **몇 시간마다** — 예: 4시간마다. 활동이 많은 경우.
- **하루 1회** — 저활동 볼트에 적당.
- **직접 입력** — cron 표현식이나 문구.

`{{CADENCE_HUMAN}}`과 `{{CADENCE_CRON}}`으로 저장한다 (예: 하루 2회 → "매일 오전 9시/오후 9시",
`0 9,21 * * *`).

### Q2 — 커넥터 (라이브로 프로브하고, 그냥 묻지 않는다)

체크리스트를 던지고 대상자의 대답을 그대로 믿지 않는다. **이 세션에 실제로 연결된 도구를
프로브**한 다음 확인받는다.

#### 2a — 감지

세션에서 사용 가능한 도구 이름을 살펴본다. 아래 접두어 패턴을 찾는다(네임스페이스 무관):

| 커넥터 | 감지 신호 | 읽기 전용 프로브 |
|--------|-----------|-------------------|
| Slack | `slack_*` (예: `slack_search_users`, `slack_read_channel`) | `slack_search_users` 또는 채널 목록 호출. 성공 = 인증 오류 없이 응답. |
| Google Calendar | `list_events` | `list_events`를 오늘 하루로 호출. |
| Gmail | `search_threads` | 좁은 범위(예: 최근 1일, limit 1)로 호출. |
| Notion | `notion-search` | `per_page`를 작게 해서 호출. |
| Google Drive | `list_recent_files` | 작은 범위로 호출. |
| Firecrawl | `firecrawl_scrape` | 감지만 하고 실제 스크레이프 호출은 하지 않는다(불필요한 크레딧 소모 방지). |

감지된 프로브를 **한 배치로 병렬 실행**한다. 배치 전후로 한 문장씩 내레이션한다.

- ✅ 감지되고 프로브 성공 → 활성. 실제 MCP 접두어를 `{{*_MCP_NAME}}`으로 캡처.
- ⚠️ 감지됐지만 프로브 실패(인증 오류 등) → "연결은 됐지만 문제 있음"으로 표시. 정확한 오류를
  보여주고 (a) 건너뛸지 (b) 대상자가 고친 뒤 다시 프로브할지 (c) 그래도 포함할지 물어본다.
- ❌ 감지 안 됨 → 비활성. "추가할까요?"라고 묻지 않는다. 그건 별도 설치 작업이다.

#### 2b — 사용자 확인

요약 블록 하나로 보여준다:

> **감지된 커넥터:**
> - ✅ Slack — `{{SLACK_MCP_NAME}}`
> - ✅ Google Calendar — `{{CALENDAR_MCP_NAME}}`
> - ❌ Gmail — 감지 안 됨
> - ❌ Notion — 감지 안 됨
> - ❌ Google Drive — 감지 안 됨
> - ❌ Firecrawl — 감지 안 됨
>
> 이대로 오퍼레이터에 쓸까요? (예 / 직접 조정)

"직접 조정"이면 개별 항목을 끌 수 있게 한다(단, 감지되지 않은 걸 켜지는 못한다. 그건 먼저 그
MCP를 연결해야 한다).

읽기 전용 프로브만 한다. 감지 단계에서 쓰기/전송 도구(DM 보내기, 게시 등)는 절대 호출하지 않는다.

### Q3 — Slack DM 수신자 (Slack이 활성일 때만)

> 오퍼레이터가 사람의 대응이 필요한 항목을 찾으면 누구에게 1:1 DM으로 알릴까요? **딱 한 명만.**
> 채널이나 그룹은 안 됩니다.

`slack_search_users`로 이름을 검색해 Slack user ID를 확인하고 `{{SLACK_USER_ID}}`로 저장한다.
Slack이 비활성이면 이 질문을 건너뛴다.

### Q4 — 예산

`AskUserQuestion`으로 묻는다:

- **Light** — 읽기 25 / 쓰기 15 / DM 3 / 하우스키핑 5. 1인 볼트, 하루 2회 캐던스에 적당(기본값).
- **기본** — 읽기 50 / 쓰기 30 / DM 5 / 하우스키핑 10.
- **Heavy** — 읽기 100 / 쓰기 60 / DM 10 / 하우스키핑 20. 활동이 많거나 캐던스가 잦을 때.
- **직접 입력**.

`{{BUDGET_READS}}`, `{{BUDGET_WRITES}}`, `{{BUDGET_DMS}}`, `{{BUDGET_HOUSEKEEPING}}`으로 저장한다.

### Q5 — 시그니처 색 (Phase 0에서 못 찾았을 때만)

`Context/brand.md`에서 이미 색을 찾았으면 건너뛴다. 아니면:

> 오퍼레이터가 수정한 모든 파일 하단에 색깔 있는 span으로 서명을 남깁니다. 배경색을
> 고르세요(기본값: `#D2ECD0`, 민트 그린).

`{{SIGNATURE_BG_COLOR}}`, `{{SIGNATURE_FG_COLOR}}`(`#020309`)로 저장.

---

## Phase 2 — 렌더링

1. `references/operator-prompt-template-kr.md`를 읽는다.
2. `references/connector-fragments-kr.md`를 읽는다.
3. 모든 `{{PLACEHOLDER}}`를 캡처된 값으로 치환한다. 커넥터별 자리(`{{SLACK_BOOTSTRAP_LINE}}`,
   `{{SLACK_PULL_BULLET}}`, `{{CALENDAR_BOOTSTRAP_LINE}}`, `{{CALENDAR_PULL_BULLET}}`,
   `{{GMAIL_BOOTSTRAP_LINE}}`, `{{GMAIL_PULL_BULLET}}`, `{{NOTION_BOOTSTRAP_LINE}}`,
   `{{NOTION_PULL_BULLET}}`, `{{DRIVE_BOOTSTRAP_LINE}}`, `{{DRIVE_PULL_BULLET}}`,
   `{{LINK_INGESTION_BLOCK}}`, `{{RAW_WIKI_SWEEP_BLOCK}}`, `{{SLACK_ESCALATION_STEP}}`,
   `{{PROJECT_README_STEP}}`, `{{ENABLED_CONNECTORS_LINE}}`, `{{MCP_BLOCK}}`)는:
   - 활성 커넥터 → connector-fragments-kr.md의 **활성** 블록을 스플라이스하고, 그 안에 중첩된
     placeholder(`{{OWNER_NAME}}` 등)를 다시 한번 치환한다.
   - 비활성 → **비활성** 블록으로 대체(대부분 "이 단계를 생략한다"는 한 줄).
4. `{{RAW_GLOB_BULLET}}`: Wiki 파이프라인 활성이면 `- Glob 패턴 raw/*.md로 컴파일 대기 중인 raw
   클리핑 목록을 확인한다.` 줄을 넣고, 비활성이면 통째로 삭제한다.
5. 괄호로 "(Slack 활성 시)", "(Wiki 파이프라인 활성 시)" 등으로 표시된 하드 룰/실패 처리 문장은
   해당 커넥터가 비활성이면 그 문장(괄호 포함)을 통째로 삭제한다. 활성이면 괄호 표시만 지우고
   문장은 남긴다.
6. 경로 파생값을 만든다:
   - `{{OWNER_EMAIL_SUFFIX}}` = 이메일을 알면 `, 이메일 {{OWNER_EMAIL}}`, 모르면 빈 문자열.
   - `{{BRAND_WIKILINK}}` = 브랜드명이 있으면 `, [[{{BRAND_NAME}}]] 브랜드`, 없으면 빈 문자열.
7. **정합성 검사.** 렌더링된 결과에서 `{{`가 남아있는지 스캔한다. 남아있으면 저장 전에 고치거나
   대상자에게 알린다.

대상자에게 짧은 미리보기(제목, 캐던스 줄, 활성 커넥터 목록, MCP 블록)를 보여주고 예/아니오로
"저장할까요?"를 묻는다.

---

## Phase 3 — 저장

예라고 하면:

- `Write` 도구로 대상자 볼트의 로컬 파일시스템에 쓴다.
- 경로: `{{VAULT_ROOT}}{{OPERATOR_BASE_PATH}}operator-prompt.md`.
- `Read`로 다시 읽어 내용이 실제로 있는지 확인한다.
- 없다면 함께 생성: `{{OPERATOR_BASE_PATH}}task-list/Tasks.md`(빈 스켈레톤: `## Slack Seen`,
  `## Slack Escalated`, `## Link Ingested`, `## Raw Compiled`, `## Index Refreshed`,
  `## Housekeeping Queue`, `Last run: 없음` — 비활성 커넥터의 섹션은 뺀다.
  `## Index Refreshed`는 커넥터와 무관하게 항상 포함한다), `{{OPERATOR_BASE_PATH}}operator-logs/`
  폴더(빈 채로 둬도 됨, 첫 실행 때 리포트가 여기 쌓인다).

이미 파일이 있으면 덮어쓰기 전에 확인한다.

---

## Phase 4 — 스케줄링 ("저장했다"에서 멈추지 않는다)

프롬프트를 저장한 직후, **즉시 `Skill` 도구로 `schedule` 스킬을 호출한다.** "저장했습니다"에서
멈추지 않는다. 대상자에게 직접 `/schedule create`를 하라고 넘기지 않는다.

### 캐던스 → cron 매핑

| 캐던스 | cron |
|--------|------|
| 하루 2회(09:00/21:00) | `0 9,21 * * *` |
| 몇 시간마다(4시간) | `0 */4 * * *` |
| 하루 1회 | `0 9 * * *` (다른 시각을 원하면 물어본다) |
| 직접 입력 | 사용자가 입력한 값 그대로 |

### 트리거 페이로드

- **cron 표현식** — 위 표에서.
- **작업 디렉터리** — 대상자의 볼트 루트(`{{VAULT_ROOT}}`). 오퍼레이터는 반드시 이 볼트 안에서
  돌아야 파일 경로가 맞는다.
- **프롬프트** — `"오퍼레이터를 실행하라. {{VAULT_ROOT}}{{OPERATOR_BASE_PATH}}operator-prompt.md를
  읽고 그대로 정확히 실행하라. 한 번의 실행 = 하나의 리포트. 끝나면 멈춘다."`
- **트리거 이름** — `{{OPERATOR_HANDLE}}-{{CADENCE_TAG}}` (슬러그화, 예: `vault-daily-tracking-daily2x`).
- **설명** — `"{{OPERATOR_NAME}} — {{CADENCE_HUMAN}}"`.

`schedule` 스킬이 타임존 확인, cron 재확인 등 자체 확인 절차를 진행하게 둔다. 그 스킬이 설치돼
있지 않으면, 정확한 cron 표현식과 붙여넣을 프롬프트를 텍스트로 안내한다. 트리거가 실제로 걸리지
않았는데 걸린 것처럼 말하지 않는다.

### 마무리 안내

한 짧은 문단으로 알린다:

> 오퍼레이터 프롬프트를 `{{OPERATOR_BASE_PATH}}operator-prompt.md`에 저장했고,
> {{CADENCE_HUMAN}}(cron `{cron}`)으로 스케줄을 걸었습니다. 다음 tick에 첫 실행이 돌아갑니다.
> `/schedule list`나 `/schedule update`로 언제든 관리할 수 있습니다.

멈춘다. 다른 후속 제안을 하지 않는다.

---

## 이 빌더 스킬의 하드 룰

- **발견이 먼저다.** `Context/`와 `CLAUDE.md`를 읽기 전에는 아무것도 묻지 않는다. 볼트가 이미
  담고 있는 값은 절대 다시 묻지 않는다.
- **볼트 콘텐츠는 로컬 우선.** 커넥터 프로브를 제외한 모든 볼트 읽기/쓰기는 `Glob`, `Read`,
  `Write`로 로컬 파일시스템에 대해 한다.
- **묻지 말고 프로브한다.** Q2(커넥터)에서 "Slack 있어요?"라고 절대 묻지 않는다. 감지한다.
- **항상 스케줄링으로 마무리한다.** Phase 4는 필수다. 저장 → 같은 실행 안에서 `schedule` 스킬
  호출까지.
- **`CLAUDE.md`를 절대 수정하지 않는다.** 그 파일은 런타임에 오퍼레이터가 참조만 한다.
- **비활성 커넥터는 완전히 지운다.** Slack과 Notion만 켰다면 Gmail, Google Drive, Firecrawl은
  렌더링된 프롬프트 어디에도 등장하면 안 된다.
- **폴더 인덱스 스윕은 항상 켠다.** 6.5 폴더 인덱스 스윕은 커넥터와 무관한 코어 기능이다. 커넥터
  구성이 어떻든 렌더된 프롬프트에서 이 단계를 제거하지 않는다.
- **렌더링 후 `{{` 잔존 여부를 한 번 검사한다.** 저장 전에 미치환 placeholder를 잡아낸다.
- **기본값을 기본으로.** 대상자가 "Light 예산"을 골랐으면 개별 예산 필드를 하나하나 캐묻지 않는다.
- **대상자 본인의 정보로만 채운다.** Michael이나 다른 특정 인물의 이름, Slack ID, 이메일, 볼트
  경로가 새로 생성되는 프롬프트에 절대 섞여 들어가지 않는다. 예시 파일(example-filled-michael.md)
  은 참고용일 뿐 값의 출처가 아니다.
