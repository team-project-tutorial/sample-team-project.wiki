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

```kotlin
dependencies {
    implementation(project(":common"))
}
```
> build.gradle.kts에 공통 모듈 적용