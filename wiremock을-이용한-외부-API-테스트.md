wiremock을 이용한 외부 API 테스트
===

## 목표

---

## 요구사항

---

## TODO
- [ ] Intellij http-client를 이용한 외부 API 호출 TC 작성
- [ ] RestClient를 이용한 외부 API 호출 부 구현
- [ ] @SpringBootTest 기반 API 호출 TC 작성
- [ ] wiremock 사용을 위한 의존성 추가
- [ ] wiremock 기반 외부 API 호출 TC 작성
- [ ] wiremock TC 기반 RestClient 리팩터링
- [ ] wiremock vs Intelij http-clinet 장/단 비교
- [ ] wiremock 기반 TC의 보호 아래 외부 API 호출 부 구현체 변경 (RestClient -> FeignClient)
- [ ] 다양한 응답 상태 제어를 통한 시스템 반응 검증 TC 구현(200, 400, 500, read/connection timeout)
- [ ] FeignClient ErrorDecoder 구현

---
## 구현 시 참고 사항

- wiremock 사용을 위해 아래와 같은 의존성을 추가해 볼 수 있어요
```kotlin
extra["springCloudVersion"] = "2024.0.0"

dependencyManagement {
    imports {
        mavenBom("org.springframework.cloud:spring-cloud-dependencies:${property("springCloudVersion")}")
    }
}

dependencies {
    testImplementation("org.springframework.cloud:spring-cloud-contract-wiremock")
}
```

- test profile에서 wiremock과 통신하기 위한 환경을 구성하기 위해 아래와 같이 구성해 볼 수 있어요
```yml
typicode-api:
  baseurl: https://jsonplaceholder.typicode.com
  todo-path: /todos/{id}
---

spring.config.activate.on-profile: test
typicode-api:
  baseurl: http://localhost:${wiremock.server.port}

```

- wiremock 기반 TC 동작 환경 구성을 위해 아래와 같은 설정을 구성해 볼 수 있어요
```java
@AutoConfigureWireMock(port = 0)
public abstract class WiremockTestBase {

}
```

- wiremock을 활용한 TC에서 아래와 같은 json 파일을 구성하여 응답을 stubbing 해 볼 수 있어요
```json
{
  "request": {
    "method": "GET",
    "urlPath": "/todos/1"
  },
  "response": {
    "headers": {
      "Content-Type": "application/json"
    },
    "status": 200,
    "jsonBody": {
      "userId": 1,
      "id": 1,
      "title": "delectus aut autem",
      "completed": false
    }
  }
}

```

---

## 예제 코드
> 위 TODO를 모두 구현하셨다면, 아래 작성된 예제 코드와 비교해 보세요

[Step1 RestClient를 이용한 외부 API 호출](https://github.com/team-project-tutorial/wiremock-tutorial)
- Branch : `step/1-call-external-api-with-restclient`

[Step2 wiremock 적용](https://github.com/team-project-tutorial/wiremock-tutorial)
- Branch : `step/2-apply-wiremock`

[Step3 wiremock을 활용한 다양한 TC 작성](https://github.com/team-project-tutorial/wiremock-tutorial)
- Branch : `step/3-wiremock-test`

[Step4 wiremock 기반 테스트 코드 보호 아래 FeignClient로 리팩토링](https://github.com/team-project-tutorial/wiremock-tutorial)
- Branch : `step/4-change-restclient-to-feignclient-test`

[Step5 FeignClient예외 처리를 위한 ErrorDecoder](https://github.com/team-project-tutorial/wiremock-tutorial)
- Branch : `step/5-feignclient-errordecoder-test`