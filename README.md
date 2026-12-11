# shop-demo: Spring Boot Cheat Code #3 (Docker Compose Support)

A small REST API backed by PostgreSQL. No `spring.datasource.*` settings:
when the app starts, Spring Boot starts the database from `compose.yaml`
and connects to it automatically.

## Needs
- Java 21 (17+ works if you change `java.version` in pom.xml)
- Docker Desktop (or Docker Engine + Compose v2), running
- Maven, or the Maven wrapper (see below)

## Run
    mvn spring-boot:run

Then:
    curl http://localhost:8080/products
    curl -X POST http://localhost:8080/products \
         -H "Content-Type: application/json" \
         -d '{"name":"Monitor","price":12000}'

## Maven wrapper (optional)
This project has no `mvnw`. To add one (needs Maven installed once):
    mvn wrapper:wrapper
Or generate a fresh project on start.spring.io and copy `src/`, `pom.xml`
and `compose.yaml` from here.
