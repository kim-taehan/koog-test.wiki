# Multi-Turn Strategy

## 개요

LLM은 컨텍스트 윈도우 크기가 제한되어 있어 무한정 대화 히스토리를 전달할 수 없습니다.  
이 프로젝트는 **슬라이딩 윈도우 + 비동기 요약** 전략으로 이 한계를 해결합니다.

| 설정 | 기본값 | 설명 |
|------|--------|------|
| `chat.max-recent-turns` | `5` | LLM에 원문으로 전달하는 최근 턴 수 |
| `chat.summarize-interval` | `3` | 요약을 트리거하는 초과 턴 누적 수 |

---

## 슬라이딩 윈도우

매 요청마다 LLM에는 다음만 전달됩니다:

```
[SYSTEM: "이전 대화 요약:\n{summary}"]   ← summary가 있을 때만
+ recentMessages(maxRecentTurns)         ← 원문 최근 N턴
```

창 밖으로 밀려난 메시지는 요약 대상이 됩니다.

---

## 턴별 동작 예시

(기본값 기준: `maxRecentTurns=5`, `summarizeInterval=3`)

| 턴 | LLM에 전달 | 초과 턴 수 | 요약 트리거? |
|----|-----------|-----------|------------|
| 1 | 원문 1 | 0 | X |
| 2 | 원문 1~2 | 0 | X |
| 3 | 원문 1~3 | 0 | X |
| 4 | 원문 1~4 | 0 | X |
| 5 | 원문 1~5 | 0 | X |
| 6 | 원문 2~6 | 1 | X |
| 7 | 원문 3~7 | 2 | X |
| **8** | 원문 4~8 | **3** | **O → 턴 1~3 요약 후 제거** |
| 9 | 요약 + 원문 5~9 | 1 | X |
| 10 | 요약 + 원문 6~10 | 2 | X |
| **11** | 요약 + 원문 7~11 | **3** | **O → 기존 요약 + 턴 4~6 재요약 후 제거** |

---

## 요약 프로세스

```
trySummarize(conversation) [비동기 실행]
  │
  ├─ 1. oldMessages(maxRecentTurns) 조회
  │       → N턴 윈도우 밖으로 밀려난 메시지들
  │
  ├─ 2. 비어 있으면 종료 (요약 불필요)
  │
  ├─ 3. 초과 턴 수 계산
  │       → summarizeInterval 미만이면 종료
  │
  ├─ 4. SummarizationPort.summarize(existingSummary, oldMessages) 호출
  │       → 기존 요약 + 오래된 메시지를 LLM에게 요약 요청
  │
  ├─ 5. conversation.summary 업데이트
  │
  ├─ 6. conversation.trimToRecent(maxRecentTurns)
  │       → 요약된 오래된 메시지 제거
  │
  └─ 7. ConversationStore.save(conversation)
```

**핵심:** 요약은 **비동기**로 실행됩니다. 사용자는 현재 응답이 완료된 후 백그라운드에서 요약이 처리되며, 다음 요청부터 요약본이 적용됩니다.

---

## 요약 프롬프트 예시

```
다음 대화를 간결하게 요약해주세요.

[기존 요약이 있는 경우]
이전 요약:
{existingSummary}

새로 추가된 대화:
USER: 안녕하세요. 제 이름은 홍길동입니다.
ASSISTANT: 안녕하세요, 홍길동님!
USER: Kotlin을 배우고 싶어요.
ASSISTANT: 좋습니다! Kotlin은...
```

---

## LLM 메시지 구성

### 요약 없을 때 (초기 단계)

```
[USER] 안녕하세요
[ASSISTANT] 안녕하세요!
[USER] Kotlin이 뭔가요?
[ASSISTANT] Kotlin은 JVM 언어입니다...
[USER] 코루틴도 설명해줘  ← 현재 요청
```

### 요약 있을 때 (윈도우 초과 후)

```
[SYSTEM] 이전 대화 요약:
         사용자가 인사를 나누고 Kotlin과 코루틴에 대해 질문했습니다...

[USER] 스프링 부트와 같이 쓰는 방법은?
[ASSISTANT] 먼저 의존성을 추가하면 됩니다...
[USER] 지금까지 배운 내용 정리해줘  ← 현재 요청
```

---

## 데이터 흐름도

```
사용자 요청
    │
    ▼
StreamChatService.stream(prompt, sessionId)
    │
    ├─ ConversationStore.findById(sessionId) 또는 새 Conversation 생성
    ├─ conversation.addMessage(USER, prompt)
    │
    ▼
buildLlmMessages(conversation)
    ├─ summary가 있으면? → [SYSTEM: "요약: {summary}"] + recentMessages(N)
    └─ 없으면? → recentMessages(N)
    │
    ▼
TokenStreamPort.stream(messages)
    │  ← Flow<ChatToken> 반환 (실시간 스트리밍)
    │
    ├─ 클라이언트에 SSE 토큰 전송
    │
    └─ Flow 완료 후:
         ├─ conversation.addMessage(ASSISTANT, fullResponse)
         ├─ ConversationStore.save(conversation)
         └─ asyncScope.launch { trySummarize(conversation) }  ← 비동기
```

---

## Conversation 도메인 메서드 상세

```kotlin
// 최근 N턴의 메시지 반환
// - 1턴 = USER + ASSISTANT 쌍 (마지막 미완성 턴 포함)
fun recentMessages(n: Int): List<ChatMessage>

// N턴 윈도우 밖의 오래된 메시지 반환
fun oldMessages(n: Int): List<ChatMessage>

// N턴을 초과하는 오래된 메시지 수 (USER 메시지 기준)
fun overflowTurnCount(n: Int): Int  // = max(0, turnCount() - n)

// 최근 N턴만 남기고 나머지 삭제
fun trimToRecent(n: Int)
```
