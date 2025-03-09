Step1. MSA 실습 프로젝트 구성
===
## 요구 사항
- MSA 실습 프로젝트 환경을 위해 멀티 모듈 구조를 적용하고 도메인 경계별로 분리된 micro-service를 모듈로 생성하세요
- 공통 부를 중복없이 단일 지점에서 관리할 수 있도록 고민해보세요
- 각 마이크로 서비스에 적합한 DB를 사용하세요(postgreSQL/MySQL)

---
## TODO
### 1. Project 생성
- [ ] 초기 프로젝트 생성
#### 의존성 없는 Empty Spring Boot Project 생성
<img width="868" alt="image" src="https://github.com/user-attachments/assets/caccf2b6-f191-4cc7-badc-5795e5107cba" />

<img width="912" alt="image" src="https://github.com/user-attachments/assets/b87f46b5-7397-4115-a9c1-343796afa5fb" />

#### root project의 src 경로 삭제
<img width="581" alt="image" src="https://github.com/user-attachments/assets/6b284b12-8c97-43d8-851b-54b4d583bda8" />

- [ ] 생성된 프로젝트 git push
<img width="1570" alt="image" src="https://github.com/user-attachments/assets/451e0590-7529-442e-81ef-6f64070db2e9" />

```shell
git init
git remote add origin -add { your github repository url }
git remote -v
```

<img width="485" alt="image" src="https://github.com/user-attachments/assets/a799e865-298c-4002-a27a-e53e381a888c" />

- [ ] [.gitignore 설정](https://www.toptal.com/developers/gitignore/api/java,kotlin,groovy,maven,gradle,intellij+all,visualstudiocode,macos,windows,redis)

---
### 2. Root Module build.gradle.kts 설정
- [ ] 공통 의존성 설정

```kotlin
subprojects {
    apply(plugin = "java-library")
    apply(plugin = "org.springframework.boot")
    apply(plugin = "io.spring.dependency-management")

    dependencies {
        compileOnly("org.projectlombok:lombok")
        annotationProcessor("org.projectlombok:lombok")

        testImplementation("org.springframework.boot:spring-boot-starter-test")
        testRuntimeOnly("org.junit.platform:junit-platform-launcher")
    }
}
```
> build.gradle.kts

- [ ] 빌드 옵션 설정

```kotlin
allprojects {
    group = "io.sparta"

    repositories {
        mavenCentral()
    }

    tasks.withType<Test> { useJUnitPlatform() }
    tasks.matching { it is Jar || it is BootJar }.configureEach {
        enabled = false
    }
}
```
> build.gradle.kts

#### build.gradle.kts 전체
```kotlin
import org.springframework.boot.gradle.tasks.bundling.BootJar

plugins {
    `java-library`
    id("org.springframework.boot") version "3.4.3"
    id("io.spring.dependency-management") version "1.1.7"
}

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(17)
    }
}

allprojects {
    group = "io.sparta"

    repositories {
        mavenCentral()
    }

    tasks.withType<Test> { useJUnitPlatform() }
    tasks.matching { it is Jar || it is BootJar }.configureEach {
        enabled = false
    }
}

subprojects {
    apply(plugin = "java-library")
    apply(plugin = "org.springframework.boot")
    apply(plugin = "io.spring.dependency-management")

    dependencies {
        compileOnly("org.projectlombok:lombok")
        annotationProcessor("org.projectlombok:lombok")

        testImplementation("org.springframework.boot:spring-boot-starter-test")
        testRuntimeOnly("org.junit.platform:junit-platform-launcher")
    }
}
```

---
## 참조 URL
- [[multi-module 구조 맛보기]]