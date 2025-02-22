```kotlin
dependencies {
    testImplementation("org.testcontainers:testcontainers:1.20.4")
    testImplementation("org.testcontainers:junit-jupiter:1.20.4")
}
```

```java
public class PostgresTestContainersExtension implements BeforeAllCallback {
    private static final String POSTGRES_IMAGE = "postgres:16.4";
    private static final int POSTGRES_PORT = 5432;
    private static final GenericContainer<?> POSTGRES_CONTAINER = new GenericContainer<>(POSTGRES_IMAGE)
	.withExposedPorts(POSTGRES_PORT)
	.withEnv("POSTGRES_USER", "board")
	.withEnv("POSTGRES_PASSWORD", "board")
	.withEnv("POSTGRES_DB", "board")
	.withReuse(true);

    static {
	POSTGRES_CONTAINER.start();
    }

    @Override
    public void beforeAll(ExtensionContext context) {
	String datasourceUrl = "jdbc:postgresql://%s:%d/test".formatted(
		POSTGRES_CONTAINER.getHost(),
		POSTGRES_CONTAINER.getMappedPort(POSTGRES_PORT)
	);

	System.setProperty("spring.datasource.url", datasourceUrl);
	System.setProperty("spring.datasource.username", "board");
	System.setProperty("spring.datasource.password", "board");
    }
}
```

```java
@ExtendWith(PostgresTestContainersExtension.class)
public abstract class PostgresTestContainersTestBase {

}
```