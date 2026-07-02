# Bookstore Sonar Practice

This Spring Boot repository intentionally has **zero test cases**.
Use it to practice writing JUnit, Mockito, DataJpaTest, and controller tests for SonarQube coverage.

## Tech Stack
- Java 17
- Spring Boot
- Spring Data JPA
- H2 Database
- Maven
- JaCoCo

## Run project
```bash
mvn spring-boot:run
```

## Run tests
```bash
mvn test
```

## Generate coverage report
```bash
mvn clean verify
```

Coverage report path:
```text
target/site/jacoco/index.html
```

## SonarQube command example
```bash
mvn clean verify sonar:sonar -Dsonar.projectKey=bookstore-sonar-practice -Dsonar.host.url=http://localhost:9000 -Dsonar.token=YOUR_TOKEN
```

## Your task
Write test cases inside:
```text
src/test/java/com/example/bookstore
```

Suggested tests:
- BookServiceTest using Mockito
- BookRepositoryTest using @DataJpaTest
- BookControllerTest using @WebMvcTest
