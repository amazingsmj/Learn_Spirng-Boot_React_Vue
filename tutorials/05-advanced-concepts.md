# Tutoriel 5 : Concepts Avancés - De Développeur à Expert

## Table des matières
1. [Architecture Hexagonale](#hexagonal-architecture)
2. [Domain-Driven Design (DDD)](#ddd)
3. [Microservices et Communication](#microservices)
4. [Docker et Containerisation](#docker)
5. [CI/CD et DevOps](#cicd)
6. [Monitoring et Observabilité](#monitoring)
7. [Performance et Scalabilité](#performance)
8. [Sécurité Avancée](#security)
9. [Tests Avancés](#testing)
10. [Exercices pratiques](#exercices)

## Architecture Hexagonale {#hexagonal-architecture}

### Qu'est-ce que l'Architecture Hexagonale ?

L'architecture hexagonale (Ports & Adapters) sépare la logique métier des détails techniques :

```
┌─────────────────────────────────────────────────────────┐
│                    Application Core                      │
│  ┌─────────────────┐  ┌─────────────────┐              │
│  │   Domain        │  │   Use Cases     │              │
│  │   (Entities)    │  │   (Services)    │              │
│  └─────────────────┘  └─────────────────┘              │
│           │                      │                     │
│  ┌─────────────────────────────────────────────────────┐ │
│  │              Ports (Interfaces)                      │ │
│  └─────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────┘
           │                      │
┌─────────────────┐    ┌─────────────────┐
│   Adapters      │    │   Adapters       │
│   (Driving)     │    │   (Driven)       │
│   - REST API    │    │   - Database     │
│   - Web UI      │    │   - External API │
└─────────────────┘    └─────────────────┘
```

### Implémentation dans votre projet

#### 1. Domain Layer

```java
// domain/entity/Recipe.java
@Entity
public class Recipe {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    private String title;
    private String description;
    private String ingredients;
    private String cuisine;
    private Integer cookingTime;
    
    // Business logic methods
    public boolean isVegetarian() {
        return !ingredients.toLowerCase().contains("meat") && 
               !ingredients.toLowerCase().contains("fish");
    }
    
    public boolean isQuickRecipe() {
        return cookingTime <= 30;
    }
}
```

#### 2. Ports (Interfaces)

```java
// domain/port/RecipeRepositoryPort.java
public interface RecipeRepositoryPort {
    List<Recipe> findAll();
    Optional<Recipe> findById(Long id);
    Recipe save(Recipe recipe);
    void deleteById(Long id);
    List<Recipe> findByCuisine(String cuisine);
}

// domain/port/RecipeServicePort.java
public interface RecipeServicePort {
    List<Recipe> getAllRecipes();
    Optional<Recipe> getRecipeById(Long id);
    Recipe createRecipe(Recipe recipe);
    Recipe updateRecipe(Long id, Recipe recipe);
    void deleteRecipe(Long id);
    List<Recipe> searchRecipes(String query);
}
```

#### 3. Use Cases (Application Services)

```java
// application/usecase/RecipeUseCase.java
@Service
@Transactional
public class RecipeUseCase implements RecipeServicePort {
    
    private final RecipeRepositoryPort recipeRepository;
    private final RecipeValidator recipeValidator;
    
    public RecipeUseCase(RecipeRepositoryPort recipeRepository, 
                         RecipeValidator recipeValidator) {
        this.recipeRepository = recipeRepository;
        this.recipeValidator = recipeValidator;
    }
    
    @Override
    public List<Recipe> getAllRecipes() {
        return recipeRepository.findAll();
    }
    
    @Override
    public Recipe createRecipe(Recipe recipe) {
        recipeValidator.validate(recipe);
        return recipeRepository.save(recipe);
    }
    
    @Override
    public List<Recipe> searchRecipes(String query) {
        return recipeRepository.findAll().stream()
            .filter(recipe -> recipe.getTitle().toLowerCase().contains(query.toLowerCase()) ||
                            recipe.getIngredients().toLowerCase().contains(query.toLowerCase()))
            .collect(Collectors.toList());
    }
}
```

#### 4. Adapters

```java
// infrastructure/adapter/RecipeRepositoryAdapter.java
@Repository
public class RecipeRepositoryAdapter implements RecipeRepositoryPort {
    
    private final JpaRecipeRepository jpaRepository;
    
    public RecipeRepositoryAdapter(JpaRecipeRepository jpaRepository) {
        this.jpaRepository = jpaRepository;
    }
    
    @Override
    public List<Recipe> findAll() {
        return jpaRepository.findAll();
    }
    
    @Override
    public Optional<Recipe> findById(Long id) {
        return jpaRepository.findById(id);
    }
    
    @Override
    public Recipe save(Recipe recipe) {
        return jpaRepository.save(recipe);
    }
    
    @Override
    public void deleteById(Long id) {
        jpaRepository.deleteById(id);
    }
    
    @Override
    public List<Recipe> findByCuisine(String cuisine) {
        return jpaRepository.findByCuisine(cuisine);
    }
}
```

## Domain-Driven Design (DDD) {#ddd}

### Concepts DDD

#### 1. Bounded Contexts

```java
// user-context/domain/User.java
@Entity
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    private String username;
    private String email;
    private String password;
    private UserRole role;
    
    // Domain methods
    public boolean canAccessRecipe(Recipe recipe) {
        return role == UserRole.ADMIN || 
               (role == UserRole.USER && recipe.isPublic());
    }
    
    public void changePassword(String newPassword) {
        if (newPassword.length() < 6) {
            throw new IllegalArgumentException("Password too short");
        }
        this.password = newPassword;
    }
}

// recipe-context/domain/Recipe.java
@Entity
public class Recipe {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    private String title;
    private String description;
    private String ingredients;
    private String cuisine;
    private Integer cookingTime;
    private boolean isPublic;
    private Long authorId;
    
    // Domain methods
    public boolean isPublic() {
        return isPublic;
    }
    
    public void makePublic() {
        this.isPublic = true;
    }
    
    public void makePrivate() {
        this.isPublic = false;
    }
}
```

#### 2. Value Objects

```java
// domain/valueobject/Email.java
public class Email {
    private final String value;
    
    public Email(String email) {
        if (!isValid(email)) {
            throw new IllegalArgumentException("Invalid email format");
        }
        this.value = email;
    }
    
    private boolean isValid(String email) {
        return email != null && email.contains("@") && email.contains(".");
    }
    
    public String getValue() {
        return value;
    }
    
    @Override
    public boolean equals(Object obj) {
        if (this == obj) return true;
        if (obj == null || getClass() != obj.getClass()) return false;
        Email email = (Email) obj;
        return Objects.equals(value, email.value);
    }
    
    @Override
    public int hashCode() {
        return Objects.hash(value);
    }
}
```

#### 3. Aggregates

```java
// domain/aggregate/RecipeAggregate.java
public class RecipeAggregate {
    private Recipe recipe;
    private List<RecipeComment> comments;
    private List<RecipeRating> ratings;
    
    public RecipeAggregate(Recipe recipe) {
        this.recipe = recipe;
        this.comments = new ArrayList<>();
        this.ratings = new ArrayList<>();
    }
    
    public void addComment(String comment, Long userId) {
        RecipeComment newComment = new RecipeComment(comment, userId, recipe.getId());
        comments.add(newComment);
    }
    
    public void addRating(int rating, Long userId) {
        RecipeRating newRating = new RecipeRating(rating, userId, recipe.getId());
        ratings.add(newRating);
    }
    
    public double getAverageRating() {
        return ratings.stream()
            .mapToInt(RecipeRating::getRating)
            .average()
            .orElse(0.0);
    }
    
    public Recipe getRecipe() {
        return recipe;
    }
}
```

## Microservices et Communication {#microservices}

### Architecture Microservices

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   API Gateway   │    │   User Service  │    │ Recipe Service  │
│   (Spring Cloud │    │   (Spring Boot) │    │ (Spring Boot)   │
│    Gateway)     │    │                 │    │                 │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         └───────────────────────┼───────────────────────┘
                                │
                    ┌─────────────────┐
                    │   Database      │
                    │   (Per Service) │
                    └─────────────────┘
```

### Service Discovery

```yaml
# application.yml pour User Service
spring:
  application:
    name: user-service
  cloud:
    consul:
      host: localhost
      port: 8500
      discovery:
        service-name: ${spring.application.name}
        health-check-path: /actuator/health
        health-check-interval: 15s
```

### API Gateway Configuration

```java
// gateway/GatewayConfig.java
@Configuration
public class GatewayConfig {
    
    @Bean
    public RouteLocator customRouteLocator(RouteLocatorBuilder builder) {
        return builder.routes()
            .route("user-service", r -> r.path("/api/users/**")
                .uri("lb://user-service"))
            .route("recipe-service", r -> r.path("/api/recipes/**")
                .uri("lb://recipe-service"))
            .route("auth-service", r -> r.path("/api/auth/**")
                .uri("lb://auth-service"))
            .build();
    }
    
    @Bean
    public GlobalFilter customGlobalFilter() {
        return (exchange, chain) -> {
            ServerHttpRequest request = exchange.getRequest();
            // Logging, authentication, etc.
            return chain.filter(exchange);
        };
    }
}
```

### Inter-Service Communication

```java
// service/RecipeServiceClient.java
@Component
public class RecipeServiceClient {
    
    private final WebClient webClient;
    
    public RecipeServiceClient(WebClient.Builder webClientBuilder) {
        this.webClient = webClientBuilder
            .baseUrl("http://recipe-service")
            .build();
    }
    
    public Mono<List<Recipe>> getUserRecipes(Long userId) {
        return webClient.get()
            .uri("/api/recipes/user/{userId}", userId)
            .retrieve()
            .bodyToFlux(Recipe.class)
            .collectList();
    }
    
    public Mono<Recipe> createRecipe(Recipe recipe) {
        return webClient.post()
            .uri("/api/recipes")
            .bodyValue(recipe)
            .retrieve()
            .bodyToMono(Recipe.class);
    }
}
```

## Docker et Containerisation {#docker}

### Dockerfile pour Spring Boot

```dockerfile
# Dockerfile
FROM openjdk:17-jdk-slim

WORKDIR /app

# Copy Maven files
COPY pom.xml .
COPY mvnw .
COPY .mvn .mvn

# Download dependencies
RUN ./mvnw dependency:go-offline -B

# Copy source code
COPY src src

# Build application
RUN ./mvnw clean package -DskipTests

# Create non-root user
RUN addgroup --system spring && adduser --system spring --ingroup spring
USER spring:spring

# Expose port
EXPOSE 8080

# Run application
CMD ["java", "-jar", "target/recipe-api-0.0.1-SNAPSHOT.jar"]
```

### Docker Compose

```yaml
# docker-compose.yml
version: '3.8'

services:
  mysql:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: rootpassword
      MYSQL_DATABASE: recipe_demo
      MYSQL_USER: dbuser
      MYSQL_PASSWORD: dbpassword
    ports:
      - "3306:3306"
    volumes:
      - mysql_data:/var/lib/mysql

  backend:
    build: ./backend
    ports:
      - "8080:8080"
    environment:
      SPRING_DATASOURCE_URL: jdbc:mysql://mysql:3306/recipe_demo
      SPRING_DATASOURCE_USERNAME: dbuser
      SPRING_DATASOURCE_PASSWORD: dbpassword
    depends_on:
      - mysql
    volumes:
      - ./backend:/app

  frontend:
    build: ./frontend
    ports:
      - "3000:3000"
    environment:
      VITE_API_URL: http://localhost:8080/api
    volumes:
      - ./frontend:/app
      - /app/node_modules

volumes:
  mysql_data:
```

### Multi-stage Dockerfile

```dockerfile
# Multi-stage build for React app
FROM node:18-alpine AS builder

WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=builder /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/nginx.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

## CI/CD et DevOps {#cicd}

### GitHub Actions Workflow

```yaml
# .github/workflows/ci-cd.yml
name: CI/CD Pipeline

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest
    
    services:
      mysql:
        image: mysql:8.0
        env:
          MYSQL_ROOT_PASSWORD: root
          MYSQL_DATABASE: testdb
        options: >-
          --health-cmd="mysqladmin ping"
          --health-interval=10s
          --health-timeout=5s
          --health-retries=3

    steps:
    - uses: actions/checkout@v3
    
    - name: Set up JDK 17
      uses: actions/setup-java@v3
      with:
        java-version: '17'
        distribution: 'temurin'
    
    - name: Cache Maven dependencies
      uses: actions/cache@v3
      with:
        path: ~/.m2
        key: ${{ runner.os }}-m2-${{ hashFiles('**/pom.xml') }}
    
    - name: Run tests
      run: ./mvnw clean test
      env:
        SPRING_DATASOURCE_URL: jdbc:mysql://localhost:3306/testdb
        SPRING_DATASOURCE_USERNAME: root
        SPRING_DATASOURCE_PASSWORD: root

  build:
    needs: test
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Set up JDK 17
      uses: actions/setup-java@v3
      with:
        java-version: '17'
        distribution: 'temurin'
    
    - name: Build with Maven
      run: ./mvnw clean package -DskipTests
    
    - name: Build Docker image
      run: docker build -t recipe-app:${{ github.sha }} .
    
    - name: Push to registry
      run: |
        echo ${{ secrets.DOCKER_PASSWORD }} | docker login -u ${{ secrets.DOCKER_USERNAME }} --password-stdin
        docker push recipe-app:${{ github.sha }}

  deploy:
    needs: build
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    
    steps:
    - name: Deploy to production
      run: |
        # Deployment logic here
        echo "Deploying to production..."
```

### Infrastructure as Code (Terraform)

```hcl
# terraform/main.tf
provider "aws" {
  region = "us-west-2"
}

resource "aws_ecs_cluster" "main" {
  name = "recipe-app-cluster"
}

resource "aws_ecs_service" "backend" {
  name            = "backend-service"
  cluster         = aws_ecs_cluster.main.id
  task_definition = aws_ecs_task_definition.backend.arn
  desired_count   = 2

  load_balancer {
    target_group_arn = aws_lb_target_group.backend.arn
    container_name   = "backend"
    container_port   = 8080
  }
}

resource "aws_ecs_task_definition" "backend" {
  family                   = "backend"
  network_mode             = "awsvpc"
  requires_compatibilities = ["FARGATE"]
  cpu                      = 256
  memory                   = 512
  execution_role_arn       = aws_iam_role.ecs_execution_role.arn

  container_definitions = jsonencode([
    {
      name  = "backend"
      image = "recipe-app:latest"
      portMappings = [
        {
          containerPort = 8080
          hostPort      = 8080
        }
      ]
      environment = [
        {
          name  = "SPRING_PROFILES_ACTIVE"
          value = "production"
        }
      ]
    }
  ])
}
```

## Monitoring et Observabilité {#monitoring}

### Application Metrics

```java
// configuration/MetricsConfig.java
@Configuration
@EnableMetrics
public class MetricsConfig {
    
    @Bean
    public MeterRegistry meterRegistry() {
        return new SimpleMeterRegistry();
    }
    
    @Bean
    public TimedAspect timedAspect(MeterRegistry registry) {
        return new TimedAspect(registry);
    }
}

// service/RecipeService.java
@Service
public class RecipeService {
    
    private final MeterRegistry meterRegistry;
    private final Counter recipeCounter;
    private final Timer recipeTimer;
    
    public RecipeService(MeterRegistry meterRegistry) {
        this.meterRegistry = meterRegistry;
        this.recipeCounter = Counter.builder("recipes.created")
            .description("Number of recipes created")
            .register(meterRegistry);
        this.recipeTimer = Timer.builder("recipes.operation.duration")
            .description("Recipe operation duration")
            .register(meterRegistry);
    }
    
    @Timed(name = "recipes.get.all", description = "Time taken to get all recipes")
    public List<Recipe> getAllRecipes() {
        return Timer.Sample.start(meterRegistry)
            .stop(recipeTimer)
            .recordCallable(() -> {
                // Business logic
                return recipeRepository.findAll();
            });
    }
    
    public Recipe createRecipe(Recipe recipe) {
        Recipe savedRecipe = recipeRepository.save(recipe);
        recipeCounter.increment();
        return savedRecipe;
    }
}
```

### Health Checks

```java
// health/CustomHealthIndicator.java
@Component
public class CustomHealthIndicator implements HealthIndicator {
    
    private final RecipeRepository recipeRepository;
    
    public CustomHealthIndicator(RecipeRepository recipeRepository) {
        this.recipeRepository = recipeRepository;
    }
    
    @Override
    public Health health() {
        try {
            long recipeCount = recipeRepository.count();
            return Health.up()
                .withDetail("recipeCount", recipeCount)
                .withDetail("status", "Database connection OK")
                .build();
        } catch (Exception e) {
            return Health.down()
                .withDetail("error", e.getMessage())
                .build();
        }
    }
}
```

### Logging Configuration

```xml
<!-- logback-spring.xml -->
<configuration>
    <appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <pattern>%d{HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>
        </encoder>
    </appender>
    
    <appender name="FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>logs/application.log</file>
        <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
            <fileNamePattern>logs/application.%d{yyyy-MM-dd}.log</fileNamePattern>
            <maxHistory>30</maxHistory>
        </rollingPolicy>
        <encoder>
            <pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>
        </encoder>
    </appender>
    
    <logger name="com.cwa.recipedemo" level="DEBUG"/>
    <logger name="org.springframework.security" level="DEBUG"/>
    
    <root level="INFO">
        <appender-ref ref="STDOUT"/>
        <appender-ref ref="FILE"/>
    </root>
</configuration>
```

## Performance et Scalabilité {#performance}

### Caching Strategy

```java
// configuration/CacheConfig.java
@Configuration
@EnableCaching
public class CacheConfig {
    
    @Bean
    public CacheManager cacheManager() {
        CaffeineCacheManager cacheManager = new CaffeineCacheManager();
        cacheManager.setCaffeine(Caffeine.newBuilder()
            .maximumSize(1000)
            .expireAfterWrite(10, TimeUnit.MINUTES)
            .recordStats());
        return cacheManager;
    }
}

// service/RecipeService.java
@Service
public class RecipeService {
    
    @Cacheable(value = "recipes", key = "#id")
    public Optional<Recipe> findById(Long id) {
        return recipeRepository.findById(id);
    }
    
    @CacheEvict(value = "recipes", key = "#recipe.id")
    public Recipe updateRecipe(Recipe recipe) {
        return recipeRepository.save(recipe);
    }
    
    @CacheEvict(value = "recipes", allEntries = true)
    public void clearCache() {
        // Cache cleared
    }
}
```

### Database Optimization

```java
// repository/RecipeRepository.java
@Repository
public interface RecipeRepository extends JpaRepository<Recipe, Long> {
    
    @Query("SELECT r FROM Recipe r WHERE r.cuisine = :cuisine")
    @QueryHints(@QueryHint(name = "org.hibernate.cacheable", value = "true"))
    List<Recipe> findByCuisine(@Param("cuisine") String cuisine);
    
    @Query("SELECT r FROM Recipe r WHERE r.cookingTime <= :maxTime")
    List<Recipe> findByCookingTimeLessThanEqual(@Param("maxTime") Integer maxTime);
    
    @Query("SELECT r FROM Recipe r WHERE r.title LIKE %:title% OR r.ingredients LIKE %:ingredients%")
    List<Recipe> searchRecipes(@Param("title") String title, @Param("ingredients") String ingredients);
    
    @Modifying
    @Query("UPDATE Recipe r SET r.cookingTime = :cookingTime WHERE r.id = :id")
    int updateCookingTime(@Param("id") Long id, @Param("cookingTime") Integer cookingTime);
}
```

### Async Processing

```java
// configuration/AsyncConfig.java
@Configuration
@EnableAsync
public class AsyncConfig {
    
    @Bean(name = "taskExecutor")
    public Executor taskExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(2);
        executor.setMaxPoolSize(5);
        executor.setQueueCapacity(100);
        executor.setThreadNamePrefix("Async-");
        executor.initialize();
        return executor;
    }
}

// service/NotificationService.java
@Service
public class NotificationService {
    
    @Async("taskExecutor")
    public CompletableFuture<Void> sendEmail(String email, String subject, String content) {
        // Email sending logic
        return CompletableFuture.completedFuture(null);
    }
    
    @Async
    public void logUserActivity(Long userId, String activity) {
        // Logging logic
    }
}
```

## Sécurité Avancée {#security}

### OAuth2 et JWT Avancé

```java
// configuration/OAuth2Config.java
@Configuration
@EnableAuthorizationServer
public class OAuth2Config extends AuthorizationServerConfigurerAdapter {
    
    @Override
    public void configure(ClientDetailsServiceConfigurer clients) throws Exception {
        clients.inMemory()
            .withClient("recipe-app")
            .secret(passwordEncoder().encode("secret"))
            .authorizedGrantTypes("authorization_code", "refresh_token", "password")
            .scopes("read", "write")
            .redirectUris("http://localhost:3000/callback")
            .accessTokenValiditySeconds(3600)
            .refreshTokenValiditySeconds(86400);
    }
    
    @Override
    public void configure(AuthorizationServerEndpointsConfigurer endpoints) {
        endpoints.tokenStore(tokenStore())
                .accessTokenConverter(accessTokenConverter())
                .authenticationManager(authenticationManager);
    }
}
```

### Rate Limiting

```java
// filter/RateLimitingFilter.java
@Component
public class RateLimitingFilter implements Filter {
    
    private final RedisTemplate<String, String> redisTemplate;
    private final int maxRequests = 100;
    private final int windowSize = 3600; // 1 hour
    
    @Override
    public void doFilter(ServletRequest request, ServletResponse response, 
                        FilterChain chain) throws IOException, ServletException {
        
        HttpServletRequest httpRequest = (HttpServletRequest) request;
        String clientIp = getClientIpAddress(httpRequest);
        
        if (isRateLimited(clientIp)) {
            HttpServletResponse httpResponse = (HttpServletResponse) response;
            httpResponse.setStatus(HttpStatus.TOO_MANY_REQUESTS.value());
            httpResponse.getWriter().write("Rate limit exceeded");
            return;
        }
        
        chain.doFilter(request, response);
    }
    
    private boolean isRateLimited(String clientIp) {
        String key = "rate_limit:" + clientIp;
        String count = redisTemplate.opsForValue().get(key);
        
        if (count == null) {
            redisTemplate.opsForValue().set(key, "1", windowSize, TimeUnit.SECONDS);
            return false;
        }
        
        int currentCount = Integer.parseInt(count);
        if (currentCount >= maxRequests) {
            return true;
        }
        
        redisTemplate.opsForValue().increment(key);
        return false;
    }
}
```

## Tests Avancés {#testing}

### Tests d'Intégration

```java
// test/RecipeIntegrationTest.java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@Testcontainers
class RecipeIntegrationTest {
    
    @Container
    static MySQLContainer<?> mysql = new MySQLContainer<>("mysql:8.0")
            .withDatabaseName("testdb")
            .withUsername("test")
            .withPassword("test");
    
    @Autowired
    private TestRestTemplate restTemplate;
    
    @Autowired
    private RecipeRepository recipeRepository;
    
    @DynamicPropertySource
    static void configureProperties(DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url", mysql::getJdbcUrl);
        registry.add("spring.datasource.username", mysql::getUsername);
        registry.add("spring.datasource.password", mysql::getPassword);
    }
    
    @Test
    void shouldCreateRecipe() {
        Recipe recipe = new Recipe();
        recipe.setTitle("Test Recipe");
        recipe.setDescription("Test Description");
        
        ResponseEntity<Recipe> response = restTemplate.postForEntity(
            "/api/recipes", recipe, Recipe.class);
        
        assertThat(response.getStatusCode()).isEqualTo(HttpStatus.CREATED);
        assertThat(response.getBody().getTitle()).isEqualTo("Test Recipe");
    }
}
```

### Tests de Performance

```java
// test/PerformanceTest.java
@SpringBootTest
class PerformanceTest {
    
    @Autowired
    private RecipeService recipeService;
    
    @Test
    void shouldHandleConcurrentRequests() throws InterruptedException {
        int numberOfThreads = 100;
        CountDownLatch latch = new CountDownLatch(numberOfThreads);
        List<CompletableFuture<Void>> futures = new ArrayList<>();
        
        for (int i = 0; i < numberOfThreads; i++) {
            CompletableFuture<Void> future = CompletableFuture.runAsync(() -> {
                try {
                    recipeService.getAllRecipes();
                } finally {
                    latch.countDown();
                }
            });
            futures.add(future);
        }
        
        boolean completed = latch.await(30, TimeUnit.SECONDS);
        assertThat(completed).isTrue();
        
        // Verify all futures completed successfully
        CompletableFuture.allOf(futures.toArray(new CompletableFuture[0])).join();
    }
}
```

## Exercices pratiques {#exercices}

### Exercice 1 : Implémenter l'Architecture Hexagonale

1. **Refactorisez** votre projet selon l'architecture hexagonale
2. **Séparez** la logique métier des détails techniques
3. **Testez** l'indépendance des couches

### Exercice 2 : Ajouter le Monitoring

1. **Intégrez** Micrometer et Prometheus
2. **Ajoutez** des métriques personnalisées
3. **Configurez** Grafana pour visualiser les métriques

### Exercice 3 : Optimiser les Performances

1. **Implémentez** le caching avec Redis
2. **Ajoutez** la pagination optimisée
3. **Testez** les performances avec JMeter

### Exercice 4 : Sécuriser l'Application

1. **Ajoutez** OAuth2 avec Google
2. **Implémentez** le rate limiting
3. **Configurez** HTTPS en production

## Points clés à retenir

1. **Architecture** : Hexagonale et DDD pour la maintenabilité
2. **Microservices** : Pour la scalabilité horizontale
3. **Containerisation** : Docker pour la portabilité
4. **CI/CD** : Automatisation du déploiement
5. **Monitoring** : Observabilité complète
6. **Performance** : Optimisation et caching
7. **Sécurité** : Protection multicouche
8. **Tests** : Couverture complète

## Prochaines étapes

Pour devenir un expert fullstack, continuez avec :
- **Cloud Native** : Kubernetes, Service Mesh
- **Event-Driven Architecture** : Apache Kafka, Event Sourcing
- **Machine Learning** : Intégration IA/ML
- **Blockchain** : Web3 et smart contracts
- **Mobile** : React Native, Flutter

---

**Félicitations !** Vous avez maintenant toutes les connaissances pour devenir un expert fullstack Spring Boot + React + Vite. Continuez à pratiquer et à explorer de nouvelles technologies !
