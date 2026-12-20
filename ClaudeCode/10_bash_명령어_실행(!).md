### 10. Bash 명령어 실행 (!)

<br>

#### 1. Claude Code의 ! Bash 명령어

---

- Claude Code에서 앞에 **!** 를 붙이면 (`!<bash command>`) 이런 뜻이 된다.
    - "이걸 실제 bash 명령어로 바로 실행해."
- AI의 해석을 거치지 않고 셸에서 직접 실행한다.

```text
Claude Code v2.1.121
Opus 4.7 (1M context) · Claude Max
~/git/openclaw-task-manager

!  npm run dev

  ! for shell mode
```

<br>

#### 2. 실제로 일어나는 일

---

```text
사용자 입력
  !ls -al 입력
      ↓
셸에서 실행
  Claude Code가 셸에서 실행 (추론 단계 없음)
      ↓
터미널 출력 원본
  터미널 출력을 그대로 반환
```

- 중요
    - AI가 계획을 세우지 않는다
    - 명령어를 생성하지 않는다
    - 실행하고 출력할 뿐이다

<br>

#### 3. !는 언제 쓰나

---

- 빠른 확인: `!pwd`
- Git 작업: `!git status`
- 환경 디버깅: `!env`
- 이미 아는 명령어 다시 실행: `!npm run dev`

<br>

#### 4. !&lt;bash command&gt; – 숨은 강력한 기능

---

- `!ls`는 언뜻 보면 이렇게 보인다.
    - "그냥 터미널 명령어를 실행하는 것"
- 하지만 Claude Code 안에서는 실제로 이런 뜻이다.
    - "명령어를 실행하고, **그 출력을 Claude에게 컨텍스트로 돌려줘**."
- **일반 터미널**
    - 사용자가 읽고 → 해석하고 → 다음 단계를 정한다
- **Claude Code에서 !를 쓸 때**
    - 출력이 사용자에게 보이고, Claude의 컨텍스트에도 들어간다

<br>

#### 5. 이 기능이 강력한 이유

---

- **자동 디버깅** - `!npm run build`
    - "의존성 X가 없어서 빌드가 실패했습니다. npm install X를 실행하세요."
- **여러 단계에 걸친 추론** - `!ps aux | grep python`
    - 프로세스 목록을 분석한다
    - 비정상 프로세스를 찾아낸다
    - 해결 방법을 제안한다
- **반복 수정 루프** - !명령어 실행 → 에러 → Claude가 출력을 읽음 → 수정 방법 제안
- **컨텍스트를 아는 자동화** - `!kubectl describe pod my-app`
    - 이벤트/로그를 읽는다
    - 크래시 원인을 진단한다
    - 설정 변경을 제안한다
