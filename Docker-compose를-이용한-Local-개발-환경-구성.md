# GitHub project를 이용한 Issue 생성
<img width="2032" alt="image" src="https://github.com/user-attachments/assets/d28bf2bf-e423-4f4b-9545-169b940f835e" />
<img width="2032" alt="image" src="https://github.com/user-attachments/assets/7528c5bf-9639-47de-af84-d0e583c97c9a" />

# 생성된 Issue 번호를 이용한 branch 생성
<img width="2032" alt="image" src="https://github.com/user-attachments/assets/2c8f918c-f0ef-4a87-a76e-2a9e320faa1a" />

# Local 환경의 postgreSQL Docker Compose 작성 
<img width="2032" alt="image" src="https://github.com/user-attachments/assets/40ab4a71-908e-4f1e-9a44-e16e04721d7a" />

# Docker compose up -d 명령어를 이용한 Local 환경의 PostgreSQL 실행
<img width="2032" alt="image" src="https://github.com/user-attachments/assets/81f67c50-56d3-4850-b6d5-2d9d49510725" />

# Intellij datagrip을 이용한 DB 연결
<img width="384" alt="image" src="https://github.com/user-attachments/assets/01445b96-9532-4624-a85d-2d5a7a7cef44" />
<img width="868" alt="image" src="https://github.com/user-attachments/assets/3e96b089-10c0-487a-a0c6-a6612ef7de4a" />
<img width="912" alt="image" src="https://github.com/user-attachments/assets/b4c29b9c-d4fc-4010-a626-6d840cd5d38d" />

# Commit Message 작성
<img width="2032" alt="image" src="https://github.com/user-attachments/assets/989ecfd1-6f78-4e95-b135-7a8bd744b09b" />

<img width="2032" alt="image" src="https://github.com/user-attachments/assets/345727dc-e751-46a5-b311-653106afbb50" />

<img width="2032" alt="image" src="https://github.com/user-attachments/assets/20f4abf5-b915-4b53-978f-98f25a212430" />

<img width="2032" alt="image" src="https://github.com/user-attachments/assets/00776ff0-640d-48b6-be6b-d66cc2432ad7" />

<img width="2032" alt="image" src="https://github.com/user-attachments/assets/38aceae4-6b8e-47f1-b516-51faa55507df" />

<img width="2032" alt="image" src="https://github.com/user-attachments/assets/9978444f-49f4-4d22-a300-d9b2ef605fc3" />

<img width="1832" alt="image" src="https://github.com/user-attachments/assets/864fad24-0b22-4504-943f-205f659dd4d3" />

<img width="1832" alt="image" src="https://github.com/user-attachments/assets/18cac1e3-1697-44f6-b54a-010914c1adc8" />


---
# Local PostgreSQL docker-compose.yml
```yml
services:
  db:
    image: postgres:16.2
    container_name: postgres_local
    environment:
      POSTGRES_USER: your_username
      POSTGRES_PASSWORD: your_password
      POSTGRES_DB: your_database
    ports:
      - "5432:5432"
    volumes:
      - pg_data:/var/lib/postgresql/data

volumes:
  pg_data:
```
