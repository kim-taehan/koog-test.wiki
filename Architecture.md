# Architecture

## 설계 원칙

**헥사고날 아키텍처 (Ports & Adapters)** 를 기반으로 구성됩니다.  
의존 방향은 **항상 바깥 → 안쪽** 으로만 흐릅니다.

```
adapter → application → domain
(바깥)      (가운데)      (안쪽/순수)
```

- **domain**: 순수 Kotlin. 어떤 프레임워크에도 의존하지 않음.
- **application**: 코루틴/Flow 허용. Spring/Koog 임포트 금지. `@Bean`으로 외부에서 와이어링.
- **adapter**: 프레임워크 코드 허용 (`@RestController`, `@Component`). 포트 인터페이스를 구현.
- **config**: 순수 Kotlin 서비스를 Spring Bean으로 등록하는 글루 레이어.

---

## 전체 구조도

```
┌──────────────────────────────────────────────────────────────────┐
│  adapter/inbound/web                                             │
│  ┌─────────────────────┐  ┌──────────────────┐                   │
│  │  ChatSseController  │  │  HelloController │                   │
│  │  POST /sse          │  │  GET /, /health  │                   │
│  └──────────┬──────────┘  └──────────────────┘                   │
├─────────────┼────────────────────────────────────────────────────┤
│  application                                                     │
│             ▼                                                    │
│  ┌───────────────────────┐                                       │
│  │   StreamChatUseCase   │  ← inbound port (interface)           │
│  └──────────┬────────────┘                                       │
│             ▼                                                    │
│  ┌───────────────────────┐                                       │
│  │   StreamChatService   │  ← use case 구현 (순수 Kotlin)         │
│  └──┬────────┬───────────┘                                       │
│     │        │        │                                          │
│     ▼        ▼        ▼                                          │
│  ┌──────┐ ┌──────┐ ┌──────────────┐                              │
│  │Token │ │Conv- │ │Summarization │  ← outbound ports            │
│  │Stream│ │Store │ │Port          │                              │
│  │Port  │ │      │ │              │                              │
│  └──────┘ └──────┘ └──────────────┘                              │
│                                                                  │
│  ┌────────────┐                                                  │
│  │WebSearch   │  ← outbound port (tool calling용)               │
│  │Port        │                                                  │
│  └────────────┘                                                  │
├──────────────────────────────────────────────────────────────────┤
│  domain (순수 Kotlin, 프레임워크 의존 없음)                         │
│  ┌────────┐ ┌──────────┐ ┌──────────────┐ ┌──────────────────┐   │
│  │ Prompt │ │ChatToken │ │ ChatMessage  │ │WebSearchResult  │   │
│  └────────┘ └──────────┘ │ Conversation │ └──────────────────┘   │
│                          └──────────────┘                        │
├──────────────────────────────────────────────────────────────────┤
│  adapter/outbound                                                │
│                                                                  │
│  [profile: koog]                 [profile: langchain4j]          │
│  ┌──────────────────────────┐    ┌──────────────────────────┐    │
│  │ KoogOllamaTokenStream    │    │ LangChain4jTokenStream   │    │
│  │ Adapter                  │    │ Adapter                  │    │
│  │ (하이브리드 tool calling)  │    │ (단일 스트리밍 tool call)   │    │
│  ├──────────────────────────┤    ├──────────────────────────┤    │
│  │ KoogOllamaSummarization  │    │ LangChain4jSummarization │    │
│  │ Adapter                  │    │ Adapter                  │    │
│  └────────────┬─────────────┘    └──────────┬───────────────┘    │
│               │                             │                    │
│               ▼                             ▼                    │
│         ┌──────────┐                  ┌──────────┐               │
│         │  Ollama  │                  │  Ollama  │               │
│         └──────────┘                  └──────────┘               │
│                                                                  │
│  ┌──────────────────────────┐    ┌──────────────────────────┐    │
│  │ InMemoryConversation     │    │ TavilyWebSearch          │    │
│  │ Store                    │    │ Adapter                  │    │
│  └──────────────────────────┘    └────────────┬─────────────┘    │
│                                               ▼                  │
│                                        ┌──────────┐              │
│                                        │  Tavily  │              │
│                                        └──────────┘              │
├──────────────────────────────────────────────────────────────────┤
│  config                                                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐   │
│  │  BeanConfig  │  │ OllamaConfig │  │ LangChain4jConfig    │   │
│  └──────────────┘  └──────────────┘  └──────────────────────┘   │
└──────────────────────────────────────────────────────────────────┘
```

---

## 패키지 구조

```
src/main/kotlin/develop/x/
├── App.kt
├── config/
│   ├── BeanConfig.kt           ← 유즈케이스 빈 와이어링 + CoroutineScope
│   ├── OllamaConfig.kt         ← Koog OllamaClient, LLModel 빈 (profile: koog)
│   └── LangChain4jConfig.kt    ← LangChain4j 모델 빈 (profile: langchain4j)
├── domain/
│   ├── Prompt.kt               ← 입력 프롬프트 값 객체 (blank 검증)
│   ├── ChatToken.kt            ← 스트리밍 토큰 값 객체
│   ├── ChatMessage.kt          ← role(USER, ASSISTANT, SYSTEM) + content
│   ├── Conversation.kt         ← 대화 세션 (id + messages + summary)
│   └── WebSearchResult.kt      ← 웹 검색 결과 값 객체
├── application/
│   ├── port/
│   │   ├── inbound/
│   │   │   └── StreamChatUseCase.kt       ← 채팅 스트리밍 유즈케이스 인터페이스
│   │   └── outbound/
│   │       ├── TokenStreamPort.kt         ← LLM 토큰 스트리밍 포트
│   │       ├── ConversationStore.kt       ← 대화 저장/조회 포트
│   │       ├── SummarizationPort.kt       ← 대화 요약 포트
│   │       └── WebSearchPort.kt           ← 웹 검색 포트
│   └── service/
│       └── StreamChatService.kt           ← 유즈케이스 구현체
└── adapter/
    ├── inbound/web/
    │   ├── ChatSseController.kt            ← POST /sse (SSE 스트리밍)
    │   └── HelloController.kt              ← GET /, GET /health
    └── outbound/
        ├── llm/
        │   ├── KoogOllamaTokenStreamAdapter.kt      ← [koog] 하이브리드 tool calling
        │   ├── KoogOllamaSummarizationAdapter.kt    ← [koog] 대화 요약
        │   ├── LangChain4jTokenStreamAdapter.kt     ← [langchain4j] 단일 스트리밍
        │   └── LangChain4jSummarizationAdapter.kt   ← [langchain4j] 대화 요약
        ├── persistence/
        │   └── InMemoryConversationStore.kt         ← ConcurrentHashMap 저장소
        └── search/
            └── TavilyWebSearchAdapter.kt            ← Tavily REST API 클라이언트
```

---

## 도메인 모델

### Prompt
```kotlin
@JvmInline
value class Prompt(val value: String) {
    init { require(value.isNotBlank()) { "Prompt must not be blank" } }
}
```
- blank 입력 시 `IllegalArgumentException` 발생
- JvmInline으로 런타임 오버헤드 없음

### ChatMessage
```kotlin
data class ChatMessage(val role: Role, val content: String)
enum class Role { USER, ASSISTANT, SYSTEM }
```

### Conversation
| 메서드 | 설명 |
|--------|------|
| `addMessage(msg)` | 메시지를 히스토리에 추가 |
| `turnCount()` | USER 메시지 수 (한 턴 = 사용자 + 어시스턴트 쌍) |
| `recentMessages(n)` | 최근 N턴의 메시지 (마지막 미완성 턴 포함) |
| `oldMessages(n)` | N턴 윈도우 밖의 오래된 메시지 |
| `trimToRecent(n)` | 최근 N턴만 남기고 나머지 제거 |

### WebSearchResult
```kotlin
data class WebSearchResult(val title: String, val url: String, val snippet: String)
```

---

## 포트 인터페이스

### Inbound
```kotlin
interface StreamChatUseCase {
    data class Result(val sessionId: String, val tokens: Flow<ChatToken>)
    fun stream(prompt: String, sessionId: String?): Result
}
```

### Outbound
```kotlin
// LLM 토큰 스트리밍
fun interface TokenStreamPort {
    fun stream(messages: List<ChatMessage>): Flow<ChatToken>
}

// 대화 저장소
interface ConversationStore {
    fun findById(id: String): Conversation?
    fun save(conversation: Conversation)
}

// 대화 요약
interface SummarizationPort {
    suspend fun summarize(existingSummary: String?, messages: List<ChatMessage>): String
}

// 웹 검색
interface WebSearchPort {
    suspend fun search(query: String, maxResults: Int = 5): List<WebSearchResult>
}
```

---

## StreamChatService 흐름

```
stream(prompt, sessionId?)
  │
  ├─ 1. Prompt 검증 (blank 체크)
  ├─ 2. Conversation 로드 또는 신규 생성
  ├─ 3. USER 메시지 추가
  ├─ 4. LLM 메시지 구성
  │       [SYSTEM: "이전 대화 요약:\n{summary}"]  ← summary가 있을 때만
  │       + recentMessages(maxRecentTurns)
  │
  ├─ 5. TokenStreamPort.stream(messages) → Flow<ChatToken>
  │       - 토큰을 StringBuilder에 버퍼링
  │       - Flow 완료 후: ASSISTANT 메시지 추가 + Conversation 저장
  │       - trySummarize() 비동기 실행 (사용자를 블로킹하지 않음)
  │
  └─ 6. Result(sessionId, tokenFlow) 반환
```
