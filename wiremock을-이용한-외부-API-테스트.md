wiremock을 이용한 외부 API 테스트
===

## 목표

---

## TODO
- [ ] 의존성 설정
- [ ] 외부 API 호출 부 구현
- [ ] wiremock 기반 외부 API 호출 TC 작성
- [ ] intellij http-client를 이용한 외부 API 호출 TC 작성
- [ ] wiremock vs Intelij http-clinet 장/단 비교

---
## 구현 시 참고 사항

```kotlin
extra["springCloudVersion"] = "2023.0.3"

dependencyManagement {
    imports {
        mavenBom("org.springframework.cloud:spring-cloud-dependencies:${property("springCloudVersion")}")
    }
}

dependencies {
    implementation("org.springframework.cloud:spring-cloud-starter-openfeign")

    testImplementation("org.springframework.cloud:spring-cloud-contract-wiremock")
}
```