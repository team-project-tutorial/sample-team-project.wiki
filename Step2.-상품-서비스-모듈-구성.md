Product Sub Module 생성 및 설정
===

### 1. Sub Module 생성
<img width="1111" alt="image" src="https://github.com/user-attachments/assets/0b11163a-953d-443f-9f91-630c6aa348f4" />

<img width="912" alt="image" src="https://github.com/user-attachments/assets/6d4e15f5-b531-4653-844c-e194b49a569b" />

<img width="912" alt="image" src="https://github.com/user-attachments/assets/5eadfd58-cd80-40d2-ba9b-801ba2bae566" />
- 필요 의존성 설정

---
### 2. Sub Module 설정
- [ ] 불 필요 파일 삭제
<img width="278" alt="image" src="https://github.com/user-attachments/assets/849043d6-bcc3-40c5-bfd3-175699424b23" />

> src, build.gradle.kts를 제외한 파일 삭제

<img width="195" alt="image" src="https://github.com/user-attachments/assets/da214c8b-89d3-477c-8c8a-3549726b722f" />

- [ ] Product Module 등록
```kotlin
rootProject.name = "msa-practice"

include("product")

```
> settings.gradle.kts

---
### 3. product module 등록 확인
<img width="269" alt="image" src="https://github.com/user-attachments/assets/9d01b785-891f-475e-a0cd-88ccaa297675" />

<img width="1281" alt="image" src="https://github.com/user-attachments/assets/ffa11356-9e75-4acc-8960-132ac7739980" />
