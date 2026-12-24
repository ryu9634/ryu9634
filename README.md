# 유승표 | Java Backend Developer

공공기관 웹 시스템을 5년째 개발하고 운영하고 있습니다.
요구사항 분석부터 설계, 구현, 배포, 장애 대응까지 단독으로 맡아 왔습니다.

## 대표 프로젝트

### [book-platform](https://github.com/ryu9634/book-platform)
도서 대출 관리와 ebook 커머스, 독립 서비스 2개를 설계부터 배포 구성까지 1인 개발
- 남은 한 권 동시 대출은 낙관적 락, 중복 결제는 비관적 락으로 차단하고 동시 요청 테스트로 검증
- PG 호출을 트랜잭션 밖으로 분리하고 DB 반영 실패 시 승인 취소 보상 처리
- Spring AI와 Claude 기반 도서 추천 챗봇, 계정별 일일 토큰 한도로 비용 통제
- 테스트 324개 (Testcontainers Oracle, WireMock), GitHub Actions로 PR마다 실행

`Java 21` `Spring Boot 4` `JPA` `Oracle` `Spring AI` `Docker`

### [damso](https://github.com/ryu9634/damso)
오프라인 소개팅 이벤트의 자리 배치를 궁합 점수 최적화 문제로 풀어 자동화한 서비스
- 자리 배치를 이분 그래프 최대 가중치 매칭으로 정의하고 최적해 탐색
- 실명과 전화번호를 AES-256-GCM으로 암호화하면서 등호 검색이 가능하도록 설계
- REST API 152개, Testcontainers PostgreSQL 통합 테스트

`Java 21` `Spring Boot 3.3` `JPA` `PostgreSQL` `React` `TypeScript`

### [profile_display](https://github.com/ryu9634/profile_display)
작품, 이미지, 영상과 사이트 테마까지 관리자 페이지에서 편집하는 포트폴리오 CMS

`Spring Boot` `JPA` `MariaDB` `Spring Security` `AWS EC2`

## 경력

| 기간 | 회사 | 담당 |
|---|---|---|
| 2025.09 ~ 현재 | 나라원시스템 | 성동구청 웹 시스템 개발과 운영. 기부 관리, 예약, 전자 소식지 등 신규 시스템 3종 단독 설계와 구현 |
| 2022.04 ~ 2025.09 | 랜드소프트 | 국립중앙도서관, 국가전자도서관 등 웹 서비스 4종 개발과 유지관리. 2024 우수사원 |

## Tech Stack

| | |
|---|---|
| Backend | Java, Spring Boot / MVC / Security, JPA, MyBatis, eGovFramework |
| Database | Oracle, Tibero, PostgreSQL, MariaDB, Cubrid |
| Infra | Docker, GitHub Actions, AWS EC2, Nginx, JEUS |
| Frontend | React, TypeScript, JavaScript, JSP |

## Contact

- Portfolio: https://ryu9634.github.io
- Email: ryusp0515@naver.com
