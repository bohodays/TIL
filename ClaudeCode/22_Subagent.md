### 22. Subagent

<br>

#### 1. 서브에이전트란?

---

- 서브에이전트는 Claude Code 안에서 **특정 유형의 작업을 처리하도록** 만든 특화된 AI 어시스턴트다.
- 각 서브에이전트는 자체 컨텍스트 윈도우에서 실행되며 다음을 가진다.
    - 커스텀 시스템 프롬프트
    - 정해진 도구 접근 권한
    - 독립적인 권한 설정
    - 서브에이전트는 상위 대화의 Skills를 물려받지 않는다.
- Claude는 서브에이전트의 설명(description)과 맞는 작업을 만나면 **그 작업을 서브에이전트에게 자동으로 위임하고, 서브에이전트는 작업을 실행한 뒤 결과를 돌려준다**.

<br>

#### 2. 서브에이전트를 쓰는 이유

---

- 서브에이전트는 다음과 같이 작업 흐름을 개선한다.
    - **컨텍스트 보존**: 자세한 탐색이나 구현 작업을 메인 대화와 분리한다.
    - **제약 강제**: 서브에이전트가 쓸 수 있는 도구를 통제한다.
    - **재사용 가능한 설정**: 서브에이전트를 여러 프로젝트나 팀과 공유한다.
    - **특화된 동작**: 커스텀 프롬프트로 서브에이전트마다 전문 분야를 정한다.
    - **비용 관리**: 적절한 경우 더 저렴한 모델로 작업을 보낸다.

<br>

#### 3. 기본 제공 서브에이전트

---

- Claude Code에는 자동으로 쓰이는 기본 도우미가 들어 있다.
    - **Explore**: 빠른 코드베이스 검색과 분석
        - Haiku; 읽기 전용 도구
    - **Plan**: 계획 단계의 조사
        - 메인 모델; 읽기 전용
    - **General-purpose**: 복잡한 여러 단계 작업
        - 메인 모델; 모든 도구 사용 가능

```text
Built-in agents (always available)
claude-code-guide · haiku
Explore · haiku
general-purpose · inherit
Plan · inherit
statusline-setup · sonnet
```

<br>

#### 4. 첫 서브에이전트 만들기

---

- YAML 프론트매터가 있는 마크다운 파일로 정의한다.
- **/agents** 명령어로 만들거나 직접 파일을 작성할 수 있다.
- 예시: 코드 품질과 개선점을 리뷰하는 서브에이전트

```markdown
---
name: code-reviewer
description: Reviews code for quality and best practices
tools: Read, Glob, Grep
model: sonnet
---

You are a code reviewer. When invoked, analyze the code and provide
specific, actionable feedback on quality, security, and best practices.
```

<br>

#### 5. 서브에이전트 설정 옵션

---

| 옵션 | 설명 |
|---|---|
| Name | 에이전트의 고유 식별자 |
| Description | Claude가 작업을 위임해야 하는 때 |
| Tools | 서브에이전트가 쓸 수 있는 도구 |
| Model | 에이전트가 실행되는 모델 |
| Permission Mode | 권한 확인 요청을 처리하는 방식 |
| Skills | 시작할 때 불러오는 Skills |
| Memory | 영구 메모리 범위 |
| Background | 백그라운드 작업으로 실행 |
| Isolation | 격리된 worktree에서 실행 |

<br>

#### 6. 제어와 안전

---

- 다음을 할 수 있다.
    - 메인 에이전트가 생성할 수 있는 서브에이전트를 **제한**한다.
    - 설정에서 특정 서브에이전트를 완전히 **비활성화**한다.

<br>

#### 7. 고급 기능

---

- **Memory**
    - 메모리 범위를 설정하면 서브에이전트가 세션이 바뀌어도 지식을 유지할 수 있다.
        - user (전역)
        - project (공유 가능)
        - local (세션 전용)
            - 실제로는 세션이 끝나도 유지되며, 해당 프로젝트에서만 쓰이고 git에는 올라가지 않는 범위다.
- **Hooks**
    - 훅으로 서브에이전트 라이프사이클 이벤트(예: 도구 사용 전)에 커스텀 스크립트나 검사를 끼워 넣을 수 있다.

<br>

#### 8. 활용 패턴

---

- **양이 많은 탐색은 분리**해서 메인 대화가 핵심에 집중하게 한다.
- 여러 서브에이전트로 **작업을 병렬 실행**한다.
- **서브에이전트를 연결**해서 더 정교한 작업 흐름을 만든다.
- 어떤 작업을 메인 대화에서 할지, 서브에이전트에게 맡길지 정한다.
- 컨텍스트를 관리하고 작업을 쉽게 이어서 한다.
