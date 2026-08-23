### 11. Server Actions로 다루는 폼과 뮤테이션 (useActionState, useOptimistic)

<br>

#### 1. Actions란 — "async 트랜지션"을 위한 공통 프리미티브

---

- React 19 이전까지 폼 제출은 항상 사람이 직접 조립해야 했다: `onSubmit`에서 `preventDefault`, `isSubmitting` state, try/catch, 에러 state, 제출 후 리셋까지 전부 수동이었다.
- **Action**은 이 반복되는 패턴을 React가 표준화한 것이다 — `<form action={fn}>`처럼 함수를 넘기면, React가 자동으로
  1. 제출 이벤트를 가로채고
  2. 함수를 [트랜지션](https://github.com/bohodays/TIL/blob/master/React/01_useTransition%EC%9D%84_%ED%86%B5%ED%95%9C_%EB%B9%A0%EB%A5%B8_%EB%B0%98%EC%9D%91%EC%84%B1%EC%9C%BC%EB%A1%9C_%EC%9C%A0%EC%A0%80_%EA%B2%BD%ED%97%98_%ED%96%A5%EC%83%81%EC%8B%9C%ED%82%A4%EA%B8%B0.md) 안에서 실행하고
  3. 그 함수가 반환하는 Promise가 resolve될 때까지 pending 상태를 추적하고
  4. 성공하면 폼을 자동으로 리셋한다.
- 즉 Action은 새로운 문법이 아니라 **"비동기 함수를 트랜지션으로 감싸고, 그 진행 상태를 React가 대신 관리해주는" 컨벤션**이다. `<form>`뿐 아니라 `<button formAction={fn}>`, 그냥 이벤트 핸들러 안에서 `startTransition(async () => {...})`으로 직접 만드는 것도 전부 Action이다.

```jsx
// ❌ React 19 이전 - 모든 상태를 직접 관리
function UpdateName() {
  const [name, setName] = useState("");
  const [error, setError] = useState(null);
  const [isPending, setIsPending] = useState(false);

  async function handleSubmit(e) {
    e.preventDefault();
    setIsPending(true);
    const err = await updateName(name);
    setIsPending(false);
    if (err) setError(err);
    else setName("");
  }

  return <form onSubmit={handleSubmit}>{/* ... */}</form>;
}
```

```jsx
// ✅ Action - pending/에러/리셋을 React가 관리
function UpdateName() {
  const [error, submitAction, isPending] = useActionState(
    async (prevState, formData) => {
      const err = await updateName(formData.get("name"));
      return err ?? null;
    },
    null
  );

  return (
    <form action={submitAction}>
      <input type="text" name="name" />
      <button disabled={isPending}>업데이트</button>
      {error && <p>{error}</p>}
    </form>
  );
}
```

<br>

#### 2. useActionState — 상태와 pending을 한 번에 묶기

---

- 시그니처: `const [state, dispatchAction, isPending] = useActionState(actionFn, initialState, permalink?)`
- `useReducer`와 비슷하지만 결정적인 차이가 있다 — `actionFn`은 **부수효과(비동기 요청)를 그대로 실행할 수 있다**. `useReducer`의 reducer는 순수해야 해서 이런 걸 넣을 수 없었다.
- `actionFn(prevState, payload)`가 반환하는 값이 다음 `state`가 된다. `<form action={dispatchAction}>`으로 연결하면 `payload` 자리에 `FormData`가 자동으로 들어온다.
- 여러 번 연달아 호출해도 **큐에 쌓여 순서대로 실행**된다 — 이전 호출이 끝나기 전에 새 호출이 끼어들어 상태가 꼬이는 일이 없다.

```jsx
async function increment(prevCount, formData) {
  await delay(1000); // 서버 요청 흉내
  return prevCount + 1;
}

function Counter() {
  const [count, dispatchAction, isPending] = useActionState(increment, 0);

  return (
    <form action={dispatchAction}>
      <p>count: {count}</p>
      <button disabled={isPending}>{isPending ? "..." : "+1"}</button>
    </form>
  );
}
```

- `isPending`은 `dispatchAction`이 **트랜지션 안에서 호출됐을 때만** 갱신된다. `<form action={...}>`에 넘기면 React가 알아서 트랜지션으로 감싸주지만, 이벤트 핸들러에서 직접 호출한다면 `startTransition`으로 감싸야 한다.

<br>

#### 3. useFormStatus — 자식이 부모 form의 상태를 읽는 법

---

- 문제 상황: 제출 버튼을 재사용 가능한 컴포넌트로 뽑아내고 싶은데, 그 버튼은 자신을 감싸는 `<form>`이 지금 제출 중인지 알 방법이 없다. `isPending`을 매번 prop으로 내려주는 건 번거롭다.
- `useFormStatus()`는 **가장 가까운 조상 `<form>`의 상태**(`pending`, `data`, `method`, `action`)를 Context처럼 구독한다 — prop drilling 없이 어디서든 자기 form의 제출 상태를 읽을 수 있다.

```jsx
// SubmitButton.jsx - 어느 form에서든 재사용 가능
import { useFormStatus } from "react-dom";

function SubmitButton() {
  const { pending } = useFormStatus();
  return <button disabled={pending}>{pending ? "제출 중..." : "제출"}</button>;
}
```

```jsx
// ❌ form과 같은 컴포넌트에서 호출하면 항상 pending: false
function SearchForm() {
  const { pending } = useFormStatus(); // 자기 자신의 form은 못 봄
  return (
    <form action={search}>
      <button disabled={pending}>검색</button>
    </form>
  );
}

// ✅ form의 자식 컴포넌트에서 호출해야 실제 상태를 본다
function SearchForm() {
  return (
    <form action={search}>
      <SubmitButton />
    </form>
  );
}
```

- `useFormStatus`가 딱 "부모 하나만" 본다는 제약은, 04번에서 다룬 [`React.memo`](https://github.com/bohodays/TIL/blob/master/React/04_React_memo%EB%A1%9C_%EC%B5%9C%EC%A0%81%ED%99%94.md)가 "자기 props만" 비교하는 것과 비슷한 설계다 — 범위를 좁게 잡아야 어디서 리렌더링이 발생하는지 예측 가능해진다.

<br>

#### 4. useOptimistic — 응답을 기다리지 않고 먼저 그린다

---

- 서버 응답이 오기 전에 "성공할 거라고 가정한" 화면을 먼저 보여주고, 실제 결과가 오면 그걸로 자연스럽게 수렴시키는 훅이다.

```jsx
function ThreadPage({ messages, sendMessage }) {
  const [optimisticMessages, addOptimisticMessage] = useOptimistic(
    messages,
    (state, newMessage) => [...state, { text: newMessage, pending: true }]
  );

  async function formAction(formData) {
    const text = formData.get("message");
    addOptimisticMessage(text); // 즉시 화면에 반영
    await sendMessage(text); // 실제 요청은 뒤에서 진행
  }

  return (
    <>
      {optimisticMessages.map((m, i) => (
        <p key={i} style={{ opacity: m.pending ? 0.5 : 1 }}>
          {m.text}
        </p>
      ))}
      <form action={formAction}>
        <input type="text" name="message" />
      </form>
    </>
  );
}
```

> 찰떡 비유: 카페 진동벨
>
> 주문(Action)을 넣는 순간 영수증에 미리 메뉴를 찍어서 손에 쥐여주는 것과 같다(optimistic state). 실제 커피(진짜 결과)가 나오면 그걸로 교체되고, 만약 주문이 취소되면 영수증도 자동으로 무효 처리된다 — 손님이 직접 취소 버튼을 누를 필요가 없다.

- `addOptimisticMessage`로 반영한 값은 **임시**다. 감싸고 있는 Action(위 예제에서 `formAction`)이 끝나면, React는 자동으로 진짜 `messages` prop 기준 화면으로 되돌린다 — 요청이 실패해도 별도 롤백 코드 없이 낙관적 업데이트가 사라진다.
- `useState`가 아니라 `useOptimistic`을 쓰는 이유는 이 "자동 원복"에 있다. `useState`로 직접 구현하면 성공/실패 양쪽 분기에서 되돌리는 코드를 사람이 다 써야 한다.

<br>

#### 5. Server Functions와 진행적 향상 — `use server`

---

- 클라이언트 컴포넌트에서 `"use server"`가 붙은 함수를 import해서 쓰면, 실제로는 함수 본문이 클라이언트 번들에 포함되지 않는다. 대신 번들러가 **서버 참조(reference)** 객체로 치환한다.

```jsx
{ $$typeof: Symbol.for("react.server.reference"), $$id: "updateName" }
```

- `<form action={updateName}>`을 제출하면 React는 이 참조를 이용해 서버에 요청을 보내고, 서버에서 실제 함수를 실행한 뒤 결과를 클라이언트로 돌려준다 — 07번에서 정리한 [RSC](https://github.com/bohodays/TIL/blob/master/React/07_RFC_%EC%9D%BD%EC%96%B4%EB%B3%B4%EA%B8%B0_(Server_Components).md)가 "서버에서만 도는 컴포넌트"였다면, Server Function은 그 개념을 "서버에서만 도는 함수 호출"로 확장한 것이다.
- `useActionState`의 세 번째 인자인 `permalink`을 주면, JS 번들이 아직 로드되지 않은 시점에 제출된 폼은 **전통적인 HTML POST**로 그 URL에 제출된다. JS가 로드된 후에는 같은 폼이 Server Function 호출 방식으로 자연스럽게 전환된다.
  - 조건: 목적지 URL에도 **같은 폼 컴포넌트**가 렌더링돼 있어야 한다 — 서버가 그 요청을 받아서 같은 폼을 다시 그려줄 수 있어야 하기 때문이다.
- 이건 10번에서 다룬 [스트리밍 SSR](https://github.com/bohodays/TIL/blob/master/React/10_Suspense%EC%9D%98_%EB%8F%99%EC%9E%91_%EC%9B%90%EB%A6%AC%EC%99%80_%EC%8A%A4%ED%8A%B8%EB%A6%AC%EB%B0%8D_SSR.md)와 같은 방향의 설계 철학이다 — "JS가 아직 준비 안 됐다고 사용자를 막지 말고, 준비된 만큼만 native 기능(HTML 스트리밍, HTML form 제출)으로 대체한다."

<br>

#### 6. 정리

---

- Actions(`useActionState`, `useFormStatus`, `useOptimistic`)는 새로운 데이터 흐름 모델이 아니라, "비동기 함수를 트랜지션으로 감싸고 pending/에러/리셋을 React가 대신 추적해준다"는 하나의 아이디어를 폼이라는 흔한 UI 패턴에 적용한 것이다.
- `useActionState`는 상태+pending을, `useFormStatus`는 그 pending을 자식 컴포넌트로 prop 없이 전파하는 역할을, `useOptimistic`은 응답 전 화면을 미리 그리고 자동으로 원복하는 역할을 각각 맡는다.
- Server Functions와 `permalink`을 더하면, 07번의 RSC와 10번의 스트리밍 SSR이 그리던 "서버와 클라이언트의 경계를 얇게" 만든다는 방향이 폼 제출이라는 구체적인 시나리오까지 이어진다.

Sources:

- [useActionState – React](https://react.dev/reference/react/useActionState)
- [useFormStatus – React](https://react.dev/reference/react-dom/hooks/useFormStatus)
- [useOptimistic – React](https://react.dev/reference/react/useOptimistic)
- [Server Functions – React](https://react.dev/reference/rsc/server-functions)
