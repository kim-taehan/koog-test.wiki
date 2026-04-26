# Framework Comparison: Koog vs LangChain4j

이 프로젝트는 두 LLM 프레임워크를 **Spring Profile로 전환**하여 동일한 도메인/서비스 코드 위에서 비교할 수 있도록 구성되어 있습니다.

---

## 프레임워크 개요

| 항목 | Koog (JetBrains) | LangChain4j |
|------|------------------|-------------|
| **언어** | **Kotlin-first** | **Java-first** (Kotlin 호환) |
| **출시** | 2024 (0.x, 활발 개발 중) | 2023 (0.x → 1.x) |
| **설계 철학** | Kotlin DSL 기반 에이전트 프레임워크 | Python LangChain의 Java 포팅, 범용 LLM 통합 |
| **코루틴** | `suspend` / `Flow` 네이티브 | `CompletableFuture` 기반 (Reactor 별도 지원) |
| **라이선스** | Apache 2.0 | Apache 2.0 |
| **버전 (이 프로젝트)** | 0.8.0 | 1.13.0 |

---

## LLM 프로바이더 지원

| 프로바이더 | Koog | LangChain4j |
|-----------|------|-------------|
| OpenAI / Azure | O | O |
| Anthropic | O | O |
| Ollama (로컬) | O | O |
| Google Vertex AI | O | O |
| AWS Bedrock | O | O |
| HuggingFace | O | O |
| Mistral / Groq 등 | 일부 | O (광범위) |

LangChain4j가 프로바이더 수에서 더 광범위합니다.

---

## 스트리밍 비교

| 항목 | Koog | LangChain4j |
|------|------|-------------|
| **스트리밍 API** | `Flow<StreamFrame>` | `StreamingChatModel` + 콜백 |
| **프레임 타입** | `TextDelta`, `ReasoningDelta`, `ToolCallDelta` 등 구분 | `onPartialResponse(String)` 콜백 |
| **WebFlux 통합** | `Flow` → SSE 자연스러움 | `Flux.create()` 변환 필요 |
| **Kotlin 친화성** | **네이티브** (suspend, Flow 직접 지원) | Java 콜백 → coroutine 브릿지 필요 |
| **실시간 토큰** | tool 없을 때 지연 있음 (버그로 인한 하이브리드 방식) | **항상 즉시 스트리밍** |

---

## Tool Calling 비교

| 항목 | Koog | LangChain4j |
|------|------|-------------|
| **Tool 정의** | `ToolDescriptor` 수동 구성 | `@Tool` 어노테이션 또는 `ToolSpecification` |
| **Tool 실행 루프** | **수동 구현** (execute → 감지 → 실행 → 재호출) | **자동** (`AiServices`가 루프 내장) |
| **스트리밍 + Tool** | 하이브리드 방식 필요 (Koog 0.8.0 버그) | 자동 처리 |
| **유연성** | 높음 (직접 제어) | 중간 (프레임워크 컨벤션 따름) |

**핵심 차이**: LangChain4j의 `AiServices`는 tool calling 루프를 자동으로 처리합니다.  
Koog는 tool call 감지 → 실행 → 재호출을 개발자가 직접 구현해야 합니다.

---

## 멀티턴 / 메모리 비교

| 항목 | Koog | LangChain4j |
|------|------|-------------|
| **대화 메모리** | **없음** (직접 구현) | `ChatMemory` 내장 |
| **슬라이딩 윈도우** | **없음** (직접 구현) | `MessageWindowChatMemory` 제공 |
| **요약 메모리** | **없음** (직접 구현) | `ChatMemoryProvider` + 커스텀 가능 |
| **메시지 관리** | Prompt DSL로 수동 구성 | `ChatMemory`가 자동 관리 |

이 프로젝트에서 `Conversation` + 슬라이딩 윈도우 + 비동기 요약을 **직접 구현**한 이유입니다.  
LangChain4j는 이를 내장으로 제공하지만, 프레임워크 의존도가 높아집니다.

---

## Spring Boot 통합

| 항목 | Koog | LangChain4j |
|------|------|-------------|
| **Spring Boot Starter** | **없음** (수동 빈 등록) | `langchain4j-spring-boot-starter` 공식 제공 |
| **Auto-configuration** | X | O (`application.properties`로 모델 설정) |
| **빈 와이어링** | `@Configuration`에서 직접 | `@AiService` 어노테이션으로 자동 |

---

## 에이전트 / RAG 지원

| 항목 | Koog | LangChain4j |
|------|------|-------------|
| **에이전트 런타임** | `agents-core` (그래프 기반) | `AiServices` (선형 체인) |
| **RAG** | `rag-base` 모듈 제공 | `EasyRAG`, `ContentRetriever` 등 풍부 |
| **임베딩 / 벡터 DB** | 기본 지원 | Pinecone, Milvus, Weaviate, Chroma 등 광범위 |

---

## 이 프로젝트에서 두 프레임워크 모두 지원하는 이유

1. **비교 학습**: 같은 기능을 두 가지 방식으로 구현하여 차이점을 직접 체험
2. **Koog의 장점 검증**: Kotlin-native 스트리밍이 실제로 더 깔끔한지 확인
3. **버그 우회**: Koog 0.8.0의 스트리밍 tool call 버그 → LangChain4j로 대안 확보
4. **포트 설계 검증**: 동일한 포트 인터페이스(`TokenStreamPort`)로 두 구현체 교체 가능 확인

---

## 선택 가이드

### Koog가 적합한 경우
- **Kotlin 코루틴/Flow 중심** 프로젝트
- **에이전트 워크플로우를 그래프 DSL**로 정의하고 싶은 경우
- JetBrains 생태계를 선호하거나 IntelliJ 통합이 중요한 경우
- 프레임워크 의존을 최소화하고 **직접 제어**를 원하는 경우

### LangChain4j가 적합한 경우
- **Java 팀**이거나 Kotlin 경험이 부족한 경우
- Tool calling, 메모리, RAG를 **빠르게 프로토타이핑**하고 싶은 경우
- 다양한 **벡터 DB / 프로바이더 통합**이 필요한 경우
- Spring Boot **auto-configuration**으로 설정을 최소화하고 싶은 경우
- **커뮤니티 크기**와 레퍼런스가 중요한 경우 (LangChain4j가 훨씬 큼)

---

## 프로파일 전환 방법

```yaml
# application.yml
spring:
  profiles:
    active: langchain4j  # 또는 koog
```

```bash
# 실행 시 전환
./gradlew bootRun --args='--spring.profiles.active=koog'
./gradlew bootRun --args='--spring.profiles.active=langchain4j'
```

프로파일 전환 시 도메인(`domain/`), 서비스(`application/service/`), 컨트롤러(`adapter/inbound/`)는 변경 없이 그대로 사용됩니다. **어댑터(`adapter/outbound/llm/`)만 교체**됩니다.
