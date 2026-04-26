# Tool Calling (웹 검색)

## 개요

LLM이 최신 정보가 필요하다고 판단하면 **Tavily Web Search API**를 자동으로 호출합니다.  
Tool calling은 Spring Profile에 따라 두 가지 방식으로 구현되어 있습니다.

| 프로파일 | 방식 | 특징 |
|---------|------|------|
| `koog` | 하이브리드 (execute + executeStreaming) | tool call 감지 후 스트리밍 전환 |
| `langchain4j` | 단일 스트리밍 | 처음부터 토큰 단위 실시간 스트리밍 |

---

## Koog 프로파일 — 하이브리드 방식

Koog 0.8.0의 `executeStreaming()`이 Ollama에 tools를 전달하지 않는 [버그](Koog-Streaming-Bug-Analysis) 때문에 하이브리드 방식을 사용합니다.

### 흐름

```
KoogOllamaTokenStreamAdapter.stream(messages)
  │
  ├─ [Phase 1: Tool Detection Loop] (최대 3회 반복)
  │   │
  │   ├─ client.execute(prompt with tools, model)  ← 비스트리밍
  │   │
  │   ├─ 응답에 ToolCall이 없으면? → Phase 1 루프 종료
  │   │
  │   └─ ToolCall이 있으면?
  │       ├─ emit: "[tool: web_search 호출 중...]\n"
  │       ├─ WebSearchPort.search(query)
  │       ├─ emit: "[tool: web_search 완료]\n"
  │       └─ toolResults에 추가 → 루프 재시작
  │
  └─ [Phase 2: Streaming Final Response]
      ├─ tool 결과를 포함한 prompt 구성
      ├─ client.executeStreaming(prompt, tools=[])  ← 스트리밍
      └─ TextDelta 프레임만 필터링하여 emit
```

### 시퀀스 다이어그램

```
Client          KoogAdapter         Ollama          Tavily
  │                  │                 │               │
  │                  │ execute(tools)  │               │
  │                  │────────────────>│               │
  │                  │<──ToolCall──────│               │
  │                  │                 │               │
  │ SSE: [tool: 호출 중...]             │               │
  │<─────────────────│                 │               │
  │                  │ search(query)   │               │
  │                  │────────────────────────────────>│
  │                  │<──results───────────────────────│
  │                  │                 │               │
  │ SSE: [tool: 완료] │                 │               │
  │<─────────────────│                 │               │
  │                  │ executeStreaming(tool results)  │
  │                  │────────────────>│               │
  │ SSE: 토큰1        │<──token stream──│               │
  │<─────────────────│                 │               │
  │ SSE: 토큰2        │                 │               │
  │<─────────────────│                 │               │
```

---

## LangChain4j 프로파일 — 단일 스트리밍

LangChain4j의 `StreamingChatModel.chat()`은 tools를 포함한 채 **처음부터 토큰 단위로 스트리밍**합니다.

### 흐름

```
LangChain4jTokenStreamAdapter.stream(messages)
  │
  ├─ doStream(messages, remainingIterations=3)
  │   │
  │   ├─ streamingChatModel.chat(request with tools)
  │   │   ├─ onPartialResponse(token) → emit ChatToken  ← 실시간 토큰
  │   │   └─ onCompleteResponse(fullResponse)
  │   │       │
  │   │       ├─ toolCalls 없으면? → flow 종료
  │   │       │
  │   │       └─ toolCalls 있으면?
  │   │           ├─ emit: "[tool: web_search 호출 중...]\n"
  │   │           ├─ WebSearchPort.search(query)
  │   │           ├─ emit: "[tool: web_search 완료]\n"
  │   │           └─ doStream(messages + results, remainingIterations - 1)
  │   │               ← 재귀 호출 (tool 결과 포함하여 재스트리밍)
  │   │
  │   └─ onError(e) → flow close with exception
```

### 시퀀스 다이어그램

```
Client          LC4jAdapter         Ollama          Tavily
  │                  │                 │               │
  │                  │ chat(streaming, tools)          │
  │                  │────────────────>│               │
  │ SSE: 토큰1        │<──partial token─│               │
  │<─────────────────│                 │               │
  │ SSE: 토큰2        │<──partial token─│               │
  │<─────────────────│                 │               │
  │                  │ onCompleteResponse → tool call  │
  │                  │                 │               │
  │ SSE: [tool: 호출 중...]             │               │
  │<─────────────────│                 │               │
  │                  │ search(query)   │               │
  │                  │────────────────────────────────>│
  │                  │<──results───────────────────────│
  │ SSE: [tool: 완료] │                 │               │
  │<─────────────────│                 │               │
  │                  │ chat(tool results, streaming)   │
  │                  │────────────────>│               │
  │ SSE: 최종토큰1    │<──partial token─│               │
  │<─────────────────│                 │               │
  │ SSE: 최종토큰2    │<──partial token─│               │
  │<─────────────────│                 │               │
```

---

## 두 방식 비교

| 항목 | Koog (하이브리드) | LangChain4j (단일 스트리밍) |
|------|-----------------|---------------------------|
| **tool 없는 경우 첫 토큰 도착** | 느림 (execute() 전체 응답 대기) | **빠름** (즉시 스트리밍) |
| **tool 있는 경우 처리** | execute() 감지 → executeStreaming() | 스트리밍 중 onCompleteResponse() 감지 |
| **Ollama 호출 횟수 (tool 없음)** | 1회 | 1회 |
| **Ollama 호출 횟수 (tool 있음)** | 2회 (execute + streaming) | 2회 (streaming × 2) |
| **스트리밍 UX** | tool 없으면 전체 응답 한번에 | **항상 토큰 단위** |
| **구현 복잡도** | 명시적 2단계 흐름 | 재귀 콜백 구조 |

**권장**: 사용자 경험 면에서 `langchain4j` 프로파일이 더 우수합니다.

---

## Tavily 어댑터 상세

**파일:** `adapter/outbound/search/TavilyWebSearchAdapter.kt`

```kotlin
interface WebSearchPort {
    suspend fun search(query: String, maxResults: Int = 5): List<WebSearchResult>
}
```

**Tavily API 요청:**
```json
POST https://api.tavily.com/search
{
  "api_key": "tvly-xxx",
  "query": "검색어",
  "max_results": 5,
  "search_depth": "basic"
}
```

**결과 매핑:**
```
TavilyResult.title   → WebSearchResult.title
TavilyResult.url     → WebSearchResult.url
TavilyResult.content → WebSearchResult.snippet
```

**LLM에 전달되는 형식:**
```
**검색 결과 1**
https://example.com/article
기사 내용 요약...

**검색 결과 2**
...
```

---

## 설정

```yaml
# application.yml
tavily:
  api-key: ${TAVILY_API_KEY:}
```

```properties
# .env.properties (루트 디렉토리, .gitignore에 포함)
TAVILY_API_KEY=tvly-xxxxxxxxxxxxxxxxxxxxx
```

Tavily API 키 없이 실행하면 웹 검색 tool이 등록되지 않으므로 LLM이 tool calling을 시도하지 않습니다.
