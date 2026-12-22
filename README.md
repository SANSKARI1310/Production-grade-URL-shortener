# Production-Grade URL Shortener

A backend URL-shortening and analytics platform built with **Java 21 and Spring Boot**, designed around scalable ID generation, cache-aside reads, asynchronous event processing, API-key authentication, and distributed rate limiting.

The project demonstrates backend engineering concepts through a practical service rather than a basic URL-to-short-code mapping.

## Architecture

```text
                    Client
                      |
                      v
              Spring Boot API
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
      PostgreSQL    Redis      Security
          |        Cache       API Keys
          |        Rate Limit
          |
          v
      Flyway Migrations

Client --> /r/{shortCode}
                |
                v
          URL Resolution
                |
          Redis Cache
                |
          PostgreSQL (cache miss)
                |
                v
          HTTP 302 Redirect
                |
                v
          Async Analytics Producer
                |
                v
              Kafka
                |
                v
         Analytics Consumer
                |
                v
          PostgreSQL
```

## Tech Stack

| Category | Technologies |
|---|---|
| Language | Java 21 |
| Backend | Spring Boot 4 |
| Database | PostgreSQL 17 |
| ORM | Spring Data JPA / Hibernate |
| Database migrations | Flyway |
| Caching | Redis |
| Messaging | Apache Kafka (KRaft) |
| Rate limiting | Redis Lua, Bucket4j fallback |
| Security | API-key authentication, SHA-256 key hashing |
| Observability | Spring Actuator, Micrometer, Prometheus |
| Containerization | Docker, Docker Compose |
| Build | Gradle |

## Features

### 1. URL creation and redirection
- Create shortened URLs through a REST API.
- Generate unique identifiers using a Snowflake-style ID generator.
- Encode identifiers using Base62.
- Validate and normalize submitted URLs.
- Support optional URL expiration.
- Redirect using HTTP 302.
- Update and delete URLs with ownership checks.

### 2. Distributed ID generation
- Custom Snowflake-style ID generator.
- 10-bit worker ID and 12-bit sequence.
- Custom epoch: January 1, 2025.
- Base62 encoding for compact short codes.
- Synchronized ID generation within a process.

Worker IDs must be unique across concurrently running application instances.

### 3. Cache-aside architecture
- Redis-based URL caching.
- Cache lookup before querying PostgreSQL.
- Cache eviction on URL updates and deletion.
- Negative caching for missing short codes.
- Cache TTL respects URL expiration.

### 4. Event-driven analytics
- Click events are published asynchronously to Kafka.
- Analytics consumer processes click events independently of the redirect response.
- Click details include IP address, user agent, referrer, and timestamp.
- Event IDs provide duplicate-processing protection.
- Kafka producer and consumer metrics are exposed.
- Consumer error handling supports retries and dead-letter publishing.

Analytics publication is asynchronous and can be dropped under executor overload. It should not be considered a guaranteed-delivery pipeline.

### 5. API-key authentication
- User registration generates an API key.
- Raw API keys are returned once during registration.
- SHA-256 hashes are stored instead of raw keys.
- Authenticated requests use the `X-API-KEY` header.
- URL operations enforce user ownership.

### 6. Distributed rate limiting
- Redis Lua script performs atomic token-bucket operations.
- Separate limits are applied to API and redirect requests.
- Local Bucket4j fallback is used for mutation requests when Redis is unavailable.
- Read requests fail open during Redis failure.
- Rate-limit headers expose remaining capacity and fallback mode.

### 7. Observability
- Spring Boot Actuator.
- Micrometer metrics.
- Prometheus endpoint.
- Kafka publishing success and failure counters.
- Analytics dropped-event counter.
- Graceful application shutdown.

## Running Locally

### Prerequisites

- Docker Engine
- Docker Compose v2

Java 21 and Gradle are useful for running tests outside Docker.

### 1. Clone the repository

```bash
git clone https://github.com/SANSKARI1310/Production-grade-URL-shortener.git
cd Production-grade-URL-shortener
```

### 2. Configure environment variables

```bash
cp .env.example .env
```

Edit `.env` and configure your local PostgreSQL credentials.

Do not commit `.env`.

### 3. Start the application

```bash
docker compose up --build -d
```

### 4. Check running services

```bash
docker compose ps
```

### 5. View application logs

```bash
docker compose logs -f app
```

### 6. Access local services

| Service | Address |
|---|---|
| URL Shortener API | http://localhost:8080 |
| Kafka UI | http://localhost:8090 |
| PostgreSQL | localhost:5432 |
| Redis | localhost:6379 |
| Kafka external listener | localhost:9094 |

Flyway applies database migrations during application startup.

### 7. Stop services

```bash
docker compose down
```

PostgreSQL data is persisted through a named Docker volume.

To remove the local database volume as well:

```bash
docker compose down -v
```

## API Reference

All authenticated endpoints require:

```http
X-API-KEY: YOUR_API_KEY
```

### Authentication

| Method | Endpoint | Description | Authentication |
|---|---|---|---|
| POST | `/api/auth/register` | Register user and generate API key | Public |

Example:

```bash
curl -X POST http://localhost:8080/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"user@example.com","name":"Test User"}'
```

Save the returned API key securely.

### URL operations

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/urls` | Create shortened URL |
| PATCH | `/api/urls/{shortcode}` | Update destination |
| DELETE | `/api/urls/{shortcode}` | Delete URL |
| GET | `/r/{shortcode}` | Redirect to destination |
| GET | `/api/urls/{shortcode}/analytics` | Retrieve click analytics |

Create URL example:

```bash
curl -X POST http://localhost:8080/api/urls \
  -H "Content-Type: application/json" \
  -H "X-API-KEY: YOUR_API_KEY" \
  -d '{"originalUrl":"https://www.google.com"}'
```

Redirect example:

```bash
curl -i http://localhost:8080/r/YOUR_SHORTCODE
```

Analytics example:

```bash
curl http://localhost:8080/api/urls/YOUR_SHORTCODE/analytics \
  -H "X-API-KEY: YOUR_API_KEY"
```

### Monitoring endpoints

| Endpoint | Description |
|---|---|
| `/actuator/health` | Application health |
| `/actuator/metrics` | Application metrics |
| `/actuator/prometheus` | Prometheus metrics |

These endpoints are subject to the application's current security configuration.

## Database Design

Flyway migrations manage the schema.

Current tables include:

- `urls` — shortened URL records, ownership, expiration and active status.
- `users` — registered users.
- `api_keys` — hashed API keys and metadata.
- `click_event` — persisted redirect analytics.

## Testing

Run the test suite using:

```bash
./gradlew test
```

Current focused tests cover:

- Base62 encoding and decoding.
- Snowflake ID uniqueness.
- Concurrent Snowflake ID generation.

Additional integration and API-level tests are still needed for the complete application workflow.

## Performance Benchmarking

Performance measurements will be added after reproducible tests are completed.

Planned measurements:

- Redirect latency: p50, p95 and p99.
- Redirect throughput under concurrent load.
- PostgreSQL-only versus Redis-cache performance.
- Cache hit and miss behaviour.
- URL creation throughput.
- Kafka event processing throughput and consumer lag.
- Behaviour during Redis and Kafka failures.

No benchmark numbers are claimed until they have been measured and documented with the test environment and workload.

## Current Limitations

- The default Compose deployment is a local single-node environment, not a highly available production cluster.
- Kafka uses a single-node KRaft configuration with replication factor 1.
- Redis and Kafka local listeners use plaintext configuration.
- The local rate-limit fallback is process-local and is not globally coordinated.
- Analytics publication is asynchronous and can lose events under overload or infrastructure failure.
- Integration coverage and reproducible performance benchmarks remain to be expanded.

## Project Goals

The project explores practical backend engineering concepts:

- Distributed ID generation.
- Cache-aside architecture.
- Event-driven system design.
- API authentication and authorization.
- Atomic distributed rate limiting.
- Failure handling and graceful shutdown.
- Observability and performance testing.

The objective is to understand not only how these technologies work individually, but also how they interact within a backend service.
