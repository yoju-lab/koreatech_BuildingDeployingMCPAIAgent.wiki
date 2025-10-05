- [MCP와 LangGraph로 구현하는 AI 에이전트 아키텍처](https://egauyyet.gensparkspace.com/)

### MCP (Model Context Protocol)란?
AI 모델이 외부 도구/서비스를 **표준화된 인터페이스**로 사용할 수 있게 하는 프로토콜

### LangGraph란?
에이전트의 워크플로를 **그래프 구조**로 구성하여 상태 관리와 제어 흐름을 체계화하는 프레임워크

---

## 2. 아키텍처

```mermaid
graph TB
    A[사용자/VS Code Copilt] --> B[LangGraph 에이전트]
    B --> C[MCP Client]
    C --> D[MCP Server 1: Math]
    C --> E[MCP Server 2: Weather]
    C --> F[MCP Server 3: Flight Search]
    D --> G[외부 API/서비스]
    E --> G
    F --> G
```

---

## 3. 프로젝트 구조

| 구성 요소 | 역할 | 통신 방식 |
|---------|------|----------|
| `servers/math_server.py` | 수식 계산 MCP 서버 | STDIO |
| `servers/weather_server.py` | 날씨 정보 MCP 서버 | HTTP (8000) |
| `servers/amadeus_server.py` | 항공권 검색 MCP 서버 | HTTP (8010) |
| `agents/react_agent_demo.py` | ReAct 패턴 에이전트 | - |
| `agents/flight_search_agent.py` | 멀티 에이전트 (항공권) | - |
| `.vscode/mcp.json` | VS Code MCP 설정 | - |
| `.env` | API 키 환경변수 | - |

---

## 4. MCP 서버 구현 패턴

### 4.1 기본 구조

```python
from fastmcp import FastMCP

mcp = FastMCP("서버이름")

@mcp.tool
def 도구함수(param: str) -> dict:
    """도구 설명"""
    try:
        # 비즈니스 로직
        return {"result": "성공"}
    except Exception as e:
        return {"error": str(e)}

if __name__ == "__main__":
    # STDIO 방식
    mcp.run()
    
    # HTTP 방식
    # mcp.run(transport="http", host="127.0.0.1", port=8000, path="/mcp")
```

### 4.2 주요 MCP 서버 비교

| 서버 | 핵심 기능 | 특징 |
|-----|---------|------|
| **Math** | AST 기반 안전한 수식 평가 | eval() 위험 회피, 허용 연산자만 사용 |
| **Weather** | OpenWeatherMap API 연동 | 비동기 HTTP 요청, 현재/예보 데이터 제공 |
| **Amadeus** | 항공권 검색 API 연동 | 스트리밍 응답, 재시도 로직, 샘플 데이터 폴백 |

---

## 5. LangGraph 에이전트 패턴

### 5.1 ReAct 에이전트 흐름

```mermaid
graph LR
    A[질문 입력] --> B[Thought: 사고]
    B --> C{도구 필요?}
    C -->|Yes| D[Action: 도구 호출]
    D --> E[Observation: 결과 관찰]
    E --> B
    C -->|No| F[Answer: 최종 답변]
```

### 5.2 멀티 에이전트 (항공권 검색) 흐름

```mermaid
graph LR
    A[사용자 입력] --> B[Planner]
    B --> C[Shopper]
    C --> D[Presenter]
    D --> E[결과 출력]
    
    B -.파라미터 정규화.-> B1[search_params]
    C -.MCP 툴 호출.-> C1[offers]
    D -.최저가 정렬.-> D1[result_table]
```

### 5.3 StateGraph 구성

```python
from langgraph.graph import StateGraph, START

graph = StateGraph(dict)

# 노드 추가
graph.add_node("planner", planner_fn)
graph.add_node("shopper", shopper_fn)
graph.add_node("presenter", presenter_fn)

# 엣지 연결
graph.add_edge(START, "planner")
graph.add_edge("planner", "shopper")
graph.add_edge("shopper", "presenter")

# 컴파일 및 실행
workflow = graph.compile()
result = await workflow.ainvoke({"user_input": data})
```

---

## 6. 환경 설정

### 6.1 필수 패키지

```bash
# Miniconda 환경 생성
conda create -n mcp_dev python=3.12
conda activate mcp_dev

# 패키지 설치
pip install fastmcp langgraph langchain-openai langchain-mcp-adapters
pip install python-dotenv httpx amadeus
```

### 6.2 환경 변수 (.env)

```env
OPENAI_API_KEY=your_openai_key
OPENWEATHER_API_KEY=your_weather_key
AMADEUS_CLIENT_ID=your_amadeus_id
AMADEUS_CLIENT_SECRET=your_amadeus_secret
FLIGHT_AGENT_USE_SAMPLE=0  # 1로 설정 시 샘플 데이터 사용
```

### 6.3 VS Code 설정 (.vscode/mcp.json)

```json
{
  "servers": {
    "math": {
      "type": "stdio",
      "command": "python",
      "args": ["servers/math_server.py"]
    },
    "weather": {
      "type": "http",
      "url": "http://127.0.0.1:8000/mcp"
    },
    "flight_search": {
      "type": "http",
      "url": "http://127.0.0.1:8010/mcp"
    }
  }
}
```

---

## 7. 실행 방법

### 7.1 서버 실행

```bash
# 터미널 1: Weather 서버
python servers/weather_server.py

# 터미널 2: Amadeus 서버
python servers/amadeus_server.py

# Math 서버는 VS Code가 자동 실행 (STDIO)
```

### 7.2 에이전트 실행

```bash
# ReAct 에이전트
python agents/react_agent_demo.py

# 항공권 검색 에이전트
python agents/flight_search_agent.py
```

---

## 8. 핵심 설계 원칙

### 8.1 MCP 서버
- ✅ **순수 함수**: 상태 없는 입력→출력 구조
- ✅ **일관된 응답**: 항상 `{"result": ...}` 또는 `{"error": ...}` 반환
- ✅ **안전성**: 외부 입력 검증 및 예외 처리
- ✅ **재사용성**: 독립적인 서비스로 동작

### 8.2 LangGraph 에이전트
- ✅ **모듈화**: 노드별 역할 분리 (Planner/Shopper/Presenter)
- ✅ **상태 관리**: TypedDict로 명확한 데이터 흐름
- ✅ **오류 처리**: 각 단계별 폴백 메커니즘
- ✅ **확장성**: 새 노드 추가 용이

---

## 9. 주요 기능 비교

| 항목 | ReAct 에이전트 | 멀티 에이전트 |
|-----|--------------|-------------|
| **구조** | 반복 루프 (사고→행동→관찰) | 순차 파이프라인 (3단계) |
| **도구** | Math, Weather | Flight Search (Amadeus) |
| **상태** | 대화 히스토리 | TypedDict 상태 객체 |
| **용도** | 범용 질의응답 | 특정 도메인 작업 |
| **출력** | 자연어 답변 | 구조화된 표 |

---

## 10. 실전 팁

### 10.1 디버깅
- 각 노드에 `print_phase()` 로그 삽입
- 상태 객체를 단계별로 출력
- MCP 서버 독립 테스트: `curl` 또는 브라우저로 HTTP 엔드포인트 확인

### 10.2 성능 최적화
- 비동기 처리 활용 (`async/await`)
- 스트리밍 응답 재시도 로직 구현
- 캐싱 전략 고려 (반복 API 호출 방지)

### 10.3 확장 시나리오
- 새 MCP 서버 추가: 호텔 검색, 환율 조회 등
- 병렬 노드: LangGraph의 조건 분기 활용
- 에이전트 체인: 여러 에이전트 순차 실행

---

## 11. 문제 해결

| 증상 | 원인 | 해결 |
|-----|------|-----|
| 툴을 찾을 수 없음 | MCP 서버 미실행 | 서버 기동 확인 |
| API 401/403 에러 | 환경변수 누락 | `.env` 파일 검증 |
| 스트리밍 타임아웃 | 네트워크 지연 | 재시도 횟수 증가 |
| LangGraph 오류 | 버전 불일치 | `pip list` 확인 후 재설치 |

---

## 12. 결론

**MCP + LangGraph 조합의 장점:**
- 🔧 도구와 로직의 완전한 분리
- 🔄 재사용 가능한 컴포넌트
- 📈 단계별 확장 용이
- 🤖 AI 에이전트와 자연스러운 통합
