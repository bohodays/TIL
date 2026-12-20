### 09. /output-style 명령어

<br>

#### 1. /output-style이란?

---

- **/output-style**은 Claude Code의 시스템 프롬프트를 바꾼다.
- 즉
    - 출력 형식만 바꾸는 것이 아니다
    - **Claude가 행동하는 방식**을 바꾼다
    - 기본 시스템 지시를 대체한다
- 겉모습을 바꾸는 옵션이 아니라 동작 자체를 바꾸는 스위치다.

```text
/output-style
Preferred output style

This changes how Claude Code communicates with you

❯ 1. Default ✔      Claude completes coding tasks efficiently and provides concise responses
  2. Explanatory    Claude explains its implementation choices and codebase patterns
  3. Learning       Claude pauses and asks you to write small pieces of code for hands-on practice
```

<br>

#### 2. 출력 스타일이 중요한 이유

---

- Claude Code는 평소 다음에 최적화된 시스템 프롬프트로 동작한다.
    - **소프트웨어 엔지니어링 작업**
    - **효율적인 코드 수정**
    - **불필요한 설명 최소화**
- 출력 스타일을 바꾸면
    - **기본 지시 세트가 대체된다**
    - **Claude의 소통 방식이 달라진다**
    - **설명하는 양이 달라진다**
    - **상호작용 흐름도 달라질 수 있다**
- 특히 이럴 때 중요하다.
    - 교육
    - 페어 프로그래밍
    - 지식 전수
    - 팀 온보딩
    - 대화형 멘토링

<br>

#### 3. 기본 제공 스타일 – Default

---

- 목적: 소프트웨어 엔지니어링 작업을 최적화해서 수행한다.
- 특징
    - 작업 완료에 집중한다
    - 효율적으로 응답한다
    - 추가 설명을 최소화한다
    - 실무 코딩 생산성에 맞춰 설계됐다
- 대부분의 엔지니어가 매일 쓰는 스타일이다.

<br>

#### 4. 기본 제공 스타일 – Explanatory

---

- 목적: 교육적인 맥락을 더한다.
- 특징
    - 추론 과정을 설명한다
    - 왜 그렇게 결정했는지 알려준다
    - Default보다 설명이 길다
    - "왜"를 이해하는 데 유용하다
- 적합한 경우
    - 사내 교육
    - 아키텍처 설명
    - 주니어 엔지니어 멘토링
    - 기술 심층 분석

<br>

#### 5. 기본 제공 스타일 – Learning

---

- 목적: 대화형 학습 모드
- 특징
    - 단계별로 안내한다
    - `TODO(human)` 같은 표시를 넣기도 한다
    - 일부를 직접 완성해 보도록 유도한다
    - 페어 프로그래밍을 하듯이 진행한다
- 적합한 경우
    - 교육 환경
    - 워크숍
    - 실습 위주의 코딩 세션
    - 부트캠프식 수업

<br>

#### 6. 내부에서 실제로 일어나는 일

---

- 출력 스타일은 기본 시스템 프롬프트를 대체한다.
- **간결하게 답하라는 기본 지시가 제외된다.**
- 커스텀 스타일에서는 명시적으로 넣지 않으면 코딩 관련 지시가 빠질 수 있다.
- 스타일 파일의 내용이 실제로 적용되는 시스템 프롬프트가 된다.
- 이 기능이 강력한 이유
    - **Claude가 자기 일을 어떻게 생각하는지를 다시 정의**하는 것이기 때문이다.

<br>

#### 7. 커스텀 출력 스타일

---

- 사용자 수준
    - `~/.claude/output-styles/<FILE.MD>`
- 프로젝트 수준
    - `.claude/output-styles/<FILE.MD>`

```markdown
---
name: senior-review-mode
description: Senior engineer review style
---

You are a strict senior reviewer.
Focus on architecture, tradeoffs, and production readiness.
Ask clarifying questions before giving solutions.
```

- 예시 내용
    - 엄격한 시니어 리뷰어 역할을 맡긴다.
    - 아키텍처, 트레이드오프, 프로덕션 준비 상태에 집중하게 한다.
    - 해결책을 내기 전에 명확히 하기 위한 질문을 먼저 하게 한다.
