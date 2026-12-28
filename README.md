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
