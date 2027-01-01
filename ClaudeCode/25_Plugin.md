### 25. Plugin

<br>

#### 1. 플러그인이란?

---

- 플러그인은 **재사용 가능한 커스텀 기능**(skills, agents, hooks, MCP/LSP 서버)으로 Claude Code를 확장한다.
- 여러 프로젝트와 팀에 공유할 수 있고, 버전으로 관리된다.

<br>

#### 2. 플러그인 vs 단독 설정, 언제 무엇을 쓰나

---

- **단독 설정(Standalone)**은 실험하기 쉽고, 플러그인은 재사용하고 공유하는 패키지에 쓴다.
- **플러그인**은 네임스페이스가 붙은 명령어를 쓴다. (예: `/plugin-name:skill`)

| 단독 설정 | 플러그인 설정 |
|---|---|
| 빠른 개인 맞춤 설정 | 팀 공유와 재사용 |
| 특정 프로젝트에 집중 | 배포와 버전 관리 |

<br>

#### 3. 플러그인 빠르게 시작하기

---

- 플러그인 디렉터리 만들기
    - `mkdir my-first-plugin`
- 매니페스트(`plugin.json`) 만들기
    - **name, description, version, author** 정보를 넣는다.
- Skills 추가
    - **`skills/` 디렉터리**에 마크다운으로 넣는다. (예: `SKILL.md`)
- 플러그인 테스트
    - **`claude --plugin-dir ./my-first-plugin`**으로 실행한 뒤 명령어를 실행해 본다.

<br>

#### 4. 플러그인 구조 한눈에 보기

---

- **`.claude-plugin/plugin.json`** → 매니페스트
- **`commands/`** → 슬래시 명령어
- **`agents/`** → 커스텀 에이전트
- **`skills/`** → Skills 정의
- **`hooks/`** → 이벤트 자동화 핸들러
- **`.mcp.json`** → MCP(Model Context Protocol) 설정
- **`.lsp.json`** → 코드 인텔리전스를 위한 LSP(Language Server Protocol) 설정
- **`settings.json`** → 플러그인을 켰을 때 적용되는 기본 설정

<br>

#### 5. 플러그인 개발하기

---

- Skills 추가
    - 각 Skill은 **`skills/<skill-name>/SKILL.md`**에 둔다.
    - Skills는 **`$ARGUMENTS`**를 받을 수 있다.
- LSP 서버 지원
    - LSP 설정으로 코드 인텔리전스 기능(정의로 이동, 자동 완성 등)을 쓸 수 있다.
- 기본 설정
    - **`settings.json`**에서 기본 에이전트를 지정해 플러그인 동작을 바꿀 수 있다.

```json
{
  "agent": "security-reviewer"
}
```

<br>

#### 6. 로컬에서 플러그인 테스트하기

---

- **`--plugin-dir`**를 여러 번 써서 플러그인 디렉터리를 여러 개 지정할 수 있다.
    - `claude --plugin-dir ./my-plugin1 --plugin-dir ./my-plugin2`
- 구성 요소(skills, agents, hooks 등)를 하나씩 따로 테스트한다.

<br>

#### 7. 디버깅

---

- 구조가 올바른지 확인한다. (예: 디렉터리를 `.claude-plugin/` 안에 넣지 않는다.)
- 문서에 나온 CLI 도구와 디버그 명령어를 활용한다.

<br>

#### 8. 공유와 배포

---

- 문서(README)를 추가한다.
- 시맨틱 버저닝을 쓴다.
- 다른 사람이 설치할 수 있도록 플러그인 마켓플레이스에 게시한다.
    - **https://code.claude.com/docs/en/plugin-marketplaces**
    - 게시하면 플러그인 관리자 UI나 CLI로 설치할 수 있다.

<br>

#### 9. 변환과 이전

---

- 기존의 공통 설정(`.claude/`)을 플러그인으로 바꿀 수 있다.
- commands, agents, skills를 새 플러그인 디렉터리로 복사하고 매니페스트를 정의하면 된다.
