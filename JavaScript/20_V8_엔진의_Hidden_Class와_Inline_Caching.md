### 20. V8 엔진의 Hidden Class와 Inline Caching

<br>

#### 1. 동적 언어인데 왜 빠를까 — Hidden Class(Map)

---

- 자바스크립트 객체는 언제든 프로퍼티를 추가·삭제할 수 있는 동적 구조다. 매번 `{ key: value }` 쌍이 담긴 딕셔너리(해시맵)에서 이름으로 값을 찾는다면, C++/Java 같은 정적 언어의 "고정된 오프셋으로 바로 접근"하는 속도를 따라갈 수 없다.
- V8은 이 문제를 **Hidden Class(내부 명칭 Map)** 로 우회한다. 객체 하나하나가 아니라 "어떤 프로퍼티들을 어떤 순서로, 어느 메모리 오프셋에 갖고 있는지"를 나타내는 **형태(shape) 정보**를 별도로 만들어 여러 객체가 공유하게 한다.
  > 찰떡 비유: 아파트 평면도
  >
  > 같은 평면도(Hidden Class)로 지어진 집(객체)들은 "안방은 몇 번째 문, 화장실은 몇 번째 문"이 항상 똑같다. 택배기사(엔진)가 매 집마다 구조를 새로 파악할 필요 없이 평면도 한 장만 보고 바로 원하는 방으로 갈 수 있는 것과 같다.

```javascript
const obj = {}; // Hidden Class M0 (빈 객체)
obj.x = 1; // 프로퍼티 x 추가 → Hidden Class M1 {x: offset 0}
obj.y = 2; // 프로퍼티 y 추가 → Hidden Class M2 {x: offset 0, y: offset 8}
```

- `obj.x = 1`을 실행하는 순간 V8은 새 Hidden Class(M1)를 만들고 "x는 오프셋 0에 있다"는 정보를 거기에 저장한다. `obj.y = 2`도 마찬가지로 M1에서 M2로 **전이(transition)** 한다. 이후 같은 모양의 객체가 생기면 이 과정을 반복하지 않고 이미 만들어진 Hidden Class를 그대로 재사용한다.

<br>

#### 2. Transition Tree — 프로퍼티 추가 순서가 성능에 영향을 주는 이유

---

- Hidden Class는 "지금까지 어떤 순서로 프로퍼티가 추가됐는가"를 기준으로 트리 형태로 연결된다. 이걸 **transition tree**라 부른다. 문제는 **같은 프로퍼티 집합이라도 추가한 순서가 다르면 서로 다른 Hidden Class로 갈라진다**는 점이다.

```javascript
// ❌ 순서가 다르면 같은 모양의 객체인데도 Hidden Class가 갈라진다
const a = {};
a.x = 1;
a.y = 2; // 경로: M0 → M1{x} → M2{x,y}

const b = {};
b.y = 1;
b.x = 2; // 경로: M0 → M3{y} → M4{y,x}  ← a와 다른 Hidden Class!
```

```javascript
// ✅ 생성자에서 항상 같은 순서로 초기화하면 모든 인스턴스가 같은 Hidden Class를 공유한다
class Point {
  constructor(x, y) {
    this.x = x; // 항상 x 먼저
    this.y = y; // 항상 y 다음
  }
}

const p1 = new Point(1, 2);
const p2 = new Point(3, 4); // p1과 완전히 같은 Hidden Class 경로
```

- `a`와 `b`는 사람 눈에는 똑같이 `{x, y}`를 가진 객체지만, 엔진 입장에서는 다른 "평면도"를 가진 별개의 객체 종류다. 이 둘을 함께 다루는 함수는 뒤에서 볼 Inline Cache가 하나의 Hidden Class만 가정한 최적화를 유지할 수 없게 된다.
- 그래서 실무 규칙은 단순하다 — **객체는 되도록 생성자(또는 팩토리 함수) 한 곳에서, 항상 같은 순서로 모든 프로퍼티를 초기화**한다. 조건문으로 프로퍼티를 있다 없다 하게 만들거나(`if (cond) obj.b = 2`), `delete`로 프로퍼티를 지우는 것도 Hidden Class를 계속 갈아치우게 만들어 피해야 한다.

<br>

#### 3. Inline Caching — 매번 타입을 다시 검사하지 않는 법

---

- Hidden Class만으로는 부족하다. `obj.x`처럼 프로퍼티에 접근하는 코드 자체는 여전히 "이 obj의 타입이 뭔지" 매번 확인해야 할 것 같지만, V8은 **Inline Cache(IC)** 로 이 검사를 캐싱한다 — 같은 호출 지점(call site)에서 이전에 봤던 Hidden Class를 기억해뒀다가, 다음에도 같은 Hidden Class가 들어오면 오프셋 계산을 다시 하지 않고 바로 재사용한다.
- IC는 한 호출 지점이 지금까지 몇 종류의 Hidden Class를 봤는지에 따라 3단계로 나뉜다.

| 상태 | 관찰된 Hidden Class 수 | 설명 |
| --- | --- | --- |
| Monomorphic | 1개 | 항상 같은 모양의 객체만 들어옴 — 가장 빠름 |
| Polymorphic | 2~4개 | 몇 가지 모양을 순서대로 확인하는 체인 — 여전히 최적화 가능 |
| Megamorphic | 4개 초과 | 모양이 너무 다양해 캐싱을 포기하고 매번 범용 조회로 되돌아감 |

```javascript
function getX(obj) {
  return obj.x; // 이 호출 지점이 IC를 하나 갖는다
}

// Monomorphic — 항상 같은 Hidden Class만 관찰됨
getX({ x: 1, y: 2 });
getX({ x: 3, y: 4 });
getX({ x: 5, y: 6 });

// Megamorphic — 호출할 때마다 다른 모양의 객체가 들어옴
function readValue(obj) {
  return obj.value;
}
readValue({ value: 1, id: "a" });
readValue({ value: 2, name: "x" });
readValue({ value: 3, title: "t" });
readValue({ value: 4, data: [] });
readValue({ value: 5, config: {} }); // 5번째 모양 — megamorphic 전환
```

- API 응답을 그대로 여러 곳에 뿌리는 코드가 실무에서 megamorphic에 빠지기 쉬운 대표 사례다. 응답 스키마가 조금씩 다른 객체들을 한 함수가 반복해서 처리하면, 그 함수는 프로퍼티 접근 최적화를 사실상 포기하게 된다. 해결책은 함수에 넘기기 전에 **일관된 모양으로 정규화**하는 것이다.

<br>

#### 4. Deoptimization — 잘못된 추측을 되돌리는 비용

---

- V8의 최적화 컴파일러(TurboFan)는 "지금까지 관찰된 타입/모양이 앞으로도 계속될 것"이라는 **추측(speculation)** 위에서 기계어를 생성한다. 이 추측이 깨지면 최적화된 코드를 통째로 버리고 느린 인터프리터(Ignition) 코드로 되돌아가는데, 이걸 **deoptimization(역최적화)** 이라 한다.

```javascript
// ❌ 정수만 들어올 거라 가정하고 최적화됐다가, 실수(float)가 들어오면 deopt
function addOne(n) {
  return n + 1;
}

for (let i = 0; i < 100000; i++) addOne(i); // 정수(Smi)만 관찰 → 최적화됨
addOne(3.14); // 정수 표현으로 최적화된 코드가 float을 만나 deopt 발생
```

```javascript
// ❌ 배열에 구멍(hole)이 생기면 순회 최적화가 깨진다
const arr = [1, 2, 3];
function sum(list) {
  let total = 0;
  for (let i = 0; i < list.length; i++) total += list[i];
  return total;
}
sum(arr); // 촘촘한(packed) 배열로 최적화

arr[10] = 99; // 인덱스 3~9가 비어버린 holey 배열이 됨
sum(arr); // 구멍을 처리해야 해서 deopt
```

- 한 번 최적화됐던 함수가 deopt되면 그 이후 호출은 다시 인터프리터를 거쳐 피드백을 재수집하고, 필요하면 재최적화한다. 이 왕복 자체가 비용이라, 한 함수가 deopt와 재최적화를 반복하면(핫 루프 안에서 특히) 오히려 처음부터 최적화 안 된 코드보다 느려질 수 있다.

<br>

#### 5. Elements Kind — 배열도 예외가 아니다

---

- 배열도 객체이므로 똑같은 논리가 적용되는데, V8은 배열 원소들의 저장 방식(**elements kind**)을 내용물에 따라 별도로 관리한다. 한 번 "더 느슨한" 표현으로 전환되면 되돌아가지 않는다.

```javascript
const nums = [1, 2, 3]; // PACKED_SMI_ELEMENTS - 정수만, 빈틈없음(가장 빠름)
nums.push(1.5); // PACKED_DOUBLE_ELEMENTS로 전환 - 실수를 담을 수 있는 형태로 재할당
nums.push("문자열"); // PACKED_OBJECT_ELEMENTS로 전환 - 임의 타입을 담는 범용 형태
nums[100] = 0; // HOLEY_OBJECT_ELEMENTS로 전환 - 인덱스 3~99가 빈 구멍(holey)
```

- 한 배열에 숫자·문자열을 섞어 담거나, 인덱스를 듬성듬성 채워 구멍을 만드는 습관은 배열 전체를 가장 느슨하고 느린 표현으로 밀어 넣는다. 정수 배열은 정수만, 순회는 `push`로 빈틈없이 채우는 식으로 하나의 elements kind를 유지하는 편이 순회·집계 연산에서 유리하다.

<br>

#### 6. 정리

---

- V8은 "동적 언어를 정적 언어처럼 빠르게 실행"하기 위해, 객체의 프로퍼티 배치 정보를 **Hidden Class**로 뽑아내 여러 객체가 공유하게 만들고, 호출 지점마다 최근에 본 Hidden Class를 **Inline Cache**에 기억해 반복되는 타입 검사를 생략한다.
- 같은 프로퍼티라도 **추가 순서가 다르면 다른 Hidden Class**가 되고, 한 호출 지점이 너무 다양한 Hidden Class를 보면 IC는 monomorphic → polymorphic → megamorphic 순으로 캐싱 효율을 잃는다.
- 최적화된 코드는 관찰된 타입/모양이 계속될 거라는 **추측** 위에 세워져 있어서, 그 가정이 깨지면 **deoptimization**으로 되돌아간다 — 정수인 줄 알았던 값이 실수가 되거나, 배열이 holey해지는 경우가 대표적이다.
- 실무 체크리스트는 결국 하나로 수렴한다: **같은 역할의 객체는 항상 같은 생성자에서 같은 순서로 같은 타입의 값을 채우고, 배열은 타입과 밀도를 일관되게 유지한다.** 17번에서 다룬 [GC](https://github.com/bohodays/TIL/blob/master/JavaScript/17_%EA%B0%80%EB%B9%84%EC%A7%80_%EC%BB%AC%EB%A0%89%EC%85%98%EA%B3%BC_%EB%A9%94%EB%AA%A8%EB%A6%AC_%EB%88%84%EC%88%98.md)이 "메모리를 어떻게 회수하는가"였다면, Hidden Class·IC는 "메모리에 이미 있는 값에 얼마나 빨리 접근하는가"를 다루는 V8의 또 다른 축이다.

Sources:

- [V8 Engine Architecture: Parsing, Optimization, and JIT – Sujeet Jaiswal](https://sujeet.pro/articles/v8-engine-architecture)
- [Optimizing hash tables: hiding the hash code – V8](https://v8.dev/blog/hash-code)
- [Understanding Just-In-Time (JIT) Compilation in V8 – Medium](https://medium.com/@rahul.jindal57/understanding-just-in-time-jit-compilation-in-v8-a-deep-dive-c98b09c6bf0c)
