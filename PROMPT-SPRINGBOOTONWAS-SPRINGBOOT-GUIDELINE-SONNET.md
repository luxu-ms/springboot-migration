# Code Migration Prompt: SpringBoot on WebSphere Application Server → SpringBoot Standalone

## Migration Request

Migrate this codebase from **SpringBoot on WebSphere Application Server (WAS)** to **SpringBoot standalone**, focusing **exclusively** on code-level changes required for successful compilation and execution with an embedded servlet container.

## Scope

- ✅ Convert WAR packaging to executable JAR packaging
- ✅ Remove `SpringBootServletInitializer` extension and replace with standalone main class
- ✅ Replace WAS-provided/JNDI-based resources (DataSource, JMS, etc.) with Spring Boot auto-configured equivalents
- ✅ Remove WAS-specific deployment descriptors and IBM proprietary configuration files
- ✅ Replace IBM-specific API usages with standard Spring/Java equivalents
- ✅ Migrate WAS-managed security to Spring Security or application-level configuration
- ✅ Update `pom.xml` / `build.gradle` dependency management
- ✅ Update configuration files (`application.properties` / `application.yml`)
- ❌ No infrastructure setup (assumed to be handled separately)
- ❌ No testing beyond compilation and startup verification
- ❌ No deployment pipeline changes

## Success Criteria

1. Codebase compiles successfully as a standalone Spring Boot application
2. Application starts with embedded Tomcat (or Jetty/Undertow) without WAS
3. All WAS-specific dependencies, APIs, and JNDI lookups are removed or replaced
4. All WAS deployment descriptors are removed or migrated to Spring Boot configuration
5. All migration tasks are tracked and completed

## Execution Process

1. Analyze the codebase to identify all WAS-specific usages across:
   - `pom.xml` / `build.gradle` (packaging, dependencies, plugins)
   - Application entry point class (WAR initializer)
   - JNDI lookups for DataSource, JMS, mail, or other resources
   - IBM-specific API imports (`com.ibm.*`)
   - WAS deployment descriptors (`ibm-web-bnd.xml`, `ibm-web-ext.xml`, `ibm-application-bnd.xml`, `server.xml`)
   - Security configuration tied to WAS
   - Transaction configuration using WAS JTA
   - Logging configuration using WAS-specific appenders
2. Create a `progress.md` file to track changes with checkmarks
3. Execute migration tasks in this order:
   a. Update build files (packaging, dependencies, plugins)
   b. Convert application entry point
   c. Replace JNDI DataSource with Spring Boot datasource properties
   d. Replace JNDI JMS with Spring Boot JMS auto-configuration
   e. Replace or remove IBM-specific APIs
   f. Remove WAS deployment descriptors
   g. Migrate security configuration
   h. Migrate transaction configuration
   i. Migrate logging configuration
   j. Update remaining configuration properties
4. Verify compilation after each major step is REQUIRED
5. Verify startup (`java -jar`) after all steps complete
6. Mark tasks as completed: [ ] → [✓]
7. Continue until all tasks are complete and the application starts successfully

## Migration Details

### 1. Build File Changes (`pom.xml`)

**Change packaging from WAR to JAR:**
```xml
<!-- BEFORE -->
<packaging>war</packaging>

<!-- AFTER -->
<packaging>jar</packaging>
```

**Remove `provided` scope on servlet API / embedded container:**
```xml
<!-- REMOVE these WAS-provided dependencies entirely -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-tomcat</artifactId>
    <scope>provided</scope>   <!-- REMOVE: WAS provided this; now embed it -->
</dependency>

<dependency>
    <groupId>javax.servlet</groupId>
    <artifactId>javax.servlet-api</artifactId>
    <scope>provided</scope>   <!-- REMOVE -->
</dependency>
```

**Add Spring Boot Maven plugin for executable JAR (if missing):**
```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-maven-plugin</artifactId>
        </plugin>
    </plugins>
</build>
```

**Remove WAS-specific Maven plugins (e.g., `was6-maven-plugin`, `websphere-maven-plugin`).**

**Remove IBM-specific dependencies:**
```xml
<!-- REMOVE any of these WAS runtime dependencies -->
<!-- com.ibm.ws.*, com.ibm.websphere.*, wasce, etc. -->
```

### 2. Application Entry Point

**Convert WAR initializer to standalone main class:**
```java
// BEFORE — extends SpringBootServletInitializer for WAS WAR deployment
@SpringBootApplication
public class MyApplication extends SpringBootServletInitializer {

    @Override
    protected SpringApplicationBuilder configure(SpringApplicationBuilder builder) {
        return builder.sources(MyApplication.class);
    }

    public static void main(String[] args) {
        SpringApplication.run(MyApplication.class, args);
    }
}

// AFTER — plain standalone main class
@SpringBootApplication
public class MyApplication {

    public static void main(String[] args) {
        SpringApplication.run(MyApplication.class, args);
    }
}
```

Remove the import:
```java
// REMOVE
import org.springframework.boot.web.servlet.support.SpringBootServletInitializer;
```

### 3. DataSource: JNDI → Spring Boot Auto-Configuration

**Replace JNDI DataSource bean with `application.properties` configuration:**
```java
// BEFORE — JNDI lookup in @Configuration class
@Bean
public DataSource dataSource() throws NamingException {
    JndiDataSourceLookup lookup = new JndiDataSourceLookup();
    return lookup.getDataSource("jdbc/myDataSource");
    // or: (DataSource) new InitialContext().lookup("java:comp/env/jdbc/myDataSource");
}

// AFTER — remove the @Bean method entirely; Spring Boot auto-configures from properties
```

**Add to `application.properties` (or `application.yml`):**
```properties
# application.properties
spring.datasource.url=jdbc:your_db://host:port/dbname
spring.datasource.username=your_user
spring.datasource.password=your_password
spring.datasource.driver-class-name=your.Driver

# Connection pool (HikariCP is the Spring Boot default)
spring.datasource.hikari.maximum-pool-size=10
spring.datasource.hikari.minimum-idle=2
```

If the existing code uses Spring Data JPA or Hibernate, also set:
```properties
spring.jpa.hibernate.ddl-auto=validate
spring.jpa.show-sql=false
```

### 4. JMS: JNDI → Spring Boot Auto-Configuration

```java
// BEFORE — JNDI JMS lookups
@Bean
public ConnectionFactory connectionFactory() throws NamingException {
    return (ConnectionFactory) new InitialContext().lookup("jms/myConnectionFactory");
}

// AFTER — remove; configure via properties
```

```properties
# For IBM MQ (if applicable):
ibm.mq.queue-manager=QM1
ibm.mq.channel=DEV.APP.SVRCONN
ibm.mq.conn-name=localhost(1414)
ibm.mq.user=app
ibm.mq.password=passw0rd

# For ActiveMQ (if switching broker):
spring.activemq.broker-url=tcp://localhost:61616
```

### 5. Remove IBM-Specific APIs

Search for and replace all `com.ibm.*` imports:

| WAS / IBM API | Spring Boot Replacement |
|---|---|
| `com.ibm.websphere.security.*` | Spring Security (`org.springframework.security.*`) |
| `com.ibm.websphere.runtime.CustomService` | Standard Spring `@Bean` / `ApplicationListener` |
| `com.ibm.websphere.naming.*` | Remove JNDI lookups; use Spring injection |
| `com.ibm.ws.util.ThreadPool` | `org.springframework.scheduling.concurrent.ThreadPoolTaskExecutor` |
| `com.ibm.websphere.management.*` | Spring Boot Actuator (`spring-boot-starter-actuator`) |
| `com.ibm.websphere.asynchbeans.*` | Spring `@Async` with `ThreadPoolTaskExecutor` |
| `com.ibm.websphere.cache.*` | Spring Cache (`spring-boot-starter-cache`) |

### 6. Remove WAS Deployment Descriptors

Delete or decommission the following WAS-specific files (they are invalid outside WAS):
- `src/main/webapp/WEB-INF/ibm-web-bnd.xml`
- `src/main/webapp/WEB-INF/ibm-web-ext.xml`
- `META-INF/ibm-application-bnd.xml`
- `META-INF/ibm-application-ext.xml`
- `META-INF/was.policy`
- Any `server.xml` inside the project targeting WAS Liberty

If `web.xml` is present and only contains Servlet 3.0+ boilerplate (filters, listeners already covered by Spring Boot auto-configuration), it can be removed. Retain only entries that provide behavior not covered by Spring Boot auto-configuration.

### 7. Security Configuration

**Replace WAS container-managed security with Spring Security:**
```java
// AFTER — Spring Security configuration
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/public/**").permitAll()
                .anyRequest().authenticated()
            )
            .formLogin(Customizer.withDefaults());
        return http.build();
    }
}
```

Move any LDAP/JAAS configuration from WAS console settings into `application.properties`:
```properties
spring.ldap.urls=ldap://ldap.example.com:389
spring.ldap.base=dc=example,dc=com
spring.ldap.username=cn=admin,dc=example,dc=com
spring.ldap.password=secret
```

### 8. Transaction Configuration

WAS JTA transactions (`javax.transaction.UserTransaction` via JNDI) must be replaced:

```java
// BEFORE — WAS JTA
UserTransaction ut = (UserTransaction) new InitialContext().lookup("java:comp/UserTransaction");
ut.begin();
// ... work ...
ut.commit();

// AFTER — Spring declarative transactions
@Service
public class MyService {
    @Transactional
    public void doWork() {
        // ... work ...
    }
}
```

Ensure `spring-boot-starter-data-jpa` or `spring-boot-starter-jdbc` is on the classpath to activate transaction management auto-configuration.

### 9. Logging Configuration

Remove WAS-specific `WsLevel` or IBM logging API usages:
```java
// BEFORE
import com.ibm.ejs.ras.Tr;
import com.ibm.ejs.ras.TraceComponent;
private static final TraceComponent tc = Tr.register(MyClass.class);
Tr.debug(tc, "message");

// AFTER — use SLF4J (Spring Boot default)
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
private static final Logger log = LoggerFactory.getLogger(MyClass.class);
log.debug("message");
```

Configure `logback-spring.xml` or `application.properties` for log levels:
```properties
logging.level.root=INFO
logging.level.com.yourpackage=DEBUG
logging.file.name=logs/app.log
```

### 10. Server and Context Path Configuration

Replace WAS context root settings with Spring Boot properties:
```properties
server.port=8080
server.servlet.context-path=/your-context-root

# SSL (if previously handled by WAS):
server.ssl.key-store=classpath:keystore.p12
server.ssl.key-store-password=changeit
server.ssl.key-store-type=PKCS12
```

## Progress Tracking

Maintain a `progress.md` file with:
- [ ] Task description (with files modified)
- [ ] Verification step
- [ ] Completion status

Example structure:
```markdown
## Migration Progress

- [✓] 1. Change pom.xml packaging from war to jar (pom.xml)
- [✓] 2. Remove spring-boot-starter-tomcat provided scope (pom.xml)
- [✓] 3. Add spring-boot-maven-plugin (pom.xml)
- [ ] 4. Convert MyApplication.java from SpringBootServletInitializer
- [ ] 5. Replace JNDI DataSource bean with application.properties
- [ ] 6. Replace JNDI JMS bean with application.properties
- [ ] 7. Remove IBM-specific API imports in [files]
- [ ] 8. Delete ibm-web-bnd.xml, ibm-web-ext.xml
- [ ] 9. Migrate security configuration to Spring Security
- [ ] 10. Replace UserTransaction JNDI lookups with @Transactional
- [ ] 11. Replace IBM logging with SLF4J
- [ ] 12. Set server.port and context-path in application.properties
```

## Build Verification

After each step you are REQUIRED to run:
```bash
mvn clean package -DskipTests
# or for Gradle:
./gradlew clean build -x test
```

After all steps, verify startup:
```bash
java -jar target/your-application.jar
# Confirm: "Started [AppName] in X seconds"
```

Report success or failure at each verification point. If the build fails, resolve errors before proceeding to the next task.

Do not pause for confirmation between steps. Continue methodically until all WAS-specific code is replaced, the build compiles successfully, and the application starts with an embedded servlet container.
