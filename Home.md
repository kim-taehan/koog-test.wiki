# koog-test Wiki

Spring Boot 3.4 (WebFlux) + Kotlin 2.2 + JetBrains Koog 0.8 기반의 **스트리밍 채팅 API** 프로젝트.  
로컬 Ollama 인스턴스와 연동하여 **Server-Sent Events(SSE)** 로 LLM 토큰을 실시간 스트리밍합니다.

---

## 주요 기능

| 기능 | 설명 |
|------|------|
| **실시간 토큰 스트리밍** | SSE(`text/event-stream`)로 LLM 응답을 토큰 단위로 전송 |
| **멀티턴 대화** | 세션 ID 기반 대화 히스토리 유지 |
| **자동 요약** | 슬라이딩 윈도우 초과 시 비동기로 오래된 대화를 LLM 요약 |
| **웹 검색 Tool Calling** | Tavily Search API를 통해 LLM이 실시간 정보를 검색 |
| **프레임워크 전환** | Spring Profile로 Koog ↔ LangChain4j 어댑터를 런타임 없이 교체 |

---

## 기술 스택

| 구분 | 기술 | 버전 |
|------|------|------|
| 언어 | Kotlin (JVM) | 2.2.0 |
| JVM | Foojay 자동 프로비저닝 | 21 |
| 프레임워크 | Spring Boot (WebFlux, Reactor Netty) | 3.4.1 |
| 비동기 | kotlinx-coroutines | 1.10.2 |
| LLM 프레임워크 | JetBrains Koog **또는** LangChain4j (프로파일로 전환) | 0.8.0 / 1.13.0 |
| LLM 런타임 | Ollama (로컬) | - |
| 웹 검색 | Tavily Search API | REST |
| API 문서 | springdoc-openapi (Swagger UI) | 2.8.6 |
| 빌드 | Gradle (Kotlin DSL) | Wrapper 8.14 |
| 테스트 | JUnit 5 + kotlin-test + Mockito-Kotlin + reactor-test | - |

---

## Wiki 페이지 목록

- **[Architecture](Architecture)** — 헥사고날 아키텍처, 레이어별 책임, 패키지 구조
- **[Getting Started](Getting-Started)** — 사전 조건, 실행, smoke test
- **[API Reference](API-Reference)** — 엔드포인트 명세, 요청/응답 예시
- **[Multi-Turn Strategy](Multi-Turn-Strategy)** — 슬라이딩 윈도우 + 비동기 요약 전략
- **[Tool Calling](Tool-Calling)** — 웹 검색 tool calling 흐름, 프로파일별 구현
- **[Framework Comparison](Framework-Comparison)** — Koog vs LangChain4j 상세 비교
- **[Configuration](Configuration)** — application.yml, 환경 변수, 시크릿 관리
- **[Testing](Testing)** — 테스트 구조, 실행 명령, 커버리지
- **[Koog Streaming Bug Analysis](Koog-Streaming-Bug-Analysis)** — Koog 0.8.0 스트리밍 tool call 버그 기술 분석

---

## 빠른 시작

```bash
# 1. Ollama 서버 시작 + 모델 pull
ollama serve
ollama pull qwen3:14b

# 2. 서버 실행 (기본 프로파일: langchain4j)
./gradlew bootRun

# 3. SSE 채팅 호출
curl -N -X POST http://localhost:8080/sse \
  -H 'Content-Type: application/json' \
  -d '{"prompt":"안녕하세요"}'
```

자세한 내용은 **[Getting Started](Getting-Started)** 를 참조하세요.
