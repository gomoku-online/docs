# System Architecture

이 디렉터리에는 **gomoku-online** 시스템의 고수준(High-Level) 아키텍처를 설명하는 문서들이 포함되어 있습니다.

> **문서 목표**
> 시스템을 구성하는 주요 컴포넌트, 그들의 역할과 책임, 그리고 상호작용 방식을 명확히 정의합니다.
> 모든 개발자는 이 문서들을 통해 우리 시스템의 전체적인 청사진을 이해할 수 있습니다.

## 1. Architectural Principles

우리 시스템은 다음과 같은 핵심 원칙을 기반으로 설계되었습니다.

### 마이크로서비스 아키텍처 (MSA)
각 기능은 독립적으로 개발, 배포, 확장될 수 있는 작은 서비스로 분리됩니다. 이는 팀의 자율성을 높이고 기술 스택의 유연성을 확보합니다.

### API 우선 설계 (API First Design)
서비스 간의 통신은 구현에 앞서 API 명세를 먼저 정의하고 합의하는 것을 원칙으로 합니다. API 계약(`.proto` 파일)은 **별도의 Git 저장소**에서 중앙 집중적으로 관리됩니다.

> **기술적 구현**
> - **외부 통신**: OpenAPI(Swagger) 명세를 통해 HTTP API를 정의합니다.
> - **내부 동기 통신**: **gRPC**와 Protocol Buffers(`.proto`)를 사용하여 이 원칙을 기술적으로 강제합니다.

### 포트와 어댑터 (Ports and Adapters / Hexagonal Architecture)
핵심 비즈니스 로직은 외부 기술(프로토콜, 데이터베이스 등)로부터 완벽히 분리됩니다. 각 서비스는 **오직 gRPC 포트**만 노출하며, **API 게이트웨이**가 외부 HTTP 요청을 gRPC로 변환하는 **어댑터** 역할을 수행합니다.

### 중앙 집중 인증, 분산 책임
- **인증(Authentication)**: `Auth Service`와 `Keycloak`을 통해 중앙에서 처리합니다.
- **인가(Authorization)**: 각 서비스가 자신의 리소스에 대한 접근 제어 책임을 가집니다.

### 이벤트 기반 비동기 통신 및 데이터 일관성
서비스 간의 강한 결합을 피하고 회복탄력성(Resilience)을 높이기 위해 **NATS JetStream**을 통한 이벤트 기반 통신을 사용합니다. 데이터베이스 변경과 이벤트 발행의 원자성을 보장하기 위해 **트랜잭셔널 아웃박스 패턴**을 채택합니다.

---

## 2. High-Level System Diagram

아래는 우리 시스템을 구성하는 핵심 컴포넌트와 그들 간의 통신 방식을 나타내는 다이어그램입니다.

```mermaid
graph TD
    subgraph "External Zone"
        Client[Client (SSR Web, Native App)]
    end

    subgraph "External Dependencies"
        Keycloak[Keycloak (IdP)]
    end

    subgraph "Internal System Zone"
        APIGateway[API Gateway]
        AuthService[Auth Service]
        UserService[User Service]
        GameService[Game Service]
        WebsocketService[Websocket Service]
        BatchService[Batch Service]
        Relay["Event Relay (Embedded or Central)"]
        NATS[NATS JetStream]

        subgraph "Data Stores"
            Redis[Redis]
            DBs["Databases (User DB, Game DB, etc.)"]
        end
    end

    Client -- "HTTP/REST" --> APIGateway
    Client -- "WebSocket" --> WebsocketService
    Client -- "Social Login Redirect" --> Keycloak

    APIGateway -- "HTTP/REST (Forwarding)" --> AuthService
    APIGateway -- "HTTP/REST (Forwarding)" --> UserService
    APIGateway -- "HTTP/REST (Forwarding)" --> GameService
    APIGateway -- "WebSocket (Forwarding)" --> WebsocketService

    AuthService -- "Auth Delegation" --> Keycloak
    AuthService -- "Session Management" --> Redis
    AuthService -- "gRPC" --> UserService

    WebsocketService -- "gRPC" --> GameService
    WebsocketService -- "NATS (Event Publishing/Subscribing)" --> NATS

    GameService -- "Event Publishing (to Outbox)" --> DBs
    GameService -- "NATS (Event Subscribing)" --> NATS
    
    UserService -- "Event Publishing (to Outbox)" --> DBs
    UserService -- "NATS (Event Subscribing)" --> NATS

    Relay -- "DB Polling / CDC" --> DBs
    Relay -- "Event Forwarding" --> NATS
    
    BatchService -- "Periodic Cleanup" --> DBs
```

---

## 3. Communication Patterns

우리 시스템은 각 통신 시나리오의 요구사항에 맞춰 최적의 기술을 사용하는 **"Right Tool for the Right Job"** 접근 방식을 따릅니다.

| 통신 유형 | 기술 | 선택 이유 (Rationale) |
|:---|:---|:---|
| **외부 → 내부 (Public API)** | **HTTP/REST, WebSocket** | **보편성 및 접근성:** 웹 브라우저, 모바일 등 모든 클라이언트가 이해하는 표준 기술입니다. WebSocket은 실시간 양방향 통신을 위해 사용됩니다. |
| **API Gateway → 내부 서비스** | **HTTP/REST, WebSocket (Forwarding)** | **단순한 프록시:** API 게이트웨이는 프로토콜 변환 없이 요청을 그대로 포워딩합니다. 이를 통해 게이트웨이의 복잡성을 최소화하고, 각 내부 서비스가 외부와 직접 통신하는 것처럼 독립성을 가집니다. |
| **내부 서비스 ↔ 내부 서비스 (동기)** | **gRPC** | **성능 및 계약 강제:** HTTP/2 기반의 빠른 속도와 Protocol Buffers를 통한 강력한 타입 안정성을 제공합니다. 중앙 `.proto` 저장소는 서비스 간의 명확한 계약을 강제합니다. |
| **내부 → 내부 (비동기)** | **NATS JetStream** | **결합도 및 회복탄력성:** 이벤트를 발행하는 서비스와 구독하는 서비스를 완벽하게 분리(Decoupling)합니다. 일부 서비스 장애가 전체 시스템에 영향을 주지 않습니다. |

---

## 4. Core Components

### API Gateway
- 시스템의 **단일 진입점(Single Point of Entry)**입니다.
- **리버스 프록시(Reverse Proxy)** 로서, 외부의 HTTP 및 WebSocket 요청을 적절한 내부 서비스로 **그대로 전달(Forwarding)** 하는 역할을 수행합니다.
- 인증(JWT 검증), 로깅, Rate Limiting 등 공통 횡단 관심사를 처리합니다.

### Websocket Service
- 모든 WebSocket 연결을 관리하는 **상태 저장(Stateful) 게이트웨이**입니다.
- **인바운드 요청(클라이언트→서버):** 수신한 메시지를 파싱하여 적절한 내부 서비스로 **gRPC 요청을 포워딩**합니다.
- **아웃바운드 이벤트(서버→클라이언트):** **NATS**를 구독하여, 특정 사용자에게 전달될 이벤트를 수신하고 WebSocket으로 푸시합니다.

### Auth, User, Game Service (비즈니스 서비스)
- 각각의 도메인에 대한 순수한 비즈니스 로직을 담당합니다.
- **다중 인터페이스(Multi-adapter):**
    - **HTTP/REST:** API 게이트웨이를 통해 외부 클라이언트에게 노출되는 인터페이스.
    - **gRPC:** 다른 내부 서비스와의 동기 통신을 위한 인터페이스.
- 이벤트 발행 시, NATS에 직접 발행하는 대신 **자신의 DB 내 `outbox` 테이블에 이벤트를 기록**합니다.

### Async Workers (Relay & Batch)
- **Event Relay:** 모든 서비스의 `outbox` 테이블을 감시하여, 저장된 이벤트를 NATS로 안정적으로 전달하는 책임을 가집니다.
- **Batch Service:** 전송이 완료되고 보관 기간이 지난 `outbox` 이벤트를 주기적으로 삭제하여 데이터베이스를 정리합니다.
- *이 워커들은 각 서비스에 내장되거나(Embedded) 중앙 서비스(Central)로 분리될 수 있습니다.*

---

## 5. Detailed Documents

더 상세한 아키텍처 정보는 아래 문서들을 참고해 주세요. 이 문서들은 본 개요에서 제시된 원칙과 패턴이 실제로 어떻게 구현되는지 구체적인 흐름을 통해 설명합니다.

- **[./system-overview.md](./system-overview.md)**
    - 각 마이크로서비스의 역할, 책임, 사용하는 기술 스택 등 시스템 전반에 대한 더 상세한 개요.

- **[./auth-flow.md](./auth-flow.md) ← 필독**
    - 본 시스템의 인증, 재인증(토큰 갱신), 로그아웃, 세션 관리 등 인증/권한 부여와 관련된 모든 흐름.

- **[./websocket-flow.md](./websocket-flow.md) ← 필독**
    - WebSocket 연결 수립, 인바운드 메시지 라우팅, NATS를 통한 아웃바운드 이벤트 전파 등 실시간 통신의 상세 흐름.

- **[./outbox-pattern.md](./outbox-pattern.md)**
    - 트랜잭셔널 아웃박스 패턴을 통해 데이터베이스 변경과 이벤트 발행의 원자성을 보장하는 방법에 대한 기술적 설명.

- **[./database-schema.md](./database-schema.md)**
    - 주요 서비스가 사용하는 데이터베이스의 핵심 스키마와 테이블 간의 관계.