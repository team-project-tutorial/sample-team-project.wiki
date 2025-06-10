# 테스트 코드 작성 가이드
- Step1 : [[사칙 연산 계산기 구현으로 맛보는 TDD]]
- Step2 : [[Spring Boot Application 테스트 코드 작성 가이드]]
- Step3 : [[Data Access Layer 구현 및 테스트 코드 작성 가이드]]
- Step4 : [[Service Layer 구현 및 테스트 코드 작성 가이드]]
- Step5 : [[Presentation Layer 구현 및 테스트 코드 작성 가이드]]
- Step6 : [[Spring Security 환경에서의 테스트 코드 작성 가이드]]

---
# AS-IS
- ~~H2 In-memory DB를 이용한 Test 개발 환경 구성~~
- ~~@DataJpaTest를 이용한 데이터 접근 계층(Repository) 테스트~~
- ~~@WebMvcTest를 이용한 Web 계층 테스트~~
- ~~@SpringBootTest를 이용한 통합 환경 테스트~~
- ~~MockitoExtensions을 이용한 서비스 계층(Service/Facade/UseCase) 테스트~~

# TO-BE, 한걸음 더
- [[Testcontainers를 이용한 테스트 환경 구성]]
- [[wiremock을 이용한 외부 API 테스트]]
- [[test-fixtures 맛보기]]
- [[RDB TearDown]]
- [[flyway]]
- [[TC 기반 API Docs 생성 자동화 with Spring Rest Docs]]
- [[Test Coverage 측정 with Jacoco]]
- [[Application Internal Event Test]]