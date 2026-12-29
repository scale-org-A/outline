# OUTLINE 데이터 모델

```mermaid
erDiagram
    USER ||--o{ POST : writes
    USER ||--o{ POST_LIKE : likes
    POST ||--o{ POST_LIKE : receives
    USER ||--o{ POST_SOLVE : marks
    POST ||--o{ POST_SOLVE : receives
    POST ||--o| POST_SUMMARY : summarized
    USER ||--o{ REGION : subscribes
    USER ||--o{ NOTIFICATION : receives

    USER {
        bigint id PK
        string username UK
        datetime createdAt
    }
    POST {
        bigint id PK
        bigint userId FK
        string title
        text content
        string imageUrl
        string locationCode
        double latitude
        double longitude
        int likeCount
        int solveCount
        int status
        datetime createdAt
    }
    POST_SUMMARY {
        bigint id PK
        bigint postId FK
        string summarizedTitle
        text summarizedContent
    }
    POST_LIKE {
        bigint id PK
        bigint userId FK
        bigint postId FK
        datetime createdAt
    }
    POST_SOLVE {
        bigint id PK
        bigint userId FK
        bigint postId FK
        datetime createdAt
    }
    REGION {
        bigint id PK
        bigint userId FK
        string locationCode
    }
    NOTIFICATION {
        bigint id PK
        bigint userId FK
        string message
        datetime createdAt
    }
```

## 엔티티 책임

| 엔티티 | 책임 |
| --- | --- |
| `User` | 아이디 기반 사용자 |
| `Post` | 제보 원문, 위치, 누적 count와 상태 |
| `PostSummary` | 게시글별 AI 요약 |
| `Like` | 사용자별 공감 기록 |
| `Solve` | 사용자별 해결 표시 기록 |
| `Region` | 사용자별 관심 지역 코드 |
| `Notification` | 관심 지역·공감·해결 알림 |

## 무결성 점검 사항

- `User.username`에는 unique 제약이 있습니다.
- 공감·해결 중복은 서비스에서 조회 후 거부하지만 `(user_id, post_id)` 복합 unique 제약은 엔티티에 명시되어 있지 않습니다.
- `PostSummary`는 일대일 관계지만 join column의 unique 여부를 명시하지 않았습니다.
- `Region`도 서비스에서 중복을 검사하지만 사용자·지역 복합 unique 제약은 없습니다.
- `likeCount`와 `solveCount`는 연결 테이블에서 계산하지 않고 `Post`에 별도로 저장합니다.

동시 요청까지 포함한 무결성을 보장하려면 서비스의 사전 조회뿐 아니라 DB unique 제약, locking 또는 원자적 update가 필요합니다.

## 스키마 관리

현재 `spring.jpa.hibernate.ddl-auto=update`를 사용합니다. 별도 migration 파일이 없으므로 환경별 스키마 차이를 추적하거나 이전 상태를 재현하기 어렵습니다. 운영 수준으로 발전시킬 경우 현재 엔티티를 기준으로 초기 Flyway migration을 만들고 이후 변경을 순차 관리하는 방식이 적합합니다.

