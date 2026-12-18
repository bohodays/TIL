### 05. AGENTS.md 지원과 prompt-audit

<br>

#### 1. AGENTS.md 지원

---

- 프로젝트에 CLAUDE.md가 없으면 Claude Code는 AGENTS.md를 읽는다.
- 여러 코딩 에이전트(예: Codex)가 지시문 파일 하나를 함께 쓸 수 있다.
- `/config`의 "Project instructions"에서 설정한다.

<br>

#### 2. 언제 어떤 파일을 쓸까

---

- 팀이 Claude Code만 쓴다 → **CLAUDE.md**
- 여러 에이전트를 쓴다 → 공통 파일로 **AGENTS.md**
- 같은 규칙을 두 파일에 중복해서 관리하지 않는다.

<br>

#### 3. 지시문은 시간이 지나면 낡는다

---

- 경로는 바뀌고, 명령은 사라진다.
- 옛 모델에 맞춰 쓴 규칙이 새 모델에는 오히려 방해가 된다.
- 파일끼리 서로 모순되기 시작한다.

<br>

#### 4. /doctor prompt-audit

---

- CLAUDE.md, skills, agents, commands를 점검한다.
- 이런 것을 찾아낸다
    - 옛 모델용 패턴
    - 오래된 경로 / 명령
    - 서로 모순되는 파일
- 심각한 문제는 리포트 맨 앞에 표시된다.

<br>

#### 5. 엔지니어의 결론

---

- 지시문 파일도 코드처럼 리뷰하고, 테스트하고, 리팩터링한다.
- 모델이 업그레이드될 때마다 prompt-audit을 실행한다.
