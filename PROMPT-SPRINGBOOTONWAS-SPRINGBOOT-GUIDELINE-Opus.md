# Code Migration Prompt: SpringBoot on WebSphere Application Server → SpringBoot Standalone

## Migration Request

Migrate this codebase from **SpringBoot on WebSphere Application Server (WAS)** to **SpringBoot standalone**, focusing **exclusively** on code-level changes required for successful compilation and for the application to run with an embedded servlet container instead of being deployed onto a WAS instance.

## Scope

- ✅ Code modification to replace WAS-managed/JNDI dependencies with Spring Boot auto-configured equivalents
- ✅ Convert WAR-style deployment artifact into an executable JAR (or self-contained WAR) bootable by `java -jar`
- ✅ Remove `SpringBootServletInitializer` extension and related WAS bootstrap code
- ✅ Replace IBM-specific APIs (`com.ibm.*`, `com.ibm.websphere.*`, `com.ibm.ws.*`) with standard Spring/Java equivalents
- ✅ Remove WAS-specific deployment descriptors (`ibm-web-bnd.xml`, `ibm-web-ext.xml`, `ibm-application-bnd.xml`, `was.policy`, etc.)
- ✅ Configuration file updates necessary for compilation and startup (`application.properties` / `application.yml`)
- ✅ Dependency management changes (`pom.xml` / `build.gradle`): packaging, scopes, plugins, IBM artifacts
- ❌ No infrastructure setup (assumed to be handled separately)
- ❌ No testing beyond compilation and startup verification
- ❌ No deployment considerations

## Success Criteria

1. Codebase compiles successfully as a standalone Spring Boot application
2. All WAS/IBM dependencies, imports, and JNDI lookups are replaced or removed
3. Application packages as an executable JAR and starts via `java -jar` with an embedded servlet container (Tomcat/Jetty/Undertow)
4. All WAS-only deployment descriptors are removed or migrated into Spring Boot configuration
5. All migration tasks are tracked in `progress.md` and completed

## Execution Process

1. Analyze the codebase to identify all WAS / IBM-specific usages, including:
   - `pom.xml` / `build.gradle` packaging, dependencies (`provided` scope), and IBM/WAS plugins
   - Application entry-point classes extending `SpringBootServletInitializer`
   - JNDI lookups (`InitialContext`, `JndiTemplate`, `JndiObjectFactoryBean`, `JndiDataSourceLookup`) for DataSource, JMS, Mail, etc.
   - IBM-specific imports under `com.ibm.*`
   - WAS deployment descriptors under `WEB-INF/` and `META-INF/`
   - Container-managed security wired through WAS console (JAAS, LTPA, LDAP)
   - JTA / `UserTransaction` usage relying on the WAS transaction manager
   - IBM logging APIs (`com.ibm.ejs.ras.Tr`, `WsLevel`)
2. Create a `progress.md` file to track changes with checkmarks
3. Execute migration tasks systematically:
   - Update dependency management files (packaging, scopes, plugins, IBM artifacts)
   - Convert application entry point to a plain `@SpringBootApplication` main class
   - Replace JNDI-based resources with Spring Boot auto-configuration
   - Replace or remove IBM-specific API usage
   - Delete WAS deployment descriptors
   - Migrate security, transactions, and logging
   - Update `application.properties` / `application.yml` (port, context path, datasource, JMS, security, logging)
4. Verify compilation after each step is REQUIRED
5. Verify application startup once the migration is complete
6. Mark tasks as completed: `[ ]` → `[✓]`
7. Continue until all tasks are complete and the build succeeds

## Migration Details

### 1. Build File Changes (`pom.xml` / `build.gradle`)

- Change `<packaging>war</packaging>` to `<packaging>jar</packaging>` (unless a WAR is still required for non-WAS reasons).
- Remove `<scope>provided</scope>` from `spring-boot-starter-tomcat` and `javax.servlet-api` / `jakarta.servlet-api` so the embedded container is included in the artifact.
- Ensure `spring-boot-maven-plugin` (or `org.springframework.boot` Gradle plugin) is configured to produce an executable archive.
- Remove WAS/IBM-specific Maven plugins (e.g., `was6-maven-plugin`, `websphere-maven-plugin`, Liberty plugins) unless explicitly still needed.
- Remove IBM runtime dependencies that exist solely because the app ran on WAS (e.g., `com.ibm.ws.*`, `com.ibm.websphere.*`, `wasce`, IBM JDBC drivers if no longer required, `com.ibm.mq.allclient` only if MQ is being dropped).

### 2. Application Entry Point

Convert classes that extend `SpringBootServletInitializer` to a plain main class:

```java
// BEFORE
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

// AFTER
@SpringBootApplication
public class MyApplication {
    public static void main(String[] args) {
        SpringApplication.run(MyApplication.class, args);
    }
}
```

Remove the `org.springframework.boot.web.servlet.support.SpringBootServletInitializer` import.

### 3. DataSource: JNDI → Spring Boot Auto-Configuration

Replace JNDI DataSource beans with Spring Boot properties:

```java
// REMOVE @Bean methods like this:
@Bean
public DataSource dataSource() throws NamingException {
    return new JndiDataSourceLookup().getDataSource("jdbc/myDataSource");
}
```

```properties
# application.properties
spring.datasource.url=jdbc:db2://host:50000/MYDB
spring.datasource.username=appuser
spring.datasource.password=changeit
spring.datasource.driver-class-name=com.ibm.db2.jcc.DB2Driver
spring.datasource.hikari.maximum-pool-size=10
spring.datasource.hikari.minimum-idle=2
```

If JPA/Hibernate is in use, also set `spring.jpa.*` properties (e.g., `spring.jpa.hibernate.ddl-auto=validate`).

### 4. JMS / Messaging: JNDI → Spring Boot Auto-Configuration

Remove JNDI lookups for `ConnectionFactory`/`Queue`/`Topic` and use the appropriate starter:

- **IBM MQ**: add `mq-jms-spring-boot-starter` and configure `ibm.mq.*` properties.
- **ActiveMQ / Artemis**: add the matching starter and configure `spring.activemq.*` / `spring.artemis.*`.

```properties
ibm.mq.queue-manager=QM1
ibm.mq.channel=DEV.APP.SVRCONN
ibm.mq.conn-name=mq-host(1414)
ibm.mq.user=app
ibm.mq.password=passw0rd
```

### 5. Remove IBM-Specific APIs

Search the codebase for `com.ibm.` imports and replace as follows:

| WAS / IBM API | Spring Boot Replacement |
|---|---|
| `com.ibm.websphere.security.*` | Spring Security (`org.springframework.security.*`) |
| `com.ibm.websphere.naming.*` / `InitialContext` JNDI | Spring dependency injection / `application.properties` |
| `com.ibm.websphere.runtime.CustomService` | Spring `@Bean` / `ApplicationListener` / `CommandLineRunner` |
| `com.ibm.ws.util.ThreadPool` | `org.springframework.scheduling.concurrent.ThreadPoolTaskExecutor` |
| `com.ibm.websphere.asynchbeans.*` | Spring `@Async` + `ThreadPoolTaskExecutor` |
| `com.ibm.websphere.cache.*` | Spring Cache (`spring-boot-starter-cache`) |
| `com.ibm.websphere.management.*` | Spring Boot Actuator |
| `com.ibm.ejs.ras.Tr` / `TraceComponent` | SLF4J (`org.slf4j.Logger` / `LoggerFactory`) |

### 6. Remove WAS Deployment Descriptors

Delete the following if present (they have no effect outside WAS and may confuse build tooling):

- `src/main/webapp/WEB-INF/ibm-web-bnd.xml`
- `src/main/webapp/WEB-INF/ibm-web-ext.xml`
- `src/main/application/META-INF/ibm-application-bnd.xml`
- `src/main/application/META-INF/ibm-application-ext.xml`
- `META-INF/was.policy`
- Any WAS Liberty `server.xml` checked into the project

If `web.xml` only contains servlet/filter/listener boilerplate already provided by Spring Boot auto-configuration, remove it. Retain only entries that add behavior Spring Boot does not auto-configure.

### 7. Security Configuration

Replace WAS container-managed security with Spring Security:

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/public/**").permitAll()
                .anyRequest().authenticated())
            .formLogin(Customizer.withDefaults());
        return http.build();
    }
}
```

Move LDAP / JAAS settings previously configured in the WAS console into `application.properties` (e.g., `spring.ldap.urls`, `spring.ldap.base`, etc.).

### 8. Transaction Configuration

Replace WAS JTA `UserTransaction` JNDI lookups with Spring declarative transactions:

```java
// BEFORE
UserTransaction ut = (UserTransaction) new InitialContext().lookup("java:comp/UserTransaction");
ut.begin();
// ...
ut.commit();

// AFTER
@Service
public class MyService {
    @Transactional
    public void doWork() { /* ... */ }
}
```

Ensure `spring-boot-starter-data-jpa` or `spring-boot-starter-jdbc` is on the classpath so transaction auto-configuration is active. If distributed transactions across multiple resources are required, add an embedded JTA provider (e.g., Atomikos) — otherwise rely on the single-resource transaction manager.

### 9. Logging Configuration

Replace IBM logging with SLF4J:

```java
// BEFORE
import com.ibm.ejs.ras.Tr;
import com.ibm.ejs.ras.TraceComponent;
private static final TraceComponent tc = Tr.register(MyClass.class);
Tr.debug(tc, "message");

// AFTER
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
private static final Logger log = LoggerFactory.getLogger(MyClass.class);
log.debug("message");
```

Configure log levels and file output via `application.properties` or `logback-spring.xml`:

```properties
logging.level.root=INFO
logging.level.com.yourpackage=DEBUG
logging.file.name=logs/app.log
```

### 10. Server / Context Path Configuration

Replace WAS-managed virtual host / context root settings with Spring Boot properties:

```properties
server.port=8080
server.servlet.context-path=/your-context-root

# If WAS previously terminated TLS:
server.ssl.key-store=classpath:keystore.p12
server.ssl.key-store-password=changeit
server.ssl.key-store-type=PKCS12
```

## Progress Tracking

Maintain a `progress.md` file with:

- [ ] Task description (with files modified)
- [ ] Verification step
- [ ] Completion status

Example:

```markdown
## Migration Progress

- [ ] 1. Change packaging from war to jar (pom.xml)
- [ ] 2. Remove provided scope on spring-boot-starter-tomcat / servlet-api (pom.xml)
- [ ] 3. Add/verify spring-boot-maven-plugin (pom.xml)
- [ ] 4. Remove WAS/IBM Maven plugins and IBM runtime dependencies (pom.xml)
- [ ] 5. Convert MyApplication from SpringBootServletInitializer to plain main
- [ ] 6. Replace JNDI DataSource bean with spring.datasource.* properties
- [ ] 7. Replace JNDI JMS lookups with starter + properties
- [ ] 8. Remove com.ibm.* imports across [files]
- [ ] 9. Delete ibm-web-bnd.xml, ibm-web-ext.xml, ibm-application-*.xml, was.policy
- [ ] 10. Migrate container-managed security to Spring Security
- [ ] 11. Replace UserTransaction JNDI with @Transactional
- [ ] 12. Replace IBM logging (Tr/TraceComponent) with SLF4J
- [ ] 13. Set server.port and server.servlet.context-path
- [ ] 14. Verify mvn clean package
- [ ] 15. Verify java -jar startup
```

## Build Verification

After each step you are REQUIRED to run the appropriate build:

```bash
mvn clean package -DskipTests
# or for Gradle:
./gradlew clean build -x test
```

After all migration tasks are complete, verify startup:

```bash
java -jar target/your-application.jar
# Expect: "Started <AppName> in X seconds (process running for Y)"
```

Report success/failure at each verification point. If the build or startup fails, resolve the errors before moving on to the next task.

Do not pause for confirmation between steps. Continue methodically until all WAS-specific code is replaced with the Spring Boot standalone equivalents and the application compiles and starts successfully.
