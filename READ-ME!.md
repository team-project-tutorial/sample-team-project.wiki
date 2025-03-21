프로젝트 이름
===

# 프로젝트 소개

> 배달 시스템이 달성해야 하는 기술적 목표와, 우리팀이 집중한 구현 목표를 포함한 간략한 개요

# 개발 환경 소개

> 프로젝트 개발을 위해 채택한 기술과 용도 및 선택 근거를 포함한 간략한 설명

예를 들면
|분류|상세|
| ---------- | :--------- |
|IDE|IntelliJ|
|Language|Java 17|
|Framework|Spring Boot 3.4.2|
|Repository|H2 In-memory, PostgreSQL 16.3|
|Build Tool|Gradle 8.8|
|DevOps - dev|EC2, ECR, ALB, ACM, RDS(PostreSQL), Docker, Gihub Actions|


# 프로젝트 실행 방법

- Local 환경에서 필요한 .env 양식
- Docker Compose 등 실행에 필요한 환경

# 설계 산출물

- [[테이블 설계서]]
- [[도메인 다이어그램]]
- [[ERD]]
- [[API 명세서]]
- [[인프라 설계서]]
- [[Conventions]] : 우리 조의 개발 규칙
    - [[Commit Message Conventions]]
    - [[Java Code Style]]
    - [[Git-flow]]
    - [[Package Structure]]
- [[GitHub Project URL]]

# 개발 산출물

- [[트러블 슈팅]] : 우리조의 기술적 고민과 원인 해결 과정
    - [[트러블 슈팅 #1]] : 현상과 원인 파악 과정, 해결을 위해 시도했던 다양한 기술적 접근, 해결 과정, 개선 효과
    - [[트러블 슈팅 #2]]
    - [[트러블 슈팅 #3]]
    - [[트러블 슈팅 #4]]
    - [[트러블 슈팅 #5]]
- [[공통 관심 사항]] :
    - [[공통 관심 사항 #1]]
    - [[공통 관심 사항 #1]]
    - [[공통 관심 사항 #1]]
- [[테스트 코드]]
    - [[전체 작성된 테스트 코드 수]]
    - [[계층별(Controller, Service, Repository, Domain) 테스트 코드 작성 전략]]
- [[설계 대비 API 구현률]]
- [[개발 측면에서 우리 조가 잘한 것들]]

# 시스템을 발전 시키기 위해 더 해본다면?

- 현재 시스템의 문제점 인지 -> 개선을 위한 기술적 계획 및 접근

# 협업 시 우리조가 잘한 것들
![image](https://github.com/user-attachments/assets/ef7c5cc7-c0bd-4df5-83e8-a3c9a129c9c3)
![image](https://github.com/user-attachments/assets/469e7abc-cb34-443f-b9d0-5cc0fe9378bc)

예를 들면
- [[Rumtime Exception 기반의 공통 예외 처리 정책]]
- [[일관된 응답 반환을 위한 공통 응답 객체 정의]]
- [[soft-delete 처리를 위한 삭제 정책]]
- [[data 추적/감사를 위한 auditing 정책]]
- [[로깅 정책]]

# 협업 시 아쉽거나 부족했던 부분들

# 팀원 소개

- 담당 역할

