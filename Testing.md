# Testing

## 개요

총 **82개 테스트**, 모든 레이어를 커버합니다.

**사용 프레임워크:**
- JUnit 5 (`@Test`, `@BeforeEach`, 등)
- kotlin-test (`assertEquals`, `assertFailsWith`, 등)
- Mockito-Kotlin (`mock()`, `whenever()`, `verify()`)
- reactor-test (`StepVerifier`)
- Spring WebFlux `WebTestClient` (컨트롤러 테스트)

---

## 테스트 통계

| 테스트 클래스 | 수 | 레이어 |
|-------------|---|--------|
| `PromptTest` | 5 | domain |
| `ChatTokenTest` | 3 | domain |
| `ChatMessageTest` | 7 | domain |
| `ConversationTest` | 27 | domain |
| `WebSearchResultTest` | 4 | domain |
| `StreamChatServiceTest` | 14 | application/service |
| `ToolCallingIntegrationTest` | 5 | application/service |
| `HelloControllerTest` | 1 | adapter/inbound |
| `ChatSseControllerTest` | 3 | adapter/inbound |
| `KoogOllamaTokenStreamAdapterTest` | 7 | adapter/outbound |
| `InMemoryConversationStoreTest` | 4 | adapter/outbound |
| **합계** | **82** | |

---

## 실행 명령

```bash
# 전체 테스트
./gradlew test

# 레이어별 실행
./gradlew test --tests "develop.x.domain.*"
./gradlew test --tests "develop.x.application.*"
./gradlew test --tests "develop.x.adapter.*"

# 특정 클래스
./gradlew test --tests "develop.x.domain.ConversationTest"

# 특정 메서드
./gradlew test --tests "develop.x.domain.ConversationTest.turnCount returns USER message count"

# 테스트 리포트 열기 (macOS)
open build/reports/tests/test/index.html
```

---

## 레이어별 테스트 전략

### Domain Layer

프레임워크 의존 없이 순수 Kotlin으로 테스트합니다.

**ConversationTest** (27개) — 가장 중요한 도메인 로직:

```kotlin
@Test
fun `recentMessages returns last N turns`() {
    val conv = Conversation("id")
    repeat(3) {
        conv.addMessage(ChatMessage(Role.USER, "q$it"))
        conv.addMessage(ChatMessage(Role.ASSISTANT, "a$it"))
    }
    // 최근 2턴 = 4개 메시지 (USER+ASSISTANT × 2)
    assertEquals(4, conv.recentMessages(2).size)
}

@Test
fun `trimToRecent removes old messages`() {
    val conv = Conversation("id")
    // 6턴 추가 후 최근 3턴만 남기기
    repeat(6) {
        conv.addMessage(ChatMessage(Role.USER, "q"))
        conv.addMessage(ChatMessage(Role.ASSISTANT, "a"))
    }
    conv.trimToRecent(3)
    assertEquals(3, conv.turnCount())
}
```

**PromptTest** (5개):
```kotlin
@Test
fun `blank prompt throws exception`() {
    assertFailsWith<IllegalArgumentException> { Prompt("   ") }
}
```

---

### Application Layer

**StreamChatServiceTest** (14개) — 핵심 유즈케이스 시나리오:

```kotlin
// Mockito-Kotlin으로 포트 모킹
private val tokenStream: TokenStreamPort = mock()
private val conversationStore: ConversationStore = mock()
private val summarization: SummarizationPort = mock()

@Test
fun `new conversation created when sessionId is null`() {
    whenever(tokenStream.stream(any())).thenReturn(flowOf(ChatToken("안녕")))
    val result = service.stream("안녕", null)
    assertNotNull(result.sessionId)
    verify(conversationStore).save(any())
}

@Test
fun `existing conversation reused when sessionId provided`() {
    val existing = Conversation("existing-id")
    whenever(conversationStore.findById("existing-id")).thenReturn(existing)
    val result = service.stream("계속", "existing-id")
    assertEquals("existing-id", result.sessionId)
}
```

**ToolCallingIntegrationTest** (5개):
```kotlin
@Test
fun `tool call triggers web search`() { ... }

@Test
fun `search results are included in final response`() { ... }
```

---

### Adapter Layer (Inbound)

**ChatSseControllerTest** (3개) — WebTestClient로 SSE 엔드포인트 테스트:

```kotlin
@Test
fun `POST sse returns session event followed by token events`() {
    webTestClient.post().uri("/sse")
        .bodyValue(mapOf("prompt" to "안녕"))
        .accept(MediaType.TEXT_EVENT_STREAM)
        .exchange()
        .expectStatus().isOk
        .returnResult(ServerSentEvent::class.java)
        .responseBody
        .take(2)  // session 이벤트 + 첫 번째 토큰
        .test()
        .assertNext { event -> assertEquals("session", event.event()) }
        .assertNext { event -> assertNotNull(event.data()) }
        .verifyComplete()
}

@Test
fun `blank prompt returns 400`() {
    webTestClient.post().uri("/sse")
        .bodyValue(mapOf("prompt" to ""))
        .exchange()
        .expectStatus().isBadRequest
}
```

---

### Adapter Layer (Outbound)

**KoogOllamaTokenStreamAdapterTest** (7개):
```kotlin
@Test
fun `no tool call returns text tokens directly`() { ... }

@Test
fun `tool call triggers search and streams final response`() { ... }

@Test
fun `error in execute propagates as flow error`() { ... }
```

**InMemoryConversationStoreTest** (4개):
```kotlin
@Test
fun `save and findById round-trips correctly`() {
    val conv = Conversation("test-id")
    store.save(conv)
    assertEquals(conv, store.findById("test-id"))
}

@Test
fun `findById returns null for unknown id`() {
    assertNull(store.findById("unknown"))
}
```

---

## 테스트 설계 원칙

1. **레이어 분리**: 각 레이어는 외부 의존 없이 단독 테스트
2. **포트 모킹**: `application/service/` 테스트에서 outbound 포트를 Mockito로 모킹
3. **WebTestClient**: 컨트롤러 테스트는 실제 Spring 컨텍스트 사용 (`@WebFluxTest`)
4. **Flow 테스트**: reactor-test의 `StepVerifier`로 비동기 스트림 검증
5. **도메인 순수성**: domain 테스트는 Mockito 없이 순수 Kotlin

---

## 테스트 리포트

```
build/reports/tests/test/index.html
```

CI 환경에서는 JUnit XML 리포트:
```
build/test-results/test/*.xml
```
