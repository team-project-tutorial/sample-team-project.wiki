```kotlin
dependencies {
    implementation("org.flywaydb:flyway-core")
    implementation("org.flywaydb:flyway-mysql")
}
```

## flyway.yml
```yml
spring:
  flyway:
    enabled: true
    baseline-on-migrate: true
```

## jpa.yml
```yml
spring:
  jpa:
    hibernate:
      ddl-auto: validate
```

sql script path : main/resources/db/migration
