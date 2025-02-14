<img width="2032" alt="image" src="https://github.com/user-attachments/assets/d28bf2bf-e423-4f4b-9545-169b940f835e" />
<img width="2032" alt="image" src="https://github.com/user-attachments/assets/7528c5bf-9639-47de-af84-d0e583c97c9a" />
<img width="2032" alt="image" src="https://github.com/user-attachments/assets/2c8f918c-f0ef-4a87-a76e-2a9e320faa1a" />

<img width="2032" alt="image" src="https://github.com/user-attachments/assets/40ab4a71-908e-4f1e-9a44-e16e04721d7a" />

<img width="2032" alt="image" src="https://github.com/user-attachments/assets/81f67c50-56d3-4850-b6d5-2d9d49510725" />

<img width="384" alt="image" src="https://github.com/user-attachments/assets/01445b96-9532-4624-a85d-2d5a7a7cef44" />

<img width="868" alt="image" src="https://github.com/user-attachments/assets/3e96b089-10c0-487a-a0c6-a6612ef7de4a" />

<img width="912" alt="image" src="https://github.com/user-attachments/assets/b4c29b9c-d4fc-4010-a626-6d840cd5d38d" />

---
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
