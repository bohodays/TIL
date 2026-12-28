### 18. /mcp

<br>

#### 1. MCP란?

---

- **MCP(Model Context Protocol)**는 LLM **호스트**(Claude Code, Claude Desktop, 기타 에이전트 앱 등)가 외부 **서버**에 연결할 수 있게 해주는 오픈 프로토콜이다.
- MCP 서버는 다음을 제공한다.
    - **Tools**: 호출할 수 있는 함수 ("POST 엔드포인트" / 액션이라고 생각하면 된다.)
    - **Resources**: 읽기 전용 데이터 ("GET 엔드포인트" / 컨텍스트 로딩이라고 생각하면 된다.)
    - **Prompts**: 재사용 가능한 템플릿/작업 흐름

<br>

#### 2. Claude Code에서 /mcp가 하는 일

---

- Claude Code 대화형 REPL 안에서 /mcp를 실행하면 MCP 관련 UI와 기능이 열린다.
    - 특히 OAuth가 필요한 MCP 서버를 추가했을 때 인증 흐름에 주로 쓴다. (브라우저 로그인 화면이 열린다.)
- 실무 팁: **/mcp**는 **대화형** 쪽이고, **claude mcp ...** 명령어는 **CLI 설정** 쪽이다.

<br>

#### 3. MCP 설정 – CLI 명령어

---

- 서버 추가/조회 (CLI)
- Claude Code는 MCP용 CLI 명령어를 제공한다.
    - `claude mcp add ...` (서버 추가; stdio/http 등)
    - `claude mcp add-json ...` (JSON으로 추가)
    - `claude mcp list`
    - `claude mcp get <name>`
    - `claude mcp serve` (Claude Code 자체를 MCP 서버로 실행)

<br>

#### 4. MCP 설정 – 설정 파일 범위

---

- **User scope**
    - `~/.claude.json`
- **Project-scoped**
    - `.mcp.json`

```json
{
  "mcpServers": {
    "shared-server": {
      "command": "/path/to/server",
      "args": [],
      "env": {}
    }
  }
}
```

- 많이 쓰는 MCP 서버 목록
    - https://code.claude.com/docs/en/mcp#popular-mcp-servers

<br>

#### 5. MCP 설정 – 간단한 서버 예제

---

- 간단한 MCP 서버 예제 (Python, 로컬 stdio)
- 이 예제가 제공하는 것
    - 툴: `add(a, b)`
    - 리소스: `demo://hello`
- 의존성 설치
    - `uv init && uv add mcp`

<br>

#### 6. MCP 설정 – 서버 코드 작성

---

- `demo_mcp_server.py` 생성
    - 주의: stdio 서버에서는 stdout으로 `print()`하면 안 된다. JSON-RPC 스트림이 깨진다. (로그가 필요하면 stderr로 출력한다.)

```python
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("demo-server")

# Tool: callable action
@mcp.tool()
def add(a: int, b: int) -> int:
    """Add two integers."""
    return a + b

# Resource: read-only context
@mcp.resource("demo://hello")
def hello() -> str:
    """A tiny resource you can load into context."""
    return "Hello from MCP resource demo://hello"

if __name__ == "__main__":
    # For Claude Code, stdio is the simplest to start with
    mcp.run(transport="stdio")
```

<br>

#### 7. MCP 설정 – Claude Code에 추가

---

- Claude Code에 추가 (stdio)
    - **`claude mcp add --transport stdio demo -- python demo_mcp_server.py`**
- 문서에 나온 stdio 패턴이다. 옵션을 먼저 쓰고, 그다음 `<name>`, 그다음 `-- <command> [args...]` 순서로 쓴다.

<br>

#### 8. MCP 설정 – Claude Code에서 사용

---

- Claude Code를 열고 이렇게 요청하면 된다.
    - Call the add tool with 3 and 5
    - Load the resource demo://hello

```text
> Call the add tool with 3 and 5

● demo - add (MCP)(a: 3, b: 5)
  └ {
      "result": 8
    }
  └ 2 PostToolUse hooks ran

● The result of adding 3 and 5 is 8.
```

```text
> Load the resource demo://hello

● readMcpResource(Read resource "demo://hello" from server "demo")
  └ {
      "contents": [
        {
          "uri": "demo://hello",
          "mimeType": "text/plain",
          "text": "Hello from MCP resource demo://hello"
        }
      ]
    }
  └ 2 PostToolUse hooks ran

● The resource demo://hello returned:
```
