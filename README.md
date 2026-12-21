# Explore With Me

A backend for an event-sharing app: users publish events, others find them and request to join. Built with **Java 21 and Spring Boot 3** as two microservices, each with its own **PostgreSQL** database, started together with **Docker Compose**.

Final project of the Yandex Practicum Java Developer program.

## Architecture

```
            ┌──────────────────────┐   HTTP (StatsClient)   ┌──────────────────┐
client ───▶ │ main-service  :8080  │ ─────────────────────▶ │ stats-server     │
            │ events, users, ...   │   POST /hit, GET /stats│ :9090            │
            └──────────┬───────────┘                        └────────┬─────────┘
                       │                                             │
                 ┌─────▼─────┐                                 ┌─────▼─────┐
                 │  ewm-db   │                                 │ stats-db  │
                 │ Postgres  │                                 │ Postgres  │
                 └───────────┘                                 └───────────┘
```

| Module | What it does |
| --- | --- |
| `main-service` | Main API: users, categories, events, participation requests, compilations, ratings |
| `stats/stats-server` | Records every hit on public event endpoints and returns view statistics |
| `stats/stats-client` | Shared HTTP client the main service uses to call the stats server |
| `stats/stats-dto` | DTOs shared between the services |

## Features

- **Three access levels**, each with its own controllers:
  - **Public** (`/events`, `/categories`, `/compilations`): search published events by text, category, paid/free, date range and availability, sorted by date, views or rating.
  - **Private** (`/users/{userId}/...`): create and edit your own events, send and cancel participation requests, approve or reject requests to your events.
  - **Admin** (`/admin/...`): manage users, categories and compilations; publish or reject events.
- **Event lifecycle:** `PENDING → PUBLISHED / CANCELED`, with checks on who may change the state and when.
- **Participation requests** with participant limits and optional moderation (`PENDING → CONFIRMED / REJECTED`).
- **View counting** through the separate stats service (unique views by IP).
- **Event ratings (my additional feature):** confirmed participants can like or dislike a published event, change or remove their vote; public search can sort events by rating. Rules: the organizer cannot rate their own event, and only participants with a confirmed request can vote.
- Global error handling with a consistent error body (`ApiError`) and proper status codes (400, 404, 409).

## Tech stack

Java 21 · Spring Boot 3.3 · Spring Data JPA / Hibernate · PostgreSQL 16 · Maven (multi-module) · Docker / Docker Compose · Lombok · Postman (API tests) · GitHub Actions

## Run it

Requirements: Docker with Docker Compose.

```bash
git clone https://github.com/marlen07a/java-explore-with-me.git
cd java-explore-with-me
docker compose up --build
```

- Main API: http://localhost:8080
- Stats server: http://localhost:9090

The Dockerfiles build the JARs inside the container, so a local Maven install is not needed.

## API

The full API is described in the OpenAPI specs in the repository root:

- [`ewm-main-service-spec.json`](ewm-main-service-spec.json)
- [`ewm-stats-service-spec.json`](ewm-stats-service-spec.json)

Example requests:

```bash
# Create a user (admin)
curl -X POST localhost:8080/admin/users -H 'Content-Type: application/json' \
  -d '{"name":"Marlen","email":"marlen@example.com"}'

# Search published events, sorted by rating
curl 'localhost:8080/events?text=concert&sort=RATING&from=0&size=10'

# Like an event as user 2
curl -X PUT localhost:8080/users/2/events/1/like
```

## Tests

- Postman collection for the rating feature: [`postman/feature.json`](postman/feature.json) (setup, validation, like, dislike, remove, re-rate, sort by rating).
- The main API is checked by the Yandex Practicum Postman test suite in GitHub Actions on every pull request.

## Database

Main service tables: `users`, `categories`, `events`, `requests`, `compilations`, `compilation_events`, `ratings` (see [`schema.sql`](main-service/src/main/resources/schema.sql)). The stats service keeps endpoint hits in its own database.
