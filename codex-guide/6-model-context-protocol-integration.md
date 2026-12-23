# 모델 컨텍스트 프로토콜 (MCP)

- MCP는 Codex를 타 도구, 문서 시스템 및 개발자 환경에 연결하기 위한 표준이다.
- MCP를 통해서 Codex가 자체적으로 보유하지 않은 기능을 이용할 수 있게 된다.

### MCP란 무엇이며 왜 중요한가

- MCP는 AI 에이전트가 외부 도구를 검색하고 인증하며 호출하는 방식을 정의하는 개방형 프로토콜이다.

**MCP의 트레이드 오프**

- 도구의 수가 많아지면 모델의 인지 부하가 증가하여 도구 선택이 제대로 이루어지지 않을 수 있다 .
- 활성화할 도구를 신중하게 선택하고, 사용하지 않는 도구는 비활성화하는 것을 고려해라.

### Codex MCP 명령어를 이용한 서버 관리

```toml
# 서버 등록하기
codex mcp add context7 -- npx -y @upstash/context7-mcp

# 환경 변수를 사용하여 등록하기
codex mcp add postgres -- node pg-mcp-server.js --env
 DATABASE_URL_=postgresql://localhost:5432/mydb
```

### STDIO와 Streamable HTTP 서버 비교

- MCP는 두가지 연결 유형을 지원한다.
- STDIO
    - 가장 일반적인 유형이다.
    - Codex는 로컬 프로세스를 실행하고 표준 입출력을 통해 통신한다.
    - Cdoex가 종료되면 같이 종료된다.
- Streamable HTTP
    - HTTP를 통해 원격 서버에 연결한다.

### 도구 제어: 활성화, 비활성화 및 승인 모드

- 각  서버에서 어떤 도구를 사용할 수 있는지, 그리고 어떻게 승인할 수 있는지 제어할 수 있다.

```toml
[mcp_servers.github]
command = 'npx"
args = ["-y", "@modelcontextprotocol/server-github"]
enabled_tools = ["list_issues", "get_pull_request", "create_review"]
disabled_tools = ["delete_repository", "transfer_repository"]

# 승인 모드
"create_review" = "auto"
"merge_pull_request" = "prompt"
```

- 승인 방식
    - auto : 도구 호출이 자동으로 승인된다.
    - prompt : 도구를 호출하기 전에 항상 확인받는다.
    - writes : 도구가 데이터를 수정할 때만 확인한다.
    - approve : 모든 호출에 대해 명시적인 승인이 필요하다.
