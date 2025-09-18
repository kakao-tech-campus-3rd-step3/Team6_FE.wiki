## STOMP

STOMP(Simple Text Oriented Messaging Protocol)는 실시간 양방향 통신을 위한 프로토콜입니다.
</br>얼음땡에서는 방장과 참여자 간 동시 진행을 위해 사용하고 있습니다.

- **대기실**: 참가자 입장/퇴장 실시간 알림
- **게임 진행**: 페이지 변경, 상태 업데이트

### 왜 STOMP를 사용하나요?

일반 WebSocket 대신 STOMP를 사용하는 이유:

- **구독/발행 패턴**: 특정 주제(topic)에 대해서만 메시지 수신
- **인증**: JWT 토큰을 통한 보안 연결
- **자동 재연결**: 네트워크 끊김 시 자동 복구
- **메시지 라우팅**: 서버에서 메시지를 적절한 클라이언트에게 전달

## 프로젝트 구조

<pre>
src/
├── context/
│   ├── StompContext.ts          # STOMP 컨텍스트 타입 정의
│   ├── StompProvider.tsx        # 핵심 STOMP 연결 관리
│   └── ConditionalStompProvider.tsx  # 경로별 조건부 연결
├── hooks/stomp/
│   ├── useStompConnection.ts    # 연결 상태 확인
│   ├── useStompSubscription.ts  # 메시지 구독
│   ├── useStompPublish.ts       # 메시지 발송
│   └── useStompContext.tsx      # 컨텍스트 접근
├── constants/
│   └── stomp-path.ts           # STOMP 연결이 필요한 경로들
└── hooks/waitingroom/
    └── useWaitingRoomData.ts   # 대기실 STOMP 사용 예시
</pre>

## 자동 연결 관리

`ConditionalStompProvider`가 현재 경로와 인증 상태를 확인하여 자동으로 STOMP 연결을 관리합니다.

### 연결이 필요한 페이지

- `/create-room`
- `/menu`
- `/waiting-room`
- `/random-roulette`
- `/ending`
- `/topic-recommend`
- `/manitto`
- `/profile-check`
- `/profile-view`
- `/profile?purpose=create-room` (방 생성 플로우,방장)

<pre>만약 새로운 페이지가 추가된다면 `constants/stomp-path.ts`에 경로를 추가해주세요</pre>

---

### 연결 흐름

1. **경로 확인** → STOMP_REQUIRED_PATHS에 포함된 페이지인가?
2. **토큰 확인** → 프로필 생성이 완료된 사용자인가?
3. **STOMP 연결** → SockJS + Bearer 토큰으로 서버 연결(대기실에서 이 과정을 수행합니다.)
4. **구독/발행** → 필요한 토픽 구독하고 메시지 주고받기

연결은 대기실에 한 번 참여하고 나면 쭉 이어지므로 그 이후에는 연결 상태를 관리해야 합니다.

### 메시지 패턴

- **`/topic/*`**: 브로드캐스트 (여러 클라이언트가 구독)
  - 예: `/topic/waiting-room/123` → 방 123의 모든 참가자에게
- **`/user/queue/*`**: 개인 메시지 (특정 사용자에게만)
  - 예: `/user/queue/errors` → 현재 사용자에게만 에러 알림
- **`/app/*`**: 서버로 메시지 발송
  - 예: `/app/waiting-room/123/join` → 서버에 입장 요청

## 기본 사용법

### 1. 연결 상태 확인

```tsx
import { useStompConnection } from "@/hooks/stomp";

const MyComponent = () => {
  const { isConnected, isConnecting, error } = useStompConnection();

  if (isConnecting) return <div>연결 중...</div>;
  if (error) return <div>연결 오류: {error}</div>;
  if (!isConnected) return <div>연결되지 않음</div>;

  return <div>연결됨!</div>;
};
```

### 2. 메시지 발송

```tsx
import { useStompPublish } from "@/hooks/stomp";

const PublishExample = () => {
  const { publish, isConnected, error } = useStompPublish();

  const sendMessage = async () => {
    if (!isConnected) return;

    const success = await publish("/topic/room/123", {
      type: "CHAT",
      message: "안녕하세요!",
      userId: "user123",
    });

    if (success) {
      console.log("메시지 발송 성공");
    } else {
      console.error("메시지 발송 실패");
    }
  };

  return (
    <button onClick={sendMessage} disabled={!isConnected}>
      메시지 보내기
    </button>
  );
};
```

### 3. 메시지 구독

```tsx
import { useStompSubscription } from "@/hooks/stomp";
import { useEffect, useState } from "react";

const SubscriptionExample = () => {
  const [messages, setMessages] = useState([]);

  const { isSubscribed, error } = useStompSubscription("/topic/room/123", (message) => {
    const data = JSON.parse(message.body);
    setMessages((prev) => [...prev, data]);
  });

  if (error) return <div>구독 오류: {error}</div>;

  return (
    <div>
      <p>구독 상태: {isSubscribed ? "구독 중" : "구독 안됨"}</p>
      <ul>
        {messages.map((msg, index) => (
          <li key={index}>{msg.message}</li>
        ))}
      </ul>
    </div>
  );
};
```

### 커스텀 헤더와 옵션

```tsx
// 발송 시 커스텀 헤더
const { publish } = useStompPublish();

await publish("/topic/room/123", data, {
  headers: {
    "custom-header": "value",
    "content-type": "application/json",
  },
  skipContentLengthHeader: true,
});

// 구독 시 옵션
const { isSubscribed } = useStompSubscription("/topic/room/123", handleMessage, {
  id: "my-subscription-id",
  ack: "client",
  headers: {
    "custom-header": "value",
  },
});
```

### 조건부 구독

```tsx
const ChatRoom = ({ roomId, isActive }) => {
  const destination = isActive ? `/topic/room/${roomId}` : null;

  const { isSubscribed } = useStompSubscription(
    destination, // null이면 구독하지 않음
    (message) => {
      console.log("새 메시지:", JSON.parse(message.body));
    },
  );

  return <div>구독 상태: {isSubscribed ? "활성" : "비활성"}</div>;
};
```

## 실제 사용 시나리오

### 대기실 예시 (useWaitingRoomData)

```tsx
import { useWaitingRoomData } from "@/hooks/waitingroom/useWaitingRoomData";

const WaitingRoom = ({ roomId }: { roomId: string }) => {
  const { participants, maxParticipants, isConnected } = useWaitingRoomData({
    roomId,
    isHost: false, // 방장이 아닌 경우
  });

  if (!isConnected) {
    return <div>서버 연결 중...</div>;
  }

  return (
    <div>
      <h2>
        대기실 ({participants.length}/{maxParticipants})
      </h2>
      <ul>
        {participants.map((p) => (
          <li key={p.id}>
            {p.name} {p.role === "HOST" ? "HOST" : "PARTICIPANT"}
          </li>
        ))}
      </ul>
    </div>
  );
};
```

**내부적으로 일어나는 일**

1. 컴포넌트 마운트 시 `/topic/waiting-room/{roomId}` 구독
2. 방장이 아니면 `/app/waiting-room/{roomId}/join` 발행 (입장 알림)
3. 서버에서 오는 메시지 타입별 처리:
   - `PARTICIPANT_LIST`: 전체 참가자 목록 업데이트
   - `PARTICIPANT_JOINED`: 새 참가자 추가
   - `USER_LEFT`: 참가자 제거

## 인증

모든 STOMP 요청에는 자동으로 JWT 토큰이 포함됩니다.

- 연결 시: `Authorization: Bearer <token>` 헤더
- 발송/구독 시: 자동으로 토큰 헤더 추가

**중요**: 토큰이 없으면 STOMP 연결이 생성되지 않습니다.

## 에러 처리

```tsx
const ErrorHandlingExample = () => {
  const { publish, error: publishError } = useStompPublish();
  const { isSubscribed, error: subscribeError } = useStompSubscription("/topic/room/123", handleMessage);

  useEffect(() => {
    if (publishError) {
      console.error("발송 오류:", publishError);
      // 사용자에게 오류 알림
    }
  }, [publishError]);

  useEffect(() => {
    if (subscribeError) {
      console.error("구독 오류:", subscribeError);
      // 재시도 로직 또는 사용자 알림
    }
  }, [subscribeError]);

  // ...
};
```

## 개발 환경 설정

### 환경 변수

`.env` 파일에서 STOMP 서버 URL을 설정(배포 주소의 경우 별도로 올릴 예정입니다.)

```bash
# 로컬 개발
VITE_STOMP_URL="배포 주소"

# 배포 환경
VITE_STOMP_URL=wss://your-domain.com/ws
```

### 개발 도구

**1. 브라우저 개발자 도구**

- Network 탭에서 WebSocket 연결 확인
- Console에서 STOMP 로그 확인

## 주의사항

1. **토큰 필요**: STOMP 연결은 인증 토큰이 있을 때만 시도됩니다
2. **자동 재연결**: 연결이 끊어지면 자동으로 재연결을 시도합니다
3. **로깅**: 개발 환경에서는 상세한 로그가 출력됩니다
4. **보안**: 민감한 정보(토큰 등)는 로그에서 자동으로 마스킹됩니다
5. **메모리 누수 방지**: 컴포넌트 언마운트 시 자동으로 구독이 해제됩니다

### 자주 발생하는 문제들

**1. 연결이 안 됨**

```
"웹소켓 연결 오류가 발생했습니다"

해결방법:
- 서버가 실행 중인지 확인
- VITE_STOMP_URL이 올바른지 확인
- 방화벽/프록시 설정 확인
- 네트워크 탭에서 연결 상태 확인
```

**2. 인증 실패**

```
"인증 토큰이 없어 소켓 연결 생략"

해결방법:
- 로그인 상태 확인
- 개발자 도구 - 애플리케이션 - 로컬 스토리지 확인
- 토큰 만료 여부 확인
- authStore.token 값 확인
```

**3. 메시지가 안 옴**

```
구독했는데 메시지가 수신되지 않음

해결방법:
- 구독 경로가 올바른지 확인
- 서버에서 해당 토픽으로 메시지를 보내는지 확인
- 콘솔에서 "구독 성공" 로그 확인
- 권한 문제 확인 (방 참가자가 맞는지 등)
```

**4. 자동 재연결 실패**

```
연결이 끊어진 후 재연결되지 않음

해결방법:
- 네트워크 연결 확인
- 서버 상태 확인
- 페이지 새로고침 시도
- 토큰 유효성 확인
```

### 디버깅 로그 확인

개발 환경에서는 브라우저 콘솔에서 STOMP 관련 로그를 볼 수 있습니다.

```javascript
// 성공적인 연결 로그
STOMP Provider 초기화: {brokerURL: "ws://localhost:8080/ws", token: "EXISTS"}
STOMP 연결 성공
구독 성공: sub-123 -> /topic/waiting-room/456
메시지 발송 성공: /app/waiting-room/456/join

// 에러 로그
STOMP 에러: 인증 실패
구독 실패: /topic/room/123
메시지 발송 실패: /app/room/123/action
```

## 추가 자료(개인적으로 공식문서가 불친절해서 추천은 하지 않습니다.)

- [STOMP 공식 문서](https://stomp-js.github.io/api-docs/latest/classes/Client.html)
- [SockJS 문서](https://github.com/sockjs/sockjs-client)
- [STOMP 기반 소켓 서버 활용하기 - tistory](https://adjh54.tistory.com/574)
---
