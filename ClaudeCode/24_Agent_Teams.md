### 24. Agent Teams

<br>

#### 1. Agent Teams란?

---

- Agent Teams는 **Claude Code 안에서 여러 에이전트를 정의하고 조율**할 수 있게 해준다.
- 어시스턴트 하나만 쓰는 대신, 함께 작업하는 **구조화된 에이전트 팀을 만들 수 있다**.
- 각 에이전트는
    - 자신만의 역할이 있다.
    - 자신만의 지시가 있다.
    - 서로 다른 책임을 전문적으로 맡을 수 있다.
- 이를 통해 다음이 가능하다.
    - 구조화된 작업 흐름
    - 명확한 책임 분리
    - 더 복잡한 작업 조율

<br>

#### 2. Agent Teams를 쓰는 이유

---

- Agent Teams는 다음을 지원하도록 설계됐다.
    - 여러 단계로 이루어진 작업 흐름
    - 역할 기반 협업
    - 책임 위임
    - 구조화된 문제 해결
- 모든 지시를 어시스턴트 하나에 주는 대신, 이런 팀을 정의한다.
    - 한 에이전트는 계획을 세운다.
    - 다른 에이전트는 구현한다.
    - 또 다른 에이전트는 리뷰한다.
- **Agent Teams는 조율 비용이 추가되고, 단일 세션보다 토큰을 훨씬 많이 쓴다.**

<br>

#### 3. 서브에이전트 vs. Agent Teams

---

```text
[Subagents]
Main Agent
  ├─ Spawn Subagent → Subagent → Work → Result ─┐
  ├─ Spawn Subagent → Subagent → Work → Result ─┤
  └─ Spawn Subagent → Subagent → Work → Result ─┤
        ↑                                       │
        └────────────── Report ─────────────────┘

[Agent Teams]
Main Agent (Team Lead)
  └─ Spawn Team & Assign Tasks
        ↓
  Shared Task List
        ↕ Communicate & Claim Tasks
  Teammate ⟷ Teammate ⟷ Teammate   (각자 Work, 서로 Communicate)
```

| 서브에이전트 | Agent Teams |
|---|---|
| 자체 컨텍스트 윈도우 | 독립된 컨텍스트 |
| 메인 에이전트에게 보고 | 팀원끼리 직접 메시지 |
| 메인 에이전트가 작업 관리 | 스스로 조율하는 작업 |
| 집중된 작업 | 복잡한 작업 |
| 토큰 비용 낮음 | 토큰 비용 높음 |

<br>

#### 4. Agent Teams를 쓰기 좋은 경우

---

- **조사와 리뷰**: 여러 팀원이 문제의 다른 측면을 동시에 조사한 뒤, 결과를 공유하고 서로 반박한다.
- **새 모듈이나 기능**: 팀원마다 별도의 부분을 맡아 서로 겹치지 않게 작업한다.
- **경쟁 가설로 디버깅**: 팀원들이 서로 다른 가설을 병렬로 검증해 더 빨리 답에 도달한다.
- **여러 계층에 걸친 조율**: 프론트엔드, 백엔드, 테스트에 걸친 변경을 팀원이 하나씩 맡는다.

<br>

#### 5. Agent Teams 활성화

---

```text
# Environment
export CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1

# settings.json
{
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"
  }
}
```

<br>

#### 6. 첫 에이전트 팀 시작하기

---

- 이렇게 요청하면 된다.

```text
I'm designing a CLI tool that helps developers track TODO comments
across their codebase. Create an agent team to explore this from
different angles: one teammate on UX, one on technical architecture,
one playing devil's advocate.
```

- (번역) 코드베이스 전체의 TODO 주석을 추적하는 CLI 도구를 설계하고 있어. 여러 관점에서 살펴볼 에이전트 팀을 만들어 줘. **한 명은 UX**, **한 명은 기술 아키텍처**, **한 명은 일부러 반대 의견을 내는 역할**을 맡아.

<br>

#### 7. 표시 모드

---

- **In-process**: 모든 팀원이 메인 터미널 안에서 실행된다. `Shift+Down`으로 팀원을 전환하고, 입력해서 직접 메시지를 보낸다. 어떤 터미널에서도 동작하고 추가 설정이 필요 없다.
- **Split panes**: 팀원마다 별도의 창(pane)을 가진다. 모든 팀원의 출력을 한 번에 보고, 창을 클릭해 직접 상호작용할 수 있다. tmux나 iTerm2가 필요하다.
    - **tmux**: 시스템 패키지 매니저로 설치한다. 플랫폼별 방법은 tmux 위키를 참고한다.
    - **iTerm2**: it2 CLI를 설치한 뒤 iTerm2 → Settings → General → Magic → Enable Python API를 켠다.

<br>

#### 8. 아키텍처

---

- **Team lead**: 팀을 만들고, 팀원을 생성하고, 작업을 조율하는 메인 Claude Code 세션
- **Teammates**: 각자 맡은 작업을 하는 별도의 Claude Code 인스턴스
- **Task list**: 팀원들이 가져가서 완료하는 공유 작업 목록
- **Mailbox**: 에이전트 간 소통을 위한 메시지 시스템

<br>

#### 9. Agent Teams의 동작 방식

---

- Agent Teams를 쓰면
    - 작업이 시작된다.
    - 팀이 어떤 에이전트가 응답할지 정한다.
    - 에이전트들이 지시에 따라 각자의 역할을 수행한다.
    - 결과가 에이전트 사이에 전달될 수 있다.
    - 최종 결과가 제시된다.
- 작업 흐름은 구조화되어 있지만 설정으로 바꿀 수 있다.

<br>

#### 10. 파일 구조

---

- Agent Teams는 프로젝트 안의 파일로 설정한다.
    - 에이전트 정의
    - 팀 설정 파일
- Claude Code는 이 파일들로 에이전트를 불러오고 조율한다.
    - **팀 설정**: `~/.claude/teams/{team-name}/config.json`
    - **작업 목록**: `~/.claude/tasks/{team-name}/`
