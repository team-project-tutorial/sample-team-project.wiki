## multi-module 환경을 위한 gradle 설정

### 목표

- 도메인 경계별로 멀티 모듈 환경을 구성해요
- 독립적으로 운영/배포 가능하도록 모듈 형태로 분리해요
- 분리된 모듈간 협력을 통해 하나의 시스템을 구성하고 서비스를 제공할 수 있어요

### Plane Jar vs Excutable Jar
#### Plane archive
  - 어플리케이션 실행에 필요한 의존성을 포함하지 않고, 작성된 소스 코드의 클래스 파일과 리소스 파일만 포함하여 빌드
  - 따라서 실행 가능한 Executable Jar의 참조 라이브러리로써의 역할만 수행
  - jar task를 통해 생성
#### Executable archive
  - 어플리케이션 실행에 필요한 모든 의존성을 함께 빌드
  - implementation project("{library module name}")을 통해 의존성 참조
  - bootJar task를 통해 생성

---

### TODO

### **1. 멀티 모듈 환경을 위해 루트 모듈의 build.gradle를 설정하세요**

- [ ] subprojects 영역에 서브 모듈에 `공통적으로 적용할 플러그인과 의존성을 설정`하세요
- [ ] 루트 모듈의 기본 빌드 옵션을 설정하세요

### **2. 시스템 구현에 필요한 서브 모듈을 생성하고 `빌드 옵션과 의존성을 설정`하세요**

#### **2-1. 실행 가능한 모듈과 라이브러리 모듈을 구분하세요**
- [ ] `실행 가능한 모듈`의 `빌드 옵션`을 설정하세요
- [ ] `라이브러리 모듈`의 `빌드 옵션`을 설정하세요

#### **2-2. root 경로에서 `./gradlew build` 명령어를 통해 전체 모듈이 정상적으로 빌드되는지 확인해요**
- [ ] 생성한 서브 모듈을 `setting.gradle에 등록`하세요
- [ ] 각 모듈의 성격에 따라 적절한 `/build/libs` 경로에 Artifact가 생성되었는지 확인해요
   - [ ] Executable Module : *.jar
   - [ ] Library Module : *-plane.jar

#### **3. 각 서브 모듈의 환경 설정을 구성하세요**

##### 3-1. 라이브러리 서브 모듈이 다루는 기술이 동작하기 위해 필요한 환경 설정을 구성하세요
- [ ] DB 접근 기능을 제공하는 라이브러리 모듈에서는 datasource, jpa 등의 환경 설정이 구성될 수 있어요
- [ ] 실행 가능한 모듈에서 `라이브러리 모듈을 참조하는 경우 Bean Scan이 가능하게 하기 위한 설정`을 구성해요

##### 3-2. 실행 가능한 서브 모듈이 구동하기 위해 필요한 환경 설정을 구성하세요
- [ ] application.yml에 `참조하는 라이브러리 모듈의 환경 설정을 import` 할 수 있어요
- [ ] 해당 모듈이 구동하기 위해 필요한 추가적인 환경 설정을 구성할 수 있어요

### **4. 실행 profile에 따라 application이 local/dev/stg/prd 등 `여러 환경에서도 구동 가능`하도록 multi profile을 구성하세요**
- [ ] 환경 설정이 구성된 *.yml에 `spring.config.activate.on-profile`을 통해 실행 profile에 따라 적용될 환경을 분리 할 수 있어요

### **5. test profile을 구성하고 `test 실행 환경을 구성`하세요.**
- [ ] 별도의 외부 저장소 설치 및 연동 필요 없이 작성한 Test Case가 동작 할 수 있도록 test profile을 구성하세요
    - [ ] *.yml에 test case 구동에 필요한 환경 설정을 구성하세요
- [ ] RDB의 경우 `H2 Inmemory DB`를 고려해 볼 수 있어요
- [ ] 그 외 외부 저장소의 경우 `Testcontainers`를 고려해 볼 수 있어요

### **6. local profile을 구성하고 `local 실행 환경을 구성`하세요**
- [ ] `docker-compose`를 통해 application 구동에 필요한 외부 서버를 구성하세요
- [ ] application.yml에 local profile에 외부 서버 연동에 필요한 환경 설정을 구성하세요

---
### 구현 시 참고 사항