# Authentication and Authorization Flow

본 문서는 **gomoku-online** 시스템의 인증(Authentication) 및 인가(Authorization)와 관련된 모든 흐름을 상세하게 설명합니다. 이 문서는 [architecture/README.md](./README.md)에 정의된 고수준 아키텍처를 기반으로 합니다.

## 1. 개요 및 핵심 개념

우리 시스템은 외부 인증을 **Keycloak**에 위임하고, 내부 세션 관리 및 토큰 발급은 **`Auth Service`** 가 전담하는 하이브리드 방식을 채택합니다. 이를 통해 보안성과 유연성을 모두 확보합니다.

### 1.1. 토큰의 종류와 역할

| 토큰 종류 | 약어 | 발급 주체 | 수명 | 저장 위치 (클라이언트) | 주요 역할 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **내부 Access Token** | IAT | `Auth Service` | **15분** (짧음) | **JS 메모리** (권장) 또는 `localStorage` | 모든 API 요청 시 `Authorization: Bearer` 헤더에 포함되어 인가를 증명. |
| **내부 Refresh Token** | IRT | `Auth Service` | **7일** (김) | **`HttpOnly` 쿠키** (웹) 또는 `Secure Storage` (앱) | 만료된 IAT를 재발급받기 위한 용도. 사용자의 로그인 세션을 유지. |
| **Keycloak Tokens** | KAT/KRT | `Keycloak` | 다양함 | **서버 측(Redis)에만 저장** | `Auth Service`가 Keycloak과의 세션을 유지하고 사용자를 검증하기 위한 내부용 토큰. |

### 1.2. Redis 데이터 구조 (단일 세션 정책)

`Auth Service`는 Redis를 사용하여 사용자의 단일 활성 세션을 관리합니다.

- **세션 본 데이터:**
    - **Key:** `session:{user_id}`
    - **내용:** `keycloak_refresh_token`, `irt_jti` (내부 Refresh Token의 고유 ID)
- **조회용 인덱스:**
    - **Key:** `irt_jti:{jti}`
    - **내용:** `{user_id}`

## 2. 상세 프로세스 흐름

### 2.1. 인증 (로그인) 과정 with PKCE

사용자가 시스템에 로그인하여 내부 토큰(IAT/IRT)을 발급받는 전체 과정입니다. 이 흐름은 **PKCE**를 사용하여 Authorization Code 탈취 공격을 방어합니다.

```mermaid
sequenceDiagram
    participant Client
    participant AuthService
    participant Keycloak
    participant UserService
    participant Redis

    Note over Client: 1. PKCE Code Verifier 생성
    Client ->> Client: code_verifier = generateRandomString()
    Client ->> Client: code_challenge = sha256(code_verifier)

    Client ->> AuthService: 2. 로그인 요청 (GET /api/auth/login)
    AuthService ->> Client: 3. Keycloak 로그인 URL로 리디렉션 (+ code_challenge 포함)

    Client ->> Keycloak: 4. Keycloak에서 인증 수행
    Keycloak ->> Client: 5. 인증 성공 후, Authorization Code와 함께 콜백 URL로 리디렉션

    Note over Client, AuthService: 6. Code와 Verifier를 Auth Service로 전달(POST /api/auth/callback)
    Client ->> AuthService: 콜백 URL로 접근 (Authorization Code, code_verifier 포함)

    Note over AuthService, Keycloak: 7. Auth Service가 토큰 교환 요청
    AuthService ->> Keycloak: 7a. Authorization Code + code_verifier 전달
    Keycloak ->> Keycloak: 7b. (내부 검증) sha256(received_verifier) == original_challenge ?
    Keycloak ->> AuthService: 8. (검증 성공 시) Keycloak Access/Refresh Token 응답

    Note over AuthService: 9. 'sub' 추출 및 내부 사용자 조회
    AuthService ->> AuthService: KAT에서 'sub' 클레임 추출
    AuthService ->> UserService: 10. [gRPC] 'sub'로 사용자 조회 요청
    
    alt 사용자가 없을 경우 (첫 로그인)
        UserService ->> AuthService: 사용자를 찾을 수 없음
        Note over AuthService, UserService: 11a. JIT 프로비저닝
        AuthService ->> UserService: [gRPC] 새 사용자 생성 요청
        UserService ->> AuthService: 생성된 새 user_id 반환
    else 사용자가 있을 경우 (기존 사용자)
        UserService ->> AuthService: 기존 user_id 반환
        Note over AuthService, Redis: 11b. 기존 세션 무효화
        AuthService ->> Redis: 이전 세션 조회 및 무효화
        Redis ->> AuthService: 무효화 완료
    end

    Note over AuthService: 12. 내부 토큰 생성
    AuthService ->> AuthService: IAT(15분) 및 IRT(7일) 생성

    Note over AuthService, Redis: 13. Redis에 새 세션 저장
    AuthService ->> Redis: 새 세션 정보 저장
    Redis ->> AuthService: 저장 성공

    AuthService ->> Client: 14. IAT(Body)와 IRT(HttpOnly Cookie) 응답
```

### 2.2. 재인증 (토큰 갱신) 과정

만료된 IAT를 IRT를 사용하여 재발급받는 과정입니다. 이 과정은 API 호출 실패 시 클라이언트 측 인터셉터에 의해 자동으로 트리거됩니다.

```mermaid
sequenceDiagram
    participant Client
    participant AuthService
    participant Redis

    Note over Client: IAT 만료로 API 호출 실패 (401 Error 수신)
    Client ->> AuthService: 1. 토큰 갱신 요청 (POST /api/auth/refresh) (IRT는 쿠키 또는 Body로 전송)

    Note over AuthService: 2. IRT 검증 및 세션 조회
    AuthService ->> AuthService: 수신한 IRT의 'jti' 추출
    AuthService ->> Redis: 3. GET irt_jti:{jti} (인덱스 조회)
    Redis ->> AuthService: user_id 반환

    alt 세션이 유효한 경우 (user_id 반환됨)
        Note over AuthService: 4. 새 IAT 발급
        AuthService ->> AuthService: IRT 서명/만료 최종 검증 후, 새 IAT(15분) 생성
        AuthService ->> Client: 5. 새로운 IAT 응답 (Body)
    else 세션이 유효하지 않은 경우 (user_id가 nil)
        AuthService ->> Client: 401 Unauthorized 에러 응답 (재로그인 필요)
    end
```

### 2.3. 로그아웃 과정

사용자의 현재 세션을 안전하게 종료하고, 클라이언트 측 토큰을 정리하는 과정입니다.

```mermaid
sequenceDiagram
    participant Client
    participant AuthService as Auth Service
    participant Redis

    Client ->> AuthService: 1. 로그아웃 요청 (POST /api/auth/logout) (IRT 포함)

    Note over AuthService: 2. IRT로 세션 정보 조회
    AuthService ->> AuthService: 수신한 IRT의 'jti' 추출
    AuthService ->> Redis: 3. GET irt_jti:{jti} (인덱스 조회)
    Redis ->> AuthService: user_id 반환

    alt 세션이 유효한 경우
        Note over AuthService, Redis: 4. Redis에서 세션 정보 원자적으로 삭제
        AuthService ->> Redis: session:{user_id}와 irt_jti:{jti} 삭제
        Redis ->> AuthService: 삭제 성공
    end

    Note over AuthService, Client: 5. 클라이언트 쿠키 정리
    AuthService ->> Client: 200 OK 응답 (Body 없음) + IRT 쿠키를 삭제하라는 응답 헤더(Set-Cookie) 전송
```

### 2.4. 인증 후 API 요청 전송 과정

유효한 IAT를 사용하여 보호된 리소스에 접근하는 일반적인 API 호출 흐름입니다.

```mermaid
sequenceDiagram
    participant Client
    participant APIGateway as API Gateway
    participant TargetService as Target Service (e.g., User Service)

    Client ->> APIGateway: 1. API 요청 (Authorization: Bearer <IAT> 헤더 포함)

    Note over APIGateway: 2. JWT 검증 (in Middleware)
    APIGateway ->> APIGateway: 서명, 만료 시간(exp), 발급자(iss) 등 로컬 검증 (매우 빠름)

    alt JWT 유효
        Note over APIGateway: 3. 사용자 정보 추출 및 헤더 추가
        APIGateway ->> APIGateway: JWT Payload에서 user_id, roles 등 추출
        APIGateway ->> TargetService: 4. 요청 포워딩 (X-User-Roles, X-User-Id, X-Auth-Id, X-Auth-Header 헤더 추가)

        Note over TargetService: 5. 비즈니스 로직 처리
        TargetService ->> TargetService: 주입된 헤더를 신뢰하고 인가(Authorization) 확인 후 로직 수행
        TargetService ->> APIGateway: 6. API 처리 결과 응답

        APIGateway ->> Client: 7. 최종 응답 전달
    else JWT 유효하지 않음
        APIGateway ->> Client: 401 Unauthorized 에러 응답
    end
```