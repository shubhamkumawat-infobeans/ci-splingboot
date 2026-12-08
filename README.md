# Spring Boot CI Demo

A complete starter Spring Boot 3.4 project (Java 21 + Maven) with a REST endpoint, automated MockMvc tests, and a GitHub Actions CI pipeline.

## Endpoints
- `GET /hello` -> Returns `Hello from Spring Boot!`

## GitHub Actions CI
Pushing or opening a Pull Request to `main` automatically:
1. Checks out the repository
2. Sets up JDK 21 with Maven caching
3. Runs `mvn -B clean verify` to compile, run unit tests, and package the JAR
4. Uploads `target/*.jar` and `target/surefire-reports/` as downloadable workflow artifacts
