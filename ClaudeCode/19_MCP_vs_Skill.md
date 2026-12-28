### 19. MCP vs. Skill

<br>

#### 1. MCP vs. Skill – MCP

---

- **MCP**는 Claude를 외부 시스템에 연결하는 프로토콜이다.
    - 파일 시스템
    - Git 저장소
    - 데이터베이스
    - API
    - 사내 도구
    - 클라우드 리소스 (어댑터를 통해)
- **MCP = Claude의 USB 포트**

<br>

#### 2. MCP vs. Skill – Skill

---

- **Skills**는 재사용 가능한 행동 패턴이자 추론 템플릿이다.
    - 사고 단계
    - 제약 조건
    - 출력 구조
    - 모범 사례
    - 가드레일
- **Skills = 플레이북 + 직감**

```text
my-skill/
├── SKILL.md           # Main instructions (required)
├── template.md        # Template for Claude to fill in
├── examples/
│   └── sample.md      # Example output showing expected format
└── scripts/
    └── validate.sh    # Script Claude can execute
```

```markdown
---
name: explain-code
description: Explains code with visual diagrams and analogies. Use when explai...
---

When explaining code, always include:

1. **Start with an analogy**: Compare the code to something from everyday life
2. **Draw a diagram**: Use ASCII art to show the flow, structure, or relations...
3. **Walk through the code**: Explain step-by-step what happens
4. **Highlight a gotcha**: What's a common mistake or misconception?

Keep explanations conversational. For complex concepts, use multiple analogies...
```

- (슬라이드 캡처에서 오른쪽이 잘린 줄은 `...`로 표시했다.)

<br>

#### 3. MCP vs. Skill – MCP + Skills

---

- **MCP + Skills를 함께 쓰면** (가장 이상적인 조합)
    - Claude가 실제 Terraform 코드를 읽는다.
    - 시니어 수준의 리뷰 기준을 적용한다.
    - 보안 위험을 찾아낸다.
    - 구조화된 피드백을 출력한다.
- Skills는 재사용 가능한 디자인 패턴과 비슷하다.
- MCP는 마이크로서비스를 연동하는 것과 비슷하다.

|  | Skills 낮음 | Skills 높음 |
|---|---|---|
| **Power(MCP) 높음** | High Power, Low Skill | High Power, High Skill |
| **Power(MCP) 낮음** | Low Power, Low Skill | High Skill, Low Power |
