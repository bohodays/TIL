### 20. Auto Memory

<br>

#### 1. Auto Memory란?

---

- Auto Memory는 **대화에서 유용한 정보를 메모리 파일에 자동으로 저장하는** Claude Code 기능이다. 사용자가 직접 명령어를 실행하지 않아도 된다.
- 세션이 바뀌어도 Claude가 중요한 컨텍스트를 기억하도록 도와준다.

```text
~/.claude/projects/<project>/memory/
├── MEMORY.md          # Concise index, loaded into every session
├── debugging.md       # Detailed notes on debugging patterns
├── api-conventions.md # API design decisions
└── ...                # Any other topic files Claude creates
```

```text
> /memory

Memory

  Auto-memory: on

❯ 1. User memory              Saved in ~/.claude/CLAUDE.md
  2. Project memory           Saved in ./CLAUDE.md
  3. Open auto-memory folder
```

<br>

#### 2. Auto Memory의 동작 방식

---

- **메모리 로딩 규칙**
    - MEMORY.md의 **처음 200줄**은 모든 대화를 시작할 때 불러온다.
    - 200줄 이후의 내용은 세션 시작 시 불러오지 않는다.
    - 이 제한을 지키기 위해 Claude는 자세한 내용을 별도의 주제 파일로 옮겨 MEMORY.md를 간결하게 유지한다.
- **200줄 제한은 MEMORY.md에만 적용된다.**
    - CLAUDE.md 파일은 길이와 관계없이 전체를 불러온다.
    - 다만 CLAUDE.md가 짧을수록 지시를 더 잘 따른다.

<br>

#### 3. 세션 중에 일어나는 일

---

- Claude는 세션 중에 메모리 파일을 읽고 쓸 수 있다.
- Claude Code 화면에 다음과 같은 메시지가 보이면
    - **"Writing memory"**
    - **"Recalled memory"**
- Claude가 다음 폴더를 실제로 읽거나 쓰고 있다는 뜻이다.
    - `~/.claude/projects/<project>/memory/`

<br>

#### 4. Auto Memory가 저장하는 것

---

- Auto Memory가 저장하는 것
    - **장기적인 선호**
    - **계속 유지되는 지시**
    - **중요한 프로젝트 컨텍스트**
    - **재사용할 수 있는 제약 조건**
- 저장하지 않는 것
    - 일시적인 세부 사항
    - 일회성 대화 내용
    - 금방 지나가는 컨텍스트
- 여러 세션에 걸쳐 유용하다고 판단한 정보만 저장한다.

<br>

#### 5. 아키텍처 요약 (개념적 흐름)

---

```text
재사용할 정보 감지 → MEMORY.md에 기록 → 주제 파일로 이동
        ↑                                      ↓
  주제 파일 읽기   ←   MEMORY.md 불러오기  ←───┘
```

- **재사용할 정보 감지**: Claude가 대화에서 핵심 인사이트를 찾아낸다.
- **MEMORY.md에 기록**: 찾아낸 인사이트를 임시 파일에 저장한다.
- **주제 파일로 이동**: 인사이트를 주제별 파일로 정리한다.
- **MEMORY.md 불러오기**: 다음 세션이 최신 인사이트를 가지고 시작한다.
- **주제 파일 읽기**: Claude가 필요할 때 주제 파일을 읽는다.
