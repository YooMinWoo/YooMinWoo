# 유민우 (Minwoo Yoo)

**Backend Developer · Java / Spring Boot**  
데이터 정합성과 테스트 가능한 구조를 지향하며, 실측 데이터와 자동 검증 체계로 신뢰할 수 있는 백엔드 시스템을 만듭니다.

- **Email**: alsn0527@naver.com

---

## Core Skills

| Category | Stack |
| --- | --- |
| **Backend** | Java 17, Spring Boot, Spring Security, Spring Data JPA, Spring JDBC, Spring gRPC |
| **Database & Cache** | PostgreSQL, Flyway, Redis |
| **API & Integration** | REST API, gRPC (Protobuf), SSE, AWS S3 |
| **Testing & Infra** | JUnit 5, Testcontainers, ArchUnit, Docker, GitHub Actions, AWS (EC2, ECR, SSM), Linux |

---

## Featured Project

### Pitz Manager *(Private — 사내 프로젝트)*
> 피트니스 센터 B2B CRM·운영 플랫폼 및 B2C 앱 연동 백엔드 단독 설계·구축

- **아키텍처 & 자동 검증**: 9개 도메인 DDD / Hexagonal Architecture 설계, `ArchUnit` 계층 의존성 검증 및 `OpenApiContractTest` API 계약 검증 자동화
- **동시성 & 정합성**: 외부 분산 락 없이 잠금 순서 통일로 PT 예약·환불 교착 상태(Deadlock) 원천 차단, PostgreSQL `credential_version`으로 DB–Redis 세션 폐기 비원자성 해결
- **서비스 연동 & 실시간 처리**: B2B↔B2C gRPC 계약 설계(`pitz-contracts`) 및 PostgreSQL Outbox + 멱등성 기반 탈퇴 통지 보장, `LISTEN/NOTIFY` + SSE 실시간 출입 알림 및 백프레셔 제어
- **성능 최적화**: 외부 API·Proto 하위 호환을 유지하며 `UNION ALL` 분기 분리·`pg_trgm` 부분 인덱스·배치 조회·`LISTEN` 전용 커넥션 분리 적용 (로컬 `k6` 실측 기준 B2B 주요 조회 `p95 3.51s → 94.1ms`, 헬스장 3만 건 검색 `125ms → 6.2ms`)
- **테스트 & CI/CD**: 템플릿 DB 복제 기반 실제 PostgreSQL Testcontainers 통합 테스트, GitHub Actions 동적 샤딩 및 Git Tree Hash 재사용, AWS OIDC·ECR·SSM 배포 검증 파이프라인 구축

---

## Public Repositories

| Repository | Description |
| --- | --- |
| [`sdd-post`](https://github.com/YooMinWoo/sdd-post) | 명세 기반(SDD) 에이전틱 코딩 워크플로우 및 검증 구조 실습 |
| [`spring-stomp-chat`](https://github.com/YooMinWoo/spring-stomp-chat) | Spring WebSocket & STOMP 기반 실시간 채팅 구현 |
| [`optimization`](https://github.com/YooMinWoo/optimization) | 캐시를 활용한 조회 성능 최적화 실험 |
| [`tiki`](https://github.com/YooMinWoo/tiki) | 축구 경기 매칭 및 팀원 모집 백엔드 플랫폼 |
| [`guideme`](https://github.com/YooMinWoo/guideme) | 여행 가이드 예약 플랫폼 백엔드 |
| [`algorithm`](https://github.com/YooMinWoo/algorithm) | Java 알고리즘 문제 풀이 기록 |