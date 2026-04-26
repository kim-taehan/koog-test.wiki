# Getting Started

## 사전 조건

| 항목 | 설명 |
|------|------|
| **JDK** | 불필요 — Foojay 리졸버가 JDK 21을 자동으로 프로비저닝 |
| **Ollama** | 로컬에 설치 후 `ollama serve` 실행 필요 |
| **Tavily API Key** | 웹 검색 tool calling을 사용할 경우에만 필요 |

### Ollama 설치 및 모델 준비

```bash
# Ollama 설치 (macOS)
brew install ollama

# 서버 시작
ollama serve

# 기본 모델 pull (application.yml의 기본값)
ollama pull qwen3:14b
```

다른 모델을 사용할 경우 `application.yml`의 `ollama.model`을 변경하세요.

---

## 설치 및 실행

### 1. 저장소 클론

```bash
git clone https://github.com/{your-username}/koog-test.git
cd koog-test
```

### 2. (선택) Tavily API 키 설정

웹 검색 기능을 사용하려면 [Tavily](https://tavily.com)에서 API 키를 발급받고 `.env.properties` 파일을 생성합니다.

```properties
# .env.properties (프로젝트 루트, .gitignore에 포함됨)
TAVILY_API_KEY=tvly-xxxxxxxxxxxxxxxxxxxxx
```

### 3. 서버 실행

```bash
# 기본 프로파일(langchain4j)로 실행
./gradlew bootRun

# Koog 프로파일로 실행
./gradlew bootRun --args='--spring.profiles.active=koog'

# 포트 변경
./gradlew bootRun --args='--server.port=9090'
```

서버가 시작되면 `http://localhost:8080` 에서 접근 가능합니다.

---

## Smoke Test

### 기본 인사 확인

```bash
curl http://localhost:8080/
```

### 헬스 체크

```bash
curl http://localhost:8080/health
```

### SSE 채팅 (스트리밍)

```bash
# 새 대화 시작
curl -N -X POST http://localhost:8080/sse \
  -H 'Content-Type: application/json' \
  -d '{"prompt":"안녕하세요. 제 이름은 홍길동입니다."}'
```

응답 예시:
```
event: session
data: f47ac10b-58cc-4372-a567-0e02b2c3d479

data: 안
data: 녕
data: 하세요
data: ,
data:  홍길동님
data: !
```

### 멀티턴 대화 (세션 재사용)

```bash
# 첫 번째 응답에서 sessionId를 저장하고 재사용
SESSION_ID="f47ac10b-58cc-4372-a567-0e02b2c3d479"

curl -N -X POST http://localhost:8080/sse \
  -H 'Content-Type: application/json' \
  -d "{\"prompt\":\"내 이름이 뭐라고 했지?\", \"sessionId\":\"$SESSION_ID\"}"
```

### 웹 검색 Tool Calling

```bash
# Tavily API 키가 설정되어 있어야 함
curl -N -X POST http://localhost:8080/sse \
  -H 'Content-Type: application/json' \
  -d '{"prompt":"2025년 한국 최신 뉴스 검색해서 알려줘"}'
```

tool calling 발생 시 응답:
```
event: session
data: <sessionId>

data: [tool: web_search 호출 중...]
data: [tool: web_search 완료]
data: 2025년
data:  한국의
data:  최신
data:  뉴스는
...
```

### Swagger UI

브라우저에서 `http://localhost:8080/swagger-ui.html` 접속

---

## 빌드 및 테스트

```bash
# 전체 빌드 (컴파일 + 테스트 + 패키징)
./gradlew build

# 테스트만 실행
./gradlew test

# 클린 빌드
./gradlew clean build
```

테스트 리포트: `build/reports/tests/test/index.html`

---

## 환경 변수로 설정 오버라이드

| 환경 변수 | 설명 | 기본값 |
|-----------|------|--------|
| `OLLAMA_BASE_URL` | Ollama 서버 주소 | `http://localhost:11434` |
| `OLLAMA_MODEL` | 사용할 모델명 | `qwen3:14b` |
| `TAVILY_API_KEY` | Tavily Search API 키 | (없음) |

```bash
OLLAMA_BASE_URL=http://remote-ollama:11434 OLLAMA_MODEL=llama3.1:8b ./gradlew bootRun
```

또는 VM 옵션으로:
```bash
./gradlew bootRun -Dollama.base-url=http://remote-ollama:11434 -Dollama.model=llama3.1:8b
```

---

## 주의 사항

- Ollama가 실행 중이지 않으면 `/sse` 호출 시 **부팅 시점이 아닌 요청 시점**에 연결 오류가 발생합니다.
- `./gradlew`를 사용하세요 (시스템 gradle 사용 금지).
- JDK는 별도 설치가 필요 없습니다 — Gradle이 자동으로 JDK 21을 다운로드합니다.
