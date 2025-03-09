Order Sub Module 생성 및 설정 
===

### 1. Order Module 생성
<img width="1113" alt="image" src="https://github.com/user-attachments/assets/2ccdb3df-20aa-4745-ac19-dcf805fc98e7" />

<img width="912" alt="image" src="https://github.com/user-attachments/assets/17dd40be-c148-45df-b9ca-3bcc5ce07e03" />

> order module에 필요한 의존성 설정

<img width="912" alt="image" src="https://github.com/user-attachments/assets/c6ea0c81-74ed-470d-9e0f-cbbefb8dca04" />

<img width="651" alt="image" src="https://github.com/user-attachments/assets/8dc857f9-6992-4936-97fd-8417efee3f7c" />

> src, build.gradle.kts를 제외한 불필요 파일 삭제

<img width="204" alt="image" src="https://github.com/user-attachments/assets/5b252c77-0736-4aef-9d9b-18efc38b0689" />

---
### 2. Order Module 등록 
```kotlin
rootProject.name = "msa-practice"

include("product")
include("order")
```
> settings.gradle.kts


---
### 3. Order Moudle 등록 확인
<img width="269" alt="image" src="https://github.com/user-attachments/assets/e08ec9ec-4033-4ef8-b1c7-5155826e2003" />

<img width="1223" alt="image" src="https://github.com/user-attachments/assets/bc5438d1-a1dc-4560-ae1d-3495011f87ae" />
