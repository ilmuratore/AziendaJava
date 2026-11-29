<div align="center">

![AziendaJava — enterprise REST application illustration](assets/banner.svg)

# AziendaJava

**A Java 21 and Spring Boot backend exploring business entities, authentication and modular REST APIs.**

[![Java](https://img.shields.io/badge/Java-21-98632E?logo=openjdk&logoColor=white)](pom.xml)
[![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.5.0-6DB33F?logo=springboot&logoColor=white)](pom.xml)
[![JPA](https://img.shields.io/badge/JPA-Hibernate-59666C)](pom.xml)
[![API](https://img.shields.io/badge/OpenAPI-Swagger-72945D)](pom.xml)

[Portfolio case study](https://ilmuratore.github.io/portfolio/projects/azienda-java/) · [Source](https://github.com/ilmuratore/AziendaJava)

</div>

## Overview

**AziendaJava** is an educational enterprise-management backend built with Java 21 and Spring Boot. The codebase exposes REST controllers for people, accounts, roles, permissions, departments, teams, projects, tasks and audit information. It demonstrates DTO-based APIs, persistence, validation, access control and service/repository boundaries.

> [!NOTE]
> This is a portfolio and learning project. It is not described as a production-ready HR platform. The banner is an illustration, not a capture of a running UI. JavaFX-related code is present but `MainApp` is not currently a standalone functional JavaFX application.

## Features

| Area | Implementation |
| --- | --- |
| **Business entities** | APIs for people, accounts, roles, organizational groups, projects and tasks. |
| **Authentication** | Login controller and JWT-based security filter. |
| **Permissions** | Role/permission model and Spring Security access rules. |
| **Data layer** | Spring Data JPA repositories, Hibernate entities and DTO mapping. |
| **Validation** | Request DTOs, bean validation and exception handling. |
| **API reference** | Springdoc OpenAPI / Swagger UI dependency. |
| **Local tooling** | Maven Wrapper and CLI setup/data-generation logic in `SetupWizard`. |

## Technology stack

**Java 21** · **Spring Boot 3.5.0** · **Spring Web** · **Spring Security** · **Spring Data JPA** · **Hibernate** · **JWT** · **MapStruct** · **Lombok** · **Springdoc** · **Maven**

The code declares a MariaDB Hibernate dialect and a MySQL JDBC runtime dependency. **Database URL, driver compatibility and a running server must be verified in the target environment** before claiming a reproducible launch. H2 is not declared as a project dependency in the current POM.

## Architecture

```text
HTTP request
    │
    ▼
Spring Security / JWT filter
    │
    ▼
@RestController ── DTO + validation
    │
    ▼
Service interfaces / implementations
    │
    ▼
Spring Data JPA repositories ── Relational database
```

```text
src/main/java/com/example/demo/
├── config/          # Security, validation, setup and mapping
├── controllers/     # REST endpoints
├── dto/             # API request and response objects
├── entities/        # Persistence model
├── repositories/    # JPA access
└── services/        # Application logic
```

The Spring Boot entry point is `com.example.demo.SpringBootApp`. The standalone JavaFX launcher in `MainApp` is incomplete and is not the documented method of running the API.

## Quick start

Requires **JDK 21**, Maven Wrapper (included), and an appropriately configured relational database.

```bash
git clone https://github.com/ilmuratore/AziendaJava.git
cd AziendaJava
./mvnw clean package
./mvnw spring-boot:run
```

On Windows PowerShell, use `.\mvnw.cmd clean package` and `.\mvnw.cmd spring-boot:run`.

### Application configuration

`src/main/resources/application.properties` expects the following environment variables:

| Variable | Purpose |
| --- | --- |
| `DB_URL` | JDBC database URL |
| `DB_USERNAME` / `DB_PASSWORD` | Database credentials |
| `SERVER_PORT` | HTTP port |
| `AES_KEY` | Key read by the application's security configuration |
| `JWT_SECRET` | JWT signing secret |
| `JWT_EXPIRATION` | JWT token expiry value |

For a local test setup, provide **your own** non-public credentials and keys through environment variables. Do not commit them to Git. Inspect the database and JWT configuration before connecting from an untrusted network.

After starting the server, consult the configured Springdoc endpoint (typically `/swagger-ui/index.html`) and the controllers under `src/main/java/com/example/demo/controllers/` for actual API paths. The authentication route is `POST /api/auth/login`.

## Verification

```bash
./mvnw test
./mvnw package
```

Run the commands with JDK 21 and the necessary environment variables. This README revision is documentation-only: no Maven build, database integration or authentication-flow test is claimed as executed during preparation.

## Scope and limitations

- The code provides an extensible backend architecture for learning and evaluation.
- Database migrations, production secrets handling and deployment hardening need separate review.
- The inactive JavaFX example is **not** presented as a completed desktop UI.
- This repository may contain unverified demo/data-generation commands; use only with isolated test databases.

## Author and license

[Simone Iengo](https://github.com/ilmuratore) · [Portfolio](https://ilmuratore.github.io/portfolio/) · [License](LICENSE)
