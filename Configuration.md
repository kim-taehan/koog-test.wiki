# Configuration

## application.yml 전체 설정

```yaml
spring:
  profiles:
    active: langchain4j      # LLM 프레임워크 선택: 'koog' 또는 'langchain4j'
  config:
    import: optional:file:.env.properties   # 시크릿 파일 자동 임포트

ollama:
  base-url: http://localhost:11434          # Ollama 서버 주소
  model: qwen3:14b                          # 사용할 LLM 모델

chat:
  max-recent-turns: 5       # LLM에 원문으로 전달할 최근 턴 수
  summarize-interval: 3     # 요약을 트리거하는 초과 턴 누적 수

tavily:
  api-key: ${TAVILY_API_KEY:}  # Tavily Search API 키 (.env.properties 또는 환경변수)
```

---

## 설정 항목 상세

### 프로파일 설정

| 값 | 설명 |
|----|------|
| `langchain4j` | LangChain4j 1.13.0 어댑터 사용 (권장, 단일 스트리밍) |
| `koog` | Koog 0.8.0 어댑터 사용 (하이브리드 방식) |

### Ollama 설정

| 항목 | 기본값 | 환경변수 |
|------|--------|---------|
| `ollama.base-url` | `http://localhost:11434` | `OLLAMA_BASE_URL` |
| `ollama.model` | `qwen3:14b` | `OLLAMA_MODEL` |

지원 모델 예시:
```bash
ollama pull qwen3:14b       # 기본값 (추론 능력 우수, 느림)
ollama pull llama3.1:8b     # 가볍고 빠름
ollama pull mistral:7b      # 영어 중심, 빠름
ollama pull gemma2:9b       # Google 모델
```

### 멀티턴 설정

| 항목 | 기본값 | 설명 |
|------|--------|------|
| `chat.max-recent-turns` | `5` | LLM에 원문으로 전달하는 최근 대화 턴 수 |
| `chat.summarize-interval` | `3` | 윈도우 초과 후 요약을 트리거하는 임계값 |

값을 크게 하면 더 많은 히스토리를 유지하지만 LLM 처리 시간이 증가합니다.

### Tavily 설정

| 항목 | 기본값 | 설명 |
|------|--------|------|
| `tavily.api-key` | `${TAVILY_API_KEY:}` | Tavily Search API 키 |

API 키가 없으면 웹 검색 tool이 비활성화됩니다 (오류 없이 tool만 미등록).

---

## 시크릿 관리

### .env.properties 파일 (권장)

프로젝트 루트에 `.env.properties` 파일을 생성합니다 (이미 `.gitignore`에 포함됨):

```properties
# .env.properties
TAVILY_API_KEY=tvly-xxxxxxxxxxxxxxxxxxxxx
```

Spring Boot가 자동으로 읽습니다:
```yaml
spring:
  config:
    import: optional:file:.env.properties
```

### 환경변수

```bash
TAVILY_API_KEY=tvly-xxx ./gradlew bootRun
```

### VM 옵션 (테스트용)

```bash
./gradlew bootRun -Dtavily.api-key=tvly-xxx
```

### 우선순위

1. 환경변수 / 시스템 프로퍼티
2. `.env.properties` 파일
3. `application.yml` 기본값

---

## Ollama 오버라이드

```bash
# 리모트 Ollama 서버 사용
./gradlew bootRun \
  --args='--ollama.base-url=http://remote-server:11434 --ollama.model=llama3.1:8b'

# 또는 환경변수로
OLLAMA_BASE_URL=http://remote-server:11434 OLLAMA_MODEL=llama3.1:8b ./gradlew bootRun
```

---

## 의존성 버전 오버라이드 (build.gradle.kts)

Spring Boot 3.4.1의 BOM이 Kotlin 2.2와 호환되지 않는 버전을 핀하므로, `build.gradle.kts`에서 명시적으로 재정의합니다.

| 라이브러리 | BOM 핀 버전 | 재정의 버전 | 이유 |
|-----------|------------|-----------|------|
| `kotlin-stdlib` | ~2.0.x | **2.2.0** | BOM과 컴파일러 버전 일치 |
| `kotlinx-coroutines` | ~1.8.x | **1.10.2** | Kotlin 2.2 debug metadata v2 지원 |
| `kotlinx-serialization` | ~1.6.x | **1.8.1** | Koog 생성 시리얼라이저의 `typeParametersSerializers()` |
| `ktor-client-cio` | (없음) | **3.2.2** | Koog 내부 OllamaClient의 ServiceLoader 엔진 |

```kotlin
// build.gradle.kts 핵심 설정
extra["kotlin.version"] = "2.2.0"

dependencies {
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-core:1.10.2")
    runtimeOnly("io.ktor:ktor-client-cio:3.2.2")  // Koog 프로파일 전용
}
```

---

## 빈 구성 (config/)

### BeanConfig

`application/service/StreamChatService`를 Spring Bean으로 등록합니다. 순수 Kotlin 서비스에 프레임워크 애노테이션을 추가하지 않기 위한 글루 레이어입니다.

```kotlin
@Configuration
class BeanConfig {
    @Bean
    fun streamChatUseCase(
        tokenStream: TokenStreamPort,
        conversationStore: ConversationStore,
        summarization: SummarizationPort,
        asyncScope: CoroutineScope,
        @Value("\${chat.max-recent-turns:5}") maxRecentTurns: Int,
        @Value("\${chat.summarize-interval:3}") summarizeInterval: Int,
    ): StreamChatUseCase = StreamChatService(...)

    @Bean
    fun asyncScope(): CoroutineScope = CoroutineScope(SupervisorJob() + Dispatchers.IO)
}
```

### OllamaConfig (profile: koog)

```kotlin
@Configuration
@Profile("koog")
class OllamaConfig {
    @Bean
    fun ollamaClient(@Value("\${ollama.base-url}") baseUrl: String): OllamaClient

    @Bean
    fun ollamaModel(@Value("\${ollama.model}") model: String): LLModel
}
```

### LangChain4jConfig (profile: langchain4j)

```kotlin
@Configuration
@Profile("langchain4j")
class LangChain4jConfig {
    @Bean
    fun streamingChatModel(@Value("\${ollama.base-url}") baseUrl: String,
                           @Value("\${ollama.model}") model: String): StreamingChatModel

    @Bean
    fun chatModel(...): ChatModel  // 요약용 비스트리밍 모델
}
```
