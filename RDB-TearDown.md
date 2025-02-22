```java
@TestComponent
public class TearDownExecutor implements InitializingBean {

    @PersistenceContext
    private EntityManager entityManager;
    private List<String> tableNames;

    @Override
    public void afterPropertiesSet() {
        tableNames = entityManager.getMetamodel()
            .getEntities()
            .stream()
            .filter(e -> e.getJavaType().getAnnotation(Entity.class) != null)
            .map(e -> {
                Table tableAnnotation = e.getJavaType().getAnnotation(Table.class);
                return (tableAnnotation != null) ? tableAnnotation.name()
                    : convertToLowerUnderscore(e.getName());
            })
            .collect(Collectors.toList());
    }

    @Transactional
    public void execute() {
        entityManager.flush();
        entityManager.createNativeQuery("SET REFERENTIAL_INTEGRITY FALSE").executeUpdate();

        tableNames.forEach(tableName ->
            entityManager.createNativeQuery("TRUNCATE TABLE " + tableName).executeUpdate()
        );

        entityManager.createNativeQuery("SET REFERENTIAL_INTEGRITY TRUE").executeUpdate();
    }

    private String convertToLowerUnderscore(String camelCase) {
        return camelCase.replaceAll("([a-z])([A-Z])", "$1_$2").toLowerCase();
    }
```

```java
@Import(TearDownExecutor.class)
@SpringBootTest
public abstract class IntegrationTestBase extends BaseTest {

    @Autowired
    private TearDownExecutor tearDownExecutor;

    @AfterEach
    void tearDown() {
        tearDownExecutor.execute();
    }
}
```

```java
@ActiveProfiles("test")
@TestConstructor(autowireMode = TestConstructor.AutowireMode.ALL)
public abstract class BaseTest {
}
```