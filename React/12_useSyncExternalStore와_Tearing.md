### 12. useSyncExternalStore와 Tearing

<br>

#### 1. Tearing이란 — 한 화면에 같은 상태의 값이 두 개

---

- **Tearing(찢어짐)** 은 같은 상태를 읽는 컴포넌트들이 **한 화면 안에서 서로 다른 값을 보여주는 현상**이다. 같은 상품의 가격이 헤더에는 10,000원, 장바구니에는 12,000원으로 찍히는 식이다.
- React 17까지의 동기 렌더링에서는 렌더링이 한 번 시작되면 끝날 때까지 메인 스레드를 양보하지 않았다. JS는 싱글 스레드니까 렌더 도중에 외부 스토어가 바뀔 틈이 없었고, 모든 컴포넌트가 같은 값을 읽었다.
- React 18의 동시성 렌더링(`startTransition`, Suspense)은 다르다. [08번 글](https://github.com/bohodays/TIL/blob/master/React/08_React_Fiber_아키텍처_재조정_알고리즘.md)에서 정리했듯 Render Phase는 **중간에 멈췄다가 재개할 수 있다**. 그 멈춘 사이에 사용자 입력 같은 이벤트가 끼어들어 외부 스토어 값을 바꾸면 문제가 생긴다.
  1. `startTransition`으로 시작된 렌더링이 컴포넌트 A, B를 그림 (스토어 값: `blue`)
  2. React가 브라우저에 제어권을 양보(yield)
  3. 그 사이 클릭 이벤트가 스토어 값을 `red`로 변경
  4. 렌더링 재개 → 컴포넌트 C는 `red`를 읽음
  5. 커밋 결과: A, B는 파랑, C는 빨강 → **Tearing**

> 찰떡 비유: 단체 사진 파노라마 촬영
>
> 파노라마는 왼쪽부터 천천히 훑으며 찍는다. 촬영 도중 가운데 사람이 자리를 옮기면, 사진 속에 같은 사람이 두 번 찍히거나 몸이 반쯤 잘려 나온다. 렌더링을 "나눠서" 찍는 순간, 피사체(스토어)가 그 사이에 움직이면 결과물이 찢어진다.

- `useState`/`useReducer`처럼 **React가 직접 관리하는 상태**는 이 문제가 없다. React가 렌더마다 상태 버전을 스스로 관리하기 때문이다. 문제는 Redux, Zustand, MobX, `window` 객체, 브라우저 API처럼 **React 바깥에 있는 가변(mutable) 데이터**를 읽을 때 생긴다.

<br>

#### 2. 기존 패턴(useEffect + useState)의 한계

---

- 예전에는 외부 스토어를 보통 이렇게 구독했다.

```jsx
// ❌ 동시성 렌더링에서 tearing 위험 + 첫 렌더에 한 박자 늦는 값
function useStoreValue(store) {
  const [value, setValue] = useState(store.getState());

  useEffect(() => {
    const unsubscribe = store.subscribe(() => setValue(store.getState()));
    return unsubscribe;
  }, [store]);

  return value;
}
```

- 이 패턴의 문제점:
  - **구독 시점 차이**: 렌더 시점의 `useState` 초깃값과 `useEffect`에서 구독을 거는 시점 사이에 스토어가 바뀌면 그 변경을 놓친다. (그래서 effect 안에서 한 번 더 값을 확인하는 보정 코드가 붙곤 했다.)
  - **Tearing**: 각 컴포넌트가 렌더 중 `store.getState()`를 직접 읽거나 각자 state 사본을 들고 있으면, 렌더가 쪼개진 사이에 스토어가 바뀌었을 때 컴포넌트마다 다른 값을 보게 된다.
- React 18 출시 전에 React 팀이 Working Group에서 라이브러리 메인테이너들과 이 문제를 논의했고, 그 결과로 나온 공식 해법이 `useSyncExternalStore`(이하 uSES)다.

<br>

#### 3. useSyncExternalStore API

---

```js
const snapshot = useSyncExternalStore(subscribe, getSnapshot, getServerSnapshot?);
```

- **`subscribe(callback)`**: 스토어에 콜백을 등록하고 **구독 해제 함수를 반환**한다. 스토어가 바뀌면 콜백을 호출해서 React에게 알린다.
- **`getSnapshot()`**: 현재 스토어 데이터의 스냅샷을 반환한다. React는 이 값을 `Object.is`로 비교해서 달라졌을 때만 리렌더링한다.
- **`getServerSnapshot()`** (선택): 서버 렌더링과 하이드레이션 시점에 쓸 초기 스냅샷. 서버와 클라이언트 첫 렌더에서 **같은 값**을 반환해야 한다. 이 함수 없이 서버에서 렌더링하면 에러가 난다.

```jsx
// 브라우저 API 구독 예제: 온라인 상태
function subscribe(callback) {
  window.addEventListener("online", callback);
  window.addEventListener("offline", callback);
  return () => {
    window.removeEventListener("online", callback);
    window.removeEventListener("offline", callback);
  };
}

function getSnapshot() {
  return navigator.onLine; // 원시값이라 캐싱 걱정 없음
}

function getServerSnapshot() {
  return true; // 서버 HTML에서는 항상 "온라인"으로 가정
}

export function useOnlineStatus() {
  return useSyncExternalStore(subscribe, getSnapshot, getServerSnapshot);
}
```

- 공식 문서는 가능하면 `useState`/`useReducer`를 쓰라고 권장한다. uSES는 **React 바깥의 데이터 소스와 연결할 때** 쓰는 훅이다. 앱 코드에서 직접 쓰기보다는 상태 관리 라이브러리 내부나 브라우저 API를 감싼 커스텀 훅에서 주로 쓴다.

<br>

#### 4. uSES는 어떻게 Tearing을 막는가 — "동시성을 포기하는" 트레이드오프

---

- 이름의 **Sync**가 핵심이다. uSES는 외부 스토어 업데이트를 **동시성 렌더링에 태우지 않는다**.
- 공식 문서가 명시한 동작:
  > "If the store is mutated during a non-blocking Transition update, React will fall back to performing that update as blocking."
  > Transition 업데이트 도중 스토어가 변경되면, React는 그 업데이트를 blocking(동기) 방식으로 대체해서 수행한다.
- 구체적으로는 Transition 렌더링이 끝나고 **DOM에 커밋하기 직전에 `getSnapshot`을 한 번 더 호출**한다. 렌더 시작 때 읽은 값과 다르면 지금까지의 작업을 버리고 **처음부터 blocking 업데이트로 다시 렌더링**한다. 그래서 화면의 모든 컴포넌트가 같은 버전의 스토어 값을 보게 된다.
- 스토어 변경 알림(`subscribe` 콜백)으로 생긴 리렌더도 Transition으로 취급되지 않고 **동기 우선순위(SyncLane)** 로 처리된다.

```jsx
function SearchResults() {
  const query = useSyncExternalStore(store.subscribe, () => store.getState().query);
  // ...
}

// ⚠️ store를 바꾸는 업데이트는 startTransition으로 감싸도 non-blocking이 되지 않는다
startTransition(() => {
  store.setState({ query: "react" }); // → blocking 업데이트로 처리됨
});
```

- 즉 uSES는 **일관성(consistency)을 위해 동시성(concurrency)을 양보**하는 선택이다. 외부 스토어는 React가 버전을 관리할 수 없으니, 아예 쪼개지 않고 한 번에 그리는 방식으로 tearing 가능성을 없앤다.
- 실무에서 주의할 점: Redux/Zustand의 상태 변경을 `useTransition`으로 감싸도 입력 반응성 개선 효과가 기대만큼 나오지 않는다. [01번](https://github.com/bohodays/TIL/blob/master/React/01_useTransition을_통한_빠른_반응성으로_유저_경험_향상시키기.md)에서 본 "급하지 않은 업데이트" 분리가 필요하면, 그 부분은 React state(`useState`)나 `useDeferredValue`로 옮겨야 한다.

<br>

#### 5. 실무에서 자주 밟는 함정

---

**(1) getSnapshot이 매번 새 객체를 반환 → 무한 루프**

```jsx
// ❌ 호출할 때마다 새 객체 → Object.is 비교가 항상 false → 무한 리렌더
function getSnapshot() {
  return { todos: myStore.todos };
}
// Error: The result of getSnapshot should be cached to avoid an infinite loop

// ✅ 불변 데이터를 그대로 반환
function getSnapshot() {
  return myStore.todos;
}
```

- 스토어가 가변 객체라면, 데이터가 바뀔 때만 새 스냅샷을 만들고 그 외에는 **마지막 스냅샷을 캐싱해서 같은 참조를 반환**해야 한다.
- 필터링·파생값도 같은 문제다. `getSnapshot` 안에서 `todos.filter(...)`를 하면 매번 새 배열이 나온다. 원본을 꺼내고 파생은 컴포넌트에서 `useMemo`로 하거나, 아래 `with-selector`를 쓴다.

**(2) subscribe 함수를 컴포넌트 안에서 선언 → 매 렌더마다 재구독**

```jsx
// ❌ 렌더마다 새 subscribe 함수 → React가 구독 해제/재구독을 반복
function ChatIndicator({ roomId }) {
  const status = useSyncExternalStore(
    (cb) => chat.subscribe(roomId, cb),
    () => chat.getStatus(roomId)
  );
}

// ✅ 컴포넌트 밖에 선언하거나, 의존성이 있으면 useCallback으로 고정
function ChatIndicator({ roomId }) {
  const subscribe = useCallback((cb) => chat.subscribe(roomId, cb), [roomId]);
  const status = useSyncExternalStore(subscribe, () => chat.getStatus(roomId));
}
```

**(3) uSES 값으로 Suspense를 트리거 → 이미 보이던 화면이 fallback으로**

- 스토어 변경은 Transition이 될 수 없다. 그래서 uSES 값에 따라 `use(fetchItem(id))`로 suspend하거나 `lazy` 컴포넌트를 조건부 렌더링하면, [10번](https://github.com/bohodays/TIL/blob/master/React/10_Suspense의_동작_원리와_스트리밍_SSR.md)에서 본 "이전 화면을 유지한 채 다음 화면 준비"가 동작하지 않는다. **가장 가까운 Suspense fallback이 이미 보이던 콘텐츠를 덮어버린다.** 공식 문서도 이 패턴을 권장하지 않는다.

<br>

#### 6. 라이브러리는 어떻게 쓰고 있나 — shim과 with-selector

---

- React 팀은 uSES와 함께 `use-sync-external-store` 패키지도 배포했다.
  - **`use-sync-external-store/shim`**: React 18 미만에서도 같은 API를 쓰게 해주는 폴리필. 라이브러리가 React 17/18을 동시에 지원할 때 사용한다.
  - **`use-sync-external-store/with-selector`**: `useSyncExternalStoreWithSelector(subscribe, getSnapshot, getServerSnapshot, selector, isEqual)` 형태로 **selector + 동등성 비교**를 지원한다. 스토어 전체가 바뀌어도 선택한 조각이 같으면 리렌더를 건너뛴다.

```jsx
import { useSyncExternalStoreWithSelector } from "use-sync-external-store/with-selector";
import { shallow } from "zustand/shallow";

// 스토어 전체 대신 필요한 조각만 구독 + 얕은 비교로 불필요한 리렌더 차단
const { count, step } = useSyncExternalStoreWithSelector(
  store.subscribe,
  store.getState,
  store.getState,
  (state) => ({ count: state.count, step: state.step }), // 새 객체여도
  shallow // 내용이 같으면 이전 참조를 재사용 → 무한 루프 없음
);
```

- `react-redux`의 `useSelector`, Zustand의 `useStore`가 내부적으로 이 훅을 기반으로 구현되어 있다. "selector가 새 객체를 반환하면 리렌더가 계속 일어난다"는 흔한 이슈도 결국 5번의 `getSnapshot` 캐싱 문제와 뿌리가 같다.

<br>

#### 7. 정리

---

- **Tearing**: 동시성 렌더링이 렌더를 쪼개는 사이 외부 스토어가 바뀌면서, 한 화면에 같은 상태의 서로 다른 값이 섞여 보이는 현상.
- **uSES**: `subscribe` + `getSnapshot`으로 외부 스토어를 React에 연결하는 공식 API. 커밋 직전 스냅샷을 다시 확인하고, 값이 바뀌었으면 동기 렌더링으로 다시 그려서 일관성을 보장한다.
- **트레이드오프**: 일관성을 얻는 대신 외부 스토어 업데이트는 Transition이 될 수 없다. 반응성 분리가 필요한 상태는 React state로 관리하는 편이 낫다.
- **함정**: `getSnapshot`은 반드시 캐싱된(같은 참조) 값을 반환하고, `subscribe`는 참조를 고정하고, uSES 값으로 suspend하지 않는다.

Sources:

- [useSyncExternalStore – React](https://react.dev/reference/react/useSyncExternalStore)
- [What is tearing? – reactwg/react-18 Discussion #69](https://github.com/reactwg/react-18/discussions/69)
- [Concurrent React for Library Maintainers – reactwg/react-18 Discussion #70](https://github.com/reactwg/react-18/discussions/70)
