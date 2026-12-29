# Payment Ledger API

A Java and Spring Boot learning project for a payment ledger REST API.
All money is simulated. This project does not handle real payments, bank accounts or card data.
Status: Week 1 foundation in progress.

## Run locally

1. Copy `.env.example` to `.env` and set `DB_PASSWORD` to a local development password.
2. Run `docker compose up --build`.
3. Open `http://localhost:8080/health` to see `{"status":"UP"}`.

Stop the services with `docker compose down`. The database volume is retained.

## Tests

With Java 25 and Maven installed, run `mvn test`. The health endpoint test runs without PostgreSQL.

## Foundation

Spring Boot serves HTTP requests. PostgreSQL stores data and Flyway applies versioned migrations on startup.
The first migration creates the users table. Account and transfer features are planned for later weeks.

## Status

In development. The Week 1 foundation is in progress, and account and transfer features are not implemented yet.

## Planned features

- Accounts
- Transfers between accounts
- Double-entry ledger entries for each transfer
- Idempotency keys so repeated transfer requests do not create duplicate entries

## Tech stack

- Java 25 (as currently configured in `pom.xml`)
- Spring Boot 3
- PostgreSQL
- Docker

## Roadmap

- Week 1: Project foundation, health endpoint, database setup, and migrations
- Week 2: Account model and account endpoints
- Week 3: Transfers between accounts
- Week 4: Double-entry ledger entries and balance checks
- Week 5: Idempotency, validation, and error handling
- Week 6: Tests, CI, and documentation polish
