# STOMP 모니터링 & 디버깅 가이드

STOMP 연결의 메모리 릭과 성능 문제를 디버깅을 위해 작성되었습니다.

---

## 1. 개발 모드 모니터링 패널

프로젝트에는 개발 모드에서만 동작하는 실시간 STOMP 모니터링 컴포넌트가 포함되어 있습니다.

### 사용 방법

앱의 최상위 컴포넌트에 `<StompMonitor />` 추가:

```tsx
import { StompMonitor } from "@/components/dev/StompMonitor";

function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <Layout>
        <Stack />
      </Layout>
      {process.env.NODE_ENV === "development" && <StompMonitor />}
    </QueryClientProvider>
  );
}
```

> **참고**: `import.meta.env.DEV`가 false인 프로덕션 빌드에서는 자동으로 렌더링되지 않습니다.

### 기능

- O/X **실시간 연결 상태 표시**
- **메모리 사용량 모니터링** (handlers, subscriptions, listeners)
- **활성 구독 목록 실시간 확인**
- **메모리 릭 자동 경고** (임계값 초과 시)
- **1초마다 자동 갱신**

### 모니터링 메트릭 설명

#### 메시지 핸들러 (Message Handlers)

- STOMP 메시지를 받기 위해 등록된 콜백 함수의 개수
- `useStompSubscription('/topic/room/123', callback)` 호출마다 +1
- **정상 범위**: 0~10개
- **경고 임계값**: 10개 초과(임시)

#### STOMP 구독 (STOMP Subscriptions)

- 실제 STOMP 서버와 맺은 구독 연결의 개수
- 같은 destination에 여러 핸들러가 있어도 구독은 1개만 생성됨
- **정상 범위**: 0~10개
- **경고 임계값**: 10개 초과(임시)

**예시:**

```tsx
// 컴포넌트 A
useStompSubscription("/topic/room/123", callbackA); // 구독 +1

// 컴포넌트 B
useStompSubscription("/topic/room/123", callbackB); // 구독 +0 (이미 구독됨)

// 결과: 메시지 핸들러 2개, STOMP 구독 1개
```

#### 상태 리스너 (State Listeners)

- STOMP 연결 상태(`isConnected`, `isConnecting`, `error`)의 변화를 감지하는 컴포넌트의 개수
- `useStompConnection()` 또는 `useStompPublish()` 사용마다 +1
- **정상 범위**: 0~20개
- **경고 임계값**: 20개 초과

### 메모리 릭 감지

다음 조건 중 하나라도 충족되면 노란색 경고 메시지가 표시됩니다:

- 메시지 핸들러 > 10개
- STOMP 구독 > 10개
- 상태 리스너 > 20개

**경고 예시:**

```
⚠️ 메모리 릭 경고: 핸들러 수가 비정상적으로 높습니다.
구독이 제대로 해제되고 있는지 확인하세요.
```

### 해석 방법

- **마운트 시 숫자가 증가**: 정상
- **언마운트 시 숫자가 감소**: 정상 (구독 해제됨)
- **언마운트 시 숫자가 그대로**: 비정상 (구독 해제 안됨)

---

## 3. Chrome DevTools 활용

### Memory 프로파일링

메모리 릭을 정밀하게 진단하려면 Chrome DevTools의 Memory 탭을 확인해주세요.

**절차:**

1. Chrome DevTools → **Memory** 탭
2. **Heap snapshot** 선택 → **Take snapshot**
3. STOMP 연결 전 스냅샷 촬영 (Snapshot #1)
4. 대기방 입장/퇴장 10-20회 반복
5. 다시 스냅샷 촬영 (Snapshot #2)
6. Snapshot #2 선택 → **Comparison** 뷰로 변경
7. Snapshot #1과 비교하여 증가한 객체 확인

**찾아야 할 것들:**

- `StompSubscription` 객체 누적
- `Map` 크기 증가 (`messageHandlers`, `stompSubscriptions`)
- Event Listener 누적
- Detached DOM nodes

### Performance Monitor

실시간 메모리 사용량을 모니터링하려면:

**Chrome DevTools → More tools → Performance monitor**

**모니터링 지표:**

- **JS heap size**: 지속적으로 증가 → 메모리 릭
- **DOM Nodes**: 계속 증가 → 구독 해제 안됨
- **JS event listeners**: 이벤트 리스너 누적

---

## 4. 디버그 API

개발 모드에서 콘솔을 통해 STOMP 상태를 직접 확인할 수 있습니다.

### 연결 상태 확인

```tsx
import { stompService } from "@/services/stomp/StompService";

// 현재 상태 확인
const state = stompService.getState();
console.log(state.isConnected, state.isConnecting, state.error);
```

### 디버그 정보 확인

```tsx
// 개발 모드에서만 동작
const debugInfo = stompService.getDebugInfo();
console.log(debugInfo);

/* 출력 예시:
{
  messageHandlersSize: 3,
  stompSubscriptionsSize: 2,
  stateListenersSize: 5,
  messageHandlers: [
    { destination: "/topic/room/123", handlerCount: 2 },
    { destination: "/topic/game/456", handlerCount: 1 }
  ],
  stompSubscriptions: ["/topic/room/123", "/topic/game/456"],
  state: {
    isConnected: true,
    isConnecting: false,
    error: null
  }
}
*/
```

---

## 5. 자주 발생하는 문제

### 메시지가 전송되지 않음

**원인**: 연결이 완료되지 않은 상태에서 메시지 발송 시도

**해결**:

```tsx
const { publish, isConnected } = useStompPublish();

const handleSend = () => {
  if (!isConnected) {
    alert("STOMP 연결이 완료되지 않았습니다");
    return;
  }
  publish("/app/message", { content: "hello" });
};
```

### 중복 메시지 수신

**원인**: 컴포넌트 리렌더링으로 인한 구독 중복

**해결**: `useStompSubscription`은 자동으로 중복 구독을 방지합니다. destination이 변경되지 않는 한 재구독하지 않습니다.

```tsx
// destination이 안정적
useStompSubscription(`/topic/room/${roomId}`, handleMessage);

// 매 렌더링마다 새 destination (X)
useStompSubscription(`/topic/room/${Math.random()}`, handleMessage);
```

### 토큰 만료

**원인**: 인증 토큰이 만료되었을 때

**해결**:

```tsx
useEffect(() => {
  const token = useAuthStore.getState().token;

  // 토큰이 변경될 때마다 재연결
  stompService.initialize(import.meta.env.VITE_STOMP_URL, token);
  stompService.activate();

  return () => stompService.deactivate();
}, [token]); // token을 dependency에 추가
```

### 구독이 해제되지 않음

**원인**: `useStompSubscription` 대신 직접 `subscribe()` 호출 후 `unsubscribe()` 누락

**해결**:

```tsx
// 메모리 릭 발생
useEffect(() => {
  stompService.subscribe("/topic/room/123", handleMessage);
  // unsubscribe 안함!
}, []);

// Hook 사용 (자동 해제)
useStompSubscription("/topic/room/123", handleMessage);

// 직접 subscribe 시 반드시 unsubscribe
useEffect(() => {
  const unsubscribe = stompService.subscribe("/topic/room/123", handleMessage);
  return unsubscribe; // 언마운트 시 자동 해제
}, []);
```
---

## 6. 성능 최적화 팁

### 불필요한 구독 방지

```tsx
// 조건부 구독
useStompSubscription(roomId ? `/topic/room/${roomId}` : null, handleMessage);

// 항상 구독 후 메시지 필터링
useStompSubscription("/topic/room/123", (message) => {
  if (roomId === 123) {
    handleMessage(message);
  }
});
```

### 상태 리스너 최소화

```tsx
// 모든 자식 컴포넌트에서 상태 구독
function Parent() {
  const { isConnected } = useStompConnection(); // +1
  return (
    <>
      <ChildA /> {/* 내부에서 useStompConnection() +1 */}
      <ChildB /> {/* 내부에서 useStompConnection() +1 */}
    </>
  );
}

// 부모에서 props로 전달
function Parent() {
  const { isConnected } = useStompConnection(); // +1
  return (
    <>
      <ChildA isConnected={isConnected} />
      <ChildB isConnected={isConnected} />
    </>
  );
}
```

---

## 참고 자료

- [Chrome DevTools Memory Profiler](https://developer.chrome.com/docs/devtools/memory-problems/)
- [React Memory Leaks](https://react.dev/learn/you-might-not-need-an-effect#subscribing-to-an-external-store)
