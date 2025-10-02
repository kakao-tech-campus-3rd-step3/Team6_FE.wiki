# STOMP

프로젝트에서 사용중인 StompService, useStomp~ 훅을 위한 가이드입니다.

---

## Quick Start

### 1. 환경 설정

먼저 `.env` 파일에 WebSocket 서버 URL을 설정합니다:

```bash
VITE_STOMP_URL="STOMP_URL"
```

### 2. 연결 초기화

앱의 최상위 컴포넌트에서 STOMP 연결을 초기화하고 활성화합니다:

```tsx
import { stompService } from '@/services/stomp/StompService';
import { useAuthStore } from '@/store/authStore';
import { useEffect } from 'react';

function App() {
  const token = useAuthStore((state) => state.token);

  useEffect(() => {
    // STOMP 클라이언트 초기화
    const brokerURL = import.meta.env.VITE_STOMP_URL;
    stompService.initialize(brokerURL, token);

    // 연결 활성화
    stompService.activate();

    // 클린업: 컴포넌트 언마운트 시 연결 해제
    return () => {
      stompService.deactivate();
    };
  }, [token]);

  return <YourApp />;
}
```

> **참고**: `stompService`는 싱글톤으로 구현되어 앱 전역에서 단일 인스턴스를 공유합니다.

### 3. 메시지 구독 및 발행

```tsx
import { useStompSubscription, useStompPublish } from '@/hooks/stomp';
import { useState } from 'react';

function ChatRoom({ roomId }: { roomId: number }) {
  const [messages, setMessages] = useState<string[]>([]);
  const { publish, isConnected } = useStompPublish();

  // 메시지 구독
  useStompSubscription(
    `/topic/room/${roomId}`,
    (message) => {
      const data = JSON.parse(message.body);
      setMessages((prev) => [...prev, data.content]);
    }
  );

  // 메시지 발행
  const sendMessage = (content: string) => {
    publish(`/app/room/${roomId}/message`, {
      content,
      timestamp: Date.now()
    });
  };

  return (
    <div>
      {messages.map((msg, idx) => (
        <div key={idx}>{msg}</div>
      ))}
      <button onClick={() => sendMessage('Hello')} disabled={!isConnected}>
        전송
      </button>
    </div>
  );
}
```

---

## API Reference

### Hooks

#### `useStompConnection`

WebSocket 연결 상태를 추적합니다.

```tsx
const { isConnected, isConnecting, error } = useStompConnection();
```

**반환값**

| 속성 | 타입 | 설명 |
|------|------|------|
| `isConnected` | `boolean` | 연결 성공 여부 |
| `isConnecting` | `boolean` | 연결 시도 중 여부 |
| `error` | `StompError \| null` | 에러 정보 ([에러 코드](#에러-코드) 참고) |

**예제**

```tsx
function ConnectionStatus() {
  const { isConnected, isConnecting, error } = useStompConnection();

  if (isConnecting) return <div>연결 중...</div>;
  if (error) return <div>에러: {error.message}</div>;
  if (isConnected) return <div>연결됨</div>;
  return <div>연결 안됨</div>;
}
```

---

#### `useStompPublish`

메시지를 발행합니다. 객체는 자동으로 JSON 직렬화되며, Authorization 헤더가 자동으로 추가됩니다.

```tsx
const { publish, isConnected, error } = useStompPublish();
```

**반환값**

| 속성 | 타입 | 설명 |
|------|------|------|
| `publish` | `(destination, body, options?) => Promise<boolean>` | 메시지 발행 함수 |
| `isConnected` | `boolean` | 연결 성공 여부 |
| `error` | `StompError \| null` | 에러 정보 |

**파라미터**

- `destination` (`string`): 메시지를 보낼 목적지 (예: `/app/chat/send`)
- `body` (`unknown`): 전송할 데이터 (객체일 경우 자동 JSON 직렬화)
- `options` (`StompPublishOptions`, optional): 발행 옵션
  - `headers`: 커스텀 헤더
  - `skipContentLengthHeader`: Content-Length 헤더 생략 여부

**예제**

```tsx
function ChatInput() {
  const { publish, isConnected } = useStompPublish();

  const sendMessage = async () => {
    const success = await publish('/app/chat/send', {
      roomId: 123,
      message: 'Hello',
      timestamp: Date.now()
    });

    if (success) {
      console.log('메시지 전송 성공');
    }
  };

  return (
    <button onClick={sendMessage} disabled={!isConnected}>
      메시지 전송
    </button>
  );
}
```

**커스텀 헤더 사용**

```tsx
const { publish } = useStompPublish();

publish('/app/game/action', { action: 'start' }, {
  headers: { 'X-Game-Id': '456' },
  skipContentLengthHeader: true
});
```

---

#### `useStompSubscription`

토픽을 구독하고 메시지를 수신합니다. 컴포넌트 언마운트 시 자동으로 구독이 해제됩니다.

```tsx
useStompSubscription(destination, onMessage);
```

**파라미터**

- `destination` (`string | null`): 구독할 토픽 경로. `null`인 경우 구독하지 않음 (조건부 구독에 유용)
- `onMessage` (`(message: IMessage) => void`): 메시지 수신 시 호출될 콜백

**예제**

```tsx
import { useStompSubscription } from '@/hooks/stomp';
import { useState } from 'react';

function ChatRoom({ roomId }: { roomId: number }) {
  const [messages, setMessages] = useState<string[]>([]);

  useStompSubscription(
    `/topic/room/${roomId}`,
    (message) => {
      const data = JSON.parse(message.body);
      setMessages((prev) => [...prev, data.content]);
    }
  );

  return (
    <div>
      {messages.map((msg, idx) => (
        <div key={idx}>{msg}</div>
      ))}
    </div>
  );
}
```

**조건부 구독**

```tsx
function GameRoom({ gameId }: { gameId: number | null }) {
  const [events, setEvents] = useState([]);

  // gameId가 null이면 구독하지 않음
  useStompSubscription(
    gameId ? `/topic/game/${gameId}` : null,
    (message) => {
      const event = JSON.parse(message.body);
      setEvents((prev) => [...prev, event]);
    }
  );

  return <div>{/* ... */}</div>;
}
```

---

### StompService

저수준 API로 직접 STOMP 클라이언트를 제어해야 할 때 사용합니다. 대부분의 경우 React Hooks를 사용하는 것을 권장합니다.

#### `initialize(brokerURL: string, token: string | null)`

STOMP 클라이언트를 초기화합니다.

```typescript
import { stompService } from '@/services/stomp/StompService';

stompService.initialize('https://icebreak.click/ws', 'your-auth-token');
```

#### `activate()`

STOMP 연결을 활성화합니다.

```typescript
stompService.activate();
```

#### `deactivate()`

STOMP 연결을 비활성화하고 모든 구독을 해제합니다.

```typescript
stompService.deactivate();
```

#### `publish(destination: string, body: unknown, options?: object): boolean`

특정 목적지로 메시지를 발행합니다.

```typescript
stompService.publish('/app/chat/message', {
  content: 'Hello World',
  senderId: 123
});
```

#### `subscribe(destination: string, callback: (message: IMessage) => void): Unsubscribe`

특정 목적지를 구독하고 메시지를 수신합니다.

```typescript
const unsubscribe = stompService.subscribe('/topic/room/123', (message) => {
  console.log('Received:', JSON.parse(message.body));
});

// 구독 해제
unsubscribe();
```

---

## 서버 엔드포인트 규칙

프로젝트의 STOMP 엔드포인트는 다음 규칙을 따릅니다:

### 메시지 발행 (Publish)

클라이언트에서 서버로 메시지를 보낼 때 사용하는 prefix입니다.

- **Prefix**: `/app/*`
- **예시**:
  - `/app/room/{roomId}/join` - 대기방 입장
  - `/app/room/{roomId}/message` - 채팅 메시지 전송
  - `/app/game/{gameId}/action` - 게임 액션 전송

### 토픽 구독 (Subscribe)

서버에서 브로드캐스트하는 메시지를 받을 때 사용합니다.

- **Prefix**: `/topic/*`
- **예시**:
  - `/topic/room/{roomId}` - 대기방 전체 메시지
  - `/topic/room/{roomId}/participants` - 참가자 목록 업데이트
  - `/topic/game/{gameId}/state` - 게임 상태 업데이트

### 개인 메시지 (Private Queue)

특정 사용자에게만 전송되는 메시지를 받을 때 사용합니다.

- **Prefix**: `/user/queue/*`
- **예시**:
  - `/user/queue/errors` - 개인 에러 메시지

----

- [STOMP Protocol Specification](https://stomp.github.io/)
- [@stomp/stompjs Documentation](https://stomp-js.github.io/stomp-websocket/codo/extra/docs-src/Usage.md.html)
- [WebSocket API (MDN)](https://developer.mozilla.org/en-US/docs/Web/API/WebSocket)