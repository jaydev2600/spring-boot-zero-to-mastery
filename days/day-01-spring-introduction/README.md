# Day 01 — Introduction to Spring Framework and Spring Boot

**Directory:** `day-01-spring-introduction/`  
**Level:** Fundamental to intermediate  
**Focus:** Enterprise Java development, Spring architecture and interview preparation  
**Prerequisites:** Core Java, OOP, interfaces and basic design patterns

## Table of contents

1. [Learning objectives](#1-learning-objectives)
2. [What is Spring Framework and Spring Boot?](#2-what-is-spring-framework-and-spring-boot)
3. [Internal working](#3-internal-working)
4. [Real-world use cases](#4-real-world-use-cases)
5. [Key takeaways](#5-key-takeaways)
6. [Interview QA](#6-interview-qa)
7. [References](#6-references)

---

## 1. Learning objectives

By the end of this chapter, you should be able to understand:

- Evolution of Java enterprise development.
- Challenges in traditional Java application development.
- Problems solved by the Spring Framework.
- Spring Framework architecture and its modules.
- Differences between Spring Framework and Spring Boot.
- Internal working of Spring and Spring Boot.
- Convention over configuration.
- Advantages and real-world use cases of Spring.

---

## 2. What is Spring Framework and Spring Boot?

### 2.1 Evolution of Java enterprise development

Before understanding Spring, it is important to understand why Spring was introduced in the Java ecosystem.

```mermaid
flowchart LR
    classDef wideBox min-width:260px,padding:12px

    A["1995 — Core Java<br/>Object-oriented and platform-independent development"]:::wideBox
    B["1999 — J2EE<br/>Servlets, JSP, JDBC and EJB"]:::wideBox
    C["2003 — Spring Framework<br/>Lightweight, POJO-based development with IoC and DI"]:::wideBox
    D["2006 — Java EE<br/>Simpler enterprise programming"]:::wideBox
    E["2014 — Spring Boot<br/>Auto-configuration and standalone applications"]:::wideBox
    F["2018 onward — Modern enterprise development<br/>Jakarta EE, cloud-native apps, containers and microservices"]:::wideBox
    A --> B --> C --> D --> E --> F
```

#### Traditional Java enterprise development

Before Spring, enterprise applications commonly used technologies such as:

| Technology          | Responsibility                       |
| ------------------- | ------------------------------------ |
| Servlets            | Handling HTTP requests and responses |
| JSP                 | Generating dynamic web pages         |
| JDBC                | Database communication               |
| EJB                 | Enterprise business logic            |
| JNDI                | Resource and component lookup        |
| JMS                 | Messaging between applications       |
| Application servers | Deployment and enterprise services   |

These technologies provided enterprise capabilities, but early J2EE development was often complex.

Common challenges included extensive XML configuration, heavyweight component models, manual dependency management, boilerplate code and difficulties with isolated unit testing.

Spring emerged in 2003 as a response to the complexity of early J2EE development. Modern Spring and Jakarta EE are complementary technologies rather than necessarily competing alternatives. See the [Spring Framework overview][spring-overview].

### 2.2 What is the Spring Framework?

The **Spring Framework** is an open-source, modular Java application framework that provides infrastructure support for building enterprise applications.

It allows developers to concentrate on business requirements while the framework manages common infrastructure responsibilities.

Its foundation consists of two important concepts:

- **Inversion of Control (IoC):** Transferring control of object management to the framework.
- **Dependency Injection (DI):** Providing objects with their required dependencies from an external source.

Spring also provides support for transaction management, web development, database integration, testing, messaging and aspect-oriented programming.

### 2.3 Problems Spring solves

| Problem                             | Spring solution                          |
| ----------------------------------- | ---------------------------------------- |
| Tight coupling between classes      | Dependency Injection                     |
| Manual object creation              | IoC Container                            |
| Complex object lifecycle management | Spring Bean lifecycle                    |
| Repeated database boilerplate       | `JdbcTemplate`                           |
| Manual transaction management       | `@Transactional`                         |
| Repeated cross-cutting logic        | Aspect-Oriented Programming              |
| Complex web request handling        | Spring MVC                               |
| Difficult unit testing              | Dependency Injection and testing support |
| Complex application configuration   | Java and annotation-based configuration  |

#### Example: Without Spring

```java
public class OrderService {

    private PaymentService paymentService =
            new PaymentService();

    public void placeOrder() {
        paymentService.processPayment();
    }
}
```

In this example, `OrderService` is directly responsible for creating its dependency.

Problems:

- Tight coupling with a concrete implementation.
- Difficult to replace the payment implementation.
- Difficult to mock the dependency in unit tests.
- Object creation and business logic responsibilities are mixed.

#### Example: With Spring

```java
public interface PaymentService {

    void processPayment();
}
```

```java
@Service
public class CreditCardPaymentService
        implements PaymentService {

    @Override
    public void processPayment() {
        System.out.println("Payment processed");
    }
}
```

```java
@Service
public class OrderService {

    private final PaymentService paymentService;

    public OrderService(PaymentService paymentService) {
        this.paymentService = paymentService;
    }

    public void placeOrder() {
        paymentService.processPayment();
    }
}
```

```mermaid
flowchart LR
    subgraph Without["Without Spring"]
        direction TB
        A[OrderService] -->|"new PaymentService()"| B[PaymentService]
    end
    subgraph With["With Spring"]
        direction TB
        C[IoC Container] -->|Creates| D[CreditCardPaymentService]
        C -->|Injects dependency| E[OrderService]
        E -->|Uses interface| D
    end
```

Spring creates and manages the registered objects and injects the appropriate `PaymentService` implementation into `OrderService`.

**Constructor injection** also makes the class easier to test without starting Spring. Dependency Injection itself is a design technique and can be implemented without a framework.

### 2.4 What is Spring Boot?

**Spring Boot** is an opinionated framework built on top of the Spring Framework that simplifies the development, configuration, execution and deployment of Spring applications.

Spring Framework was introduced in 2003, while Spring Boot 1.0 was officially released on April 1, 2014.

Spring Boot simplifies Spring development through the following features:

| Feature                    | Description                                                                  |
| -------------------------- | ---------------------------------------------------------------------------- |
| Auto-configuration         | Automatically configures infrastructure based on dependencies and conditions |
| Starter dependencies       | Groups commonly required libraries                                           |
| Embedded servers           | Enables standalone web application execution                                 |
| Dependency management      | Manages compatible library versions                                          |
| Spring Boot Actuator       | Provides health checks, metrics and monitoring                               |
| Externalized configuration | Supports properties, YAML and environment variables                          |
| Executable JAR             | Simplifies application packaging and deployment                              |

Spring Boot eliminates much of the repetitive configuration required when setting up Spring applications. See the [Spring Boot project][spring-boot-project].

### 2.5 Spring Framework vs Spring Boot

| Feature                | Spring Framework                      | Spring Boot                         |
| ---------------------- | ------------------------------------- | ----------------------------------- |
| Primary purpose        | Enterprise application infrastructure | Simplified Spring development       |
| Configuration          | Explicit configuration                | Conditional auto-configuration      |
| Dependency management  | Developer-managed or BOM-based        | Curated dependency versions         |
| Server configuration   | Explicit setup                        | Embedded server support             |
| Deployment             | JAR or WAR                            | Executable JAR or WAR               |
| XML configuration      | Supported but optional                | Supported but generally unnecessary |
| Monitoring             | Requires additional setup             | Actuator support                    |
| Development speed      | More initial setup                    | Faster initial setup                |
| Configuration approach | Flexible                              | Opinionated defaults                |
| IoC and DI             | Native support                        | Uses Spring Framework               |

```mermaid
flowchart LR
    A["Your Application<br/>Business logic · Controllers · Services"]
    B["Spring Boot<br/>Auto-configuration · Starters · Actuator"]
    C["Spring Framework<br/>IoC · DI · AOP · MVC · Transactions"]
    D["Java / JVM"]
    A --> B --> C --> D
```

> **Important:** Spring Boot is not a replacement for the Spring Framework. It uses the Spring Framework as its foundation.

### 2.6 Convention over configuration

**Convention over configuration** is a software design principle in which a framework provides sensible default configurations so that developers need to explicitly configure only the things that differ from those defaults.

For example, consider a typical Spring Boot MVC application with Tomcat.

| Configuration      | Default behavior                              |
| ------------------ | --------------------------------------------- |
| Web server         | Embedded Tomcat with the usual MVC starter    |
| Server port        | 8080                                          |
| Configuration file | `application.properties` or YAML              |
| Component scanning | Application class package and its subpackages |
| Logging            | Default logging configuration                 |
| Bean scope         | Singleton                                     |

If you want to change the default server port, you can simply configure:

**`application.properties`**

```properties
server.port=9090
spring.application.name=order-service
```

There is no need to manually configure the underlying web server for this change.

Spring Boot supports overriding its defaults through properties, environment variables, command-line arguments and custom configuration.

> Convention over configuration does not mean zero configuration. It means configuration when necessary.

---

## 3. Internal working

### 3.1 Spring Framework architecture and modules

Spring Framework follows a modular architecture. Developers can select the modules required by their applications.

```mermaid
flowchart TD
    subgraph WEB["Web Layer"]
        W["Spring Web · Spring MVC · WebFlux · WebSocket"]
    end
    subgraph DATA["Data Access and Integration"]
        D["JDBC · ORM · Transactions · JMS · R2DBC · OXM"]
    end
    subgraph CROSS["Cross-cutting Infrastructure"]
        A["AOP · Aspects · Messaging"]
    end
    subgraph CORE["Core Container"]
        C["Core · Beans · Context · SpEL"]
    end
    T["Spring Test — Unit, Integration and MVC Testing"]
    W --> C
    D --> C
    A --> C
    T -.-> C
    T -.-> W
    T -.-> D
```

_Simplified functional architecture; this is not an exhaustive dependency graph._

#### A. Core Container

The Core Container is the foundation of Spring. It provides object creation, dependency management and application configuration.

| Module                   | Responsibility                                     |
| ------------------------ | -------------------------------------------------- |
| `spring-core`            | Fundamental utilities and infrastructure           |
| `spring-beans`           | Bean creation and dependency injection             |
| `spring-context`         | ApplicationContext, events and resource management |
| `spring-context-support` | Additional integration support                     |
| `spring-expression`      | Spring Expression Language (SpEL)                  |

Important interfaces:

- `BeanFactory`
- `ApplicationContext`

#### B. Aspect-Oriented Programming (AOP)

AOP separates cross-cutting concerns from business logic.

| Module           | Responsibility                          |
| ---------------- | --------------------------------------- |
| `spring-aop`     | Proxy-based aspect-oriented programming |
| `spring-aspects` | AspectJ integration                     |

Common applications include logging, transaction management, auditing and method execution monitoring.

For example:

```java
@Transactional
public void transferMoney() {
    debitAccount();
    creditAccount();
}
```

With annotation-driven transaction management enabled, Spring can manage transaction boundaries through a proxy rather than requiring manual transaction handling inside the business method.

#### C. Data Access and Integration

These modules simplify database communication, persistence and integration with external systems.

| Module         | Responsibility                      |
| -------------- | ----------------------------------- |
| `spring-jdbc`  | JDBC abstraction                    |
| `spring-orm`   | ORM and JPA integration             |
| `spring-tx`    | Transaction management              |
| `spring-jms`   | Java messaging integration          |
| `spring-r2dbc` | Reactive relational database access |
| `spring-oxm`   | Object-to-XML mapping               |

#### D. Web Layer

These modules support web applications and RESTful APIs.

| Module             | Responsibility                  |
| ------------------ | ------------------------------- |
| `spring-web`       | Common web infrastructure       |
| `spring-webmvc`    | Servlet-based MVC applications  |
| `spring-webflux`   | Reactive web applications       |
| `spring-websocket` | Bidirectional web communication |

#### E. Messaging and Instrumentation

| Module              | Responsibility                         |
| ------------------- | -------------------------------------- |
| `spring-messaging`  | Message-based application abstractions |
| `spring-instrument` | JVM class instrumentation support      |

#### F. Testing

The `spring-test` module provides support for unit and integration testing, including application context testing, mock objects and Spring MVC testing.

These module groupings represent the major functional areas of the framework, rather than an exhaustive dependency graph. See the [Spring Framework documentation][spring-framework-docs].

### 3.2 Spring Framework vs Spring ecosystem

A common interview mistake is assuming that every Spring project is a module of the Spring Framework.

```mermaid
flowchart TD
    A[Spring Ecosystem]
    A --> B["Spring Framework<br/>Core infrastructure"]
    A --> C["Spring Boot<br/>Application bootstrapping"]
    A --> D["Spring Data<br/>Data access abstraction"]
    A --> E["Spring Security<br/>Authentication and authorization"]
    A --> F["Spring Cloud<br/>Distributed systems"]
    A --> G["Spring Batch<br/>Batch processing"]
    A --> H["Spring Integration<br/>Enterprise integration"]
    A --> I["Spring for Apache Kafka<br/>Event streaming"]
```

Spring Data JPA, Spring Security, Spring Cloud and Spring Boot are separate projects in the Spring ecosystem, not core Spring Framework modules.

### 3.3 How does Spring Framework work internally?

The IoC Container is responsible for creating, configuring and managing application objects known as Spring Beans.

```mermaid
flowchart LR
    A["Configuration Metadata<br/>XML · Annotations · Java configuration"]
    B["Bean Definition Registration<br/>Class, scope and configuration metadata"]
    C["Spring IoC Container<br/>ApplicationContext / BeanFactory"]
    D["Bean Instantiation and Dependency Injection"]
    E["Bean Initialization and Post-processing<br/>Lifecycle callbacks and proxies where required"]
    F[Application Ready]
    A --> B --> C --> D --> E --> F
```

##### Step 1: Read configuration metadata

Spring obtains configuration information through XML, Java-based configuration or annotations.

##### Step 2: Register bean definitions

Spring registers metadata describing how managed objects should be created and configured.

##### Step 3: Instantiate beans

The IoC Container creates objects based on their bean definitions and scopes. Constructor dependencies are resolved as part of instantiation.

##### Step 4: Inject dependencies

Spring resolves and supplies dependencies, including setter and field dependencies where configured.

##### Step 5: Initialize beans

Spring processes lifecycle callbacks, bean post-processors and creates proxies where applicable.

##### Step 6: Provide managed beans

The initialized beans become available for application use.

This is a simplified lifecycle. Lazy beans and prototype beans may be created later rather than during application startup. See the [Spring IoC Container documentation][spring-ioc].

### 3.4 How does Spring Boot work internally?

Every typical standalone Spring Boot application starts with a main class.

```java
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class Application {

    public static void main(String[] args) {

        SpringApplication.run(Application.class, args);
    }
}
```

#### Understanding `@SpringBootApplication`

```mermaid
flowchart TD
    A["@SpringBootApplication"]
    A --> B["@SpringBootConfiguration<br/>Configuration registration"]
    A --> C["@EnableAutoConfiguration<br/>Automatic configuration"]
    A --> D["@ComponentScan<br/>Component discovery"]
    B --> E["@Configuration"]
```

| Annotation                 | Responsibility                           |
| -------------------------- | ---------------------------------------- |
| `@SpringBootConfiguration` | Identifies the application configuration |
| `@EnableAutoConfiguration` | Enables conditional auto-configuration   |
| `@ComponentScan`           | Discovers Spring components              |

`@SpringBootConfiguration` is itself based on `@Configuration`. See [Using the @SpringBootApplication annotation][spring-boot-annotation].

#### Spring Boot startup flow

```mermaid
flowchart LR
    A["1. main()<br/>JVM invokes the application entry point"]
    B["2. SpringApplication.run()<br/>Initializes the bootstrap process"]
    C["3. Prepare Environment<br/>Load properties, profiles and environment variables"]
    D["4. Create ApplicationContext<br/>Select the appropriate context type"]
    E["5. Refresh ApplicationContext<br/>Process configuration, scanning and bean definitions"]
    F["6. Initialize Infrastructure and Beans<br/>Start the embedded server for a typical web app"]
    G["7. Execute Application Runners<br/>ApplicationRunner and CommandLineRunner"]
    H["8. Application Ready<br/>Startup completes"]
    A --> B --> C --> D --> E --> F --> G --> H
```

#### How does auto-configuration work?

Spring Boot evaluates configuration conditions based on factors such as:

- Classes available on the classpath.
- Existing Spring Beans.
- Application properties.
- Application type.
- Available resources.

For example:

```java
@AutoConfiguration
@ConditionalOnClass(PaymentClient.class)
public class PaymentAutoConfiguration {

    @Bean
    @ConditionalOnMissingBean(PaymentClient.class)
    public PaymentClient paymentClient() {
        return new PaymentClient();
    }
}
```

In this illustrative example, Spring Boot registers the default `PaymentClient` bean only when the relevant class is available and a matching bean has not already been registered, provided this auto-configuration has been registered for discovery.

This allows applications to replace many auto-configured defaults with their own implementations. See the [Spring Boot auto-configuration documentation][spring-boot-auto].

---

## 4. Real-world use cases

### 4.1 E-commerce application

Consider an e-commerce platform containing product management, customer management, order processing, inventory and payment services.

```mermaid
flowchart LR
    A["Client — Web / Mobile"]
    B["Controller Layer<br/>Spring MVC / REST API"]
    C["Service Layer<br/>Business logic · IoC · DI · Transactions"]
    D["Repository Layer<br/>Spring Data JPA / Hibernate"]
    E[(Database)]
    A --> B --> C --> D --> E
```

_Typical layered Spring Boot application architecture._

| Spring technology    | Usage                                   |
| -------------------- | --------------------------------------- |
| Spring Core          | Manage services and dependencies        |
| Spring Boot          | Bootstrap and configure the application |
| Spring MVC           | Expose REST endpoints                   |
| Spring Data JPA      | Perform database operations             |
| Spring Transactions  | Maintain transaction boundaries         |
| Spring Security      | Protect APIs and customer information   |
| Spring Boot Actuator | Monitor application health              |

### 4.2 Industry use cases

| Industry           | Application                         | Spring technologies        |
| ------------------ | ----------------------------------- | -------------------------- |
| Banking            | Account management and transactions | Spring Data, AOP, Security |
| E-commerce         | Order and inventory management      | Spring Boot, MVC, Data JPA |
| Healthcare         | Patient management systems          | Spring MVC, Security       |
| Insurance          | Policy and claim processing         | Spring Boot, Batch         |
| Logistics          | Shipment tracking                   | Spring Boot, Kafka         |
| SaaS               | Distributed backend services        | Spring Boot, Cloud         |
| Finance            | Scheduled report processing         | Spring Batch               |
| Telecommunications | Event-driven applications           | Spring for Apache Kafka    |

### 4.3 Advantages of Spring

- Loose coupling and maintainable application design.
- Improved testability.
- Reduced boilerplate code.
- Modular and flexible architecture.
- Declarative transaction management.
- Integration with third-party technologies.
- Support for monolithic and microservice architectures.
- Simplified configuration and deployment through Spring Boot.
- Production monitoring capabilities.

### 4.4 Limitations and trade-offs

For an experienced developer, understanding the limitations is equally important.

| Limitation                    | Impact                                               |
| ----------------------------- | ---------------------------------------------------- |
| Learning curve                | Requires understanding of multiple abstractions      |
| Auto-configuration complexity | Can make debugging difficult                         |
| Memory consumption            | Framework infrastructure adds overhead               |
| Startup overhead              | Context initialization can increase startup time     |
| Proxy limitations             | Self-invocation can bypass proxy-based advice        |
| Dependency complexity         | Additional libraries require careful maintenance     |
| Overengineering               | Unnecessary framework components increase complexity |

Spring Boot does not automatically make an application scalable, secure or production-ready. These qualities also depend on application architecture and engineering practices.

---

## 5. Key takeaways

- Spring Framework was introduced to simplify enterprise Java development.
- IoC and Dependency Injection form the foundation of Spring.
- Spring manages application objects through its IoC Container.
- Spring Framework follows a modular architecture.
- Spring Boot is built on top of the Spring Framework.
- Spring Boot simplifies configuration through starters, auto-configuration and convention over configuration.
- Auto-configuration is conditional and customizable.
- Spring Boot supports both monolithic and microservice architectures.
- Spring Framework and the Spring ecosystem are not the same thing.
- Understanding Spring internals is essential for debugging and senior-level development.

**Remember the fundamental relationship:**

```text
Java
  └── Spring Framework
        └── Spring Boot
              └── Your Application
```

Java provides the programming platform. Spring Framework provides the application infrastructure. Spring Boot simplifies the configuration and execution of that infrastructure.

---

## 6. Interview QA

[Interview QA](INTERVIEW-QA.md)

---

## 7. References

| Resource                                                     | Description                                 |
| ------------------------------------------------------------ | ------------------------------------------- |
| [Spring Framework Overview][spring-overview]                 | Introduction, history and design philosophy |
| [Spring Framework Documentation][spring-framework-docs]      | Framework modules and architecture          |
| [Spring Boot Official Website][spring-boot-project]          | Spring Boot features                        |
| [Spring Boot Documentation][spring-boot-docs]                | Configuration and internal concepts         |
| [Spring IoC Container][spring-ioc]                           | IoC, beans and dependency injection         |
| [Spring Boot Auto-configuration][spring-boot-auto]           | Automatic configuration mechanism           |
| [Spring Boot Application Annotation][spring-boot-annotation] | Main application annotation                 |
| [Spring Initializr](https://start.spring.io/)                | Spring Boot project generation              |
| [Spring Projects](https://spring.io/projects)                | Complete Spring ecosystem                   |

[spring-overview]: https://docs.spring.io/spring-framework/reference/overview.html
[spring-framework-docs]: https://docs.spring.io/spring-framework/reference/
[spring-boot-project]: https://spring.io/projects/spring-boot
[spring-boot-docs]: https://docs.spring.io/spring-boot/reference/
[spring-ioc]: https://docs.spring.io/spring-framework/reference/core/beans/introduction.html
[spring-boot-auto]: https://docs.spring.io/spring-boot/reference/using/auto-configuration.html
[spring-boot-annotation]: https://docs.spring.io/spring-boot/reference/using/using-the-springbootapplication-annotation.html

> **Chapter scope:** The explanations are version-independent where possible. Architecture diagrams and code snippets are simplified teaching examples, not a complete executable project.

---

**Next — Day 02: Building Your First Spring Boot Application**

`day-02-first-spring-boot-application/`

Project initialization, Maven, starter dependencies, `pom.xml`, project directory structure, application entry point and building your first REST endpoint.
