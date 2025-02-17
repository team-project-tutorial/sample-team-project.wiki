# resources/properties/datasource.yml
```yml
spring:
  config.activate.on-profile: test
  datasource:
    hikari.jdbc-url: jdbc:h2:mem:test_db;
    username: sa
    password:

---
spring:
  config.activate.on-profile: local

  datasource:
    url: jdbc:postgresql://localhost:5433/board
    driver-class-name: org.postgresql.Driver
    username: board
    password: board

```

# resources/properties/jpa.yml
```yml
spring:
  jpa:
    show-sql: true
    hibernate.ddl-auto: create-drop
    properties:
      hibernate:
        format_sql: true
        highlight_sql: true
---
spring:
  config.activate.on-profile: test
  jpa:
    hibernate.ddl-auto: create-drop

```

# resources/application.yml
```yml
spring:
  profiles:
    active: local
  config:
    import:
    - classpath:properties/datasource.yml
    - classpath:properties/jpa.yml
```