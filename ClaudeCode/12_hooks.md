### 12. /hooks

<br>

#### 1. /hooks란?

---

- **/hooks**는 Claude Code 안의 특정 라이프사이클 이벤트에서 실행되는 **자동 동작을 정의**하는 기능이다.
- 이렇게 생각하면 쉽다.
    - Git 훅 (pre-commit, post-commit)
    - CI/CD 파이프라인 트리거
    - AI 실행을 위한 미들웨어
- 정해진 단계에서 Claude의 동작을 가로채거나 보강할 수 있다.

<br>

#### 2. 왜 중요한가

---

- 팀이나 조직 단위에서 /hooks로 할 수 있는 일
    - ✅ 정책 강제
    - ✅ 보안 스캔
    - ✅ 로깅과 관측
    - ✅ 컨텍스트 주입
    - ✅ 컴플라이언스 검사
    - ✅ 자동 포맷팅 / 린팅
    - ✅ 실행 전 가드레일
- AI 실행 라이프사이클을 프로그래밍으로 제어할 수 있다.

<br>

#### 3. 개념 구조

---

```text
User Command
      ↓
Claude Code Engine
      ↓
[ Hook Trigger Point ]
      ↓
Custom Hook Logic
      ↓
Continue / Modify / Block Execution
```

- 사용자 명령 → Claude Code 엔진 → 훅 실행 지점 → 사용자 정의 훅 로직 → 실행 계속 / 수정 / 차단

<br>

#### 4. 훅 라이프사이클

---

```text
SessionStart                 ← 세션 재개 시 여기서 다시 시작
  ↓
UserPromptSubmit
  ↓
[AGENTIC LOOP] ─ 작업이 끝날 때까지 반복
  PreToolUse
    ↓
  PermissionRequest
    ↓
  (도구 실행)
    ↓
  PostToolUse / PostToolUseFailure
    ↓
  SubagentStart / SubagentStop
    ↓
  TaskCompleted              → 다시 PreToolUse로
  ↓
Stop
  ↓
TeammateIdle
  ↓
PreCompact
  ↓
SessionEnd

별도 이벤트: Notification (Async), ConfigChange (Async),
            WorktreeCreate (Setup), WorktreeRemove (Teardown)
```

- **SessionStart**: 세션이 시작되거나 재개될 때
- **UserPromptSubmit**: 프롬프트를 제출한 뒤, Claude가 처리하기 전 (정책 강제)
- **PreToolUse**: 도구 호출이 실행되기 전. 호출을 막을 수 있다
- **PermissionRequest**: 권한 확인 창이 뜰 때
- **PostToolUse**: 도구 호출이 성공한 뒤 (로깅 & 검증)
- **PostToolUseFailure**: 도구 호출이 실패한 뒤
- **Notification**: Claude Code가 알림을 보낼 때
- **SubagentStart**: 서브에이전트가 생성될 때
- **SubagentStop**: 서브에이전트가 끝날 때
- **Stop**: Claude가 응답을 마쳤을 때
- **TeammateIdle**: 에이전트 팀의 팀원이 유휴 상태가 되려고 할 때
- **TaskCompleted**: 작업이 완료로 표시될 때
- **ConfigChange**: 세션 중에 설정 파일이 바뀔 때
- **WorktreeCreate**: `--worktree`나 `isolation: "worktree"`로 워크트리를 만들 때. 기본 git 동작을 대체한다
- **WorktreeRemove**: 세션 종료 시나 서브에이전트가 끝날 때 워크트리를 제거할 때
- **PreCompact**: 컨텍스트 압축 전
- **SessionEnd**: 세션이 끝날 때

<br>

#### 5. 예시

---

- `~/.claude/settings.json`

```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "afplay /System/Library/Sounds/Glass.aiff"
          }
        ]
      }
    ]
  }
}
```

- Claude가 응답을 마칠 때(`Stop`)마다 알림음을 재생한다.
