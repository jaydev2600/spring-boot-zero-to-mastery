# Day 01 — Spring Framework and Spring Boot: Interview Q&A

> **Target role:** Senior Java Developer (approximately 5 years of experience)  
> **Level:** Fundamentals to advanced, including internals and production scenarios  
> **Chapter:** [Day 01 — Spring Introduction](README.md)  
> **Questions:** 29

This companion chapter preserves the 29 interview questions from Day 01 and develops each answer beyond a definition. Start with the **Interview answer** for a concise spoken response, then study the **Technical deep dive** and **Senior-level insight** for follow-up questions. Examples are illustrative snippets, not a standalone runnable project; imports are omitted where they are obvious. Version-sensitive examples explicitly identify their Spring Boot generation. Verify dependencies, defaults and class names against the version used by your project.

## Table of contents

- [Section 1 — Spring fundamentals (Q1–Q6)](#section-1--spring-fundamentals)
- [Section 2 — Spring Framework and Spring Boot (Q7–Q14)](#section-2--spring-framework-and-spring-boot)
- [Section 3 — Internal working (Q15–Q21)](#section-3--internal-working)
- [Section 4 — Scenario-based and senior-level questions (Q22–Q29)](#section-4--scenario-based-and-senior-level-questions)
- [Senior interview revision checklist](#senior-interview-revision-checklist)
- [References](#references)

---

## Section 1 — Spring fundamentals

### Q1. What is the Spring Framework?

**Interview answer**

Spring is an open-source, modular Java application framework that provides infrastructure for building enterprise applications. Its core is an Inversion of Control container that manages objects and their dependencies. On top of that foundation, Spring provides abstractions for transactions, aspect-oriented programming (AOP), web applications, data access, messaging, and testing. It allows business code to focus on domain requirements rather than infrastructure plumbing.

**Technical deep dive**

Spring's container reads configuration metadata and maintains `BeanDefinition` objects. It uses that metadata to instantiate, wire, initialize, and expose managed objects known as beans. `BeanFactory` is the foundational container contract, while `ApplicationContext` adds capabilities such as events, resource resolution and enterprise integration.

For example, a service can receive a payment gateway through its constructor:

```java
@Service
public class OrderService {
    private final PaymentGateway paymentGateway;

    public OrderService(PaymentGateway paymentGateway) {
        this.paymentGateway = paymentGateway;
    }

    public void placeOrder() {
        paymentGateway.charge();
    }
}
```

Spring supplies a registered implementation of `PaymentGateway`. The service does not need to look it up or construct it. This allows testing with a fake gateway independently of Spring.

**Senior-level insight:** Spring is more than a dependency injection framework, but not a mandatory container for every Java object. Domain entities and short-lived value objects are usually created by domain code or persistence mechanisms. Use the container primarily for application components and shared infrastructure. Spring Framework does not depend on Spring Boot.

**Likely follow-up:** What is the difference between IoC and DI? IoC is the broader principle of transferring responsibility to another component; DI is one technique for supplying dependencies to an object.

---

### Q2. Why was Spring introduced?

**Interview answer**

Spring appeared in 2003 to simplify enterprise Java development, especially the complexity associated with early J2EE and EJB programming models. Enterprise developers often needed extensive deployment configuration, container-specific component contracts and resource lookup code even for relatively simple business logic. Spring offered a lightweight, POJO-oriented programming model with dependency injection, declarative transactions and modular infrastructure.

**Technical deep dive**

An older enterprise application might obtain a service or resource through JNDI, maintain deployment descriptors and rely on an application server for component lifecycle and transaction services. Those approaches had valid use cases but could increase the cost of testing and deploying applications. Spring made it possible to move much of this wiring outside application classes and to use selected enterprise capabilities in ordinary Java objects.

| Concern       | Earlier enterprise approach (typical)              | Spring approach                         |
| ------------- | -------------------------------------------------- | --------------------------------------- |
| Dependencies  | Lookup or explicit construction                    | Constructor injection                   |
| Transactions  | Container configuration or manual transaction APIs | Declarative transaction management      |
| Testing       | Often required container setup                     | Plain unit tests plus integration tests |
| Configuration | Deployment descriptors and XML                     | XML, Java configuration or annotations  |
| Deployment    | Often an enterprise application server             | Standalone or container-based options   |

**Senior-level insight:** Do not say that Java EE/Jakarta EE is inherently heavyweight today or that Spring replaced it. Modern Jakarta EE has evolved substantially, and Spring integrates specifications such as Servlet, JPA and Jakarta Validation. Spring is an alternative programming and integration model, not a replacement for every enterprise Java API. The original motivation was reducing unnecessary coupling and enterprise development complexity.

**Likely follow-up:** Is XML required in Spring? No. XML remains supported, but Java configuration and annotations are widely used.

---

### Q3. What problems does Spring solve?

**Interview answer**

Spring solves recurring enterprise application problems: dependency management, object lifecycle, transaction boundaries, cross-cutting concerns, persistence boilerplate, web request processing and integration testing. It standardizes these infrastructure concerns so application code is easier to change, test and maintain.

**Technical deep dive**

| Problem                | Mechanism                           | Practical example                                        |
| ---------------------- | ----------------------------------- | -------------------------------------------------------- |
| Tight coupling         | DI and abstractions                 | Inject a gateway interface into an order service         |
| Lifecycle management   | IoC container, scopes and callbacks | Create and close a shared client or connection pool      |
| Transaction handling   | Transaction manager and AOP advice  | Commit or roll back related database updates             |
| Database boilerplate   | `JdbcTemplate`, ORM integration     | Execute queries and translate persistence exceptions     |
| Cross-cutting concerns | AOP/interceptors                    | Apply audit or transaction logic at a component boundary |
| HTTP processing        | Spring MVC or WebFlux               | Bind inputs and serialize API responses                  |
| Testing                | DI and Spring Test                  | Unit-test a service; integration-test actual wiring      |

Consider a database transfer operation. Instead of manually managing connections and committing or rolling back around every operation, use a suitable transaction manager and a service boundary:

```java
@Service
public class TransferService {
    @Transactional
    public void transfer(long from, long to, BigDecimal amount) {
        // Debit and credit using repositories participating
        // in the same database transaction.
    }
}
```

With annotation-driven transaction management active, a call through the appropriate proxy can start or join a transaction. Default rollback rules generally include unchecked exceptions and errors, not every checked exception.

**Senior-level insight:** Framework abstractions have boundaries. `@Transactional` does not automatically roll back an external payment API call or ensure distributed consistency. A method calling another transactional method on the same target can also bypass proxy advice. For cross-system workflows, consider explicit consistency patterns such as an outbox, idempotency and compensating operations. Spring reduces plumbing; it does not remove the need for sound architecture.

---

### Q4. What is a POJO?

**Interview answer**

A POJO (Plain Old Java Object) is an ordinary Java object that does not need to inherit from a framework-specific superclass or implement a container-specific contract to represent its business behavior. Spring can manage such objects without requiring their business APIs to depend on the container.

**Technical deep dive**

```java
public class DiscountCalculator {
    public BigDecimal apply(BigDecimal price, BigDecimal discount) {
        return price.subtract(price.multiply(discount));
    }
}
```

This class contains business logic only. It can be used directly in Java or registered with Spring externally:

```java
@Configuration
class DiscountConfiguration {
    @Bean
    DiscountCalculator discountCalculator() {
        return new DiscountCalculator();
    }
}
```

| Concept     | Meaning                                                                              |
| ----------- | ------------------------------------------------------------------------------------ |
| POJO        | Ordinary Java object, without mandatory framework inheritance                        |
| JavaBean    | Java object following JavaBeans component conventions, such as accessible properties |
| Spring bean | Object managed by a Spring IoC container                                             |

A Spring bean can be a POJO or an instance of a third-party type. A POJO is not automatically a Spring bean. The `@Bean` method registers the object as part of container configuration; the class itself remains independent.

**Senior-level insight:** POJO-oriented design does not forbid annotations. A class annotated with `@Service` is still commonly described as POJO-style, although it now has an annotation-level dependency on Spring. For domain logic that must remain portable, keep framework annotations at application boundaries or use external configuration. Do not confuse a POJO with a DTO, an entity or a record; those terms describe different design roles or language constructs.

---

### Q5. What is the difference between a framework and a library?

**Interview answer**

A library provides reusable functionality that application code usually calls explicitly. A framework provides an application structure and manages significant parts of the execution lifecycle, invoking application code at designated extension points. This inversion of control is a characteristic difference, although the distinction is not absolute.

**Technical deep dive**

Calling a library is typically explicit:

```java
String value = input.strip(); // Java standard library
```

In a Spring MVC application, a developer declares an endpoint and the framework selects and invokes it when a matching request arrives:

```java
@RestController
class OrderController {
    @GetMapping("/orders")
    List<String> orders() {
        return List.of("ORDER-001");
    }
}
```

```mermaid
flowchart TD
    A[Application code] --> B[Library operation]
    C[Incoming HTTP request] --> D[Spring MVC DispatcherServlet]
    D --> E[HandlerMapping and HandlerAdapter]
    E --> F[Application controller method]
```

Spring MVC manages dispatch, binding and response processing around the application-defined method. The controller does not run its own HTTP request loop.

**Senior-level insight:** Avoid treating this as a rigid taxonomy: libraries can invoke callbacks and frameworks expose explicit APIs. Spring's `JdbcTemplate`, for instance, is an API you call, whereas the Spring container and MVC runtime orchestrate lifecycle and request handling. The architectural question is who owns the control flow for a given concern.

**Likely follow-up:** Is Spring Framework a framework or a collection of libraries? It is a modular framework distributed as libraries; applications may use selected modules without adopting every part of its runtime model.

---

### Q6. What are the major Spring Framework modules?

**Interview answer**

Spring Framework is modular. The Core Container supplies dependency injection and configuration, while other modules provide AOP, transaction management, data access, servlet and reactive web support, messaging and testing. Applications include only the capabilities required by their architecture, either directly or through Spring Boot starters.

**Technical deep dive**

| Functional area | Representative modules                                               | Responsibility                                            |
| --------------- | -------------------------------------------------------------------- | --------------------------------------------------------- |
| Core Container  | `spring-core`, `spring-beans`, `spring-context`, `spring-expression` | Utilities, container, configuration, expression language  |
| AOP             | `spring-aop`, `spring-aspects`                                       | Proxy advice and AspectJ integration                      |
| Data access     | `spring-jdbc`, `spring-tx`, `spring-orm`, `spring-r2dbc`             | JDBC, transactions, persistence integration, reactive SQL |
| Web             | `spring-web`, `spring-webmvc`, `spring-webflux`, `spring-websocket`  | HTTP abstractions, MVC, reactive endpoints, WebSocket     |
| Integration     | `spring-messaging`, `spring-jms`, `spring-oxm`                       | Messaging and object/XML mapping                          |
| Testing         | `spring-test`                                                        | Context tests, mock web support, test utilities           |

These are representative module names, not an exhaustive inventory or a strict dependency hierarchy.

A REST API using JPA commonly relies on `spring-context`, `spring-webmvc`, `spring-tx` and `spring-orm`, among others. Its Spring Data JPA repository abstraction and Spring Security filter chain are supplied by separate Spring projects.

**Senior-level insight:** Know how to investigate dependencies instead of memorizing a static module diagram. In Maven, `mvn dependency:tree` helps identify transitive libraries and conflicting versions. An application using WebFlux with blocking JPA calls does not automatically become non-blocking end to end. Choose modules for the workload, not because they happen to exist.

---

## Section 2 — Spring Framework and Spring Boot

### Q7. What is Spring Boot?

**Interview answer**

Spring Boot is an opinionated way to build and operate Spring applications. It uses Spring Framework for dependency injection, lifecycle management and application infrastructure, while providing convenient bootstrapping, conditional auto-configuration, starter dependencies, curated dependency management, embedded server support and production-oriented features such as Actuator.

**Technical deep dive**

A conventional application entry point is:

```java
@SpringBootApplication
public class OrderApplication {
    public static void main(String[] args) {
        SpringApplication.run(OrderApplication.class, args);
    }
}
```

This bootstraps a Spring application context. Boot chooses a suitable application type and uses classpath and configuration conditions to assemble relevant infrastructure. For a servlet web application, that infrastructure can include a servlet container and Spring MVC configuration. A batch application can instead run without an HTTP server.

Boot offers four distinct conveniences:

- **Starters:** Dependency descriptors that assemble common libraries for a particular capability.
- **Dependency management:** A curated set of compatible library versions, typically through a parent POM or BOM.
- **Auto-configuration:** Runtime decisions about which configuration and bean definitions should be applied.
- **Packaging:** Build tooling that supports executable archives and deployment workflows.

Actuator adds operational endpoints and integrates with observability infrastructure when included.

**Senior-level insight:** A starter is not the mechanism that creates a bean. It changes the dependency graph, which may make an auto-configuration condition match. Likewise, Boot does not replace the Java runtime, Maven or Spring Framework. Separate dependency resolution, container configuration and packaging when debugging startup problems.

---

### Q8. Why do we need Spring Boot when Spring Framework already exists?

**Interview answer**

Spring Boot is not mandatory, but it reduces the setup and operational effort required to build conventional Spring applications. Spring Framework provides the underlying capabilities, whereas Boot composes them using tested dependencies, defaults and conditional configuration. This reduces repetitive infrastructure work and helps teams standardize how applications are built and deployed.

**Technical deep dive**

| Concern      | Spring Framework without Boot                    | Spring Boot                                               |
| ------------ | ------------------------------------------------ | --------------------------------------------------------- |
| MVC setup    | Configure MVC infrastructure explicitly          | Conventional MVC auto-configuration when conditions match |
| Dependencies | Choose versions or use a compatible BOM          | Boot-managed dependency versions                          |
| Server       | Configure server or deployment environment       | Embedded server for typical standalone web application    |
| Data source  | Define connection and transaction infrastructure | Conditional defaults based on dependencies and properties |
| Monitoring   | Assemble management and metrics integrations     | Actuator provides common operational integration          |

A team maintaining ten services benefits from a consistent baseline for logging, configuration, packaging and metrics. Boot helps avoid each service inventing its own startup conventions. A platform team can extend those conventions through internal starters and auto-configuration.

**Senior-level insight:** Boot's defaults are a starting point, not an architectural requirement. If an organization has an existing container, tightly controlled runtime dependencies, or a library that should not start an application, plain Spring may be appropriate. Boot can also introduce dependencies that are unnecessary for a particular workload. Inspect the dependency graph and startup behavior before choosing which starters to include.

**Likely follow-up:** Is auto-configuration the same as dependency injection? No. Auto-configuration contributes bean definitions; the Spring container resolves and wires those beans.

---

### Q9. Can we use Spring without Spring Boot?

**Interview answer**

Yes. Spring Framework can be used independently. We can create an `ApplicationContext` ourselves, supply Java or XML configuration, and use the container to manage dependencies. Spring Boot primarily automates that application assembly process.

**Technical deep dive**

The following example only requires appropriate Spring Framework dependencies, such as `spring-context`:

```java
@Configuration
class AppConfig {
    @Bean
    Clock clock() {
        return Clock.systemUTC();
    }

    @Bean
    ReportService reportService(Clock clock) {
        return new ReportService(clock);
    }
}

public class Main {
    public static void main(String[] args) {
        try (var context =
                 new AnnotationConfigApplicationContext(AppConfig.class)) {
            context.getBean(ReportService.class).generate();
        }
    }
}
```

`ReportService` is an illustrative application class accepting `java.time.Clock`. In this setup, the context is explicitly created and closed; Spring still resolves the `Clock` dependency and manages the registered beans.

A traditional Spring MVC WAR application can also use a servlet container, explicit MVC configuration and a registered `DispatcherServlet`. This does not require Boot.

**Senior-level insight:** For libraries intended to be embedded in another service, do not start a separate application context without a strong reason. Expose reusable Java components and optionally supply configuration that the consumer's context can import. Multiple contexts can isolate beans and lifecycles, but add complexity around events, shared resources and configuration. Distinguish a library using Spring APIs from an independent Spring application.

---

### Q10. Can we use Spring Boot without Spring Framework?

**Interview answer**

Not in the ordinary meaning of a Spring Boot application. Spring Boot relies on Spring Framework's application context and bean container. Boot adds a bootstrap and configuration layer; it does not provide a separate dependency injection runtime that replaces Spring Framework.

**Technical deep dive**

```mermaid
flowchart TD
    A[Application code] --> B[Spring Boot bootstrap and configuration]
    B --> C[Spring Framework container and infrastructure]
    C --> D[Java runtime and libraries]
    A --> C
```

For example, `SpringApplication.run(...)` returns a `ConfigurableApplicationContext`, a Spring Framework interface. `@SpringBootConfiguration` is built on Spring's configuration annotation, and auto-configuration ultimately contributes definitions to a Spring container.

Removing all Spring Framework runtime dependencies from an ordinary Boot application therefore breaks its fundamental operation. On the other hand, removing the web starter, database starter or Actuator is entirely possible if the application does not require those features.

**Senior-level insight:** The dependency relationship is asymmetric: Spring Framework can run without Boot; Boot applications rely on the Framework. A Boot BOM can be used purely to manage dependencies, and some Boot tooling may be useful separately, but that is not equivalent to running a Boot application without the Spring runtime.

**Likely follow-up:** Is Spring Boot a replacement for Spring MVC? No. Spring MVC is a web framework that Boot can configure and host.

---

### Q11. What is convention over configuration?

**Interview answer**

Convention over configuration means a framework uses well-defined defaults for common cases and lets developers specify only the differences. Spring Boot applies this through conventions for configuration files, component discovery and infrastructure defaults. Developers can override these conventions through properties, bean definitions and other supported customization mechanisms.

**Technical deep dive**

A standalone servlet application commonly uses port 8080 unless another port is configured:

```properties
server.port=9090
spring.application.name=order-service
```

An environment variable such as `SERVER_PORT=8081` can override a value from an ordinary application configuration file. A normal command-line argument, such as `--server.port=8082`, has higher precedence than that environment variable in the standard property source setup.

Spring Boot's configuration mechanism uses the Spring `Environment` and property sources. `@ConfigurationProperties` is useful for binding related settings to a typed object, rather than spreading property lookups across business code.

Conventions are not identical to auto-configuration. A convention determines an expected default or location; auto-configuration evaluates whether a particular infrastructure configuration applies. For example, the default HTTP port is a convention, whereas configuring MVC infrastructure requires matching runtime conditions.

**Senior-level insight:** Avoid relying on implicit defaults for security-sensitive or performance-critical settings. Make operational timeouts, connection limits, access policy and secret management deliberate. When an unexpected property value appears, trace its effective source, active profile and binding rules before changing the code. Keep secret values outside source control.

---

### Q12. What is an embedded server?

**Interview answer**

An embedded server is an HTTP server or servlet container included with the application's runtime dependencies and started as part of the application process. In a typical standalone Spring Boot MVC service, Boot creates and starts an embedded Tomcat server, allowing the service to run using `java -jar` without installing a separate servlet container.

**Technical deep dive**

```mermaid
flowchart LR
    A[Start executable application] --> B[SpringApplication]
    B --> C[Web application context]
    C --> D[WebServerFactory]
    D --> E[Embedded HTTP server]
    E --> F[Spring MVC or reactive request processing]
```

For servlet applications, a `ServletWebServerFactory` supplies the server. Boot's servlet web application context integrates it with the application lifecycle. In an MVC application, Tomcat receives HTTP requests and dispatches them into servlet processing, including the Spring MVC `DispatcherServlet` when configured. A reactive application uses an analogous reactive server factory and request handling infrastructure.

| Embedded deployment                             | External servlet container deployment    |
| ----------------------------------------------- | ---------------------------------------- |
| Application starts its server                   | Container starts and deploys application |
| Executable archive or container image           | Often WAR deployment                     |
| Runtime server version travels with application | Server version is governed separately    |
| Application team owns server configuration      | Shared infrastructure team may manage it |

**Senior-level insight:** An embedded server is not a replacement for a reverse proxy, API gateway or load balancer. It still needs suitable network configuration, thread and connection limits, TLS termination strategy and graceful shutdown. Spring Framework itself does not require an embedded server. Boot can support traditional servlet-container deployment where the relevant version and packaging allow it.

---

### Q13. Is Spring Boot only used for microservices?

**Interview answer**

No. Spring Boot is an application bootstrap and configuration framework, not a microservices architecture. It supports monolithic applications, modular monoliths, microservices, batch jobs, integration processes and command-line applications. The choice of architecture depends on business boundaries, scaling needs and organizational capabilities.

**Technical deep dive**

| Architecture        | Example                                                                       |
| ------------------- | ----------------------------------------------------------------------------- |
| Monolith            | A single deployable customer management system                                |
| Modular monolith    | Orders, inventory and billing as clearly separated modules in one deployment  |
| Microservices       | Independently deployable services aligned with distinct business capabilities |
| Batch application   | Nightly reconciliation or invoice generation                                  |
| Event-driven worker | Kafka consumer with no HTTP endpoints                                         |

A worker can disable Boot's web application mode explicitly:

```properties
spring.main.web-application-type=none
```

It can still use Spring's DI, transaction management and messaging abstractions, provided the necessary dependencies and configuration are present.

**Senior-level insight:** A collection of Spring Boot applications is not automatically a good microservices architecture. If those services must always be deployed together, share unmanaged database schemas and make tightly coupled synchronous calls, the system may behave like a distributed monolith. Microservices introduce network failures, distributed tracing, data consistency, contract compatibility and operational overhead. Start with boundaries and requirements, not the deployment topology. See [Q27](#q27-why-might-an-organization-choose-a-modular-monolith-instead-of-microservices).

---

### Q14. What is the difference between Spring Framework and the Spring ecosystem?

**Interview answer**

Spring Framework is the foundational project providing the container, web frameworks, AOP, transactions and integration abstractions. The Spring ecosystem includes separate projects that extend the foundation for particular application needs, such as Boot, Data, Security, Batch and Cloud.

**Technical deep dive**

| Spring project          | Role                                                         |
| ----------------------- | ------------------------------------------------------------ |
| Spring Framework        | DI, context, transactions, MVC, WebFlux and core integration |
| Spring Boot             | Bootstrap, conventions, auto-configuration and packaging     |
| Spring Data             | Repository abstractions and data store integration           |
| Spring Security         | Authentication, authorization and security infrastructure    |
| Spring Batch            | Batch job and step processing, restartability                |
| Spring Cloud            | Distributed-system integration patterns and tooling          |
| Spring for Apache Kafka | Kafka producer and consumer integration                      |
| Spring Integration      | Enterprise integration and message flow abstractions         |

For example, in a typical application using Spring Data JPA, Spring Framework manages the bean container and transaction infrastructure, Spring Data JPA creates repository implementations, a JPA provider such as Hibernate handles persistence mapping, and Boot configures conventional infrastructure based on the selected dependencies.

**Senior-level insight:** Know which layer owns a failure. A transaction boundary issue may be Spring Framework AOP or transaction management; a repository method naming error may come from Spring Data; a lazy loading exception may come from Hibernate; a missing default bean may be a Boot condition mismatch. Projects also have distinct compatibility ranges. Use the appropriate Boot BOM or compatible release train rather than independently upgrading every Spring artifact.

---

## Section 3 — Internal working

### Q15. What happens when `SpringApplication.run()` is called?

**Interview answer**

`SpringApplication.run()` bootstraps a Spring application and returns its configured application context. Boot determines the application type, prepares the environment, creates the appropriate context, loads configuration sources, refreshes the context, initializes infrastructure and application beans, executes runners, and publishes events that indicate startup and readiness.

**Technical deep dive**

```mermaid
flowchart TD
    A[main method] --> B[SpringApplication.run]
    B --> C[Prepare Environment and profiles]
    C --> D[Create and prepare ApplicationContext]
    D --> E[Load primary configuration sources]
    E --> F[Refresh ApplicationContext]
    F --> G[Process configuration and bean definitions]
    G --> H[Register post-processors and initialize infrastructure]
    H --> I[Create non-lazy singleton beans]
    I --> J[Complete refresh and web server lifecycle if applicable]
    J --> K[ApplicationStartedEvent]
    K --> L[ApplicationRunner and CommandLineRunner]
    L --> M[ApplicationReadyEvent and readiness state]
```

At a deeper level, the refresh process (in `AbstractApplicationContext`) invokes bean factory post-processors, registers bean post-processors, initializes context infrastructure, and pre-instantiates remaining non-lazy singleton beans. Configuration parsing by `ConfigurationClassPostProcessor` identifies components, imports and `@Bean` methods. For a web application, server creation and startup are integrated into the context refresh lifecycle; exact timing varies with the context and Boot version. The diagram is a simplified conceptual sequence, not an exact call stack.

Important event boundaries:

| Event                                 | Meaning                                                             |
| ------------------------------------- | ------------------------------------------------------------------- |
| `ApplicationEnvironmentPreparedEvent` | Environment is available before context creation                    |
| `ApplicationPreparedEvent`            | Initial sources are loaded; refresh is about to start               |
| `ApplicationStartedEvent`             | Context has refreshed; runners have not completed                   |
| `ApplicationReadyEvent`               | Runners have completed; Boot subsequently signals accepting traffic |
| `ApplicationFailedEvent`              | Boot reports a startup failure                                      |

**Production scenario:** If startup hangs, first determine whether the application is refreshing its context, initializing a database migration, creating a bean, starting the server, or running a startup task. Examine startup logs, thread dumps, and startup instrumentation where available. Long blocking work in an `ApplicationRunner` delays readiness even though the server may already be listening.

**Senior-level insight:** Context refreshed, port bound, process alive, and application ready are different states. Kubernetes or another load balancer should use an appropriate readiness check rather than assuming a listening port means the service is safe to receive traffic. Lazy beans can still fail after startup, so a successful boot is not proof every code path works.

---

### Q16. How does `@SpringBootApplication` work internally?

**Interview answer**

`@SpringBootApplication` is a convenience annotation combining `@SpringBootConfiguration`, `@EnableAutoConfiguration` and `@ComponentScan`. Together, they mark the primary configuration, enable conditional infrastructure configuration, and discover application components. The annotation itself does not start the JVM or server; `SpringApplication.run()` bootstraps the application.

**Technical deep dive**

| Annotation                 | Role                                                                                     |
| -------------------------- | ---------------------------------------------------------------------------------------- |
| `@SpringBootConfiguration` | Identifies the primary Boot configuration; meta-annotated with Spring's `@Configuration` |
| `@EnableAutoConfiguration` | Imports candidate Boot auto-configurations using an import selector                      |
| `@ComponentScan`           | Detects eligible components in configured application packages                           |

Spring's configuration class processing interprets this metadata, registers bean definitions and handles imports. By default, component scanning starts from the package containing the annotated class and includes its subpackages.

```text
com.example.shop
├── ShopApplication.java
├── controller/
├── service/
└── repository/
```

If `ShopApplication` resides in `com.example.shop`, its ordinary scan discovers eligible components below that package. A service under `com.example.shared` is outside the default scan.

Possible correction:

```java
@SpringBootApplication(scanBasePackages = {
    "com.example.shop", "com.example.shared"
})
public class ShopApplication {
    public static void main(String[] args) {
        SpringApplication.run(ShopApplication.class, args);
    }
}
```

Prefer placing the entry point in a logical root package or explicitly importing the intended configuration. Avoid scanning the Java default package or excessively broad package trees.

**Senior-level insight:** `scanBasePackages` customizes component scanning only. It does not automatically change JPA entity scanning or Spring Data repository discovery; those may require `@EntityScan` and `@EnableJpaRepositories` or the correct auto-configuration package arrangement. A senior developer should identify which type of discovery failed rather than broadening component scans until the error disappears.

---

### Q17. How does Spring Boot auto-configuration work?

**Interview answer**

Auto-configuration is Boot's mechanism for conditionally contributing infrastructure configuration. Boot discovers candidate auto-configuration classes and evaluates their conditions against the classpath, existing bean definitions, environment and application type. Matching configurations contribute bean definitions; the Spring container then creates and wires the beans. Well-designed defaults back off when the application supplies an appropriate replacement.

**Technical deep dive**

In modern Boot (2.7 and later), libraries can list auto-configuration candidates in:

```text
META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
```

Older Boot versions commonly used the `EnableAutoConfiguration` entry in `META-INF/spring.factories`; Boot 3 removed support for that older registration mechanism for auto-configurations. Other uses of `spring.factories` remain.

`@EnableAutoConfiguration` uses `AutoConfigurationImportSelector`, a deferred import selector, to obtain and filter candidates. Conditions can apply at configuration-class or bean-method level. Auto-configuration is processed in an order that allows application-defined beans to take precedence where the conditions permit it.

| Condition                      | Example purpose                                                     |
| ------------------------------ | ------------------------------------------------------------------- |
| `@ConditionalOnClass`          | Apply only if the relevant client library is present                |
| `@ConditionalOnMissingBean`    | Supply a default if the application has not defined a matching bean |
| `@ConditionalOnProperty`       | Enable or disable a feature from configuration                      |
| `@ConditionalOnWebApplication` | Apply only in the relevant web application type                     |

A simple custom auto-configuration (Boot 2.7+):

```java
@AutoConfiguration
@ConditionalOnProperty(prefix = "payments", name = "enabled",
                       havingValue = "true")
public class PaymentAutoConfiguration {
    @Bean
    @ConditionalOnMissingBean(PaymentClient.class)
    PaymentClient paymentClient() {
        return new DefaultPaymentClient();
    }
}
```

Register its fully qualified class name in the imports file shown above. `PaymentClient` and `DefaultPaymentClient` are illustrative application types. This example requires `payments.enabled=true` and no matching existing bean. A real optional library should also guard against absent dependency classes at the correct configuration boundary.

**Senior-level insight:** Auto-configuration is not random classpath scanning and does not register every class on the classpath. It uses a defined candidate list and conditional metadata. When diagnosing it, distinguish an excluded candidate, a negative condition match, a registered bean that failed creation, and an ambiguous dependency at injection time. For custom starters, use `ApplicationContextRunner` to test enabled, disabled, missing-class and user-override cases.

---

### Q18. What is the difference between component scanning and auto-configuration?

**Interview answer**

Component scanning discovers eligible application component classes from package locations, typically those annotated with stereotypes such as `@Component`, `@Service`, `@Repository` or `@Controller`. Auto-configuration imports a predefined set of configuration candidates and conditionally registers infrastructure. Both mechanisms eventually contribute bean definitions to the same Spring container, but their discovery mechanisms and purposes differ.

**Technical deep dive**

| Aspect         | Component scanning                                       | Auto-configuration                                    |
| -------------- | -------------------------------------------------------- | ----------------------------------------------------- |
| Trigger        | `@ComponentScan`                                         | `@EnableAutoConfiguration`                            |
| Discovery      | Package metadata and component filters                   | Registered auto-configuration candidates              |
| Typical target | Application-owned services/controllers                   | Default infrastructure configuration                  |
| Customization  | Base packages, include/exclude filters, explicit imports | Properties, conditions, replacement beans, exclusions |
| Scope          | Selected packages                                        | Candidates contributed by libraries on the classpath  |

Example: An `OrderService` annotated with `@Service` is typically registered by scanning the application's package. A default `DataSource`, on the other hand, may be contributed by Boot's JDBC auto-configuration when the necessary dependencies and conditions are present.

```mermaid
flowchart LR
    A[Application packages] --> B[Component scanning]
    C[Auto-configuration candidates] --> D[Conditional imports]
    B --> E[Bean definitions]
    D --> E
    E --> F[Spring IoC container]
```

**Senior-level insight:** A `@Configuration` class can itself be discovered by component scanning, and both scanned components and imported configuration can use conditions. Therefore, the distinction is not simply 'annotations versus conditions'. It is how configuration enters the container. Library auto-configuration should be registered through Boot's import mechanism instead of requiring consumers to scan the library's entire package tree. That keeps activation and ordering intentional.

**Likely follow-up:** If I use `@Bean`, is that component scanning? Not necessarily. The `@Bean` method is processed when its enclosing configuration class is registered, regardless of whether the enclosing class came from scanning, explicit import or auto-configuration.

---

### Q19. What is `@ConditionalOnMissingBean`?

**Interview answer**

`@ConditionalOnMissingBean` is a Spring Boot condition that enables a configuration class or bean method when no matching bean has been registered according to the condition's criteria. It is frequently used by auto-configuration to supply a default implementation while allowing application developers to provide their own.

**Technical deep dive**

```java
@AutoConfiguration
public class NotificationAutoConfiguration {
    @Bean
    @ConditionalOnMissingBean(NotificationService.class)
    NotificationService defaultNotificationService() {
        return new EmailNotificationService();
    }
}
```

An application can provide a different implementation:

```java
@Configuration(proxyBeanMethods = false)
class CustomNotificationConfiguration {
    @Bean
    NotificationService notificationService() {
        return new SmsNotificationService();
    }
}
```

If the application configuration is registered and processed before the auto-configuration condition, the default method does not contribute its bean. These service classes are illustrative. The condition can match by type or bean name, and context hierarchy search can be customized.

**Important distinction:** This is not bean overriding. In the usual back-off scenario, the default bean definition is never registered. It is also not `@Primary`, which chooses a preferred candidate among existing beans.

**Senior-level insight:** The condition considers definitions processed up to the point of evaluation, not every bean that might be registered in the future. That makes configuration ordering important, particularly when several auto-configurations supply related beans. Declare sufficiently specific `@Bean` return types so condition evaluation can recognize their types without instantiating them. Use missing-bean conditions for infrastructure defaults, not as a blanket solution to duplicate application beans. Test the intended back-off behavior and inspect the condition report if it does not occur.

---

### Q20. What is the responsibility of the IoC Container?

**Interview answer**

The IoC Container owns the lifecycle and assembly of Spring-managed components. It interprets configuration metadata, registers bean definitions, resolves dependencies, creates beans according to their scopes, applies lifecycle callbacks and post-processing, and performs applicable destruction when the context closes. It also exposes managed objects for use by the application.

**Technical deep dive**

Key infrastructure participants include:

| Component                    | Responsibility                                                                     |
| ---------------------------- | ---------------------------------------------------------------------------------- |
| `BeanDefinition`             | Metadata describing how to create a bean                                           |
| `BeanFactory`                | Core lookup and creation contract                                                  |
| `DefaultListableBeanFactory` | Common underlying factory supporting definition registry and dependency resolution |
| `ApplicationContext`         | Higher-level container with lifecycle, events and resources                        |
| `BeanFactoryPostProcessor`   | Modifies bean factory configuration/metadata before normal bean creation           |
| `BeanPostProcessor`          | Intercepts bean instances around initialization and can wrap them in proxies       |

Typical lifecycle of a managed bean:

```mermaid
flowchart TD
    A[Bean definition] --> B[Resolve constructor arguments and instantiate]
    B --> C[Populate remaining dependencies]
    C --> D[Aware callbacks where applicable]
    D --> E[Before-initialization post-processing]
    E --> F[Initialization callbacks]
    F --> G[After-initialization post-processing]
    G --> H[Expose managed bean or proxy]
    H --> I[Applicable destruction on scope or context shutdown]
```

For a standard singleton, the container usually creates one instance per bean definition per container. Prototype beans are created on demand, and Spring does not automatically invoke their destruction callbacks. AOP proxy creation commonly occurs through post-processing; some bean creation paths can involve earlier references or special infrastructure. The lifecycle above deliberately omits those special cases.

**Senior-level insight:** Singleton scope is not a guarantee of thread safety. A service bean is generally shared by concurrent request threads, so keep it stateless or manage shared mutable state explicitly. Calling `new OrderService(...)` outside the container creates an ordinary object; it does not automatically receive Spring injection, lifecycle callbacks or proxy-based transaction advice. Prefer constructor injection for required dependencies and treat circular dependencies as a design issue rather than a feature to enable.

---

### Q21. How can we disable specific auto-configuration?

**Interview answer**

Spring Boot allows selective auto-configuration exclusions through `@SpringBootApplication`, `@EnableAutoConfiguration`, or the `spring.autoconfigure.exclude` configuration property. I would first inspect the condition evaluation report to confirm the source of the unwanted configuration, and prefer a documented property or a replacement bean if the objective is simply customization.

**Technical deep dive**

**Option 1 — Annotation-based exclusion (Boot 3.x example):**

```java
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.boot.autoconfigure.jdbc.DataSourceAutoConfiguration;

@SpringBootApplication(exclude = DataSourceAutoConfiguration.class)
public class Application {
    // Application entry point
}
```

**Option 2 — Property-based exclusion (Boot 3.x example):**

```properties
spring.autoconfigure.exclude=org.springframework.boot.autoconfigure.jdbc.DataSourceAutoConfiguration
```

**Version note:** In Boot 4.x, this JDBC auto-configuration moved to `org.springframework.boot.jdbc.autoconfigure.DataSourceAutoConfiguration`. Use the actual candidate name for the Boot version on your classpath. `excludeName` can be used when an auto-configuration class is not directly available as a compile-time type. Exclude actual auto-configuration candidates, not arbitrary application configuration classes.

**Production scenario:** A messaging worker accidentally includes JDBC dependencies and fails startup because Boot attempts to configure a database. If the application does not use a database, investigate and remove the unnecessary dependency first. A targeted JDBC exclusion can be appropriate if the dependency is intentionally retained for another reason. If a database is required, configure it correctly instead of suppressing the error.

**Senior-level insight:** An exclusion can have downstream effects: other auto-configurations may no longer match, and existing components may fail because their required beans are missing. Validate the entire application context and relevant integration tests after excluding infrastructure. Do not disable auto-configuration globally as a first troubleshooting step.

---

## Section 4 — Scenario-based and senior-level questions

### Q22. What happens if you define your own `DataSource` bean?

**Interview answer**

Boot's ordinary JDBC data source creation backs off when a matching application-defined `DataSource` bean is available to its missing-bean conditions. The custom bean becomes the application's data source. Other infrastructure, such as JDBC templates, transaction managers or JPA, may still be auto-configured around that bean when their own conditions match. This is conditional back-off rather than overriding an already-created default bean.

**Technical deep dive**

One way to provide a custom HikariCP data source is to configure it explicitly:

```java
@Configuration(proxyBeanMethods = false)
class DatabaseConfiguration {
    @Bean
    @ConfigurationProperties("app.datasource")
    HikariDataSource dataSource() {
        return new HikariDataSource();
    }
}
```

```properties
app.datasource.jdbc-url=${DB_URL}
app.datasource.username=${DB_USER}
app.datasource.password=${DB_PASSWORD}
app.datasource.maximum-pool-size=20
```

This uses `com.zaxxer.hikari.HikariDataSource` and requires HikariCP and the appropriate JDBC driver. `DataSource` itself is the Java SE interface `javax.sql.DataSource`, not a Jakarta EE package. The direct Hikari binding uses `jdbc-url`; Boot's conventional `spring.datasource.url` is translated through Boot's data source properties machinery. Pool size 20 is illustrative, not a production recommendation.

If two data sources are required, declare clearly named beans and use `@Qualifier` or a suitable `@Primary` for single-candidate resolution. Where independent persistence units or transaction managers are needed, configure those explicitly. Do not assume that auto-configuration creates and correctly binds separate JPA infrastructure for every custom data source.

**Senior-level insight:** Customization transfers responsibility. Verify credentials, pool lifecycle, connection acquisition timeout, health checks, database migration targets and transaction manager selection. Size pools against actual database capacity across all replicas. For standard needs, Boot's supported `spring.datasource.*` and pool-specific properties are often simpler than a custom bean. Confirm the applicable conditions using the report and integration tests.

---

### Q23. How would you debug an unexpected auto-configuration?

**Interview answer**

I would establish whether the configuration was selected, whether its conditions matched, whether a bean definition was registered, and whether bean creation failed. I would inspect the condition evaluation report, verify the resolved dependency graph and effective configuration, then reproduce the behavior in a focused context test before choosing the smallest appropriate fix.

**Technical deep dive**

1. **Read the root cause.** Find the relevant `Caused by`, missing class, unsatisfied dependency or binding exception rather than relying solely on the top-level `BeanCreationException`.
2. **Inspect auto-configuration decisions.** Run the application with `--debug` to obtain a condition report.

   ```bash
   java -jar target/application.jar --debug
   ```

3. **Check dependencies.** Look for accidentally included starters, conflicting versions or missing runtime dependencies.

   ```bash
   mvn dependency:tree
   mvn help:effective-pom
   ```

4. **Check configuration and bean candidates.** Verify active profiles, property precedence, scan boundaries, exclusions, bean types and qualifiers.
5. **Reproduce and fix.** Use an appropriate property, correct the dependency, supply a custom bean, or exclude a specific auto-configuration. Add a regression test.

With Actuator installed, enabled, appropriately exposed and secured, `/actuator/conditions` can help inspect auto-configuration decisions in an already-running application. `/actuator/beans` or configuration-related endpoints can help in a controlled environment. Do not expose diagnostic endpoints indiscriminately to public clients.

**Production scenario:** A team adds a library and a previously working application now fails at startup. The condition report shows that JDBC infrastructure became eligible because the dependency graph changed. Inspect why the library brings JDBC classes and whether the application actually needs them. Remove the unnecessary dependency or make the intended data source configuration explicit. Avoid enabling bean overriding to silence a duplicate bean error without understanding the conflict.

**Senior-level insight:** A positive match means a configuration was eligible, not that every associated bean initialized successfully. For a custom auto-configuration, `ApplicationContextRunner` is useful for testing property switches, missing classes and back-off behavior without launching a full server. A negative match may be correct and can reveal a missing prerequisite rather than a Boot bug.

---

### Q24. How would you migrate a legacy Spring application to Spring Boot?

**Interview answer**

I would migrate incrementally rather than rewrite the application. First, establish a tested behavioral baseline and inventory dependencies, configuration, servlet deployment, transactions and external integrations. Next, choose a compatible Spring Boot and Java target, introduce Boot's dependency management and bootstrap while preserving working legacy beans, then replace explicit infrastructure with Boot conventions where appropriate. Validate security, performance and deployment behavior before rollout.

**Technical deep dive**

| Phase             | Activities                                                                                                       |
| ----------------- | ---------------------------------------------------------------------------------------------------------------- |
| 1. Assess         | Inventory Java/Spring versions, XML, `web.xml`, JNDI, EJB or container integration, persistence and dependencies |
| 2. Baseline       | Capture API contracts, integration tests, transaction behavior, startup and performance metrics                  |
| 3. Align versions | Select a supported target, review migration guides, align build tooling and third-party dependencies             |
| 4. Bootstrap      | Add Boot dependency management and entry point; retain working configuration where necessary                     |
| 5. Modernize      | Migrate legacy properties, remove redundant configuration, replace unsupported APIs incrementally                |
| 6. Verify         | Test authentication, authorization, database migrations, transactions, serialization and error responses         |
| 7. Roll out       | Stage deployment, monitor regression indicators, maintain a rollback plan                                        |

Existing XML does not have to be rewritten immediately:

```java
@SpringBootApplication
@ImportResource("classpath:legacy-context.xml")
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

An existing WAR can remain a WAR during a first migration stage where supported. A typical servlet-based Boot WAR setup uses `SpringBootServletInitializer` and appropriate build/container configuration. Switch to an executable JAR only when that deployment model is suitable.

**Version-specific considerations:** For a Boot 2 to Boot 3 migration, Spring Framework 6 and Java 17 or later are required, and relevant Java EE APIs move from `javax.*` to `jakarta.*` (for example Servlet and JPA). Review Spring Security and Hibernate changes. Do not blindly rename Java SE packages such as `javax.sql`. For a later major upgrade, review the target release's additional changes and migration guide; do not treat the Boot 3 requirements as a complete checklist for Boot 4 or later.

**Senior-level insight:** Preserve behavior before optimizing configuration. Compare API contracts, transaction isolation and rollback rules, security filter ordering, connection pool characteristics, and production telemetry. Where a schema migration cannot be reversed easily, use backward-compatible schema changes to keep rollback feasible. A Boot migration is not automatically a microservices migration; changing architecture and runtime at the same time increases risk.

---

### Q25. Does Spring Boot require Tomcat?

**Interview answer**

No. Tomcat is a common default embedded servlet container for Spring Boot MVC applications, not a universal dependency of Spring Boot. Servlet applications can use other supported servlet containers, reactive applications commonly use Reactor Netty, and non-web Boot applications do not need an HTTP server at all.

**Technical deep dive**

| Application type            | Common runtime                                                                                            |
| --------------------------- | --------------------------------------------------------------------------------------------------------- |
| Servlet MVC                 | Tomcat by default, or a supported alternative such as Jetty                                               |
| Reactive WebFlux            | Reactor Netty by default with the conventional reactive starter; supported alternatives depend on version |
| Non-web worker or batch job | No embedded HTTP server required                                                                          |
| Traditional servlet WAR     | Compatible external servlet container                                                                     |

For example, a Boot 3.x Maven MVC application can switch to Jetty by excluding the default Tomcat starter and adding the Jetty starter:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
    <exclusions>
        <exclusion>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-tomcat</artifactId>
        </exclusion>
    </exclusions>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-jetty</artifactId>
</dependency>
```

Use the matching Boot dependency management and check server support for your selected version. Supported servers and starter conventions can change across major Boot releases. For a non-web application, omit unnecessary web dependencies and optionally set `spring.main.web-application-type=none`.

**Senior-level insight:** Choose a server or stack based on workload, ecosystem compatibility, operational expertise and measured performance, not a generic claim that one is always faster. If both conventional MVC and WebFlux starters are present, Boot normally chooses the servlet application type; adding WebFlux does not automatically convert blocking code into a reactive service. Confirm the actual `WebApplicationType`, server factory and dependency graph if the chosen runtime surprises you.

---

### Q26. Does Spring Boot eliminate all configuration?

**Interview answer**

No. Spring Boot reduces routine infrastructure configuration through defaults and auto-configuration, but application-specific configuration remains the developer's responsibility. Database connectivity, security rules, external service credentials, timeouts, resource limits and business policies must still be deliberately configured. Convention over configuration is not configuration-free development.

**Technical deep dive**

```yaml
spring:
  application:
    name: order-service
  datasource:
    url: ${DB_URL}
    username: ${DB_USER}
    password: ${DB_PASSWORD}
server:
  port: 8080
payments:
  base-url: ${PAYMENTS_BASE_URL}
```

The first settings use standard Boot configuration; `payments.base-url` is an application-defined property. Define a corresponding typed configuration class and register it, for example with `@ConfigurationPropertiesScan`:

```java
@ConfigurationProperties(prefix = "payments")
@Validated
public record PaymentProperties(@NotNull URI baseUrl) {}
```

This illustrative Boot 3+ record uses `java.net.URI` and `jakarta.validation.constraints.NotNull`. It requires suitable validation dependencies, and the application should also validate scheme, host and other business constraints if needed.

**Senior-level insight:** Externalized configuration enables the same built artifact to run in multiple environments, but it introduces precedence and operational risks. Prefer typed, validated properties, secure secret injection and clear configuration ownership. Do not commit credentials to Git. For important environment-specific settings, use deployment validation and integration tests rather than depending on undocumented defaults. Treat failing fast on invalid required configuration as a feature; it is safer than silently starting with an unintended target or insecure fallback.

---

### Q27. Why might an organization choose a modular monolith instead of microservices?

**Interview answer**

A modular monolith combines explicit business-module boundaries with a single deployable application. It is often preferable when teams are small, domain boundaries are evolving, independent scaling is not essential, or the organization wants to avoid distributed-system complexity. Spring Boot can support either architecture; the correct choice depends on business and operational requirements.

**Technical deep dive**

```text
com.example.shop
├── orders/
│   ├── api/
│   └── internal/
├── inventory/
│   ├── api/
│   └── internal/
└── billing/
    ├── api/
    └── internal/
```

Modules communicate through defined interfaces or application events instead of accessing each other's internal repositories and models indiscriminately. Spring Modulith or architectural tests can help verify module boundaries. A single deployment can still run multiple replicas behind a load balancer.

| Concern           | Modular monolith                             | Microservices                                                      |
| ----------------- | -------------------------------------------- | ------------------------------------------------------------------ |
| Deployment        | One coordinated deployable                   | Independently deployable services when designed well               |
| Communication     | Mostly in-process                            | Network calls and messaging                                        |
| Transactions      | Local database transactions often feasible   | Cross-service consistency typically needs explicit coordination    |
| Scaling           | Generally scales whole deployment            | Can scale individual service workloads                             |
| Failure isolation | Shared process and deployment risks          | Potential isolation, but cascading failures are possible           |
| Operations        | Simpler initial deployment and observability | More service discovery, observability and operational coordination |

**Senior-level insight:** A modular monolith is not simply a monolith with separate folders. It requires enforceable dependency direction, defined module APIs, clear data ownership and controlled cross-module interactions. Extract services when evidence supports independent scaling, deployment, fault isolation or team ownership. The trade-off is not 'old versus modern'; it is simplicity and local consistency versus independently operated boundaries and their coordination costs. Start from measurable requirements and document architectural decisions.

---

### Q28. Does Spring Boot guarantee production readiness?

**Interview answer**

No. Spring Boot supplies production-oriented building blocks, including Actuator, health indicators, metrics, externalized configuration and lifecycle integration. Production readiness is an engineering outcome involving application security, availability, observability, resilience, data integrity, performance and operational procedures. A successfully started Boot application is only one part of that outcome.

**Technical deep dive**

| Area          | Production considerations                                                                     |
| ------------- | --------------------------------------------------------------------------------------------- |
| Security      | Authentication and authorization, TLS, least privilege, input validation, dependency patching |
| Secrets       | External secret storage, access control and rotation                                          |
| Observability | Structured logs, request correlation, metrics, traces, useful alerts                          |
| Health        | Separate liveness and readiness semantics; appropriate dependency checks                      |
| Resilience    | Timeouts, bounded retries, backpressure, idempotency and circuit breakers where appropriate   |
| Database      | Pool sizing, indexes, migrations, backups, restore testing and transaction boundaries         |
| Performance   | Load tests, latency targets, memory/CPU limits and capacity planning                          |
| Deployment    | Graceful shutdown, rollout strategy, smoke tests, rollback and incident runbooks              |

A typical starting point when Actuator is installed is a restricted endpoint exposure policy:

```properties
management.endpoints.web.exposure.include=health,info
management.endpoint.health.show-details=never
management.endpoint.health.probes.enabled=true
```

These properties control selected Actuator behavior; they do not establish an authentication or network access policy by themselves. Apply appropriate security and infrastructure controls. The probes setting enables availability-related probe groups where supported.

**Senior-level insight:** Liveness should generally not depend on shared external services such as a database, because a database outage could trigger a restart storm. Readiness should reflect whether this particular instance can safely serve its intended traffic, with carefully chosen dependency checks. Retries without deadlines, backoff, jitter and idempotency can amplify failure rather than improve reliability. Define service-level objectives and alert on user-visible symptoms, not merely process existence. Test realistic failure modes and graceful shutdown before production deployment.

---

### Q29. Can Dependency Injection be implemented without Spring?

**Interview answer**

Yes. Dependency Injection is a design technique, not a Spring-specific feature. A class declares its dependencies through its constructor, setter or factory method, and another component supplies them. We can manually assemble an object graph in Java without any container. Spring automates this wiring and adds lifecycle, scope, configuration and other infrastructure capabilities.

**Technical deep dive**

```java
interface PaymentGateway {
    void charge();
}

final class OrderService {
    private final PaymentGateway gateway;

    OrderService(PaymentGateway gateway) {
        this.gateway = Objects.requireNonNull(gateway);
    }

    void placeOrder() {
        gateway.charge();
    }
}

final class Main {
    public static void main(String[] args) {
        PaymentGateway gateway = () -> System.out.println("Payment processed");
        OrderService orderService = new OrderService(gateway);
        orderService.placeOrder();
    }
}
```

The `main` method acts as the composition root. It chooses and constructs dependencies, and business logic receives them rather than performing lookup or construction itself. Unit testing does not require Spring:

```java
@Test
void delegatesPayment() {
    PaymentGateway gateway = mock(PaymentGateway.class);
    OrderService service = new OrderService(gateway);

    service.placeOrder();

    verify(gateway).charge();
}
```

The test uses JUnit and Mockito with appropriate imports/dependencies. Manual DI keeps object dependencies visible and is reasonable for small object graphs; larger graphs may benefit from automated configuration, scoping and lifecycle management.

**Senior-level insight:** Distinguish Dependency Injection from the Dependency Inversion Principle (DIP). DI describes how dependencies are supplied; DIP encourages higher-level policy to depend on abstractions rather than lower-level details. A constructor-injected concrete dependency still uses DI, though it may not fully decouple the design. A Spring-free unit test verifies business behavior but cannot prove Spring proxy advice, property binding, transaction boundaries or actual bean wiring. Use focused integration tests for those framework behaviors.

---

## Senior interview revision checklist

Before moving to Day 02, practice answering the following without reading the notes:

- [ ] Explain the historical motivation for Spring without mischaracterizing modern Jakarta EE.
- [ ] Differentiate a POJO, Spring bean, IoC, DI and DIP.
- [ ] Explain which capabilities belong to Spring Framework, Spring Boot and separate ecosystem projects.
- [ ] Distinguish starters, dependency management, auto-configuration and executable packaging.
- [ ] Describe the application startup sequence and explain why started and ready are not the same.
- [ ] Explain how component scanning and auto-configuration reach the bean definition registry.
- [ ] Describe missing-bean back-off, qualifiers, primary candidates and configuration ordering.
- [ ] Explain how to debug missing beans and unexpected auto-configuration without guessing.
- [ ] Discuss trade-offs for embedded servers, custom data sources, modular monoliths and microservices.
- [ ] Explain why transaction management, production readiness and thread safety require deliberate engineering.

### How to structure a senior-level interview answer

A strong response generally follows this sequence:

1. **Definition:** State what the mechanism is in one or two sentences.
2. **Internal behavior:** Explain how Spring implements it, with relevant classes or annotations.
3. **Practical example:** Connect the mechanism to a real application scenario.
4. **Limitations:** Explain an edge case, trade-off or failure mode.
5. **Decision:** Describe how you would choose, diagnose or verify the approach in a production system.

Use the short answers to practice a 30–60 second response. Expand into the technical deep dives when the interviewer asks follow-up questions. Use examples from your own projects when appropriate; do not present the illustrative scenarios here as personal work experience.

## References

Official documentation and further reading for the mechanisms discussed above:

| Reference                                                                                                                                               | Relevant questions   |
| ------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------- |
| [Spring Framework overview and design philosophy](https://docs.spring.io/spring-framework/reference/overview.html)                                      | Q1–Q6, Q10           |
| [Spring IoC container and beans](https://docs.spring.io/spring-framework/reference/core/beans/introduction.html)                                        | Q1, Q4, Q9, Q20, Q29 |
| [Container overview and configuration metadata](https://docs.spring.io/spring-framework/reference/core/beans/basics.html)                               | Q9, Q16, Q18, Q20    |
| [Bean definitions](https://docs.spring.io/spring-framework/reference/core/beans/definition.html)                                                        | Q20                  |
| [Bean scopes](https://docs.spring.io/spring-framework/reference/core/beans/factory-scopes.html)                                                         | Q20                  |
| [Spring AOP proxying mechanisms](https://docs.spring.io/spring-framework/reference/core/aop/proxying.html)                                              | Q3, Q20              |
| [Spring declarative transaction management](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative.html)                 | Q3, Q22, Q24         |
| [Spring Boot project overview](https://spring.io/projects/spring-boot)                                                                                  | Q7–Q13               |
| [Spring projects](https://spring.io/projects)                                                                                                           | Q14                  |
| [SpringApplication and application events](https://docs.spring.io/spring-boot/reference/features/spring-application.html)                               | Q15                  |
| [Using @SpringBootApplication](https://docs.spring.io/spring-boot/reference/using/using-the-springbootapplication-annotation.html)                      | Q16, Q18             |
| [Spring Boot auto-configuration and exclusions](https://docs.spring.io/spring-boot/reference/using/auto-configuration.html)                             | Q17–Q19, Q21–Q23     |
| [Creating your own auto-configuration and testing conditions](https://docs.spring.io/spring-boot/reference/features/developing-auto-configuration.html) | Q17–Q19, Q23         |
| [Spring Boot externalized configuration](https://docs.spring.io/spring-boot/reference/features/external-config.html)                                    | Q11, Q26             |
| [Embedded web servers](https://docs.spring.io/spring-boot/how-to/webserver.html)                                                                        | Q12, Q25             |
| [Data access how-to guides](https://docs.spring.io/spring-boot/how-to/data-access.html)                                                                 | Q22                  |
| [Traditional deployment and migration](https://docs.spring.io/spring-boot/how-to/deployment/traditional-deployment.html)                                | Q24                  |
| [Spring Boot 3.0 migration guide](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-3.0-Migration-Guide)                                  | Q17, Q24             |
| [Spring Modulith](https://spring.io/projects/spring-modulith)                                                                                           | Q27                  |
| [Actuator endpoints and exposure](https://docs.spring.io/spring-boot/reference/actuator/endpoints.html)                                                 | Q23, Q28             |

> Documentation links generally point to the current reference documentation. Select the version that matches your application's Spring Boot and Spring Framework releases before copying version-specific configuration or imports.

---

[Back to Day 01 learning chapter](README.md)
