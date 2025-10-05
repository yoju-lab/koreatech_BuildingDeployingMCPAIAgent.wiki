## MCP 개요

**Model Context Protocol (MCP)**는 AI 모델이 외부 도구, 데이터, 서비스와 표준화된 방식으로 상호작용할 수 있게 하는 프로토콜입니다.

### MCP 아키텍처

```mermaid
graph LR
    A[사용자] --> B[호스트/클라이언트<br/>VSCode, Claude 등]
    B --> C[MCP 서버 1<br/>파일시스템]
    B --> D[MCP 서버 2<br/>GitHub]
    B --> E[MCP 서버 3<br/>Database]
    C --> F[AI 모델]
    D --> F
    E --> F
    F --> B
    B --> A
```

---

## VSCode에서의 MCP 활용

### MCP 서버 설정 방법

VSCode에서 MCP 서버를 추가하는 방법:

1. **커맨드 팔레트**: `MCP: Browse Servers`
2. **설정 파일**: `.vscode/mcp.json` 작성

#### mcp.json 예시

```json
{
  "servers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp",
      "authorization": "bearer ${env:GITHUB_TOKEN}"
    }
  }
}
```

### 실전 시나리오

| 시나리오 | MCP 서버 | 사용 툴/리소스 | 결과 |
|---------|---------|---------------|------|
| README 요약 | 파일시스템 | `resources/list`, `resources/read` | README 내용 가져와 요약 생성 |
| 저장소 생성 | GitHub | `create_repo`, `push_code` | 새 리포지토리 생성 및 코드 푸시 |
| 버그 이슈 등록 | Sentry + GitHub | `resources/read`, `create_issue` | 에러 로그 분석 후 이슈 자동 생성 |

### 작업 흐름 다이어그램

```mermaid
sequenceDiagram
    participant U as 사용자
    participant V as VSCode
    participant M as MCP 서버
    participant A as AI 모델

    U->>V: "README 요약해줘"
    V->>M: resources/list 요청
    M->>V: README 파일 정보 반환
    V->>M: resources/read 요청
    M->>V: README 내용 반환
    V->>A: 컨텍스트 + 요청 전달
    A->>V: 요약 생성
    V->>U: "README 요약: ..."
```

---

## MCP 핵심 구성요소

### 3대 구성요소 비교

| 구성요소 | 역할 | 특징 | 사용 시점 |
|---------|------|------|----------|
| **Tools** | AI의 행동 범위 확장 | 능동적 실행 (API 호출, 계산 등) | 정확성이 필요하거나 모델이 할 수 없는 작업 |
| **Resources** | AI의 지식 범위 확장 | 수동적 컨텍스트 제공 (문서, 데이터) | 배경지식 주입, 참조 자료 제공 |
| **Prompts** | 상호작용 패턴 최적화 | 재사용 가능한 템플릿 | 반복되는 복잡한 질의 간소화 |

### 1. Tools (툴)

**목적**: AI가 직접 수행할 수 없는 작업을 외부 시스템을 통해 실행

#### 작동 방식

```mermaid
graph TD
    A[사용자 질문] --> B{AI 판단}
    B -->|툴 필요| C[tools/call 요청]
    B -->|툴 불필요| D[직접 답변]
    C --> E[MCP 서버 실행]
    E --> F[결과 반환]
    F --> G[AI 답변 생성]
```

#### 계산기 툴 예시

```json
{
  "name": "add_numbers",
  "title": "Add Two Numbers",
  "description": "두 개의 숫자를 더하여 합계를 반환합니다",
  "inputSchema": {
    "type": "object",
    "properties": {
      "a": { "type": "number", "description": "첫 번째 숫자" },
      "b": { "type": "number", "description": "두 번째 숫자" }
    },
    "required": ["a", "b"]
  },
  "outputSchema": {
    "type": "number",
    "description": "a와 b를 더한 결과"
  }
}
```

**대화 예시**:
```
사용자: "3과 5를 더하면 얼마인가요?"
AI 내부: add_numbers 툴 사용 판단
→ tools/call(name: "add_numbers", arguments: {a:3, b:5})
서버 응답: 8
AI 답변: "3과 5를 더하면 8입니다."
```

### 2. Resources (리소스)

**목적**: AI에게 참조 가능한 컨텍스트(문서, 데이터) 제공

#### 작동 방식

```mermaid
sequenceDiagram
    participant U as 사용자
    participant A as AI
    participant M as MCP 서버

    U->>A: "회사 휴가 정책 알려줘"
    A->>M: resources/list
    M->>A: 리소스 목록 (휴가 정책 포함)
    A->>M: resources/read (vacation_policy URI)
    M->>A: 문서 내용 반환
    A->>U: 문서 기반 답변 생성
```

#### 사용 시나리오

| 상황 | 리소스 활용 | 결과 |
|------|------------|------|
| 사내 정책 질의 | HR 정책 문서 읽기 | 정확한 규정 기반 답변 |
| 프로젝트 이해 | README, 설계 문서 참조 | 프로젝트 맥락 파악 |
| 코드 분석 | 소스 파일 탐색 | 코드 구조 이해 및 수정 제안 |

### 3. Prompts (프롬프트)

**목적**: 자주 사용되는 복잡한 질의를 템플릿화하여 생산성 향상

#### 프롬프트 템플릿 구조

```mermaid
graph LR
    A[사용자 입력<br/>간단한 파라미터] --> B[프롬프트 템플릿]
    B --> C[완성된 메시지<br/>복잡한 지시사항]
    C --> D[AI 모델]
    D --> E[일관된 형식의<br/>응답]
```

#### 코드 리뷰 프롬프트 예시

```json
{
  "name": "code_review",
  "title": "Request Code Review",
  "description": "선택한 코드에 대한 품질 분석과 개선 사항 제안을 요청합니다.",
  "arguments": [
    { 
      "name": "code", 
      "description": "리뷰할 코드 (텍스트)", 
      "required": true 
    }
  ]
}
```

**사용 흐름**:
1. VSCode에서 코드 드래그
2. "Request Code Review" 프롬프트 선택
3. 서버가 템플릿에 코드 삽입: `"다음 코드를 리뷰해줘:\n\n{{code}}"`
4. AI가 일관된 형식으로 리뷰 수행

---

## 실전 JSON 설계

### 예제 1: 영화 검색 툴

**요구사항**:
- 영화 제목 입력 → 개요와 개봉연도 반환
- 외부 영화 API 호출

```json
{
  "name": "movie_search",
  "title": "Movie Info Search",
  "description": "입력한 영화의 개요와 개봉연도를 제공합니다.",
  "inputSchema": {
    "type": "object",
    "properties": {
      "title": { "type": "string", "description": "영화 제목" }
    },
    "required": ["title"]
  },
  "outputSchema": {
    "type": "object",
    "properties": {
      "title": { "type": "string", "description": "영화 제목" },
      "year":  { "type": "integer", "description": "개봉 연도" },
      "plot":  { "type": "string", "description": "줄거리" }
    }
  }
}
```

### 예제 2: 헬스 코칭 프롬프트

**요구사항**:
- 일일 운동/식단 데이터 입력 → 건강 요약 요청 자동 생성

```json
{
  "name": "daily_report",
  "title": "오늘 요약 리포트",
  "description": "오늘의 운동/식단 기록을 요약 분석 요청",
  "arguments": [
    { 
      "name": "calories", 
      "description": "오늘 섭취한 칼로리(kcal)", 
      "required": true 
    },
    { 
      "name": "exercise_minutes", 
      "description": "오늘 운동 시간(분)", 
      "required": true 
    }
  ]
}
```

**생성되는 메시지 예시** (calories=2000, exercise_minutes=30):

```json
{
  "messages": [
    {
      "role": "user",
      "content": { 
        "type": "text", 
        "text": "오늘 나는 칼로리 2000kcal를 섭취했고, 운동을 30분 했어. 이 정보를 바탕으로 내 건강 상태를 요약해줘."
      }
    }
  ]
}
```

---

## 설계 원칙 및 베스트 프랙티스

### JSON 스키마 설계 원칙

| 원칙 | 설명 | 예시 |
|------|------|------|
| **자기문서화** | 각 속성에 명확한 description 포함 | `"description": "첫 번째 숫자"` |
| **명확한 타입** | 정확한 데이터 타입 지정 | `"type": "integer"` vs `"type": "number"` |
| **필수 필드 명시** | required 배열로 필수 파라미터 표시 | `"required": ["title"]` |
| **일관된 네이밍** | snake_case 또는 camelCase 일관 사용 | `add_numbers` 또는 `addNumbers` |

### 보안 고려사항

```mermaid
graph TD
    A[MCP 서버 추가] --> B{신뢰 확인}
    B -->|신뢰함| C[서버 활성화]
    B -->|불신| D[연결 거부]
    C --> E{실행 전 승인}
    E -->|승인| F[툴 실행]
    E -->|거부| G[작업 취소]
```

**주의사항**:
- MCP 서버는 강력한 권한 보유 (파일 접근, 코드 실행 등)
- 신뢰할 수 있는 서버만 추가
- VSCode는 툴 실행 전 사용자 승인 요구 가능

---

## 요약

### MCP의 가치

| 측면 | 효과 |
|------|------|
| **확장성** | 새로운 MCP 서버 추가만으로 AI 기능 확장 |
| **표준화** | 통일된 프로토콜로 다양한 서비스 통합 |
| **생산성** | 자동화된 워크플로우로 개발 시간 단축 |
| **유연성** | Tools, Resources, Prompts 조합으로 다양한 사용 사례 구현 |

### 핵심 기억사항

1. **Tools**: AI의 **행동** 확장 (계산, API 호출)
2. **Resources**: AI의 **지식** 확장 (문서, 데이터)
3. **Prompts**: **상호작용** 최적화 (템플릿)
4. **VSCode**: MCP를 실전에 적용한 대표 사례
5. **JSON 스키마**: 자기문서화되고 명확한 정의 필수