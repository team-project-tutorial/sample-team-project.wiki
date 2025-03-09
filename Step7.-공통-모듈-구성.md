### 공통 모듈 빌드 설정
```kotlin
dependencies {
    api("org.springframework.boot:spring-boot-starter-web")
}

tasks.withType<Jar>().configureEach {
    enabled = true
}

tasks.withType<BootJar>().configureEach {
    enabled = false
}
```
> 공통 모듈의 빌드 옵션 설정: 
  - Task Jar: Enabled=true 설정
  - Task BootJar: Enabled=false 설정

---
### 공통 모듈 사용을 위한 의존성 추가 설정
```kotlin
dependencies {
    implementation(project(":common"))
}
```
> build.gradle.kts에 공통 모듈 적용


---
어떤것 까지가 공통 모듈에 넣어야하는지?
- 중복이니까, 두벌로 운영해야하니까, 변경이 생기면 두군데다 변경을 적용하고 확인해줘야 하니까
- Kafka 토픽 