# secondbrain-suite

한국어 세컨드브레인(옵시디언 스타일 마크다운 볼트)을 셋업하고, MCP로 연결하고, 최적화하고, 다른 사람에게 배포하기 위한 4개 스킬 모음 플러그인입니다.

## 포함된 스킬

| 스킬 | 설명 |
|---|---|
| `skills/secondbrain-setup` | 1인 사업가·크리에이터를 위한 세컨드브레인(Personal OS) 온보딩 셋업. 심층 인터뷰를 통해 Context/Projects/Daily/raw/Wiki 5개 폴더 구조를 생성 |
| `skills/os-mcp` | Relay MCP 서버를 사용자의 Railway 계정에 배포해 Claude가 옵시디언 볼트를 읽고 쓸 수 있게 연결 |
| `skills/weekly-lint` | 주간 볼트 린트. 한국어 마크다운 볼트 전용 감사·최적화 스킬로, 9개 프레임워크(F1~F9)로 볼트 구조와 문서를 점검하고 구체적 수정안을 제시 |
| `skills/vault-daily-tracking` | 볼트 데일리 트래킹. 다른 사람(팀원, 고객)의 볼트에 맞춰 데일리 노트를 자동으로 유지하는 "볼트 오퍼레이터" 프롬프트를 생성하고 스케줄까지 걸어주는 빌더 |

## 설치

이 저장소를 Claude Code 플러그인 마켓플레이스에 추가하거나, Cowork에서 `.plugin` 파일로 설치하세요.

```bash
git clone <this-repo-url>
```

Claude Code에서:

```
/plugin marketplace add <this-repo-url>
/plugin install secondbrain-suite
```

## 참고

- `os-mcp` 스킬은 Relay MCP 서버 소스 코드를 `skills/os-mcp/reference/relay-mcp-server/`에 번들로 포함하고 있습니다. 별도 클론이 필요 없습니다.
- 4개 스킬 모두 한국어 사용자를 대상으로 작성되었으며, 서로 호환되는 볼트 폴더 구조(Context/Projects/Daily/raw/Wiki)를 공유합니다.
