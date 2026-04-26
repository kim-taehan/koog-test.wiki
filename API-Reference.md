# API Reference

## 엔드포인트 목록

| Method | Path | 설명 |
|--------|------|------|
| `GET` | `/` | 인사 메시지 및 사용법 안내 |
| `GET` | `/health` | 헬스 체크 |
| `POST` | `/sse` | SSE 채팅 스트리밍 (메인 엔드포인트) |

Swagger UI: `http://localhost:8080/swagger-ui.html`

---

## POST /sse

멀티턴 대화 + 웹 검색 tool calling을 지원하는 **SSE 스트리밍 엔드포인트**.

### 요청

```
POST /sse
Content-Type: application/json
```

**Request Body:**

```json
{
  "prompt": "안녕하세요",
  "sessionId": null
}
```

| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| `prompt` | `String` | 필수 | 사용자 메시지. 공백만 있을 경우 400 반환 |
| `sessionId` | `String?` | 선택 | 이전 대화의 세션 ID. `null`이면 새 대화 생성 |

### 응답

```
Content-Type: text/event-stream
```

**첫 번째 이벤트 — 세션 ID:**

```
event: session
data: f47ac10b-58cc-4372-a567-0e02b2c3d479
```

**이후 이벤트 — 토큰 스트림:**

```
data: 안
data: 녕
data: 하세요
data: !

```

*(빈 줄은 SSE 이벤트 구분자)*

### Tool Calling 발생 시 응답

LLM이 웹 검색이 필요하다고 판단하면 상태 메시지가 삽입됩니다.

```
event: session
data: <sessionId>

data: [tool: web_search 호출 중...]
data: [tool: web_search 완료]
data: 검색
data:  결과에
data:  따르면
...
```

### 에러 응답

| HTTP 코드 | 원인 |
|----------|------|
| `400 Bad Request` | `prompt`가 비어 있거나 공백만 있는 경우 |
| `503 Service Unavailable` | Ollama 서버에 연결할 수 없는 경우 (요청 시점 오류) |

---

## 예시 시나리오

### 1. 단순 대화

```bash
curl -N -X POST http://localhost:8080/sse \
  -H 'Content-Type: application/json' \
  -d '{"prompt":"Kotlin 코루틴을 간단히 설명해줘"}'
```

```
event: session
data: abc123

data: Kotlin
data:  코루틴은
data:  비동기
data:  프로그래밍을
data: ...
```

### 2. 멀티턴 대화

**1턴:**
```bash
curl -N -X POST http://localhost:8080/sse \
  -H 'Content-Type: application/json' \
  -d '{"prompt":"내 이름은 홍길동이야"}'

# → event: session
# → data: SESSION_ID_HERE
# → data: 안녕하세요, 홍길동님!
```

**2턴 (세션 재사용):**
```bash
curl -N -X POST http://localhost:8080/sse \
  -H 'Content-Type: application/json' \
  -d '{"prompt":"내 이름 기억해?", "sessionId":"SESSION_ID_HERE"}'

# → data: 물론이죠! 홍길동님이시잖아요.
```

### 3. 웹 검색 (Tavily API 키 필요)

```bash
curl -N -X POST http://localhost:8080/sse \
  -H 'Content-Type: application/json' \
  -d '{"prompt":"오늘 서울 날씨 알려줘"}'

# → data: [tool: web_search 호출 중...]
# → data: [tool: web_search 완료]
# → data: 오늘 서울의 날씨는...
```

---

## GET /

```bash
curl http://localhost:8080/
```

**응답:**
```
안녕하세요! SSE 채팅 API입니다.
POST /sse 엔드포인트로 대화를 시작하세요.
```

---

## GET /health

```bash
curl http://localhost:8080/health
```

**응답 (JSON):**
```json
{
  "status": "UP",
  "service": "koog-test",
  "version": "1.0.0"
}
```

---

## SSE 이벤트 타입 정리

| event 타입 | data 형식 | 설명 |
|------------|----------|------|
| `session` | UUID 문자열 | 세션 ID (항상 첫 번째로 전송) |
| *(없음, 기본)* | 토큰 문자열 | LLM 응답 토큰 |
| *(없음, 기본)* | `[tool: {name} 호출 중...]` | tool 실행 시작 알림 |
| *(없음, 기본)* | `[tool: {name} 완료]` | tool 실행 완료 알림 |
