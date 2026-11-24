# G7 — General Hygiene (pass implementation)

> **[한국어판 안내]** 이 pass는 SKILL.md 오버라이드 3의 적용 대상입니다. G7.1 em대시 치환은 **한국어 문장부호 기준**을 따르고(콜론 지양·마침표/쉼표/괄호 우선), G7.5(한국어 AI 문체 냄새)를 추가로 실행합니다. 모든 finding의 reasoning·action은 한국어로 씁니다.

**Reference (the why):** project rules + practitioner field notes. Not from a single canonical framework.
**Applies to:** every `.md` file in the vault.

## How this pass works

Agentic. Em dash detection and H1=filename are mostly mechanical, but the agent reads each candidate to confirm the substitution/deletion is safe given context and to write reasoning that explains why this specific case violates the project rule. See F1's intro for the full pattern.

## Contents

1. [G7.1 — Em dashes](#g71--em-dashes)
2. [G7.2 — Frontmatter compliance](#g72--frontmatter-compliance)
3. [G7.3 — H1 duplicating filename](#g73--h1-duplicating-filename)
4. [G7.4 — Project README hygiene](#g74--project-readme-hygiene)
5. [G7.5 — 한국어 AI 문체 냄새 (한국어판 신설)](#g75--한국어-ai-문체-냄새)
6. [Finding schema](#finding-schema)

---

## G7.1 — Em dashes

**Framework rule (project Rule 14):** never use em dashes; use periods, commas, colons, or restructure.

**Trigger heuristic:** strip protected zones (code fences, inline code, URLs, frontmatter, wikilinks, paths). Grep for `—` (U+2014) and `–` (U+2013).

**Agent judgment (한국어 문장부호 기준 — 오버라이드 3):** 후보마다 주변 문장을 읽고 한국어에 자연스러운 치환을 고른다:
- 두 절을 잇고 뒤 절이 앞을 부연 → **마침표로 문장을 분리**하거나 "즉,"·"곧"·쉼표로 연결. 영어식 콜론(`:`)은 한국어 산문에서 어색하므로 지양.
- 삽입구를 설정하는 대시 → 쉼표(`, … ,`) 또는 괄호(`( )`).
- 절 끝에서 마침표 역할을 하는 대시 → **마침표(`. `)로 문장 분리**.
- 숫자 범위의 엔대시(`100–200`, `5–10분`) → 유지. 위반 아님.
- 날짜 범위(`2026–2027`) → 유지.
- 인용문 안의 대시 → 원문 보존.

reasoning은 이 문장에서 대시가 어떻게 쓰였고 왜 그 치환이 가장 자연스러운지를 한국어로 설명한다.

**False positives to skip:**
- Numeric ranges with en dash (`100–200`, `5–10 minutes`).
- Date ranges (`2026–2027`).
- Em dashes inside quoted speech (preserve the original text).

**Severity:** warn.

**Finding format (one per file, aggregated):**
```
{path} — {n} em-dash uses
Examples:
  L{line}: "{full sentence}" → suggested: "{rewritten sentence}"
  …
Reasoning: {how the em dashes are used in this file — clause separators, parentheticals, etc.}
Action: replace each per the suggestion (substitutions vary by use)
```

**Auto-fix:** **fixable on user opt-in** — the agent applies the per-occurrence substitution it confirmed (not a bulk regex).

After substitution, re-strip protected zones and verify nothing inside code/URLs/wikilinks was modified. If any protected substring is missing/mangled → abort that file's fix and report.

---

## G7.2 — Frontmatter compliance

**Framework rule (project):** content notes need `status:` and 2+ specific `tags:`. Recommended: `type:`, `date:`, `project:`, `department:`.

**Trigger heuristic:** parse frontmatter for files in scope (`note`, `context`, `decision`, `meeting`, `daily`).

**Agent judgment:** for each missing field:
- Read the file. Can the agent infer the right value?
  - `status:` → look for completion signals (any "Done", "Shipped", "Decided") → suggest `done`; else `active` for current work.
  - `tags:` → infer 2+ tags from the file's H1, project context, and content.
  - `type:` → infer from filename pattern and content (`meeting`, `decision`, `note`, `reference`).
  - `date:` → look for dates in body.
  - `project:` / `department:` → infer from folder location.
- Reasoning supplies the inferred value with confidence — high (clearly visible) or low (best guess).

**False positives to skip:**
- `CLAUDE.md`, `README.md`, `index.md`, `MEMORY.md` (meta).
- `.trash/`, `Onboarding/templates/`.
- Tasks files (different format).

**Severity:** warn (per missing field).

**Finding format (one per file, aggregated):**
```
{path} — missing frontmatter: {fields}
Reasoning: inferable values — {field: inferred-value (high/low confidence)}; remaining need human input
Suggested frontmatter:
  ---
  status: {value}
  tags: [{tag1}, {tag2}]
  type: {value}
  ---
Action: add the suggested frontmatter
```

**Auto-fix:** none in v0 — confidence too uncertain to auto-write frontmatter values.

---

## G7.3 — H1 duplicating filename

**Framework rule:** don't put a `# Title` heading that duplicates the filename.

**Trigger heuristic:** read first non-frontmatter content line. If `# {Title}`, slugify both, compare.

**Agent judgment:** confirm:
- Is this a CLAUDE.md / README.md? Cross-check with F1.10 to avoid double-counting.
- For READMEs at git repo root, the H1 may be intentional for GitHub display — flag with low severity, recommend keeping if user prefers GitHub render.

**Severity:** warn.

**Finding format:**
```
{path} — H1 "{title}" duplicates filename
Reasoning: Obsidian/Claude already shows the filename as the title; H1 is redundant
Action: remove the H1 and any blank line below
```

**Auto-fix:** **fixable**.

---

## G7.4 — Project README hygiene

**Framework rule:** project READMEs should be the entry point with overview/status/next-steps; subtopics route to subdir files.

**Trigger heuristic:** files matching `Projects/*/README.md` or `Projects/*/*/README.md`. Check sections (Overview/What, Status, Next/Roadmap) and size (<200B = sparse, >8KB = bloated).

**Agent judgment:** for each candidate:
- Read the README. What's there, what's missing?
- For sparse: reasoning lists what the README actually says vs what a project entry-point needs.
- For bloated: reasoning identifies the subtopics that should extract (e.g., research/, specs/, notes/).
- Reasoning describes the right structure for THIS specific project.

**Severity:** warn.

**Finding format (sparse):**
```
{path} — sparse README ({bytes}B)
Reasoning: README contains {what's there}; missing {Overview / Status / Next steps}
Action: add overview, current status, next steps
```

**Finding format (bloated):**
```
{path} — bloated README ({bytes}B)
Reasoning: README contains {N} distinct subtopics that should live in subdir files: {list}
Action: extract {subtopic-A} → research/{slug}.md, {subtopic-B} → specs/{slug}.md; keep README as the entry index
```

**Auto-fix:** none.

---

## G7.5 — 한국어 AI 문체 냄새

**Framework rule (한국어판 신설):** 한국어 세컨드브레인은 번역체·AI체 문장이 쌓이면 읽기 어렵고 신뢰가 떨어진다. 콘텐츠 노트에서 기계적 AI 글쓰기 신호를 잡아 자연스러운 한국어로 다듬는다.

**Applies to:** role이 `note`·`context`·`decision`·`meeting`인 파일. **제외:** `CLAUDE.md`·`SKILL.md`·`.claude/rules`·프론트매터·코드펜스·URL·위키링크(지시층·보호구역).

**Trigger heuristic (보호구역 strip 후 후보 탐지):**
- 문장 끝 `것입니다`·`할 수 있습니다`가 한 문단에서 3회 이상
- 상투 마무리어 `종합적으로`·`결론적으로`·`요컨대`·`정리하자면`의 남발
- 접속어 스태킹: `또한`·`게다가`·`뿐만 아니라`가 연속 문장 첫머리에 반복
- 강조어 인플레이션: `매우`·`굉장히`·`정말`·`너무`의 습관적 삽입
- 번역체 조사구: `~에 대해`·`~을 통해`·`~에 있어서`·`~와 관련하여` 반복
- 3개 병렬(rule of three)이 기계적으로 반복되는 문장

**Agent judgment:** 트리거는 후보일 뿐이다. 문장을 읽고 **진짜 군더더기·번역체일 때만** finding을 낸다. 강조어가 실제로 의미를 지고 있거나, 병렬이 내용상 꼭 필요하거나, `~을 통해`가 자연스러운 자리면 제외한다. reasoning은 "왜 번역체/AI체인지 + 자연스러운 대안"을 함께 제시한다.

**False positives to skip:**
- 인용문·전사본 원문(발화자의 실제 표현)
- 강조어가 대비·수치 강조로 실제 기능하는 경우
- 리스트·표 안의 의도적 병렬

**Severity:** warn.

**Finding format (파일당 집계):**
```
{path} — 한국어 AI 문체 {n}건
예시:
  L{line}: "{원문}" → 제안: "{자연스러운 한국어}"
  …
Reasoning: {이 파일에서 문체 신호가 어떻게 나타나는지 — 번역체 조사 남발/마무리어 뭉침 등}
Action: 제안대로 문장 다듬기 (신호별로 치환 방식이 다름)
```

**Auto-fix:** **사용자 opt-in 시 fixable** — 에이전트가 확인한 문장별 대안을 적용(일괄 정규식 아님). 치환 후 보호구역 재검증.

---

## Finding schema

Same shape as F1 — every finding has `reasoning`. See SKILL.md Step 2.4.
