# OUTLINE API

모든 endpoint는 현재 별도 공통 prefix 없이 제공됩니다. 인증 토큰은 사용하지 않으며 대부분 요청에서 `userId`를 body, query 또는 path로 전달합니다.

## 인증

| Method | Endpoint | 설명 |
| --- | --- | --- |
| POST | `/auth/login` | 아이디 로그인, 없으면 자동 가입 |
| GET | `/auth/me/{userId}` | 사용자 정보 조회 |

로그인 요청:

```json
{ "username": "outline-user" }
```

응답:

```json
{
  "userId": 1,
  "username": "outline-user"
}
```

## 게시글

| Method | Endpoint | 설명 |
| --- | --- | --- |
| POST | `/posts` | 지역 이슈 등록 및 요약 생성 |
| GET | `/posts` | 검색·지역 필터·정렬 목록 |
| GET | `/posts/{postId}` | 상세 조회 |
| GET | `/posts/mine?userId={id}` | 내가 작성한 글 |
| GET | `/posts/liked?userId={id}` | 내가 공감한 글 |
| GET | `/posts/stats/unresolved` | 지역 대분류별 미해결 수 |
| GET | `/posts/{postId}/summary` | AI 요약 조회 |

목록 조회 query:

| Query | 필수 | 설명 |
| --- | --- | --- |
| `userId` | 예 | 공감 여부 계산 대상 사용자 |
| `sort` | 아니요 | `latest` 기본, `like`는 공감순 |
| `search` | 아니요 | 제목·본문 부분 검색 |
| `bigCategory` | 아니요 | 지역 코드 앞부분 필터 |
| `smallCategory` | 아니요 | 전체 지역 코드 일치 필터 |

미해결 통계는 `bigCategory`를 생략하면 모든 대분류를, 전달하면 해당 분류 하나를 집계합니다.

## 공감

| Method | Endpoint | 설명 |
| --- | --- | --- |
| POST | `/likes` | 공감 등록 |
| DELETE | `/likes` | 공감 취소 |
| GET | `/likes/check?userId={id}&postId={id}` | 공감 여부 |

등록·취소 요청:

```json
{
  "userId": 1,
  "postId": 10
}
```

같은 사용자의 중복 공감은 거부합니다. 공감 수가 정확히 100이 되는 시점에 참여 사용자 알림과 SES 이메일을 생성합니다.

## 해결 표시

| Method | Endpoint | 설명 |
| --- | --- | --- |
| POST | `/solve` | 해결 표시 등록 |
| DELETE | `/solve` | 해결 표시 취소 |
| GET | `/solve/check?userId={id}&postId={id}` | 해결 표시 여부 |

요청 구조는 공감 요청과 같습니다. 해결 표시 수가 정확히 5가 되면 게시글 `status`를 `1`로 변경하고 참여 사용자에게 알림을 만듭니다.

현재 해결 표시를 취소해 수가 5 미만으로 돌아가도 상태를 다시 `0`으로 되돌리는 로직은 없습니다.

## 관심 지역

| Method | Endpoint | 설명 |
| --- | --- | --- |
| POST | `/regions` | 관심 지역 등록 |
| DELETE | `/regions/{userId}/{locationCode}` | 관심 지역 삭제 |
| GET | `/regions/{userId}` | 관심 지역 조회 |

등록 요청:

```json
{
  "userId": 1,
  "locationCode": "1-1"
}
```

같은 지역을 중복 등록할 수 없습니다. 등록한 지역 코드와 같은 지역에 새 게시글이 생기면 알림이 생성됩니다.

## 알림

| Method | Endpoint | 설명 |
| --- | --- | --- |
| GET | `/notifications/{userId}` | 사용자 알림 목록 |

알림 읽음 처리, 삭제, pagination은 현재 구현되어 있지 않습니다.

## 파일

| Method | Endpoint | 설명 |
| --- | --- | --- |
| POST | `/files/upload` | 여러 이미지 업로드 |

`multipart/form-data`의 `files` 항목으로 파일 목록을 전달합니다. 서버는 UUID 파일명을 만들고 `/uploads/{filename}` 형태의 URL 목록을 반환합니다. 확장자·MIME type allowlist 검증은 현재 없습니다.

## 게시글 상태

| 값 | 코드 주석상 의미 | 현재 자동 전이 |
| --- | --- | --- |
| `0` | 진행 중 | 게시글 등록 요청 값에 따라 저장 |
| `1` | 제보됨 | 해결 표시 5회 도달 시 변경 |
| `2` | 해결됨 | 자동 전이 로직 없음 |

## API 문서

애플리케이션 실행 후 Swagger UI에서 실제 request·response DTO를 확인할 수 있습니다.

```text
http://localhost:8080/swagger-ui/index.html
```

