# Day 02: First Spring Boot Application

**Series:** Spring Framework & Spring Boot — Zero to Advanced  
**Level:** Beginner to Senior Java Developer  
**Prerequisites:** Java fundamentals and Day 01 — Spring Framework Introduction  
**Learning baseline:** Java 21, Spring Boot 3.5.16, and Maven

This lesson follows an application from project generation and Maven dependency resolution through executable JAR packaging, Spring Boot startup, and REST request processing. Interview questions progress from fundamentals to scenarios suitable for a Java developer with approximately five years of experience.

> **Version scope:** All complete code examples, dependency names, and test imports in this file target Spring Boot 3.5.16. This is a released version compatible with Java 21. It was the final open-source release of the 3.5 generation; the examples preserve the original lesson's learning baseline. When using a newer major version from Initializr, follow that version's dependencies and testing documentation consistently. See the [release announcement](https://spring.io/blog/2026/06/25/spring-boot-3-5-16-available-now/) and [system requirements](https://docs.spring.io/spring-boot/3.5/system-requirements.html).

## Table of contents

1. [Learning objectives](#1-learning-objectives)
2. [What is Spring Initializr and Maven?](#2-what-is-spring-initializr-and-maven)
3. [Internal working](#3-internal-working)
4. [Code examples — Creating your first REST API](#4-code-examples--creating-your-first-rest-api)
5. [Real-world use cases](#5-real-world-use-cases)
6. [Common mistakes](#6-common-mistakes)
7. [Interview questions](#7-interview-questions)
8. [Key takeaways](#8-key-takeaways)
9. [References](#9-references)

---

## 1. Learning objectives

By the end of this lesson, you should be able to:

- Generate a Spring Boot project using Spring Initializr.
- Understand the standard Maven project structure.
- Explain `pom.xml`, dependencies, plugins, and Spring Boot starters.
- Explain Maven lifecycles, build phases, and plugin goals.
- Understand direct and transitive dependency resolution.
- Explain how Maven manages dependency versions and conflicts.
- Run Spring Boot applications using an IDE, Maven, and the command line.
- Understand executable JAR packaging.
- Create and test your first REST endpoints.
- Explain what happens internally when a Spring Boot application starts and receives an HTTP request.

The objective is to build a working application and understand the mechanisms behind project generation, dependency management, startup, and request processing.

## 2. What is Spring Initializr and Maven?

### 2.1 Spring Initializr

Spring Initializr is a project-generation service that creates Spring Boot project scaffolding, build configuration, and initial dependencies based on your selections.

**Official website:** [Spring Initializr](https://start.spring.io/)

Without a project generator, developers must assemble the initial project directories, build configuration, and dependencies themselves. Initializr simplifies that setup; it does not implement the application's business logic.

#### Generate your first Spring Boot project

Use these settings for the learning project:

| Configuration | Value                           |
| ------------- | ------------------------------- |
| Project       | Maven                           |
| Language      | Java                            |
| Spring Boot   | 3.5.x, if available             |
| Group         | `com.example`                   |
| Artifact      | `first-spring-boot-application` |
| Name          | `first-spring-boot-application` |
| Package name  | `com.example.demo`              |
| Packaging     | JAR                             |
| Java          | 21                              |
| Dependencies  | Spring Web                      |

Click **Generate**, extract the downloaded ZIP file, and open the project in IntelliJ IDEA or your preferred IDE.

Initializr's offered releases change over time. To reproduce the Boot 3.5 examples exactly when that generation is no longer offered, use the generated Maven scaffolding, replace its POM with the complete POM in Section 4.3, and use the Java and test files from this lesson. Inspect any remaining generated files for version-specific imports.

Spring Boot 3.x uses `spring-boot-starter-web` here. Spring Boot 4.x introduces a more modular starter structure and recommends `spring-boot-starter-webmvc` for Spring MVC applications. A major-version migration can also affect testing dependencies and imports; changing only the starter name is insufficient for the entire lesson.

**References:** [Spring Boot first application](https://docs.spring.io/spring-boot/3.5/tutorial/first-application/index.html), [Spring Boot 4 migration guide](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Migration-Guide).

### 2.2 What is Maven?

Apache Maven is a build automation and project management tool commonly used for Java applications. Its responsibilities include dependency resolution, compilation, testing, packaging, and artifact publication.

Suppose an application requires Spring Framework, Hibernate, Jackson, Tomcat, JUnit, and SLF4J. Without a dependency management tool, developers must obtain the libraries, identify compatible versions, manage their additional dependencies, and configure classpaths.

| Work                    | Without a build tool                       | With Maven                               |
| ----------------------- | ------------------------------------------ | ---------------------------------------- |
| Obtain libraries        | Download JAR files manually                | Declare dependencies in `pom.xml`        |
| Additional dependencies | Identify and obtain them manually          | Resolve transitive dependencies          |
| Classpaths              | Assemble them manually                     | Construct classpaths for build tasks     |
| Compile and test        | Coordinate tools and commands manually     | Execute configured lifecycle phases      |
| Package and publish     | Assemble and distribute artifacts manually | Use packaging, install, and deploy goals |

Maven is independent of Spring Boot. It also builds standalone Java applications, libraries, and traditional enterprise applications.

**Reference:** [What is Maven?](https://maven.apache.org/what-is-maven.html)

### 2.3 Maven project structure

Maven follows convention over configuration: it knows the standard locations of application code, test code, and resources unless the build explicitly changes them.

Paths below are relative to the project root, `first-spring-boot-application/`.

| File or directory                                     | Responsibility                                                        |
| ----------------------------------------------------- | --------------------------------------------------------------------- |
| `src/main/java/`                                      | Application source code                                               |
| `src/main/java/com/example/demo/DemoApplication.java` | Main application class used in this lesson                            |
| `src/main/resources/`                                 | Application configuration and resources                               |
| `src/main/resources/application.properties`           | Spring Boot configuration                                             |
| `src/main/resources/static/`                          | Static web content, such as CSS and JavaScript                        |
| `src/main/resources/templates/`                       | Server-side templates when a compatible template engine is configured |
| `src/test/java/`                                      | Automated test classes                                                |
| `src/test/resources/`                                 | Test-specific resources, when needed                                  |
| `target/`                                             | Generated classes, test reports, and packaged artifacts               |
| `pom.xml`                                             | Maven project configuration                                           |
| `mvnw`                                                | Maven Wrapper script for macOS and Linux                              |
| `mvnw.cmd`                                            | Maven Wrapper script for Windows                                      |
| `.mvn/wrapper/maven-wrapper.properties`               | Wrapper distribution configuration                                    |
| `.gitignore`                                          | Rules excluding generated and local files from Git                    |
| `.gitattributes`                                      | Git file handling rules                                               |
| `HELP.md`                                             | Generated project guidance, when included                             |

Initializr may generate a different main class name. You can keep it or rename it to `DemoApplication` to match the examples. Optional directories and wrapper implementation files can vary.

**Reference:** [Maven standard directory layout](https://maven.apache.org/guides/introduction/introduction-to-the-standard-directory-layout.html).

### 2.4 What is pom.xml?

POM stands for **Project Object Model**. The `pom.xml` file describes the project and tells Maven how to build it.

A POM can define metadata, dependencies, properties, parent configuration, repositories, plugins, profiles, modules, and packaging.

#### Maven coordinates

The three primary artifact coordinates are commonly called **GAV**:

```xml
<groupId>com.example</groupId>
<artifactId>first-spring-boot-application</artifactId>
<version>0.0.1-SNAPSHOT</version>
```

| Element      | Meaning                                                  |
| ------------ | -------------------------------------------------------- |
| `groupId`    | Organization or project namespace                        |
| `artifactId` | Artifact name within that namespace                      |
| `version`    | Artifact version                                         |
| `packaging`  | Artifact/build type, such as `jar`, `war`, or `pom`      |
| `SNAPSHOT`   | A development version whose resolved contents can change |

The default output name for this JAR project is:

```text
first-spring-boot-application-0.0.1-SNAPSHOT.jar
```

Artifact type and classifier can distinguish additional artifacts beyond the basic GAV coordinates.

**Reference:** [Maven POM reference](https://maven.apache.org/pom.html).

### 2.5 What is the Spring Boot parent POM?

Spring Boot provides a parent POM containing dependency version management and common Maven build defaults.

```xml
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>3.5.16</version>
    <relativePath/>
</parent>
```

It provides managed dependency versions, plugin version management, Java compiler settings, resource filtering defaults, and a preconfigured `repackage` execution for the Spring Boot Maven plugin when the plugin is declared in the build.

The parent does not automatically add Spring Web, Hibernate, or other application capabilities to the classpath. Declare the required dependencies explicitly.

`<relativePath/>` disables Maven's default relative-path lookup for this parent, so a nearby parent POM is not accidentally selected.

**Reference:** [Spring Boot Maven plugin — Using the parent POM](https://docs.spring.io/spring-boot/3.5/maven-plugin/using.html).

### 2.6 What are Spring Boot starters?

A starter is a curated dependency descriptor that brings together libraries commonly needed for an application capability.

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
```

For this Boot 3.x example, that declaration brings in Spring MVC, embedded Tomcat, JSON support through Jackson, and core Boot infrastructure through its transitive dependencies.

| Spring Boot 3.x starter          | Purpose                                             |
| -------------------------------- | --------------------------------------------------- |
| `spring-boot-starter`            | Core functionality, logging, and auto-configuration |
| `spring-boot-starter-web`        | Spring MVC web applications and REST APIs           |
| `spring-boot-starter-data-jpa`   | Relational persistence with Spring Data JPA         |
| `spring-boot-starter-security`   | Authentication and authorization infrastructure     |
| `spring-boot-starter-test`       | Automated testing support                           |
| `spring-boot-starter-validation` | Bean Validation support                             |
| `spring-boot-starter-actuator`   | Application monitoring and management               |
| `spring-boot-starter-webflux`    | Reactive web applications                           |
| `spring-boot-starter-cache`      | Caching support                                     |
| `spring-boot-starter-data-redis` | Redis integration                                   |

**Starters and auto-configuration have different responsibilities.** Starters select libraries. Auto-configuration conditionally creates and configures Spring beans based on classes, properties, and existing beans. They work together.

**Reference:** [Spring Boot build systems and starters](https://docs.spring.io/spring-boot/3.5/reference/using/build-systems.html).

## 3. Internal working

### 3.1 How Maven works internally

When you execute:

```bash
./mvnw clean package
```

Maven conceptually performs the following work:

1. Reads `pom.xml` and applicable Maven settings.
2. Constructs the effective project model using parent configuration, the Super POM, properties, and active profiles.
3. Determines the requested lifecycles/phases and the plugin goals bound to them.
4. Resolves required dependencies and plugins from configured repositories.
5. Executes the clean lifecycle through `clean` and the default lifecycle through `package`.
6. Runs compilation, tests, and packaging goals as configured.
7. Runs Spring Boot's `repackage` goal when configured, producing the executable application archive.

This is a conceptual sequence. Maven can resolve additional artifacts as individual plugin goals execute.

**References:** [Maven build lifecycle](https://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html), [Maven POM reference](https://maven.apache.org/pom.html).

### 3.2 Maven repositories

A Maven repository stores artifacts and associated metadata, including POM files and plugin artifacts.

| Repository                | Description                                                       |
| ------------------------- | ----------------------------------------------------------------- |
| Local repository          | Local artifact cache and location for locally installed artifacts |
| Maven Central             | A public repository used by Maven's default configuration         |
| Other remote repositories | Public or private artifact repositories configured for the build  |

Default local repository locations:

```text
macOS/Linux: ~/.m2/repository
Windows: C:\Users\<username>\.m2\repository
```

**Maven Central repository:** [repo.maven.apache.org/maven2](https://repo.maven.apache.org/maven2/)

Organizations commonly use a repository manager to host private artifacts and proxy public repositories. Maven settings, mirrors, credentials, and update policies affect which repository endpoints are actually contacted.

**Reference:** [Introduction to repositories](https://maven.apache.org/guides/introduction/introduction-to-repositories.html).

### 3.3 Maven dependency resolution

For each dependency, Maven determines its version, obtains its descriptor, discovers additional dependencies, and resolves the required artifacts.

```mermaid
flowchart TD
    A[Dependency declaration] --> B[Determine effective version and scope]
    B --> C{Usable local artifact?}
    C -->|Yes| F[Use resolved artifact]
    C -->|No| D[Consult configured remote repositories]
    D --> E[Store retrieved artifact locally]
    E --> F
    F --> G[Resolve applicable transitive dependencies]
```

This diagram simplifies the process. Snapshots, metadata, update policies, mirrors, offline mode, and negative lookup caching can affect repository access.

The first build often takes longer because many dependencies and plugins have not yet been cached locally.

#### Direct dependencies

A direct dependency is explicitly declared by your project, such as `spring-boot-starter-web`.

#### Transitive dependencies

A transitive dependency is introduced through another dependency. For the Boot 3.x web starter, a simplified dependency mapping is:

| Declaring artifact           | Dependencies it introduces in this example                                                                     |
| ---------------------------- | -------------------------------------------------------------------------------------------------------------- |
| Your application             | `spring-boot-starter-web`                                                                                      |
| `spring-boot-starter-web`    | `spring-boot-starter`, `spring-boot-starter-json`, `spring-boot-starter-tomcat`, `spring-web`, `spring-webmvc` |
| `spring-boot-starter-json`   | Jackson libraries, including `jackson-databind`                                                                |
| `spring-boot-starter-tomcat` | Embedded Tomcat libraries, including `tomcat-embed-core`                                                       |

Inspect the actual dependency hierarchy:

```bash
./mvnw dependency:tree
```

Filter to a particular artifact:

```bash
./mvnw dependency:tree \
  -Dincludes=com.fasterxml.jackson.core:jackson-databind
```

**Reference:** [Maven dependency mechanism](https://maven.apache.org/guides/introduction/introduction-to-dependency-mechanism.html).

### 3.4 How Maven resolves dependency version conflicts

Suppose two paths introduce different versions of Library X:

```mermaid
flowchart TD
    App[Application] --> A[Library A]
    App --> B[Library B]
    A --> C[Library C]
    C --> X2[Library X 2.0 at depth 3]
    B --> X1[Library X 1.0 at depth 2]
```

Without an overriding explicit declaration or dependency management rule, Maven uses the **nearest-definition rule**. Version 1.0 wins because it is closer to the application.

At equal depth, the first encountered declaration determines the winner. Maven does not automatically select the newest version.

#### Worked dependency mediation examples

Assume version 2.0 is encountered first when the depths are equal:

| Depth of X 2.0 | Depth of X 1.0 | Selected version | Reason                             |
| -------------: | -------------: | ---------------- | ---------------------------------- |
|              3 |              2 | 1.0              | Shorter dependency path            |
|              1 |              3 | 2.0              | Direct declaration is closer       |
|              2 |              2 | 2.0              | Same depth; first declaration wins |
|              4 |              1 | 1.0              | Direct declaration is closer       |

In real applications, inspect dependency management before attributing the result solely to path length.

**Reference:** [Maven dependency mediation](https://maven.apache.org/guides/introduction/introduction-to-dependency-mechanism.html).

### 3.5 Dependency management and BOM

A **BOM**, or Bill of Materials, centralizes dependency version definitions. Spring Boot provides the `spring-boot-dependencies` BOM.

With Boot's dependency management in place, you can omit versions for managed dependencies:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
```

#### dependencies vs dependencyManagement

| `dependencies`                                                            | `dependencyManagement`                               |
| ------------------------------------------------------------------------- | ---------------------------------------------------- |
| Declares dependencies required by the project                             | Defines rules and defaults for dependencies          |
| Adds dependencies to the resolved graph, subject to scope and other rules | Does not add ordinary managed dependencies by itself |
| Determines project library requirements                                   | Centralizes versions, scopes, and other defaults     |
| Common in application and library modules                                 | Common in parent POMs and BOMs                       |

If your organization requires its own parent POM, import Boot's BOM:

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-dependencies</artifactId>
            <version>3.5.16</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

Importing a BOM does not inherit the Boot parent's build and plugin configuration. Configure plugin versions, Java compilation, and executable repackaging separately where required.

**References:** [Maven dependency management](https://maven.apache.org/guides/introduction/introduction-to-dependency-mechanism.html), [Spring Boot Maven plugin configuration](https://docs.spring.io/spring-boot/3.5/maven-plugin/using.html).

### 3.6 Maven dependency scopes

A scope controls dependency availability on Maven classpaths.

| Scope      |      Main compilation      | Test compilation/execution |    Application runtime     |
| ---------- | :------------------------: | :------------------------: | :------------------------: |
| `compile`  |            Yes             |            Yes             |            Yes             |
| `provided` |            Yes             |            Yes             |             No             |
| `runtime`  |             No             |            Yes             |            Yes             |
| `test`     |             No             |            Yes             |             No             |
| `system`   |            Yes             |            Yes             |             No             |
| `import`   | Not a classpath dependency | Not a classpath dependency | Not a classpath dependency |

The default scope is `compile`. Scope also affects transitivity. The table describes Maven classpath semantics; specialized packaging plugins may have their own inclusion rules.

`import` applies to POM dependencies inside `dependencyManagement`. `system` references a local file path and is generally discouraged because it makes builds dependent on machine-specific setup.

Example:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
    <scope>test</scope>
</dependency>
```

These test libraries are available while testing and are not part of the normal application runtime classpath.

**Reference:** [Maven dependency scopes](https://maven.apache.org/guides/introduction/introduction-to-dependency-mechanism.html).

### 3.7 Maven build lifecycle

Maven has three built-in lifecycles:

| Lifecycle | Responsibility                                        |
| --------- | ----------------------------------------------------- |
| `clean`   | Remove previous build output                          |
| `default` | Compile, test, package, verify, and publish artifacts |
| `site`    | Generate project documentation                        |

Selected phases of the default lifecycle appear below in execution order:

| Order | Phase              | Typical purpose                                                            |
| ----: | ------------------ | -------------------------------------------------------------------------- |
|     1 | `validate`         | Validate project configuration                                             |
|     2 | `compile`          | Compile application sources                                                |
|     3 | `test`             | Run configured unit tests                                                  |
|     4 | `package`          | Produce a distributable archive                                            |
|     5 | `integration-test` | Run configured integration tests                                           |
|     6 | `verify`           | Run verification checks and check integration-test results when configured |
|     7 | `install`          | Install artifacts into the local repository                                |
|     8 | `deploy`           | Publish artifacts to a remote repository                                   |

These are selected phases, not the complete lifecycle. When you invoke a phase, Maven reaches preceding phases of that same lifecycle. The work performed depends on the goals bound to each phase.

For example, `verify` does not automatically discover and configure every possible integration test or quality tool. Configure the relevant plugins, commonly Maven Failsafe for integration tests.

#### Common commands

| Command                | Purpose                                                |
| ---------------------- | ------------------------------------------------------ |
| `./mvnw clean`         | Remove previous build output                           |
| `./mvnw compile`       | Compile application code                               |
| `./mvnw test`          | Compile and execute configured unit tests              |
| `./mvnw package`       | Build the distributable artifact                       |
| `./mvnw verify`        | Build and run configured verification checks           |
| `./mvnw install`       | Build, verify, and install artifacts locally           |
| `./mvnw deploy`        | Build, verify, install, and publish artifacts remotely |
| `./mvnw clean package` | Clean, then package                                    |
| `./mvnw clean verify`  | Clean, then verify                                     |
| `./mvnw clean install` | Clean, then install                                    |

`package` alone does not run `clean`, because `clean` belongs to a different lifecycle.

**Interview point:** Maven's `deploy` phase publishes build artifacts to a repository. Application deployment to a server or container platform is a separate process unless explicitly connected by additional tooling.

**Reference:** [Maven build lifecycle](https://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html).

### 3.8 Lifecycle vs phase vs plugin vs goal

| Concept   | Meaning                                   | Example                 |
| --------- | ----------------------------------------- | ----------------------- |
| Lifecycle | An ordered build process                  | `default`               |
| Phase     | A stage in that process                   | `compile`               |
| Plugin    | A component providing build functionality | `maven-compiler-plugin` |
| Goal      | An executable task supplied by a plugin   | `compiler:compile`      |

Maven delegates actual work to plugin goals:

| Phase                                      | Typical goal            |
| ------------------------------------------ | ----------------------- |
| `clean`                                    | `clean:clean`           |
| `process-resources`                        | `resources:resources`   |
| `compile`                                  | `compiler:compile`      |
| `test`                                     | `surefire:test`         |
| `package` for a JAR project                | `jar:jar`               |
| `package` with Boot repackaging configured | `spring-boot:repackage` |
| `install`                                  | `install:install`       |
| `deploy`                                   | `deploy:deploy`         |

Compare:

```bash
./mvnw package
./mvnw spring-boot:run
```

The first invokes a lifecycle phase. The second invokes a plugin goal. A goal can itself request prerequisite lifecycle execution; directly invoking a goal does not mean that no compilation or lifecycle work can occur.

**References:** [Maven build lifecycle](https://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html), [Spring Boot Maven plugin — Running applications](https://docs.spring.io/spring-boot/3.5/maven-plugin/run.html).

### 3.9 Maven Wrapper

Spring Initializr normally provides `mvnw`, `mvnw.cmd`, and `.mvn/wrapper/maven-wrapper.properties`.

The wrapper selects the Maven distribution configured by the project. It obtains that distribution if necessary and runs Maven with it.

On macOS or Linux:

```bash
./mvnw clean package
```

On Windows PowerShell:

```powershell
.\mvnw.cmd clean package
```

If Maven is installed globally, `mvn clean package` is also possible, but it uses the Maven distribution resolved by your environment.

The wrapper helps developers and CI use the same Maven version. A compatible JDK is still required; the wrapper does not, by itself, standardize the JDK or every environmental setting.

**Reference:** [Maven Wrapper](https://maven.apache.org/wrapper/).

### 3.10 How Spring Boot starts internally

The application starts from an ordinary Java `main()` method:

```java
@SpringBootApplication
public class DemoApplication {

    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

A conceptual startup sequence is:

1. The JVM invokes `main()`.
2. `SpringApplication` determines the application type: servlet, reactive, or non-web.
3. Boot prepares the environment, including configuration properties and active profiles.
4. It creates the appropriate application context.
5. Configuration processing discovers application components and evaluates auto-configuration conditions.
6. Context refresh initializes required beans and web infrastructure, including the embedded server for this application.
7. Boot invokes `ApplicationRunner` and `CommandLineRunner` beans, when present.
8. Startup reaches the ready stage after successful runner execution.

Some operations occur inside context refresh, and server startup is part of that process. This list explains responsibilities rather than guaranteeing a strict ordering for every individual bean or internal callback.

#### Understanding @SpringBootApplication

| Composed annotation        | Responsibility                                                                                         |
| -------------------------- | ------------------------------------------------------------------------------------------------------ |
| `@SpringBootConfiguration` | Marks the class as a Boot application configuration source; it is meta-annotated with `@Configuration` |
| `@EnableAutoConfiguration` | Enables conditional configuration based on the application's environment and classpath                 |
| `@ComponentScan`           | Discovers components from the application class's package and its subpackages by default               |

Keeping the main class in the root application package makes the default scanning arrangement predictable. IoC, bean registration, dependency injection, and auto-configuration will be explored further in later lessons.

**References:** [SpringApplication](https://docs.spring.io/spring-boot/3.5/reference/features/spring-application.html), [Using @SpringBootApplication](https://docs.spring.io/spring-boot/3.5/reference/using/using-the-springbootapplication-annotation.html).

## 4. Code examples — Creating your first REST API

### 4.1 Application endpoints

The application exposes three endpoints:

| HTTP method | Endpoint       | Purpose                                        |
| ----------- | -------------- | ---------------------------------------------- |
| GET         | `/api/hello`   | Return a text response                         |
| GET         | `/api/welcome` | Accept a query parameter and return a greeting |
| GET         | `/api/user`    | Return a Java response object as JSON          |

These examples illustrate HTTP mappings and response serialization. The hardcoded user is demonstration data; persistence and service-layer design belong to later lessons.

### 4.2 Final project files

Keep the wrapper and project metadata generated by Initializr. The application files below use paths relative to the project root:

| Path                                                                 | Purpose                            |
| -------------------------------------------------------------------- | ---------------------------------- |
| `pom.xml`                                                            | Dependency and build configuration |
| `src/main/java/com/example/demo/DemoApplication.java`                | Application entry point            |
| `src/main/java/com/example/demo/controller/HelloController.java`     | REST request handlers              |
| `src/main/java/com/example/demo/dto/UserResponse.java`               | JSON response data                 |
| `src/main/resources/application.properties`                          | Application name and port          |
| `src/test/java/com/example/demo/DemoApplicationTests.java`           | Application context startup test   |
| `src/test/java/com/example/demo/controller/HelloControllerTest.java` | Focused MVC tests                  |

The application class is in `com.example.demo`; the controller is in its `controller` subpackage so default component scanning can find it.

### 4.3 Complete pom.xml

**File:** `pom.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
                             https://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.5.16</version>
        <relativePath/>
    </parent>

    <groupId>com.example</groupId>
    <artifactId>first-spring-boot-application</artifactId>
    <version>0.0.1-SNAPSHOT</version>
    <name>first-spring-boot-application</name>
    <description>First Spring Boot REST Application</description>
    <packaging>jar</packaging>

    <properties>
        <java.version>21</java.version>
    </properties>

    <dependencies>
        <!-- Web and REST API support -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>

        <!-- Testing support -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <!-- Executable JAR packaging -->
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
</project>
```

The parent supplies dependency and plugin management. The web starter adds the runtime capability. The test starter is scoped to tests. Declaring the Boot Maven plugin activates the parent's configured repackaging execution.

**Reference:** [Spring Boot Maven plugin](https://docs.spring.io/spring-boot/3.5/maven-plugin/index.html).

### 4.4 Main application class

**File:** `src/main/java/com/example/demo/DemoApplication.java`

```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {

    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

The JVM invokes `main()`. `SpringApplication.run()` bootstraps the Spring context and the required application infrastructure.

### 4.5 REST controller

**File:** `src/main/java/com/example/demo/controller/HelloController.java`

```java
package com.example.demo.controller;

import com.example.demo.dto.UserResponse;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/api")
public class HelloController {

    @GetMapping("/hello")
    public String sayHello() {
        return "Hello, Spring Boot!";
    }

    @GetMapping("/welcome")
    public String welcome(
            @RequestParam(name = "name", defaultValue = "Developer") String name) {
        return "Welcome, " + name + "!";
    }

    @GetMapping("/user")
    public UserResponse getUser() {
        return new UserResponse(101L, "Alex", "Java Developer");
    }
}
```

| Annotation                | Responsibility                                      |
| ------------------------- | --------------------------------------------------- |
| `@RestController`         | Registers a controller with response-body semantics |
| `@RequestMapping("/api")` | Provides the class-level URL mapping prefix         |
| `@GetMapping`             | Maps HTTP GET requests to a handler method          |
| `@RequestParam`           | Binds a query parameter to a Java method argument   |

`@RestController` combines the semantics of `@Controller` and `@ResponseBody`. Handler return values are written to the HTTP response body using an appropriate converter.

It does not force every response to be JSON. In this application, strings are returned as text and `UserResponse` is serialized as JSON with the normal web starter configuration.

**Reference:** [Building a RESTful web service](https://spring.io/guides/gs/rest-service/).

### 4.6 Response DTO

**File:** `src/main/java/com/example/demo/dto/UserResponse.java`

```java
package com.example.demo.dto;

public record UserResponse(
        Long id,
        String name,
        String role
) {
}
```

A **DTO**, or Data Transfer Object, represents data exchanged across an application boundary. A Java record is a concise representation for this fixed response shape.

Spring MVC selects a suitable HTTP message converter. For this object with the default Boot 3.x web configuration, a Jackson-backed converter writes the JSON body.

### 4.7 Application configuration

**File:** `src/main/resources/application.properties`

```properties
spring.application.name=first-spring-boot-application
server.port=8080
```

To use another port, change the property:

```properties
server.port=9090
```

This is a basic example of externalized configuration: operational settings can change without editing Java source code.

### 4.8 Run the application

#### Method 1: IDE

Open `DemoApplication.java` and run its `main()` method.

#### Method 2: Maven

From the project root:

```bash
./mvnw spring-boot:run
```

If using a global Maven installation:

```bash
mvn spring-boot:run
```

On Windows PowerShell, use `.\mvnw.cmd` in place of `./mvnw`:

```powershell
.\mvnw.cmd spring-boot:run
```

#### Method 3: Executable JAR

Build:

```bash
./mvnw clean package
```

Run:

```bash
java -jar target/first-spring-boot-application-0.0.1-SNAPSHOT.jar
```

Stop an already running instance before starting another on the same port. For a foreground application, use `Ctrl+C` to stop it.

Illustrative logs:

```text
:: Spring Boot :: (v3.5.16)

INFO Starting DemoApplication
INFO Tomcat initialized with port 8080
INFO Starting service [Tomcat]
INFO Initializing Spring WebApplicationContext
INFO Tomcat started on port 8080
INFO Started DemoApplication
```

These logs illustrate expected startup behavior; they are not execution output from this document's creation.

**Reference:** [Spring Boot Maven plugin — Running applications](https://docs.spring.io/spring-boot/3.5/maven-plugin/run.html).

### 4.9 Test the endpoints manually

#### Endpoint 1: Text response

```bash
curl http://localhost:8080/api/hello
```

Expected body:

```text
Hello, Spring Boot!
```

#### Endpoint 2: Query parameter

```bash
curl "http://localhost:8080/api/welcome?name=Alex"
```

Expected body:

```text
Welcome, Alex!
```

Without the parameter:

```bash
curl http://localhost:8080/api/welcome
```

Expected body:

```text
Welcome, Developer!
```

#### Endpoint 3: JSON response

```bash
curl http://localhost:8080/api/user
```

Expected JSON, formatted here for readability:

```json
{
  "id": 101,
  "name": "Alex",
  "role": "Java Developer"
}
```

Use `curl -i` to inspect response headers and status as well as the body. On Windows, `curl.exe` explicitly invokes the curl executable where PowerShell aliases could cause ambiguity.

#### Request and response exercise

The table replaces the interactive client with reproducible requests:

| Request                      | Expected status | Expected behavior                  |
| ---------------------------- | --------------- | ---------------------------------- |
| `GET /api/hello`             | 200             | Plain-text greeting                |
| `GET /api/welcome?name=Alex` | 200             | Personalized greeting              |
| `GET /api/welcome`           | 200             | Uses the default name, `Developer` |
| `GET /api/user`              | 200             | JSON user object                   |
| `GET /api/unknown`           | 404             | No matching application endpoint   |

The exact error body for an unknown endpoint depends on content negotiation and error configuration. Do not treat one example error JSON structure as a permanent API contract.

### 4.10 How an HTTP request travels internally

Example request:

```http
GET /api/user HTTP/1.1
Host: localhost:8080
Accept: application/json
```

```mermaid
sequenceDiagram
    participant Client
    participant Server as Tomcat and filters
    participant Dispatcher as DispatcherServlet
    participant Adapter as HandlerAdapter
    participant Controller as HelloController
    Client->>Server: GET /api/user
    Server->>Dispatcher: Dispatch HTTP request
    Dispatcher->>Dispatcher: Resolve handler through HandlerMapping
    Dispatcher->>Adapter: Invoke selected handler
    Adapter->>Controller: getUser()
    Controller-->>Adapter: UserResponse
    Adapter->>Adapter: Write JSON through message converter
    Adapter-->>Dispatcher: Handling complete
    Dispatcher-->>Server: Servlet processing returns
    Server-->>Client: 200 OK with JSON body
```

| Component              | Responsibility                                                                    |
| ---------------------- | --------------------------------------------------------------------------------- |
| Tomcat                 | Accepts HTTP connections and provides servlet execution                           |
| Servlet filters        | Perform configured request/response processing around the servlet                 |
| `DispatcherServlet`    | Coordinates Spring MVC request processing                                         |
| `HandlerMapping`       | Finds a handler for the request                                                   |
| `HandlerAdapter`       | Resolves arguments, invokes the handler, and processes its return value           |
| Controller             | Performs the application's request handling logic                                 |
| `HttpMessageConverter` | Reads or writes HTTP body representations                                         |
| Jackson                | Performs JSON serialization and deserialization for the configured JSON converter |

For an `@ResponseBody` return value, message conversion is part of MVC return-value processing, not an independent business layer after the controller. The diagram omits interceptors, exception resolution, and other extension points to focus on a successful request.

Tomcat is the servlet container. Spring MVC is the web framework hosted within it.

**References:** [DispatcherServlet](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-servlet.html), [MVC processing sequence](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-servlet/sequence.html), [HTTP message conversion](https://docs.spring.io/spring-framework/reference/web/webmvc/message-converters.html).

### 4.11 Package the application

```bash
./mvnw clean package
```

The normal JAR build packages application classes and resources. The Boot Maven plugin's `repackage` goal turns that archive into an executable application archive containing nested dependencies and Boot's launcher.

#### Executable archive structure

| Archive path                              | Contents                           |
| ----------------------------------------- | ---------------------------------- |
| `META-INF/MANIFEST.MF`                    | Entry-point and archive metadata   |
| `BOOT-INF/classes/`                       | Application classes and resources  |
| `BOOT-INF/classes/com/example/demo/`      | Compiled application packages      |
| `BOOT-INF/classes/application.properties` | Packaged application configuration |
| `BOOT-INF/lib/`                           | Nested runtime dependency JARs     |
| `org/springframework/boot/loader/`        | Boot launcher infrastructure       |
| `BOOT-INF/classpath.idx`                  | Classpath index when generated     |
| `BOOT-INF/layers.idx`                     | Layer metadata when generated      |

Typical nested libraries include Spring Framework, embedded Tomcat, and Jackson JARs.

Inspect the archive:

```bash
jar tf target/first-spring-boot-application-0.0.1-SNAPSHOT.jar
```

#### How java -jar launches it

The manifest has entries similar to:

```text
Main-Class: org.springframework.boot.loader.launch.JarLauncher
Start-Class: com.example.demo.DemoApplication
```

1. The JVM reads the manifest and invokes the declared main class.
2. Boot's launcher establishes access to application classes and nested libraries.
3. The launcher invokes the application's `main()` method identified by `Start-Class`.
4. `SpringApplication.run()` starts the application.

#### Ordinary JAR vs Boot executable JAR

| Ordinary application or library JAR                                                   | Spring Boot executable JAR                               |
| ------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| Usually contains application classes and resources at the conventional classpath root | Stores application classes under `BOOT-INF/classes/`     |
| Dependencies are normally supplied separately                                         | Packages required dependency JARs inside `BOOT-INF/lib/` |
| Can be executable with an appropriate manifest and classpath arrangement              | Supports `java -jar` through Boot's launcher             |
| Common format for reusable libraries                                                  | Normally distributed as a runnable application           |
| Server setup depends on the application                                               | Can package an embedded server                           |

Reusable code should generally be extracted to a normal library module instead of depending on an executable Boot JAR.

**References:** [Executable archive packaging](https://docs.spring.io/spring-boot/3.5/maven-plugin/packaging.html), [Executable JAR specification](https://docs.spring.io/spring-boot/3.5/specification/executable-jar/index.html).

### 4.12 Write automated tests

#### Application context test

Initializr normally generates a context startup test. If the application class was renamed, keep its package and configuration discovery consistent.

**File:** `src/test/java/com/example/demo/DemoApplicationTests.java`

```java
package com.example.demo;

import org.junit.jupiter.api.Test;
import org.springframework.boot.test.context.SpringBootTest;

@SpringBootTest
class DemoApplicationTests {

    @Test
    void contextLoads() {
    }
}
```

The test verifies that the application context can load. The default `@SpringBootTest` web environment does not start a real listening HTTP server.

#### Focused controller tests

**File:** `src/test/java/com/example/demo/controller/HelloControllerTest.java`

```java
package com.example.demo.controller;

import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.WebMvcTest;
import org.springframework.test.web.servlet.MockMvc;

import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.content;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.jsonPath;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;

@WebMvcTest(HelloController.class)
class HelloControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @Test
    void shouldReturnHelloMessage() throws Exception {
        mockMvc.perform(get("/api/hello"))
                .andExpect(status().isOk())
                .andExpect(content().string("Hello, Spring Boot!"));
    }

    @Test
    void shouldReturnUserAsJson() throws Exception {
        mockMvc.perform(get("/api/user"))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.id").value(101))
                .andExpect(jsonPath("$.name").value("Alex"))
                .andExpect(jsonPath("$.role").value("Java Developer"));
    }
}
```

Run:

```bash
./mvnw test
```

`@WebMvcTest` loads a focused MVC test context. `MockMvc` exercises the Spring MVC request-processing infrastructure without opening a real server port. It verifies more than a direct Java call to the controller because mapping and response conversion are involved.

The imports above are for Boot 3.5. Keep them aligned with the POM.

**Reference:** [Testing Spring Boot applications](https://docs.spring.io/spring-boot/3.5/reference/testing/spring-boot-applications.html).

## 5. Real-world use cases

### 5.1 Independently deployed services

An e-commerce system might divide capabilities into services:

| Service           | Example responsibility | Example API                  |
| ----------------- | ---------------------- | ---------------------------- |
| User service      | Customer profiles      | `GET /users/{id}`            |
| Order service     | Order processing       | `POST /orders`               |
| Payment service   | Payment operations     | `POST /payments`             |
| Inventory service | Stock availability     | `GET /inventory/{productId}` |

Each service can have its own Maven project, dependencies, configuration, tests, and executable artifact. A gateway can route external requests to the appropriate service. Data ownership should follow the chosen service boundaries.

This is an illustrative architecture. Spring Boot also works for a single, modular application; creating a Boot project does not require choosing microservices.

### 5.2 Enterprise dependency management

Imagine an organization maintaining 50 services. If every team independently chooses Spring, Jackson, Hibernate, and logging library versions, compatibility and upgrades become harder to coordinate.

A corporate parent POM or BOM can provide a common dependency baseline. A parent POM can additionally centralize build plugin defaults. Services still need to adopt new baseline versions and validate their behavior through tests.

The distinction matters: a BOM manages library dependencies; a parent can govern broader Maven build configuration.

### 5.3 CI/CD pipeline

An example delivery workflow is:

1. A developer pushes a change to version control.
2. CI checks out the source and selects the configured JDK and Maven Wrapper.
3. CI runs `./mvnw clean verify`.
4. Configured test, quality, and security checks evaluate the change.
5. A successful pipeline publishes an application artifact or container image.
6. A deployment stage starts the application in the target environment.

The exact stages depend on the organization. Maven only performs checks and publication tasks that the build or pipeline configures.

Repeatability improves when the Maven version, JDK, dependency versions, repositories, and build settings are controlled together.

### 5.4 Other application examples

| Domain           | Example use                                     |
| ---------------- | ----------------------------------------------- |
| Banking          | Account and transaction APIs                    |
| E-commerce       | Product, inventory, and order services          |
| Healthcare       | Patient management services                     |
| Insurance        | Policy and claims processing                    |
| SaaS             | Backend APIs for web and mobile clients         |
| Batch processing | Data processing applications and scheduled jobs |

These are illustrative uses of the project and build techniques in this lesson. Production applications add the domain-specific requirements, security, persistence, and operational controls they need.

## 6. Common mistakes

### 6.1 Incorrect package structure

| Main class                         | Controller                                    | Default scanning outcome                         |
| ---------------------------------- | --------------------------------------------- | ------------------------------------------------ |
| `com.example.demo.DemoApplication` | `com.example.controller.HelloController`      | Controller is outside the default scan hierarchy |
| `com.example.demo.DemoApplication` | `com.example.demo.controller.HelloController` | Controller is inside the default scan hierarchy  |

Place the main class in the root application package. Use explicit scanning configuration only when the project structure needs it.

**Reference:** [Structuring Spring Boot code](https://docs.spring.io/spring-boot/3.5/reference/using/structuring-your-code.html).

### 6.2 Using @Controller for a text API without @ResponseBody

This example can treat the returned string as a view name:

```java
@Controller
public class HelloController {

    @GetMapping("/hello")
    public String hello() {
        return "Hello World";
    }
}
```

For response-body behavior, use `@RestController`:

```java
@RestController
public class HelloController {

    @GetMapping("/hello")
    public String hello() {
        return "Hello World";
    }
}
```

Alternatively, use `@Controller` with `@ResponseBody` on the appropriate handler.

**Reference:** [Spring MVC annotated controllers](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller.html).

### 6.3 Arbitrarily overriding managed dependency versions

Boot manages a coordinated dependency baseline. An arbitrary override can create binary incompatibilities even when the project compiles.

Typical symptoms include `NoSuchMethodError`, `ClassNotFoundException`, and `NoClassDefFoundError`.

Inspect the dependency tree, understand why an override is needed, and validate the compatible set of libraries. A managed baseline reduces version-selection work but does not replace application testing.

### 6.4 Port already in use

Example startup failure:

```text
Web server failed to start.
Port 8080 was already in use.
```

Stop the conflicting application or choose a different port:

```properties
server.port=9090
```

You can also override it for one launch:

```bash
java -jar target/first-spring-boot-application-0.0.1-SNAPSHOT.jar \
  --server.port=9090
```

### 6.5 Java version mismatch

The IDE, Maven, and application runtime can use different JDK installations.

Check:

```bash
java -version
./mvnw -v
```

An older compiler may reject the configured language release:

```text
error: release version 21 not supported
```

An older runtime may reject newer class files with `UnsupportedClassVersionError`.

Verify the IDE project SDK, Maven runner JDK, CI JDK, and runtime JDK when diagnosing this problem. The Maven Wrapper selects Maven, not the JDK.

### 6.6 Skipping tests without understanding the flags

```bash
./mvnw clean package -DskipTests
```

With standard Maven test plugin behavior, this skips test execution while still compiling test sources.

```bash
./mvnw clean package -Dmaven.test.skip=true
```

The standard compiler and test plugins honor this property to skip test compilation and execution.

Do not make skipping tests the default approach to a failing build; diagnose the failure first.

**Reference:** [Maven Surefire — Skipping tests](https://maven.apache.org/surefire/maven-surefire-plugin/examples/skipping-tests.html).

### 6.7 Additional mistakes

| Mistake                                                  | Better approach                                                          |
| -------------------------------------------------------- | ------------------------------------------------------------------------ |
| Omitting the web starter                                 | Add the web dependency appropriate for the selected Boot version         |
| Omitting executable repackaging configuration            | Declare and configure the Boot Maven plugin                              |
| Assuming Maven chooses the newest dependency version     | Inspect mediation and dependency management                              |
| Confusing `package` with `install`                       | Remember that installation also writes artifacts to the local repository |
| Committing `target/`                                     | Exclude generated build output from Git                                  |
| Depending on changing snapshots for controlled releases  | Use deliberately selected release versions                               |
| Deleting all of `.m2/repository` for every build problem | Diagnose the specific artifact, repository, or configuration problem     |
| Putting credentials in source-controlled properties      | Use the application's configured secret delivery mechanism               |
| Treating compilation as complete verification            | Run the relevant application tests and configured checks                 |
| Mixing Boot 3 dependencies with Boot 4 test imports      | Keep code and dependency versions aligned                                |

### 6.8 Maven troubleshooting commands

| Command                            | Purpose                                                          |
| ---------------------------------- | ---------------------------------------------------------------- |
| `./mvnw dependency:tree`           | Inspect the resolved dependency hierarchy                        |
| `./mvnw dependency:tree -Dverbose` | Include additional mediation information supported by the plugin |
| `./mvnw help:effective-pom`        | Inspect inherited and active project configuration               |
| `./mvnw help:effective-settings`   | Inspect the effective Maven settings                             |
| `./mvnw dependency:analyze`        | Identify potentially unused or undeclared dependencies           |
| `./mvnw -U clean package`          | Force checks for updated snapshots and missing releases          |
| `./mvnw -X clean package`          | Show detailed Maven debug output                                 |
| `./mvnw -o package`                | Build offline using locally available artifacts and plugins      |

Treat `dependency:analyze` findings as evidence to investigate: reflection and framework-driven loading can make a dependency necessary even if static analysis does not see direct references.

**References:** [Maven Dependency Plugin](https://maven.apache.org/plugins/maven-dependency-plugin/), [Maven CLI options](https://maven.apache.org/ref/current/maven-embedder/cli.html).

## 7. Interview questions

These questions build from fundamentals to scenarios appropriate for a Senior Java Developer interview. Practice explaining the mechanism, the evidence you would inspect, and the tradeoffs behind your decision.

### Level 1 — Fundamentals

#### 1. What is Spring Initializr?

**Answer:** Spring Initializr generates the initial structure of a Spring Boot project based on choices such as Java version, build tool, artifact coordinates, packaging, and dependencies. It creates a starting point with build configuration and basic application files.

It does not generate the application's business logic. The generated project is a normal Maven or Gradle project that you can develop, build, and version-control independently of the Initializr service.

#### 2. What is Maven, and why do we use it?

**Answer:** Maven standardizes the build process and resolves project dependencies. It uses the POM, lifecycle conventions, and plugins to coordinate compilation, resource processing, testing, packaging, and artifact publication.

For a team, the main benefit is a shared, executable build definition. Reproducibility still depends on controlling versions, repositories, JDKs, and relevant settings; merely using Maven does not eliminate every environmental difference.

#### 3. What is pom.xml?

**Answer:** It is Maven's project descriptor. It defines the project's coordinates, parent, dependencies, properties, plugins, and other build configuration.

The visible POM is not the whole effective configuration: Maven also applies inheritance, the Super POM, and active profiles. I inspect `help:effective-pom` when a build behaves differently from what the local file appears to specify.

#### 4. What is a Spring Boot starter?

**Answer:** A starter is a dependency descriptor that groups libraries needed for a capability. For example, Boot 3's web starter brings together Spring MVC, embedded Tomcat, JSON support, and related infrastructure.

I distinguish starters from auto-configuration: starters affect the dependency graph, while auto-configuration evaluates conditions and contributes Spring configuration. Dependency version management coordinates the library versions used by the application.

#### 5. What is the difference between Maven and Maven Wrapper?

**Answer:** Maven is the build tool. The Maven Wrapper is the project-provided launcher that obtains and uses the Maven distribution specified by the project.

Using `./mvnw` makes local and CI builds less dependent on a globally installed Maven version. A compatible JDK remains necessary and must be controlled separately.

#### 6. What is the difference between @Controller and @RestController?

**Answer:** `@Controller` marks a Spring MVC controller. Its return value can participate in view rendering; for example, a returned string can be interpreted as a view name.

`@RestController` includes `@ResponseBody` semantics, so handler return values are written to the HTTP response body through message conversion. It does not imply that every response must be JSON: representation depends on the value, converters, and content negotiation.

#### 7. What is an embedded server?

**Answer:** An embedded server runs as part of the application process and is started through the application's own startup path. In this example, embedded Tomcat supplies the HTTP and servlet infrastructure.

This allows the application and server libraries to be packaged together and launched with `java -jar`. The server still requires configuration for ports, connections, threads, timeouts, and other operational needs.

### Level 2 — Internal working

#### 8. How does Maven resolve transitive dependencies?

**Answer:** Maven reads dependency descriptors recursively to construct a graph of applicable dependencies. It considers scopes, exclusions, optional dependencies, dependency management, and version mediation before resolving the required artifacts through configured repositories.

The repository cache can satisfy many requests locally. I use `dependency:tree` to inspect the resulting project graph, remembering that build-plugin dependencies are a separate concern from ordinary application dependencies.

#### 9. How does Maven resolve conflicting dependency versions?

**Answer:** In the absence of an overriding management rule, the nearest definition wins. At the same depth, declaration order determines which version is selected.

I do not assume the newest version wins. An explicit project declaration or dependency management can control the selection, so I inspect both the dependency tree and effective POM before changing versions. I then verify that the chosen version is compatible with all callers.

#### 10. What is the difference between dependencies and dependencyManagement?

**Answer:** `dependencies` declares libraries required by the project. `dependencyManagement` defines versions and other defaults for dependencies when those dependencies are encountered.

Ordinary managed entries do not add libraries to the project by themselves. A parent POM or imported BOM can manage a broad catalog while each application module declares only the dependencies it actually needs.

#### 11. What is a BOM?

**Answer:** A Bill of Materials is a POM containing dependency management definitions, typically a coordinated set of library versions. Maven imports it inside `dependencyManagement` using `<type>pom</type>` and `<scope>import</scope>`.

Spring Boot's BOM is `spring-boot-dependencies`. Importing it is useful when another parent POM is mandatory, but it does not import the Boot parent's compiler settings or plugin executions.

#### 12. What is an effective POM?

**Answer:** The effective POM represents the resulting project configuration after Maven model building, including inherited configuration and active profiles.

I use `./mvnw help:effective-pom` to investigate unexpected dependency versions, plugin settings, or profile effects. I also inspect effective settings when the problem concerns repositories, mirrors, or environmental Maven configuration, since those are not all explained by the POM alone.

#### 13. What is the difference between package, install, and deploy?

**Answer:** `package` produces the project's distributable artifact. `install` reaches the earlier default-lifecycle phases and additionally installs the artifact and its metadata into the local Maven repository. `deploy` reaches those phases and additionally publishes the artifact to a configured remote repository.

Maven artifact deployment is distinct from starting an application in production. Also, none of these commands automatically runs the separate `clean` lifecycle unless requested.

#### 14. What is the difference between a Maven phase and a goal?

**Answer:** A phase is a lifecycle stage, such as `test`. A goal is an executable task supplied by a plugin, such as `surefire:test`.

One phase can have multiple goals bound to it. Invoking a phase reaches preceding phases in that lifecycle; invoking a goal calls that plugin task, which may request prerequisite lifecycle work of its own.

#### 15. How does Spring Boot create an executable JAR?

**Answer:** The normal JAR packaging goal creates the application archive. The Boot Maven plugin's `repackage` goal reorganizes it to include application classes, nested dependency JARs, Boot launcher classes, and an appropriate manifest.

Application classes live under `BOOT-INF/classes`, dependencies under `BOOT-INF/lib`, and the manifest points `Main-Class` to Boot's launcher and `Start-Class` to the application entry point. The launcher makes the nested layout usable at runtime.

#### 16. What happens when SpringApplication.run() is called?

**Answer:** Boot prepares the environment, determines the application type, creates the appropriate application context, processes configuration, and refreshes that context. During refresh, required beans and web infrastructure are initialized.

For this servlet application, embedded Tomcat is started as part of startup. Boot then invokes configured startup runners and reaches the ready stage after they complete successfully. I explain this as a conceptual sequence because configuration processing, bean initialization, and server lifecycle callbacks interact during context refresh.

### Level 3 — Senior scenarios

#### 17. The application works locally but fails in CI. How would you investigate?

**Answer:** I first classify the failure: dependency resolution, compilation, test execution, packaging, or application startup. Then I compare the exact command, JDK, Maven Wrapper version, active profiles, effective POM, settings, environment variables, and repository access.

I reproduce the CI command from a clean checkout and check for dependencies on locally installed artifacts, uncommitted files, operating-system paths, or case-sensitive filenames. I fix the specific mismatch and validate it in the CI environment. A blanket cache deletion can hide evidence and should not be the first step.

#### 18. Two libraries require different Jackson versions. How would you resolve it?

**Answer:** I use `dependency:tree` to identify both paths and inspect the managed version in the effective POM. I prefer the compatible Jackson set managed by the chosen Boot release unless a documented requirement calls for an override.

If an override is necessary, I consider the related Jackson modules together, apply deliberate dependency management or exclusions, and test serialization and deserialization behavior. Removing one transitive dependency does not prove that the remaining library version is binary-compatible with all callers.

#### 19. A corporate parent POM is mandatory. How can the project use Boot dependency management?

**Answer:** I keep the corporate parent and import `spring-boot-dependencies` as a BOM. This obtains Boot's managed library versions without requiring Boot's parent POM.

I separately configure the compiler, plugin versions, and Boot `repackage` execution if the corporate parent does not already supply them. I verify the effective POM and inspect the packaged artifact to confirm that the expected settings and executable layout are present.

#### 20. An endpoint returns 404 although the application starts. What do you check?

**Answer:** I confirm the requested port, application instance, context path, URL, and combined class/method mapping. Then I check whether the controller is a Spring bean and lies within the configured component scan.

I inspect active profiles, conditional configuration, gateway rewrites, and any configured security behavior that might affect the request. I also verify the HTTP method, while distinguishing a method mismatch that may produce 405 from a genuinely missing path. Mapping diagnostics and a focused MVC test help isolate the issue.

#### 21. How would you replace embedded Tomcat with Jetty?

**Answer:** For Boot 3.x, I exclude `spring-boot-starter-tomcat` from the web starter and add `spring-boot-starter-jetty`, using Boot-managed versions.

I inspect the dependency tree to ensure the intended server is selected and review any Tomcat-specific customization. I run the relevant HTTP and application tests and verify server-specific configuration instead of assuming identical behavior for threading, connections, or timeouts.

#### 22. How would you investigate a vulnerable transitive dependency?

**Answer:** I identify the exact resolved artifact and version, then determine which direct dependency introduces it. I compare the scanner finding with the relevant advisory and evaluate how the component is used by the application.

I check for a compatible patched Boot release or supported dependency baseline before choosing a targeted override. After the change, I inspect the resolved graph and packaged application, rerun the relevant tests, and confirm that the affected version is no longer present. The remediation should address the actual artifact, not merely suppress the finding.

#### 23. Why should an executable Boot JAR generally not be used as a library dependency?

**Answer:** In Boot's executable layout, application classes live under `BOOT-INF/classes`, rather than at the ordinary JAR classpath root. A standard consumer classloader does not treat that nested directory as an ordinary library classpath entry.

I extract shared APIs or implementation code into a normal library module. The executable application can depend on that module, and other consumers can use it without depending on the application's launcher and packaging layout.

#### 24. Explain the complete REST request lifecycle.

**Answer:** The embedded server accepts the HTTP request and invokes the applicable servlet filter chain. `DispatcherServlet` uses handler mappings to identify the handler and an appropriate handler adapter to execute it.

For an annotated controller, MVC resolves arguments, invokes the method, and processes the returned value. With `@ResponseBody` semantics, a suitable message converter writes the response representation, such as JSON through Jackson. Exceptions can be handled through the MVC exception-resolution infrastructure, and the response returns through the servlet/filter processing path to the client.

I distinguish this MVC dispatch mechanism from the business-layer calls that an application may make from controller to service to repository.

#### 25. How would you maintain consistent dependencies across 50 services?

**Answer:** I maintain a shared BOM or parent POM with a versioned dependency baseline, complemented by Maven Wrapper configuration and standardized JDK/toolchain choices. A parent can also centralize plugin management, while a BOM alone focuses on dependencies.

I use automated update proposals, relevant Maven Enforcer rules, dependency scanning, and consistent CI checks. Services upgrade to new baseline versions through an explicit adoption process and run compatibility tests. Central management creates a shared baseline; it does not automatically update every consuming service or guarantee that every application behaves correctly after an upgrade.

**Interview reference map:** Maven answers draw on the [dependency mechanism](https://maven.apache.org/guides/introduction/introduction-to-dependency-mechanism.html), [lifecycle guide](https://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html), and [POM reference](https://maven.apache.org/pom.html). Boot and MVC answers are supported by the [Boot Maven plugin documentation](https://docs.spring.io/spring-boot/3.5/maven-plugin/index.html), [SpringApplication documentation](https://docs.spring.io/spring-boot/3.5/reference/features/spring-application.html), [testing documentation](https://docs.spring.io/spring-boot/3.5/reference/testing/spring-boot-applications.html), and [DispatcherServlet reference](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-servlet.html). Scenario answers apply these mechanisms to illustrative engineering decisions.

## 8. Key takeaways

| Concept              | What to remember                                                |
| -------------------- | --------------------------------------------------------------- |
| Spring Initializr    | Generates project scaffolding and initial configuration         |
| Maven                | Automates builds and dependency resolution                      |
| POM                  | Describes the project and its build configuration               |
| Parent POM           | Supplies inherited configuration and defaults                   |
| Starter              | Groups dependencies for a capability                            |
| BOM                  | Centralizes dependency version definitions                      |
| Dependency mediation | Chooses between competing dependency versions                   |
| Maven Wrapper        | Selects the project's Maven distribution                        |
| Lifecycle            | Defines an ordered build process                                |
| Phase                | Identifies a stage in that process                              |
| Plugin goal          | Performs a specific build task                                  |
| SpringApplication    | Bootstraps the application context and startup process          |
| Embedded Tomcat      | Provides HTTP and servlet infrastructure                        |
| DispatcherServlet    | Coordinates Spring MVC request handling                         |
| Jackson              | Performs JSON serialization/deserialization in this application |
| Executable JAR       | Packages a runnable application and its dependencies            |

### Practical assignment

Complete these exercises before moving to Day 03:

- [ ] Generate a Spring Boot project using Spring Initializr.
- [ ] Explore each generated file and directory.
- [ ] Inspect the effective POM and identify inherited configuration.
- [ ] Run `dependency:tree` and identify direct and transitive dependencies.
- [ ] Create a REST endpoint returning plain text.
- [ ] Create a REST endpoint returning an object as JSON.
- [ ] Create an endpoint accepting a query parameter.
- [ ] Change the embedded server port to 9090 and call the updated URL.
- [ ] Write and execute the controller tests.
- [ ] Build an executable JAR and run it outside the IDE.
- [ ] Inspect the JAR with `jar tf` and locate application classes and nested libraries.
- [ ] Explain application startup and HTTP request processing without referring to notes.

### Questions to answer without notes

1. Why can one starter introduce many JARs?
2. Why can a dependency use a version that is absent from your local POM?
3. Why does `package` run tests but not automatically run `clean`?
4. Why can a controller outside the application package produce a missing endpoint?
5. What does Boot's launcher do before the application `main()` method runs?
6. Which component turns a response DTO into JSON?
7. What changes when you use an ordinary library JAR instead of an executable Boot JAR?

## 9. References

### Spring and Spring Boot

1. [Spring Initializr](https://start.spring.io/)
2. [Developing your first Spring Boot application — 3.5](https://docs.spring.io/spring-boot/3.5/tutorial/first-application/index.html)
3. [Spring Boot build systems and starters — 3.5](https://docs.spring.io/spring-boot/3.5/reference/using/build-systems.html)
4. [Building a RESTful web service](https://spring.io/guides/gs/rest-service/)
5. [Using @SpringBootApplication — 3.5](https://docs.spring.io/spring-boot/3.5/reference/using/using-the-springbootapplication-annotation.html)
6. [SpringApplication — 3.5](https://docs.spring.io/spring-boot/3.5/reference/features/spring-application.html)
7. [Structuring your code — 3.5](https://docs.spring.io/spring-boot/3.5/reference/using/structuring-your-code.html)
8. [Spring Boot Maven plugin — 3.5](https://docs.spring.io/spring-boot/3.5/maven-plugin/index.html)
9. [Spring Boot Maven plugin: Using the parent POM and BOM — 3.5](https://docs.spring.io/spring-boot/3.5/maven-plugin/using.html)
10. [Spring Boot Maven plugin: Packaging executable archives — 3.5](https://docs.spring.io/spring-boot/3.5/maven-plugin/packaging.html)
11. [Spring Boot Maven plugin: Running applications — 3.5](https://docs.spring.io/spring-boot/3.5/maven-plugin/run.html)
12. [Spring Boot executable JAR specification — 3.5](https://docs.spring.io/spring-boot/3.5/specification/executable-jar/index.html)
13. [Testing Spring Boot applications — 3.5](https://docs.spring.io/spring-boot/3.5/reference/testing/spring-boot-applications.html)
14. [Spring MVC DispatcherServlet](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-servlet.html)
15. [Spring MVC processing sequence](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-servlet/sequence.html)
16. [Spring MVC annotated controllers](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller.html)
17. [Spring MVC HTTP message converters](https://docs.spring.io/spring-framework/reference/web/webmvc/message-converters.html)
18. [Spring Boot 3.5.16 release announcement](https://spring.io/blog/2026/06/25/spring-boot-3-5-16-available-now/)
19. [Spring Boot 3.5 system requirements](https://docs.spring.io/spring-boot/3.5/system-requirements.html)
20. [Spring Boot 4.0 migration guide](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Migration-Guide)

### Maven

21. [What is Maven?](https://maven.apache.org/what-is-maven.html)
22. [Standard directory layout](https://maven.apache.org/guides/introduction/introduction-to-the-standard-directory-layout.html)
23. [Build lifecycle](https://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html)
24. [Dependency mechanism](https://maven.apache.org/guides/introduction/introduction-to-dependency-mechanism.html)
25. [POM reference](https://maven.apache.org/pom.html)
26. [Maven Wrapper](https://maven.apache.org/wrapper/)
27. [Introduction to repositories](https://maven.apache.org/guides/introduction/introduction-to-repositories.html)
28. [Maven Central repository](https://repo.maven.apache.org/maven2/)
29. [Maven Dependency Plugin](https://maven.apache.org/plugins/maven-dependency-plugin/)
30. [Maven command-line options](https://maven.apache.org/ref/current/maven-embedder/cli.html)
31. [Maven Surefire: Skipping tests](https://maven.apache.org/surefire/maven-surefire-plugin/examples/skipping-tests.html)

---

**Example status:** The code examples are instructional and were not compiled or executed while producing this Markdown file. The log excerpts and HTTP responses show expected behavior.

**Markdown format:** Interactive elements from the chat have been converted into ordinary tables, worked examples, interview answers, and task-list checkboxes. Diagrams use fenced Mermaid blocks; viewers without Mermaid support display their source text, while the surrounding prose and tables retain the explanation.

**Day 02 learning outcome:** Explain the journey from project generation and Maven dependency resolution to executable JAR packaging, Spring Boot initialization, and REST request processing.
