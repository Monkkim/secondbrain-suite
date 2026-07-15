# os-optimizer 정합 컨벤션 (한글판)

이 문서는 렌더된 오퍼레이터가 만드는 노트가 `/obsidian:os-optimizer`의 감사를 상시 통과하도록
맞춰야 할 **형식 계약(format contract)**을 정의한다. 오퍼레이터는 볼트 루트 `CLAUDE.md`를
컨벤션 기준으로 삼으므로, 아래 규격을 **대상자 볼트의 `CLAUDE.md`에 심어두면** 오퍼레이터가
매일 그 규격대로 노트를 찍어낸다. 코호트 배포 시 `secondbrain-setup`이 학생 볼트를 만들 때 이
블록을 함께 심는 것을 전제로 한다.

빌더는 이 파일을 수정하지 않는다. 대상자 `CLAUDE.md`에 아래 규격이 없으면 Phase 0 요약에서
"CLAUDE.md에 os-optimizer 정합 컨벤션 없음 — 시드 권장"으로 한 줄 알린다.

---

## 1. 왜 필요한가 (두 층의 "형식")

"os-optimizer 형식으로 노트가 쌓인다"는 두 요구로 나뉜다:

- **(A) 개별 노트 규격** — frontmatter 스키마, em dash 금지, 위키링크 산문 삽입, 콜아웃 1~3개,
  시그니처. 오퍼레이터의 린트 패스(Step 7)가 이미 os-optimizer의 F1/F3/F4/F5/G7과 1:1로 대응한다.
  단, **frontmatter 스키마가 CLAUDE.md와 어긋나면** os-optimizer가 매 감사에서 드리프트로 잡는다.
  그래서 스키마를 하나로 고정한다(아래 2절).
- **(B) 폴더 인덱스 규격** — os-optimizer F9의 발견가능성 체인. 오퍼레이터의 6.5 폴더 인덱스
  스윕이 이 형식을 매 실행 유지한다(아래 3절).

## 2. Canonical frontmatter 스키마 (A)

대상자 `CLAUDE.md`의 frontmatter 규칙 절에 아래를 명시한다. os-optimizer F1/F5가 기대하는
최소 키와 정합한다.

- 노트 공통: `status`, `type`, `tags`. 날짜성 노트는 `date` 추가.
- 데일리: `type: daily`, `date: {YYYY-MM-DD}`.
- 프로젝트 README/인덱스: `type: folder-index`(3절 참고).
- 프로젝트 노트: `type: project`, `status`, `project: [[...]]`.
- 키 순서는 볼트 전역에서 동일하게 유지한다(os-optimizer는 순서 드리프트도 잡는다).

## 3. 폴더 인덱스 형식 (B)

인덱스 파일명은 CLAUDE.md 컨벤션을 따른다(없으면 `README.md`). 형식은 os-optimizer F9와
정합하되, 구분자는 em dash가 아니라 `:`를 쓴다(볼트 전역 em dash 금지와 충돌 방지).

```markdown
---
status: active
type: folder-index
tags: [folder-index]
date: {YYYY-MM-DD}
---

# {폴더명}

**Purpose:** {이 폴더가 무엇을 담고 왜 존재하는지 한 줄}

## Children

- [[파일명]] : {한 줄 설명}
- [[하위폴더/{인덱스 파일명}]] : {하위폴더 목적 한 줄}

## Updated

{YYYY-MM-DD} : {오퍼레이터명} 갱신
```

`## Updated` 줄 바로 다음에 오퍼레이터 시그니처 span 하나. 8KB 초과 시 하위 그룹 요약 + 분할 검토
플래그.

## 4. 조율 포인트 3가지 (배포 전 반드시 확인)

1. **frontmatter 스키마** — 데일리·인덱스·프로젝트 노트가 CLAUDE.md의 단일 스키마를 공유하는가.
2. **em dash 구분자** — os-optimizer 원본 Plot.md 템플릿은 `—`를 쓰지만, 그 하드 룰과 이 볼트
   컨벤션 모두 em dash 금지다. 인덱스 구분자는 `:`로 통일한다.
3. **시그니처 이중화** — 인덱스 파일은 `## Updated` 줄 + 시그니처 span 하나로 통일한다. 파일당
   시그니처 2개 이상이면 린트가 잡는다.

## 5. 운영 권장

- 오퍼레이터가 (A)+(B)를 매일 유지하므로, os-optimizer는 **주간 심층 감사 백스톱**으로만 돌린다.
- 학생 볼트 시드에 **os-optimizer 규격에 완벽히 맞는 모범 데일리 노트 1개**를 함께 넣는다.
  오퍼레이터가 "가장 최근 데일리"를 형식 참조로 캐시하므로, 첫 모범 노트가 규격이면 이후 드리프트가
  자가 교정된다.
