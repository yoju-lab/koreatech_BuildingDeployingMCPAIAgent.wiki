- [_MCP: AI 모델 통합 프로토콜 표준화](https://www.genspark.ai/agents?id=79228cef-2799-4bf6-9094-221a9255e85b)

## 1. MCP 개요

### 정의
**AI 모델과 외부 시스템을 연결하는 개방형 표준 통신 프로토콜**로, AI 어시스턴트가 데이터를 읽거나 툴을 실행할 수 있도록 인터페이스를 표준화한 프로토콜입니다.

### 발표 배경

```mermaid
graph LR
    A[기존: N×M 문제] --> B[각 모델마다<br/>별도 커넥터 필요]
    B --> C[개발 복잡성 증가]
    C --> D[MCP 도입]
    D --> E[한 번 구현으로<br/>여러 플랫폼 연동]
```

| 항목 | 내용 |
|------|------|
| **발표 시기** | 2024년 11월 |
| **발표 기관** | Anthropic |
| **목적** | N×M 통합 복잡성 해결 → 1×N 표준화 |
| **채택 현황** | OpenAI, Google DeepMind 등 주요 AI 업체 채택 |

## 2. 아키텍처

### 전체 구조

```mermaid
graph TB
    subgraph "MCP Host (AI Application)"
        H[Host Application<br/>VSCode, Claude Desktop, etc.]
        C1[MCP Client 1]
        C2[MCP Client 2]
        C3[MCP Client N]
    end
    
    subgraph "MCP Servers"
        S1[File System<br/>Server]
        S2[GitHub<br/>Server]
        S3[Database<br/>Server]
    end
    
    H --> C1
    H --> C2
    H --> C3
    C1 <-->|JSON-RPC| S1
    C2 <-->|JSON-RPC| S2
    C3 <-->|JSON-RPC| S3
```

### 주요 구성 요소

| 구성 요소 | 역할 | 예시 |
|----------|------|------|
| **MCP Host** | AI 모델을 구동하는 애플리케이션 | VSCode Copilot, Claude Desktop, ChatGPT |
| **MCP Client** | 호스트 내에서 개별 서버와 1:1 통신 담당 | 호스트당 여러 클라이언트 인스턴스 존재 |
| **MCP Server** | 외부 데이터/기능을 제공하는 프로그램 | 파일시스템, GitHub, 날씨 API 서버 |

## 3. 통신 프로토콜

### 기본 메시지 구조 (JSON-RPC 2.0)

```json
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "method_name",
    "params": {
        "key": "value"
    }
}
```

### 통신 흐름

```mermaid
sequenceDiagram
    participant C as MCP Client
    participant S as MCP Server
    
    rect rgb(200, 220, 240)
        Note over C,S: 1. 초기화
        C->>S: initialize (capabilities 교환)
        S-->>C: capabilities 응답
    end
    
    rect rgb(220, 240, 200)
        Note over C,S: 2. 발견 (Discovery)
        C->>S: tools/list
        S-->>C: 툴 목록 반환
        C->>S: resources/list
        S-->>C: 리소스 목록 반환
    end
    
    rect rgb(240, 220, 200)
        Note over C,S: 3. 실행
        C->>S: tools/call
        S-->>C: 실행 결과 반환
        C->>S: resources/read
        S-->>C: 리소스 내용 반환
    end
```

## 4. 주요 기능

### 4.1 Tools (툴)

**목적**: AI가 실행 가능한 함수/기능 제공

#### 툴 목록 조회
```json
// 요청
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "tools/list",
    "params": {}
}

// 응답
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "tools": [
            {
                "name": "get_weather",
                "description": "Get current weather information",
                "inputSchema": {
                    "type": "object",
                    "properties": {
                        "location": {
                            "type": "string",
                            "description": "City name"
                        }
                    },
                    "required": ["location"]
                }
            }
        ]
    }
}
```

#### 툴 실행
```json
// 요청
{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "tools/call",
    "params": {
        "name": "get_weather",
        "arguments": {
            "location": "Seoul"
        }
    }
}

// 응답
{
    "jsonrpc": "2.0",
    "id": 2,
    "result": {
        "content": [
            {
                "type": "text",
                "text": "서울의 현재 날씨: 온도 22°C, 맑음"
            }
        ],
        "isError": false
    }
}
```

### 4.2 Resources (리소스)

**목적**: 읽기 전용 컨텍스트 데이터 제공 (파일, DB 결과 등)

```json
// 리소스 읽기 요청
{
    "jsonrpc": "2.0",
    "id": 3,
    "method": "resources/read",
    "params": {
        "uri": "file:///project/src/main.py"
    }
}

// 응답
{
    "jsonrpc": "2.0",
    "id": 3,
    "result": {
        "contents": [
            {
                "uri": "file:///project/src/main.py",
                "mimeType": "text/x-python",
                "text": "def hello():\n    print('world')\n"
            }
        ]
    }
}
```

### 4.3 Prompts (프롬프트)

**목적**: 미리 정의된 대화 메시지 템플릿 제공

```json
// 프롬프트 호출
{
    "jsonrpc": "2.0",
    "id": 4,
    "method": "prompts/get",
    "params": {
        "name": "code_review",
        "arguments": {
            "code": "print('Hello, world')"
        }
    }
}

// 응답
{
    "jsonrpc": "2.0",
    "id": 4,
    "result": {
        "description": "코드 리뷰 프롬프트",
        "messages": [
            {
                "role": "user",
                "content": {
                    "type": "text",
                    "text": "다음 코드를 분석하고 개선점을 제안해줘:\n\nprint('Hello, world')"
                }
            }
        ]
    }
}
```

## 5. 전송 계층 (Transport)

| 방식 | 용도 | 특징 |
|------|------|------|
| **STDIO** | 로컬 프로세스 간 통신 | 표준 입출력 파이프 사용 |
| **HTTP (+ SSE)** | 원격 서버 연결 | 스트리밍 응답 지원 (SSE) |

## 6. Agent Framework와의 통합

### MCP 도입 전후 비교

```mermaid
graph LR
    subgraph "MCP 이전"
        A1[LangChain] --> B1[자체 툴 정의]
        A2[OpenAI Agent] --> B2[자체 플러그인]
        A3[Custom Framework] --> B3[개별 구현]
    end
    
    subgraph "MCP 이후"
        C1[LangChain MCP Adapter]
        C2[OpenAI Agent SDK]
        C3[Custom Framework]
        D[표준 MCP 서버들]
        C1 --> D
        C2 --> D
        C3 --> D
    end
```

### 주요 장점

| 구분 | 내용 |
|------|------|
| **표준화** | JSON 스키마로 툴 입출력 명시 → 일관된 사용법 |
| **단순화** | MCP 클라이언트만 구현하면 모든 MCP 툴 사용 가능 |
| **모델 독립성** | Claude, GPT, Gemini 등 어떤 LLM과도 연결 가능 |
| **재사용성** | 한 번 만든 MCP 서버를 여러 프레임워크에서 활용 |

### LangChain MCP 통합 예시

```mermaid
graph TB
    A[LangChain Agent] --> B[MCP Adapter]
    B --> C1[MCP 날씨 서버]
    B --> C2[MCP 파일 서버]
    B --> C3[MCP GitHub 서버]
    
    style B fill:#f9f,stroke:#333,stroke-width:2px
```

## 7. 실제 활용 사례

### 사용 시나리오

| 시나리오 | MCP 활용 |
|---------|---------|
| **개인 AI 비서** | 구글 캘린더, 노션 연동으로 일정/메모 기반 답변 |
| **코딩 어시스턴트** | Figma 디자인 → 웹 앱 코드 자동 생성 |
| **기업 챗봇** | 여러 사내 DB 질의로 통합 지식 제공 |
| **IoT 제어** | 날씨 API 호출, 3D 프린터 등 실제 장치 제어 |

### 전체 동작 플로우

```mermaid
sequenceDiagram
    participant U as User
    participant H as Host (AI App)
    participant C as MCP Client
    participant S as MCP Server
    participant E as External System
    
    U->>H: "서울 날씨 알려줘"
    H->>H: AI 모델이 툴 필요 판단
    H->>C: tools/list 요청
    C->>S: tools/list
    S-->>C: 사용 가능한 툴 목록
    C-->>H: 툴 목록 전달
    H->>H: get_weather 툴 선택
    H->>C: tools/call (get_weather, Seoul)
    C->>S: tools/call 요청
    S->>E: 날씨 API 호출
    E-->>S: 날씨 데이터
    S-->>C: 날씨 결과 반환
    C-->>H: 결과 전달
    H->>H: AI가 자연어로 가공
    H-->>U: "서울은 현재 22°C로 맑습니다"
```

## 8. MCP의 주요 특징

### 기술적 특징

```mermaid
mindmap
  root((MCP))
    표준화
      JSON-RPC 2.0
      JSON Schema
      OpenAPI 유사 구조
    확장성
      플러그인 방식
      새 서버 추가 용이
      LSP와 유사한 철학
    호환성
      다양한 LLM 지원
      여러 플랫폼 연동
      언어 독립적
    보안
      Capability 협상
      권한 제어
      샌드박스 실행
```

### MCP vs 기존 방식

| 비교 항목 | 기존 방식 | MCP 방식 |
|----------|----------|----------|
| **통합 복잡도** | N×M (모델×툴) | 1×N (표준×툴) |
| **재사용성** | 낮음 (플랫폼 종속) | 높음 (표준 준수) |
| **유지보수** | 개별 관리 필요 | 중앙 집중 관리 |
| **학습 곡선** | 플랫폼마다 상이 | 한 번 학습으로 충분 |
| **생태계** | 파편화 | 통합 생태계 형성 |

## 9. 핵심 개념 요약

### 3가지 핵심 구성 요소

```mermaid
graph TB
    subgraph "MCP 생태계"
        T[Tools<br/>실행 가능한 함수]
        R[Resources<br/>읽기 전용 데이터]
        P[Prompts<br/>메시지 템플릿]
    end
    
    T -->|tools/call| A[AI 기능 확장]
    R -->|resources/read| B[컨텍스트 제공]
    P -->|prompts/get| C[워크플로 자동화]
    
    style T fill:#fbb,stroke:#333
    style R fill:#bfb,stroke:#333
    style P fill:#bbf,stroke:#333
```

### JSON-RPC 메시지 타입

| 메시지 타입 | 목적 | 주요 메소드 |
|------------|------|-----------|
| **초기화** | 연결 수립 및 capability 교환 | `initialize` |
| **목록 조회** | 사용 가능한 기능 발견 | `tools/list`, `resources/list`, `prompts/list` |
| **실행/읽기** | 실제 작업 수행 | `tools/call`, `resources/read`, `prompts/get` |
| **알림** | 상태 변경 통지 | `notifications/...` |

## 10. 개발 시 고려사항

### 서버 개발 체크리스트

- [ ] **Capabilities 정의**: 제공할 기능(tools/resources/prompts) 명시
- [ ] **JSON Schema 작성**: 모든 입출력을 명확히 정의
- [ ] **에러 처리**: `isError` 플래그와 명확한 에러 메시지
- [ ] **문서화**: description 필드를 상세히 작성
- [ ] **보안**: 민감한 작업에 대한 권한 검증
- [ ] **테스트**: MCP Inspector 등으로 프로토콜 준수 확인

### 클라이언트 개발 체크리스트

- [ ] **초기화 구현**: capability 협상 로직
- [ ] **툴 목록 캐싱**: 반복 조회 최소화
- [ ] **에러 핸들링**: 서버 응답 오류 대응
- [ ] **타임아웃 설정**: 장시간 실행 작업 처리
- [ ] **스트리밍 지원**: SSE 등 실시간 응답 처리
- [ ] **UI 통합**: 사용자에게 툴 선택/확인 인터페이스 제공

## 11. 주요 참고 자료

| 리소스 | URL | 설명 |
|--------|-----|------|
| **공식 문서** | https://modelcontextprotocol.io/ | MCP 공식 사이트 |
| **시작 가이드** | https://modelcontextprotocol.io/docs/getting-started/intro | 초보자 가이드 |
| **Smithery** | https://smithery.ai/ | MCP 서버 저장소 |
| **Context7** | https://context7.com/ | 추가 리소스 |

## 12. 결론

### MCP의 의의

MCP는 AI 생태계에서 **USB-C와 같은 역할**을 수행합니다. 다양한 AI 모델과 외부 시스템을 하나의 표준으로 연결함으로써:

- **개발자**: 통합 작업 단순화, 재사용 가능한 컴포넌트 작성
- **AI 애플리케이션**: 풍부한 기능 생태계 활용
- **사용자**: 더 강력하고 유용한 AI 경험

### 향후 전망

```mermaid
graph LR
    A[현재: MCP 표준 확립] --> B[단기: 주요 플랫폼 채택]
    B --> C[중기: 생태계 확장]
    C --> D[장기: AI 에이전트<br/>기본 인프라]
    
    style D fill:#f96,stroke:#333,stroke-width:3px
```
