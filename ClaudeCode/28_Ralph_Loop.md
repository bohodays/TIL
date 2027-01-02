### 28. Ralph Wiggum 플러그인 (/ralph-loop)

<br>

#### 1. Ralph Wiggum 플러그인이란?

---

- "Ralph"는 AI 에이전트를 계속 반복 실행하는 개발 방법론이다.
    - 간단한 **while true** 개념으로, **에이전트에게 같은 프롬프트 파일을 반복해서 넣어 준다.**
    - 에이전트는 작업이 끝날 때까지 결과를 조금씩 개선한다.
- 이름은 심슨 가족의 캐릭터 Ralph Wiggum에서 따왔으며, 끈질긴 반복을 강조한다.

<br>

#### 2. Claude Code에서 루프가 동작하는 방식

---

- 이 플러그인은 **Claude가 종료하려는 시도를 가로채는 Stop 훅**으로 Ralph를 구현한다.
- 명령어를 한 번 실행하면 Claude Code가 다음 루프를 반복한다.
    - 작업을 수행한다.
    - 종료하려고 한다.
    - **Stop 훅이 종료를 막는다.**
    - **Stop 훅이 같은 프롬프트를 다시 넣어 준다.**
    - 작업이 끝날 때까지 반복한다.
- 루프는 현재 세션 안에서 돈다 (외부 bash 루프가 필요 없다).
- Stop 훅은 `hooks/stop-hook.sh`에 있으며, 세션의 정상 종료를 막아 자기 자신을 다시 부르는 루프를 만든다.

<br>

#### 3. 빠른 시작 예시

---

- 실행 예시

```text
/ralph-loop "Build a REST API for todos. Requirements: CRUD operations, \
    input validation, tests. Output COMPLETE when done." \
    --completion-promise "COMPLETE" \
    --max-iterations 50
```

- 할 일(todo) REST API를 만들라는 요청이다. 요구 사항은 CRUD, 입력 검증, 테스트이며, 끝나면 COMPLETE를 출력하게 한다.
- Claude가 하는 일 (설명된 대로)
    - 반복적으로 구현한다.
    - 테스트를 실행하고 실패를 확인한다.
    - 테스트 출력을 바탕으로 버그를 고친다.
    - 요구 사항을 충족할 때까지 반복한다.
    - 작업이 끝나면 완료 문구(completion promise)를 출력한다.

<br>

#### 4. 명령어

---

- **/ralph-loop**
    - 목적: 현재 세션에서 Ralph 루프를 시작한다.

    ```text
    /ralph-loop "<prompt>" --max-iterations <n> --completion-promise "<text>"
    ```

    - 옵션
        - `--max-iterations <n>`: N번 반복한 뒤 멈춘다 (기본값: 무제한)
        - `--completion-promise <text>`: 완료를 알리는 문구
- **/cancel-ralph**
    - 목적: 실행 중인 Ralph 루프를 취소한다.

<br>

#### 5. 철학

---

- **완벽보다 반복**: 첫 시도에서 완벽을 노리지 말고 루프가 다듬게 둔다.
- **실패도 데이터다**: "결정적으로 나쁜" 실패는 예측 가능하고 정보가 되므로, 프롬프트를 조정하는 데 쓸 수 있다.
- **운영자의 실력이 중요하다**: 성공 여부는 좋은 프롬프트를 쓰는 데 달려 있다.
- **끈기가 이긴다**: 계속 시도한다. 재시도 로직은 루프가 자동으로 처리한다.

<br>

#### 6. Ralph를 언제 쓰나

---

- **적합한 경우**
    - 성공 기준이 분명하고 잘 정의된 작업
    - 반복·개선 작업 (예: 테스트 통과시키기)
    - 맡겨 두고 자리를 비울 수 있는 신규(greenfield) 프로젝트
    - 자동 검증(테스트, 린터)이 가능한 작업
- **적합하지 않은 경우**
    - 사람의 판단이나 설계 결정이 필요한 작업
    - 한 번에 끝나는 작업
    - 성공 기준이 불분명한 작업
    - 프로덕션 디버깅
