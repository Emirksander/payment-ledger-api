# Planned API

> Status: planned / in progress. This document outlines the intended REST API for this project. The endpoints below are being designed and implemented incrementally, so request and response details may still change.

## Authentication

- `POST /api/auth/register` — Register a new user.
- `POST /api/auth/login` — Log in and obtain credentials for authenticated requests.

## Accounts

- `POST /api/accounts` — Create an account for the authenticated user.
- `GET /api/accounts` — List the authenticated user's accounts.
- `GET /api/accounts/{accountId}` — Get a single account by ID.

## Deposits

- `POST /api/accounts/{accountId}/deposits` — Deposit funds into an account.

## Transfers

- `POST /api/transfers` — Transfer funds between accounts.

Transfer requests must include an `Idempotency-Key` header with a unique value for each intended transfer. Retrying a request with the same key should not create a duplicate transfer.

Example transfer request:

```http
POST /api/transfers
Idempotency-Key: 3f8a2c1e-9b4d-4e6f-a1c2-7d5e8f0a1b2c
Content-Type: application/json
```

```json
{
  "fromAccountId": "acc_123",
  "toAccountId": "acc_456",
  "amount": 25.00,
  "currency": "EUR",
  "description": "Example transfer"
}
```

## Ledger entries

- `GET /api/accounts/{accountId}/ledger-entries` — List the ledger entries for an account.
