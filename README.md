# 🛒 Ecommerce Backend

[![CI](https://github.com/Sannketn90/Ecommercebackend/actions/workflows/ci.yml/badge.svg)](https://github.com/Sannketn90/Ecommercebackend/actions/workflows/ci.yml)

REST API backend for an e-commerce application, built with **Spring Boot 3.5** and **Java 17**. It covers users, products, carts, orders and payments, with **JWT authentication**, **role-based access control**, **Redis caching**, **PostgreSQL** and **Flyway** migrations. It runs with one command through Docker Compose, and every push is built and tested by GitHub Actions.

## Features
- User signup and login with JWT authentication (BCrypt-hashed passwords)
- Role-based authorization (`ADMIN`, `USER`) with `@PreAuthorize`
- Product CRUD (admin only)
- Cart management: add, update, remove items, clear cart
- Order placement from the cart, with a price snapshot per item
- Payment call to an external payment service through Spring WebClient
- Redis caching for products, carts and orders, with a separate TTL per cache
- Global exception handling with consistent error codes
- Versioned schema with 5 Flyway migrations
- Swagger UI (springdoc-openapi)
- Unit tests for the service layer (JUnit 5 + Mockito)
- Docker image (multi-stage build, non-root user) and Docker Compose stack
- CI pipeline: build, unit tests, Docker build and a smoke test against a real PostgreSQL and Redis

## Tech stack
| Category | Technology |
|---|---|
| Language | Java 17 |
| Framework | Spring Boot 3.5 |
| Security | Spring Security + JWT (jjwt) |
| Database | PostgreSQL 16, Spring Data JPA |
| Migrations | Flyway |
| Caching | Redis 7 |
| Mapping | MapStruct, Lombok |
| HTTP client | Spring WebClient |
| API docs | springdoc-openapi (Swagger UI) |
| Testing | JUnit 5, Mockito |
| DevOps | Docker, Docker Compose, GitHub Actions |
| Build | Maven |

## Quick start with Docker
Requires Docker Desktop.

```bash
git clone https://github.com/Sannketn90/Ecommercebackend.git
cd Ecommercebackend
cp .env.example .env        # then set DB_PASSWORD and JWT_SECRET
docker compose up --build
```

This starts PostgreSQL, Redis and the app. Flyway creates the tables on first start.

- API base URL: `http://localhost:8085/ecommerce/api`
- Swagger UI: `http://localhost:8085/ecommerce/swagger-ui/index.html`

## Run without Docker
Requires Java 17, Maven, PostgreSQL and Redis.

1. Create a PostgreSQL database named `ecommerce`.
2. Set the environment variables (the URL, username and Redis host default to localhost):
   ```bash
   export DB_PASSWORD=your_db_password
   export JWT_SECRET=a-long-random-secret-of-at-least-32-characters
   ```
3. Run:
   ```bash
   mvn spring-boot:run
   ```

## Configuration
All settings live in `src/main/resources/application.yml` and are read from environment variables. No secret is stored in the repository.

| Variable | Default | Description |
|---|---|---|
| `DB_URL` | `jdbc:postgresql://localhost:5432/ecommerce` | JDBC URL |
| `DB_USERNAME` | `postgres` | Database user |
| `DB_PASSWORD` | – (required) | Database password |
| `REDIS_HOST` / `REDIS_PORT` | `localhost` / `6379` | Redis connection |
| `JWT_SECRET` | – (required) | HMAC signing key, at least 32 characters |
| `JWT_EXPIRATION_MS` | `36000000` (10 hours) | Token lifetime |
| `PAYMENT_SERVICE_BASE_URL` | `http://localhost:8081/api/v1/payments` | External payment service |

## API
All endpoints are under `/ecommerce/api`. Send the token as `Authorization: Bearer <token>`.

| Method | Endpoint | Role |
|---|---|---|
| POST | `/auth/signup` | Public |
| POST | `/auth/login` | Public |
| GET | `/products`, `/products/{id}` | USER, ADMIN |
| POST / PUT / DELETE | `/products`, `/products/{id}` | ADMIN |
| GET / POST / DELETE | `/carts` | USER |
| PUT / DELETE | `/carts/{itemId}` | USER |
| POST | `/orders` | USER |
| POST | `/payment/{orderId}` | USER |

Example:
```bash
curl -X POST http://localhost:8085/ecommerce/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"secret123"}'
```

## Tests
```bash
mvn test
```
GitHub Actions runs the tests on every push and pull request, then builds the Docker image and checks that the full stack starts.

## Project structure
```
controller/        REST endpoints
service/           service interfaces
serviceimpl/       business logic
repository/        Spring Data JPA repositories
entity/            JPA entities
dto/               request and response objects
mapper/            MapStruct mappers
security/          JWT utility, filter and security configuration
rediscacheconfig/  Redis cache manager and per-cache TTLs
webclientconfig/   WebClient for the payment service
exception/         custom exceptions and global handler
```
