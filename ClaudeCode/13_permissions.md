### 13. /permissions

<br>

#### 1. 권한 시스템이 왜 필요한가?

---

- **실수 방지**
    - `rm -rf /` 같은 위험한 명령어나 `.env` 같은 파일 접근을 막아 주는 안전망이다.
- **통제권은 사용자에게**
    - 모든 파일 변경, 셸 명령어, 네트워크 요청에 대해 사용자가 최종 결정을 내린다.
- **가시성**
    - 승인 요청 화면에서 Claude가 하려는 일을 한 단계씩 정확히 보여 준다.
- Claude Code 사용자는 **권한 요청의 약 93%를 승인**한다.

<br>

#### 2. /permissions 살펴보기

---

- Claude Code 세션 안에서 **/permissions**를 입력하면 권한 관리 화면이 열린다.
- 모든 권한 규칙과, 각 규칙이 어느 **settings.json** 파일에서 왔는지 보여 준다.
- **세 가지 규칙 유형**
    - **allow**
        - 수동 승인 없이 도구를 쓸 수 있게 한다.
    - **ask**
        - 도구를 쓸 때마다 확인을 요청한다.
    - **deny**
        - 도구를 아예 쓰지 못하게 막는다.

<br>

#### 3. 규칙이 평가되는 방식

---

- Claude가 도구(Bash, Edit, WebFetch 등)를 쓰려고 할 때마다 이 순서로 규칙을 확인한다.
    - Deny → Ask → Allow → Default
- **권한 단계: 세 가지 도구 유형** (승인 필요 여부)
    - **읽기 전용** (필요 없음)
        - ls, cat, grep 또는 파일 읽기
    - **Bash 명령어** (필요 - 프로젝트별로 영구 유지)
        - 셸 실행
    - **파일 수정** (필요 - 세션이 끝날 때까지 유지)
        - 파일 편집 / 쓰기

<br>

#### 4. 규칙 문법: Tool(specifier)

---

- **Bash**: 모든 Bash 명령어에 해당
- **Bash(npm run build)**: 정확히 그 명령어에만 해당
- **Bash(npm run \*)**: `npm run`으로 시작하는 명령어에 해당
- **Read(./.env)**: 현재 디렉터리의 `.env` 파일 읽기
- **Edit(/src/\*\*/\*.ts)**: 프로젝트 `src/` 아래 모든 TS 파일 편집
- **WebFetch(domain:example.com)**: example.com으로 보내는 요청
- 와일드카드 팁
    - `Bash(ls *)` vs. `Bash(ls*)`
        - `Bash(ls *)`: 공백이 단어 경계 역할을 해서 `ls -al`처럼 `ls` 명령어에만 해당한다.
        - `Bash(ls*)`: 공백이 없어서 `lsof`처럼 `ls`로 시작하는 다른 명령어에도 해당한다.
    - 경로 기준
        - **//path** 절대 경로
        - **~/path** 홈 디렉터리
        - **/path** 프로젝트 루트
        - **path** 현재 디렉터리

```jsonc
"permissions": {
  "allow": [
    "Bash(npm run *)",
    "Bash(git commit *)"
  ],
  "deny": [
    "Bash(git push *)",   // always block push · push는 항상 차단
    "Read(./.env)"        // protect secrets · 비밀 파일 보호
  ]
}
```

<br>

#### 5. 알아 두면 좋은 동작

---

- **복합 명령어**
    - Claude Code는 셸 연산자(`&&`, `||`, `;`, `|`)를 인식한다. `Bash(safe-cmd *)`가 있어도 `safe-cmd && other-cmd`는 모든 하위 명령어가 규칙에 맞을 때만 허용된다.
- **읽기 전용 명령어는 자동 허용**
    - ls, cat, pwd, grep, find, diff는 묻지 않는다.
- **프로세스 래퍼 제거**
    - `timeout`, `time`, `nice`, `nohup` 같은 래퍼는 매칭 전에 떼어 낸다. 그래서 `Bash(npm test *)`는 `timeout 30 npm test`에도 적용된다.
- **몇 개만 빼고 모든 Bash를 허용하려면**
    - allow에 `"Bash"`를 넣고, 특정 명령어는 PreToolUse 훅으로 거부한다. 가장 확실한 방법이다.

<br>

#### 6. 권한 모드

---

- **default**: 기본 동작. 각 도구를 처음 쓸 때 묻는다.
- **acceptEdits**: 작업 디렉터리 안의 파일 편집과 흔한 파일시스템 명령어(mkdir, touch, mv, cp)를 자동으로 승인한다.
- **plan**: 플랜 모드. 파일을 읽고 읽기 전용 명령어로 탐색하지만, 소스 파일은 편집하지 않는다.
- **auto**: 백그라운드 안전 검사를 거쳐 도구 호출을 자동 승인한다. 모델 기반 분류기가 요청한 내용과 맞는지 확인한다.
- **dontAsk**: /permissions나 allow 규칙으로 미리 승인하지 않은 도구는 자동으로 거부한다.
- **bypassPermissions**: 모든 확인을 건너뛴다. (`rm -rf /`는 차단 장치로서 여전히 묻는다.)

<br>

#### 7. 실전 적용과 공유

---

- **설정 우선순위** (위에 있을수록 강하다)
    - **관리형 설정(Managed settings)**: CLI 인자를 포함해 어떤 것으로도 덮어쓸 수 없다
    - **명령줄 인자**: 세션 동안만 임시로 덮어쓴다
        - `claude --permission-mode bypassPermissions`
    - **로컬 프로젝트 설정**: `.claude/settings.local.json`
    - **공유 프로젝트 설정**: `.claude/settings.json` (팀용, git에 커밋)
    - **사용자 설정**: `~/.claude/settings.json`
- **팀과 공유하기**
    - /permissions에서 규칙을 추가한 뒤, 결과를 `.claude/settings.json`에 저장하고 git에 커밋한다.
