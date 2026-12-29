# OUTLINE 아키텍처

## 전체 구성

```mermaid
flowchart TD
    FE[Frontend] -->|REST| API[Spring Boot API]
    API --> DB[(MySQL 8)]
    API --> AI[OpenAI API]
    API --> SES[AWS SES]
    API --> FS[Host uploads volume]
    GA[GitHub Actions] --> EC2[AWS EC2 + Docker]
```

백엔드는 도메인별 Controller·Service·Repository를 사용합니다. 별도의 인증·인가 계층은 없고 클라이언트가 전달한 사용자 ID로 사용자를 조회합니다.

## 게시글 등록 흐름

```mermaid
sequenceDiagram
    participant C as Client
    participant P as PostService
    participant D as MySQL
    participant A as OpenAI

    C->>P: 게시글 등록
    P->>D: 사용자 조회·게시글 저장
    P->>D: 관심 지역 사용자 알림 저장
    P->>A: 제목·본문 요약 요청
    A-->>P: JSON 요약
    P->>D: PostSummary 저장
    P-->>C: postId 반환
```

게시글을 먼저 저장한 뒤 알림과 요약을 이어서 처리하지만 `createPost`에는 트랜잭션이 선언되어 있지 않습니다. 외부 호출 또는 후속 저장에 실패할 경우 일부 데이터만 남을 가능성이 있습니다.

## 지역 기준 통합

`RegionCode`가 사람이 읽는 지역명과 내부 문자열 코드를 매핑합니다.

- 게시글 등록: 지역명 → 지역 코드
- 게시글 조회: 지역 코드 → 지역명
- 목록 필터: 대분류 prefix 또는 전체 코드
- 관심 지역: 사용자와 지역 코드 연결
- 새 글 알림: 게시글 지역 코드와 관심 지역 코드 비교

해커톤 기간에 프런트와 백엔드가 서로 다른 기준을 갖지 않도록 책임을 서버로 모은 구조입니다. 공간 좌표를 행정구역으로 판정하는 GIS 구조는 아닙니다.

## 공감과 해결 임계값

공감과 해결 표시 모두 사용자·게시글 연결 엔티티를 먼저 생성하고 게시글의 count를 증가시킵니다.

```mermaid
stateDiagram-v2
    [*] --> ACTIVE: 게시글 등록
    ACTIVE --> REPORTED: 해결 표시 5회
    REPORTED --> [*]
```

- 공감 100회: 공감 참여자 알림, 고정 수신처로 SES 메일
- 해결 표시 5회: 상태 `1`, 해결 표시 참여자 알림

`Post.likeCount`·`solveCount`와 연결 테이블의 행을 함께 관리하는 방식이므로 동시 요청과 실패 상황에서 값이 달라지지 않도록 잠금 또는 DB 집계 전략을 추가할 필요가 있습니다.

## AI 요약 처리

`Post`와 `PostSummary`를 분리하고 조회 시 요약이 없으면 원문으로 대체합니다. OpenAI 응답 본문을 `SummaryResult` JSON으로 파싱하지 못하면 `[요약 실패]`를 저장합니다.

다만 HTTP 오류, timeout, `block()` 단계 예외는 현재 `try-catch` 바깥에서 발생합니다. AI 기능을 완전히 부가 기능으로 격리하려면 다음이 필요합니다.

- 네트워크 호출 전체의 예외 처리와 timeout
- 원문 게시글 트랜잭션과 요약 작업 분리
- 비동기 queue 또는 재시도 가능한 요약 상태
- 성공·실패·재시도 횟수 관측

## 파일 저장과 배포

애플리케이션은 실행 디렉터리 아래 `uploads`에 파일을 저장하고 `/uploads/**`를 정적 리소스로 제공합니다. Docker Compose는 `./uploads:/uploads` host volume을 연결해 컨테이너 재생성 뒤에도 이미지를 유지합니다.

현재 `FileController`가 계산하는 저장 경로와 `WebConfig`의 정적 제공 경로는 실행 작업 디렉터리에 영향을 받습니다. 배포 환경에서는 `/app/uploads`와 `/uploads`가 달라질 수 있으므로 명시적 설정 경로 하나로 통일하는 편이 안전합니다.

GitHub Actions는 main push 시 다음 순서로 동작하도록 작성됐습니다.

1. JDK 17 구성
2. 테스트를 제외하고 jar 빌드
3. rsync로 EC2에 jar 전송
4. EC2에서 Docker Compose 재시작

## 개선 우선순위

1. 사용자 인증과 리소스 소유권 검증
2. 게시글 등록과 AI 요약·알림의 실패 경계 분리
3. 공감·해결 count의 동시성 및 무결성 보장
4. 전역 예외 응답과 DTO validation
5. 목록 조회의 요약·공감 N+1 제거
6. 파일 유형·크기·경로 보안 검증
7. Flyway 기반 스키마 version 관리
8. 서비스·통합 테스트 추가

