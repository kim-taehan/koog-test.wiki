# Koog 0.8.0 스트리밍 Tool Call 버그 분석

> 작성: 2026-04-20  
> Koog 0.8.0 + Ollama (qwen3:14b) 환경에서 스트리밍 tool call 동작을 분석한 기록.

---

## 배경

`executeStreaming()` 단일 호출로 tool call 감지 + 텍스트 스트리밍을 동시에 처리할 수 있다면, `execute()` (비스트리밍) + `executeStreaming()` 이중 호출이 필요 없어 더 깔끔한 구현이 가능합니다. 이 가능성을 검증했습니다.

---

## Ollama의 스트리밍 tool call 지원

Ollama 자체는 스트리밍 응답에서 `tool_calls`를 별도 필드로 반환합니다.

### 텍스트 응답 (tool 없음)
```json
{"message": {"content": "안"}, "done": false}
{"message": {"content": "녕"}, "done": false}
{"message": {"content": "!"}, "done": true}
```

### Tool call 응답
```json
{"message": {
  "role": "assistant",
  "content": "",
  "tool_calls": [{
    "id": "call_ir71xg6a",
    "function": {"name": "web_search", "arguments": {"query": "latest news from Korea"}}
  }]
}, "done": false}
{"message": {"role": "assistant", "content": ""}, "done": true}
```

**특징**: OpenAI와 달리 tool call을 토큰 단위로 쪼개지 않고 **한 청크에 완전한 JSON**으로 전달합니다.

| | OpenAI | Ollama |
|---|---|---|
| tool call 전달 | `delta.tool_calls`로 토큰 단위 분할 | `message.tool_calls`로 한번에 전달 |
| 파싱 복잡도 | 높음 (인자를 조각별로 조립) | 낮음 (완성된 JSON) |

---

## Koog의 StreamFrame 타입 체계

`executeStreaming()`은 `Flow<StreamFrame>`을 반환합니다:

```
StreamFrame (sealed interface)
├─ DeltaFrame
│   ├─ TextDelta(text, index)
│   ├─ ReasoningDelta(text, index)
│   └─ ToolCallDelta(id, name, content, index)
├─ CompleteFrame
│   ├─ TextComplete(index)
│   ├─ ReasoningComplete(index)
│   └─ ToolCallComplete(id, name, content, index)
└─ End()
```

`filterTextOnly()`는 `TextDelta`만 추출하는 확장 함수입니다.

---

## 실제 테스트 결과

### 수신된 프레임 로그

`executeStreaming(prompt, model, tools)` — tools를 포함하여 호출:

```
← ReasoningDelta(text=Okay, the user wants recent Korea news...)
← ReasoningDelta(text= I should use...)
... (thinking 토큰 약 100개)
← ReasoningComplete(text=[전체 thinking])
← TextDelta(text=I currently)
← TextDelta(text= cannot)
← TextDelta(text= perform)
← TextDelta(text= real-time)
← TextDelta(text= web searches)
...
```

**`ToolCallDelta`나 `ToolCallComplete`가 단 한 건도 수신되지 않았습니다.**

LLM이 "I currently cannot perform real-time web searches"라고 응답 — **tool이 제공되었음을 인식하지 못한 것**입니다.

### 비스트리밍으로 동일 질문

```kotlin
client.execute(prompt with tools, model)
// → ToolCall(id="ollama_tool_call_539490340", name="web_search", args={"query":"..."})
```

**비스트리밍에서는 tool call이 정상 반환됩니다.**

### Ollama 직접 호출 (curl, stream: true)

```bash
curl -X POST http://localhost:11434/api/chat \
  -d '{"model":"qwen3:14b", "stream":true, "tools":[...], "messages":[...]}'
```

```json
{"message": {"tool_calls": [{"function": {"name": "web_search", ...}}]}, "done": false}
```

**Ollama 자체는 스트리밍에서도 tool call을 정상 반환합니다.**

---

## 근본 원인: Koog OllamaClient 버그

| 호출 방식 | tools 전달 | tool call 반환 |
|---|---|---|
| Ollama 직접 (curl, stream=true) | ✅ | ✅ |
| Koog `execute()` (비스트리밍) | ✅ | ✅ |
| Koog `executeStreaming()` | ❌ **null 전달** | ❌ |

### 바이트코드 분석

`prompt-executor-ollama-client-jvm-0.8.0.jar`의 `OllamaClient$executeStreaming` 디컴파일 결과:

```
// executeStreaming() inner class 초기화 (offset 25-29)
25: aload_2          // model (param 2) ✓
26: aload_0          // this ✓
27: aload_1          // prompt (param 1) ✓
28: aconst_null      // tools 대신 null 전달! ❌
29: invokespecial    // OllamaClient$executeStreaming$1.<init>()
```

Inner class의 생성자 시그니처: `(LLModel, OllamaClient, Prompt, Continuation)` — **tools 파라미터가 없습니다.**

OllamaChatRequestDTO 생성 부분:
```
// invokeSuspend() (offset 115-116)
new OllamaChatRequestDTO(
  model,       // ✓
  messages,    // ✓
  null,        // tools ← 항상 null ❌
  null,        // format
  options,
  true,        // stream = true
  ...
)
```

**메서드 시그니처는 `List<ToolDescriptor>`를 받지만, 구현체에서 해당 파라미터를 한 번도 참조하지 않습니다.**

---

## 관련 GitHub 이슈 / PR

| 링크 | 내용 |
|------|------|
| [Issue #624](https://github.com/JetBrains/koog/issues/624) | `Missing tools argument in executeStreaming()` |
| [Issue #513](https://github.com/JetBrains/koog/issues/513) | `Any plans to support stream tool call?` |
| [PR #747](https://github.com/JetBrains/koog/pull/747) | `Refactor streaming api to support tool calls` (2025-09-18 머지) |

**PR #747 분석**: streaming API를 `Flow<String>` → `Flow<StreamFrame>`으로 변경하고 파싱 로직(`emitToolCallDelta`)을 추가했지만, **요청 빌드에서 tools를 DTO에 전달하는 부분이 누락된 채 0.8.0에 릴리스**되었습니다.  
→ 파싱은 준비되어 있으나 Ollama가 tool call을 생성하지 않는 것이 문제입니다.

---

## 채택한 하이브리드 방식

```
Phase 1: execute() — 비스트리밍으로 tool call 감지 (최대 3회 반복)
  ├─ tool call 없음 → execute() 응답을 단일 청크로 전달
  └─ tool call 있음 → tool 실행 → 루프

Phase 2: executeStreaming() — tool 결과 포함 최종 응답 스트리밍 (tool call이 있었을 때만)
```

### 트레이드오프

| 항목 | 하이브리드 방식 |
|------|---------------|
| **tool 없는 경우 스트리밍** | 전체 응답이 한번에 전달 (토큰 단위 아님) |
| **tool 없는 경우 속도** | execute() 1회만 호출 (이전 방식 대비 개선) |
| **tool 있는 경우** | 정확히 감지, 최종 응답은 토큰 단위 스트리밍 |

---

## 향후 계획

Koog의 `OllamaClient.executeStreaming()`에서 tools를 DTO에 전달하도록 수정되면 하이브리드 방식 없이 **단일 스트리밍**으로 전환할 수 있습니다. 이미 파싱 로직(`emitToolCallDelta`)은 구현되어 있어 요청 측 수정만 필요합니다.

그전까지는 `langchain4j` 프로파일을 권장합니다 — LangChain4j는 이 문제가 없습니다.
