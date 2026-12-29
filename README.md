# OUTLINE

OUTLINE은 지역 문제를 제보하고, 다른 사용자의 공감과 해결 참여를 모아 지역 이슈의 확산과 해결을 돕는 플랫폼입니다.

2025 DEEPDIVE HACKATHON에서 6명이 참여해 개발했으며, 백엔드가 없는 팀에 중도 합류한 뒤 백엔드 API와 배포 환경을 단독으로 구성했습니다. 제한된 본선 일정 안에서 게시글·공감·해결·관심 지역·알림·파일·이메일 기능을 연결했고 대상을 수상했습니다.

## 문서

- [API 명세](docs/API.md)
- [아키텍처와 설계](docs/ARCHITECTURE.md)
- [데이터 모델](docs/DATABASE.md)

## 서비스 흐름

1. 사용자가 아이디로 접속합니다. 존재하지 않는 아이디는 자동으로 생성됩니다.
2. 제목, 내용, 지역, 좌표와 이미지를 포함한 지역 문제를 제보합니다.
3. 서버가 지역명을 내부 지역 코드로 변환하고 관심 지역 사용자에게 알림을 만듭니다.
4. OpenAI API로 카드 UI에 사용할 제목과 본문 요약을 생성합니다.
5. 다른 사용자는 제보에 공감하거나 해결되었다고 표시합니다.
6. 공감 100회에는 이메일과 참여자 알림, 해결 표시 5회에는 상태 변경과 참여자 알림이 실행됩니다.

```mermaid
flowchart LR
    A[아이디 접속] --> B[지역 이슈 제보]
    B --> C[AI 요약]
    B --> D[관심 지역 알림]
    C --> E[공감·해결 참여]
    E --> F[임계값 알림·상태 변경]
```

## 주요 기능

### 지역 이슈 제보

- 제목·본문·이미지·지역·좌표를 포함한 게시글 등록
- 최신순 또는 공감순 정렬
- 제목과 본문 검색
- 대분류·소분류 지역 코드 필터
- 전체 글, 상세 글, 내가 작성한 글, 내가 공감한 글 조회
- 지역 대분류별 미해결 제보 수 집계

### 공감과 해결 참여

- 사용자별 공감·공감 취소와 여부 확인
- 사용자별 해결 표시·취소와 여부 확인
- 공감 100회 도달 시 공감 사용자 알림과 AWS SES 이메일 발송
- 해결 표시 5회 도달 시 게시글 상태 변경과 참여 사용자 알림

### 관심 지역과 알림

- 사용자별 관심 지역 등록·삭제·조회
- 관심 지역에 새 글이 등록되면 알림 생성
- 공감·해결 임계값에 따른 참여자 알림 생성

### AI 요약과 이미지

- OpenAI Chat Completions API를 통한 짧은 제목·본문 요약
- 요약 데이터와 원문 게시글을 별도 엔티티로 저장
- 다중 이미지 업로드와 UUID 기반 파일명 생성
- Docker host volume으로 업로드 파일 유지

## 핵심 설계 판단

### 배포 환경을 먼저 확보

합류 직후 Docker, EC2, GitHub Actions 기반 배포 흐름부터 구성했습니다. 백엔드 기능이 완성될 때까지 프런트엔드가 기다리는 상황을 줄이고, 본선 중 변경 사항을 접근 가능한 서버에 반복 반영할 수 있도록 했습니다.

### 이미 만든 댓글 기능 제거

댓글 기능을 구현했지만 공감·해결·기관 전달이라는 핵심 흐름에 직접 기여하지 않는다고 판단해 제거했습니다. 구현에 들인 비용보다 남은 시간과 서비스 핵심 가치를 기준으로 범위를 조정했습니다.

### 지역 코드 책임을 서버로 통합

화면과 서버가 각자 지역 코드를 관리하지 않도록, 서버의 `RegionCode`가 지역명과 내부 코드를 양방향 변환합니다. 게시글 등록·필터·관심 지역·알림이 하나의 지역 기준을 사용합니다.

> 이 프로젝트의 지역 처리는 애플리케이션 내부 코드 매핑입니다. 법정동 코드, GeoJSON, 공간 인덱스와 좌표 기반 행정구역 판정은 후속 프로젝트인 오손도손에서 구현했습니다.

### 원문과 AI 요약 분리

게시글 원문과 요약을 `Post`와 `PostSummary`로 분리해 조회 시 요약이 있으면 사용하고, 없으면 원문을 반환하도록 했습니다. 다만 현재 구현은 OpenAI 응답의 JSON 파싱 실패만 대체 문구로 처리하며, 네트워크·HTTP 호출 실패는 게시글 등록 흐름에서 완전히 격리되지 않았습니다.

## 기술 구성

| 영역 | 기술 |
| --- | --- |
| Backend | Java 17, Spring Boot 3.5.4, Spring Web |
| Data | Spring Data JPA, MySQL 8 |
| AI | OpenAI Chat Completions API (`gpt-3.5-turbo` 설정) |
| Mail | AWS SES SDK |
| Docs | springdoc-openapi, Swagger UI |
| Infra | AWS EC2, Docker Compose, Nginx, GitHub Actions |

## 저장소 구조

```text
src/main/java/com/outline/outline/
├── auth/             # 아이디 기반 로그인과 자동 가입
├── post/             # 제보, 검색, 통계와 AI 요약
├── like/             # 공감 등록·취소
├── solve/            # 해결 표시와 상태 전환
├── region/           # 관심 지역과 지역 코드 매핑
├── notification/     # 사용자 알림
├── email/            # AWS SES 메일 발송
├── file/             # 로컬 이미지 업로드
├── user/             # 사용자 엔티티
└── config/           # 업로드 정적 리소스 설정
```

## 화면

<p align="center">
  <img src="./1.png" width="200" alt="OUTLINE 화면 1" />
  <img src="./6.png" width="200" alt="OUTLINE 화면 2" />
  <img src="./2.png" width="200" alt="OUTLINE 화면 3" />
  <img src="./3.png" width="200" alt="OUTLINE 화면 4" />
  <img src="./4.png" width="200" alt="OUTLINE 화면 5" />
  <img src="./5.png" width="200" alt="OUTLINE 화면 6" />
</p>

## 로컬 실행

요구 사항:

- JDK 17
- Docker와 Docker Compose
- OpenAI API key
- AWS SES를 사용할 경우 AWS 자격 증명과 검증된 발신·수신 이메일

1. 프로젝트 루트에 `.env`를 만듭니다.

```dotenv
DB_URL=jdbc:mysql://mysql:3306/outline?serverTimezone=Asia/Seoul&characterEncoding=UTF-8
DB_USERNAME=root
DB_PASSWORD=change-me
OPENAI_API_KEY=change-me
AWS_ACCESS_KEY_ID=change-me
AWS_SECRET_ACCESS_KEY=change-me
AWS_REGION=ap-northeast-2
SES_FROM_EMAIL=verified-sender@example.com
SES_TO_EMAIL=verified-recipient@example.com
```

2. jar를 만들고 컨테이너를 실행합니다.

```bash
./gradlew clean build
docker compose up -d --build
```

3. Swagger UI를 확인합니다.

```text
http://localhost:8080/swagger-ui/index.html
```

## 현재 구현의 한계

- 아이디만 알면 해당 사용자로 접속할 수 있는 해커톤용 간이 인증입니다.
- Spring Security와 JWT는 구현되어 있지 않습니다.
- `ddl-auto=update`를 사용하며 별도의 스키마 migration이 없습니다.
- 전역 예외 응답과 입력 검증이 충분하지 않습니다.
- OpenAI·SES 같은 외부 호출의 timeout·재시도·비동기 격리가 없습니다.
- 공감·해결 임계값 갱신에 동시성 제어가 없습니다.
- 목록 응답 생성 중 게시글별 요약·공감 여부를 조회해 N+1 형태의 추가 쿼리가 발생할 수 있습니다.
- 자동화 테스트는 애플리케이션 컨텍스트 로딩 수준으로 제한적입니다.
- 실사용자 운영을 거친 서비스는 아닙니다.

## 팀 구성

- 기획 2명
- 디자인 2명
- 프런트엔드 1명
- 백엔드 1명

개발 기간은 2025년 7월 29일부터 8월 3일까지이며, 본선은 8월 2일부터 3일까지 진행됐습니다.

