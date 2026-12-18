### 04. Claude Code의 기록 (Log)

<br>

#### 1. Claude Code는 무엇을 기록할까?

---

- Claude Code는 작업하는 동안 무엇을 기억하고, 어디에 남길까?
- 지난 시간(/init)과 연결해 보면 파일은 두 종류다.
    - **CLAUDE.md** → 내가 Claude에게 주는 파일
    - **~/.claude** → Claude Code가 직접 쓰는 파일

<br>

#### 2. 두 개의 폴더

---

- `my-project/` → 내 프로젝트. git에 올려 다른 사람과 공유한다.
- `~/.claude/` → 내 컴퓨터에만 있다.

<br>

#### 3. 실행 중인 세션

---

- 실행 중인 세션 하나 = 파일 하나

```bash
ls ~/.claude/sessions
32758.92dd66daff203074f5d4d8387147624ca3ae22ed44d2d14831bba0100c784935.key
32758.json
62680.3c4b8901a44715ef45ab3aa3cde954e1c95f4344353cbccb146f063f4d003afe.key
62680.json
```

<br>

#### 4. 대화 기록은 어디에?

---

- 대화 기록은 프로젝트 경로를 이름으로 한 폴더에 쌓인다.
    - 경로의 `/`가 `-`로 바뀐 이름이 된다. (예: `/Users/me/git/learn-claude-code` → `-Users-me-git-learn-claude-code`)
- 폴더 안에는 대화 하나당 `.jsonl` 파일 하나와 `memory` 폴더가 있다.

```bash
ls ~/.claude/projects/-Users-me-git-learn-claude-code/
029b9cdd-2395-4f90-8c88-4bf8d3a597d8.jsonl
183cd45a-e7a1-4418-9167-0f59e844f7d2.jsonl
1a6ee236-92e3-4971-aca4-b7a445e1b2a6.jsonl
...
memory
```

<br>

#### 5. 실시간으로 지켜보기

---

- 지금 이 순간 쌓이는 기록을 볼 수 있다.

```bash
# 현재 폴더에 해당하는 대화 기록 중 가장 최근 파일을 찾는다
LOG="$(ls -t ~/.claude/projects/$(pwd | sed 's/[^a-zA-Z0-9]/-/g')/*.jsonl | head -1)"

# 새로 기록되는 줄을 실시간으로 출력한다
tail -f "$LOG"

# {"parentUuid":"660e6ded-...","isSidechain":false,"attachment":{"type":"total_t...
# {"parentUuid":"6d93208a-...","isSidechain":false,"attachment":{"type":"output_...
```

<br>

#### 6. 무엇이 기록되나

---

- `user` = 내가 한 말
- `assistant` = Claude의 답과 도구 사용

```bash
# 기록의 type별 개수를 센다
jq -r '.type' "$LOG" | sort | uniq -c
#   7 agent-name
#  23 assistant
#   7 atis-latch
#  63 attachment
#   8 custom-title
#   5 file-history-snapshot
#   7 last-prompt
#  12 queue-operation
#   6 system
#  13 user
```

<br>

#### 7. 이걸로 뭘 할 수 있을까?

---

- 기록을 읽으면 이런 것도 만들 수 있다.
- 예시: **Agent World**
    - 실행 중인 에이전트들을 픽셀 아트 사무실 지도 위 캐릭터로 보여준다.
    - 옆에는 에이전트 목록과 상태(Working, Sleeping, Idle, Errored 등)가, 아래에는 이벤트 로그(Edit, Write, Bash, Glob 등)가 표시된다.

<br>

#### 8. 원리는 세 단계

---

1. **파일 읽기** — 기록 파일을 읽는다
2. **상태 판단** — 에이전트가 지금 어떤 상태인지 판단한다
3. **화면 그리기** — 판단한 상태를 화면에 그린다

<br>

#### 9. 화면 속 개념들

---

| 화면 | 개념 |
| --- | --- |
| 🖥️ ✏️ 📖 | 도구 사용 |
| 헬프데스크 | 권한 |
| 💰 | 토큰과 비용 |
| 🧩 🔌 | Skills · MCP |
| 정확한 상태 | Hooks |

<br>

#### 10. 주의할 점과 과제

---

- ⚠️ `~/.claude`는 공유하지 않는다.
- ⚠️ 공식 문서가 없는 형식이라 언제든 바뀔 수 있다.
